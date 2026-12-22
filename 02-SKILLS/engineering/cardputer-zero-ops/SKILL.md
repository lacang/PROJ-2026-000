---
name: cardputer-zero-ops
category: engineering
description: "Use when 要查、审或装 Cardputer Zero 掌机上的应用。先查本地台账，按验收口径审。"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [cardputer-zero, zero-01, m5stack, handheld, app-audit, ux-audit]
    related_skills: [delegated-work-supervision, m5stack-firmware]
---

# Cardputer Zero（ZERO-01）应用选型与审计

## When to Use

- 用户说「Zero 设备 / Cardputer Zero / 掌机上那个智能体 / 商店里的某个 App」
- 要给这台 arm64 Debian 掌机选、审、装应用，或判断某个项目算不算「Zero 上的 ChatGPT」
- 用户只报了简称、语音转写含糊（如「智能体 Zero」「让 DS 去审」）需要先对上仓库

## 语音转写的项目名先对上号

- 爸爸用语音说项目名，转写常有同音字：「天书」=天枢、「擎天剑/钦天剑」=钦天监；他也会把天枢的活说成「钦天监的语音链路」。答之前先拿仓库/目录核实指哪个，别按字面当另一个项目。
- 钦天监本体是零后端纯前端命理 PWA，仓库里没有 voice/speech/tts/asr 文件，没有语音功能；凡说「语音链路」一律按 Zero 上的天枢（`speech.py` / `gateway.py` / `zero.py`）来查，别去翻钦天监找语音。

## 先查本地台账，再上网

项目根 `/opt/data/zero-01`（入口 `README.md`）：

- `deliverables/ZERO-01-P0-生态调研报告.md` 主报告；`deliverables/tables/store-all-364.csv`（商店全量）、`store-shortlist.csv`、`ecosystem-ledger.csv`
- `research/repos/` 已浅克隆的社区仓；`research/notes/`（`store-registry.json`、`community-repos.md`、`automation-rpc.md`、`storage-and-os.md`）
- `kit/` 首开安装包（deb + `install.sh` + `preflight.sh`）；`logs/` 放派出去的审计日志

对简称：在 `store-all-364.csv`、`ecosystem-ledger.csv`、`research/repos` 里 grep（`zero`、`agent`、`chat`、`AI`、`voice`），对上 owner/repo 再动手。

- **「智能体 Zero」= 天枢（私有仓 `lacang/PROJ-2026-116`，本地 `/opt/data/tianshu-116`，文件 `zero.py`/`gateway.py`/`agent.py`/`speech.py`）**：爸爸给 Cardputer Zero 做的聊天智能体，定位就是「Zero 设备上的 ChatGPT」。
- 商店里的 `Coreymillia/AgentZero` 是另一个东西（Pi coding agent 的 WebUI 包装），爸爸说「智能体 Zero」时不是指它；2026-12-20 误当成它派审计被爸爸骂「你有病吧」，别混。
- 天枢仓是私有的：用 `<本机凭据文件>` 克隆 `https://x-access-token:$TOKEN@github.com/lacang/PROJ-2026-116.git`（走 7890 代理）。
- 没克隆过的仓再拉：`http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890 git clone --depth 1 https://github.com/<owner>/<repo>.git /opt/data/zero-01/research/repos/<owner>_<repo>`（GitHub 直连不通，走代理；一个仓约一分钟）。

## 设备事实（写审计判据时用得上）

