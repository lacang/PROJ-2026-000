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

### runtime_generation 与 runtime_revision —— 两个独立计数器，别当成“必须对齐”

这俩是乐观锁计数器，**不是一对相等关系**，取值不等不等于错位：

- `runtime_revision`：状态 CAS 修订号，每轮 turn 结算 +1（源码 `session_settlement_recovery.py:_mark_unknown`、`session_worker_reservation.py` 里 `runtime_revision=runtime_revision+1`；`session_authority.py` 注释明写 “Turns bump runtime_revision”）。
- `runtime_generation`：执行体/策略代次，策略变更、压缩、reservation 时 +1（`hermes_state_mutation_prepared.py:_commit_policy`、`hermes_state_mutation_compress.py`）。

一个 turn 正在跑时 generation 先加、revision 等结算才加，所以 **`gen=rev+1` 是活跃会话的正常态**，包括此刻正在回复用户的那个。拿 `gen!=rev` 当“服务器重启代次错位”去 `session_reset` 收尾，等于每轮巡检都杀活会话——表现为告警每几分钟刷一次、每次收尾的正是一个正常会话，收尾后 revision 补上、差值归零，看着像“修好了”，其实是误杀。

**判别方法：看分布，别看单条。**

```python
# 未结束会话的差值分布；健康态绝大多数 diff=0，个别 +1 = 正在跑的 turn
select runtime_generation-runtime_revision d, count(*)
from sessions where end_reason is null group by d order by d;
```

历史备份里若见 `gen=1, rev=70~400` 这种 rev 远大于 gen 的行，那是 revision 反复累积，且 `end_reason` 多为 `ws_orphan_reap`/`startup_orphan_reap`——原生回收已正常收尾，同样不是错位。

**真正的卡单信号只有一个：`session_admissions.status='unknown'`**（会话未结束 + 该表有 unknown 行）。机制：网关重启时正在跑的一轮被 fenced 成 unknown，卡住会话 FIFO，后续真人消息全被挡、不生成回复；而主动 `hermes send` 不受影响，所以表现为“你发的能收到、我发的没回音”。Hermes 原生 orphan 回收（`session_viewer_close.py` 的 `startup_orphan_reap`）**明确不碰 messaging-gateway 会话**，所以微信卡单需要专门处理，但判据必须是 `unknown`，不是 `gen!=rev`。

官方结算入口：`hermes sessions discard <sid> --yes`（结算 unknown admission、不重放输入）。自愈脚本的正确姿势：先备份 state.db（备份失败即中止，防不可逆）→ 只对 unknown 行调官方 discard → 脚本自身不直接 UPDATE sessions → 靠 discard 后 unknown 消失实现幂等。

**`docker exec` 进网关容器跑 hermes CLI 必须加 `--user hermes`。** 默认以 root(uid 0) 进容器，而 `/opt/data` 属主是 hermes(uid 999)；`gateway_runtime_discovery._private_node` 要求控制路径 uid == 当前 uid，root 访问被判 `unsafe_control_path` 直接拒绝。**告警 `hermes send` 和结算 `hermes sessions discard` 两条命令都要加**，漏一条就表现为“检测到了、自愈没生效”。不要 chown `/opt/data` 绕过——那会破坏整个容器权限模型。另注：容器内没有 docker.sock，`docker exec` 只能在宿主机上跑，检测脚本本身也只在宿主机 systemd 下生效。

**验证卡单检测脚本（验检测逻辑，不碰生产库）**：用几 KB 的最小测试库，只建 `sessions`（`id/source/runtime_generation/runtime_revision/end_reason`）和 `session_admissions`（`seq/admission_id/target_session_id/owner_epoch/generation/status`）两张表，塞三类行——真卡单（unknown + 未结束）、`gen=rev+1` 的 terminal 正常会话、已结束却残留 unknown 的会话。断言只命中第一类。**绝不复制 1.1G 生产库到 scratch**：那是把分区写满、让“备份 state.db”那步报 `Errno 28` 的直接原因，磁盘就是这么被塞到 99% 的。

**验证自愈链路（端到端，在宿主机上）**：注入一条带完整字段的假卡单到真实库——`session_admissions` 有 NOT NULL（`request_id` 等）和自增主键 `seq`，`sessions` 有 `started_at` 等 NOT NULL；从一条现有 terminal admission 复制全部列、去掉 `seq`、改 `status='unknown'` 与 `target_session_id`，再配一条未结束的假 session。设 `HERMES_WATCHDOG_ALERT_TARGET=""` 避免测试时刷告警。跑完看日志的错误阶梯：`unsafe_control_path`（root 身份，未加 `--user hermes`）→ `session_read_only`（身份对了，但假会话缺 owner，`resolve_unknown_as_owner` 拒）。能降到 `session_read_only` 就证明 uid 修复生效——真卡单有合法 owner 才会真正结算，假会话到不了“结算成功”是正常的，别当失败。测试前后各快照一次未结束会话集合并 diff，断言原有会话零丢失；假卡单、测试备份、日志当场删净，备份目录指 scratch 之外并恢复到保留策略份数。

**root 0600 的备份库容器里读不到**（如 `watchdog_backups/*.bak`，属主 root、权限 600）：SSH 到宿主机用 root 读，别在容器内反复试 sqlite 连接（只会报 `unable to open database file`）。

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

### 新会话里接一句没头没尾的追问（「为啥最长才 10 分钟」）——按内容反查上一次对话

新开的 api/语音会话可能只有这一条消息，`sessions.json` 只是每会话的元数据（updated_at/token 数），查不到「上次说了什么」。真正的前文在 `state.db.messages`：按内容关键词、按 `timestamp` 倒序跨会话搜，命中的行会带 `session_id`，再去那个会话里看上下文。

```python
import sqlite3, time
c = sqlite3.connect('file:/opt/data/state.db?mode=ro', uri=True)
cut = time.time() - 6*3600                      # 先限时间窗，别全表扫 24MB 文本
for ts, sid, role, head in c.execute(
    "select timestamp, session_id, role, substr(content,1,300) from messages "
    "where timestamp > ? and content like ? order by timestamp desc limit 15", (cut, '%关键词%')):
    print(ts, sid, role, (head or '').replace('\n', ' '))
```

坑：① 关键词按用户原话里的词搜（中文带不带空格两种写法都试），搜不到就换数字/单位（`10 分钟` vs `10分钟` vs `十分钟`）；② 同一时间窗里会混进 `[CONTEXT COMPACTION — REFERENCE ONLY]` 摘要行和 tool 输出，用 `role in ('user','assistant')` 过滤；③ 上一次答复也可能是别的通道（语音、设备）说出、库里只有 `role='assistant'` 的空 content 行，这时以能找到的最近一条相关事实为准，别硬凑；④ 搜到主题后回到对应项目目录去核实事实，不要只凭会话片段答复。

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
