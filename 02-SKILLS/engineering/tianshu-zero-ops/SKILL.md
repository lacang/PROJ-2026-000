---
name: tianshu-zero-ops
description: "天枢 Zero 掌机助手查测改"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [天枢, tianshu, Cardputer-Zero, 语音链路, doubao, 掌机]
    related_skills: [cardputer-zero-ops, full-capability-workflow, delegated-work-supervision]
---

# 天枢 Zero 掌机助手（运维与改造）

天枢是给主人用来「先商量、再派活」的聊天掌机（Cardputer Zero 上跑的 tianshu-zero-next），不是发一句办一句的派单终端。

## When to Use
- 主人提到天枢、掌机上的聊天/语音/界面、朗读断掉、方向键、派发/任务入口、钦天监移植
- 要查/测/改天枢的语音链路或界面，或者要派天枢的任务卡

## 立场规矩（先于一切技术步骤）
- 主人在掌机上抛想法、连着追加需求时 = 讨论，不是派单。顺序：复述需求清单 → 只读查 → 查到的实话念给他 → 给方案让他选 → 他拍板才派任务。
- 掌机上口头讲完的需求，动手前先整理成一条微信消息让他确认（POST `http://127.0.0.1:8652/send`，头 `X-Mirror-Token` 读 `<本机凭据文件>`，body `{"text": ...}`，回 `{"ok":true}` 才算发出）。他回一句再派。
- 屏幕只有 320×170：汇报只写结论和下一步，不列步骤不贴命令。
- 界面改造的硬口径（主人定的）：① 没文字输入的界面（菜单/列表/选项/结果页）方向键直接上下左右选，不用 FN 不用组合键；只有真正的文本输入框才保留 FN 层，失焦立刻收回。② 录音时长按分:秒显示，能超过 60 秒（3 分钟、5 分钟都行），不做固定短上限。③ 会停留很久的常驻页（信息屏各页、占卜/起卦页）角落必须放 WiFi、电量、时间，小字贴角、不抢主内容；设置这类短暂页不用加。状态取系统真实值（离线/无 WiFi 要有区别显示），不许画假值；各页共用一个绘制函数。

## 说人话时的词义（被骂三次才对上的坑）
- 主人说「服务器上跑的进程 / 任务」＝ 任务卡（DSH 派活、工程交接里的卡），不是 systemd 服务、不是 cron 定时任务。答成服务列表或 cron 列表会被骂。他问「还有哪些要跑」就是问还有哪些卡没派/没做完。
- 「蜂群」＝ 多张卡并发；但真机卡必须串行（同时抓屏/注入按键会互相打架，验收数据作废），能并行的只有不碰真机的服务器侧卡。
- 语音转写会有同音怪词：「发疯群」＝ 蜂群，「发份」「派群」同理。按音往项目黑话上对，别照字面理解或反问半天；真拿不准才一句反问。
- 派卡套路：在 `08_System/工程交接/` 写 `NN_任务卡_*.md`，再写 `/opt/data/scripts/dsh_chainNN.py`（background subprocess 调 `bash /opt/data/scripts/dsh_bridge.sh "读任务卡 X 并立刻执行…回执写到 Y"`，完事 POST `127.0.0.1:8652/send` 带 `X-Mirror-Token` 微信回报），用 terminal(background=True) 起；别用 nohup，工具会拒。
- 需求单：`09_Projects/掌机相机钦天监/需求单-天枢Zero改造-20261222.md`（12 条）。0.4.21 已交付 10 条；未做两条：空闲切信息屏要 3 分钟（代码 `IDLE_INFO_DEFAULT=75`，选项最大 120）、朗读歌词式高亮跟读（代码里没有）。
- 2026-12-22 爸爸定：语音链路（文字聊天自动朗读 + 实时半双工）是 P0，持续投资源，只许快和稳，声线不动。
- 2026-12-22 爸爸定：小海豚 ZeroSub 定格在 `0.18.18-community3` 功能版，橙黄+海豚版已回滚，不再做可爱化。