- M5Stack Cardputer Zero C154-B：arm64 Debian，物理键盘 + 320×170 小屏（fb 16bpp），APPLaunch 下终端约 45×10 字符；应用形态是 deb + `.desktop`。
- 设备是完整 Raspberry Pi 系桌面（wf-panel-pi、Wayland），装了 Chromium（`~/.config/chromium`）、`grim`/`scrot`/`ffmpeg`、PIL：网页和单文件 HTML 应用也能跑，别下「没浏览器跑不了」的结论。截屏取证：设备上 `XDG_RUNTIME_DIR=/run/user/1000 grim /tmp/shot.png`，scp 回来再看。
- 256 GB 卡插上不会自动扩：官方镜像固定 14.8 GiB、`growfs` 被禁，要 `parted resizepart` + `resize2fs`；卡接口上限约 25 MB/s。
- 官方自动化 RPC 出厂没编译，验收靠 SSH + 截图 + 日志；默认账号 pi/pi。
- 键盘键表/方向键/PTT 改键前先读 `references/zero-keyboard-evdev.md`：设备树 `tca8418@34` 有基础/Shift/Fn 三张键表，方向键是 Fn+F/Z/X/C，应用读 `/dev/input/event3` evdev。用户口径：菜单这种不用打字的上下文不许再要求按 Fn；按住说话的 PTT 不要 Ctrl 键，优先 Fn，Fn 不上报就用空格（按住说话、短按空格）。
- 设备到手前只能读代码与文档审计，结论里不许写「实测通过」。
- 主板是树莓派 CM0（Raspberry Pi Compute Module 0），无线 brcmfmac 只有 **2.4GHz**，唯一上行是 `wlan0`（NetworkManager 连 `Xiaomi_AEA1`）+ 其上的 `tailscale0`，`ssh zero` 走 tailscale。**没有 5GHz 硬件**：Flipper 圈的 5G BW16（RTL8720DN）玩法做不了，除非外接模块。
- 测 WiFi 功能（监听模式 / 建热点 / deauth）先做保险：备份 `/etc/NetworkManager/system-connections`，挂一个 5 分钟自动恢复任务（`nmcli radio wifi on`、`nmcli con up Xiaomi_AEA1`、`iw dev wlan0 set type managed`），每步测试前确认恢复任务在，测完再取消；顺序上 WiFi 项排最后，前面几项别用网络。
- 无线能力边界（给两套固件派功能用，社区报告 2026-12-21 核对过）：内置 CC1101 Sub-GHz 300–348 / 387–464 MHz 能收能发，凡 CC1101 能做的（Sub-GHz 协议、滚动码体检、RF 识别、猎狐 RSSI、屏蔽测试、门禁车库全码段、抓录重放）都按内置实现，不要标「需外接」（爸爸原话「硬件如果 cc1101 能用的就弄上去」）；内置网卡不能 monitor/空口抓包；Hardnested 求解要 >1GiB 内存，本机只有约 352MiB，只能采集 nonce 外送求解；单机一颗 ST25R3916 做不了 NFC 中继；没有 125kHz 线圈；ST25R3916 不能模拟 NFC-B/V；ISO15693 能写不能模拟。这些做不到的在界面里放中文说明，不造假数据。
- **板上姿态传感器**：BMI270（加速度计 + 陀螺仪，I²C 0x68）+ BMM150（磁力计，I²C 0x10），内核走 `dtoverlay=bmi270_bmm150_overlay`，用户空间读 Linux IIO（`/sys/bus/iio/devices/*` 的 `name`、`in_accel_*` / `in_anglvel_*` / `in_magn_*` 的 raw/scale/offset/mount_matrix）；小海豚/ZeroSub 的姿态功能就是靠这套真机读到数的。传感器项目（如 `lacang/PROJ-2026-117` 离线中国传统罗盘，0.1.1 只有手输角度、0.2.0 起接了 IIO 真实传感器层）做“接真实陀螺仪”时，按 IIO name 与通道组匹配、不锁死 device0/2，读数要带来源（手动/模拟/实测不许冒充），未校准/缺传感器要退回手动并显示原因。
- 两套改过的固件源码在 `/opt/data/cache/scratch/hanhua/bruce/CardputerZero-main`（布鲁斯）与 `hanhua/dolphin/ZeroSub-main`（ZeroSub），成品 deb 在 `hanhua/out/` 与 `zero_fill/out/`；这些都是同一台掌机的应用，SSH 通道与上面相同。
- **绝不能把 ZeroSub 叫「小海豚」**：「小海豚」是 Cardputer ADV 的 Flipper Zero 移植固件（源码 `ElicoftZ/Flipper-Zero-meets-M5Stack-Cardputer`，开机有海豚吉祥物，资料在 `09_Projects/ATHENA/09_Projects/ADV-MSP/`），ZeroSub 是另一款 Zero 上的 Sub-GHz/红外/NFC/IMU 工具（`csaboka21/ZeroSub`，图标是波形不是海豚），两者毫无关系。爸爸要在 Zero 上看原装海豚（能交互那只）是原版 Flipper Zero Unleashed 固件的桌面吉祥物：在 Zero 现有 Linux 里跑 cz-unleashed（QEMU 模拟 STM32WB55）就能出，**不用双系统**，做法见 `references/zero-flipper-emulator.md`；ADV 的 mostly-a-Flipper 是硬件固件，Zero 刷不了。社区昵称先拿 README/图标核对再贴标签，贴错会被骂；爸爸说「要原装 X」就是上游原版，不要拿自造的社区改版充数。
- **同一时刻只能有一个 `tianshu-next`**：验证脚本再拉一个实例会抢 `/dev/fb0`，让用着的那个画面卡住不动。用户说「天枢 UI 卡住了」先 `ssh zero 'ps -eo pid,etime,args | grep "[t]ianshu-next"'`，有第二个就杀掉副的（别杀第一个），再杀拉它的探测脚本。

