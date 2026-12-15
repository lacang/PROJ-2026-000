---
name: handheld-debian-remote-ops
description: Use when 要给跑 Debian 的掌机远程传文件装包. 走Mac跳板、传完校验、长超时后台.
version: 1.0
license: internal
author: Hermes Agent
metadata:
  hermes:
    tags: [handheld, debian, ssh, scp, remote-ops]
    related_skills: [delegated-work-supervision, cardputer-firmware-compile]
---

# 掌机 Debian 远程运维

## When to Use
通过 SSH 给跑 Debian 的 M5Stack Cardputer Zero 掌机传文件、装 deb 包、盘点配置时加载。容器直连不到掌机所在网段，必须走 Mac 跳板。从 GitHub 仓库取成品 deb 与校验文件、装完做无头渲染验收也走这里。

## 连接拓扑（实测）
- 容器/本机 `ssh admin@192.168.31.235` 会超时连不上；掌机在局域网，Mac 能连。
- 正确路径：`ssh mac 'ssh -i ~/.ssh/cardputer_zero_ed25519 admin@192.168.31.235 "<cmd>"'`，密钥只在 Mac 上。
- scp 同理：先 scp 到 Mac，再从 Mac 发：`ssh mac 'scp -i ~/.ssh/cardputer_zero_ed25519 <file> admin@192.168.31.235:/home/admin/'`。
- **大文件绝不进掌机 `/tmp`**：它是独立 tmpfs，只有约 177M，塞满后 rsync 续传和 tar 解压都报 `No space left on device`，而根分区 `df -h /` 还有 21G。一律放 `/home/admin/`，装完再删。

## 从仓库取成品制品（GitHub）
- `raw.githubusercontent.com` 直连会超时（60s / 0 字节）。两可靠通道：给 curl 加 `--proxy http://127.0.0.1:7890`；或走 GitHub API contents 端点拿 `content` 的 base64 再解码。两条路取到同一哈希更稳。
- 聊天窗口发来的附件**不等于仓库真包**。先 `sha256sum` 对比仓库的 SHA256SUMS，再看魔数 `od -A x -t x1z -N 8`（deb 必须是 `21 3c 61 72 63 68 3e` = `!<arch>`）。哈希不符或魔数乱码就是坏包：别装、别信"我核对过两份一致"，以仓库校验过的那份为准。
- `dpkg-deb -I <file>` 能读出 `Package/Version/Architecture/Depends/Description` 才是有效 deb；`dpkg-deb -c` 看清落盘路径（二进制、桌面入口、文档、字体）再决定怎么验。

## 传文件必校验（实测踩坑）
- scp 大文件走 WiFi 会**静默断流**：183M 的包只收到约 176M，scp 进程已退出、无报错，文件却是残缺的。别信退出码。
- 传完必须比对两端字节数 + MD5：Mac 用 `md5 -q <file>`，掌机用 `md5sum <file>`，此外 `stat -f%z`（Mac）与 `stat -c%s`（Linux）比字节数。对不上就重传，别拿残缺包去装。
- 掌机 `load average` 会飙到 10+，此时 SSH 握手卡在 banner exchange（`Connection timed out during banner exchange`）。给 `ConnectTimeout=60`，长命令放后台 `nohup ... > /tmp/x.log 2>&1 &`，隔一会儿读日志，别前台干等。
- 掌机内存小（约 352M + 112M swap），大文件 md5 校验放 Mac 侧算，别在掌机上跑重活。
- 长传输出错宁可从头重传并校验，也不在残缺包上继续操作。

## 盘点（动手前先看家底）
- 系统：`cat /etc/os-release`（Debian 13 trixie）、`uname -m`（aarch64）、`df -h /`。
- 已装包：`dpkg -l | grep '^ii'`；桌面入口：`/usr/share/APPLaunch/applications/*.desktop`。
- 要说清每个应用干嘛用，别靠包名猜——从 deb 元数据读一行描述：`dpkg-deb -f <file> Description | head -1`；描述为空的包再去看它自带的 README。
- 现成 deb 包、备份镜像、游戏 ROM 集中在 `/opt/data/zero-01/` 的 `dist/`、`kit/`、`kit/optional/` 下，动手前先盘清楚已有，别重复做。

