# 云端 DSH 手机登录页（Nexus App「云端 DSH」）

## 问题

dsh web（容器 3080，`/opt/data/cache/start_dsh.sh` 拉起）只有一次性 `?token=<launch_token>` 换 30 天 Cookie 的鉴权，没有登录页。Nexus App 的 WebView 只加载无 query 的 HTTPS 首页（`NEXUS_DSH_WEB_URL` 禁 token/query），因此无 Cookie 时 `/dsh/` 返回纯文本 401 `dsh web authentication required; reopen the URL printed by dsh web.`，手机上表现为「DSH 没接上线」。不要往配置 URL 里塞 token，也不要关 DSH 鉴权。

## 现成做法：统一口令登录桥

1. 容器内跑 `/opt/data/scripts/dsh_login_bridge.py`（监听 0.0.0.0:3096，由 `nexus_guard.sh` 每 20 秒看护拉起）。逻辑：
   - GET 任意路径返回中文登录页（表单 POST `/dsh-login/`）。
   - POST 校验 `<本机凭据文件>`（机主统一口令，constant-time 比较，5 分钟 12 次限流）。
   - 校验通过后服务端用 Host `<服务器IP>` 请求 `http://127.0.0.1:3080/?token=<launch_token>`（token 动态取自 `<本机凭据文件>`，回退 `/opt/data/cache/dsh-web.log`），拿到 dsh web 的 303 `Set-Cookie`，原样回给浏览器并 303 到 `/dsh/`。
   - 不记录口令或 token；日志只写成功/失败与来源 IP。
2. 宿主 nginx `/etc/nginx/conf.d/nexus-https-8082.conf`（先备份 `.bak-dshlogin-<date>`）：
   - `location /dsh/` 内加 `proxy_intercept_errors on;` 与 `error_page 401 = @dsh_login;`（只加 error_page 不生效，必须 proxy_intercept_errors）。
   - 新增 `location = /dsh-login { return 301 /dsh-login/; }`、`location = /dsh-login/`、`location @dsh_login` 反代到 `http://172.17.0.2:3096`，保留 Host/X-Real-IP/X-Forwarded-Proto。
   - `nginx -t && systemctl reload nginx`。
3. 实测（不打印口令）：
   - 无 Cookie `GET https://<服务器IP>:8082/dsh/` → 200 中文登录页。
   - 错误口令 POST → 401；正确口令 POST → 303 `Location: /dsh/` + `Set-Cookie: dsh-auth-...`。**别用 `--data-urlencode "password@文件"`**：curl 会把文件尾的换行一起编码进去，和 strip 后的口令不相等，恒 401；用 `--data-urlencode "password=<明文>"` 或 `"password=$(tr -d '\n\r' < 文件)"`（Mac 的 `__ts_login` 同样）。
   - 限流 5 分钟 12 次、按来源 IP：经 nginx 来的全是 172.17.0.1，机主和你的测试共用同一份额度。机主遇到「尝试太频繁，请稍后再试」通常是自己测试登录把次数用光了——重启桥进程（`_attempts` 在内存）立刻清零，别让他等 5 分钟；验证时一次成功就停手，别连着重试。
   - 带 Cookie `GET /dsh/` → 200、`<title>DeepSeek Harness`。
   - 改完 nginx 重跑 `bash scripts/nexus_build40.sh probe`，`web_server_reachable` 接受 200/401，应仍全绿。

## 坑：登录进去了但 App 一直转圈 + HTTP 404（dsh web 的 /api 信任围栏）