## 用户的验收口径

- 定位是「放在 Zero 设备上的一个 ChatGPT」：普通人拿起来就能问、能聊、能看回答；交互要简单、便捷、舒适。
- 审页面/交互按这个口径判：每个面板、按钮先问「对聊天有没有用」，开发者调试向的（终端镜像、文件浏览、token 门禁、二维码分享等）判鸡肋或该藏；再看从打开到能提问几步、45×10 小屏可读性、输入/发送/换行、滚动与长文阅读、错误提示、断线重连、语音有没有。
- 工具箱类 app（布鲁斯、ZeroSub 这类）的验收口径是**逐个功能审**：按菜单表把每个菜单项都进一遍，逐条给结论并分三类——可用 / 受硬件限制（没插扩展帽、无外设，写清缺什么）/ 真 bug（能修当场修），配截图和日志证据；别只盯 journalctl 里的报错就交差，也别把「未检测到扩展帽」当 bug。日志里真正要查的是应用自身报错（如截图保存失败），先分诊再下手。
- **同机能装的几款工具箱（布鲁斯、ZeroSub 等）各自独立调优，不合并**：审计/对比报告里的整合路线（共同启动器、交叉跳转、共享码库、统一端口与术语）只是选项，不是授权；用户说「各自调到完美状态就行」时，只在各自仓库提分支修自己的 bug/缺口，不跨仓改、不加共同入口、不动对方数据与主题，硬件缺件的如实写未验。
- 商店里的 AI 客户端候选：AgentZero（Pi 包装，WebUI + 终端镜像）、XiaoZhi（语音）、Clawputer（Claude Code）、Hermes Gadget / TinyHermes（对接本机 Hermes）、KimiRC、DeepSeek harness TUI。
- 天枢交互口径（用户已定，待实现）：只留三个界面——聊天主界面、语音聊天界面、设置界面；派发 / 任务两页可删（删前只读审计依赖）。语音不要按住说话，改成短按开始、再按结束并发送；录音时长按分:秒显示、支持到数分钟；实时转写字幕与读秒分两块并在视觉上区分，转写时加一个小入场动效。钦天监 Zero 版两个主页面（多版本信息屏 + 命理排盘摇卦）作为入口融进天枢，适配已做好不重写。

## 用户说「我刚在 Zero 上发的东西」：去读天枢 threads.json

- 指的是掌机上 `~/.config/tianshu-next/threads.json`（不是微信、不是派发队列）。`ssh zero` 后用 python 读：顶层键 `options/threads/jobs`，每个 thread 有 `agent`、`turns`（每项键 `q`/`a`/`state`/可选 `voice`）、`draft`。**对话正文键是 `q`/`a`，不是 `messages`/`content`**；未发出的输入在 `draft` 里，也要一起读——他常说「刚发的东西」其实是 draft 或会被中断的那一轮。
- 用 `stat -c '%y'` 看 mtime 找最近的线程，按 `turns` 顺序打印最近若干条；别 `grep` 原始 JSON（单行转义抓不全）。

## 语音实时模式（掌机语音 / 微信语音）

- 语音轮里**禁止先调工具再出声**：先回答/接话，不沉默超过 2 秒；不许「我去查」完就没影——他最气的是说着话我跑去调工具，慢得要命、人不见了。
- 要查的当场说「我去查，X 分钟，你先说别的」，活丢后台，不占语音输出；查完用一句「查到了，是……」插回来。超过 10 秒的不在语音轮里等，能并的合成一次，能免的查证直接免。
- 他插话、改口径、骂人时先接他的话，工具全往后排；不许拿「正在查」当不吭声的理由。问「在不在 / 听见没有」先答在。
- 情绪上头时他要的是**先认错＋立刻改口径**，不是解释流程：回一句「你说得对，这条不对」，再给改好的做法；别列步骤、别贴文件路径。

## 派审计与修复（天枢）

