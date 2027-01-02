---
name: tailscale-tailnet-ops
description: "tailnet 接入、Funnel 与排障"
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [tailscale, tailnet, mac, funnel]
---

# Tailscale tailnet 接入与运维

## When to Use
- 要把一台机器（Mac/掌机/服务器）接进 tailnet、登录或换节点
- 要用 Tailscale Funnel 把本地服务开到公网（手机访问）
- 重启过 Mac 后 `ssh mac` 断了，要判断是不是反向隧道没了

## 现状（别重复摸索）
- 服务器 <服务器IP>（tailnet 名 vm-0-16-ubuntu，100.85.55.62）在 tailnet 里；它的 2222 是 `tailscale serve` 转到本机 127.0.0.1:2222，不是到 Mac 的通道。
- Mac（节点 xuanbo-mbp，100.96.32.70）已接入；认证 key 在 `<本机凭据文件>`（600，不回显）。
- tailnet 账号 1228799009@；Funnel 已开：`https://vm-0-16-ubuntu.tail914eaa.ts.net/asr` 反代宿主 `127.0.0.1:18099`（容器 8099 的转写网关），`/dot-admin` 反代 `127.0.0.1:18100`（Dot 管理 API）；根路径 `/` 已从 funnel 摘掉只留 tailnet。
- **ts.net Funnel 地址本身就是一条公网可达、证书有效的域名 HTTPS 入口**（Let's Encrypt 签给节点 ts.net 名，不是 IP 证书）：对方报 443 自签或 8082 IP 证书“名称不匹配”时，优先给它这条。

## 给 Mac 装并登录（实测流程）
1. pkg 在容器侧先下好再传到 Mac（Mac 直连 pkgs.tailscale.com 曾返 502）：`curl -L -o /tmp/ts.pkg https://pkgs.tailscale.com/stable/Tailscale-<ver>-macos.pkg`，用 `ssh mac 'cat > /tmp/ts.pkg' < 本地文件` 传过去。
2. 装：`installer -pkg /tmp/ts.pkg -target /`，sudo 密码从 stdin 送（值在 `.credentials.md`，不回显）。装完即有 `/Applications/Tailscale.app` 和 `/usr/local/bin/tailscale`。
3. **系统扩展必须由机主本人点**：「系统设置 → 通用 → 登录项与扩展 → 网络扩展 → ⓘ → 打开 Tailscale」。助手点不动：JXA 读得出窗口树，但滑页、resize、HUP sysextd、重开 App 都没越过这一步；把路径发给用户，等他点完再继续。判据：`systemextensionsctl list | grep -i tailscale` 显示 `[activated enabled]`。
4. **别中途 kill Tailscale 进程**：会把扩展状态变成 `[terminating for disable]`，之后点开关报 `terminating_for_disable not in state to be enabled`，等不回来 → 只能重启 Mac。重启后先 `systemextensionsctl list | grep -i tailscale` 看一眼：多数时候之前那次开关已经生效成 `[activated enabled]`，直接进第 5 步，别再让用户重复点。
5. 登录：`Tailscale up --auth-key=<key> --hostname=xuanbo-mbp --accept-routes`（二进制在 `/Applications/Tailscale.app/Contents/MacOS/Tailscale`）。扩展没开时这条会一直挂着，CLI 只说 backend is connecting；Mac 上没有 shell `timeout`，用 python `subprocess.run(..., timeout=20)` 包住并打印 stdout/stderr。成功 rc=0 静默。
6. 验证：`Tailscale status` 和 `Tailscale ip -4` 出现 100.x 地址才算成。

## 看状态
- `tailscale status`、`tailscale ip -4`、`tailscale serve status`、`tailscale funnel status`（未配置回 `No serve config`）。

## Funnel / Serve：把本地服务给公网或 tailnet

### 挂单个路径上 Funnel（已有节点、免买域名的合法 https）

```bash
sudo tailscale serve status --json      # 先看现有 handler 与 AllowFunnel
sudo tailscale funnel --bg --set-path=/asr http://127.0.0.1:18099
sudo tailscale serve --https=443 --set-path=/ off   # 摘掉不该公网暴露的旧 handler
```