- 现象：登录后页面加载出壳，侧栏「重新连接中..」、主区 HTTP 404。`/dsh/api/*` 返回 403 `forbidden`。
- 根因：dsh web 对 `/api` 有浏览器信任围栏（`dsh-client-connection/src/api-request-trust.ts`）：只认 loopback、监听绑定 IP 或 `--trusted-host` 声明的 authority。启动命令只写了 `--host 172.17.0.2 --port 3080`，nginx 传的 `Host: <服务器IP>` 不在信任表 → 403。
- 修法：`/opt/data/cache/start_dsh.sh` 的启动命令加 `--trusted-host <服务器IP>:8082 --trusted-host <服务器IP>`，kill 旧 pid 后重跑 start_dsh.sh（它会重新抓 token 写 `.dsh_url`）。重启前确认没有在途 DSH 会话。改完浏览器实测登录后无「重新连接中」、无 404。
- 注意：`/dsh/api/version` 这类路径本身不存在，404 `not found` 正常；判断是否修好要看围栏是否还 403、以及页面是否连上。

## 坑：登录后页面一直「重新连接中」（Origin 围栏 + Host 缺端口）

- 现象：手机 App 云端 DSH 标签登录成功、壳能出来，但侧栏一直「重新连接中…」、暂无会话。nginx 日志里 `/dsh/api/remote.mux`、`/dsh/api/dsh-im/*` 全是 403（响应体 9 字节 `forbidden`）。
- 根因：dsh web 的 `/api` 信任围栏（`dsh-client-connection/src/api-request-trust.ts`）除了 Host 白名单，还做 Origin 同源检查：浏览器发 POST/WS 带 `Origin: https://<服务器IP>:8082`，而 nginx `proxy_set_header Host $host` 把端口丢了（`<服务器IP>`），Origin 的 host:port 和 Host 不相等 → 403。
- 修法（两处必须一起改，否则 Cookie 的 authority 对不上会 401）：
  1. 宿主 nginx `/dsh/` 里 `proxy_set_header Host $http_host;`（带端口），`nginx -t && systemctl reload nginx`。
  2. `/opt/data/scripts/dsh_login_bridge.py` 的 `DSH_AUTHORITY = "<服务器IP>:8082"`（Cookie 的 authority 取自换票请求的 Host，`secure` 是监听器属性不看 X-Forwarded-Proto），改完重启桥进程。
- 验证：`curl --http1.1` 带 Cookie + Origin 请求 `/dsh/api/remote.mux` 加 `Upgrade: websocket` 应 101（之前 403）；浏览器登录后页面出「Describe what you want to build」、无「重新连接」。改完旧 Cookie 作废，手机端要重新输一次口令。
- 另：`nexus_guard.sh` 跑的是启动时读入的旧脚本，文件改了要重启 guard 进程才生效（`/proc/<pid>/fd/255` 显示 `(deleted)` 就是没重启）。

## 坑：插件接口 404（前端写死绝对路径，不带 /dsh 前缀）

- 现象：云端 DSH 能连上，但点 Super-agent 报「Super-agent 暂不可用: 无法启动Super-agent: HTTP 404」；nginx 日志里 `/api/super-agent/ui/state`、`/api/super-agent/ui/ensure`、`/dsh-help-me-to-ask/*`、`/plugins/dsh-agent-teams/state` 全是 404（这些请求从 `/dsh/` 页面发出，却落在域名根）。
- 根因：dsh web 被挂在 `/dsh/` 前缀下，但 dsh-super-agent 等插件前端把接口路径写死成 `/api/super-agent/...`，不带前缀，直接打到 nginx 根 location。
- 修法：nginx 加一个正则 location 把这几类绝对路径转发到 dsh web（`proxy_pass http://172.17.0.2:3080;` 不带 URI、Host 用 `$http_host`、带 Upgrade 与 X-Forwarded-*）：`location ~ ^/(api/super-agent/|dsh-help-me-to-ask/|plugins/dsh-agent-teams/)`。`/dsh-help-me-to-ask` 插件自己限 loopback，经 nginx 仍 403 `{"error":"loopback only"}`，不影响其他页。
- 验证：带 Cookie + Origin `curl /api/super-agent/ui/state` 应 200（之前 404）；浏览器点开 Super-agent 页能出「Agent chats / 总览 / Worker models」，不再报 404。

## Hermes 免口令自动登录（Nexus 登录态做凭证）

