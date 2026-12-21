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
通过 SSH 给跑 Debian 的 M5Stack Cardputer Zero 掌机传文件、装 deb 包、盘点配置时加载。容器连不到家用局域网网段，**首选直连 tailnet IP**（22 口，地址与账号见 <本机凭据文件>.md；容器所在服务器在 tailnet 里），Mac 跳板只在 tailnet 不通时备用。从 GitHub 仓库取成品 deb 与校验文件、装完做无头渲染验收也走这里。

## 连接拓扑（实测）
- 容器/本机 `ssh admin@192.168.31.235` 会超时连不上；掌机在局域网，Mac 能连。
- **Tailscale 直连是当前主路径（实测）**：容器可直接 `ssh admin@<掌机 tailnet IP>` 到 22 口（容器宿主机在 tailnet 里，延迟数百毫秒）。Mac 上没有 `tailscale` CLI/App、连不了 tailnet IP，别经 Mac 去连。掌机只有密码（账号 admin，密码查 <本机凭据文件>.md）没有容器公钥时，用下面 SSH_ASKPASS 方式喂密码直连，固定带 `-o ConnectTimeout=20 -o StrictHostKeyChecking=no -o NumberOfPasswordPrompts=1`。
- 正确路径（局域网备选）：`ssh mac 'ssh -i ~/.ssh/cardputer_zero_ed25519 admin@192.168.31.235 "<cmd>"'`，密钥只在 Mac 上。
- **连接失败先判路径活着没，别只当认证错**：容器→Mac 走跳板 `127.0.0.1:2222` 反向隧道，隧道会断（`ss -ltnp | grep 2222` 无监听、容器 `ssh mac` 报 `channel 0: open failed` / `stdio forwarding failed` 就是隧道掉了，不是密码问题）。隧道断了设备侧一切探测都做不了。
- **新刷系统/Tailscale 设备：认证没建好时立刻止损，别轮试用户名和 key**：`tailscale status` 看到设备在线、`Permission denied (publickey,password)` 且 banner 提示 `valid user has been set up`，说明是首次开机、用户映射和公钥都没注入，不是找对用户名就能连。`tailscale ssh` 强制严格校验 host key、`-o` 参数不收，容器侧无 sshpass/paramiko 时别在这上面耗。直接告诉用户：设备本机登录一次或接回 USB，先把 Hermes 公钥注入 `authorized_keys` 再谈远程设置。换网段/重刷后旧 key（如 `cardputer_zero_ed25519`）大概率已失效，别默认它还管用。
- **认证坏掉后用户改提「换个远控工具吧，远程太费劲」（PiuLink/ToDesk/anydesk 之类）：先点破换工具治不了本，别真去下载安装验证**：换工具只换了控制通道，任何远控的被控端都得先能在目标机上成功登录一次才能装；认证进不去时没有一个远控工具能绕过这一步。明确回「卡的是认证不是通道，先把登录凭据解决」，再判断是否值得深挖那个工具本身。工具线索可以先 web_search + 仓库核实并落台账，但结论要落到它解不解决眼前这个故障。
- **容器要连只有密码、没有密钥的另一台主机（如登服务器查 `tailscale status` 找掌机 tailnet IP），且没装 sshpass/paramiko 时，用 SSH_ASKPASS 喂密码，不要交互等输入**：先把密码文件写成 600 的 helper 脚本 `#!/bin/sh` + `cat <密码文件>`，再 `env SSH_ASKPASS=<helper> SSH_ASKPASS_REQUIRE=force DISPLAY=:0 setsid ssh -o StrictHostKeyChecking=no <user>@<host> '<cmd>' < /dev/null`。`setsid` + `< /dev/null` 让它不占 TTY、不挂起，`SSH_ASKPASS_REQUIRE=force` 强制走 askpass，`DISPLAY` 只是满足触发条件（无需真桌面；实测不写 DISPLAY、用 `setsid -w` 也能连上）。连掌机本身同样可用这条（密码认证已就绪时）；「设备认证没建好别耗」说的是设备端还没建账号/没开密码登录的情况，两回事。
- 设备可能同时挂在局域网和 Tailscale（`tailscale status` 里 `cardputer-zero`）两套地址；局域网断时用 tailnet IP 是备选，但同样要先确认认证已就绪。
- **tailnet IP + 跳板 `-W` 转发是 Mac 反向隧道断掉后的可靠主路径**：只要有一台能到 tailnet 的跳板机，用 `ssh -i <本机私钥> -o ProxyCommand="ssh <跳板机> -W %h:%p" <用户>@<tailnet-ip>` 直连设备，不依赖 Mac 反向隧道（隧道断时容器 `ssh mac` 报 `channel 0: open failed`）。先 `tailscale status` 确认设备在线和 tailnet IP 再走这条。
- **登录被拒先查自己公钥在不在设备里，别轮试用户名/key**：`authorized_keys` 可并列多把公钥，加自己那行不会顶掉 Codex 或别人已有的 key，双方能同时访问。确认自己公钥不在设备里时，让当前有设备访问权的一方（用户本人/手机 Codex）把自己的 `ssh-ed25519 ...` **追加**进设备 `~/.ssh/authorized_keys`（追加不覆盖，对方的 key 留着别删），到位后立刻重试登录，别继续猜认证方式。
- scp 同理：先 scp 到 Mac，再从 Mac 发：`ssh mac 'scp -i ~/.ssh/cardputer_zero_ed25519 <file> admin@192.168.31.235:/home/admin/'`。
- **大文件绝不进掌机 `/tmp`**：它是独立 tmpfs，只有约 177M，塞满后 rsync 续传和 tar 解压都报 `No space left on device`，而根分区 `df -h /` 还有 21G。一律放 `/home/admin/`，装完再删。