## 远程命令与装包（实测）
- **别在 ssh 命令里嵌多层引号**：zsh 报 `unmatched "`，且反复浪费调用。把掌机侧命令写成 `.sh` → scp 到 `/home/admin/` → `ssh ... 'bash /home/admin/x.sh'` 一次跑完；Mac 侧用 `probe_*.sh` 包装两跳，后台 `nohup bash probe.sh > log 2>&1 &` 再读日志。
- **掌机侧脚本必须自己带 ssh 跳转层**：脚本里直接写 `/home/admin/...` 就得先 scp 到 Mac、`ssh mac 'bash /tmp/x.sh'` 执行，而脚本内部要把掌机命令包进 `ssh $PI 'bash -s' <<'REMOTE' … REMOTE`（或 `ssh $PI "cmd"`）。漏掉这层，脚本就在 Mac 本地跑，`mkdir /home/admin` 报 `Operation not supported`、结果写不进掌机，看起来像"跑了没结果"其实是跑错机器。ssh 选项用 `=`（`ConnectTimeout=20`），写成冒号会报 `no argument after keyword`。
- **别再嵌一层 `ssh mac 'bash -s' <<'OUTER'`**：外层 heredoc 会被管道吞掉，只回显脚本文本、不执行。固定可靠模式：本地写脚本 → scp 到 Mac → `ssh mac 'bash /tmp/x.sh'` → 结果落 Mac 本地文件 → `ssh mac cat` 读回。判断跑没跑先看 Mac 本地日志，别凭掌机侧文件在不在猜。
- **一条 SSH 会话跑完整条链**：续传→校验→解压→装包→修依赖写进同一个远程脚本，别每步新建握手（掌机握手按分钟计）。
- **Mac wrapper 脚本的日志必须写 Mac 本地路径**：掌机侧命令用 Mac 上的 `probe_*.sh` 包一层后台跑时，`> ~/xxx.out` 要落在 Mac 用户目录；若写成掌机的 `/home/admin/xxx.log`，Mac 没那目录，重定向静默失败、日志全丢，会误判成"没跑成/没传完"而白重传一遍。掌机侧输出只在 `ssh $HOST 'bash -s' >>~/log` 的 heredoc 里重定向到掌机路径。判断脚本到底跑没跑，先看 Mac 本地日志。
- **apt 官方源会假死**：`apt-get -f install` 卡在 deb.debian.org 下载能占 dpkg 锁 20+ 分钟、把 load 拖到 10+。把 `/etc/apt/sources.list.d/debian.sources` 的 `deb.debian.org` 换成 `mirrors.tuna.tsinghua.edu.cn`（先备份 `.bak`），`apt-get update` 从 21 分钟降到 21 秒。
- **卡死的 apt 先解锁再重试**：`ps aux | grep apt` 找 PID → `sudo -n kill -9 <pid>` → `sudo -n fuser -k /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock` → `sudo -n dpkg --configure -a`。
- **修依赖用非交互**：`DEBIAN_FRONTEND=noninteractive apt-get -f install -y`，避免确认提示卡住无人应答。
- **装完必须核对再报完成**：`dpkg -l | grep '^iU'`（半配置）应为空；逐包 `dpkg -l | grep "^ii  <pkg> "` 确认；`systemctl --user restart APPLaunch.service` 让新桌面图标出现；最后清掉传入的大包。
- **实际跑应用验证（实测）**：GUI 应用必须继承桌面会话环境才测得准。从 labwc 进程取环境：`LABPID=$(pgrep -u admin labwc|head -1); mapfile -t E < <(tr '\0' '\n' </proc/$LABPID/environ|grep -E '^(DISPLAY|WAYLAND_DISPLAY|XDG_RUNTIME_DIR|XAUTHORITY|XDG_SESSION_TYPE|DBUS_SESSION_BUS_ADDRESS|XDG_CURRENT_DESKTOP)=')`，然后 `env -i PATH=... HOME=/home/admin USER=admin "${E[@]}" bash -c "timeout 4 $exe"`。判据：**rc=124（timeout 杀）= 持续运行没崩 = 二进制和会话环境没坏**；rc=0 反而是秒退。绝对别用纯 `env -i` 不带继承环境去测——会因缺 DISPLAY/DBUS 全部秒退出 rc=0，得出假 OK。个别应用（voice-input、cz-peers）设计上必须从桌面图标/终端启动，命令行直跑会主动打环境提示后退出，不是坏。
  - **rc=124 只证明二进制活着，不等于用户点桌面图标能打开**：图标路径还受 APPLaunch 的 `DesktopExecIsSafe` 判定、残留进程占端口等影响。用户报"打不开"时，手动继承环境跑通**不算验收**、不能报"修好了"——必须走真实图标路径或验到实际画面。用户明确不认 SSH 手动启动当验收，反复误报"修好"比慢一点更伤。
- **GUI 应用“打不开”先分四层，别一层查到黑**：硬件 → 程序二进制 → 启动器/.desktop 图标 → 图形环境。每层有独立判据，逐层排除；完整配方见 `references/gui-app-troubleshooting.md`。
  - 硬件层：绕开官方 app 直接测设备，如摄像头用 `rpicam-still -o /tmp/x.jpg` 能出真 JPEG 就是硬件好。
  - 二进制层：`ldd <exe> | grep 'not found'` 找缺失 `.so`；补库后改报 `undefined symbol`、且逐个库版本都缺**不同**符号 → 判定二进制与系统库 ABI 错配，别再试版本，改用能跑的替代程序。
  - 启动器层：继承 labwc 环境直接跑 `.desktop` 的 `Exec`，rc=124（timeout 杀）=程序没坏，问题在图标配置或残留进程占端口。
  - 修复二法：坏二进制用替代程序顶上（改 `.desktop` 的 `Exec`，改前 `cp .bak`）；启动器被残留拖垮（脚本开头加启动前 `pkill` 清残留）。
