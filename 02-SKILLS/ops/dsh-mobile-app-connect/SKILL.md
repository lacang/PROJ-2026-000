---
name: dsh-mobile-app-connect
description: "DSH 手机端连服务器与 Web 工作台"
version: 1.0.0
author: hermes-agent
license: MIT
metadata:
  hermes:
    tags: [dsh, mobile, feiyu, nginx, 公网反代]
    related_skills: [weixin-dsh-bridge, wecom-aibot-binding]
---

# 官方 DSH 手机端 App 连服务器大肥鱼

## When to Use / 何时用
用户要在自己手机装官方 DSH Mobile App，连**服务器侧**的大肥鱼（不是电脑桌面版）。

用户说的是 **DSH Go**（ccch1mneyyy/dsh-Go，SSH 主机方式连 DSH Web / Agent Host / 赫尔墨斯）时，不走本技能，改走 `dsh-go-host-connect`。

## Mac 桌面版 DSH（0.3.x）连手机：插件 dsh-mobile

用户要的是「我电脑上的 DSH 也能连手机」，别套下面服务器那套 nginx/3082 方案——0.3.0 起的桌面端有现成插件，局域网扫码即可，不用公网反代。

1. **装插件（用 bundle 里的 CLI，Mac 上没有全局 dsh）**

   ```bash
   R="/Applications/DeepSeek Harness.app/Contents/Resources/runtime"
   export DSH_DESKTOP_NODE_EXECUTABLE="/Applications/DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness"
   PATH="$R/bin:$PATH" "$R/cli/bin/dsh" plugin --profile desktop add dsh-mobile@latest dshmarket@latest dsh-plugin-wallpaper-engine@latest
   ```

   - 插件管理器会因**已装的旧插件不兼容新版桌面端**而整体拒装；把 dshmarket、wallpaper-engine 一起写进同一条 `add ... @latest` 升级掉就通过。校验：`~/.dsh/profiles/desktop/node_modules/dsh-mobile` 存在 + 重启后 `~/.dsh/mobile-access/logs/dsh-mobile.log` 有启动行。
   - **关掉某插件**（用户嫌壁纸引擎吃资源）：`"$R/cli/bin/dsh" plugin --profile desktop remove <包名>`，删完重启 App 生效；恢复就 `add <包名>@latest` 装回来。验证别在启动瞬间采样（刚起 CPU 冲到 30%+ 是启动开销），等 20 秒再 `ps -Ao pcpu,comm | grep -i "DeepSeek Harness" | sort -nr | head`，稳定后掉到个位数才算真关掉。
2. **开局域网**：重启 App → 侧栏底部「移动访问」→ 选「局域网」→ 选电脑当前网卡 → 「完成配置」→ **再重启一次 App**（界面会明说要重启，局域网访问才会自动开）。
   - 第一次起 HTTPS 网关时 macOS 会弹「允许 DeepSeek Harness 查找本地网络中的设备？」，不点允许 3443 端口建连就超时。点法（系统对话框按钮能 AX 点）：`osascript -e 'tell application "System Events" to tell process "UserNotificationCenter" to click (first button of window 1 whose name is "允许")'`。
   - 验证：`lsof -nP -iTCP:3443 -sTCP:LISTEN` 有 DeepSeek 监听，`curl -sk -m 8 -o /dev/null -w '%{http_code}' https://<Mac局域网IP>:3443/` 返 **401 = 正常**（自签证书 + 未配对）。
3. **配对**：页面是 `https://<Mac局域网IP>:3443/mobile-access/pair#instance=…&token=…`（自签证书，iPhone Safari 提示「这个连接不是专用连接」要点继续）。
   - **配对窗口默认只有约 2 分钟且一次性**，别自己提前生成 QR 图发给用户——让他自己在「移动访问」面板点「生成配对二维码」后马上扫，过期重点。
   - 面板的按钮是 `span.dsh-mobile-control__trigger-label`（侧栏入口），点了弹层；弹层内容在某些状态下不在 `document.body.innerText` 里，别因为 innerText 没看到就以为没打开。
   - Android 侧面板有内置 App 下载；iPhone 走 Safari 打开同一地址。

### 手机装了 Tailscale：把局域网网关 rebind 到 tailnet 网卡（最省事，优先试这条）
- 桌面版「移动访问」的监听网卡写在 `~/.dsh/mobile-access/setup.json` 的 `networkInterface`（如 `en0`），值只能是 OS 网卡名。插件 `availableLanNetworks` 把 100.64.0.0/10 也算合法私有段，所以 Tailscale 的 `utunN`（100.x.y.z）本身就是候选项，不用换 origin/Funnel 通道。
- 在 CDP 页面上下文（`dsh-app://app`）里：先 `GET /api/mobile-access/lan/networks` 看候选（返回 `currentInterface`、`networks[{name,address,cidr}]`，确认 tailscale 接口名），再：
  ```js
  fetch('/api/mobile-access/lan/rebind',{method:'POST',headers:{'content-type':'application/json','x-dsh-mobile-desktop-admin':'dsh-app://app'},body:JSON.stringify({networkInterface:'utun8'})})
  ```
  头不对一律 403 `forbidden`（带 `x-dsh-mobile-web-admin` 也是 403，dsh-app 页面只认 desktop-admin 头）。成功返 `{origin:"https://100.x.y.z:3443", previousOrigin, restartRequired:false, disconnected:true, ready:true}`，不用重启 App。
- 验证：Mac 上 `lsof -nP -iTCP:3443 -sTCP:LISTEN` 绑在 100.x 地址；从 tailnet 内另一台（如服务器）`/dev/tcp/100.x.y.z/3443` 通、`curl -sk https://100.x.y.z:3443/` 返 403（未配对=正常，配对后是 401）。
- 副作用要一起告诉用户：原 LAN 地址:3443 不再监听（手机不开 Tailscale 进不去）、证书重签、旧配对链接失效要重新配对一次；DSH 本体和其他服务不受影响。rebind 后 UI 会直接弹新配对码（`disconnected:true`），窗口 2 分钟，等手机准备好再开窗。
- 坑：Tailscale 的 `utunN` 编号重启后可能变，DSH 会报 networkAddressChanged 并在「移动访问」面板要求重选网络；每次重连前先 `GET /lan/networks` 确认当前接口名，别写死 utun8。
- 判「Mac 有没有公网 IP」：家宽出口是运营商共享 NAT，Mac 只拿 192.168.x.x + 公网 IPv6，外面连不进来（从服务器回测 3443/7890 全不通）；`curl ifconfig.me` 会走 Mac 上的 ClashX（7890）拿到代理出口 IP，测真实出口要 `curl --noproxy "*"`。

