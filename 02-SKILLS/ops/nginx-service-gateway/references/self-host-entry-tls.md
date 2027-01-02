# 自建入口的域名与证书：什么时候值得买，备案前能不能先签

## 证书认域名，也认 IP（2026 起）

旧说法「公共 CA 不签发 IP 证书」已经过时：Let's Encrypt 已支持**短期 IP 证书**（`--preferred-profile shortlived`，有效期约 6 天，certbot 5.x 可签）。本机 `/etc/letsencrypt/live/nexus-ip/` 就是 `<服务器IP>` 的 IP 证书，webroot `/var/www/html`（80 的 `/.well-known/acme-challenge/` 已配），由 `nexus-cert-maintain.timer` 自动续，renew hook `systemctl reload nginx`。

但拿到 IP 证书不等于能给新服务上 https：同 IP 的 443 已经给 c152-wss 块占着（自签证书），再开一个同 IP 443 块会抢路由。所以「给现有 IP 的某个新路径上 https」实际最省事的是 Tailscale Funnel 挂路径（ts.net 自带合法证书，不动 443），其次才考虑给现有 443 块换证书（会动到别人的客户端）。

未备案域名的 HTTP-01 也走不通：即使域名能解析到机器，接入商也会对不同外网探测点 reset，LE 校验失败（表现 `Connection reset by peer`）。

## 本机现成的 HTTPS 入口地图（<服务器IP>）

对方（外部 agent / 客户端）要一个「能完成 TLS 握手且证书校验通过」的地址时，直接给表里那个，不用现配：

| 地址 | 证书 | 外网可达 | 说明 |
|---|---|---|---|
| `https://<服务器IP>:8082/nexus/` | LE 短期 IP 证书（校验通过） | **是** | 8082 走 nginx stream `ssl_preread` 分流到 `127.0.0.1:10443`（`nexus-https-8082.conf`）；同端口还有 `/dsh/` 管理页 |
| `https://<服务器IP>:443/` | 自签（C152 WSS Device Trust Root） | 是 | `c152-wss.conf` 对讲机/设备链专用，证书校验必失败；**不要动** |
| `https://<服务器IP>:8443/nexus/` | 同 LE IP 证书 | 否 | 只绑 `10.2.0.16` / `127.0.0.1`，公网 NAT 没开，外部超时 |
| `https://100.85.55.62:8443/` | Tailscale ts.net 证书 | 仅 tailnet | `nexus-https.conf` 第二个 server 块 |
| `https://<服务器IP>:9443/asr/` | LE IP 证书 | 否 | `asr-https.conf`，外部同样超时 |
| `https://vm-0-16-ubuntu.tail914eaa.ts.net/` | LE 域名证书（SAN 是 `DNS:`） | **是** | 唯一的域名证书入口，Tailscale Funnel 走边缘节点暴露，不占服务器 443/8082；已映射 `/asr`（→127.0.0.1:18099）与 `/dot-admin`（→127.0.0.1:18100，Dot 管理 API），根路径 404。加新路径用 `tailscale funnel --bg --set-path /xxx http://127.0.0.1:<port>`，不改 nginx、不动 443/8082 |

查法（宿主机上）：`grep -rn 'listen' /etc/nginx/conf.d/*.conf | grep -v bak`，带 `ssl` 的块再看 `ssl_certificate` 指向哪；证书本身用 `openssl x509 -in <fullchain> -noout -subject -issuer -dates -ext subjectAltName` 验（LE 短期 IP 证书 `subject=` 为空、SAN 是 IP，属正常）。8082 这种 stream 分流的入口在 `conf.d` 里只看到 `listen 127.0.0.1:10443 ssl`，公网端口要去 `nginx.conf` 的 stream 块找。

**验证要分两层**：① 本机 `curl --resolve <IP>:<端口>:127.0.0.1` 看 `%{ssl_verify_result}` 为 0；② 外部网络打一次确认公网可达（见 SKILL.md 坑「从本机/容器打自己的公网 IP 超时」）。只做①会把没放行的 8443 当成可用地址交出去。宿主机上直接 curl 自己的 ts.net 域名可能报 CA 不受信任（本机 CA 包问题），不代表证书坏，改从容器或另一台外部机测。

