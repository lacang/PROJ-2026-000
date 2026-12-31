# Hermes 运行时接线（Nexus 后端复用真实 Hermes）

Nexus 后端要把「工具 / 记忆 / 终端 / Docker / 后台任务」这五类能力接到 Hermes 真实运行时，而不是另建一套。下面是本机实测的路径、调用方式和坑。

## 运行时地图

- Hermes 根目录 `/opt/hermes`，解释器 `/opt/hermes/.venv/bin/python`（Nexus 自己也跑在这个 venv 里）。
- HERMES_HOME `/opt/data`：`AGENTS.md` 在根；记忆在 `/opt/data/memories/MEMORY.md`、`USER.md`（条目用 `§` 分隔，0600，旁带 `.lock`）；技能在 `/opt/data/skills/<分类>/<名>/SKILL.md`（`.archive/` 是归档，发现时要跳过）；配置 `/opt/data/config.yaml`（`mcp_servers` 在这里）。
- Hermes API Server：`http://127.0.0.1:8642`，key 在 `<本机凭据文件>` 的 `API_SERVER_KEY`（Bearer）。有用端点：`/v1/models`、`/v1/capabilities`、`/v1/toolsets`（工具集→具体工具名）、`/v1/skills`、`/v1/chat/completions`（服务端 agent，可当子智能体用）。
- 容器里没有 `/var/run/docker.sock`；宿主机是 `root@<服务器IP>`（`<SSH私钥路径>` 免密），宿主机 Docker 29.x。宿主机 `/opt/hermes-agent/data` ↔ 容器 `/opt/data` 是同一 bind mount，可用来放 Unix socket 共享文件。

## 工具动态发现（不要再维护静态清单）

在 Hermes venv 起子进程，用真实注册表枚举：

```python
import sys, importlib
sys.path.insert(0, '/opt/hermes')
importlib.import_module('tools.schemas')          # 加载内置+插件工具
from tools.registry import registry                  # 60+ 内置工具
for entry in registry.get_all_entries():
    d = registry.definition_for(entry.name)          # OpenAI 格式含 parameters JSON schema
    # 调用：registry.dispatch(name, args) -> str | dict
# MCP：会按 /opt/data/config.yaml 的 mcp_servers 拉起全部服务器并注册
from tools.mcp.manager import discover_mcp_tools
discover_mcp_tools()                                 # 实测 8-10 秒注册 380+ 个 mcp__server__tool
```

- 发现完用 `registry.get_all_tool_names()` 过滤 `mcp__` 前缀即可区分 native/mcp。
- 子进程必须设 `PYTHONPATH=/opt/hermes`、`HERMES_HOME=/opt/data`，cwd 用 `/opt/hermes`。
- **stdout 纪律**：导入会打 `Failed to load plugin ...` 等日志；脚本开头保存 `real_stdout=sys.stdout` 再把 `sys.stdout=sys.stderr`，最后只把 JSON 写到 real_stdout。
- 读工具参数 schema 用 `definition_for(name)`；`get_schema(name)` 只在拿不到定义时兜底。
- 只读工具白名单直通（read_file/search_files/skills_list/skill_view/session_search/web_search/web_extract 等）；其余含 MCP、terminal、write_file、patch、execute_code、browser、delegate_task、cronjob、memory 一律走审批，别按「看起来安全」放行 MCP。

## 记忆读写

- 直接读写上面三个真实文件，不建第二套库；读取不缓存（每次重算 SHA-256），这样短对话分身/换模型立刻看到同一份记忆。
- 追加时 MEMORY/USER 以 `\n§\n` 接条目，AGENTS.md 追加到末尾；写入前校验 owners/0600/非 symlink/大小上限，用 `fcntl.flock` 加锁 + 临时文件 `os.replace`。
- 写必须走审批：批准记录绑定写入前的文件 SHA-256（`expected_sha256`），执行时再比对，变了就拒；调用方要显式 `confirmed: true` 且过提权门禁。

## 宿主机受控 Docker/运维服务（host_manager）