### 手机不在 tailnet / 要公网进：走 origin 通道（别直指 3443）
- 桌面版局域网网关（`~/.dsh/mobile-access/setup.json`）只绑**单个网卡 IP**（默认 LAN 网卡，如 `192.168.x.x:3443`；换网卡见上一节 rebind），证书 SAN 也只给那个 IP；手机不在同 WiFi 也不在 tailnet 就进不去。
- **不要把 Funnel 直接反代到 LAN 网关**：网关按 `RequestTrustPolicy.acceptsHost` 校验 Host，只认 setup.json 算出的那个 LAN authority，从 ts.net 域名进来一律 `403 {"error":"forbidden"}`。managed/LAN 网关里加 `additionalAuthorities` 也只允许 loopback 主机名，加不进 ts.net 域名——换成 `origin` 通道（自有反代模式），让 ts.net 域名本身就是 authority。
- origin 通道做法（管理 API `127.0.0.1:49203` 对 curl 返 `401 unauthorized`，UI 面板也常点不动，直接改文件最省事；改前把要动的文件各备份 `.bak-<时间>`）：
  1. `~/.dsh/mobile-access/remote/provider.json` → `{"version":1,"provider":"origin"}`
  2. `remote/cloudflared/control.json` → `enabled:false`；`remote/origin/control.json` → `enabled:true`
  3. 新建 `remote/origin/config/settings.json`：`{"version":1,"publicOrigin":"https://<node>.<tailnet>.ts.net","listenHost":"127.0.0.1","listenPort":3444,"allowedCidrs":["127.0.0.0/8"]}`（只允许这五个键；listenPort 避开 3080/3443）
  4. 新建 `remote/origin/config/upstream.json`：`{"version":1,"mode":"external"}`（external＝本地端口监听起来即就绪，上游由桌面 WebServer 自己接）
  5. 重启 App 才生效：`osascript -e 'quit app "DeepSeek Harness"'`、`pgrep` 取 PID 再 `kill`、`open -a "DeepSeek Harness"`，等约 12 秒（`osascript quit` 和 `kill -TERM` 都可能杀不掉桌面 App，`pgrep -f "DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness"` 还有 PID 就 `kill -9` 再 `open -a`）；`lsof -nP -iTCP:3444 -sTCP:LISTEN` 要看到新进程在听（侧栏「移动访问」显示未勾选不影响 origin 通道，以端口 + 公网状态码为准）
  6. 改指 Funnel：`/Applications/Tailscale.app/Contents/MacOS/Tailscale funnel --bg --https=443 http://127.0.0.1:3444`（不带 `https+insecure`），`funnel status` 核对 `/ -> http://127.0.0.1:3444`
  7. 验证只认状态码：`curl -s -o /dev/null -w '%{http_code}' https://<node>.<tailnet>.ts.net/` 返 **401 `authentication_failed`** 才对（403=Host 没过仍指错端口；401=链路通、只差配对）。
- 配对窗口管理接口是 `POST /api/mobile-access/remote/pairing/open`（默认 TTL 2 分钟、一次性）。**最短路是 CDP 在页面上下文直接 POST 它**，带桌面端管理头 `x-dsh-mobile-desktop-admin: dsh-app://app`（键值来自 client.js 的 DESKTOP_ADMIN_HEADER / DESKTOP_ADMIN_MARKER）→ 201 直接回 `{token,expiresAt,pairUrl,appKey,qrSvg}`，不需要点任何 UI：

  ```js
  fetch('/api/mobile-access/remote/pairing/open',{method:'POST',headers:{'content-type':'application/json','x-dsh-mobile-desktop-admin':'dsh-app://app'},body:'{}'})
  ```

  不带这个头才回 403 `forbidden`（别把 403 当成「接口不让用、只能点 UI」）。拿到 pairUrl 立刻容器 python qrcode 出 PNG + 纯文本链接一起发，整套 20 秒。局域网对应接口用另一个头 `x-dsh-mobile-web-admin: same-origin-json`。配对码只在网关内存里，磁盘上找不到。
- **别从 `document.body.innerText` 正则抓 pair 链接**：页面正文含聊天记录，会把旧码一起抓出来导致假命中。用接口 JSON，或把范围限定到面板元素。
- **管理 API 端口每次重启 App 都变**（见过 49203、53742），先 `lsof -nP -iTCP -sTCP:LISTEN | grep -i deepseek` 找；直连一律 401。origin 通道后端 `127.0.0.1:3444` 也服务 `/api/mobile-access/*`，POST 带 `Origin: <publicOrigin>` 仍 403，别指望 curl 开窗。
- 页面上下文 fetch `POST /remote/pairing/open` 要带 `x-dsh-mobile-desktop-admin` 头（见上）；`GET /remote/status`、`/remote/devices`、`/remote/control` 同源 fetch 直接 200，是比点 UI 可靠的取状态方式。
- **底层设备存储没有「加设备」入口**：设备就是 `remote/devices.json` 一条记录（`tokenDigest`＝43 位 base64url 设备 token 的 sha256），插件只在初始化读一次，手写文件得重启 App 才生效，而且手机 App 只认扫码/配对码、没有填设备 token 的地方——所以底层直加替代不了扫码，别答应成「不用手机动」。完整字段、cookie 名、CLI 能干什么见 `references/device-store-internals.md`。
- CDP 求值的 node 必须用 `.../runtime/primary-runtime/dependencies/node/bin/node`；`.../runtime/bin/node` 是 sh 包装（`exec "$DSH_DESKTOP_NODE_EXECUTABLE"`），环境变量缺失报 `exec: : not found`；也可 `ELECTRON_RUN_AS_NODE=1 "/Applications/DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness" <脚本>`。python websocket-client 连 9223 须带 `suppress_origin=True`，否则握手 403。页面 ws URL 每次重启 App 都变，先 `curl -s http://127.0.0.1:9223/json` 取。
- 面板点法：`innerText` 为「生成配对二维码」的按钮有两个（局域网/远程），远程那个的 `parentElement.innerText` 含「复制远程配对链接」。App 重载后先落到「选择连接方式」卡片列表，要点文本以「自有反向代理」开头的卡片进详情页，再点生成。弹层里链接是纯文本 `https://<node>.ts.net/mobile-access/pair#instance=…&token=…`，过期提示形如「有效期至 2026/12/23 03:43:51」。
- **别点「选择连接方式」里别的卡片/radio**（Tailscale Funnel、cpolar、cloudflared 等）：一点会弹 Electron 原生确认框，renderer 被阻塞，CDP `Runtime.evaluate` 整条 30 秒超时（别误判成页面挂了），`Page.handleJavaScriptDialog` 无效（回 `No dialog is showing`）。取消只能从 GUI 侧按键：`osascript -e 'tell application "System Events" to key code 53'`（Esc）后 eval 立刻恢复。**一旦回车确认就真的切走 provider**：`provider.json` 被写成 `tailscale`、`origin/control.json` 变 `enabled:false`、Funnel 回 502、远程要重新登录 Tailscale。恢复是写回 `provider.json` = `{"version":1,"provider":"origin"}`、`origin/control.json` = `{"version":1,"enabled":true}`、重启 App（`pgrep` 取 PID 再 kill，别 `pkill -f` 匹配到自己的 ssh 命令），约 10 秒后 `https://<node>.ts.net/` 返 401 才算回来。remote 已可用时点「自有反向代理」卡片也不会展开远程详情，别指望从 UI 面板看到远程块——直接用上面那个接口。
- 桌面端界面状态看不清时直接截屏回来看：`ssh mac 'screencapture -x /tmp/s.png; sips -Z 1000 /tmp/s.png --out /tmp/ss.png; base64 -i /tmp/ss.png' | base64 -d > /opt/data/cache/scratch/s.png` 再 vision_analyze。macOS 的 `base64` 要 `-i 文件`（不接受管道 stdin），容器侧解码是 `base64 -d`；`scp -P 2222` 回传会 `Connection closed`，走 base64 更稳。
- **交付方式：生成完立刻在聊天里发 QR 图片，别只给链接**（用户原话「你直接发我二维码，就生成出来之后马上发我」）。容器 python3 有 `qrcode` 模块：`qrcode.make(url, box_size=10, border=2).save(path)`，回复里带 `MEDIA:<绝对路径>`；链接同时贴纯文本备用。不要预先「测试」开窗（开新窗使旧码失效），过期就重新开窗、马上再发一张。
- **配对成没成看设备表不靠猜**：`python3 -c` 读 `~/.dsh/mobile-access/remote/devices.json`，有新出现的 `label`（如 `iPhone · Safari`）且 `lastSeenAt` 是刚才的时间就是连上了；一台设备一次窗口，第二台（如 iPad）要再开一次窗再发。
- iOS App 里「公网链接」填整条 pairUrl、「扫码连接」扫 Mac 屏幕上的码，实测都报「这不是有效的配对二维码」/连不上，且 `dsh-mobile.log` 没有任何手机请求（无新行＝手机根本没到服务器，别去查服务器配置）。pair 页面本身公网可打开（`/mobile-access/pair` 200，标题 Pair DSH mobile access），Safari 直接打开是备用路。
- **配对这一步必须用户拿手机扫码，替不了**：回执里别写「你不用动」，先说清「还差拿手机扫一次码，二维码 2 分钟过期」，等他手边有手机再开窗。多步远程改动（改配置+重启 App+验证）按分钟报时长，别报「30 秒」。
- Funnel 默认未开，Tailscale CLI 会打印控制台启用链接，只能机主在自己 Tailscale 账号里点（助手没有他的 Google 密码，别试图用邮箱代登）；全流程见 `tailscale-tailnet-ops` 技能。
- 插件自带的远程访问（自带云梯/Funnel 组件）也要过同一道控制台启用门，不是装上就能公网。

