---
name: lan-admin-access
description: "登录 LAN 内设备后台做只读体检。"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [LAN, router, admin, ssh-tunnel, reverse-proxy, container]
    related_skills: [remote-browser-cdp-ops, nginx-service-gateway]
---

# 从隔离容器进局域网设备管理后台

## When to Use

- 用户问「能不能进我路由器后台看看 / 优化一下网络」。
- 容器在 Docker bridge（`172.17.x`），够不到局域网网关设备的管理页。
- 设备管理页只在 LAN 内可达，登录还要前端算 token/nonce。

## 默认只读，改动要拍板

- 进后台先只读取状态、设备列表、外网质量，不主动改任何设置。
- 改信道 / QoS / 固件这类会断网或不可逆的动作，先给结论和证据，等用户明确点头再动；不点头就不动。
- 用户在旁边时结论先行、短句，不堆过程。

## 用户点头后的写操作

- 先全量备份当前配置到文件，再 dryrun 打印待提交参数核对，最后才真正提交；参数没核清就不提交。
- 写接口里的「频段编号 / 索引」字段不要按直觉猜：从配置结构或页面 JS 实证映射关系，确认无误再写。写错索引的动作会改错对象（例如把 5G 配置写进 2.4G，导致双频段 SSID 撞名、IoT 掉线）。
- 验证「改没改成功」要读实际生效字段，不读配置模式字段；`0` 常表示「自动」而非真实值，读错字段会把成功误判为失败并触发无谓回滚。
- 改 WiFi 后等约 30–45 秒让无线重启再验证，重启期间读接口返回空或瞬时报错是正常的，轮询重试而不是立刻回滚。
- 提交后带自动回滚：验证不通过就用备份参数写回，别把设备留在半配置状态。
- 小米改 WiFi 的具体字段、索引映射与可写接口见 `references/xiaomi-wifi-config-write.md`。

## 步骤（按顺序，卡在哪一步就从哪一步查）

### 1. 确认容器够不够得到

`ip route`、`hostname -I` 看是不是 Docker 网段。`172.17.x` 通常够不到 `192.168.x` 网关——别在容器里反复 curl 超时。

### 2. 借 LAN 里的跳板做端口转发

用户有一台在 LAN 内、能 `ssh` 的 Mac/主机时，后台跑：

```bash
ssh -L <local_port>:<gateway_ip>:80 -N <jump_host>
```

- 跳板机别名未必写在 `~/.ssh/config`（可能整个文件为空）。先短超时批量探测候选名确认哪个免密可达，再建隧道：`for h in mac <其他候选>; do timeout 4 ssh -o BatchMode=yes -o ConnectTimeout=3 "$h" 'echo OK' 2>/dev/null && echo 通:$h; done`，别直接假设某个名字能用。
- 用后台方式起（`terminal(background=true)`），别在对话里前台挂住。
- 从 agent 建隧道用裸 `ssh -N -L`，不追加远端命令；追加命令会让调用一直等到它结束。
- **隧道「半死」要先判死再修**：`ss -tlnp | grep 2222` 有监听、`ssh -T <jump>` 也通，但 `ssh <jump_host>` 卡在 banner exchange 超时——这不是隧道没起，是僵死连接。硬证据：`ss -tnp | grep :2222` 有一堆 `CLOSE-WAIT`，且服务器侧 `ps ... grep 'sshd: tunnel'` 有会话但连不上。解法：kill 掉服务器上那个僵死的 tunnel sshd 会话（确认是它，别误杀管理会话），Mac 侧 launchd 会在约 10–15 秒自愈重连；等一会儿再 `ss -tlnp` 看是否冒出新 PID、etime 很短，然后用 `ssh <jump> 'echo OK'` 复验。别在用户 WiFi 刚恢复时反复重建隧道——先确认是僵死而不是没网。
- **WiFi/隧道恢复后按链路顺序复验，别只看一个点**：跳板 2222 监听 → `ssh <jump>` 通 → 从跳板测网关和外网 ping → 从跳板读 WiFi SSID/信道。一个点通不代表整条通。
- 隧道和反代都起来后，先用 `curl -s -o /dev/null -w '%{http_code}'` 分别打本地两个端口确认通了（隧道口常返回 302、反代登录页 200），再跑登录脚本；别指望刚起就能登录。
- 转发进程是长活：只读体检完就把隧道和反代进程 kill 掉，别留一堆后台端口；用户要继续用才保留，并问一句。

### 3. Host 头不对的 502 → 本地反代重写 Host

直连 `http://127.0.0.1:<local_port>/` 常被设备自带 nginx 用 502 拒绝：它按 Host 头选站点，`Host: 127.0.0.1:<local_port>` 匹配不上。

- 判据：`curl -H "Host: <gateway_ip>" http://127.0.0.1:<local_port>/` 能通，就是这个原因。
- CDP 的 `Network.setExtraHTTPHeaders` 注入 Host 对浏览器请求不生效，别在这条路上耗。
- 正路：写一个本地反代，监听另一个本地端口，转发到 upstream 时把 `Host` 重写成真实网关 IP，并把响应体里写死的绝对地址一并改写；浏览器只开本地反代地址。反代脚本放稳定目录，不放会被定期清理的 scratch。

### 4. 登录：API 直登失败就复现前端登录算法

新版路由器管理页的登录 token 由前端 JS 算出来，直接 POST 用户名密码会返回 `Invalid token` / `Invalid nonce`。