## 代码与通路地图
- 源码仓：GitHub `lacang/PROJ-2026-116`，主文件 `zero.py`（设备 UI/语音拼接）、`speech.py`（服务端语音工作进程）、`gateway.py`（服务端强制命令入口）。**没有单一「当前源码」路径**：`/opt/data/tianshu-116` 可能停在旧版（0.4.8）；活跃开发在 `/opt/data/tianshu-116-work/worktrees/<分支>`（`feat_ui-0.4.16`、`dsh_qintian` 等）。动手前先对齐版本，见「已查实的坑」。
- 设备：`ssh zero`（`admin@100.92.67.38`，key `<本机凭据文件>/id_zero`）。安装包 `tianshu-zero-next`；主程序 `/usr/bin/tianshu-next`，辅助模块 `/usr/lib/tianshu-next/`（`ui.py`、`console43.py`、`pinyin.py`），配置 `~/.config/tianshu-next/`（`threads.json` 是会话历史）。
- 服务端：宿主机 `ssh -i <SSH私钥路径> root@<服务器IP>`，代码在 `/opt/tianshu/`。设备用 `tianshu@100.85.55.62` 的 SSH 强制命令进来，实际执行 `sudo -n /usr/bin/python3 -I /opt/tianshu/gateway.py`（`gateway.py` 本身不可执行，要测就得照这个命令行跑）。
- 语音进程用 `/opt/c152-bridge/.venv/bin/python -I /opt/tianshu/speech.py`，豆包封装在 `/opt/c152-bridge/c152_bridge/doubao_voice.py`（`DoubaoDuplex`）。语音一类的 rpc 有 `/run/tianshu-speech.lock` 串行锁，等 2.5 秒拿不到就回「服务正忙」。
- 后台 DSH 任务卡会直接改 `/opt/tianshu`（看 `ls -lt /opt/tianshu` 的 mtime 和 `ps aux | grep 'dsh headless'`）。测线上进程前先看一眼有没有人在改，避免把别人的中间态当结论。
- 2026-12-22 起设备与生产服务端同步到 **0.4.21**（非阻塞实时交互：不丢话/打断/纠偏/taskd 长任务）。生产多了一个 systemd 服务 `tianshu-taskd`（`/opt/tianshu/taskd.py`，socket `/run/tianshu-task.sock` 600、DB `/var/lib/tianshu/tasks.db` 600，清旧事件=停服务删 DB+socket 再起）。`speech.py` 不是常驻服务，由 `gateway.py` 每次连接 `os.execv` 启动，所以部署它几乎零影响窗口。部署前备份 `/opt/tianshu.bak-<日期>-<旧版本>/`。设备端与服务端协议版本必须同步升（v2 控制帧），只升一边真机就哑。
- 声线定案（2026-12-22 爸爸定）：音色/语速固定现版不再调，语音任务只许修延迟、断读、杂音、音量。
- 远端与发布：gh token 在 `<本机凭据文件>`（lacang，scope repo，**缺 workflow 权限**——仓库含 `.github/workflows` 时要临时 deploy key 推）；推送用 `GH_TOKEN=$(cat <本机凭据文件>)`，别把 token 写进 `.git/config`。天枢 release 挂 deb+SHA256SUMS，旧 main 先打 tag 保回滚。

## 语音实时对话纪律（最高优先级）
- 语音轮里**禁止先调工具再开口**：先出声，不沉默超过 2 秒；不许「嗯 / 我去查」之后就调工具没影。
- 每句话都要有内容：要么答，要么接话继续聊。要查的当场说「我去查，大概几分钟，你先说别的」，然后不影响对话。
- 语音轮里任何工具、后台、派活一律异步：说了就丢后台，不占语音输出；查完用一句「查到了，是」插回来，不等工具跑完才说话。
- 超过 10 秒的活不留在语音轮里等；能并的工具调用并一次，能免的查证直接免。
- 主人插话、改口径、骂人时先接话，工具全往后排；不许拿「正在查」当不说话的理由。问「听见没有 / 在不在」先答在。
- 主人要「ChatGPT 语音那种边聊边查」的体感：先答一句人话，再后台查，回来补一句结论。

## 读主人在 Zero 上说了什么（「我刚在 Zero 上跟你说的」）
- 主语是「Zero 上面发的」= 去读设备 `~/.config/tianshu-next/threads.json`（`ssh zero`），不是 `session_search`、不是微信历史。
- 结构：顶层 threads 列表，每条有 `agent` 字段（`hermes` 是主对话线程，空的是快速/无 agent 会话）、`turns`、`draft`、`date`；每个 turn 的键是 `q`（用户原话）/`a`（回复）/`state`（如「未收到回答」「已停止接收」）/`voice`，不是 role/content，按 q/a 解析。**语音没发出去的草稿在 `draft` 字段里，不在 turns 中**——只抽 turns 会漏掉他最新说的那条，必须连草稿一起抽。
- 用 python 拉下来按线程抽全部 user 消息（rsync/scp 到 scratch 再解析，别在设备上跑粗 grep），把长语音里逐句的抱怨整理成编号清单再发回微信让他确认；他骂「你他妈去读一下」时先给一句「在读」再发清单。
- 同一份文件里的抱怨就是后续任务卡的原始需求：整理清单时顺手把每条标成 语音交互 / 界面 / 派单规矩 三类，派卡直接照着抄。

