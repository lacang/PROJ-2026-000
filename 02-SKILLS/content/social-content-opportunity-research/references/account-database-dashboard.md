# 对标账号数据库 + 数据面板（数据驱动决策）

用户说「把他账号拉个数据库 / 设计好逻辑 / 数据库去 gh 找 / 有了数据面板才能真正数据驱动决策」时走这条。

产出 = 全量作品 SQLite 库 + 决策视图 + 可筛选排序的面板。这是「对标案例卡」(SKILL.md 十三) 的上一级：案例卡看一条号，数据库看一个号的全量，面板让数据自己说话。逻辑顺序：全量入库 → 设计逻辑 → 面板 → 按数据筛样本 → 拉片 → 母题库（十三·五）。**样本要靠全量库筛，不要靠浏览器首屏那几条。**

## 一、先去 gh 找轮子，但分清「专用工具」和「通用面板」

按 `research/github-repo-research` 的方法带 token 搜、验 star/license/更新时间。

- **专用「创作者数据分析」工具接不上对标数据**：CreatorLab（R0xyHaruhi/CreatorLab）这类是分析「自己账号」的，靠创作者中心登录或本人 UID 同步，喂不进 TikHub 抓的第三方 JSON。别硬套。
- **通用 SQLite 面板才是对标场景的答案**：datasette（pip 包，Apache-2.0）直接读 `.db` 文件，自带筛选/排序/SQL/facets/CSV 导出，零前端代码。数据库用 SQLite（Python 内置，零依赖），面板只是读它的一层壳。
- 判断口诀：**数据源是别人账号的 JSON → 通用面板 + 自建薄灌库脚本；数据源是自己账号且能登录 → 才考虑专用工具。**

## 二、全量入库

用 `fetch_user_post_videos` 翻页到 `has_more=0`（翻页与字段坑见 `tikhub-douyin-endpoints.md`）。全量 261 条 vs 样本 40 条，赛道均值的可靠度差一个量级——**别拿 40 条样本的均值当结论**，先翻完。

抓取脚本只留决策需要的字段：`aweme_id / desc / create_time / duration / digg / comment / share / collect`，落 scratch。

## 三、建库逻辑（「设计好逻辑」的实体）

灌库脚本做三件事：

1. **比值列**：`share_rate=share/digg`、`collect_rate`、`comment_rate`；分母为 0 记 0。`play_count` 对他人作品恒为 0，**用 digg 当代理，不要拿 0 排序**。
2. **母题打标**：关键词规则 `THEME_RULES = [(母题, [关键词...])]`，顺序匹配先命中先用，未命中归「其他」。「其他」占比高是正常的（规则非人工精标），不是 bug。
3. **小样本过滤**：进排行视图的门槛 `digg >= 1000`。点赞几百的转发率能到 60+，是分母太小，不是内容好。

四个固定决策视图：

| 视图 | 回答什么 |
|---|---|
| `v_top_share` | 哪些最值得洗（转发率降序，已过滤小样本）|
| `v_theme_stats` | 该往哪个母题走（group by 母题，avg_share_rate 降序）|
| `v_monthly` | 账号在涨还是在跌 |
| `v_top_collect` | 哪些被当资料存（收藏率降序）|

**转发率当第一信号**：能转给朋友 = 社交货币 = 最值得洗的结构。实测暴富/赚钱类 avg_share_rate 7.5，是其他赛道近 2 倍——这类结论只有全量库能给。

## 四、起面板

```bash
pip install datasette -i https://pypi.tuna.tsinghua.edu.cn/simple
PY=$(ls -d /opt/hermes/tools/python-3.14*/bin/python3 | head -1)
cd /opt/data/apps/benchmark-db
"$PY" -m datasette data/<account>.db --host 127.0.0.1 --port 8105
```

- **只监听 127.0.0.1，不公网暴露**：这是内部决策工具。要公网得另配反代+口令，先问用户。
- SQL API 路径是 `/<dbname>.json?sql=...`，**dbname 用文件名的 stem（不带 .db）**；`/data/<dbname>.json` 会 404。
- 验证顺序：`curl -o /dev/null -w '%{http_code}'` 拿 200 → 浏览器实际打开确认视图渲染，别只看 curl。

## 五、沉淀

账号库是「可重建」资产：原始数据 JSON + 灌库脚本 + README 进 workspace 并 git commit；`.db` 加进 .gitignore（能重建、体积大）。运行目录 `/opt/data/apps/benchmark-db/` 不在 git 仓库里，归档要拷进 workspace。

## 坑

- **坑：pip 装 datasette 走默认代理超时。** 换国内源 `-i https://pypi.tuna.tsinghua.edu.cn/simple`，几秒装完。
- **坑：`python3 -m datasette` 报 No module named datasette。** 默认 `python3` 解析到 hermes venv，包装在另一个 python 的 site-packages（`pip show datasette` 的 Location 可查）。用 `ls -d /opt/hermes/tools/python-3.14*/bin/python3` 通配符找装了它的那个 python，**别把带版本号的路径写死**（版本会变、路径可能含特殊字符）。
- **坑：datasette SQL API 返回 404 Database not found。** 路径用 `/<dbname>.json`（dbname 是文件 stem）。不确定时 `curl -s http://127.0.0.1:PORT/ | grep -oE 'href="/[^"]+"'` 看首页列出来的真实路径。
- **坑：同一标题重复发。** 对标号常把同一选题重发多次（「如何年入百万」有多条）。标记「已拉片样本」要用真实 aweme_id 精确匹配，**别用标题关键词 LIKE**，会把同题的多条全标上。
- **坑：重建库后样本标记丢失。** 把已拉片的 aweme_id 固化进灌库脚本常量，别只在库外 `UPDATE`——重建时被冲掉。