- 审计：只读、新建 `audit/<topic>` 分支、报告写 `docs/AUDIT-*.md` 并拷一份到 `/opt/data/workspace/05_Reports/`、每条带 `文件:行号`、分「必须改 / 建议改 / 可忽略」、单列一节「还缺什么」；日志落 `/opt/data/tianshu-116/logs/`，派完挂一次性 cron 回收。
- 修复：爸爸说「派去修/改一个分支」时，从 main 新建 `fix/<topic>` 分支直接改，别只出报告。天枢 0.2.0 审计结论是「带聊天入口的运维终端」：必须改包括中文输入缺失（只有 ASCII 键映射）、快聊语音转写不确认就发、忙时监控页死路、数字键切助手被覆盖、清除对话清错对象；修复方向是首页即聊天、主菜单只留新对话/历史/切换助手/设置，监控页、常驻屏、容器重启、轮播收进二级或删。
- 验收：改完 `python3 -m py_compile zero.py gateway.py agent.py speech.py`，跑 `check_chat.py`、`test.py`，`bash build.sh` 出 `tianshu.deb`；没上真机不许写「实测通过」，只写「未上真机」。
- 部署拓扑与真机安装通道见 `references/tianshu-deploy.md`；问「仓库更新了么 / 机器上是最新版么」按同文件「版本现状怎么答」三层核对（main / 分支 / 设备 dpkg），别拿 main 当最新版。围棋/死活题在 Zero 上的候选见 `references/zero-go-tsumego-options.md`。钦天监（网页版仓库 + GitHub Pages + 自建 8083 + 掌机独立 app）四个面的版本核对、8083 升级步骤、交节口径（civil vs switchCivil，node 探针验 bundle）见 `references/qintianjian-status.md`，别把网页版当掌机版。
- 天枢的「最长 X 分钟 / 几轮」这类上限先查自家常量：服务端 `/opt/tianshu/speech.py`（F7 通话超时 `wait_for(dialogue(), ...)`，已改为 env `TIANSHU_DIALOGUE_MAX_SECONDS`），**服务端文件可能新于本地仓，改前先 scp 下来 diff**；设备端文案要重打包才变。详见 `references/tianshu-deploy.md` 的「服务端文件与运行时常量」节。
- 天枢派发三档（Hermes / DSH / 双路并行）不做 PIN 授权（2026-12-21 爸爸原话「Pin 授权不要」）：确认后直接提交，别再加八位 PIN 输入步骤。DSH 档要和微信侧、手机 App 同权——在容器里真跑 dsh headless，可读写 /opt/data、能执行命令、走 7890 代理和 key 文件，不许再关进只读隔离沙箱（gateway.py/agent.py/sandbox_agent.py/isolated.py 那套）；POLICY 审计保留但不写 PIN。文字查看翻页是他的痛点：上下键、-/=、F/Z/X/C 都要能翻，有页码，能跳首尾。
- 用户要「删掉某个上限/规则」时按 `references/tianshu-deploy.md` 的「删一个上限要删干净」清单走：执行点、只服务该上限的死分支、界面文案、测试、README/工程文档/台账一次全改，不回填新上限。

## 真机删装应用 / 配 Colibri 模型

