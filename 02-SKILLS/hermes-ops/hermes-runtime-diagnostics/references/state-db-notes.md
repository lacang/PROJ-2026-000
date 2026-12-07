# state.db 关键表与查询

位置：`$HERMES_HOME/state.db`（SQLite，WAL）。用任意 python3 的 `sqlite3` 模块读，无需额外依赖。

## gateway_routing —— 会话级 `/model` 钉住的唯一落盘处

`/model` 切模型后，非机密部分（`model` / `provider` / `base_url`）写进这张表的 `entry_json.model_override`，**不是** `sessions.model`。

| 列 | 含义 |
|---|---|
| `scope` / `session_key` | 同一 session_key 可能出现两行（不同 scope），以 `updated_at` 较新者为准 |
| `entry_json` | 会话条目 JSON，关键字段 `model_override`（`null` 表示没有钉住） |
| `updated_at` | Unix 秒 |

```sql
-- 所有会话是否有 /model 钉住
select session_key, json_extract(entry_json,'$.model_override'), updated_at
from gateway_routing order by updated_at desc limit 20;
```

**判定规则**：全为 `null` 就证明“会话模型钉住”这个假设不成立，别再去 `sessions.model` 里找证据。

读取它的是 `gateway/session.py:1178 get_model_override()`，而 `_rehydrate_session_model_override()`（`gateway/run_agent_cache.py:149`）会在网关重启后把它重新装回内存。

## sessions —— 会话与计费

| 列 | 含义 | 陷阱 |
|---|---|---|
| `id` | 会话 ID | 形如 `20261115_072459_f5e3d69e` |
| `model` | 会话创建/最后写入时的模型名 | **历史记录，不驱动请求**：它落后于实际运行，请求照样能成；别当“钉住”的证据 |
| `model_config` | JSON，含 `gateway_runtime.provider` / `base_url` / `fallback_active`、`_usage_anchor` | 与实际生效 provider 对得上的就是这里 |
| `billing_provider` / `billing_base_url` | 计费归属 | 可能是旧服务商，属历史残留 |
| `input_tokens` / `output_tokens` / `api_call_count` | 累计用量 | 跨模型混合累计，不能直接算单价 |
| `estimated_cost_usd` / `cost_status` / `cost_source` | 估算成本与来源 | `cost_source` 会写明依据（如 `official_docs_snapshot`） |
| `compression_*` | 压缩失败冷却、无效压缩计数 | 判断压缩是否反复失败看这里 |

```sql
-- 判断当前会话真正跑在哪个 provider 上
select id, model, json_extract(model_config,'$.gateway_runtime.provider'),
       json_extract(model_config,'$.gateway_runtime.fallback_active')
from sessions order by started_at desc limit 5;
```

## session_model_usage —— 按模型聚合的真账本

比 `sessions` 更适合回答“哪个模型花了多少”。列：`session_id, model, billing_provider, billing_base_url, task, api_call_count, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, reasoning_tokens, estimated_cost_usd, cost_source, first_seen, last_seen`。

`task` 区分主对话与辅助任务（如 `approval`），做成本分析时要分开看——辅助任务的调用次数常被忽略。

```sql
-- 按模型算成本与单价锚点
select model, billing_provider, count(*) calls,
       sum(input_tokens) inp, sum(output_tokens) outp,
       round(sum(estimated_cost_usd),4) usd
from session_model_usage group by model, billing_provider order by calls desc;
```

用它推出“每万输入 token 多少钱”的锚点，再去估日/月成本；不要凭记忆编单价。

**交叉验证技巧**：`sessions.model` 与 `session_model_usage.model` 不一致时，以 `session_model_usage` 为准——后者是每次真实调用写入的。

## messages / messages_fts —— 历史检索

`messages` 存正文，`messages_fts*` 是 FTS5 索引（含 trigram 表，支持中文子串检索）。

```sql
select session_id, role, substr(content,1,200) from messages
where session_id = ? order by rowid desc limit 20;
```