### 不点坐标、直接调插件管理 API（CDP）
界面上找不到入口/点了没反应时，最靠得住的是用 CDP 在页面上下文里 fetch（`dsh-app://app` 协议处理器会带认证，同源 fetch 直接通）：

```bash
# 重启 App 带调试端口（注意别用 pkill -f "<app bin>"，会匹配到自己那条 ssh 命令；用 pgrep 取 PID 再 kill）
kill $(pgrep -f "DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness" | head -1); sleep 2
open -na "DeepSeek Harness" --args --remote-debugging-port=9223; sleep 10
curl -s http://127.0.0.1:9223/json | python3 -c 'import json,sys;print(json.load(sys.stdin)[0]["webSocketDebuggerUrl"])'
```

用 Mac 上的 node（App 自带，`PATH=$R/bin:$PATH`）连那个 ws 做 `Runtime.evaluate`：`GET /api/mobile-access/lan/setup` → `{running, origin, extensions}`；`POST /api/mobile-access/lan/pairing/open` 必须带 `headers:{'content-type':'application/json','x-dsh-mobile-web-admin':'same-origin-json'}`、body `'{}'` → `{token, appKey, pairUrl}`。`ttlMs` 超过插件默认上限会被拒（400 `invalid_request`），留空用默认即可。收工后按正常方式重启一次 App（不带 `--remote-debugging-port`）。

## 先分清连的是哪台电脑
用户发「新增电脑」截图、或说「扫码」时，先确认他要连的是**服务器上的大肥鱼**还是**某台 Mac 上的桌面客户端 app**：
- 社区 Intel macOS 桌面版（如 bgy8023 移植版）**没有** mobile-remote 插件、没有扫码配对入口。判断方法：解包 `Contents/Resources/app.asar` 搜 `claud.ing`/`mobile-remote`/`relay`，无命中即无此能力；其界面也只监听 loopback（如 `127.0.0.1:51763`），没有手机可达的桥。这条路走不通，别在桌面 app 里找扫码按钮，直接说明白。（新版 0.3.x 桌面端是另一回事：插件市场里有 dsh-mobile，见下节。）
- 免费、能真正连上的只有**服务器侧大肥鱼**手动地址+口令这条，见下。

## 先分清「DSH Web」指哪个
用户说「DSH Web」先判上下文，别默认当成服务器 `https://.../dsh/`：
- **派活 / 给大肥鱼下任务**语境通常指**本机 Mac 桌面版的 `dsh web`**（`127.0.0.1:3080`，CLI 起、token 仅启动时打印一次），不是服务器入口。
- **要公网页面 / 工作台 / 分享链接**语境才是**服务器侧 DSH Web**（容器 `172.17.0.2:3080` → nginx `/dsh/`）或独立页 `/ds/`。
判断不了就按用户当下动作（在本机操作还是要看网页）定，别一股脑丢服务器地址。

## 先分清两条配对路
- 扫码：桌面版 DSH + 加密中继 `wss://dsh.claud.ing`，手机扫桌面二维码。中继是**付费订阅**，且用户扫不了码 → **不走**。用户截图里的六步说明就是这条路，别照它做。
- 手动地址+口令：官方同样支持（插件文档 §3/§8），免费、不扫码 → **走这条**。App 里点「电脑图标 → 新增电脑 → 手动输入」。