- 目标：手机 App 的 Hermes 标签不再要求输口令。用 Nexus 自己的登录 Cookie 当门禁（同一主机 `<服务器IP>:8082`，`nexus_session` Path=/，会随 `/hermes/` 请求带上），Hermes 自身鉴权不动。
- 桥：`/opt/data/scripts/hermes_login_bridge.py`（宿主 127.0.0.1:3097，systemd `hermes-login-bridge.service`，Restart=always）。
  - `/authz`：把 Cookie 转给 `http://127.0.0.1:9119/`，200 → 204，否则 401。
  - `/login`：先用 `nexus_session` 调 `http://172.17.0.2:3095/api/version` 验 Nexus 登录态；有效则服务端 POST `http://127.0.0.1:9119/auth/password-login`，JSON `{provider:"basic", username:"admin", password:</opt/hermes-agent/data/.hermes_dashboard_pass>, next:"/hermes/"}`（`provider` 必须是 `basic`，空串会 404 Unknown provider），把返回的 3 个 `hermes_session_*` Set-Cookie 回给浏览器并 302 `/hermes/`；Nexus 无效就 302 回 `/hermes/login`。
- nginx：只对精确 `location = /hermes/` 加 `auth_request /hermes-authz; error_page 401 = @hermes_auto_login;`；`/hermes-authz` 是 internal 反代到 3097（`proxy_pass_request_body off; proxy_set_header Content-Length ""; proxy_set_header Cookie $http_cookie;`）。命名 location 里 `proxy_pass` 不能带 URI，要 `rewrite ^ /login break; proxy_pass http://127.0.0.1:3097;`。
- 实测：只带 `nexus_session` 请求 `/hermes/` → 302 `/hermes/` + 3 个 hermes cookie，跟随后 200 Dashboard；不带 Nexus Cookie → 302 到 `/hermes/login`。

## Mac DSH 统一口令（替代设备配对）

现状（未改造前）：`https://xuanbo-mbp.tail914eaa.ts.net/` 是 Mac Tailscale Funnel → 127.0.0.1:3444（dsh web + dsh-mobile 插件）。浏览器 Accept 下 302 `/mobile-access/login`，页面脚本只自动 POST `/mobile-access/auth/renew`，没配对就是「Reconnect DSH mobile access」。

落地做法（2026-12-27 已上线并浏览器实测）：
1. **造一个已配对设备**：在 Mac 上生成 43 位 base64url token（`secrets.token_urlsafe(32)` 去掉 `=`），sha256 hex 作为 `tokenDigest`，往 `~/.dsh/mobile-access/remote/devices.json` 追加一条 `{"id":<32hex>,"label":"nexus-unified-login","tokenDigest":...,"createdAt","expiresAt":now+90d,"lastSeenAt"}`（先备份），token 存 `~/.dsh/unified-login/device_token`（600）。**插件只在启动时读 devices.json，必须重启 DeepSeek Harness 桌面 App**（`pkill -9 -f "DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness"` 后 `open -a "DeepSeek Harness"`；osascript quit 会报 -128）。重启后 `POST http://127.0.0.1:3444/mobile-access/auth/renew` 带 `Cookie: dsh_ma_device=<token>`、Host/Origin=`https://xuanbo-mbp.tail914eaa.ts.net` 应 200，返回 `dsh_ma_session/dsh_ma_csrf/__Host-*`。
2. **登录桥** `~/.dsh/unified-login/bridge.py`（LaunchAgent `com.tianshu.unified-login`，同时监听 127.0.0.1:3455 和 tailnet IP 100.96.32.70:3455）：
   - 未带 `ts_login` Cookie → 200 中文口令页（表单 POST `./__ts_login`）；口令错 401。口令文件 `~/.dsh/unified-login/pass`（600），Cookie 秘密 `bridge_secret`（600，30 天 HttpOnly Secure）。
   - 已登录 → 代理到 127.0.0.1:3444：剥离浏览器侧的 `dsh_ma_*`/`__Host-dsh_ma_*` Cookie，注入桥缓存的 session/csrf（8h 过期自动 renew）；响应里去掉 dsh-mobile 的 Set-Cookie，另发 `dsh_ma_csrf` + `__Host-dsh_ma_csrf`（非 HttpOnly）给页面 JS。
   - 必须改写 `Host` 和 `Origin` 为 `xuanbo-mbp.tail914eaa.ts.net`（否则 dsh web 围栏 403，尤其 module script 带 Origin）。
   - WebSocket：`Upgrade: websocket` 请求头改写后双向 splice。普通请求 `Connection: close`；上游 chunked 响应要保留 `Transfer-Encoding: chunked` 原样转发，别自己改成 Content-Length。