- 用户说「二维码下面可以输密码」时，走密码登录，不要去扫二维码（用户设备扫不了自己屏幕上的码）。
- 把登录页 HTML 抓下来，从 JS 里读出 nonce 格式、password 摘要算法和静态 key（key 是运行时提取，不要写死进任何文件）。
- 复现算法在本地脚本里算，POST 登录接口拿 stok，后续请求都带 `;stok=<token>`。
- 具体公式与接口路径见 `references/xiaomi-luci-login.md`。

### 5. 凭据不进对话、不进浏览器

- 浏览器 vault 在无头 / API 会话里常不可用；不要因此就把密码手输进浏览器。
- 密码从 600 权限的凭据文件读，本地脚本读取并算摘要，密码和 token 都不回显进对话、不写进报告。报告里敏感值一律写 `[REDACTED]`，只记文件路径和权限。

### 6. 只读体检与判死

- 先打状态和设备列表两类接口，通常这两个最稳；其余路径大量 404，逐个探测候选路径而不是假设它存在。
- 已验证可用的 WiFi 配置接口是 `/api/xqnetwork/wifi_detail_all`：`info[]` 里 `wl0`=5G、`wl1`=2.4G，含 `ssid`/`channelInfo`/`status`/`pwd`。`pwd` 字段可能是摘要或密文，只拿来前后比对、别当明文用（登录密码文件与它 hash 不同很正常）。`/api/misystem/wifi_detail`、`/api/xqnetwork/wifi_list_guest` 等是 404，别浪费时间。
- 外网质量单独测（ping 公网 IP 的丢包和延迟），无线侧看 SSID/信道/频宽/RSSI。
- 随机 MAC 设备不要替用户认领，列出来让他自己核对。
- 结论按「要不要换 / 健康不健康 + 证据 + 可选优化」给，优化项标清代价（改信道会重启断网）。

### 判断「某台设备掉线 / 连不上」

- 判某台设备当前是否在线，以 `/api/misystem/devicelist` 为准：看它那条的 `online`（1/0）和 `ip[].active`。`/api/misystem/status` 的 `dev[].online` 是在线时长秒数，不是布尔，而且会为已离线设备保留带累计流量的残留条目——拿它判在线会把离线误判成在线。
- 设备不在 devicelist 里就是当前没连着。别替它认领原因，先用证据分清「设备自己掉了」还是「网络整体坏了」：其余设备全在线 + 从跳板 ping 网关和外网都正常 = 路由器健康、单台设备自身问题；多台一起掉才去查路由器 / WAN。
- 翻之前体检留下的快照（`_router_diag.json`）里该设备的历史 `online` 和 IP，用来证明「以前在线、现在掉了」，这是下结论最硬的证据。
- 若设备屏幕显示「已保存」但没「已连接」（认证没过），而其余设备都在线、网络整体健康：真实 WiFi 密码要读 `/api/xqnetwork/wifi_detail_all` 的 `password` 字段或配置备份 json（如 `_router_wifi_backup.json`），拿它给用户核对。**别拿 `pwd` 字段比 hash 判断密码是否被改**——本次实测 `pwd` 返回 `None`，`md5(None)` 恒为固定值，拿它跟备份 hash 比必然不等，会误判成「密码被改过」把排查带偏。让设备忘记网络重输真实密码是低成本尝试，但别在密码上死磕。
- 重启设备、重输密码都无效，且设备停「已保存」点不动：这是路由器端留了僵死连接，设备以为连着但握手过不去，不是密码/被踢。解法：用 `set_wifi` 把该频段原参数重新提交一遍，等效重启无线清掉僵死状态——2.4G=`wifiIndex=1`、5G=`wifiIndex=2`（11-26 踩过把 5G 配置写进 2.4G 致双 SSID 撞名的坑，索引务必核对）。参数从当前 `wifi_detail_all` 原样读（ssid/信道/频宽/encryption），密码从 600 凭据文件读，不要手写。提交后等约 35 秒再验证，设备会拿回原 IP。判定成功硬证据：设备重新出现在 `devicelist`（online=1、拿到 IP），不是接口返回 `code:0`。
- 家里网络的外网质量必须从跳板机测（`ssh <jump> 'ping -c 2 <网关>; ping -c 2 <公网IP>'`）；容器在 Docker 网段，ping 的是容器自己的出口，不代表家里网络。
- 给非技术用户的结论：先一句话说「路由器没坏、是某台设备自己掉线」，再给一个他能自己动手的下一步（重启设备 / 重连 WiFi），最后留口子说需要时再深查；别堆过程。

## 已知设备事实（家里路由器，用户 2026-12-05 纠正）
- 是**小米**路由器，不是红米：`xqsystem/init_info` 报 `model=xiaomi.router.rm1800`、`hardware=RM1800`、`romversion=1.0.394`、路由名 `Xiaomi_AEA1`、`countrycode=CN`。别再写成红米 AX1800。
- 这台固件不返回单设备 RSSI：`xqnetwork/sta_list`、`wifi_sta_list`、`get_sta_info`、`ssid_sta_list`、`misystem/devicelist`（含 `?rssi=1`）试过全无信号字段，多数路径直接 `No page is registered`。
- `wifi_detail_all` 里的 `signal: -95/-96` 是 AP 自身发射/阈值参数，不是客户端信号强度，别拿它当某设备的 RSSI 报给用户。
- 「查门铃/某设备信号强度、要不要加 AP」这类请求：路由器侧拿不到 RSSI，直接建议看设备自带 App 的信号格或看实际掉线表现，别在固件接口上反复试。

## 参考

- `references/xiaomi-luci-login.md`：小米 / OpenWrt LuCI 管理页前端登录算法与只读接口清单。
- `references/xiaomi-wifi-config-write.md`：小米改 WiFi 信道的可写接口、wifiIndex 映射、验证字段与回滚。