## 给掌机开通免密 key + alias（把访问权交给 DSH 等同一台机上的别的会话）

掌机只开了密码登录、要把它交给另一个会话（服务器 DSH / 子代理）时，别把密码写进任务书，给它配一把 key + 一个 `ssh <alias>`：

1. `ssh-keygen -t ed25519 -f <本机凭据文件>/id_zero -N "" -C "<用途标签>"`。
2. 用 SSH_ASKPASS 密码通道装公钥，**追加不覆盖**（`authorized_keys` 里原有的 key 别删）：先 `ssh ... 'cat > /tmp/id_zero.pub' < id_zero.pub`，再 `ssh ... 'bash -s' < install.sh`，install.sh 里 `mkdir -p ~/.ssh && chmod 700 ~/.ssh; touch ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys; grep -qF "$PUB" ~/.ssh/authorized_keys || echo "$PUB" >> ~/.ssh/authorized_keys`（`$PUB` 从 `/tmp/id_zero.pub` 读）。
3. 在 `<本机凭据文件>/config` 追加 `Host zero` 块：`HostName <tailnet IP>`、`User admin`、`IdentityFile <本机凭据文件>/id_zero`、`IdentitiesOnly yes`、`StrictHostKeyChecking no`、`UserKnownHostsFile /dev/null`、`ConnectTimeout 30`、`ServerAliveInterval 15`、`ServerAliveCountMax 3`。
4. 验收：`ssh -o BatchMode=yes zero 'hostname; id -un; sudo -n true && echo SUDO_OK'`，应回 `GrayX / admin / SUDO_OK`。

- **OpenSSH 按 passwd 里的家目录找 `~/.ssh`，不认 `$HOME` 环境变量**：本容器 `getent passwd hermes` 家目录是 `/opt/data`，所以即使 `HOME=/opt/data/home`，ssh 仍读 `<本机凭据文件>/config`；把 config 写到 `/opt/data/home/.ssh/` 会被完全忽略（`ssh zero` 报 `Could not resolve hostname`）。写完用 `ssh -G <alias> | grep -E '^(hostname|user|identityfile)'` 确认真的读进去了。key/config 权限 600，目录 700。
- 同一个 Unix 用户（hermes）的所有会话（Hermes 主会话、服务器 DSH 的 bash 工具）读同一份 `<本机凭据文件>/config`，配一次两边都能 `ssh zero`；目标机 `sudo -n` 免密即可直接装包/重启服务。

