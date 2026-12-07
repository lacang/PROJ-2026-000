# 把本地项目接成 Hermes MCP server

## 何时用
装了一个自带 MCP server 的本地工具（Python / Node），想让 Hermes 及同机其他 agent 直接调它的工具；或用户说「接进去」「试试能不能用」。

## 顺序

1. **先让项目本身跑通，再谈接线。** 建独立 venv、`pip install -e '.[mcp]'`（extras 名看 pyproject）、跑离线示例/自检。项目验证纪律见 `project-runtime-verification`。
2. **接线前用裸 stdio 握手枚举工具**，确认它真说 MCP、有哪些工具可用：
   - 进程按 `serve` 子命令起，具体参数看 `<工具> serve --help` 与 `mcp-config` 这类生成命令。
   - 依次发 `initialize` → `notifications/initialized` → `tools/list`。
   - **每个响应按 JSON-RPC `id` 匹配读取（`read_resp(want_id)`），不要「读一行算一个响应」。** 通知、日志、进度消息会和响应交错，按行读会卡在等一个不会按顺序到来的回复。
3. **改配置只走 `hermes config set`**，嵌套键用点号，数组/对象传 JSON 字符串：
   ```bash
   hermes config set mcp_servers.<name>.command '/abs/path/to/venv/bin/python3'
   hermes config set mcp_servers.<name>.args '["-m","<pkg>","--db","<db>","serve"]'
   hermes config set mcp_servers.<name>.env '{"SOME_FLAG":"true"}'
   ```
   - **config.yaml 是受保护文件，`patch`/`write_file` 一律被拒**（`Agent cannot modify security-sensitive configuration`）。别因为文件写不进就判定接不了。
   - 路径用绝对路径，指向项目自带 venv 的解释器，别用系统 python。
   - 改前备份：`cp -p $HERMES_HOME/config.yaml $HERMES_HOME/config.yaml.bak-mcp-<时间戳>`。
   - 凭据能不进配置就不进；必须的环境变量只放开关/路径，不放密钥值。
4. **验证三段**：`hermes config get mcp_servers.<name>.command` 回读；`hermes mcp list` 显示 enabled；`hermes mcp test <name>` 列出工具清单。三段都过才算配置层接好。
5. **告知用户新会话才生效**：MCP server 在会话启动时加载，当前正在跑的会话看不到新工具。交付时明说「配置层已通，新会话才能调用」，不要把「配置通过」说成「我现在已经能用了」。

## 坑
- **坑：把 `hermes mcp test` 通过当成「当前会话能调」。** 那是独立进程重新读配置的结果；当前 agent 的工具表在启动时就固定了。判据是新会话里真调一次工具。
- **坑：握手按行读响应卡住。** 见步骤 2，必须按 `id` 匹配。
- **坑：跳过 stdio 握手直接写配置。** 工具枚举不出来时你不知道该期望哪些工具，也没法判断 `mcp test` 列出的清单对不对。
- **坑：项目测试套件挂住就判它坏了。** 见 `project-runtime-verification` 的凭据类用例处理；计费/语音类测试阻塞是环境性，不是 MCP server 的问题。