3. **走服务器快路径**（Funnel 在这台老 Mac 上很慢，10–27KB/s 且握手 1–3s，App 根本加载不动）：nginx 加 `location /mac/ { proxy_pass http://100.96.32.70:3455/; ... Upgrade/Connection upgrade ... }`（Tailscale 直连 11ms、800KB/s），并把 `NEXUS_DSH_MAC_WEB_URL` 改成 `https://<服务器IP>:8082/mac/` 后重启 Nexus。Mac 页 HTML 里有绝对路径 `/mobile-access/...` 启动脚本，nginx 还需 `location /mobile-access/ { proxy_pass http://100.96.32.70:3455/mobile-access/; }`。
4. 实测：`/mac/` 无 Cookie 200 中文口令页 → 口令错 401 → 口令对 303 + `ts_login` → 首页 200（`DSH Local Build`），资源 200，SPA 渲染出「Choose workspace」。
5. 手机上 Mac 标签要拿到新地址，需在 App 里点一次「重新读取服务器登记」（Build41 起先读后换，不先清 Cookie）。
6. 坑：手机 Mac 标签卡在「Loading plugins...」——nginx 日志里根本没有 /mac/ 的请求，说明 App 还在用旧地址（Tailscale Funnel，首包 3s、10–30KB/s，6.9MB 插件包要几分钟）。服务器 /mac/ 本身实测正常（浏览器登录后到 Choose workspace）。先在 App 里重新读取服务器登记；/nexus/mobile-sites.json 只有 python-httpx 探针请求、没有 App 请求就是没重读过。
7. 坑：Mac 页能进但底部一直「重新连接中..」——`wss://…/mac/api/remote.mux` 返回 404 not found。根因：`~/.dsh/unified-login/bridge.py` 的 `_proxy` 转发 upgrade 请求时把客户端的 `Connection` 头剔掉了，却没补 `Connection: Upgrade`，Mac 端 dsh web 不认这是 upgrade → 普通路由 404。修法：`is_upgrade` 时 `out_headers.append(("Connection", "Upgrade"))`（否则才加 `close`），改完 `launchctl kickstart -k gui/$(id -u)/com.tianshu.unified-login`；验证：`curl --http1.1` 带 Cookie+Origin 对 `/mac/api/remote.mux` 加 Upgrade 头应 101，页面无「重新连接」。
8. 坑：Mac 页的插件绝对路径请求（`/api/super-agent/*`、`/api/observability/*`）被上面第 7 条的 nginx 规则一律转去云端 → 401/404，页面显示「Execution status: HTTP 404」。Mac 页的响应带 `Referrer-Policy: no-referrer`，云端 `/dsh/` 页带 Referer，所以 nginx 用 `map $http_referer $dsh_abs_upstream { default http://100.96.32.70:3455; ~*/dsh/ http://172.17.0.2:3080; }` 分流，`proxy_pass $dsh_abs_upstream`（变量形式，不带 URI）。
7. App 里的入口：Mac DSH 标签右上角「···」菜单 →「重新读取服务器登记」（会问「服务器登记了不同的网址，是否更换？」）或「编辑网址」直接填 `https://<服务器IP>:8082/mac/`；重读后要重新输一次口令。App 请求 UA 是 `Tianshu Nexus/<CFBundleVersion>`（40 = Build40），看 nginx 访问日志就能判断手机装的是哪一版，别猜。
8. 自检登记接口（服务器侧是否登记对）：`POST https://<服务器IP>:8082/nexus/api/login` 的密码是 `<本机凭据文件>`（不是统一口令 `.wb_pass`），且**不要带 Origin 头**——`_origin_ok` 要求 origin 的 host 等于 Host，nginx 传的 Host 不带端口，带 Origin 必 403 `bad_origin`（原生 App 请求本来不带 Origin）。登录后 `GET /nexus/mobile-sites.json` 应回 `{"server":...,"hermes":...,"mac":"https://<服务器IP>:8082/mac/"}`；它对了就说明服务器侧没错，剩下的是手机端缓存地址。