## 从仓库取成品制品（GitHub）
- `raw.githubusercontent.com` 直连会超时（60s / 0 字节）。两可靠通道：给 curl 加 `--proxy http://127.0.0.1:7890`；或走 GitHub API contents 端点拿 `content` 的 base64 再解码。两条路取到同一哈希更稳。
- 聊天窗口发来的附件**不等于仓库真包**。先 `sha256sum` 对比仓库的 SHA256SUMS，再看魔数 `od -A x -t x1z -N 8`（deb 必须是 `21 3c 61 72 63 68 3e` = `!<arch>`）。哈希不符或魔数乱码就是坏包：别装、别信"我核对过两份一致"，以仓库校验过的那份为准。
- `dpkg-deb -I <file>` 能读出 `Package/Version/Architecture/Depends/Description` 才是有效 deb；`dpkg-deb -c` 看清落盘路径（二进制、桌面入口、文档、字体）再决定怎么验。
- **几十 MB 级的 release 资产别在容器里下**：容器到 GitHub release 下载会断流（TLS `unexpected eof`、卡 0 字节、`-C -` 续传也只凑出残缺文件），白耗十分钟。直接在掌机上 `curl -sL -C - -o <file>` 下载（掌机网络到 GitHub 通，47MB 一次成功），拿 release 页标的 sha256 现场校验，再 `dpkg -i`。
- **applaunch/Store 升级的前置与无头验收**：升级前 `dpkg --audit` 必须为空、`ps aux | grep -E 'apt|dpkg'` 无安装进程（有装一半的活时升级会留半配置包）；装完 `dpkg -l applaunch` 核版本、`dpkg --audit` 复核为空。商店功能不碰屏幕也能验：`/usr/share/APPLaunch/bin/M5CardputerZero-AppStore --sync`（期望 `SYNC 1 0 0 <N> Catalog synced`）→ `--summary`（期望 `META 1 <N> apps/1 registries`；`0 apps` = 目录没同步上）→ `--registries` / `--regions` 看镜像与区域。Store 只认 GitHub / CN 两个内置镜像，自动区域按**本地时区**选（时区 Etc/GMT-8 会选 GitHub），要 CN 镜像须在设置里显式选 CN。
- **Store 空目录（`META 1 0 apps/0 registries`）+ 断言崩溃是旧 APPLaunch 的已知 bug，处置是升到 ≥0.6.110 的 launcher deb，不是在设置里反复切镜像**：旧版用 libhv async 客户端，自动区域在同步成功前就被保存，于是保存的镜像与磁盘缓存对不上 → 摘要空、随即网络请求触发 libhv 事件环断言。新包在 `CardputerZero/launcher` 仓库的 `launcher-v<版本>` release 里，资产名形如 `applaunch_<版本>-m5stack1_arm64.deb`；在设备上直接下、sha256 比对、`sudo -n dpkg -i`。升级后首次 `--sync` 会重拉目录，同步完再 `--summary` 看 app 数；旧版自定义 registry URL 全部失效。

## 传文件必校验（实测踩坑）
- scp 大文件走 WiFi 会**静默断流**：183M 的包只收到约 176M，scp 进程已退出、无报错，文件却是残缺的。别信退出码。
- 传完必须比对两端字节数 + MD5：Mac 用 `md5 -q <file>`，掌机用 `md5sum <file>`，此外 `stat -f%z`（Mac）与 `stat -c%s`（Linux）比字节数。对不上就重传，别拿残缺包去装。
- **ProxyCommand 含空格必须整体加引号，否则 scp 静默失败**：把 `-o ProxyCommand=ssh ... -W %h:%p ...` 存进变量再以 `-o $JUMP` 展开，会被 shell 按空格拆成多个参数、scp 直接失败。用 bash 数组 `SSHOPT=(-i "$KEY" -o "$PC" -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null)`，其中 `$PC` 是完整 `ProxyCommand=...` 字符串、以单个 `-o "$PC"` 传入，再 `scp "${SSHOPT[@]}" ...`。
- **scp 接 `| grep`/`| head` 管道后 `$?` 是 grep 的退出码，不是 scp 的**：会看到 rc=1 却文件已到、或 rc=0 却没传到。判断传输成败只在远端 `md5sum` 复核，绝不读管道后的 rc；要在脚本里裸跑 scp 并当场 `rc=$?`（不接管道），最后仍以目标端 MD5 为准。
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
- **apt 报连不上 `198.18.0.x` = 停掉的 mihomo/czproxy 留在 `/etc/hosts` 的 fake-ip 残留**：日志出现 `Unable to connect to archive.raspberrypi.com:http: [IP: 198.18.0.6 80]` 或连接超时，先 `grep -n 198.18 /etc/hosts`——代理劫持 DNS 时写入的行（如 `198.18.0.5 archive.raspberrypi.com`）停掉服务后不会自己消失。备份后 `sudo -n sed -i '/archive.raspberrypi.com/d' /etc/hosts`，再 `curl -sI http://archive.raspberrypi.com/debian/dists/trixie/Release` 见到 HTTP 200 即通；`getent hosts` 可能还回旧假 IP（缓存），以 curl 实际结果为准。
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
- **要真机看画面/测交互（不只是 rc=124 证明活着）**：画在 wayland compositor 的应用用 grim 截图；画在 `/dev/fb0` 的嵌入式应用 grim 抓不到，要直读帧缓冲；带 debug/lab 通道的应用优先走 debug 工具读屏发键；必须测实体按键时用 uinput 虚拟键盘临时注入。完整手法见 `references/gui-app-live-testing.md`。
- **dpkg -i 成功且依赖齐全后，别在不稳定 SSH 链路上跑 `apt-get -f install`**：会 Broken pipe，还可能假死占 dpkg 锁。先用 `for p in libc6 libstdc++6 libsqlite3-0 …; do dpkg -s $p >/dev/null 2>&1 && echo "$p OK" || echo "$p MISSING"; done` 逐项核对，再直接测已装二进制。