## 语音链路排障法（先量再改）
- 事后追查类问题（「刚才 X 点设备忽然自己说话 / 语音断了」）不走复现，走四层取证：gateway.log 的 `tianshu:voice:main` → `state.db` 的 messages → 宿主机 `/var/lib/tianshu/tasks.db` → auth.log 的 gateway.py 连接时刻，见 `references/voice-session-forensics.md`。
- 主人说「说话好卡」先分层量，别先怪设备：`agent.log` 的 `[tianshu:voice:main] conversation turn` → `response ready … time=Xs api_calls=N`，再看该轮 API call 的 `in=` token、`cache=` 命中、`latency=`。实测普通轮 2.9s 里模型首 token 占 1.4~2.9s、每轮输入 3.8 万 token（缓存命中 3.5 万）；设备侧转写回传 0.19s、Ctrl→首帧 0.8s、TTS 首音 0.4~0.7s。大头是每轮全量系统提示（核心提示＋技能目录＋记忆），不是设备上下文；压延迟第一手段是给语音通道裁系统提示（改 config 要重启网关才生效，写回执标「待主会话执行」，别自己重启）。工具轮 5~14s 另算。
1. `ssh zero` 看实装版本：`dpkg -l | grep tianshu`，读 `/usr/bin/tianshu-next` 的 `speak()` / `tts_parts` / `tts_batches`，确认走的是哪条 op（老版 `tts`，新版 `tts_stream`）。
2. 直接拿主人在抱怨的那条消息当测试文本：设备 `~/.config/tianshu-next/threads.json` 里的 turns，写个小脚本 pull 到 `/tmp/long_msgs.json`。
3. 在宿主机按设备同样的切分函数跑 `tts_stream`，按 `bytes/48000` 换音频秒数计时长；单段跑一遍、整批跑一遍、边界探针跑一遍（见 `references/voice-chain-repro.md`）。要主人亲耳听、或验设备整条链路，用 `scripts/tts_real_device_test.py` 拷到掌机后台重放（同一条 `speak()` 路径，真出声音）。
4. 报错只给泛化文案（设备侧「朗读失败 · F4 重试」/服务端 `emit(error=...)`），要看真错误必须直接调 `speech.py` 里的 `stream_tts` 等价逻辑，把异常原样打出来。

### 查「语音/TTS 现在什么情况」——只读盘点，五处看
- 先分两条通道：主线天枢 Zero 实时语音（设备 → `/opt/tianshu/speech.py` → 豆包）和旧语音桥 `/opt/data/scripts/voice_relay.py`（8097，faster-whisper + edge-tts），旧 relay 日志不动不代表主线停摆。
- 最新进展通常在专项工作区 `/opt/data/tianshu-116-work/voice-p0-*/`（README、reports、release、locks/device.log），不在 05_Reports；真机实装以 `dpkg -l tianshu-zero-next` 和 `/usr/lib/tianshu-next/console43.py` 的 `hot_mic = False` 为准。
- 47A 提示瘦身补丁靠 `/run/hermes-service/gateway-default/run` 的 `PYTHONPATH` 注入，**网关重启/容器重建会重建 run、补丁静默丢失**；验证生效看 state.db `system_prompts` 里 prompt JSON 的 `tools` 个数（19=没生效，约 10=生效），不是看 config.yaml。恢复用 `card47a_apply_gateway_patch.sh`，要挑空闲窗口。
- 完整命令、延迟拆账口径和汇报格式见 `references/voice-status-audit.md`。

