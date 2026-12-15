# 掌机全局代理 / 翻墙配置（czproxy + 订阅）

## 谁在管 / 先盘现成的
- 掌机已装 czproxy（`/usr/share/APPLaunch/bin/czproxy`），**自带 arm64 mihomo 二进制** `/usr/share/APPLaunch/bin/mihomo`（约 57MB）和配置模板 `/usr/share/APPLaunch/bin/czproxy-config.yaml`。先用现成的，别自己下载 arm64 二进制——GitHub release 下载慢且反复重试，纯浪费时间。
- 模板用 `proxy-providers` 从订阅链接自动拉节点 + 缓存 + 健康检查，配好后开 TUN 全局接管。模板 `tun.route-exclude-address` 已绕过 10/172.16/192.168 网段，保住 SSH/局域网访问，别删。
- 订阅链接在本机 `<本机凭据文件>`（600 权限，一行 URL）。`cat` 读出来直接用于配置，不外泄、不打印到聊天。本机自己的 mihomo 代理在 `127.0.0.1:7890`，可作验证基准。

## 配置步骤
1. 复制模板到掌机 `~/.config/czproxy/config.yaml`（mihomo `-d` 指向的目录），`chmod 600`。
2. `proxy-providers.czproxy-sub.url` 填订阅链接；`tun.enable` **先设 false** 验证，再开全局。
3. 官方 `czproxy-mihomo.service` 写死 `User=pi`，但掌机只有 admin（uid 1000）、没有 pi 用户，所以它是 dead/disabled——**别用官方 service**。自建 `~/.config/systemd/user/czproxy-admin.service`：
   - `ExecStart=/usr/share/APPLaunch/bin/mihomo -d /home/admin/.config/czproxy`
   - `Environment=GOMEMLIMIT=100MiB`、`GOGC=50`、`GODEBUG=madvdontneed=1`，`MemoryMax=200M`（掌机内存约 352M，必须兜底）
   - `Restart=always`、`RestartSec=3`、`WantedBy=default.target`
4. ssh 里操作 `systemctl --user` 先导出用户总线：`export XDG_RUNTIME_DIR=/run/user/$(id -u); export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus`。
5. `systemctl --user daemon-reload && enable --now`，等节点拉取，看 `~/.config/czproxy/providers/sub.yaml` 是否生成（有内容=订阅成功）。

## 先验证后开全局（防止把自己锁在门外）
- 第一阶段保持 `tun.enable: false`，重启服务，`curl -x http://127.0.0.1:7890 https://api.ipify.org` 拿到境外 IP 即节点通。
- 第二阶段再把 `tun.enable: true` 覆盖配置、重启，`curl https://api.ipify.org`（不带 -x）走全局；同时验证国内站直连仍快、SSH 没断、`getent hosts` 能解析。
- TUN 模式下默认路由仍是 wlan0（走 policy routing），属正常，不是没生效。

## DNS 是最容易被忽略的一层（实测根因）
代理隧道、节点、出口 IP 全正常，但某些站（典型 youtube.com、google.com）就是连不上——**先查 DNS 解析结果，别急着换节点**。
- 判据：`getent ahostsv4 www.youtube.com` 若解析到 `157.240.7.x` 这类真实但被污染的 IP，就是 DNS 污染：域名没走代理的 DNS，被路由器/WLAN 下发的 DNS 带偏，请求根本没进隧道。走 mihomo fake-ip 时应解析到 `198.18.x.x`（fake-ip 段）。
- 成因：mihomo DNS 正常监听 `127.0.0.1:53`，但 `/etc/resolv.conf` 是 NetworkManager 生成的、指向路由器（如 `192.168.31.1`），系统压根没用 mihomo 的 DNS；TUN 建起来也不会自动改系统 resolver。
- 修复：改当前 Wi-Fi 连接的 DNS，而非直接改 `/etc/resolv.conf`（会被 NetworkManager 重写）：
  - `sudo nmcli con show --active` 找到连接名（如 Xiaomi_xxx）。
  - `sudo nmcli con mod <连接名> ipv4.dns "127.0.0.1" ipv4.ignore-auto-dns yes`（IPv6 同理设 `ipv6.dns 127.0.0.1` `ipv6.ignore-auto-dns yes`）。
  - `sudo nmcli con up <连接名>` 重新激活（不断 WiFi），`cat /etc/resolv.conf` 确认变成 `nameserver 127.0.0.1`。
  - 再 `getent ahostsv4 www.youtube.com` 应得 `198.18.x.x`，`curl https://www.youtube.com` 应得 200，同时国内站仍通。可回滚：记住原 DNS（路由器 IP）改回去即可。