## 服务端布局（2026-12-01 实测可用）
- web profile 装 `@dsh-mobile/mobile-remote`（npm 最新版 3.5.1）。
- 启动脚本 `/opt/data/scripts/feiyu_web_start.sh`：设 `HOME=/opt/data`、`DSH_HOME`、`PATH` 含 `<本机凭据文件>/bin`、`DSH_PERMISSION_MODE=workspace-write`，从 `<本机凭据文件>` 读 key 注入 `HUNYUAN_API_KEY`，再 `cd /opt/data && exec dsh web --no-open`。**不注入 key 则 tokenhub/hy4-flash 选不中、会话建不起来**。
- 人格来自 `/opt/data/AGENTS.md`（大肥鱼）；建会话必须 `cwd=/opt/data`，默认 `/root` 会因 hermes 权限 `EACCES scandir /root` 失败。
- `cordis.patch.yml` 给 mobile-remote 配：`lanBridge:{enabled:true,port:3082,host:0.0.0.0}`、`trustedHosts:[<服务器IP>]`、`authToken:"@auto"`（读 `<本机凭据文件>/mobile-remote/auth-token`，33 字节强口令，不写死进配置文件）。
- **改 App 里显示的模型或默认模型也在同一份 `cordis.patch.yml`**（`llm-pi-ai.config.providers` + `agent-default-model`），不在 `config.yaml` 也不在 `feiyu.config.json`；三套配置的分工、key 注入和重启坑见 `tencent-tokenhub-usage` 第 7 节。
- nginx 反代：隐蔽路径 `/UkkchWUvsBMb/` → `http://172.17.0.2:3082/`。location 必须放进 `listen 80 default_server` 那个 server 块（第一个），别放 8083 那个；SSE 要 `proxy_buffering off` + `proxy_read/send_timeout 900s`。
- **必须配三个 location**（2026-12-01 真机 access log 实证）：
  1. `location ^~ /m/api/ { proxy_pass http://172.17.0.2:3082/m/api/; }` —— App 读 bootstrap 的 `server.path=/m` 后会请求 `/m/api/bootstrap`、`/m/api/events`（丢掉隐蔽前缀），不接这条就落到 SPA fallback 拿到 HTML，App 一直"离线·自动重连"。用 `^~` 保证优先于 `location /` 的 `try_files /index.html`。
  2. `location /UkkchWUvsBMb/api/ { proxy_pass http://172.17.0.2:3082/m/api/; }` —— App 填不带 /m 地址时自己拼的 `/api/...`。
  3. `location /UkkchWUvsBMb/ { proxy_pass http://172.17.0.2:3082/; }`。
  三条都受 App 口令保护：无 `x-mobile-token` 一律 401（必须验证门禁没失效）。`rewrite ... break` 配 `proxy_pass 带/` 不生效，别用 rewrite，用独立 location。

## 我踩过的坑（务必避开）
- **web 有两个消费者，对 bind 地址的要求冲突——先确认要满足哪一边**：① DSH 手机 App 走 mobile-remote 桥 3082，桥内部把上游写死成 `127.0.0.1:<web端口>`，且 `lanBridge.enabled:auto` 只在 web 绑 loopback 时才启用；② nginx 的 `/dsh/` location 直连 `<容器IP>:<web端口>`，web 只绑 loopback 时这条从 eth0 过去是 `000` → 502。**只要手机 App**：`dsh web --port 3080 --no-open`（不带 `--host`），web 绑 loopback、桥绑对外，链路自洽；此时给 web 加 `--host <具体IP>` 会让桥断掉，公网返 `bridge-unavailable: upstream webserver unreachable`，这是「App 断网」的根因。**`/dsh/` 也要能进**：改成 `--host <容器IP>` 让 web 监听 eth0，同时起一条 loopback 转发 `127.0.0.1:<web端口> → <容器IP>:<web端口>` 补上桥写死的那个上游，两边就都通。转发脚本要自己 daemon 化（`PPID=1`）才能活过 agent 会话，并写进实际拉起 web 的启动脚本做到重启自愈。**转发脚本绝不能带 socket 超时**：`socket.create_connection(addr, timeout=5)` 的 timeout 会留在返回的 socket 上，SSE 空闲满 5 秒就被切断，而 mobile-remote 心跳 25 秒，表现为 App 一直「重连」；建连后要 `up.settimeout(None)`。排查时直连 3080 空闲 5.005 秒必断、而 3082 正常，就是这条转发在作祟。**`0.0.0.0` 一律被 DSH 主动拒绝**（wildcard address not supported，防 RCE），别想靠通配地址一举两得。**改 web 命令行必须同步改看门狗的 `PROC_PATTERN`**，否则旧参数会把修复覆盖回去。
- **改启动命令必须同时改看门狗的 `PROC_PATTERN`**：`scripts/dsh_web_guard.sh` 每几分钟按 `PROC_PATTERN` 判断进程是否存在、用 `start_dsh.sh` 拉起。只改 `start_dsh.sh` 里的 `dsh web` 参数而不改 PATTERN，看门狗会误判不健康并按旧参数重拉，把你的修复覆盖。两处一起改、一起备份，然后端到端验证。
- **健康检查码别读反**：带/不带 token 访问 web 或 3082 桥或 bootstrap 返回 `401 auth-required` 是**正常**（说明链路通、门禁在）；`502`、`bridge-unavailable: upstream webserver unreachable`、空响应才是真断。排查先分这两类，别见 401 就重启。
- **重启 web 后 `/dsh/` 又 401，先查 `~/.dsh_url` 里的 token 是不是旧的**：web 每次重启生成新 token，启动脚本固定 `sleep 2` 取不到、或 `tail -1` 抓到日志末尾的重试行，`.dsh_url` 就留着旧值。修法：启动脚本里**轮询最多 30 秒**抓 `dsh-web.log` 的 `token=`，拿到后同步写 `<本机凭据文件>` 与宿主机 `~/.dsh_url`（都 600），并重生依赖 token 的页面与总册。判据是日志、两个 `.dsh_url`、页面三处 token 一致；验证 curl 必须走下面的 cookie 流程，别只看裸 `curl -L`。
- **验证 `/dsh/?token=...` 用不带 cookie jar 的 `curl -L` 会假 401**：token 校验成功后 web 回 303 + `Set-Cookie` 并跳 `./`，curl 跟随时没带 cookie 就被当未登录打回 401——是 cookie 丢了，不是 token 错。用 `curl -c jar -b jar -L -o /dev/null -w '%{http_code}' '<url>/dsh/?token=...'` 模拟浏览器，200 才算通。
- **App 填的地址末尾不要带 `/m`**（2026-12-01 真机截图推翻旧结论）：App 弹窗明确"末尾不需要 /m，形如 http://IP:3080"，它会自己在地址后拼 `/api/bootstrap`。所以地址填 `http://<服务器IP>/UkkchWUvsBMb`（不带 /m）。服务端靠上面那个独立 `/api/` location 补 `/m` 前缀转发。曾误以为必须带 /m，让用户白试一次。
- **nginx 别加 `auth_basic`**：App 不发 Basic Auth 头，加了 App 直接连不上。只靠 App 口令 + 隐蔽路径。
- 认证头是 `x-mobile-token`，不是 `Authorization`/`x-auth-token`（用错得 401）。
- 宿主机**两个 nginx master 共用 80（SO_REUSEPORT）**，`nginx -s reload` 可能打到错实例；用 `kill -HUP <监听80的master>`（当时 136807，见 `/run/nginx.pid`），再用 `nginx -T | grep <路径>` 确认配置进去了。判断生效只信端到端从公网 IP curl，别信单次返回。
- **bootstrap 的 `server.urls` 必须广播公网地址**，否则 App 首连后改用内网候选 `172.17.0.2:3082`/`127.0.0.1:3080` 重连，手机连不上→报"不是 DSH 电脑端/要同 WiFi"，App 截图里「电脑地址」会显示成 `http://172.17.0.2:3082` + 「离线·自动重连」。插件无此配置项：实际安装路径是 `<本机凭据文件>/profiles/web/node_modules/@dsh-mobile/mobile-remote/lib/routes/app-state.js`（不是 `.dsh_npm/node_modules`）；在 urls 计算后加 `const _urls = process.env.DSHM_PUBLIC_URL ? [process.env.DSHM_PUBLIC_URL] : urls;`，并把 `server:{...,urls,...}` 改用 `_urls`；启动脚本设 `export DSHM_PUBLIC_URL="http://<服务器IP>/UkkchWUvsBMb"`。改前备份 `.bak-<时间戳>`，`node --check` 验语法。**插件升级会覆盖此改动，需重打**——判据：在插件目录 grep `DSHM_PUBLIC_URL` 无命中就是被覆盖了，重打后重启再验证；同时查进程环境含 `DSHM_PUBLIC_URL`。`export DSHM_PUBLIC_URL` 必须写在**真正拉起进程**的 `/opt/data/cache/start_dsh.sh`（看门狗调用的）里；写在 `feiyu_web_start.sh` 里不算数（它不被调用）。源码补丁在、但环境变量没设时 bootstrap 照样广播内网地址——务必重启后从公网带 `x-mobile-token` 打 `/api/bootstrap` 确认 `server.urls` 是公网那条（直连 3082 的 bootstrap 也应同值），别只看源码里有没有补丁。
- **诊断连不上的杀手锏：看 App 真实请求日志**，按手机公网 IP 过滤，`Dart/3.x (dart:io)` 就是官方 App 的请求。**别把日志路径写死成 `/var/log/nginx/access.log`**——server 块的 `access_log` 常指到别的名字（这台机是 `/var/log/nginx/sleep-radio.access.log`），默认那个可能是 0 字节；先 `grep -rn access_log /etc/nginx/conf.d/deploy.conf` 确定实际文件，含轮转日志一起查。靠它既能发现 App 请求 `/m/api/events` 拿到 HTML fallback（缺 `/m/api/` location），也能发现 `POST /m/api/sessions` 连续 400（功能废，见下节）。别猜 App 内部逻辑，日志是权威。
- 无隐蔽路径的 `/m/api/...` 曾经返回 200 是 SPA 首页 fallback（HTML），不是接口暴露；现在 `^~ /m/api/` 已接管，返回真接口 JSON，无口令仍 401。
- **判断桥通没通看错误码**：公网 bootstrap 返 **401（auth-required）就是链路通了**（只是 token 没带对），返 **502 / bridge-unavailable 才是真断**。别把 401 当故障继续反复重启。
- **改启动参数要连看门狗一起改**：实际拉起 web 的是 cron `dsh_web_guard.sh`（每 5 分钟按 `PROC_PATTERN` 匹配进程，不匹配就重拉）→ `/opt/data/cache/start_dsh.sh`，**不是** `feiyu_web_start.sh`。只改一处会被看门狗用旧参数覆盖回去；两处的 `dsh web` 命令行与 `PROC_PATTERN` 必须一致，改前各自备份 `.bak-20261201_fixnet`。web 进程必须注入 `ARK_API_KEY`（大肥鱼切火山 key 后），否则模型选不中。重启后 App 存的口令可能失效，让用户去 App 重填（口令读 `<本机凭据文件>/mobile-remote/auth-token`，私聊单独发，不进文件/日志）。
- **诊断"连不上"别看 `dsh-help-me-to-ask.log` 的 DeepSeek `QUOTA`/`402`/`Insufficient Balance`**：那是 help-me-to-ask 插件的旧 fallback 日志，不是 DSH 主模型链路。主链路是火山 Ark（`cordis.patch.yml` 的 `provider: ark`，web 进程注入 `ARK_API_KEY`）；判据是火山 API 实测与那份配置。拿旧 fallback 日志下"DSH 断网/欠费"结论会被用户当场纠正。