**对方报「证书名称不匹配」时先分清是谁的证书。** 外部测试方若走云端网络代理（云电脑、云浏览器、公司代理），TLS 常被代理自己终止，他看到的是代理的证书名（形如 `hot-multi-san` 这种跟本机毫无关系的名字），不是服务器的问题。判据：本机 `openssl s_client` / `curl -v` 看到的 SAN 与配置一致，再换一条独立外网线路（Mac、另一台机器）打一次。别为此去改服务器证书。

**查「有没有绑定域名证书的入口」**：`find /etc /opt -maxdepth 4 \( -name '*.crt' -o -name '*.pem' \)` 后逐个 `openssl x509 -in <f> -noout -subject -issuer -dates -ext subjectAltName`，只有 SAN 是 `DNS:` 的才算（本机仅 `/etc/nginx/certs/nexus-tailnet.crt`）；再 `tailscale funnel status` 看 Funnel 映射了哪些路径——`*.ts.net` 有公网 DNS，Funnel 就是域名入口。

证书续期：`/etc/letsencrypt/renewal/nexus-ip.conf`（`preferred_profile = shortlived`、`authenticator = webroot`、`renew_hook = systemctl reload nginx`），定时器 `nexus-cert-maintain.timer`。`which certbot` 为空不代表没续期——certbot 可能装在 venv/别的路径，别据此对用户说「没找到续期机制」。

## 三种免费证书，怎么选

| 方案 | 有效期 | 续期 | 代价 |
|---|---|---|---|
| **Let's Encrypt（acme.sh / certbot）** | 90 天 | 脚本自动续，写进 cron | 需要一个域名 + 一次配置；长期真正免费 |
| 云厂商免费 DV（腾讯云等） | 3 个月 | **手动**重新申请、手动装 | 不花钱，但每季度要人去动一次，容易过期 |
| Cloudflare 免费证书 | 长 | 自动 | 必须把 DNS 托管给 CF；大陆访问绕境外节点，明显变慢 |

自用、长期不折腾 → Let's Encrypt + acme.sh 自动续期。**云厂商的「免费」不是 0 成本，是把成本换成了每季度的维护动作；这种活一定会忘，然后表现为「浏览器突然报警」。**

## 备案没下来，也能先把证书签好

两条验证路径的差别就是全部关键：

- **HTTP-01**：CA 要访问 `http://<域名>/.well-known/acme-challenge/...`。域名必须已解析到这台机器且 80 端口可达——**大陆服务器未备案时，域名解析过来会被接入商拦，这条路走不通**。
- **DNS-01**：只需在 DNS 里临时加一条 `_acme-challenge` TXT 记录，CA 从 DNS 校验。**不需要域名解析到服务器、不需要开 80**，所以备案审查期间就能签。

因此顺序是：买域名 → DNS 托管到云厂商（拿 API key，供 acme.sh 自动加 TXT）→ 用 DNS-01 签证书并部署 → 同时提备案 → 备案通过后再加 A 记录开 443。这样那十几天的备案等待不白等。

拿到证书后 nginx 侧就是：一个 `listen 443 ssl` 的 server 块 + 一个把 80 全部 301 到 https 的块，`ssl_certificate` 指向 acme.sh 安装目录下的 fullchain；续期后 `--reloadcmd "systemctl reload nginx"` 让新证书自动上。

## 大陆 / 香港：约束是「域名 + 大陆服务器 + 80/443」

- 域名解析到大陆机房并开 80/443 → **必须 ICP 备案**（免费，10–20 天），否则接入商阻断或返 403。与「是不是只有家里人访问」无关，也与站点有没有内容无关。
- 境外（香港等）服务器 → 免备案，但跨境晚高峰丢包、线路被墙无解；状态类服务不要为省备案搬出去。
- 继续用 IP + 非标端口 → 什么都不用办，代价是没有受信任证书（口令明文传）。

## 动手前先探这台机器

```bash
which certbot acme.sh; nginx -v 2>&1; ss -lntp | grep -E ':80|:443'
ls /etc/nginx/conf.d/
```

先分清三件事再谈方案：有没有申请工具、nginx 版本、**443 到底有没有在监听**。「有域名就自动是 HTTPS」不成立——没有 `listen 443 ssl` 的 server 块，证书装了也不生效。
