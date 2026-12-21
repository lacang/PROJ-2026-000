# 天枢部署拓扑与真机通道

## 语音链路地图（F7 通话 / Fn 听写 / F4 朗读）

- 设备端 `zero.py` 经 `gateway.py` 调服务端 `/opt/tianshu/speech.py`；`speech.py` 从 `/opt/c152-bridge/c152_bridge/doubao_voice.py` 导入 `DoubaoDuplex`（所以宿主机服务端探针必须用 `/opt/c152-bridge/.venv/bin/python`），key 读 `/etc/c152-bridge/doubao.env` 的 `DOUBAO_API_KEY`，Hermes 地址读 `/etc/c152-bridge/bridge.env` 的 `HERMES_BASE_URL`/`HERMES_API_KEY`，并设 `C152_WEIXIN_NOTIFY=0`。
- 三种语音形态：① F7 通话 = 火山实时双工（DoubaoDuplex，`--dialogue` 模式，每次通话由 `gateway.py` execv 一个新进程）：Doubao ASR → Hermes agent（带工具，时间/天气，可把任务转交 Hermes）→ 每句回答新建 Doubao TTS 回放；空格打断、Esc 挂断。② 按住 Fn 听写（≤60 秒）：每约 10 秒或静音 200ms 切一段、16 秒硬切，每段开一个独立 ASR 会话（`live_asr` 走 `--live` 模式），失败段直接丢字；本地兜底 `local_asr` 走 `docker exec hermes-gateway` 调 `http://127.0.0.1:8098/transcribe`。③ F4 朗读 = 切段后逐段 `op=tts`（见下面「语音朗读延迟排查」）。
- `gateway.py` 允许的语音 op：`tts` / `asr` / `local_asr` / `quick`，`live_asr` 单独走流式管道，另取 `/run/tianshu-speech.lock` 串行化。改语音链路先照这个地图定位是设备端（要重打 deb）、`gateway.py` 还是 `speech.py`（下一通电话即生效）。

## 拓扑（2026-12-20 查实）

- 设备：Cardputer Zero，tailnet 名 `cardputer-zero`，IP `100.92.67.38`，设备端程序 `/usr/bin/tianshu`（deb 包名 `tianshu-zero`）。
- 服务端：宿主机 `<服务器IP>`（VM-0-16-ubuntu，tailnet `100.85.55.62`），`/opt/tianshu/` 放 `gateway.py`、`agent.py`、`speech.py`；系统用户 `tianshu`，`/var/lib/tianshu/.ssh/authorized_keys` 里设备公钥带 `from="100.92.67.38",restrict,command="/usr/bin/sudo -n /usr/bin/python3 -I /opt/tianshu/gateway.py"`；sudoers 在 `/etc/sudoers.d/tianshu-zero`。设备用 `tianshu@100.85.55.62` 走这条受限 SSH。
- 容器内到宿主机 root：`ssh -i <SSH私钥路径> -o BatchMode=yes root@<服务器IP>`（免密可用）。宿主机上 `tailscale status` 能看到设备在线。
- 容器内没有 sshpass/paramiko，ag@ 密码 SSH 走不通；宿主机 root 通道是正路。

## 真机安装通道（2026-12-20 走通）