**回答“你刚才给我发了什么 / 这个报错是哪来的”就查这张表。** 两个坑：

1. **`role='assistant'` 行的 `content` 常为空**——正文存在别的列（`api_content` 里是工具调用帧），拿它复现“我发出去的原文”会一无所获。真正落到聊天里的系统警告（上下文超阈、压缩被阻断、平台投递失败提示）以 **`role='user'` 行**存在，长度几百字符，`substr(content,1,400)` 就能认出来。
2. **别先去翻 `cron/deliveries.db` 或 `logs/gateway.log`**：cron 投递库只处理定时任务的通知，网关会话消息不落那里；`gateway.log` 只记 `response_len=N` 不记正文。按这个顺序试，能省掉四五次空查询。

```python
import sqlite3
db = sqlite3.connect('file:/opt/data/state.db?mode=ro', uri=True)   # 只读，避免锁库
for rowid, role, n, head in db.execute(
    "select rowid, role, length(content), substr(content,1,300) from messages "
    "where session_id=? order by rowid desc limit 12", (sid,)):
    print(rowid, role, n, (head or '').replace('\n', ' '))
```

## cron/executions.db —— 定时任务

独立库：`$HERMES_HOME/cron/executions.db`，只有 `executions` 一张表。`select count(*) from executions` 返回 0 就是从未跑过任何任务；别把“配置里有 cron 段”当成“有定时任务在跑”。

**先 dump 列名与一条记录再写查询**——这里的列与 `jobs.json` 完全不同，任务名不在这张表里：

```python
import sqlite3
c = sqlite3.connect('/opt/data/cron/executions.db')
print([r[1] for r in c.execute('pragma table_info(executions)')])
print(c.execute('select * from executions order by rowid desc limit 1').fetchone())
```

隔夜复盘（回答“昨晚发生了什么”的主查询）：把时间窗内的记录全取出来，**用 `status` 过滤，不要按 `started_at` 做字符串 `like`**——该列的取值形态（unix 秒 / ISO 串）随版本变，按它匹配会静默漏行。

```python
import sqlite3, json
raw = json.load(open('/opt/data/cron/jobs.json'))
print(type(raw).__name__)          # 可能是 {"jobs": [...]} 也可能是裸列表，先看结构再写遍历
c = sqlite3.connect('/opt/data/cron/executions.db')
for row in c.execute('select job_id, status, started_at, error from executions '
                     'where started_at > ? order by started_at', (since,)):
    print(row)                     # job_id → 任务名要靠 jobs.json 映射
```

三种“没成”要分开统计，第三种最容易漏：

| 形态 | 含义 | 用户体感 |
|---|---|---|
| `failed` | 脚本/模型执行失败 | 没有结果 |
| `delivery_failed` | 跑成了但没送达 | **同样什么都没有** |
| 时间窗内无记录 | cron 进程没起或任务被停用 | 什么都没有，且没有任何报错 |

第三种判定：`jobs.json` 里 `enabled` 为真、时间窗内 executions 里查不到它的 `job_id`。

**备份这个库别用 `cp`**（WAL 模式下可能拿到不一致快照），用 `sqlite3.Connection.backup()`。

## 其它值得知道的状态文件

| 文件 | 用途 |
|---|---|
| `$HERMES_HOME/gateway_state.json` | 网关 desired_state、各平台连接状态、`active_agents`、`active_work` |
| `$HERMES_HOME/auth.json` | 认证 provider 列表（只看 key 名与过期时间，别读 token） |
| `$HERMES_HOME/backups/config/` | 配置自动备份，判断“有没有备份”看这里 |
| `$HERMES_HOME/config.yaml.bak*` / `.pre-fix-*` | 人工/升级留下的历史快照，**做时间序列 diff 定位“哪一刻配置变矛盾”靠它们** |
| `$HERMES_HOME/memories/USER.md` | 用户画像，**容易过期**（模型/偏好变了但没更新） |
| `$HERMES_HOME/skills/` | 技能目录；只有 `.bundled_manifest` / `.curator_state` 代表 0 个技能 |
