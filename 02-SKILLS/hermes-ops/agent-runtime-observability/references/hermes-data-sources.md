# Hermes 运行状态看板的数据源

全部只读。路径以容器内 `/opt/data` 为根（宿主机是 `/opt/hermes-agent/data`）。

## 一、对话账 `/opt/data/state.db`

单库约 133 MB、月增约 1 G（大头是全文索引）。打开方式：

```python
c = sqlite3.connect('file:/opt/data/state.db?mode=ro', uri=True)
```

`state.db` 的表（与本主题相关的）：`sessions`、`messages`、`session_model_usage`、`session_turn_leases`、`session_admissions`、`async_delegations`、`conversation_generations`、`delivery_obligations`、`gateway_heartbeats`、`messages_fts*`。

### sessions（一场对话一行，是成本与活跃度的主表）

| 字段 | 用途 |
|---|---|
| `started_at` | **epoch 浮点秒**，不是 ISO 字符串 |
| `ended_at` / `last_activity_at` / `last_activity_description` | 最近活跃判定 |
| `source` | `weixin` / `local` / `cron` 等，区分人机对话与定时任务 |
| `message_count` / `tool_call_count` / `api_call_count` | 这一场用了多少；`api_call_count` 是算限流风险的量 |
| `input_tokens` / `output_tokens` / `cache_read_tokens` / `reasoning_tokens` | 缓存占比 = `cache_read/(cache_read+input)`，常年在 95% 以上，这是便宜的原因 |
| `estimated_cost_usd` / `actual_cost_usd` / `cost_status` | **`actual_cost_usd` 恒为 0**，只有 estimated；`cost_status=estimated` |
| `title` / `archived` / `hidden` | 列表筛选 |
| `compression_*` | 上下文压缩次数，用来判断「是不是快撞上限」 |

### session_model_usage

按会话 × 模型 × **用途**拆分，回答「钱花在哪」。

- 时间列是 **`first_seen` / `last_seen`（epoch）**，**没有 `started_at`**——按 `started_at` 过滤会静默 0 行。
- `task` 取值：`chat`、`compression`（压缩上下文）、`background_review`（后台复盘）、`approval`（审批）、`title_generation`。后台复盘与压缩这两类隐形成本常在这里露出（实测某天压缩 2.74 Mt 花了相当于 27 Mt 对话的钱，因为输出占比高）。
- 同一场对话，`sessions.input+cache` 与这里逐条相加**能差 27%**（缓存按请求重复计）。定一个口径全站统一，推荐逐请求累加（能对上 `api_call_count`），并在页面角上标注。

### messages

一行一条消息，约 4600 条/天，历史只有几天。对本主题有用的列：`session_id`、`role`（`user`/`assistant`/`tool`/`system`）、`tool_name`、`timestamp`（**epoch**）、`token_count`（多数行为 0，不要当用量源）。

- 秒级动作流就用它：`role='tool'` + `tool_name` → 「12:58:21 跑完命令行」。
- 「这是你的第几条」= `count(*) where role='user'`，比从 lease 里切可靠。

### session_turn_leases（这一轮在不在跑）

- 一行 = 当前持有者。`acquired_at` 是这一轮开始时间，`expires_at > now` 就是在跑。
- `holder` 格式 `pid=131337:pidns=4026532505:turn=<session_id>:<session_id>:<hash>:platform=weixin`——**里面没有轮次数字**，按 `turn=` 切出来是整串，别拿来当「第几轮」。

### session_admissions（收到的消息与排队）

- 每条进来的消息一行：`seq`、`request_id`、`target_session_id`、`status`（`started` / `terminal`）、`outcome`、`intent`、`generation`。
- `status='started'` 且当前轮正在进行 = **用户的消息在排队**。用户对排队极敏感，这一项要单独一行显示。
- 注意你当前这一轮自己也可能是一条 `started`，显示「1 条排队」时先分清是用户新消息还是当前轮。

### async_delegations（子代理）

`delegation_id`、`state`、`dispatched_at` / `completed_at`（epoch）、`task_json`、`event_json`、`result_json`、`delivery_state`。`state` 不在 `completed`/`failed`/`cancelled` 就是在跑。

## 二、执行账 `/opt/data/cron/executions.db`