- **Funnel 带宽很窄，别拿它做大文件传输**：从本机实测单连接约 10KB/s（小请求也要 1–2s；1MB 上传 40s 量级，16MB 单连接要半小时），而同一条链路直连公网端口（如 8082/80）约 13MB/s。原因：funnel-ingress 节点多为 IPv6-only，本机无 IPv6 就只能走欧洲 DERP 中转。缓解：分块（64KB）+ 多连接并发，吞吐近似线性叠加（4 连接≈4x，8–32 并发能把 16MB 压到 2–4 分钟）；写服务端时要同步调大 `ThreadingHTTPServer.request_queue_size`（默认 5，32 并发会卡死）和 `Handler.timeout`（默认 20s 级别，慢链路读块会超时 500）。
- **Funnel 开关是整端口级**：`AllowFunnel` 只到 `<host>:443`，一旦开 funnel，443 上所有 handler（包括先前只给 tailnet 的 `/`）全部公网可达。开完马上把别的路径 `off` 掉，别把内网面板推到公网。
- funnel 会**剥掉挂载前缀**再转给 upstream：`/asr/health` 到 upstream 就是 `/health`，所以 upstream 那边写 `location / { proxy_pass .../; }`。
- 加新路径不会动现有 handler：`tailscale funnel --bg --set-path /dot-admin http://127.0.0.1:18100`（等号/空格都行），改前把 `tailscale funnel status --json` 存备份，改完 `tailscale funnel status` 核旧路径还在。
- 前缀被剥会影响 upstream 里任何按请求路径做的校验（签名原文、路由匹配）：客户端按完整公网路径签名，服务端对「收到的路径」和「前缀+收到的路径」两种原文都验一次；排障时看 upstream 审计里记的 path 就知道前缀是否被剥。
- 宿主机上 curl 自己的 ts.net 域名可能报 CA 不受信任（本机 CA 包问题），不代表证书/ Funnel 有问题；从容器或另一台外部机测。
- `--bg` 配置持久；容器（容器里没有 tailscale 命令、DNS 也解析不了 ts.net）里想验证就用 `curl --resolve <node>.<tailnet>.ts.net:443:<funnel入口IP>`，或从已入 tailnet 的 Mac 跑 `curl --noproxy '*'`。
- 外网可达性用 check-host.net API 验：`GET https://check-host.net/check-http?host=<urlencode URL>&max_nodes=3` 拿 `request_id`，等几秒查 `https://check-host.net/check-result/<id>`；DNS 用 `/check-dns`、端口用 `/check-tcp`（可用来摸哪几个端口公网开放）。
- 容器/本机 DNS 解析不了 ts.net 是正常的（MagicDNS 域名），不代表 funnel 没生效。

### 首次开 Funnel 要机主点开关

- 两个开关都在 tailnet 控制台，默认全关，auth key 改不了，助手也代不了（账号没有 API key，Mac 浏览器里查过 Chrome/Edge/Safari/Cookies 都没有 tailscale 登录态）：
  - `tailscale funnel --bg --https=443 https+insecure://<LANIP>:<port>` → `Funnel is not enabled on your tailnet. To enable, visit: https://login.tailscale.com/f/funnel?node=<id>`
  - `tailscale serve --bg --https=443 https+insecure://<LANIP>:<port>` → `Serve is not enabled on your tailnet. To enable, visit: https://login.tailscale.com/f/serve?node=<id>`
  两者都会打一行提示后一直挂着（不是失败），把链接发给机主登录点一下。
- 跑会挂的 CLI 要 python subprocess timeout 并打印 stdout；别用 shell 管道 `| head` 吞掉输出。
- DSH 电脑版移动访问的 Tailscale Funnel 通道另加三条硬前提（插件自带 mobile-skill 的 channels.md，源码在 Mac `~/.dsh/profiles/desktop/node_modules/dsh-mobile/packages/mobile-skill/`，同目录 access.md、management-api.md）：一次浏览器登录（插件会剥掉 `TS_AUTHKEY`，auth key 用不了）、tailnet 上该节点被授权 Funnel（否则 `funnel_permission_required`）、tailnet 开了 HTTPS 证书（否则 `funnel_https_required`）；`tailscale` 系统二进制和插件自带的 tsnet sidecar 是两个节点，互不复用。

## 重启 Mac 的连带代价：反向隧道会断
- `ssh mac` 走服务器 127.0.0.1:2222 → Mac 22，靠 Mac 上手动跑的 ssh 反向端口转发（-R 2222 → 127.0.0.1:22，key `~/.ssh/tunnel_key`，落脚用户 tunnel@<服务器IP>）；**不开机自启，Mac 一重启就没了**。
- 判据：容器里 `ssh mac` 报 `Connection closed by UNKNOWN port 65535`；服务器 `ss -ltn | grep 127.0.0.1:2222` 为空、`journalctl -u ssh` 有 `connect_to 127.0.0.1 port 2222: failed`。
- 重跑命令与 keepalive 循环见 `references/mac-tunnel-command.md`。
- **别让用户在微信里粘多行命令**：终端/输入法会把引号和换行搞坏（回出 `zsh: command not found` 怪行），日志文件也不生成。稳的做法：把脚本放到服务器公开静态目录（`/srv/www/sleep-radio` 无认证；`/keys/` 要 Basic Auth，401，走不通），让用户只粘一行从该地址取脚本再交给 bash 执行的命令。脚本里先 pkill 旧的转发进程再起 keepalive 循环。
- 重复执行时看到 `Error: remote port forwarding failed for listen port 2222` 不等于失败——多半是第一条已经占住端口。先看服务器 `ss -ltnp | grep 2222` 有没有 sshd 在听 127.0.0.1:2222，有就是通了。
