# 采集链路运维：SQLite 膨胀归因、保留策略、境外源兜底

情报库（`/opt/data/apps/ciw/database/workstation.db`）这类「高频采集 + 全量时间序列」的库，问题几乎从不是「某张表疯了」，而是**采集粒度 × 保存时长 × 每行载荷**三者相乘。按下面顺序处理，先归因再动手。

## 1. 先归因：哪张表真占地方

体积要按页归因，不看行数。行多不代表占得多（行宽差十倍）。

```python
import sqlite3
c = sqlite3.connect("file:.../workstation.db?mode=ro", uri=True)
for n, mb, p in c.execute("""
    select name, sum(pgsize)/1048576.0, count(*)
    from dbstat group by name order by 2 desc limit 15"""):
    print(f"{n:30s} {mb:8.1f} MB {p} pages")
print(c.execute("pragma page_count").fetchone(),   # 总页数
      c.execute("pragma freelist_count").fetchone(),  # 空闲页：0 说明 VACUUM 没白做不了
      c.execute("pragma page_size").fetchone())
```

归因要看**主表 + 它的索引**合起来：`trends` 主表 + 3 个时间索引 + 1 个唯一索引，常常是一张表吃掉七成。

`dbstat` 是虚表（SQLite 编译时未必带）；报 `no such table: dbstat` 就退回按行数 x 平均行长估算：

```python
select count(*), round(avg(length(_raw_json))), max(length(_raw_json)) from trends
```

## 2. 再抓频率回归

保留天数没变、库却在疯长，先证明「一轮变多了」还是「一轮变密了」。按小时看**轮次数**而不是只看行数：

```sql
select substr(trend_time,12,2) h, count(*) rows, count(distinct trend_time) rounds
from trends where trend_time like '2026-11-16%' group by h order by h
```

`count(distinct trend_time)` 就是每小时的轮次。**正常是 6（10 分钟一轮）；出现 30 就是每 2 分钟一轮——那一天的库会被灌成平时的 5 倍。** 调度配置（cron 间隔、`min_interval_seconds`）与实际轮次不一致时，以表里的 `trend_time` 为准，别信配置文件。

## 3. 保留策略分两层，别只留天数

时间序列的行要留（热点回落、选题回溯要用），但**每行的原始 JSON 只需活到「下游最后一次读它」**。看板读 `_raw_json` 的地方基本只用 `MAX(trend_time)` 那一轮，所以：

| 层 | 键 | 建议值 | 说明 |
|---|---|---|---|
| 明细行 | `trends_days` | 3 | 缩短到 3 天，主力看板只用末两轮 |
| 原始载荷 | `raw_hours` | 12 | 超过就 `SET _raw_json = NULL`，结构化字段全留 |
| 快照 | `snapshots_days` | 30 | 创作者/作品快照按天粒度，不膨胀 |

改前先 grep 消费方：`grep -rn "_raw_json" tools/ scripts/`，确认读它的地方要么查最近一轮、要么有 `or "{}"` 兜底，才能安全置空。

## 4. 清理四步：备份 → 清 → VACUUM → 验数

容器里通常没有 `sqlite3` 命令行，全部用 Python 的 `sqlite3` 模块做：

```python
# ① 备份（backup API 对 WAL 安全，秒级，比 cp 可靠）
import sqlite3, time, os
src = sqlite3.connect("database/workstation.db")
dst = sqlite3.connect(f"08_数据库备份/workstation-before-prune-{time.strftime('%Y%m%d-%H%M')}.db")
src.backup(dst); dst.close(); src.close()

# ② 清（prune 函数里做 UPDATE ... WHERE _raw_json IS NOT NULL AND trend_time < ?）
from tools.collector import prune_db
print(prune_db())          # 必须看返回的 rowcount，不能只看「没报错」

# ③ VACUUM 要独占，卡锁就重试；WAL 库先 busy_timeout
for i in range(3):
    try:
        c = sqlite3.connect("database/workstation.db", timeout=60)
        c.execute("pragma busy_timeout=60000"); c.execute("VACUUM"); c.close(); break
    except Exception:
        time.sleep(5)

# ④ 验：文件大小 + freelist + 原始载荷非空行数
```

**验收口径**：文件大小下降、`freelist_count == 0`、`_raw_json is not null` 的行数回落到约「12 小时一轮的量」。只看「prune 返回 0 条」不算通过——那通常意味着配置没被代码读到。

VACUUM 期间采集会写不进去，挑轮次间隙做；整库 VACUUM 的临时空间约等于库大小，先 `df -h` 看一眼。

## 5. 境外数据源兜底：公开 RSS + 本地代理

付费内容接口（worldmonitor `/api/bootstrap`、`/api/news/v1/*`）没 Key 一律 401，不要反复换 key 试；`/api/health` 是公开的，可以拿它判断服务本身活着，但里面没有新闻条目。

兜底路线是公开 RSS，实测能直接 `ET.fromstring` 解析的中文源：

```
Google 新闻·国际  https://news.google.com/rss/headlines/section/topic/WORLD?hl=zh-CN&gl=CN&ceid=CN:zh-Hans  ← 首选，纯国际
德国之声中文      https://rss.dw.com/xml/rss-chi-all                                    (~54 条，国际为主)
Google 新闻首页   https://news.google.com/rss?hl=zh-CN&gl=CN&ceid=CN:zh-Hans               (~26 条，混国内时政，别用)
BBC World(英)     https://feeds.bbci.co.uk/news/world/rss.xml
```

- **容器里直连这些域名一律超时**（build 卡在 12s 后 000），必须走本地代理：`urllib.request.ProxyHandler({"http": "http://127.0.0.1:7890", "https": "http://127.0.0.1:7890"})`，并带 `User-Agent`。
- `feeds.bbci.co.uk/zhongwen/simp/rss.xml` 是 301 → 必须跟随重定向（`curl -L` / `ET.parse` 前先 follow），跟随后可用（~42 条繁体）；不跟随就解析失败，容易误判成“源已死”。`zaobao.com.sg` 的 world RSS 已 404；`cn.nytimes.com/rss` 返回的 XML 在第 23 行就不 well-formed——解析前先 `ET.parse` 试一次，失败就换源，不要在一个坏源上做容错猜测。
- 标题一律 `clip(title, 46)` 再入库。Google 新闻把媒体名塞在标题尾部（「标题 - 媒体」），用 `rpartition(" - ")` 拆出来单独作 `src` 显示，标题干净一截；尾段长度 >14 字的不拆（可能是标题正文）。

代码位置：`/opt/data/scripts/hourly_snapshot.py` 的 `world()`（RSS 优先，worldmonitor Key 保留作备选）、`_rss_feed()`；验证方式直接跑 `python3 scripts/hourly_snapshot.py`，stdout 一行即推送文案，再 grep 生成的 `apps/ciw/hourly.html` 看「国际要闻」段是否真有 4 条。
