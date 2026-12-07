# 自审 Hermes 运行状态的证据源

审计「自己」（能力盘点、现有问题、进步方向）时，别凭印象，去固定的几个库与日志取数。全部只读。

## 证据源与结构

- `/opt/data/cron/executions.db`（sqlite，用 python3 的 `sqlite3` 模块读，便于就地聚合而不用手抄）
  - `executions`：`job_id`、`status`、`delivery_outcome`、`error`、`started_at`、`finished_at`。任务成功率从这里算。
  - `cron_incidents`：`job_id`、`state`、`failure_type`、`first_seen_at`、`last_seen_at`、`closed_at`、`error`、`output_path`。`state` 会出现 `completed` / `resolved` / `detected`；**只有 `detected` 且无 `closed_at` 的才是当前未闭环项**。
- `/opt/data/cron/jobs.json`：顶层是 dict，任务在 `jobs` 键下（list 与 dict 两种形态都要兼容）。看 `enabled`、`name`、`schedule`，统计「启用数 vs 已停用残留数」——残留只制造盘点噪声，不影响运行，但会喂出文档漂移。
- `/opt/data/cron/usage_audit.jsonl`：一行一次 cron 执行，字段 `ts`、`job_id`、`prompt_tokens`、`completion_tokens`、`total_tokens`、`model`、`duration_ms`、`error`。按 `job_id` 聚合立刻能看出成本集中在哪几个任务。
- `/opt/data/state/probe_state.jsonl`：一行一次探针，`ts` / `job` / `ok` / `detail`。tail 几行就能判定服务与内容链路当天是否全绿，别去翻历史。
- `/opt/data/logs/errors.log`：全量历史，**必须按日聚合后再下结论**。
- `/opt/data/logs/agent.log`：自身行为的主日志，是最好的「自我能力」证据源。
- `/opt/data/backups/workspace/backup.log`：每行 `OK` + 文件名 + `files=` + `size=` + `sha256=`。它只证明「生成了」，不证明「能恢复」。
- 磁盘：`du -sh` 扫 cache / logs / backups / workspace 四块排序即可，不要逐个目录钻。

## 从 agent.log 量自己（可复用取数模式）

- **工具失败分布**：先 `grep 'Tool <name> returned error'`，再 `sed 's/.*Tool \([a-z_]*\) returned error.*/\1/' | sort | uniq -c | sort -rn`。按工具计数远比总数有用：它直接指向该改的习惯（如 terminal 大量 exit -1 = 先猜后跑）。
- **单次调用重量**：行内 `API call #N: ... in= out= total= latency= cache=X/Y`。`in` 很大而 cache 命中接近 100%，说明整段上下文被反复重发、靠缓存续命；缓存一失效，成本与限流风险同时上来。
- **压缩与提示漂移**：`Compaction rebuilt a drifted system prompt (a -> b chars)` 表示配置改了但会话里存的是旧提示——这是「改完配置感觉没生效」的机制解释，可直接写进报告。
- **记忆写入失败**：`Tool memory returned error ... would put memory at A/B chars`。反复出现是批量写入方式的问题（一次塞太多条），不是容量不够。

## 判读规则

- 每个「问题」至少两个来源：一个计数 + 一条可读样本。只有计数没有样本，不写进报告。
- 计数必须带边界并分日（见 SKILL.md 规则 14），报全量 / 当日 / 首末时间戳。
- `status=completed` + `delivery_outcome=failed` 记为「产出丢失」，与「任务失败」分开统计，修复方向也不同（前者加投递兜底，后者修脚本）。
- `state=detected` 且明天同一时刻会原样再报的 incident，是「检查器好、闭环动作缺」——报告要指名缺的是哪个动作（改文档 / 停任务 / 补脚本），不要只写「有告警」。
- 备份、探针、脚本各只证明自己那一侧；「备份可恢复」「探针 ok = 内容正确」都要单独取证。