- SSH：`SSH_ASKPASS=/opt/data/cache/scratch/ap_zero.sh SSH_ASKPASS_REQUIRE=force DISPLAY=:0 setsid -w ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ConnectTimeout=30 admin@100.92.67.38 'bash -s' < 本地脚本.sh`；`sudo -n` 免密。scp 也要 askpass，所以传脚本用 `ssh 'bash -s' < file`。ConnectTimeout 别小于 25 秒，掌机 Wi-Fi 慢，10 秒会直接超时；连不上就重试，不是设备挂了。scratch 目录会被清、`ap_zero.sh` 常常不在：重建就解析 `<本机凭据文件>.md` 里「CARDPUTER ZERO 原始系统」那一行的 `密码:` 字段（Tailscale 那一行写的是「密码/同…」不是明文，别抓错），写一个 700 的 `printf` 脚本；连不上先用 `ssh -o BatchMode=yes` 探一眼，报 `Permission denied (publickey,password)` 就是没 key 认证、必须走密码 askpass。
- 免密登录（给别的执行体 / 长时间自动化用）：容器里 `ssh-keygen -t ed25519 -f <本机凭据文件>/id_zero -N "" -C "hermes-to-zero"`，用上面 askpass 通道把 `id_zero.pub` 追加进掌机 `~/.ssh/authorized_keys`（先 `mkdir -p ~/.ssh && chmod 700`，文件 600，`grep -qF` 去重），再往 `<本机凭据文件>/config` 追加 Host 块（`Host zero zero-01 cardputer-zero` / `HostName 100.92.67.38` / `User admin` / `IdentityFile <本机凭据文件>/id_zero` / `IdentitiesOnly yes` / `StrictHostKeyChecking no` / `UserKnownHostsFile /dev/null` / `ConnectTimeout 30`），chmod 600。**配置只能写在 `<本机凭据文件>/config`：容器里 `$HOME` 是 `/opt/data/home`，但 OpenSSH 按 passwd 的 home（`/opt/data`）找 config，写 `/opt/data/home/.ssh/config` 不生效、直接报 `Could not resolve hostname zero`。** 验：`ssh -o BatchMode=yes zero 'hostname; id -un; sudo -n true && echo SUDO_OK'`。同一 Unix 用户下的 DSH 等执行体共用这份 config，直接 `ssh zero` 就通。
- 放手让别的执行体做真机验收前，先一次清点：`ssh zero 'which grim scrot arecord aplay; ls -l /dev/uinput /dev/fb0; df -h / | tail -1; free -m | sed -n 2p'`（截屏、帧缓冲、root 可写的按键注入、录音都在；内存只约 350MB，别同时压重进程；数据盘约 20G 空）。缺什么先替它装好再让它开工。
- 远程后台跑脚本别写 `ssh 'cat > /tmp/x.sh && nohup bash /tmp/x.sh &' < file`：`&` 把整条 `cat && nohup` 链丢后台，SSH 一断 cat 被杀，落盘的 /tmp/x.sh 是 0 字节。改成 `ssh "echo <base64> | base64 -d > /tmp/x.sh; setsid nohup bash /tmp/x.sh > /tmp/x.log 2>&1 < /dev/null &"`，再轮询 `/tmp/x.log`。
- 引号坑：远程单引号里写 `dpkg-query -f='${Package}...'` 会被本地 shell 先展开成空；把命令放本地脚本文件里传过去。
- 菜单显示名 → 包名：以 `/usr/share/APPLaunch/applications/*.desktop` 的 `Name=` 为准（`cd /usr/share/APPLaunch/applications; for f in *.desktop; do printf '%s | ' "${f%.desktop}"; grep -m1 '^Name=' "$f" | cut -d= -f2-; done` 一次列全）；全表见 `references/zero-app-inventory.md`。以真机实测为准，工作区 09_Projects/掌机相机钦天监/ 的图标清单会滞后。
- 多数 .desktop 不归 dpkg 包管（预装的、手动拷的，`dpkg -L <pkg> | grep .desktop` 是空的，purge 也不会删图标）：purge 后要 `ls /usr/share/APPLaunch/applications | grep -i <关键字>` 看残留，有就 `sudo -n rm -f <x>.desktop` 再 `systemctl --user restart APPLaunch`，否则菜单上留着死图标。也有包自带 .desktop（如 pocket-zero-tools、pocketfish），`dpkg -P` 会连同 `.desktop` 一起删；所以删应用是「先 `dpkg -l` 找包 → `dpkg -P` → 再 `ls applications` 核对残留」，两件都做。
- 重编中文版 app 后先 `strings <bin> | grep /home/ag` 查有没有把构建机绝对路径烤进去：Piano 的 `PIANO_DEFAULT_SOUNDFONT_PATH` 被 CMake 设成源目录，装上后音色库加载失败、键盘静音；应烤 `/usr/share/Piano/soundfonts/piano.sf2`（或直接改二进制字符串补零）。
- 自打 applaunch 的 deb 别只装二进制：`applaunch_0.6.111-zh1` 只带了 bin，漏了 `/usr/lib/systemd/user/APPLaunch.service`（和 `adb/cardputer-adb-hotplug`），症状是开机只进树莓桌面、不出菜单、按键像失灵（按键其实归启动器读）。排查先看 `ls -l /usr/lib/systemd/user/APPLaunch.service` 和 `systemctl --user status APPLaunch`，缺了就按 launcher 仓 `scripts/debian_packager.py` 的 `_service_text()` 补单元文件（ExecStart=/usr/share/APPLaunch/bin/M5CardputerZero-APPLaunch、WorkingDirectory=/usr/share/APPLaunch、Restart=always、WantedBy=default.target），再 `daemon-reload && restart`。启动器是直写 /dev/fb_lcd（320x170 RGB565），`grim` 只能截到桌面，验证菜单要读帧缓冲：设备端跑 `scripts/zero_fb_capture.py` 出 PNG，注入按键验活跑 `scripts/zero_inject_key.py`（evdev UInput，注入后帧变即证明按键被消费；不要用这批输出直接当菜单文字结论，还要看图）。
- 菜单入口体检跑 `scripts/zero_menu_audit.sh`（逐条比对 .desktop 的 Exec 是否存在，相对路径按 /usr/share/APPLaunch 解析）。用户问「软件都装好了么」就靠它答，不靠记忆；报 MISSING 通常是图标在、程序被删了（预装计算器等是手动放进 bin + .desktop 的，不归 dpkg 管，purge 别的包不会带回来），从 `/opt/data/cache/scratch/hanhua/out/` 拷中文版二进制，补 `/usr/share/APPLaunch/applications/<x>.desktop`（Name 中文、Exec 写绝对路径、Icon=share/images/<icon>.png），重启启动器生效。
- 删：`nohup sudo -n apt-get purge -y <pkg...> > /tmp/purge.log 2>&1 &` 后台起再轮询（SD 卡慢，build dependency tree 就要 2–4 分钟，SSH 直跑会被超时杀掉但 apt 还在跑）。验收：`dpkg -l` 里没 `ii` 且 `/usr/share/APPLaunch/applications/` 里对应 .desktop 消失。
- 别在这台机器上跑整包 `apt-get autoremove`：镜像本来积着一堆旧孤儿（rime、python3-*、mpv 等），一把清会顺带带走还在用的。做法：purge 前 `apt-get -s autoremove | grep '^Remv ' | awk '{print $2}' | sort > /tmp/orphan_before.txt`，purge 后再取一份，`comm -13` 求新增孤儿，只 purge 这一份。
- 批量清机前先把原话里每个名字落成「删 / 留 / 未点名」三列，把「留」和「未点名」的清单发一句给他确认再执行；系统级组件（输入法、终端、启动器）除非点名否则不动。2026-12-20 删 `cardputer-pinyin` 后整机没中文输入法，删天枢·新版也被他喊「留下！！！」。
- 缩写点名的删单（「影音留 X」「玩具只留 Y」）先落成「菜单名 → 包名」对照再动手；读不准的字（「就下」既可读成下架也可读成留下）一律按保留处理，删不可逆，回复里点明哪几个拿不准先留的。
- 删错了要装回来：天枢源码和成品 deb 都在 `/opt/data/tianshu-116/`（`build-next.sh` 出 `tianshu-next.deb`，desktop 与图标随包走，`dpkg -i` 一步恢复）；传 deb 用 `ssh ... 'cat > /tmp/x.deb' < 本地.deb` 再 `sudo -n dpkg -i /tmp/x.deb`。
- 装第三方 / 社区固件 deb（布鲁斯、ZeroSub 等）：`ssh 'cat > /tmp/x.deb' < 本地.deb` 再 `sudo -n dpkg -i` 两个包一次装完；装完看菜单名，上游 .desktop 常常没带 `Name[zh_CN]`（布鲁斯就是 `Name=BruceCardputerZero`），在 applications 里补上 `Name[zh_CN]=布鲁斯` 再重启启动器，用户认的是中文名。装完核对 `ls /usr/share/APPLaunch/applications/*.desktop | wc -l` 的增量应是 2。
- 判断一个应用有没有装好、能不能看见界面，别只看进程活着：`sudo -u admin env XDG_RUNTIME_DIR=/run/user/1000 timeout 6 <bin>` 跑起来后马上抓帧缓冲看屏（`scripts/zero_fb_capture.py`），或查 `journalctl -b | grep -i <app>`；「进程 6 秒没退」不等于界面正常。读 .desktop 要读全文件（read_file），只看尾部会漏掉前面的 `Name=`/`Name[zh_CN]`，误判成缺中文名。
- **应用自带离屏渲染回放时，优先拿它做真机取证**：如 117 罗盘支持 `proj-2026-117 --render "1 ESC M M C C" /tmp/shot.png`（字符串是按键名序列，逐键回放后出 PNG），装上就能在真机上跑真实传感器（渲染模式读的仍是本机 `/sys/bus/iio/devices`），scp 回来交 vision 读屏。跑时把 `HOME=/tmp/p117home` 指到临时目录，隔离应用数据库、不碰用户真实数据。限制：校准这类要人手绕三轴转动设备的功能远程验不了（同姿态重复按 C 不累计点数，永远停在 1/24），写到「待人工」；别把渲染截图里姿态数据存在就算「校准通过」。
- `systemctl --user restart APPLaunch` 会把启动器拉起的正在跑的应用一起掐掉（用户正开着音乐/钢琴会被打断）：先 `ps --ppid $(pgrep -f M5CardputerZero-APPLaunch | head -1)` 看有没有子进程，有就先等或跟他说一句再重启；改完 .desktop 后的那一次重启合并成一次做。
- 出厂自带的 ZClaw（`/usr/share/APPLaunch/bin/ZClaw`，底层 ZeroClaw）属 `applaunch` 主包，不是独立 deb：删 `.desktop` 只是藏图标、删不掉本体，purge `applaunch` 会连整个应用菜单一起带走。它需自填 API Key、引擎配置时联网下载，本机从未配置；与天枢功能重叠，想清就单独说，别当普通应用 purge。
- 删 `cardputer-pinyin` 后系统里别的 App 打不了中文（Colibri 自带 pinyin 词库不受影响）——删前说一句。
- Colibri 配置在 `~/.colibri/config.toml`（600）：`[model]` 段 `provider = "openai_compatible"`、`base_url`、`model`、`api_key`；实测用方舟 `https://ark.cn-beijing.volces.com/api/v3` + `deepseek-v4-1-flash-261214` + 方舟 key 可通。验收跑 `colibri ask "用一句话自我介绍"` 看是否回话；`colibri --help` 还有 configure / voice / gateway / auth weixin。
- Colibri 离线语音模型安装、仙剑一（xianjian1-zero）数据导入这类「给 App 补资源」的步骤见 `references/zero-app-resource-recipes.md`。