## App 卡在"连接中…"但服务端全绿

用户说「服务器 DSH 断线」先加载本技能按层查，别抓 `dsh-help-me-to-ask.log` 的 402 当结论。手机 App 截图显示「离线·自动重连 / 卡在正在找这台电脑」且「电脑地址」是 `172.17.0.2:3082` 或 `127.0.0.1:3080` → 九成是 bootstrap 广播内网地址（`server.urls` 检查见上），不是服务挂了；不先发截图就先查 bootstrap 的 `server.urls`。

截图显示 IP + "连接中…"不等于服务端断了。按层确认：公网 `/`、`/m` 200 → 3080/3082 在听 → `/m/api/bootstrap` 无 token 返 401（=链路通、门禁在，不是故障）→ nginx 确有 `/m/api/` location 反代到 3082 → 容器内直连 3082 答 `auth-required`。全绿就别重启 web、别改 nginx：问题在 App 本地（缓存的口令、长连接状态显示卡住、旧 token）。

- 让用户**彻底杀掉 App 进程重开**，仍卡就重填地址与口令（口令从 `auth-token` 读，私聊单独发）。重开后看 `session-activity.json` 时间戳有没有新写入。
- 顺手查一条：`/m/api/` 上若被加过 `auth_basic`（如 `.pda_htpasswd` 之类），App 不发 Basic Auth 头，会一直"连接中…"——见上面"nginx 别加 auth_basic"那条。判据是那个 location 的**实际生效配置**（`nginx -T` / 完整 conf），不是 htpasswd 文件的 mtime：据文件时间推断"口令轮换导致 App 失效"是被 `auth-token` 未变推翻过的错路。

