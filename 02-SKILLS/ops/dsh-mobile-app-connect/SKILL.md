---
name: dsh-mobile-app-connect
description: Use when 要让 DSH 手机端连服务器大肥鱼，或做服务器端 DSH Web 工作台页。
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

## 先分清连的是哪台电脑
用户发「新增电脑」截图、或说「扫码」时，先确认他要连的是**服务器上的大肥鱼**还是**某台 Mac 上的桌面客户端 app**：
- 社区 Intel macOS 桌面版（如 bgy8023 移植版）**没有** mobile-remote 插件、没有扫码配对入口。判断方法：解包 `Contents/Resources/app.asar` 搜 `claud.ing`/`mobile-remote`/`relay`，无命中即无此能力；其界面也只监听 loopback（如 `127.0.0.1:51763`），没有手机可达的桥。这条路走不通，别在桌面 app 里找扫码按钮，直接说明白。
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
- **bootstrap 的 `server.urls` 必须广播公网地址**，否则 App 首连后改用内网候选 `172.17.0.2:3082`/`127.0.0.1:3080` 重连，手机连不上→报"不是 DSH 电脑端/要同 WiFi"。插件无此配置项：改 `node_modules/@dsh-mobile/mobile-remote/lib/routes/app-state.js`，在 urls 计算后加 `const _urls = process.env.DSHM_PUBLIC_URL ? [process.env.DSHM_PUBLIC_URL] : urls;`，并把 `server:{...,urls,...}` 改用 `_urls`；启动脚本设 `export DSHM_PUBLIC_URL="http://<服务器IP>/UkkchWUvsBMb"`。改前备份 `.bak-prepublic`，`node --check` 验语法。**插件升级会覆盖此改动，需重打**。`export DSHM_PUBLIC_URL` 必须写在**真正拉起进程**的 `/opt/data/cache/start_dsh.sh`（看门狗调用的）里；写在 `feiyu_web_start.sh` 里不算数（它不被调用）。源码补丁在、但环境变量没设时 bootstrap 照样广播内网地址——务必重启后从公网 curl bootstrap 确认 `server.urls` 是公网地址，别只看源码里有没有补丁。
- **诊断连不上的杀手锏：看 App 真实请求日志**，按手机公网 IP 过滤，`Dart/3.x (dart:io)` 就是官方 App 的请求。**别把日志路径写死成 `/var/log/nginx/access.log`**——server 块的 `access_log` 常指到别的名字（这台机是 `/var/log/nginx/sleep-radio.access.log`），默认那个可能是 0 字节；先 `grep -rn access_log /etc/nginx/conf.d/deploy.conf` 确定实际文件，含轮转日志一起查。靠它既能发现 App 请求 `/m/api/events` 拿到 HTML fallback（缺 `/m/api/` location），也能发现 `POST /m/api/sessions` 连续 400（功能废，见下节）。别猜 App 内部逻辑，日志是权威。
- 无隐蔽路径的 `/m/api/...` 曾经返回 200 是 SPA 首页 fallback（HTML），不是接口暴露；现在 `^~ /m/api/` 已接管，返回真接口 JSON，无口令仍 401。
- **判断桥通没通看错误码**：公网 bootstrap 返 **401（auth-required）就是链路通了**（只是 token 没带对），返 **502 / bridge-unavailable 才是真断**。别把 401 当故障继续反复重启。
- **改启动参数要连看门狗一起改**：实际拉起 web 的是 cron `dsh_web_guard.sh`（每 5 分钟按 `PROC_PATTERN` 匹配进程，不匹配就重拉）→ `/opt/data/cache/start_dsh.sh`，**不是** `feiyu_web_start.sh`。只改一处会被看门狗用旧参数覆盖回去；两处的 `dsh web` 命令行与 `PROC_PATTERN` 必须一致，改前各自备份 `.bak-20261201_fixnet`。web 进程必须注入 `ARK_API_KEY`（大肥鱼切火山 key 后），否则模型选不中。重启后 App 存的口令可能失效，让用户去 App 重填（口令读 `<本机凭据文件>/mobile-remote/auth-token`，私聊单独发，不进文件/日志）。
- **诊断"连不上"别看 `dsh-help-me-to-ask.log` 的 DeepSeek `QUOTA`/`402`/`Insufficient Balance`**：那是 help-me-to-ask 插件的旧 fallback 日志，不是 DSH 主模型链路。主链路是火山 Ark（`cordis.patch.yml` 的 `provider: ark`，web 进程注入 `ARK_API_KEY`）；判据是火山 API 实测与那份配置。拿旧 fallback 日志下"DSH 断网/欠费"结论会被用户当场纠正。