## 要在掌机上跑新东西：先在现有系统里找「当应用跑」的路

- 用户玩 Linux、明确说过不要再受双系统的苦：涉及「双系统 / 换系统 / 缩分区」的方案默认不提，先拆别人现成的二进制或包，直接装进现有 Debian 当应用跑；确实非分区不可时再把代价讲清后问。用户说「原装的 / 原版」指上游原版固件或软件，不拿社区改版顶替；拿不准写不确定。
- 原版 Flipper 固件（cz-unleashed panel + qemu-system-arm，含启动、升固件、看屏、虚拟键盘注入）见 `references/zero-flipper-emulator.md`。给爸爸报方案时说清它是 QEMU 模拟 STM32WB55 跑原版固件，不是原生移植，代价是耗电慢、界面要转接；别只说「能跑」。

## 中文化（把设备界面翻成中文）

- 分层做：菜单名 → 系统语言 → 应用界面。菜单改 `/usr/share/APPLaunch/applications/*.desktop` 的 `Name=/Name[zh_CN]=/Comment=`，原件先备份，改完 `systemctl --user restart APPLaunch` 才生效（先看 APPLaunch.service 是否在跑，屏幕可能被别的 app 的 transient 单元占着，别杀）。
- 系统语言：镜像 locale 只有 C.utf8，`sudo -n localedef -i zh_CN -f UTF-8 zh_CN.UTF-8` 再 `sudo -n update-locale LANG=zh_CN.UTF-8 LANGUAGE=zh_CN:zh`。
- 应用界面先分三类：自带 i18n 的只改配置（lan-proxy 写 `~/.config/lan-proxy/language.json` 为 `"cn"`、zero-ssh 跟 `/etc/default/locale` 自动切、天枢看 threads.json 的 `options.zh`、仙剑启动器本身中文）；Python/PIL 的改源码并把字体换成 NotoSansCJK ttc（**index=2 才是简体**），pygame 应用换设备自带 `AlibabaPuHuiTi-3-55-Regular.ttf`，终端 TUI（cz-peers）按 45 列排短中文；其余编译好的 arm64 ELF 没有语言包：能改的走自带开关，不能的只有重编译 M5 开源代码（CardputerZero 组织下的 launcher 等）一条路，用户不点头别顺口承诺。用户点头「重新编呗」后按 `references/zero-elf-i18n-rebuild.md` 走：容器代理下源码 → 译文案 → lv_font_conv 给字体加汉字 → 服务器 aarch64 交叉编译 → 推回设备、原版备份、实屏抓帧验证。**编译全程在服务器，不占掌机**（掌机同时是真机验证机，用户明确要求「服务器上编译好了推过来」）；多应用可并行分给后台 `hermes -z` 子代理，但子代理一律禁 ssh 写掌机，最后由父会话串行装、只重启界面一次。launcher 仓（APPLaunch 等）走 scons + SDK 不是 cmake，依赖下载与 sysroot 坑见同一份 reference 的 4b 节（**SDK 必须用 launcher 仓 submodule 锁定的 commit，拿 master 会报 `pkg_config_cflags is not defined`**），并行分包与 md5 复核、用户占屏时不重启界面的规矩见 4c 节；启动器中文靠 FreeType 回退到仓内 NotoSansCJK，位图 16px CJK 字库只约 1200 字不够用。用户口中的「全功能汉化」= 能干的全干，不挑几个；做完汇报时必须列清「还没做完的那几块 + 为什么」。用户自有项目（天枢、117、钦天监）不做中文化，直接排除。
- 对照表、字体索引、`--preview` 验证法和 SSH tar 流坑见 `references/zero-app-localization.md`；编译型 ELF 重编译链见 `references/zero-elf-i18n-rebuild.md`。