### 出语音卡顿 / 哒哒声——先看播放缓冲和分片，别动 Hermes 的 TTS
- 主线天枢语音不经过 Hermes 的 `tts.provider`（piper-cn / edge-cli），改 `config.yaml` 或 `apps/tts-piper-cn/synth.sh` 对掌机出声没用；只查设备实装文件和线上 `/opt/tianshu`，别拿 `/opt/data/tianshu-116` 旧树当现状。
- 实时通话的缓冲实量 = 起播预缓冲（`DEFAULT_PREBUFFER_MS` 80ms），播放循环按实时节拍写，**只调大 aplay 的 `-B` 不起作用**；要加余量调预缓冲或去掉节拍写入。自动朗读那路 aplay 没带 `-B/-F`、不按节拍，缓冲反而更宽。
- 设备丢弃 aplay stderr、`underruns` 计数从不自增，gateway/agent 日志也没有 TTS 分片/欠载记录 → 只能报「代码结构风险」，不许把代码推断写成日志证据；豆包 24k 与 aplay 24k 一致，PipeWire 升 48k 是唯一一次重采样，不存在重复处理。
- 参数表、首块 6 字/2 字门槛的服务端切分、最小改动（预缓冲 80→250、首块 6→12）与汇报口径见 `references/voice-playback-stutter.md`。

### 设备报「录音电平过低」/ 说话没反应——先量电平，再谈接线
- 这句是软件阈值判出来的（`zero.py` 的 retry 条件：片段 `rms.max() < 80` 且 `< 2×median`，或 `peak < 24`），不等于麦克风坏。先量再拆机。
- 三步量法：① `ssh zero` 上 `export XDG_RUNTIME_DIR=/run/user/$(id -u); pactl info | grep 'Default Source'`——必须是 `alsa_input.platform-sound.stereo-fallback`，变成 `*.monitor`（如 `tianshu_ta38_sink.monitor`、`auto_null.monitor`）时 `arecord` 的 default 设备录出来全是零，用 `pactl set-default-source alsa_input.platform-sound.stereo-fallback` 改回（设备重启后可能再跳，要复查）；② `arecord -q -t raw -f S16_LE -r 16000 -c 1 -d 1 /tmp/g.raw` 后在设备上用 python 算 peak/rms，peak 个位数、rms 十几 = 只有底噪；③ 停掉用户级 pipewire 后用 `-D plughw:1,0` 直录声卡（card 1 = ES8389Audio，card 0 是 vc4hdmi；PipeWire 持卡时直录报「设备或资源忙」）。
- 判读坑：直录开头 100ms 的 32767 冲激是 codec 上电 pop，之后掉到个位数仍是没信号；要持续 rms 几百以上才算麦活着。`amixer -c 1` 的 `ADC MUX` 0 是麦克风（有底噪），1 绝对零，别设成 1。
- **把默认录音源改回真麦克风后必须验回声自激**：设备没有回声消除，喇叭里的 TTS 会被刚修好的麦克风收回去 → 自问自答、一打开 App 就哇啦哇啦说个没完。修麦克风与播放期硬静音/冷却是一对，只改 source 不算完（根治在 `console43.py` 的 `hot_mic=False` + 播放期静音/冷却，查设备现状时 grep 这一行）；收尾要真开 App 验三步：不管它时安静、说一句得到一问一答、说完自己停。临时止声：`ssh zero 'kill <tianshu-next pid>'`（APPLaunch 拉起的 `/usr/bin/tianshu-next`，退出回桌面），不要动常驻服务。
- 完整命令、停止/恢复 pipewire 的步骤与判读表见 `references/mic-level-diagnosis.md`。

### 每句回复都成了「已派后台，好了叫你。任务 xxx」——空闲压缩把语音回合掐成派单循环