- 登录：容器直连 `admin@100.92.67.38`，密码 `admin01`（凭据册 88/89 行）。用 `SSH_ASKPASS=<脚本> SSH_ASKPASS_REQUIRE=force DISPLAY=:0 setsid -w ssh ...` 喂密码（脚本 600 放 scratch，不留明文在命令行）。`pi/pi` 不行，横幅「Please note that SSH may not work until a valid user has been set up」是设备常态，不是没配对。
- 设备 admin 有 `NOPASSWD: ALL`，直接 `sudo -n dpkg -i`。别用 `sudo -S` 管道喂密码，工具护栏会拦；失败太多 sshd 会短时重置连接，等几分钟再试。
- 并存安装：`bash build-next.sh` 出 `tianshu-next.deb`（包名 `tianshu-zero-next`，入口 `/usr/bin/tianshu-next`，桌面名「天枢·新版」）；`zero.py` 按 argv[0] 选配置目录 `~/.config/tianshu-next`，首次运行自动拷贝旧目录的 `device`/`known_hosts`。
- **现状以 `dpkg -l | grep tianshu` 为准**：只装 `tianshu-zero-next`（版本号会变，别照抄文档），老的 `tianshu-zero` 已 purge；设备端 `/usr/bin/tianshu-next` 是 python3 脚本，`from console43 import Call, Mission` 的模块在 `/usr/lib/tianshu-next/console43.py`（`python3 -c import console43` 报找不到是正常的，路径由脚本自己 insert）；仓库 `main` 已 `--no-ff` 合入 `fix/chatgpt-ux`（旧分支保留可回退，未打 tag），默认页就是新版。`.deb` 被 `.gitignore` 排除，仓库里只有源码，装包靠 `build-next.sh` 现场打。交接给 Codex 的接续卡在 `08_System/工程交接/13_天枢0.3.0_接续卡.md`（中转仓 main）。
- 设备侧 `python3 check_chat.py <目录> zero.py`、`python3 test.py zero.py` 是自带离线验证入口；容器里要用 `/usr/local/bin/python3`（有 numpy），`/opt/hermes/.venv/bin/python3` 没有。
- 安装后核对：`dpkg -l | grep tianshu` 两条都在、`/usr/share/APPLaunch/applications/tianshu-next.desktop` 存在、`compile(open(...).read(),...'exec')` 过语法（`/usr/bin` 不可写 py_compile 会报 `__pycache__` 权限错，不是代码错）。
- 截屏取证：设备上 `export XDG_RUNTIME_DIR=/run/user/1000; grim /tmp/shot.png` 再 scp 回来；`/dev/fb0` 是 320×170 16bpp。
- 新版有没有被打开过看 `~/.config/tianshu-next` 是否生成（首次运行才创建），没有＝从没启动过。

## 版本现状怎么答（用户问「仓库更新了么 / 机器上是最新版么」）