- 可复制的完整配方见 `references/deb-install-and-repair.md`。
- 往模拟器灌游戏（GBA/ROM）见 `references/game-rom-loading.md`。
- 调整熄屏/休眠/充电保持唤醒，以及按电源键后黑屏/回不到 APP 选择页（powerfail-suo 根分区只读）见 `references/power-management.md`。
- 真机实测 GUI 应用（看画面 + 测交互：lab/debug 通道、直读 fb0、uinput 注入、截图验收）见 `references/gui-app-live-testing.md`。
- 配置全局代理 / 翻墙（czproxy 自带 mihomo + 订阅链接，先验证后开 TUN）见 `references/proxy-setup.md`。
- 给掌机应用导入登录态（如 ZeroTube 的 YouTube cookies.txt）见 `references/app-cookies.md`。
- 用户甩一批应用名要从应用商店 registry 批量装（share_code 定位、大 registry 设备端解析、状态文件驱动的后台安装脚本）见 `references/appstore-registry-batch-install.md`。

## 交付纪律
- 这是长活：按 `delegated-work-supervision` 铁律一回话，前台只回话，传输/装包放后台，别用 sleep 轮询吞掉回话窗口。
- **排障类任务先给阶段性结论再深挖**：连续探测几轮就先回一句“已排除哪几层、现在查哪层”，别把整套排查跑完才开口。用户连发追问就是回话窗口被吞的信号，比晚几分钟给结论更伤。
- **实测软件的汇报直接给结论 + 截图路径，别铺陈过程**：用户要的是“测了没、过没过”，每个软件一行列通过项和截图路径即可。用户明确反感在给出作品/结果前堆过程解释——过程留给自己和日志，回复只给结果。
- **后台持续运行用 `terminal(background=true, notify=true)`**：不要在前台 `terminal` 命令里用 `&` / `nohup` / `setsid` / `disown`，运行时会拒绝执行整条命令并报错，白耗一轮。掌机上要长期驻留的程序，用后台任务启动后立刻回话。
- **绝不在前台 `terminal` 调用里串 `sleep 100; ssh ... cat log`**：这一条命令就把回话窗口堵死 100 秒，用户连发几条催消息都得不到回应，比活没干完严重得多。正确做法：用 `terminal(background=true, notify=true)` 起后台、发完立刻回文本，靠通知或下次调用读日志；后台跑着时用户发消息，先回一句文本再继续查日志。
- **给用户报结果前自己先验证**：说"某站通了"之前必须真跑 `curl ... -w '%{http_code}'` 看到 200；只拿出口 IP 是境外就推断"翻墙全通"会被 DNS 污染打脸（见 `references/proxy-setup.md`）。报之前测具体目标站，报不出来就直说还没验证，别先报喜再改口。
- **报"后台在装/在跑"前先验目标身份**：多级跳板里命令可能因嵌套引号落在 Mac/容器本地，仍回 `STARTED pid=...`。远程脚本首行落 `hostname/uname -m/whoami`，跑前核对是掌机（aarch64+trixie+admin），再 `pgrep` 确认进程在目标机上；两项缺一就是幻影进度，别报。批量装包完整核对见 `references/appstore-registry-batch-install.md`。
- **后台任务期间用户发消息，先回一句文本再继续查日志**：用户催回是第一优先级，日志晚读几十秒无妨，不回消息会被骂。这一句必须带**具体现状**——哪步成了、卡在哪一步、卡在什么现象上，别只回「等通知 / 还在跑」这种空话；用户对空话会直接骂「还没成功吗」。确实不知道就直说不知道，并给出下一步动作。
- **命令经 `| grep`/`| head` 管道时 `output_preview` 是空的，别当成卡死**：管道全缓冲，SSH 输出要等进程退出才一次性刷出；中途 poll 只看得到空 preview。这类命令靠 `notify_on_complete` 一次到位，别隔几秒 poll 一遍——重复 poll 既烧回话窗口又拿不到新信息。`notify_on_complete=true` 的后台任务，poll 一次看到空 preview 就收手，工具会明确提示「别再 poll」——照做，回话等通知，别连着 poll 七八次。真要看中间进度，就别接管道、让输出直写日志文件再单独读。
- **`tailscale up` 无 authkey 会挂住**：它会打印 AuthURL 后一直等交互登录，前台命令看着像卡死。要么 `--authkey=<key>` 一步登录（见 remote-browser-cdp-ops 技能），要么开头 `timeout 60` 兜底先清残留 `pkill -f 'tailscale up'`。判定登录成功用 `tailscale status` 出节点 + `tailscale ip -4` 出地址，别看 `up` 的退出码。
