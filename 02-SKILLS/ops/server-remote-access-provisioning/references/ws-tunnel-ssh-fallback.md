# 公网 TCP 被墙时，用 HTTPS 上的 WebSocket 承载 SSH

## 何时用
服务器的 SSH 端口对目标环境既被主机防火墙 REJECT、又被云安全组静默丢弃，但目标环境能出公网 HTTPS（443）。此时 raw TCP 连不通，把 SSH 塞进走 443 的 WebSocket 隧道。

## 通道组成
1. **服务端本地桥**：WebSocket 监听（如本机 `127.0.0.1:8799`）→ 转发到 `127.0.0.1:22`。路径里带一段 token 作鉴权，token 是秘密。
2. **公网入口**：cloudflared（或同类）把本地桥暴露成 `https://<name>.trycloudflare.com:443`，外部只看到标准 HTTPS。
3. **客户端 ProxyCommand**：`ssh -o ProxyCommand='python3 proxy.py %h %p'`，脚本用 TLS 连 443，Upgrade 成 WebSocket，然后把 stdin/stdout 当 WebSocket 二进制帧转发。

## 最小可用 ProxyCommand（纯 stdlib 要点）
- `ssl.create_default_context().wrap_socket(sock, server_hostname=host)` 建 TLS。
- 手写 HTTP Upgrade：`GET /<token> HTTP/1.1`、`Host`、`Upgrade: websocket`、`Connection: Upgrade`、`Sec-WebSocket-Key: <base64(16随机字节)>`、`Sec-WebSocket-Version: 13`，读到 `101 Switching Protocols` 后切换。
- 客户端发帧**必须 mask**：1 字节 fin+opcode(0x82)、长度（<126 直接写；126 跟 2 字节；127 跟 8 字节）、4 字节 mask key、payload 逐字节 XOR mask。
- 收帧服务端不 mask：解析 opcode/length，len 可能 126/127 扩展，readfull 读满 payload。
- 主线程两路转发：stdin 读一块包成帧发；socket 读帧写 stdout。用独立线程各跑一向，避免死锁。
- 把 token / host 做成占位符（如 `__WS_TOKEN__`），生成 live 版本时才注入；live 脚本不提交、不回显。

## 验证顺序（分开验，失败好定位）
1. TLS 到 443 通。
2. WebSocket Upgrade 返回 HTTP 101。
3. 读到 SSH banner（`SSH-2.0-OpenSSH_x`）。
4. 完整登录：`echo OK; whoami; hostname; id -u` → root/uid 0。

## 对方报 403 / 连不上时，先分层定位再动手
别急着改钥匙或换隧道。按错误文本把拒绝层级定出来：
- `Network is unreachable`（直立连）＝对方环境禁裸 TCP，只能走 HTTPS 代理，属客户端网络策略。
- `403 Your request was blocked.` + Cloudflare Ray ID（尾部城市码如 `-LAX`）＝Cloudflare 边缘的 bot / BIC 拦截，**请求没到 origin**。这跟 WAF 规则（error 1020 HTML 阻断页）、Managed Challenge（`cf-mitigated: challenge` 头）、BIC（error 1010）是不同的边缘机制。云沙箱出口是数据中心 IP + 非浏览器客户端指纹，命中匿名 `trycloudflare.com` 的 bot 策略最常见。
- 判据：本机从同一入口跑一次真 SSH 登录（`whoami; id -u`）。本机通 + 对方 403 ＝差异在对方出口/客户端，不在钥匙、不在隧道、不在 bridge；把结论如实回给对方，别误报"隧道坏了"。
- 查隧道是否换过地址：`journalctl -u ssh-ws-cf.service --no-pager | grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' | sort | uniq -c` 加 `systemctl show ssh-ws-cf.service -p ActiveEnterTimestamp`，确认没重启、URL 没变，排除"用了旧地址"这种低级原因。
- 别反复重试刷风控；对方拿到的错误要它自己复测并回传新的 Ray ID。

## 手写 Upgrade 握手要带浏览器请求头
只发 `Host/Upgrade/Connection/Sec-WebSocket-*` 的裸握手，UA 为空会触发 Cloudflare 的 Browser Integrity Check，表现就是上面那个边缘 403。用纯 stdlib 手搓 ProxyCommand 时，握手就带上浏览器头（已本机真登录验证有效、不破坏原流程）：
```
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36
Origin: https://<host>
Accept: */*
Accept-Language: en-US,en;q=0.9
```
这是低成本先试项；若带全浏览器头仍被边缘拦，多半是对方出口 IP 本身被判定，改头解决不了，需换非 Cloudflare 入口或固定域名 tunnel，并让对方拍板。

## 坑
- **quick tunnel 地址是临时的**：服务或容器重启后 URL 会变，旧地址失效。要么在接入卡写清刷新办法（从 `journalctl -u <bridge>` 或服务日志里 `grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com'` 取最新 URL），要么改固定域名 tunnel 一劳永逸（需用户名下 Cloudflare 域名，先拍板）。
- 本地 443 常已被 nginx 占用，别指望原生 `sshd` 监听 443；原生 SSH 的 443 配置未必生效，用 WS 隧道绕过。
- token 出现在 URL path 里＝秘密，别提交、别贴聊天、别进日志；只提交占位符模板。
- 这是兜底不是首选：能改云安全组开一个高位端口时，直连更简单更稳。
