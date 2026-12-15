# 新端口被云安全组挡住时，用隧道开公网入口

## 何时用

给自建服务新开一个端口，ufw/iptables 都放行了、规则也确实落地，但从外部访问仍超时（`curl` 得到 `000`）。云安全组在控制台层、在虚机之外，iptables/ufw 管不到它。此时不要再跟防火墙较劲，也不要改 nginx。

## 先做对照实验，别急着改配置

同一台机器、同一公网 IP，把已知能通的端口和新端口一起测：

```bash
for p in 80 8081 8082 8083 <新端口>; do
  printf '%-8s ' "$p"
  curl -s -o /dev/null -w '%{http_code}\n' -m 8 "http://<公网IP>:$p/"
done
```

- 老端口全 200、只有新端口 000 → 就是安全组没放行，本机侧怎么改都不会变。
- 全都是 000 → 是探测方法的问题（容器内透明代理会吞公网 IP），见 SKILL.md「容器内打宿主机公网 IP 的探测结果不可信」；改用服务器本机 curl 复测。
- 这一步把「配置错了」和「安全组挡了」分开，避免改坏本来正确的 nginx。

## 用 cloudflared quick tunnel 绕过

无需域名、无需备案、无需进控制台。前提：本机已有 `cloudflared`（`command -v cloudflared`）。

1. 公网入口仍先收敛到一个本地 nginx 端口，Basic Auth、根路径反代、密钥注入都留在 nginx，隧道只转字节，不碰凭据。
2. 落成 systemd 单元，不要 nohup：

```ini
[Unit]
Description=public entry tunnel
After=network-online.target

[Service]
ExecStart=/usr/local/bin/cloudflared tunnel --no-autoupdate --protocol http2 --url http://127.0.0.1:<nginx端口> --logfile /opt/data/<name>-cloudflared.log
Restart=always
RestartSec=3
StandardOutput=append:/opt/data/<name>-cloudflared.console.log
StandardError=append:/opt/data/<name>-cloudflared.console.log

[Install]
WantedBy=multi-user.target
```

3. `systemctl daemon-reload && systemctl enable --now <name>-tunnel.service`，再从 console 日志取地址：`grep -oE 'https://[a-z-]+\.trycloudflare\.com' /opt/data/<name>-cloudflared.console.log | tail -1`。
4. 确认接管的是自己起的进程：`systemctl show <name>-tunnel.service -p ActiveState -p NRestarts -p ExecMainPID`。

## 验收（隧道建好不等于能用）

按这条链逐段验，任何一段断了都不要往下走：

```bash
curl -s -o /dev/null -w '%{http_code}\n' -m 10 "https://<地址>/"                 # 无凭据 → 401
curl -s -u "$USER:$PW" -o /tmp/p.html -w '%{http_code}\n' -m 10 "https://<地址>/"  # 有凭据 → 200
grep -oE '<title>[^<]*' /tmp/p.html | head -1                                      # 标题命中
curl -s -u "$USER:$PW" "https://<地址>/api/status"                                # 业务状态接口正常
```

四样齐了再交付：可点链接 + 账号口令 + 「这是公网可访问、加了口令」一句风险说明。

## 坑

- **从日志正则抓地址时，第一个 `https://` 命中常是隧道商自己的管理页，不是你的隧道。** 例：localhost.run 日志里先出现 `https://admin.localhost.run`（固定管理页，返回英文 HTML、`/api/config` 不是 JSON），真正的临时地址是 `https://<随机>.app.lhr.life`。用足够具体的 provider 模式抓（`https://[a-z0-9]+\.app\.lhr\.life`），抓到后必须打一个已知业务端点验证（如 `/api/config` 返回含预期版本号的 JSON），别只看 HTTP 200 就当成功——管理页也回 200。
- **Quick Tunnel 域名是随机子域，隧道服务重建会换地址。** 交付时明说这不是固定地址；要固定就得用 Cloudflare named tunnel + 自定义域名，或去控制台放行那个端口。systemd `enabled + active` 只保证服务在跑，不保证域名不变——每次交付都要从日志现取当次地址。
- **Basic Auth 必须留在 nginx 那一层**，隧道只是把字节转发到本地端口。把认证挪到隧道前面容易做成「任何人拿到地址就能用」。
- **带真凭据的上游保持绑回环**。隧道终止在本地 nginx、密钥留在服务端，前端拿不到；不要为了让隧道直连就把上游改成 `0.0.0.0`。
- **浏览器里别用 `http://user:pass@host` 这种 URL 内嵌凭据访问隧道地址**：HTML 能渲染，但页面里的 `fetch('/api/...')` 会被浏览器以「URL 含凭据」为由拒绝，页面显示「服务未连接」，看着像后端挂了。修法：先用带凭据的 URL 打开一次让浏览器缓存认证，再切到干净的 HTTPS URL 继续操作。服务器侧 `curl -u` 一直 200，所以光看服务端会误判。
- **复制既有 htpasswd 到新文件会继承 `600 root:root`**，nginx worker（`www-data`）读不了，表现是：不带口令 401、带正确口令却 500。新文件必须 `chown root:www-data` + `chmod 640`；原文件权限不要动。
- **同一台机器已有一个 quick tunnel 时再申请第二个会撞 `quick tunnel provisioning failed with status 429`（Tunnelstore request failed）。** 服务停在 `activating`、取不到地址。别反复 restart 轰炸，也别为腾位置停掉旧隧道（旧的是生产）；把新版 unit 停掉，过几分钟再 start 通常就成功。
- **隧道地址只打印在 stdout，不在 `--logfile`。** `--logfile` 里是 JSON info 日志，没有 `https://xxx.trycloudflare.com`；这行要从 systemd 的 `StandardOutput=append:...console.log` 里 grep。unit 没写 `StandardOutput` 就永远取不到地址，别去翻 `--logfile`。
- **容器里 curl 隧道地址得到 `000` 不代表隧道坏了**：容器的 7890 出站代理会吞掉对 trycloudflare 的请求。用 `env -u HTTPS_PROXY -u HTTP_PROXY -u https_proxy -u http_proxy curl ...` 绕过代理复测，再判定好坏；宿主机本机 curl 也一并对照。
