# 天枢语音会话取证（「刚才 X 点设备为什么自己说话 / 语音断了」）

主人问「刚才设备忽然开口念了一句」「怎么忽然不回了」这类事后追查，按下面四层翻，别先动 TTS 复现。

## 先定通道
天枢语音对话走 Hermes 的 api_server 平台，会话 id 固定 `tianshu:voice:main`（网关日志里 `session=agent:main:api_server:dm:tianshu:voice:main`），不是微信会话、不在 session_search 的常用入口里。先 grep `/opt/data/logs/gateway.log` 里带 `tianshu:voice:main` 的行。

## 四层证据
1. 网关层 `/opt/data/logs/gateway.log`：
   - `inbound message: platform=api_server ... chat=tianshu:voice:main msg_len=N` = 设备送来一句话（附时间）。
   - `response ready: platform=api_server chat=tianshu:voice:main ... response=N chars` = 回了多少字。
   - `SSE client disconnected; interrupted agent task` 配 `agent.log` 的 `Turn ended: reason=interrupted_by_user` = 设备端断开连接导致的客户端中断，不是模型/服务报错；这类行成片出现说明设备在反复断连重连。
   - `agent.log` 同时段 `agent.conversation_compression: context compression started: session=tianshu:voice:main` = 空闲触发的上下文压缩，只是背景事件，不等于设备开口的原因。
2. 会话内容 `/opt/data/state.db`：`messages` 表，`session_id='tianshu:voice:main'`，列 `timestamp` 是 unix 浮点秒（没有 created_at 列），`role`、`content`。assistant 行可能是空串；`Operation interrupted: waiting for model response` 是中断占位行，不是模型回答。用 python sqlite3 按 timestamp 排序打印，别用 LIKE 猜内容。
3. 宿主机任务 `ssh -i <SSH私钥路径> root@<服务器IP>` 上的 `/var/lib/tianshu/tasks.db`：表 `tasks`（prompt / result_text / state / created_at）和 `task_events`（type / payload_json / created_at），`created_at` 也是 unix 浮点秒。voice 来源的任务 title 带「后台任务：」。
4. 连接时刻：宿主机 `/var/log/auth.log` 里 `tianshu : PWD=/var/lib/tianshu ; USER=root ; COMMAND=/usr/bin/python3 -I /opt/tianshu/gateway.py` 的 sudo 行，就是设备每次连进来执行 gateway.py 的时刻。

## 语音回合被压缩掐断 → 派单循环

另一类现象：设备每回合回的都是一句「已派后台，好了叫你。任务 xxx」，任务不断新增。它跟「设备自己开口」不是同一种病，但取证入口还是上面四层。

- **回执那句话是宿主机语音桥发的，不是模型生成。** `grep -rn '已派后台' /opt/tianshu/*.py` → `voice_task.py` 的 `receipt_message()`；语音回合失败（占位内容 `Your request was not processed. Send it again…`）时 `voice_runtime` 会建 taskd 任务并把这个回执读出来，设备 TTS 念给主人听。`messages` 表里找不到这句话是正常的。
- **设备会把回执再送回来。** 回执被设备麦克风拾进下一轮，用户端 ASR 出来是一句「你好」类短话，于是每 10 秒多一条输入、多一个任务。
- **掐断点在空闲压缩。** `agent.log` 里该 session 的 `context compression / idle compaction started` 紧挨着 `SSE client disconnected; interrupted agent task`，且正好发生在设备 reconnect 后的第一句话——不是模型崩，也不是 TTS 故障。
- **单据链**：`tasks.db` 的 `tasks.created_at` 间隔≈12 秒、state 多为 pending、prompt 是短话；`task_events` 里 create 事件与 auth.log 的连接时刻能对上。
- **处置**（三处齐做，缺一处还会复发）：
  1. 备份后清空该会话 messages（`messages` 表 `session_id='tianshu:voice:main'`，`timestamp` 是 unix 浮点秒）并把 `sessions.message_count` 置 0——历史太长是压缩被触发的燃料；
  2. `platforms.api_server.channel_overrides` 里给 `tianshu:voice:main` 单独写 `idle_compact_after_seconds: 0`（走 python 原地改 config.yaml，别用 patch 工具——config.yaml 受保护），回读 `_get_channel_override(load_gateway_config(), Platform.API_SERVER, 'tianshu:voice:main')` 验值；
  3. 延迟重启网关，回读 `gateway-starts.log` 与 PID。

## 判读口径
- 「设备自己开口」先分清是 TTS 读了一段文本（对照第 2 步前后的 assistant 内容、第 3 步的 result_text），还是设备本地提示音：本地文案在 `/opt/tianshu/*.py` 和 `/opt/data/tianshu-116/zero.py` 的 `say()` 里，grep 那句原文能确认是不是本地的。
- 翻完四层仍对不上来源就直说没确认、下一步查什么、多久回；别把「自动朗读」之类没验过的猜测当结论。
- 这类查证要翻四五个地方，语音轮里先一句结论（「不是我发的测试，我去查」）再查，别连跑一串命令才出声。