- 现场：设备上每说一句（常是「喂」「你好」）回的永远是同一句「已派后台，好了叫你。任务 xxx」，taskd 任务每 ~12 秒多一条且多停在 pending，看着在派活其实一句没处理。
- **这句不是模型说的**：来自宿主机语音桥的 `receipt_message()`（`/opt/tianshu/voice_task.py`，grep「已派后台」必中）——语音回合被判失败后它建 taskd 任务并把回执念出来，再由设备 TTS 读给主人听。所以 `state.db` 的 assistant 行里 grep 不到「已派后台」，不能拿「库里没这句」判它没发生；要看的 assistant 行内容是 `Your request was not processed. Send it again…` 这种中止占位。
- 根因链：语音会话固定 `tianshu:voice:main`，光系统提示＋记忆＋技能目录基础上下文就 3 万多 token；会话空闲 ≥15 分钟后第一句话会在回合开头触发 idle compaction，阻塞超过设备 10 秒超时窗 → 设备先断（`SSE client disconnected; interrupted agent task`）→ 回合被中止、留一条「未处理」占位 → 语音桥把这当失败，改走 taskd 派活并念回执 → **设备麦克风把回执听进去当成新一句话送回** → 再压再断。
- 查证三处：该会话最近 assistant 行内容；`gateway.log`/`agent.log` 该会话同时段的 `compression` 与 `SSE client disconnected`；`tasks.db` 里 `created_at` 间隔与 prompt 是否都是「你好」类短句。
- 修法三件事都要做（服务器侧）：① 备份该会话 `messages` 为 JSON 到 scratch 后**整会话全删**、`sessions.message_count=0`（保留 session 行；FTS 由触发器自动同步，不用手清；`sessions` 表没有 `updated_at` 列）。只删脏轮不够——残留的旧 assistant 行会让下一句回复接着提旧事；② `config.yaml` 顶层写 `platforms.api_server.channel_overrides["tianshu:voice:main"].idle_compact_after_seconds: 0`，并用 `load_gateway_config` + `_get_channel_override(cfg, Platform.API_SERVER, 'tianshu:voice:main')` 回读确认有值；③ 延迟重启网关（`sh /opt/data/scripts/restart_gateway.sh 15`，别再内联 `&`/nohup，工具会拒），看 `gateway-starts.log` 多一行。
- 配置只能消掉「空闲自动压」。模型对「关于语音链路/状态」这类问题仍可能自己决定调工具，同样会走 taskd 派活；那类看 tasks.db 的 prompt 与来源，按 `voice_task.py` 的触发条件走，不靠改提示词猜。
- **只改配置 + 重启网关不够，环路会靠任务通知续命**：清会话、关空闲压缩、重启网关后若设备仍不对，先查 `state.db` 里语音会话的最新 user 行是不是「后台任务完成」「已派后台」这类**设备 TTS 自己的话被麦克风又录回去**（设备无回声消除）；再查 `tasks.db` 里旧任务（`state` / `delivered` / `speak_pending`），确认没有排着队要念的通知。残留通知不清，语音会话每句都会当成新指令去调工具、超预算、再派活。收尾顺序：停回声源（清 taskd 旧任务/未念通知）→ 再清一次脏会话 → 再看日志有没有新的 escalation。
- 根治在服务端 `speech.py`：语音轮强制「先出声、不先调工具」（工具一律异步），不靠提示词约束模型。此改动已部署到 `<服务器IP>:/opt/tianshu`（改前备份 `/opt/tianshu.bak-*`），真机注入按键＋注入麦克风验过一轮（出字 48 字、8.82 秒读完、无报错无断连，设备 APPLaunch 自动拉起）；回执 `08_System/工程交接/28_天枢语音断读修复_回执_20261222.md`。注入验收不等于真人手按，仍要请主人按 F7 亲耳确认。

### 后台任务完成会不会回来说 / 主界面留不留文字（架构现状）
- 服务端已经有播报：`/opt/tianshu/voice_runtime.py` 的 `on_task_event` 接 `task.completed/failed/cancelled/interrupted`，用事件 `payload.result_text` 拼「后台任务完成了：…」，走 `_offer_notice`（空闲立刻念，忙就排队 `_pending_notices`，不丢），同时 `emit(notice="后台任务：<摘要>")`。
- **主界面不做任何展示**：只有通话界面 `console43.py` 处理 `task_event`/`notice`（存 `_remember_spoken` 做回声防护）；主界面 `/usr/bin/tianshu-next`（明文 Python 脚本，可直接 grep）里 `task_event`/`notice` 命中为 0 → 后台任务完成只听见语音那一句，主界面不显示文字、不写进 `threads.json`，没听见就丢。
- 主人问「有没有查完自动播报、结果留在主页面」：答现在只有语音播报那一层，主界面落一条常驻消息这条没有；服务端事件与 `result_text` 已齐，要做得改主界面接 `notice`/`task_event` 并把结果追加成一条常驻 turn（约一张卡的活）。
- 查 taskd 后台任务现状：宿主机用 `python3` 读 `/var/lib/tianshu/tasks.db` 的 `tasks` 表（`state`、`prompt`、`output`、`created_at`、`updated_at`），别用 `sqlite3` 命令（常没装，会静默空输出）。

## 天枢 Nexus Web 面板与口令
- 主人问「天枢访问口令」＝ 天枢 Nexus Web/App 面板登录口令：读 `<本机凭据文件>`（600），只在私聊发。
- 入口 `http://<服务器IP>/nexus/` 或 `https://<服务器IP>:8082/nexus/`（nginx 反代到容器 `172.17.0.2:3095`）；与掌机语音/网关的口令无关。