- 仓库已带 `prototype/host_manager.py`（纯标准库、HMAC 签名 + nonce 防重放、持久化 SQLite 审计）。宿主机另起独立 systemd 服务，别在容器里自建宿主代理，别把 docker.sock 挂进容器/模型。
- 部署要点（unit 模板见 `templates/nexus-host-manager.service`）：
  - 把审过的 `host_manager.py` 拷到宿主 root 所有的独占目录（如 `/opt/nexus-host-manager/`、0644），用 `python3 -I` 启动；绝不用共享工作树里的文件以宿主权限跑。
  - `User=hermes`（宿主 uid 999 与容器同 uid）+ `SupplementaryGroups=docker`：这样它 `umask 077` 建的 socket（0600、owner 999）容器内同 uid 可直接 connect，key 文件也同 uid 可读；`ProtectSystem=strict` + `ReadWritePaths=<socket 目录> <db 目录>`。
  - 共享文件只能走宿主 `/opt/hermes-agent/data` ↔ 容器 `/opt/data`：socket 放 `/opt/hermes-agent/data/nexus-host-manager/nexus-host-manager.sock`（容器 `/opt/data/nexus-host-manager/nexus-host-manager.sock`，目录 0700 属 999）；key 为 64 位 hex、0600 属 999（容器 `<本机凭据文件>-host-manager.key`，宿主 python 生成、不回显）；DB 放宿主私有目录（如 `/var/lib/nexus-host-manager/`，0700）。
  - `NEXUS_HOST_MANAGER_ALLOW` 空格分隔完整工具名。先放纯只读：`ops_host_resources ops_host_processes ops_host_service_status docker_container_list docker_container_status docker_container_inspect docker_container_logs`；`ops_host_service_restart`、`docker_container_restart`、compose 一律别放。用 docker_container_* 必须 `NEXUS_HOST_CONTAINER=<精确名>`，service_* 必须 `NEXUS_HOST_SERVICE=<x.service>`，compose 必须 project+service。
  - 服务账号非 root 时 `journalctl -u` 读不了系统单元日志（实测报 insufficient permissions），`systemctl show` 和 docker 组下的 docker 命令正常；没有可信读日志授权就别开 `ops_host_service_logs`，开了只会 operation_failed。
  - 容器侧在 `.state/nexus-runtime.env`（600）补 `NEXUS_HOST_MANAGER_SOCKET`、`NEXUS_HOST_MANAGER_KEY_FILE`；要让 `ops_hermes_metrics` 的身份校验过，再加 `NEXUS_HERMES_CONTAINER_ID=<容器完整 ID>`（容器 hostname 须等于其前 12 位且 `/.dockerenv` 存在）。改 env 要重启 Nexus 才加载。

## hermes-bridge.json 策略与能力线取证

- `.state/hermes-bridge.json`（0600、非链接、属运行账号，缺省或无效即全拒绝）中的 `allow` 按工具的 target 分组：原生工具（skills_list/skill_view）和 `ops_hermes_metrics` 的 target 都是 `hermes`，`ops_executor_metrics` 是 `executor`，宿主/Docker 工具是 `host`。把 `ops_hermes_metrics` 写进 `executor` 会一直 unauthorized。`share_preamble` 保持 false，不提交没审过的 MCP。
- 策略每次请求重新读取并算进 digest：**改过策略（哪怕只加一条 allow）后，之前的 tested 回执全部作废**，能力接口会退回 「no successful current-policy receipt in last 15 minutes」。先把策略定稿，再做一遍取证，别边改边看。
- `GET /api/nexus/hermes-capability` 的 `capabilities` 各组按 `installed/loaded/bridged/authorized/tested` 汇报；`tested` 只认本进程最近 15 分钟内、当前策略 digest 下成功落盘的真实任务，只读 GET 不会产生记录。取证流程：`POST /api/login` 拿 csrf → `POST /api/nexus/hermes/calls`（body `{name,target,arguments,session_id,request_id}`，带 cookie 和 `x-nexus-csrf` 头，缺了 403 `csrf_failed`）提交一组只读调用（skills_list、skill_view、memory_read、workspace_list、ops_executor_metrics、ops_hermes_metrics、ops_host_resources、ops_host_processes、ops_host_service_status、docker_container_*），用 `GET /api/nexus/hermes/calls?session_id=<sid>` 核对每条 status/result，再读 capability 确认翻绿。写操作会停在 `waiting_confirmation`，验收时不要自动批准。
- 五根能力线按分组读：原生工具(native/skills)、记忆与工作区(memory/workspace)、服务器与宿主运维(executor/hermes/host)、Docker/Compose(docker/compose)、后台任务(delegate/background)。compose 未绑定 project/service、delegate 未配 `NEXUS_DELEGATE_PROVIDER/MODEL`、跨会话读写未配允许 session id，都是「未授权」而非故障，汇报要写清缺哪项配置。

## 持久化后台任务 + 子智能体

- 任务和事件落 `.state/background_jobs.sqlite3`（jobs / job_events 两表，WAL）。创建请求只写行，真实执行放在服务端 asyncio worker 里，App 或 SSE 断开不影响。
- 启动时恢复：`running` 的旧任务先标 `interrupted`，`resumable` 的重新入队，`queued` 直接跑。
- 子智能体可调 Hermes API `/v1/chat/completions`（带 `Authorization: Bearer $API_SERVER_KEY`，`X-Hermes-Session-Key` 关联会话），测试里注入假 runner 避免付费调用。
- 事件回传复用 Nexus 现有 events.db 事件流：映射成前端已认的 `task.status`/`task.completed`/`task.failed`/`task.cancelled`/`task.tool`，并额外以会话 id 为 task_id 发 `background.result`，重连可回放最终结果。

## 审批门禁与诊断

- 统一审批表放 `.state/hermes_runtime.sqlite3`（id/kind/target/payload/digest/status/...），批准端点复用 `device_ops_api._elevation_guard(request)`（它不是函数就返 403 `elevation_required`）；别新开一套 token。
- 诊断接口返回每条线 `installed/loaded/bridged/authorized/tested/state/detail/failed_reason`；同时保留旧 iOS 视图要的顶层布尔 `agents_md/tools/memory/skills/workspace/background`，别只改结构把 App 打挂。
- 测试：模块 import 时就读 `NEXUS_STATE_DIR`/`HERMES_HOME`，必须在 import 前设 temp 目录；Docker agent 测试用假 `docker` 脚本（`NEXUS_DOCKER_BIN`）配临时 socket/token/grants，不用真碰生产容器；测路由门禁用 `sys.modules["device_ops_api"]` 注入桩。