- **有 `--render '<keys>' out.png` 无头模式时优先用它验收**：按键驱动的离线工具（罗盘/读数类）靠这个模式不依赖帧缓冲和键盘，SSH 会话里就能确定性出图。按键序列格式读仓库 `tests/native/render.sh`。判据：`rc=0` + PNG 尺寸对（读文件头 `struct.unpack('>II', d[16:24])`，如 `320 x 170`）+ 把 PNG scp 回本地用 vision_analyze 看一眼不是黑屏白屏。注意无头模式常把 `--help`/`--version` 也当非法参数、只回 usage 且 rc=1，别误判成程序坏。
- **dpkg -i 成功且依赖齐全后，别在不稳定 SSH 链路上跑 `apt-get -f install`**：会 Broken pipe，还可能假死占 dpkg 锁。先用 `for p in libc6 libstdc++6 libsqlite3-0 …; do dpkg -s $p >/dev/null 2>&1 && echo "$p OK" || echo "$p MISSING"; done` 逐项核对，再直接测已装二进制。

- 可复制的完整配方见 `references/deb-install-and-repair.md`。
- 往模拟器灌游戏（GBA/ROM）见 `references/game-rom-loading.md`。
- 调整熄屏/休眠/充电保持唤醒见 `references/power-management.md`。
- 配置全局代理 / 翻墙（czproxy 自带 mihomo + 订阅链接，先验证后开 TUN）见 `references/proxy-setup.md`。
- 给掌机应用导入登录态（如 ZeroTube 的 YouTube cookies.txt）见 `references/app-cookies.md`。

## 交付纪律
- 这是长活：按 `delegated-work-supervision` 铁律一回话，前台只回话，传输/装包放后台，别用 sleep 轮询吞掉回话窗口。
- **排障类任务先给阶段性结论再深挖**：连续探测几轮就先回一句“已排除哪几层、现在查哪层”，别把整套排查跑完才开口。用户连发追问就是回话窗口被吞的信号，比晚几分钟给结论更伤。
- **后台持续运行用 `terminal(background=true, notify=true)`**：不要在前台 `terminal` 命令里用 `&` / `nohup` / `setsid` / `disown`，运行时会拒绝执行整条命令并报错，白耗一轮。掌机上要长期驻留的程序，用后台任务启动后立刻回话。
- **绝不在前台 `terminal` 调用里串 `sleep 100; ssh ... cat log`**：这一条命令就把回话窗口堵死 100 秒，用户连发几条催消息都得不到回应，比活没干完严重得多。正确做法：用 `terminal(background=true, notify=true)` 起后台、发完立刻回文本，靠通知或下次调用读日志；后台跑着时用户发消息，先回一句文本再继续查日志。
- **给用户报结果前自己先验证**：说"某站通了"之前必须真跑 `curl ... -w '%{http_code}'` 看到 200；只拿出口 IP 是境外就推断"翻墙全通"会被 DNS 污染打脸（见 `references/proxy-setup.md`）。报之前测具体目标站，报不出来就直说还没验证，别先报喜再改口。
- **后台任务期间用户发消息，先回一句文本再继续查日志**：用户催回是第一优先级，日志晚读几十秒无妨，不回消息会被骂。这一句必须带**具体现状**——哪步成了、卡在哪一步、卡在什么现象上，别只回「等通知 / 还在跑」这种空话；用户对空话会直接骂「还没成功吗」。确实不知道就直说不知道，并给出下一步动作。
- **命令经 `| grep`/`| head` 管道时 `output_preview` 是空的，别当成卡死**：管道全缓冲，SSH 输出要等进程退出才一次性刷出；中途 poll 只看得到空 preview。这类命令靠 `notify_on_complete` 一次到位，别隔几秒 poll 一遍——重复 poll 既烧回话窗口又拿不到新信息。`notify_on_complete=true` 的后台任务，poll 一次看到空 preview 就收手，工具会明确提示「别再 poll」——照做，回话等通知，别连着 poll 七八次。真要看中间进度，就别接管道、让输出直写日志文件再单独读。
- **`tailscale up` 无 authkey 会挂住**：它会打印 AuthURL 后一直等交互登录，前台命令看着像卡死。要么 `--authkey=<key>` 一步登录（见 remote-browser-cdp-ops 技能），要么开头 `timeout 60` 兜底先清残留 `pkill -f 'tailscale up'`。判定登录成功用 `tailscale status` 出节点 + `tailscale ip -4` 出地址，别看 `up` 的退出码。