## 链路通但功能废：测试通过却开不了会话
- **「测试通过」≠能用，连不上分两类**：App 面板「测试通过」、上次错误「无」、diagnostics `mobileOnline=1`、bootstrap 200，只证明链路通；若 `POST /m/api/sessions` 返 400 `gateway/service-unavailable: session/modelCatalog: active Service "sessionController" is unavailable`，是功能废。此时查 `/UkkchWUvsBMb/api/diagnostics`：`services.workspaceRegistry`、`checks.workspaces`、`checks.hostCapabilities['workspaceRegistry.stateWrite']` 任一为 false/missing，notes 里出现 `workspaceRegistry.stateWrite=missing`，即 workspaceRegistry 没激活、sessionController pending 的连锁。别反复重启网络层，问题在宿主能力。
- **workspaceRegistry 被 root 属主 session 目录卡死**：sessions 根 `<本机凭据文件>/sessions/--opt-data--/` 正常全是 hermes:hermes；若混入 root:root 的 `session-*` 子目录（某处以 root 跑 dsh 留下），web 以 hermes 跑，扫到即 `EACCES scandir`，workspaceRegistry 起不来 → 建会话全 400。修法：先记录原属主备用，再从**宿主机路径**（容器内 `/opt/data` 是宿主机 `/opt/hermes-agent/data` 的 bind mount，容器内 hermes 用户改不动 root 目录）对那几个目录 `chown -R hermes:hermes`，重启 web，验证 diagnostics 三项变 True/True/ok 且 POST sessions 拿到 sessionId。只改属主、数据不动、可逆。
- **重启 web 别用 `pkill -f 'dsh web --port 3080'`**：命令行里含同样字符串，pkill 会匹配到执行它的 bash 自己，把当前 shell SIGTERM，后续命令（含拉起）全部中断，web 没起来公网直接 502。用 `pkill -f '^node <本机凭据文件>/bin/dsh web --port 3080'`，或先 `pgrep` 取 PID 再 `kill`；杀完确认进程没了，立刻用改好的启动脚本拉起并轮询 bootstrap 到 200。
- **kill 完要等端口真释放再跑 `start_dsh.sh`**：旧进程退出和端口释放有延迟，`kill` 后 3 秒拉起会撞 `EADDRINUSE 172.17.0.2:3080`，日志报 `dsh: startup failed: 2 required plugins did not activate … webserver listen EADDRINUSE`（看着像插件配置病，其实是端口被旧进程占着）。判据：`dsh-web.log` 里的 `Failed plugins: webserver … EADDRINUSE` + `/proc/net/tcp` 里该端口还在 LISTEN。做法：kill 后轮询端口直到 `172.17.0.2:3080` 不在 LISTEN 再跑 `start_dsh.sh`；踩了坑就等几秒重跑一次即可（新进程已退不会打架）。
- **看门狗 `PROC_PATTERN` 要写全实际命令行参数**：`scripts/dsh_web_guard.sh` 里 `PROC_PATTERN='dsh web --port 3080'` 匹配不上实际命令行 `dsh web --host 172.17.0.2 --port 3080`，`pgrep` 返回空，但 health 码 401 会让它判 healthy 并继续写 `pid=none`（看门狗失明，真挂了也不认）。改成 `PROC_PATTERN='dsh web --host 172.17.0.2 --port 3080'`，跑一次 `sh dsh_web_guard.sh` 确认 state 文件里 pid 是数字。

### 另一个成因：`cordis.patch.yml` 的 `!!js` 表达式求值抛错，整条插件链 pending

现象和上面一模一样（HTTP 401 照常应答、页面打得开，但会话建不了、正在跑的会话停在半截不动），只是 diagnostics 里不是 workspaceRegistry 倒，而是 `dsh-web.log` 末尾挂着一串 `pending (waiting for service …)`，从 `sandbox-policy`、`fs-sandbox`、`fs` 一路等到 `session-controller`。

- 根因：`<本机凭据文件>/cordis.patch.yml` 里某个 `!!js` 表达式在当前 profile 下抛异常（实测 `ctx.headlessStartup?.additionalWritableRoots`——`headlessStartup` 只在 headless 模式注入，web profile 访问未注入的属性时 Cordis 上下文代理是 throw，不是返回 undefined）。一个插件的配置求值失败，会把它依赖的下游全部卡在 pending，注入给它的 hooks 也被摘掉（日志有 `… removed … without inject`），于是「进程活着、端口通、401 正常、实际什么都没法用」。
- 判据：`grep -n 'pending (waiting for service\|without inject' /opt/data/cache/dsh-web.log | tail`。日志里第一个报错的插件才是源头，别去查 sessionController 本身。
- 修法：可选服务一律用不会抛错的取值 `ctx.get('<服务名>')?.field ?? []`（`ctx.get()` 对未注入服务返回 undefined）。备份 `.bak-<时间戳>` 后改，`kill <旧 pid>` + `bash /opt/data/cache/start_dsh.sh` 重启，重启后 grep 日志确认没有新的 `pending` 行。
- **坑：健康码和看门狗分辨不出这种病。** 401 只说明门禁在，不代表插件栈激活了；只看进程和端口码的看门狗会把它判成健康，用户那边就是干等。探活要加一条 `dsh-web.log` 里新出现 `pending (waiting for service` 的检查，或打 `/api/diagnostics` 看 `services.sessionController`。
- **写 `!!js` 补丁前先问这个服务在这一档 profile 里有没有**：`?.` 挡不住 Cordis 代理的 throw，必须 `ctx.get()`。

### 被中断的会话怎么确认、怎么接回去

- 判「做到一半被打断」：用 node 解压 `session.v4.jsonl.zstd`，末尾是 `step/start` / `tool/call` 而没有后续 `assistant/message`，且文件 mtime 停在中断时刻——是被掐断，不是它自己在想。
- 接回去：带 token 打开 DSH Web（公网入口不稳时用容器内 `http://172.17.0.2:3080/?token=<token>`，token 在 `<本机凭据文件>`）。首屏只有「Choose workspace」、没有会话列表，就是工作区没选对，先选 `/`（根工作区）再找那条会话。往输入框（`[contenteditable=true]`，类名带 `_input`）填一句「环境已修好，先核对现状再从断点继续」并点 `button[aria-label="Send message"]`——明确告诉它中断不是它的错，否则它会去重查根因、重复跑。发完再解压会话文件，看到新的 `step/start` 才算接上。

## App 反复显示「重连」（SSE 事务流反复断开）
先当「传输层空闲超时」查，不是 App bug、也不是 DSH 插件 bug。分层探测：带 `x-mobile-token` 分别打公网 `/UkkchWUvsBMb/api/events`、`http://172.17.0.2:3082/m/api/events`、`http://127.0.0.1:3080/m/api/events`，用 Python raw socket 或 `curl -N -w 'closed after %{time_total}s\n'` 记「收到最后字节到 EOF 多久」。**EOF 是固定秒数（如 5.005s）且远小于心跳 25s → 某一跳有空闲读超时**，服务端心跳来不及救。
- **已知根因：loopback 转发脚本带短超时**。`/opt/data/cache/loopback3080_forward.py`（补 mobile-remote 上游写死的 `127.0.0.1:3080`）里 `socket.create_connection(TARGET, timeout=5)` 的 timeout 留在 socket 上，5 秒没数据 `recv` 就超时抛错、pipe 退出把连接切了。修法：建连后立刻 `up.settimeout(None)`；脚本自 daemon（double-fork），kill 旧 PID 后直接 `python3 /opt/data/cache/loopback3080_forward.py` 即返回，`pgrep -af loopback3080_forward` 核实。修完用探针确认空闲 >15s 仍在线（修前必在 5.005s 断）。
- **通用规则**：凡自写 TCP/HTTP 转发、SSE/WS 代理，connect 超时只在建连时用，连上后必须 `settimeout(None)` 或设成远大于心跳的长超时。
- **同端口多个 listener 时先确认实际连到了谁**：127.0.0.1:3080 可能被转发进程占着、不是 node。`ss -lntp` 没输出就读 `/proc/net/tcp` 取 hex 地址（`0100007F:0C08`=127.0.0.1:3080，`020011AC:0C08`=172.17.0.2:3080）的 inode，遍历 `/proc/[0-9]*/fd` 找属主进程。
- **不要在活进程上盲改插件加日志再重启**（会打断用户正用的会话，而且不一定拿得到日志）。用 Node inspector 免重启取证（`kill -USR1 <node pid>` 开 127.0.0.1:9229，CDP 查 `_getActiveHandles()` 里 Server 的超时、给 `net.Socket.prototype.destroy/end` 套壳看调用栈），完整手法见 `references/sse-reconnect-debug.md`。

