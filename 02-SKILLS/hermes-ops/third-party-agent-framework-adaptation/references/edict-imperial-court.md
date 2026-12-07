# edict（三省六部）适配细节

仓库 `cft0808/edict`，clone 到 `/opt/data/cache/scratch/edict_probe`。scratch 会清理，长期用要挪到持久目录。

## 看板独立运行（已验证）
- `dashboard/server.py` 纯标准库零依赖：`python3 dashboard/server.py --port <端口>`
- demo 数据在 `docker/demo_data/*.json`，拷进 `data/` 即见完整效果（旨意、奏折、流程链）。
- 7891 曾被残留进程占用，换端口；探活 `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:<端口>/` 应为 200。

## 关键接口（dashboard/server.py）
- GET `/api/live-status`、`/api/task-activity/<id>`、`/api/task-output/<id>`
- POST `/api/create-task`（下旨，起点 state=Taizi）、`/api/advance-state`、`/api/task-action`
- 任务存储 `data/tasks_source.json`；最终产出写文件后填入任务的 `output` 字段。

## 状态机
Taizi → Zhongshu → Menxia → Doing → Review → Done（原生还有 Assigned/Blocked/Cancelled，桥接时简化）。

## 角色提示词要点（桥接器 system prompt）
- 太子：接旨分拣，判断归属部门，一句话结论，≤80 字。
- 中书省：拟 3–5 步可执行方案，≤150 字。
- 门下省：指出 1 个风险 + 通过/驳回结论，≤100 字。
- 六部：产出实际交付物（不是「已完成」），中文完整内容。
- 都察院：复核结论，≤60 字。

## 本地 API 调用（已验证）
- 端点 `http://127.0.0.1:8642/v1/chat/completions`，model `hermes-agent`，Bearer 取 `.env` 的 `API_SERVER_KEY`。
- `max_tokens: 500`，`temperature: 0.6`，超时 45s + 失败重试一次。
- 实测 5 连发全部 200，单次 3–8 秒；`max_tokens=1200` 会卡住。

## 看板内置调度器（接管前必须中和）
- `dashboard/server.py` 有 `_periodic_scheduler_scan` 线程：每 120s 扫一次，把超过 180s 没进展的任务
  判为停滞，触发重试/升级/自动回滚（日志出现 `↩️ 太子调度自动回滚`）。
- 桥接器和它抢写 `data/tasks_source.json`：任务推到 Doing/Review 又被回滚，永远到不了 Done。
- 接管任务时在任务对象里写 `_scheduler`：`enabled=False`、`autoRollback=False`、
  `lastProgressAt=<now>`、`stallSince=None`。字段名以 `handle_scheduler_scan` / `_ensure_scheduler` 为准；
  停滞判定基准是 `lastProgressAt`，不是 `updatedAt`。`archived=True` 的任务两边都应跳过。

## 并发与清理
- 状态文件单写者：重跑前 `pgrep -af edict_hermes_bridge` 逐个 kill 干净，两个进程并发写互相冲掉进度。
- `pkill -f <脚本名>` 会匹配到执行它的 shell 命令行本身导致自杀（exit -15 / SIGTERM）；
  用 `pgrep -f ... | grep -v $$` 取 PID 再 kill，别用裸 `pkill -f`。
