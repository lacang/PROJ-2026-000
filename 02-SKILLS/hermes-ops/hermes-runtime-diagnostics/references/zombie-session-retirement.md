# 僵尸会话自动退役（压缩死循环吞消息）

## 何时用

用户报“发消息不回话”“狗东西又卡死”，且日志出现 `unknown_execution: the conversation it was queued for moved, so it was dropped`，而网关本身健康（`active_agents=1`、微信 connected、无卡住的 `started` admission）。单例 `/new` 只能救一次，要防复发就上这个巡检。

## 失败机制（决定判据长什么样）

单个 IM 会话跑到极长 → 每轮压缩、压完立刻再超 → 反复 `Compacting context`。每次压缩迁移 conversation，用户消息排进来后被判 `conversation moved` 丢弃：外部看就是“发出去没回音”。重启只制造一次新的 dropped，病根还在。

## 落库字段（先查清楚，别找不存在的字段）

```python
import sqlite3
c = sqlite3.connect('file:/opt/data/state.db?mode=ro', uri=True)
# 这两列在 sessions 表里，直接可用
c.execute("SELECT id,source,api_call_count,compression_ineffective_count,"
          "last_activity_at,archived,pinned FROM sessions "
          "WHERE ended_at IS NULL AND source IN ('weixin','wecom','telegram') "
          "ORDER BY api_call_count DESC")
# 未结算 admission：有任一条命中就绝不能动这个会话
c.execute("SELECT 1 FROM session_admissions WHERE target_session_id=? "
          "AND status IN ('started','queued','unknown','pending') LIMIT 1")
```

- `compression_count`（真实压缩次数）**不落库**，只在内存 `agent.context_compressor` 上。库里没有这列，别费劲找。
- `compression_ineffective_count`=“压了也没用”的次数，`>=2` 就是会话报废信号，且**不要求空闲**（它已经废了，等空闲没意义）。
- `api_call_count` 判超长要配空闲（如 `last_activity_at <= now-120`），避免误伤正在进行的正常长任务。

## 阈值与硬护栏（写进脚本前必须定死）

退役条件（任一满足）：
1. `api_call_count >= 300` 且空闲 >= 120 秒；
2. `compression_ineffective_count >= 2`（不强求空闲）。

硬护栏（缺一条就会重演丢消息）：
- 有未结算 admission（`started/queued/unknown/pending`）→ 跳过。**这是从本次事故学到的核心教训**：在活跃 turn 上动会话 = 制造 `conversation moved` 丢消息。
- `pinned=1` → 跳过。
- 非 IM 来源（cron/subagent/kanban 的长会话本来就正常）→ 跳过，只处理 `weixin/wecom/telegram`。
- 已 `ended_at` / `archived=1` → 跳过（幂等）。
- 写入瞬间**再查一次** admission（双重确认），防巡检与路由竞争。

## 软归档（不删除，可回滚）

```sql
UPDATE sessions SET ended_at=?, end_reason='auto_retire_bloat',
       archived=1, auto_archived=1
WHERE id=? AND ended_at IS NULL AND COALESCE(pinned,0)=0;
```

只写标记、不删数据。回滚：`SET ended_at=NULL, end_reason=NULL, archived=0, auto_archived=0 WHERE id=? AND end_reason='auto_retire_bloat'`。下一条用户消息自然进干净新会话。

`end_reason` 用自定义值（如 `auto_retire_bloat`），**不要写 `compression`**——那是压缩 lineage tip 的特殊语义，会被 `archive_stale_sessions` 跳过。

## 部署成 no_agent cron

- `cronjob_manage` 的 `script` 只接受 `/opt/data/scripts/` 下的**裸文件名**，给绝对路径会被拒。
- 正常静默（无输出），只有实际退役时输出一行；异常时打印 ERROR 并返回 1（区别于“没事”）。
- 每 15 分钟足够，膨胀是以天计的。
- 改了 cron 必须在 `06_Operations/定时任务总览.md` §一 加一行并同步计数，跑 `python scripts/cron_doc_drift.py; echo $?` 确认 0。interval 任务在表里写 `every 15m`。

## 上线验证（六类 fixture + 真库干跑 + 回滚）

先用**空 schema 的临时小库**（绝不复制整份生产 state.db，见 disk-space-reclaim）造六个会话各跑一类：

| 用例 | 构造 | 期望 |
|---|---|---|
| 超调用+空闲 | `api_call_count=400`, `last_activity_at=now-3600` | 退役 |
| 压缩无效 | `compression_ineffective_count=2`, 刚活动过 | 退役 |
| 有活跃 admission | 超阈值但 `session_admissions.status='started'` | **跳过** |
| pinned | 超阈值且 `pinned=1` | 跳过 |
| 非 IM 来源 | `source='cron'` 超阈值 | 跳过 |
| 未达阈值 | `api_call_count=299` | 跳过 |

再跑：① 真实库 `--dry-run` 应空输出（证明不误伤当前会话）；② 临时库回滚后标记清空。三项全过才算上线。脚本本体与回滚命令落盘到你自己的 `scripts/` 并在任务总览里留指针，别只在对话里给一次。

## 绝对不要

- 用重启治压缩死循环——重启会再丢一次消息。
- 在有未结算 admission 的会话上归档/reset——这正是故障成因。
- 手造假会话去验“真实闭环”（会撞 `session_read_only`），只验到检测层就实说，别宣称端到端通过。
- 把猜测的阈值/字段当已验证结果报给用户；报告里的每个数都来自真跑。