## 给用户的连接信息
- 电脑地址：`http://<服务器IP>/UkkchWUvsBMb`（整条复制，**末尾不要带 `/m`**，App 自己拼 `/api/...`）
- 访问口令：读 `<本机凭据文件>/mobile-remote/auth-token`，**只在私聊单独发给用户**，不写进任何文件/日志/报告。
- 提醒用户：公网明文，地址和口令别外泄；泄露就立刻换口令（改配置 `authToken` 或删 token 文件重启）。

## 验证（端到端，缺一不可）
- 无口令访问 `/UkkchWUvsBMb/api/bootstrap` → 401；带 `x-mobile-token` → 200，且 `server.urls` = 公网地址。`/UkkchWUvsBMb/api/diagnostics` 带口令 → 200 且 `plugin.name=dsh-mobile-remote`（App 探测电脑端就查这个）。两条路径（带/不带 `/m`）都要 200。
- 建会话 `POST /m/api/sessions` `{"cwd":"/opt/data"}`；发消息 `POST /m/api/send` `{"sessionId":...,"text":...}`；读 `/m/api/history?sessionId=`。**建会话必须拿到返回的 `sessionId` 才算修好**：返 400 / `gateway/service-unavailable` 就是没修好，这是区分「链路通」和「真能用」的硬指标；同时核对 diagnostics 的 `services.workspaceRegistry=true`、`checks.workspaces=true`、`checks.hostCapabilities['workspaceRegistry.stateWrite']=ok`。
- 实测大肥鱼回过「怕猫、恨星期一、一顿三碗白饭，还把烧掉的 token 记成饭钱…哼」。
- **App 真机配对助手做不了**（够不到用户手机）：给用户地址口令让他自己填，连不上就把 App 报错原话发回再调。

## 服务器端独立工作台页 `/ds/`（iframe 嵌 DSH + 任务卡）
用户要「服务器端 DSH Web 单独一个漂亮网页、有任务卡、不要毛玻璃」时，交付 `/ds/` 静态页，不复用官方 SPA：
- 单文件 HTML 模板（`scripts/ds_template.html`）留 `__TOKEN__` 占位符 → 生成脚本（`scripts/gen_ds_page.py`）从 `/root/.dsh_url` 正则提 token 注入 → 写宿主机 `/srv/www/ds/index.html`；nginx `location = /ds { return 301 /ds/; }` + `location /ds/ { alias /srv/www/ds/; index index.html; }`。token 不进模板、不进 git。
- 左侧任务卡点击复制提示词，粘到右侧 iframe 的 DSH 输入框回车派活；手机端分「任务卡 / DSH对话」两个 tab。
- 官方 DSH 前端自带 `backdrop-filter`，同域 iframe 加载后 JS 注入 `style#no-blur`（`*{backdrop-filter:none!important;-webkit-backdrop-filter:none!important}`）进 `frame.contentDocument.head`，load + 两次延时覆盖异步样式；不改官方资源、不走 nginx `sub_filter`。
- **零毛玻璃是用户稳定偏好**：blur 拖内存、老机器发热，给这个用户做页面默认不用 `backdrop-filter`/毛玻璃卡片，用实色 + 实边框。
- 完整配方与验收见 `references/workbench-page.md`。

## 用户发来手机 App 截图：自己去服务器读那条会话，别问「这是什么」

截图里的会话就是服务器 `<本机凭据文件>/sessions` 里的一条 DSH 会话，能直接读原文。

- **标题 → 会话 id**：`<本机凭据文件>/mobile-remote/session-titles.json` 的 `entries`（同名标题可能多条：取 `updatedAt` 最新那条，再 `ls -lt` 会话目录按 mtime 确认谁还在写；文件 mtime 只有秒级、目录里还有 `session.lock`，别看花眼以为目录是空的）。
- **正文**：`<本机凭据文件>/sessions/--opt-data--/<session-id>/session.jsonl.zstd`（zstd 压缩 jsonl；文件名形如 `session.v*.jsonl.zstd`，以目录里实际为准）。这台机没 `zstd` 命令、Python 也没装 `zstandard` → 用 node 自带 zlib 解：
  ```bash
  node -e "const z=require('zlib'),fs=require('fs');fs.writeFileSync('out.jsonl',z.zstdDecompressSync(fs.readFileSync(process.argv[1])))" <file.zstd>
  ```
- **判跑没跑完**：末尾有 `turn/end`（`runStatus.kind=completed`）就是这轮结束；最后一条 `assistant/message` 的 text 块就是它给用户的结论。`job/settled 详情不可用` 只是旧服务端没存详情，不是报错，别当故障去修。
- 它结论里写的产物路径（`Written to: ...`）顺手 `ls -l` 核一下在不在、多大，再转述给用户。
- **用户问「它现在在干什么、靠不靠谱」时的读法**：先看会话尾部的 `tool/call` 与 `job/registered` 的 label（就是它跑的命令原文），确认此刻在改哪个分支/文件；再看它落盘的状态——`<项目>-work/ledger/tasks.jsonl`（pending/in_progress/done）、`engineering/README.md` 的「当前进展 / 已执行验证」、`ledger/token-ledger-snapshot.tsv` 的 TOTAL 行（`uncached_input+output` 就是计费量，缓存读另算）、`reports/reviews/` 复核报告。靠谱与否看三条：报告是否给证据分档（跑过 / 只读代码 / 待真机）并敢自己判 No-Go；交叉复核有没有真驳回原结论（全盘 100% 确认反而要警惕）；剩下的闸门（真机私钥、真人盲测）是不是真够得着——够不着就如实说「最多交离线成绩单」，别说能上线。汇报用产物说人话：审计几路、复核几路、正在修哪几个 P0/P1、还差哪几个阶段，别贴工具行。

## 手机屏上「一行行 list_agents / bash / job」能不能只显示人话