## 用户报「未知错误」这类没头没尾的故障

- 先上真机取证再问：`ps aux`、`journalctl --since ...`、`find ~ -newermt ...`、应用配置目录有没有生成（没生成＝从没启动过）、`grim` 截屏。把查到的事实摆出来，再问清在哪个应用/设备/网页输的密码；别顺着「还是报错」猜根因。
- 应用「装好了」之后核对有没有被启动过：看 `~/.config/<app>` 是否出现，没有就是没打开过，不是崩了。
- **黑屏但机器其实在跑**（重开后黑屏、点屏幕没反应）：按电源键会触发内核 powerfail 驱动，根分区被紧急重挂只读、背光被调 0，机器并没关机，所以界面写不进去也亮不了。取证：`mount | grep ' / '` 看是否 ro、`dmesg | tail`、`uptime`；修法只有真重启 `sync; sudo -n reboot`，下次登录核 rw + 亮度 + 启动器进程。**别去改启动项/systemd/自动登录/内核 cmdline**：这类黑屏不是权限问题，改那些只会添乱。
- 编译、打包、批量改图一律在服务器或容器做，出 deb 再推到掌机；掌机只有一台，既要给人用又要真机测试，在掌机上起编译会被当场叫停（2026-12-21 19:00 原话「你做汉化也不需要占着机器啊」）。
- 启动器里回桌面是 **F10**（或 Tab 菜单「回桌面」）；长按 ESC 那条路在真机上行不通（ESC 单独读硬件，远程 UInput 注入测不出，别拿模拟结果当结论）。天枢原来也不支持长按 Esc 退——Esc 绑定的是取消/挂断/返回，没有长按判断（2026-12-21 爸爸点名要：长按约 0.8 秒退出回桌面，短按保留原行为，退出前存草稿/停播放录音/解帧缓冲锁）。
- 应用无声先分层取证再改：`pactl info` / `pactl list sinks short`（default sink 一般都是 `platform-sound`）/ `pactl list sink-inputs short` 看流有没有挂到 null sink、`amixer -c 1` 看 DACL/DACR；这些正常就转查应用自身（`strings <bin> | grep -iE 'soundfont|\.sf2'`、跑一次看日志）。自己验证音频别用 root 跑二进制：root 连 PulseAudio 会报 `audio context initialization failed: No backend`，那是身份问题不是应用坏了；用 `sudo -u admin env XDG_RUNTIME_DIR=/run/user/1000 <bin>`，并 `pactl list sink-inputs short` 确认出现新流。
- 用户抱怨设备体验（「朗读很慢」「真恶心」「有电音」「声音小」）时别先讲机制：先读设备端代码定位根因（语音走设备端 `speak()` / `console43.py` 的 `Call.playback()` + 服务端 `speech.py`），延迟排查见 `references/tianshu-deploy.md` 的「语音朗读延迟排查」节，音量与音质见同文件的「语音音质 / 音量排查」节（**音量是 PipeWire sink 60%，用 `wpctl set-volume` 调，别去 amixer**），回复只给一句根因 + 改法 + 多久生效，然后直接去改；320×170 小屏不贴代码、不列步骤。长回答读一半就断已实测定案：豆包实时语音单个会话累计约 60 秒音频就报 `55000000`，不是 240 字硬切也不是锁；修法是按累计音频轮换会话，测法与细节见 `tianshu-zero-ops` 技能。

- 打包必对账：2026-12-22 中文启动器包漏了自启动服务文件（键盘只由启动器读，按键全失效）、30 个菜单入口漏了计算器。每次出包按「菜单入口、程序文件、自启动服务」三张清单对账，装机重启后逐项确认再交。
- 答「是不是最新」三列对照：仓库（分支+commit）、设备装包（版本）、线上部署（端口+日期）；版本号大小不代表先后（2026-12-22 把领先的掌机 0.4.1 说成落后，被骂两次）。
- 原装 Flipper 海豚在 Zero 上只能 QEMU 模拟，别提交双系统；2026-12-22 拆 Kali 方案装上后画面只在隐藏虚拟显示口，实屏看不见，还折腾到设备重启。
