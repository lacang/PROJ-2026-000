# C152 语音链路只读诊断配方

用途：用户给出一段真机语音证据（turn_id、事件序列、现场确认听到回复），要求「只读协查」时，按下面顺序做，不改配置、不重启、不产生付费调用。

## 1. 先确认真正的所有权服务
- C152 当前语音链路 = `c152-bridge.service` + `c152-feiyu-gateway.service`。先 `systemctl is-active` 两个服务，再 `journalctl -u c152-bridge.service ...`。
- 不要碰 `xiaozhi-server.service`（线整体废弃），也不要把僵死的 3081 `dsh --profile c152-feiyu-lab` 当成当前链路——它绑 127.0.0.1、无对外入口。
- Bridge 的**会话/轮次事件**全走 stdout → journal（`journalctl -u c152-bridge.service`）；别去 `/opt/c152-bridge` 找这类 log 文件。
- **但设备遥测 obs 流另落在 `/var/lib/c152-bridge/logs/bridge-events.log`（轮转 max_mb=5）**，包含 mode.set / listen.* / BUTTON_A / FACE_INIT / C152_BOOT / HB 等事件。查模式切换、麦克风、黑屏、断连必须以它为准，journal 里窗口内往往没有这些协议事件。`/var/log/xiaozhi-server/bridge.log` 是 hermes-mcp 噪声且含 token，不是 C152 事件源。六类只读协查配方见 `references/device-fault-forensics.md`。

## 2. 按 turn_id 在 journal 里对事件
- 用 `journalctl -u c152-bridge.service --no-pager | grep <turn_id>` 找到该轮全部事件。
- 典型链：`session.ready` → `turn.accepted`（录音时长/回调数/上行队列）→ `asr.final` → `tts.start` → `tts.end` → `turn.completed` → `speaker_started` / `speaker_drained`。
- 时间戳相减得到阶段耗时（如 `asr.final` → `tts.start`）。**没有耗时打点就明说无法归因，不要猜「大头在 TTS 建连/关闭语音」当成结论。**

## 3. 读源码确认路由，不靠猜
- 主逻辑 `/opt/c152-bridge/c152_bridge/app.py`（`run_turn` / `brain_answer` / SQLite `conversation_memory`）；provider 在 `providers.py`。
- 路由映射：`hermes→OpenAIChat("HERMES")`、`companion→OpenAIChat("HUNYUAN")`、`feiyu→FeiyuGatewayChat`（失败回退 `DSHHeadlessChat`）。
- journal 里通常只有 capture/audio/event/playback 设备事件，**没有 mode / model 别名 / 阶段耗时字段**——推断出的路由要标「推断，未直接读到」，不要写成事实。

## 4. 查生产进程到底注入了什么
- 取 Bridge MainPID，读 `/proc/<pid>/environ`（只列变量名，不打印值）。
- 只看到 `FEIYU_GATEWAY_URL` 而无 `HERMES_*` / `HUNYUAN_*`，说明生产只接通大肥鱼；另外两种模式「配置存在但不可用」。
- `/etc/c152-bridge/bridge.env` 与 `doubao.env` 只读键名，密钥值不读、不写日志、不进仓库。

## 5. 严守无付费边界
- 只做配置检查、连通性或模型列表检查；**不发起聊天、语音合成等生成请求**。用户明确「不要为了省钱强行缩短回答」，但更不许为了验证而乱花钱。
- 密钥值不得输出、写入日志或仓库；转写和回复正文同样不读不回传。

## 6. 补脱敏耗时日志（用户要求「补耗时日志、别再无法归因」时）
- 在 `run_turn` 链路的三个点用 `time.monotonic()` 打点：大脑请求前后（`brain_answer`）、TTS 建连前后（`voice.connect()`）、首包前后（`voice.speak_text()`）。三处日志只记 `turn_id`、阶段名、耗时毫秒、model 别名；**绝不记转写、回复正文、speak_text 内容、密钥**。
- 打点只加 `LOG.info`，不改路由、不改配置；改完先备份原文件、`py_compile` 通过，再只重启 `c152-bridge.service`，journal 里确认能读到新 `timing` 行。
- 校验接通不靠日志猜：从 env 读 key 打 `<base_url>/models` 列模型（无生成费用），再看启动日志 `provider_ready mode=<feiyu|hermes|companion> ok=True` 三行齐全，才算三路就绪。
- 嵌套引号的远端 Python 一律写临时脚本传过去执行后删除，别用 here-doc 套 here-doc（bash 会吃掉引号报 syntax error）；密钥值类 env 只报长度不报值。

## 7. 回报结构
- 实际路由与模型名（推断要标注）、各阶段耗时与无法归因的部分、三模式「接通/未验收」状态、改了什么（通常「什么都没改」）、是否重启（通常「没有」）、未解决项、明确说明「未进行付费生成测试」。