约 692 K，**固定 1000 行环形裁剪**。1000 行 ≈ 38 小时 ≈ 每天 600 多次，所以「上周/上月」一律算不出来。

`executions` 字段：`job_id`、`status`（`completed` / `failed`）、`delivery_outcome`（`delivered` / `suppressed` / `failed`）、`error`、`started_at`（**带 `+08:00` 的 ISO 串**）、`finished_at`、`pid`、`progress_at`。

- 耗时 = `finished_at - started_at`，中位数在 0.2 秒量级，绝大多数任务短到无法在小时级时间轴上看见。
- `completed` + `delivery_outcome=failed` = **产出丢失**，与 `status=failed` 分开统计。
- `cron_incidents` 字段 `job_id`、`state`、`failure_type`、`first_seen_at`、`last_seen_at`、`closed_at`、`error`、`output_path`；只有 `state=detected` 且 `closed_at` 为空才是未闭环项。

## 三、定时任务花费账 `/opt/data/cron/usage_audit.jsonl`

一行一次 cron 执行，字段 `ts`（**UTC，带 Z**）、`job_id`、`prompt_tokens`、`completion_tokens`、`total_tokens`、`model`、`duration_ms`、`error`。条数极少（几天才几十条），且单条 `total_tokens` 出现过百万级——**口径不可信，不要拿它算钱**，只用它看「哪些定时任务在调模型」。

## 四、任务定义 `/opt/data/cron/jobs.json`

顶层 dict，任务在 `jobs` 键下（list 与 dict 两种形态都兼容）。`enabled` 统计「在值 / 总数」；`schedule` 要算「下次几点跑」得自己解析 cron 表达式或引 `croniter`。已删除任务的历史执行行仍在 `executions` 里，`job_id` 映射不到名字时要显示短 id，不要丢行。

## 五、谁在跟我说话 `/opt/data/runtime/active_sessions.json`

秒级刷新（mtime 就是最新心跳）。结构：`{"entries": [{"lease_id", "metadata": {"platform", "user_id", "chat_id", "live_session_id"}, "pid", "started_at", "updated_at", "surface"}]}`。`started_at` / `updated_at` 是 epoch 浮点。

注意：`/opt/data/sessions/sessions.json` 只是**旧版路由索引的镜像**，不是会话列表（文件内有 `_README` 自己声明），会话正文一律去 `state.db`。

## 六、其它

- `/opt/data/cron/output/<job_id>/*.md`：每次运行的 Markdown 报告，约 70 个/天、2.4 MB/486 个文件，适合做「点开看详情」的链接目标，不适合当指标源。
- `/opt/data/logs/agent.log`：单次调用重量（`in=` / `out=` / `cache=X/Y`）、工具失败分布、压缩事件的原始来源。
- `/opt/data/sessions/request_dump_*.json`：单文件 300 K 上下，22 个就能占 4.5 MB，排查用，别当数据源。

## 实测基线（量级参考，量之前先自己量一遍）

- 执行量：每天约 600 次（看门狗每 10 分钟一批是主力），`>60s` 的每天个位数，最长一条夜间跑批约 1705 秒（28 分钟）。
- 对话量：每天 10–40 场、几百到三千次请求；缓存命中率 96% 上下；某天 10 场 25.9 Mt ≈ ¥2.6（估算），单场最大 13.9 Mt。
- 磁盘：`/opt/data` 118 G，已用 28 G。

## 日界与时区（最容易错的一处）

三套时间格式并存：`executions.started_at` 是 `+08:00` ISO，`usage_audit.ts` 是 UTC，`sessions` / `messages` / `session_model_usage` / `session_turn_leases` / `session_admissions` / `async_delegations` 全是 epoch。

- 统一到北京时间再分桶：ISO 串先 `fromisoformat(...).replace(tzinfo=None)`，UTC 串先 `+timedelta(hours=8)`，epoch 用 `datetime.fromtimestamp(x, tz=timezone(timedelta(hours=8)))`。
- 用字符串切片比较日期（`ts[:10] >= '2026-11-18'`）会把 UTC 的 00:00 当成本地 00:00，一天的量能差出 10 条以上。
- `fromisoformat` 的结果带 tzinfo，直接和 `datetime.now()`（naive）比较会抛 `TypeError: can't compare offset-naive and offset-aware datetimes`。