那些行是 App 自己的「工具活动摘要」（插件 README：普通模式显示对话时间线 + 工具活动摘要，调试模式才展开原始参数/结果）；**渲染在 App 端，服务端 mobile-remote 插件没有开关**（`lib/config.js` 里没有 verbosity／display 类字段）。用户说「这些过程看不懂」时不要翻插件源码找开关、不要重启服务，给三条能落地的：
- 先把事实用人话讲清：读那条会话的结论，告诉他做到哪、完了没有（见上一节）。
- 想屏幕少堆行 → 改 DSH 自己的指令文件（**不是** `/opt/data/AGENTS.md`，那是 Hermes 的，DSH 明确不读）。真正生效的只有两处：用户级全局 `$DSH_HOME/AGENTS.md` = `<本机凭据文件>/AGENTS.md`（对所有 DSH 会话生效，包括手机端起的所有 session），以及项目级 `AGENTS.dsh.md` / `CLAUDE.dsh.md`（路径来自 `cordis.patch.yml` 的 `agent-instructions.instructionFileCandidates`）。在全局文件里加一节「手机屏幕只给人话」：只写结论和下一步、不列步骤不贴命令、多步并成一条命令、超 1 分钟的活先回一句再丢后台、详细结果写文件只给路径。新会话才吃到改动，旧会话不追溯。改完验证：解压一条改后新建的 `session.v*.jsonl.zstd`，grep 新加的标题短语能命中，才算真加载（此前那条会话里搜「工程执行体规范」就是判据）。
- 想彻底只见人话 → 另做简洁手机页（`/ds/` 工作台那条路，只放进度与人话结果）。
- **别把 DSH 会话跑的活说成 DSH 自己的规矩**：截图里那种「XX 体验审计」会话是 DSH 在服务器上执行的一条普通会话，审计对象是另一个项目；改 `<本机凭据文件>/AGENTS.md` 改的是 DSH 自己。回话时点明对象（「服务器 DSH 的全局规矩」）别混成被审计的产品名，也别把产品名说岔（名字以审计报告标题为准，先读文件再开口）。

## 清理 DSH 测试会话（一句话 / 回复收到 / pong 这类）
用户说「把 DSH 里乱七八糟的测试删干净」时：
- 标题表 `<本机凭据文件>/mobile-remote/session-titles.json` 结构是 `{version:1, entries:{<id>:{title,revision,at}}}`（不是 id 平铺）；会话目录在 `<本机凭据文件>/sessions/<cwd 编码目录>/<id>/`，`--opt-data--`、`--root--`、`--opt-data-nexus--` 等多个 cwd 目录都要扫。
- 先按标题正则选测试类（一句话 / 你是谁 / 回复收到 / pong / 连通性验证 / 文件写入验证 / 界面确认测试），再排除真工作（C152、部署与验证、修复与验证、批2、脚本包），把清单先给人看一眼。
- 别直接 rm：`mv` 到 `/opt/data/cache/dsh-sessions-trash-<时间戳>/<cwd>/<id>` 并写 deleted-list.txt；再从 `entries` 删键，同步从 `session-message-time.json`、`session-activity.json` 删 key，回写 JSON。DSH 在跑不影响，重启后重扫。
- 用 execute_code 跑 Python：在 `bash -lc '... python3 - <<EOF'` 里嵌带引号的 f-string 容易转义炸出 SyntaxError。

### 归档历史会话（服务器 DSH 和 Mac 桌面 DSH 都适用）
用户说「把历史会话清理一下，没用的挪出去归档」时：
- **界面会话列表不是扫盘来的**，真源是 `~/.dsh/storages/workspace.json` 的 `tables.workspaces[*].sessionIds`（服务器 `<本机凭据文件>/storages/workspace.json`）。磁盘上常有几百个会话目录而列表只有几十条，差的是子代理/孤儿会话。只 mv 目录不改这个文件，界面仍列着这些条目、点开报错；只删 id 不 mv，文件还占磁盘。
- 步骤（顺序要紧：**先停进程，避免它把内存里的旧列表写回磁盘**）：
  1. 备份 `workspace.json` 成 `workspace.json.bak-<日期>-archive`。
  2. 按 mtime 把旧会话目录 `sessions/<cwd>/<id>/` mv 到归档目录（如 `/opt/data/archive/dsh-sessions-<日期>/server/<cwd>/<id>`，Mac 用 `~/.dsh/sessions-archive-<日期>/`），保留 cwd 层级方便原路搬回。
  3. 从 `workspace.json` 每个 workspace 的 `sessionIds` 里删掉被归档的 id；`global.archivedSessionIds` 留空即可（那是 DSH 自己的「已归档」集合，文件搬走后别往里加）。
  4. 重启：服务器 `pgrep -f "dsh web --host"` 取 pid → `kill <pid>` → `bash /opt/data/cache/start_dsh.sh`（`dsh_web_guard.sh` 的 cron 通常停用，别指望它自动拉起）；Mac 桌面 App 见「重启 App」那条。
- **保留集不能只按日期切**：`<本机凭据文件>/storages/schedule.json` 里定时任务的 `involvedSessionIds` 引用的会话、以及当前还在等审批/在跑的会话都要留，哪怕日期旧。默认留最近 2–3 天的即可，其余全归。
- 验收：`sessionIds` 总数 == 留下的会话目录数，web 返 401（正常），Mac App 进程起来了。
- 回滚：把归档目录搬回 `sessions/<cwd>/`，id 加回 `sessionIds`。

### 历史会话列表为空（手机 App 显示 0 条）
- 先看访问日志里 App 实际发的请求参数，不要先猜超时或扫描慢：18:40 改等待上限 60 秒、18:48 改查询范围加缓存，两版都没用（用户回「还是不行」），真因是 **App 带 `cwd` 参数、服务端按 cwd 精确过滤**，会话分布在 `/opt/data` 与 `/opt/data/home` 时选任何工作区都过滤成 0 条。去掉该接口的 cwd 过滤即好，实测带任意工作区参数 0.01 秒返回全量、冷请求约 11 秒。
- 列表只含 App 里跟赫尔墨斯聊过的会话，微信那条通道的记录不在里面，别当成 bug 去查。
- 排查记录：`06_Operations/2027-01-01_DSH-Go历史会话列表为空排查记录.md`。

## 两个 DSH 实例互通（跨机派活/台账）
远程配对只是把手机接进来了；要让服务器 DSH 与本机 DSH 互相派活、回收结果，走另一套（任务台账 + bridge，含两端 `dsh headless` 无头执行路径），见 `dsh-cross-host-bridge`。

## 维护
- **断线先查广播地址**：手机 App 连不上先看服务端广播出去的是不是内网地址（172.17.0.2:3082 这类）；插件升级会把「广播公网地址」的本地补丁冲掉，App 一重连就被导回内网。重打补丁、重启后确认广播值是公网入口，再让用户重填地址。用户报断线时不许开口先否定「不是掉线」。
- **改监听地址（如换到 Tailscale IP）前先给影响清单**：谁还能连、谁失效（局域网直连停、旧配对链接全部作废）、哪项随重启会变（utun 网卡名）；改完必须实测公网/tailnet 入口并给回滚。影响清单不能等主人问才算。
- **配对链接 2 分钟有效**，手上一过期就重新生成即可；取码不许为它重启主人的桌面 DSH App（先找命令行生成或读本地状态文件的取法，实在只能重启就先说明代价再问）。
- 后台 `dsh web` 可能留多个进程 / 迟到日志（输出旧地址 3080/3081/3082）；只要公网入口 200 + 大肥鱼能回话就是好的，别反复重启。