## 三站登录模型（核验过的现状）

- **统一访问口令** = `<本机凭据文件>` 的值，`/wb/`、`/live/`、`/chat/` 的 htpasswd 和云端 DSH 登录桥都用它。
- **Hermes**（`/hermes/` → 宿主 127.0.0.1:9119，Hermes dashboard）：登录页是「用户名 + 密码」表单，用户名 `admin`（`/opt/data/config.yaml` 的 `dashboard.basic_auth.username`，`password_hash` 是 scrypt），明文口令在 `<本机凭据文件>`，与统一口令同一值。表单 POST `/hermes/login` 返回 405——登录是页面脚本里的 JSON fetch，实测要用页面自己的接口，别按普通表单提交去验。未登录 `/hermes/` 是 302 到 `/hermes/login?next=%2Fhermes%2F`。
- **Mac DSH**：dsh-mobile 插件（`~/.dsh/profiles/desktop/node_modules/dsh-mobile`，文档在包内 `packages/mobile-skill/references/pairing.md`）原本是设备配对，没有密码入口；现由上面的 Mac 登录桥改成统一口令。要点：
  - 浏览器端点：`POST /mobile-access/auth/pair`（配对码换 session/CSRF Cookie，201）、`POST /mobile-access/auth/renew`（已配对设备续期）、`POST /mobile-access/auth/logout`；App 端点 `native-pair/native-renew/native-probe`。
  - 配对码 43 位 base64url，由桌面面板生成，**只存 gateway 进程内存**，默认 2 分钟、一次性、新窗口覆盖旧码；重启或关网关即失效。`/mobile-access/login` 页面脚本只是自动 POST `renew`，未配对时才会显示配对码表单。
  - Cookie：`dsh_ma_session`（HttpOnly，/）、`dsh_ma_csrf`（页面 JS 读，请求带 `x-dsh-mobile-csrf`）、`dsh_ma_device`（Path 限 `/mobile-access/auth/renew`）；HTTPS 下是 `__Host-` 前缀。设备 90 天 TTL、会话 8 小时。
  - 设备库 `~/.dsh/mobile-access/remote/devices.json`（LAN 在 `~/.dsh/mobile-access/devices.json`），只存 tokenDigest（sha256），不存 token 本身。
  - 管理 API `/api/mobile-access/*` 只认回环来源且要 DSH 会话，本机 curl 无会话时返回 403 `{"error":"forbidden"}`；插件也没有 `TRUSTED_NETWORKS` 之外的免配对开关（额外可信网段只放开来源地址，不跳配对）。
- 三站彼此不共享登录：Nexus 登录 ≠ 原站登录，别拿一个站的 Cookie 去证明另一个站已登录。Hermes 免口令桥用 Nexus 登录态，是刻意绑定。
- 生产 Nexus 可能被别的 agent 热改（如 portfolio_api.py 直接写进 prototype + 改 server.py）：probe 的 `running_revision` 会红（生产 6 个哈希文件对不上冻结检出）。发现后先备份差异文件到 /opt/data/nexus-backup/，别静默覆盖别人的活，如实报告由机主决定回滚还是走正式分支。