- 排查顺序（省时间）：先看 `ip -br link` 有无 TUN 网卡（如 Meta）→ 再看 mihomo DNS 是否在 `127.0.0.1:53` 监听（`ss -lunp | grep :53`）→ 再看 `getent` 解析结果是否 fake-ip → 最后才怀疑节点。上一节日志里 `gstatic.com/generate_204` 超时是探活假象，不作为节点坏的判断依据。
- 换节点测试用 mihomo API：`curl -X PUT -H 'Content-Type: application/json' --data '{"name":"<节点名>"}' http://127.0.0.1:9090/proxies/<策略组名>`；节点列表从 `curl -s http://127.0.0.1:9090/proxies` 取（过滤 type 为 Selector/URLTest/Fallback/Direct/Reject 的策略组）。但 DNS 没修好前换节点是白费。

## apt 装包在 TUN 下的假死（实测根因）
代理名师出高徒地把国内镜像源也解析成 fake-ip（`198.18.0.x`）走节点，apt 下载报 `SSL connection failed: unexpected eof while reading`、装包退出码 100——不是源坏了，是镜像流量被塞进代理隧道后 TLS 被掐。
- 判据：`apt-get install` 下载失败的 URL 域名（如 `mirrors.tuna.tsinghua.edu.cn`）在 `curl` 里超时/SSL EOF；同一 URL 加直连规则后秒回 200（0.3s 内）即坐实。
- 修复：往 `~/.config/czproxy/config.yaml` 的规则段插一条直连（`DOMAIN-SUFFIX,<镜像域名>,DIRECT,no-resolve`），`no-resolve` 防止 DNS 再被 fake-ip 带偏；重载用 `curl -X PUT http://127.0.0.1:9090/configs -H 'Content-Type: application/json' -d '{"path":"/home/admin/.config/czproxy/config.yaml"}'`（无 secret 时直接省略 Authorization 头），HTTP 204 即生效。别重启 mihomo，重载更快不断网。
- 之前已加过的国内直连（如 aliyuncs.com、ipinfo.io）不要动，只补缺的镜像域名。国外域名（如 cardputer.cc）加到 DIRECT 反而从 6s 劣化到 20s，别乱加。
- 修完重装带 `--fix-missing -o Acquire::Retries=3`，装完 `tailscale version`/`dpkg -l` 核对，别只看退出码。

## Tailscale 入网在 TUN 下被 fake-ip 卡住（实测根因）
掌机装好 `tailscale` CLI 后，`tailscale up --authkey=...` 失败、`tailscale status` 报 `NeedsLogin` / `no current Tailscale IPs`，日志里 `doLogin hasUrl=false`——**先看控制面域名解析，别以为是 auth key 失效或账号问题**。
- 根因：`controlplane.tailscale.com` 被 mihomo 解析成 fake-ip（`198.18.0.x`）走节点，控制面握手根本连不出去，auth key 再对也登不上。auth key 是一次性的，失败一次可能已被消费，别拿同一把反复试；先修网络再让用户在控制台重新生成。
- 修法同镜像源：往 `~/.config/czproxy/config.yaml` 规则段插 `DOMAIN-SUFFIX,tailscale.com,DIRECT,no-resolve` 和 `DOMAIN-SUFFIX,tailscale.net,DIRECT,no-resolve`，`no-resolve` 防止 DNS 再被带偏；重载配置（HTTP 204），`getent hosts controlplane.tailscale.com` 不再落在 `198.18` 段才算生效。
- 控制面通了再 `pkill -f 'tailscale up'` 清残留、`timeout 60 sudo -n tailscale up --authkey=<新key> --hostname=<名>`，最后 `tailscale status` 出节点 + `tailscale ip -4` 出地址才算入网成功。
- auth key 只在已登录控制台现场生成、写本机文件、变量带入命令，绝不回显到聊天或日志（见 remote-browser-cdp-ops 技能）。

## 坑
- mihomo 日志里健康探活 `gstatic.com/generate_204` 超时报错是假象，不代表节点不能用——以实际 `curl -x ... api.ipify.org` 的境外出口 IP 为准，别被日志误导后反复重配。
- 改配置后 `systemctl --user restart czproxy-admin.service`，等约 20 秒让 TUN/节点起来再测，别立刻判失败。
- 用户看到的"翻墙/能不能连某站"往往还牵扯第二层凭据（如 YouTube 要 cookies.txt 登录），代理通 ≠ 应用可用；分清网络层和登录层，别混为一谈。
