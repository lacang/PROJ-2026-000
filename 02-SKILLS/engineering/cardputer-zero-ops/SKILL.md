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
- 设备到手前只能读代码与文档审计，结论里不许写「实测通过」。

## 用户的验收口径

- 定位是「放在 Zero 设备上的一个 ChatGPT」：普通人拿起来就能问、能聊、能看回答；交互要简单、便捷、舒适。
- 审页面/交互按这个口径判：每个面板、按钮先问「对聊天有没有用」，开发者调试向的（终端镜像、文件浏览、token 门禁、二维码分享等）判鸡肋或该藏；再看从打开到能提问几步、45×10 小屏可读性、输入/发送/换行、滚动与长文阅读、错误提示、断线重连、语音有没有。
- 商店里的 AI 客户端候选：AgentZero（Pi 包装，WebUI + 终端镜像）、XiaoZhi（语音）、Clawputer（Claude Code）、Hermes Gadget / TinyHermes（对接本机 Hermes）、KimiRC、DeepSeek harness TUI。

## 派审计与修复（天枢）

- 审计：只读、新建 `audit/<topic>` 分支、报告写 `docs/AUDIT-*.md` 并拷一份到 `/opt/data/workspace/05_Reports/`、每条带 `文件:行号`、分「必须改 / 建议改 / 可忽略」、单列一节「还缺什么」；日志落 `/opt/data/tianshu-116/logs/`，派完挂一次性 cron 回收。
- 修复：爸爸说「派去修/改一个分支」时，从 main 新建 `fix/<topic>` 分支直接改，别只出报告。天枢 0.2.0 审计结论是「带聊天入口的运维终端」：必须改包括中文输入缺失（只有 ASCII 键映射）、快聊语音转写不确认就发、忙时监控页死路、数字键切助手被覆盖、清除对话清错对象；修复方向是首页即聊天、主菜单只留新对话/历史/切换助手/设置，监控页、常驻屏、容器重启、轮播收进二级或删。
- 验收：改完 `python3 -m py_compile zero.py gateway.py agent.py speech.py`，跑 `check_chat.py`、`test.py`，`bash build.sh` 出 `tianshu.deb`；没上真机不许写「实测通过」，只写「未上真机」。
- 部署拓扑与真机安装通道见 `references/tianshu-deploy.md`；围棋/死活题在 Zero 上的候选见 `references/zero-go-tsumego-options.md`。

## 真机删装应用 / 配 Colibri 模型