## 已查实的坑
- **改之前先对齐版本**：拿设备 `/usr/bin/tianshu-next` 的字节数 / md5 / 内嵌版本号（`grep -o '0\.[0-9]*\.[0-9]*'`、`dpkg -l | grep tianshu`）跟本地比对，`ls -lt /opt/data/tianshu-116-work/worktrees` 取 mtime 最新、`zero.py` 字节数一致的那棵，只改它。旧树里查到的缺陷（`text[:240]`、非流式 `tts`）设备上可能早就修过了——先 grep 设备上的 `/usr/bin/tianshu-next`（明文 Python 脚本）确认现状再下结论，别把旧树当现状；万一改错树立刻 `git checkout -- <file>` 收回，别把旧树的小修补留成噪音。
- 老版路径 `speech.py` 里 `op == "tts"` 有 `text[:240]` 硬切；新版走 `tts_stream`（0.4.16 的 `zero.py` 已有 `tts_parts`/`tts_batches`，先短句后 120 字、按批发 `tts_stream`）。查的是哪条路先确定，另一条路上的截断不算数。
- 主人催「太慢了」时先一句短话认下、给下一步（≤1 分钟），再继续查；长沉默查证比答案晚到更招骂。
- 豆包实时语音单个会话累计合成约 60 秒音频后必报 `55000000`（phase=tts_submission），之后这次会话的剩余文本全丢。不是账号额度、不是单条文本长度、不是响应条数上限：单条 500 字一样在 ~70 秒时报错；16 段短句（累计 29 秒）全过；报错后新开会话立刻能接着读。所以把长回复切成小段（`tts_parts`）解决不了，必须**按累计音频时长（~45 秒留余量）轮换 Doubao 会话**，并把 55000000 当可重试（重连继续读而不是终止）。
- 设备 `speak()` 是一条常开的 `aplay` 管道把多批音频串起来读，轮换会话时不要关 aplay，听感才不断。
- 设备 ssh 登录会打印一行「SSH may not work until a valid user has been set up」，是 banner，不是失败。设备登录也可用 askpass：`SSH_ASKPASS=/opt/data/cache/scratch/ap_zero.sh SSH_ASKPASS_REQUIRE=force setsid -w ssh admin@100.92.67.38 ...`。
- 测长语音要在宿主机跑（设备只管播放），别把测试塞进主会话前台。
- 掌机只有 352 MB 内存：验收脚本在设备上读 30 MB 监听日志会触发 OOM、设备异常重启；分析放宿主机，设备上只留轻量采集。
- 验收常用 uinput 注入同键码代替手按，样本 PCM 经 memfd 喂麦克风代替真人说话——报告里要写明这两项不算真人验收。同理，用 `scripts/tts_real_device_test.py` 重放同一套 `speak()` 路径是真机播放验收，但没按 F4，也不是真人按键验收：报告要写清口径，并请主人听完回一句「有没有读完、中间断没断」。
- 远程后台起设备脚本别写 `ssh zero "nohup … & sleep 3; cat log"`：ssh 会等通道关闭而挂到超时（进程其实已经起来了）。用 `setsid nohup … > log 2>&1 < /dev/null &` 单独起，下一轮再 `ssh zero "cat log; pgrep -af …"` 读进度。

- 答版本「最新吗」一律三列对照（仓库+commit、设备装包、线上部署），按修复内容比新旧，别按版本号大小讲（2026-12-22 说反两次）。
- 录音「电平过低」先直录声卡取证：绕过系统音频直读 device 看原始电平（2026-12-22 实测麦克风电平时约 10、只有一个冲激，同时发现默认 source 被指到虚拟监听口），带数字再下结论。
- 语音会话堆到 3 万 token 后，闲置再开口会在轮次开头做空闲压缩卡 10 秒以上并被超时升级成「已派后台」；语音轮先出声、别先调工具，必要时关空闲压缩。

## 复盘教训（2026-12-23）

- **改音频链路必回归自激**：动麦克风、默认录音源、半双工、冷却参数后，必测「播放期录音电平为 0」和「60 分钟真机连续通话零自激」；曾因恢复真麦克风而 hot_mic 打开，天枢自己听自己说个不停。
- **设备发版必写四段**：已修、未修、要不要退出重开 App、谁验真机听感；不许用「已修复」盖住没修的问题。