## App 卡在"连接中…"但服务端全绿

截图显示 IP + "连接中…"不等于服务端断了。按层确认：公网 `/`、`/m` 200 → 3080/3082 在听 → `/m/api/bootstrap` 无 token 返 401（=链路通、门禁在，不是故障）→ nginx 确有 `/m/api/` location 反代到 3082 → 容器内直连 3082 答 `auth-required`。全绿就别重启 web、别改 nginx：问题在 App 本地（缓存的口令、长连接状态显示卡住、旧 token）。

- 让用户**彻底杀掉 App 进程重开**，仍卡就重填地址与口令（口令从 `auth-token` 读，私聊单独发）。重开后看 `session-activity.json` 时间戳有没有新写入。
- 顺手查一条：`/m/api/` 上若被加过 `auth_basic`（如 `.pda_htpasswd` 之类），App 不发 Basic Auth 头，会一直"连接中…"——见上面"nginx 别加 auth_basic"那条。判据是那个 location 的**实际生效配置**（`nginx -T` / 完整 conf），不是 htpasswd 文件的 mtime：据文件时间推断"口令轮换导致 App 失效"是被 `auth-token` 未变推翻过的错路。

## 链路通但功能废：测试通过却开不了会话
- **「测试通过」≠能用，连不上分两类**：App 面板「测试通过」、上次错误「无」、diagnostics `mobileOnline=1`、bootstrap 200，只证明链路通；若 `POST /m/api/sessions` 返 400 `gateway/service-unavailable: session/modelCatalog: active Service "sessionController" is unavailable`，是功能废。此时查 `/UkkchWUvsBMb/api/diagnostics`：`services.workspaceRegistry`、`checks.workspaces`、`checks.hostCapabilities['workspaceRegistry.stateWrite']` 任一为 false/missing，notes 里出现 `workspaceRegistry.stateWrite=missing`，即 workspaceRegistry 没激活、sessionController pending 的连锁。别反复重启网络层，问题在宿主能力。
- **workspaceRegistry 被 root 属主 session 目录卡死**：sessions 根 `<本机凭据文件>/sessions/--opt-data--/` 正常全是 hermes:hermes；若混入 root:root 的 `session-*` 子目录（某处以 root 跑 dsh 留下），web 以 hermes 跑，扫到即 `EACCES scandir`，workspaceRegistry 起不来 → 建会话全 400。修法：先记录原属主备用，再从**宿主机路径**（容器内 `/opt/data` 是宿主机 `/opt/hermes-agent/data` 的 bind mount，容器内 hermes 用户改不动 root 目录）对那几个目录 `chown -R hermes:hermes`，重启 web，验证 diagnostics 三项变 True/True/ok 且 POST sessions 拿到 sessionId。只改属主、数据不动、可逆。
- **重启 web 别用 `pkill -f 'dsh web --port 3080'`**：命令行里含同样字符串，pkill 会匹配到执行它的 bash 自己，把当前 shell SIGTERM，后续命令（含拉起）全部中断，web 没起来公网直接 502。用 `pkill -f '^node <本机凭据文件>/bin/dsh web --port 3080'`，或先 `pgrep` 取 PID 再 `kill`；杀完确认进程没了，立刻用改好的启动脚本拉起并轮询 bootstrap 到 200。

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

## 维护
- 后台 `dsh web` 可能留多个进程 / 迟到日志（输出旧地址 3080/3081/3082）；只要公网入口 200 + 大肥鱼能回话就是好的，别反复重启。