- SSH：`SSH_ASKPASS=/opt/data/cache/scratch/ap_zero.sh SSH_ASKPASS_REQUIRE=force DISPLAY=:0 setsid -w ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ConnectTimeout=30 admin@100.92.67.38 'bash -s' < 本地脚本.sh`；`sudo -n` 免密。scp 也要 askpass，所以传脚本用 `ssh 'bash -s' < file`。ConnectTimeout 别小于 25 秒，掌机 Wi-Fi 慢，10 秒会直接超时；连不上就重试，不是设备挂了。
- 远程后台跑脚本别写 `ssh 'cat > /tmp/x.sh && nohup bash /tmp/x.sh &' < file`：`&` 把整条 `cat && nohup` 链丢后台，SSH 一断 cat 被杀，落盘的 /tmp/x.sh 是 0 字节。改成 `ssh "echo <base64> | base64 -d > /tmp/x.sh; setsid nohup bash /tmp/x.sh > /tmp/x.log 2>&1 < /dev/null &"`，再轮询 `/tmp/x.log`。
- 引号坑：远程单引号里写 `dpkg-query -f='${Package}...'` 会被本地 shell 先展开成空；把命令放本地脚本文件里传过去。
- 菜单显示名 → 包名：以 `/usr/share/APPLaunch/applications/*.desktop` 的 `Name=` 为准（`cd /usr/share/APPLaunch/applications; for f in *.desktop; do printf '%s | ' "${f%.desktop}"; grep -m1 '^Name=' "$f" | cut -d= -f2-; done` 一次列全）；全表见 `references/zero-app-inventory.md`。以真机实测为准，工作区 09_Projects/掌机相机钦天监/ 的图标清单会滞后。
- 这些 .desktop 不归 dpkg 包管（`dpkg -L <pkg> | grep .desktop` 是空的，purge 也不会删图标）：purge 后要 `sudo -n rm -f /usr/share/APPLaunch/applications/<x>.desktop`，再 `systemctl --user restart APPLaunch`，否则菜单上留着死图标。
- 删：`nohup sudo -n apt-get purge -y <pkg...> > /tmp/purge.log 2>&1 &` 后台起再轮询（SD 卡慢，build dependency tree 就要 2–4 分钟，SSH 直跑会被超时杀掉但 apt 还在跑）。验收：`dpkg -l` 里没 `ii` 且 `/usr/share/APPLaunch/applications/` 里对应 .desktop 消失。
- 别在这台机器上跑整包 `apt-get autoremove`：镜像本来积着一堆旧孤儿（rime、python3-*、mpv 等），一把清会顺带带走还在用的。做法：purge 前 `apt-get -s autoremove | grep '^Remv ' | awk '{print $2}' | sort > /tmp/orphan_before.txt`，purge 后再取一份，`comm -13` 求新增孤儿，只 purge 这一份。
- 批量清机前先把原话里每个名字落成「删 / 留 / 未点名」三列，把「留」和「未点名」的清单发一句给他确认再执行；系统级组件（输入法、终端、启动器）除非点名否则不动。2026-12-20 删 `cardputer-pinyin` 后整机没中文输入法，删天枢·新版也被他喊「留下！！！」。
- 缩写点名的删单（「影音留 X」「玩具只留 Y」）先落成「菜单名 → 包名」对照再动手；读不准的字（「就下」既可读成下架也可读成留下）一律按保留处理，删不可逆，回复里点明哪几个拿不准先留的。
- 删错了要装回来：天枢源码和成品 deb 都在 `/opt/data/tianshu-116/`（`build-next.sh` 出 `tianshu-next.deb`，desktop 与图标随包走，`dpkg -i` 一步恢复）；传 deb 用 `ssh ... 'cat > /tmp/x.deb' < 本地.deb` 再 `sudo -n dpkg -i /tmp/x.deb`。
- 出厂自带的 ZClaw（`/usr/share/APPLaunch/bin/ZClaw`，底层 ZeroClaw）属 `applaunch` 主包，不是独立 deb：删 `.desktop` 只是藏图标、删不掉本体，purge `applaunch` 会连整个应用菜单一起带走。它需自填 API Key、引擎配置时联网下载，本机从未配置；与天枢功能重叠，想清就单独说，别当普通应用 purge。
- 删 `cardputer-pinyin` 后系统里别的 App 打不了中文（Colibri 自带 pinyin 词库不受影响）——删前说一句。
- Colibri 配置在 `~/.colibri/config.toml`（600）：`[model]` 段 `provider = "openai_compatible"`、`base_url`、`model`、`api_key`；实测用方舟 `https://ark.cn-beijing.volces.com/api/v3` + `deepseek-v4-1-flash-261214` + 方舟 key 可通。验收跑 `colibri ask "用一句话自我介绍"` 看是否回话；`colibri --help` 还有 configure / voice / gateway / auth weixin。
- Colibri 离线语音模型安装、仙剑一（xianjian1-zero）数据导入这类「给 App 补资源」的步骤见 `references/zero-app-resource-recipes.md`。

## 用户报「未知错误」这类没头没尾的故障

- 先上真机取证再问：`ps aux`、`journalctl --since ...`、`find ~ -newermt ...`、应用配置目录有没有生成（没生成＝从没启动过）、`grim` 截屏。把查到的事实摆出来，再问清在哪个应用/设备/网页输的密码；别顺着「还是报错」猜根因。
- 应用「装好了」之后核对有没有被启动过：看 `~/.config/<app>` 是否出现，没有就是没打开过，不是崩了。