- 分三层查，缺一层就会答错：① GitHub `main`（正式版）② Codex 干活的特性分支（草稿，领先 main 几十个提交很正常）③ 设备已装版本。**设备可能比仓库新**：有人直接在设备上迭代打包装到高版本而没推仓库，所以「仓库没动」不等于「机器是旧版」，「机器不是最新」要先看 `dpkg-query -W tianshu-zero-next`，别拿 `main` 的提交时间反推。
- 查仓库走 GitHub REST API（凭据在 `<本机凭据文件>`，Authorization 头）：`/repos/lacang/PROJ-2026-116/commits?sha=<branch>&per_page=8` 看分支最新提交；`/compare/main...<branch>` 读 `ahead_by`；repo 的 `pushed_at` 看最后一次推送。主要分支 main / codex/zero-042 / audit/*。
- 查设备：`dpkg-query -W -f='${Package} ${Version}\n' tianshu-zero-next`（包名是 `tianshu-zero-next`，别用 `-i tian` 之类模糊词），二进制 `/usr/bin/tianshu-next` 里 `strings | grep -E '0\.4\.'` 能对上版本；`/home/admin/` 下留着历次 `tianshu-next-0.4.xx.bin` 备份，`ls -lt` 就是迭代史。
- **设备上跑的是哪个分支：按 sha256 对，不靠版本号猜**。设备 `/usr/bin/tianshu-next` 是 python3 单文件脚本，`sha256sum` 后与本地各 worktree 的 `zero.py` 比（`sha256sum /opt/data/tianshu-116-work/worktrees/*/zero.py`），哈希一致的目录就是设备装的那版，再看它的 `git log -1` 确认等于/不等于 `integration/0.4.4`。先 `git worktree list` 看全部分支（目录名是分支名把 `/` 换成 `_`）；高版本的活常常只在 worktree 分支里，远端和本地 main 都没有。
- **把设备那份合进 main（快进）**：在建它的 worktree 里 `git fetch origin` → 先验能快进：`git merge-base --is-ancestor origin/main HEAD && git log --oneline origin/main..HEAD | wc -l`（不满足就报「不能快进、有分叉」，别强推）→ `git push origin <sha>:refs/heads/main`（不用检出 main，main 常被别的 worktree 占着或当前分支带脏改动）→ `git branch -f main <sha>` 改本地 ref → `git ls-remote origin refs/heads/main` 核远端真的指过去了。推完照样用大白话回：main 跳到第几版、合了 N 个提交、设备二进制和 main 源文件哈希一致。别把工作区里别的分支上的脏改动（例如放宽语音上限）顺手一起提交。
- 回话分三层说清：main 是正式版、分支是草稿、设备已装是第几版；合并=把草稿并进正式版，仓库更新≠设备已装。用户听不懂术语时用「正式版 / 草稿本 / 印到机器上」这套说法，一句一个结论，不贴命令。

## 语音朗读延迟排查（文字先到、声音慢半拍）

- 链路（读代码得出）：设备端 `zero.py` 的 `speak()`（`F4` 或 `options["auto"]` 在整段回答结束后触发）→ 用 `re.findall(r".{1,230}(?:[。！？\n]|$)|.{1,230}", content, re.S)` 切段 → 每段 `rpc("tts", text=part)` → 设备侧 `gateway.py` 的 `tts` 分支取 `/run/tianshu-speech.lock` 后调服务端 `/opt/tianshu/speech.py`（60 秒超时）→ 返回 base64，`aplay -r 24000 -f S16_LE` 播放。
- 延迟源在设备端切段策略，不在模型：① `speak()` 等整段回答收完才发第一个 tts 请求；② 第一段最长 230 字，要等这一大段合成完才回音频。量级参考：本机 piper-cn 冷启动合成 40 字约 2.4 秒，230 字段首声可到 6–8 秒。
- 改法（未验证）：第一段只切到第一个句尾标点（约 20–30 字）先出声，后续段边播边预合成下一段；改的是设备端 `zero.py` 的 `speak()`，要重打 deb 推回才生效。
- 别去 Hermes 侧找流式 TTS 的开关：`gateway/streaming_tts_consumer.py` + `tools/tts_streaming.py` 只对内置流式 provider（elevenlabs/openai/gemini/xai）和覆写了 `supports_streaming_tts` 的 adapter 生效，基类默认 `False`，`piper-cn` 是整文件命令型 provider，掌机走 api_server 通道用不上；真要确认用 `grep -rn supports_streaming_tts gateway/platforms/`。
- 有多份本地副本（`/opt/data/tianshu-116` 与 `/opt/data/tianshu-116-work/dev`，后者带 `worktrees/`）：动手前 `git log --oneline -3` 确认哪份是当前版；服务端 `/opt/tianshu/speech.py` 可能更新，先 scp 下来 diff。
- 排查要先量三段延迟再下结论：回答结束到首个 tts 请求（设备端代码）、首段字数×合成速度、播放；别先归因给模型。
- **长回答读到一半就停**（屏幕文字全在、朗读中途断）的嫌疑顺序，查代码已经能排出四处，但哪处主因要拿长文本在真机跑一次、看停在第几片、有没有报错才算数：① 设备端 `zero.py` 的 `speak()` 每片单独 `rpc("tts")` 再单独起一次 `aplay`，任一片抛异常整段中止（交给界面的事件是「朗读失败 · F4 重试」）；② 服务端 `speech.py` 的 `run()` 里 `v.speak_text(a["text"][:240])` 把每片硬截到 240 字（设备端按 230 字串切，实际片长一旦超过 240 就被默默切掉）；③ `gateway.py` 的 tts 分支抢 `/run/tianshu-speech.lock` 只等 2.5 秒，抢不到就报「服务正忙」；每片子命令超时 60 秒；④ 片与片之间要重连一次豆包再合成，段间长空白在听感上也像「断了」。改这类问题先分清是设备端（重打 deb 才生效）还是服务端文件（下一通朗读即生效）。

## 语音音质 / 音量排查（电音 · 杂音 · 声音偏小）

- 音量旋钮在 PipeWire，不在 amixer：`XDG_RUNTIME_DIR=/run/user/1000 wpctl get-volume @DEFAULT_AUDIO_SINK@`（`wpctl status` 拿 sink id，设备上叫「内置音频 Stereo」）。出厂/默认 0.60；`wpctl set-volume <sink-id> 0.90` 立即生效，不用重启 app。`amixer -c 1`（ES8389）的 DACL/DACR Playback Volume 已到 0 dB（191/255，满量程），app 里没有软件音量代码，别在那折腾；`amixer -c 0` 是 vc4hdmi 空卡，`amixer sget` 空输出属正常。
- 播放走 PipeWire ALSA 插件：`aplay -v -t raw -r 24000 -f S16_LE -c 1 /dev/zero` 报 buffer_size 12000（500 ms）、period 3000；现状设备端 `tianshu-next` 的 `speak()` 与 `/usr/lib/tianshu-next/console43.py` 的 `Call.playback()` 都是常开一个 `aplay -q -t raw -f S16_LE -r 24000 -c 1` 往里写 base64 解码后的 PCM，源头 Doubao duplex 输出 `pcm_s16le 24000` 原始单片（不是有损压缩），所以「低码率」通常先排除。
- 体检四步，每步有数才下结论：① 源电平——跑 TTS 探针拿 PCM 算峰值/RMS/削波（容器 `/usr/local/bin/python3` 有 numpy，宿主机 python3 没有）；峰值在 -5 dBFS 上下、0% 削波就是干净，余量多少决定音量能往上加多少。② 分片对齐——收 `response.output_audio.delta`，每片 base64 解码字节数必须全为偶数（奇数＝半样本错位，后文整段变噪音）；记句内片间隔与每句首片延迟（典型 20–75 ms、320–370 ms），跟 500 ms 缓冲对比。③ 重采样——边放边录 sink monitor：`export XDG_RUNTIME_DIR=/run/user/1000; (timeout 9 parecord -d alsa_output.platform-sound.stereo-fallback.monitor --format=s16le --rate=48000 --channels=2 --file-format=wav /tmp/mon.wav &); sleep 1; aplay -q -t raw -f S16_LE -r 24000 -c 1 /tmp/x.raw`，拉回来算频谱：>8k 应 <1%、>12k 应为 0（出现镜像＝重采样脏）。④ 欠载——按服务端节奏（块 18432 B、间隔 62 ms、首块前 0.33 s）喂 aplay，stderr 出 underrun 才是缓冲/断流问题。
- 探针怎么起：宿主机 `/opt/tianshu` 下 `echo '{"op":"tts","text":"…"}' | /opt/c152-bridge/.venv/bin/python -I speech.py`（**必须用 /opt/c152-bridge/.venv/bin/python，系统 python3 没 websockets**）；直接调 DoubaoDuplex 要先从 `/etc/c152-bridge/doubao.env` 导出 `DOUBAO_API_KEY`，否则报 ProviderNotConfigured。
- 四项都干净时，别归因「设备坏了」或合成模型：剩下嫌疑是句间硬拼（流式 TTS 每句单独 `speak_text`，句尾瞬断听成轻「咔」）和通话全双开时 ES8389 麦克风/扬声器串扰。要再证就用定频正弦 + 麦克风回录比对，或把 PipeWire `resample.quality`（默认 4）提高。回复里把「已排除」和「未证实」分开写，没复听别写已修好。

## 服务端文件与运行时常量（时长/限流类问题先查这里）

- `gateway.py`、`agent.py`、`speech.py` 跑在宿主机 `/opt/tianshu/`，由 `provision.sh` 从仓库拷入。**服务端文件可能比本地 `/opt/data/tianshu-116` 新**（线上的流式 TTS 等改动直接落在服务器上，仓库还没同步）：动手前先 `scp -i <SSH私钥路径> root@<服务器IP>:/opt/tianshu/<f> /tmp/` 拉下来 `diff` 一遍，**别拿本地旧版盖回去**。改完备份 `cp -a <f> <f>.bak-<原因>`，`python3 -m py_compile` 过一遍。
- 每次 F7 通话是 `gateway.py` 现 `execv` 一个新 `speech.py --dialogue` 进程，**改服务端文件下一通电话就生效，不用重启服务**；对话中的字幕/回答/TTS 都在这个进程里。
- 「通话最长 10 分钟」是自家常量，不是火山的上限：`speech.py` 末尾 `asyncio.run(asyncio.wait_for(dialogue(), ...))`，已改成读环境变量 `TIANSHU_DIALOGUE_MAX_SECONDS`（默认 3600）；`voice.timeout = 600` 是两条事件之间的空闲超时，不动。火山端文档只写「超过 10 分钟无交互释放连接（错误码 45000003）」，没有总时长上限。**用户问「为啥最长才 X 分钟、能更长吗」时，先 grep 自家仓库里的超时常量与 `wait_for(`，再去查云服务商文档，别先归因给上游。**
- 设备端 `zero.py` 里还写着硬编码提示文案（如 `火山语音 · 单次通话最长10分钟`）——文案改动要重新 `bash build-next.sh` 打 deb 推回设备才变；只改服务端时回复里要说明「下次装包才改过来」。0.4.14 起单个对话 50 轮上限已取消；24 个对话、20 条任务、10 分钟通话上限仍在。

## 删一个上限要删干净（设备端 + 固件/包同步）

- 先在仓库全量枚举，不要只删一处：`grep -rn '\b50\b\|50 轮\|已满' --include='*.py' .`、再 grep `已满\|Tab 新\|每个 50\|/50`；逐类清点：① 执行点（发送入口、语音 `drain_voice` 写入与 `call.fail`、挂断封存、F7 面板 gate、界面顶/底栏提示、关于页/连接页文案）② **只因为上限才存在的分支**（如满 50 轮建新对话时把草稿搬过去）③ 测试 ④ README 与工程文档 ⑤ `ui-redesign/interaction-spec.md` 和 `reports/` 这类历史文件保留原文，别改。
- 测试要改成「正向回归」而不是删掉：无上限后断言「超上限仍通过」（语音 51 轮全部写入且 `call.error` 为空、第 52 轮文字进待发；`check_live --50` 改成 51 轮断言 51 轮落盘且无上限错误；`test.py` 只留 24 对话上限断言）。
- 用户说删上限就只删，不要换个名字补个新上限；真代价写进文档与台账：单会话 `threads.json` 随轮数线性增长、`save()` 每次整文件原子写，超长会话保存耗时待观察；Hermes 侧 `context()` 只取最近 3–4 轮完整文字问答，不带上限、不受影响。
- 流程：`scripts/new_branch_worktree.sh fix/<topic> integration/0.4.4` → 同批 bump 版本（`build-next.sh` 的 `Version:`、`zero.py` 关于页版本串、README 标题）→ commit → `git merge --no-ff` 到 `integration/0.4.4` → 离线回归（`PYTHONPATH=/opt/data/tianshu-116-work/testenv python3 test.py zero.py`、`check_policy.py zero.py`，以及全部不含设备路径的 `check_*.py`）→ `bash build-next.sh` → 部署 → 写 `engineering/10-implementation-log.md` 和 `ledger/tasks.jsonl`（新 ID 递增，依赖别指向未完成的项）、同步 `03-architecture.md`、`08-release-gates-test-plan.md`、`risk-register.md`。
- 部署照已有 `/tmp/deploy_04xx_device.sh` 模式：备份旧 `/usr/bin/tianshu-next` 和 `~/.config/tianshu-next/threads.json` 到 `/home/admin/<名字-旧版本>`，`sudo dpkg -i`，`pkill -f '^/usr/bin/python3 /usr/bin/tianshu-next'`，用同一串 env（`HOME=/home/admin DISPLAY=:1 WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1000 APPLAUNCH_LINUX_FBDEV_DEVICE=/dev/fb_lcd LV_LINUX_FBDEV_DEVICE=/dev/fb_lcd APPLAUNCH_LINUX_KEYBOARD_DEVICE=/dev/input/by-path/platform-3f804000.i2c-event` 等）`nohup /usr/bin/tianshu-next >/tmp/tianshu-XXXX.log 2>&1 &`。
- 验证四条：本地 `sha256sum zero.py` ＝设备 `/usr/bin/tianshu-next`；`grep -c '已满 50 轮'` 为 0；`pgrep -af tianshu-next` 进程在；读 `/dev/fb0`（320×170、16bpp RGB565，`os.pread` 帧再解码）或 `grim` 截屏确认界面回来了（vision 过了再发话）。
- 坑：重启设备端 app 会把用户正在做的听写/通话打断（屏幕显示「连接中断」，草稿留下半句），部署前先说明重启影响窗口，部署完回报草稿残留；用户可能正拿这台设备发消息。
- 改完的同步动作：本地仓库 `speech.py`、`README.md`、`zero.py` 对应行一并改掉，避免下次打包把服务器版本覆盖回旧值。

## 派发三档（Hermes / DSH / 双路）：隔离、授权、回执

- 设备端 F8「派发任务」三档：Hermes / DSH / 双路并行（双路各计一次模型成本）。服务端模块：`gateway.py`（入口与路由）、`agent.py`（Hermes 档）、`sandbox_agent.py` + `isolated.py`（DSH 档沙箱）、`mission_auth.py`（PIN 授权）、`policy.sqlite`（dispatches / grants 审计）、`request_ids.db`（请求号）。回执文件在宿主机 `/run/tianshu-replies/<request_id>`，审计表里存请求号、档位、outcome。
- **用户从 Zero 发来的话查 `/opt/data/state.db` 的 `messages` 表**：Hermes 档落到本机 api_server 会话，`session_id` 形如 `api-xxxxxxxx`。`select session_id,role,content,timestamp from messages where session_id like 'api-%' order by timestamp desc limit 20`，按时间对 `/run/tianshu-replies/` 里那条回执（回的是「要做什么」就是没听懂）。设备语音转写会把口语转成乱码（整句只剩 `yy` 这类）——如实说收到的原文是乱码，不要替它猜话；再按用户在微信里说的意思办。
- **DSH 档的「没权限」不是账号权限**：旧实现是 `isolated.py` 沙箱（空 `/opt/data`、只读、没有工具），要改成真跑 `<本机凭据文件>/bin/dsh headless`，cwd `/opt/data`，带代理 7890、`DSH_HOME=<本机凭据文件>`、`DSH_TELEMETRY_DISABLED=1` 和 HUNYUAN / ARK key 文件路径，对齐微信、手机 App 的 DSH 会话权限（可读写、可跑命令）。放开隔离时保留请求号绑定与 `policy.sqlite` 审计（只记元数据，不写 PIN 明文）。
- **用户说「PIN 授权不要」= 整套摘掉**：不是把校验开关设成恒真——设备端 F8 的八位 PIN 输入步骤与文案、服务端 `mission_auth.py` 里的校验/轮换/限流入口从派发流程一并去掉（原文件留 `.bak` 可回滚），三档一律免 PIN 直接提交。
- **翻页**：裸键 F/Z/X/C 在菜单、任务面板、全屏阅读里等同方向键（`-`/`=` 与上下键也能翻），草稿输入态仍输字母。用户报「翻页翻不了」时先查这一版整合有没有把上层旧的 NAV 键映射带回来盖掉裸键处理（整块丢了就完全翻不动），再看长行换行有没有丢字、页数进度与跳顶/跳底。
