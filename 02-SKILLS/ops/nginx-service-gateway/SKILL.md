---
name: nginx-service-gateway
category: ops
description: "单入口反代多个自建服务"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [nginx, reverse-proxy, portal, self-hosted, path-prefix]
    related_skills: [rootless-service-ops, project-runtime-verification]
---

# 一个入口收编多个自建服务（nginx 反代 + 门户页）

## When to Use

- 「把所有项目聚合在一起，做个统一入口」
- 多个服务各占一个端口，用户记不住；云安全组放不放行这些端口也无法确认
- 「给我个公网地址，服务却只绑回环」「新端口外部怎么都打不开」——对照实验判因与隧道绕过见 `references/public-entry-via-tunnel.md`
- 要把 `/xxx/` 路径指到某个上游，且交付的链接必须「点开就能看」
- 用户要求「密码口令全关闭，前端放一个解锁」
- 「买台境外服务器挂域名」「这个需要备案吗」「两台机器之间怎么同步」——分工与备案判据见 `references/cross-border-hosting.md`
- 「把这个网页改成中文 / 改页面文案」但上游是只读镜像、不愿改打包产物 —— 先查自带 i18n，再用 nginx `sub_filter` 注入，见 `references/html-inject-localization.md`
- 「要不要买域名」「免费证书行不行」「自己用需要 HTTPS 吗」——取舍与签发路径见 `references/self-host-entry-tls.md`
- 「给我一个证书有效的 HTTPS 入口 / 管理接口地址」（对方要拿它走代理握手、配授权）——本机现成入口地图与外部视角验证法见 `references/self-host-entry-tls.md` 末节

## 铁律

1. **每张卡片背后必须有一次真实探活**：状态码 + `<title>` + 字节数。索引文件、nginx 配置里写着、进程在跑，三样都不算证据。
2. **门户页是单个静态 HTML 文件**，不引 CDN、不依赖构建产物——它自己挂了，所有入口一起挂。
3. **一处生成、多处同源**：主入口与备用端口各放一份同一版本文件，避免「备用地址是旧版」这种最难查的错。
4. **改 nginx 只走脚本**：`cp deploy.conf deploy.conf.bak-$(date +%s)` → 写 py 落盘 → scp → `sudo python3` → `nginx -t` → `systemctl reload nginx`。不用 sed 改配置（转义地狱），不把多行 heredoc 内联进 ssh 命令（引号层层嵌套必错）。
5. **`nginx -t` 通过只证明语法，不证明你改到了那台机器在用的文件。** 生效判据永远是 curl 出来的状态码：改前先记下目标 location 的 `noauth` 码，改后必须从 200 变 401（或反之），对密码本再验 200。`reload` 成功、终端无回显、`nginx -t` 绿灯，三样能同时发生在「你改了个没被 include 的文件」上。
6. **从线上原件改，不复用任何历史/临时副本。** 备份是给回滚用的，不是给编辑用的：`scp` 取回当前 conf 改完再传回，全程只碰这一份。把 `/tmp` 里的同名旧件或某个 `.bak` 装回线上，会静默冲掉后来新增的 location（表现是别的入口变 404，而你以为只动了这一处）。装之前 `diff` 一次，装之后逐个 location 回归。
7. **前端解锁不是安全边界**。交付时用一句话说明：任何知道 URL 的人都能操作。用户可能就想要这个效果，但他必须知道代价。

## 步骤

### 1 盘点现状

```bash
sudo ss -ltnp | grep -E ':(80|443|[0-9]{4}) '
sudo grep -nE '^server|listen |location ' /etc/nginx/conf.d/*.conf
```

带 `-n` 行号，一眼看出每个 location 属于哪个 server 块。**顺便记下哪个 server 块同时 listen 了多个端口**——那个多出来的端口就是后面验证时容器可达的入口。

### 2 探活候选（在服务器本机跑）

```bash
for u in http://127.0.0.1/ http://127.0.0.1:8083/ ...; do
  printf '%-34s ' "$u"
  curl -s -o /tmp/p.html -w '%{http_code} %{size_download}B ' -m 10 "$u"
  grep -oE '<title>[^<]*' /tmp/p.html | head -1
  echo
done
```

容器里跑的结果可能被本地代理污染（见坑），先以本机为准。

### 3 首页：一个动作，不是一张目录

首页的价值由「打开后 30 秒内能不能开始干一件事」决定，不由卡片数量决定。用户对成品目录页的原话是「跟屎一样，真没有什么能用的页面」——他否的不是配色，是**目录**这种形态：九个入口 + 一行描述 + 端口号，看完还得自己想该干什么。

- 首页就是那件事本身（今天要拍的那条 / 正在跑的活 / 等你拍板的一条），不是入口列表。入口列表最多降级成二级页，且只列**真在用的**。
- 空壳入口直接删：几百字节的 autoindex、没人看的监控页、302 跳控制台。它们让首页显得「什么都有」，实际什么都不能做。删之前用状态码 + `<title>` + 字节数确认它真的空（见铁律 1）。
- 卡片状态只写验证过的；没接入的数据写「未接」/「未验证」，**绝不填占位数字**——看板里编一个数字，整页可信度就没了。
- 分组按用户心智（应用 / 情报 / 工作台与存储 / 项目），不按端口号排。
- 手机竖屏是第一现场：单列、大字号、拇指够得着。桌面三栏的成品在手机上是负分。
- 短路径别名（`/p`）留着，方便手机输入。

### 4 加前缀反代

```nginx
location /research/ {
    proxy_pass http://127.0.0.1:8787/;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Prefix /research;
    proxy_read_timeout 300s;
}
```

- **前缀先查占用再取，别凭直觉挑短名。** `grep -n 'location' /etc/nginx/conf.d/deploy.conf` 把已用前缀列出来再选；这台机器上 `/up/`（素材上传）、`/api/`（后台接口）、`/cap/`、`/monitor/` 这类通用短路径几乎都已被占过。撞了不是 404 就是默默抢走别人的路由，而 `nginx -t` 照样绿。新服务起一个具体名（要放抓包上传就用 `/capup/` 而不是 `/up/`），并在交付的链接里写这个全新前缀。
- `proxy_pass` **末尾必须带 `/`**，否则前缀不会被剥掉，上游收到 `/research/xxx` 直接 404
- `X-Forwarded-Prefix` 只对认这个头的框架有效；纯前端 SPA 完全不看它，仍会按绝对路径发请求（下一步会坏）
- 流式 / 长任务接口给 300–600s，并 `proxy_buffering off`

### 5 补绝对路径资源

前缀反代十次有八次坏在这一步，且**状态码是 200**，不打开浏览器看不出来。见「坑」第一节。

### 6 验证（顺序不能换）

1. 服务器本机 `curl 127.0.0.1/<path>` 取状态码
2. 用**同一 server 块的另一个 listen 端口**做浏览器渲染验证
3. 看页面内容：标题、条目数、有没有红色报错条——不是看状态码
4. 全量逐条打印，一条一行：`/ /portal.html /p /wb/ /media/ /up/ /out/ /research/ /monitor/ /api/status`

### 7 交付

第一句给可点链接（主地址 + 备用端口地址），第二句说里面有什么，然后一句风险说明。过程不进正文。

**链接一律给完整子路径，并说明裸 IP 是谁的地盘。** 一台机器上 `location /` 早就被最早的站点占了（音频站、门户、某次实验），根路径不再是「总入口」。用户拿裸 IP 打不开预期页面时不是故障：告诉他「根路径挂的是 X，你要的在 `/fw/`、`/keys/`」并直接把三个常用路径列成可点链接，比解释 nginx 结构有用。他若要「输 IP 就出一屏入口」，再提一次「可以在 `/` 做入口页，不影响现有站点」，等他点头再动根路径。

## 状态页 / 看板：脚本生成，零模型

「实时任务可视化」不等于装 Grafana。两条硬约束先立住：**他能看懂**、**不烧算力**。

- 数据层：一个 python 脚本读本地状态（`executions.db`、`usage_audit.jsonl`、系统负载），写一份静态 json 或直接生成静态 HTML；页面自己定时重取。全链路 0 次模型调用——脚本型任务零 token，agent 型任务才烧钱。
- 文案层用人话：`executions` → 「今天执行 N 次」，`error` → 「N 件要你看」，`token` → 「今天模型花费 ¥N」，`running` → 「正在跑的 N 件」。屏幕上不出现 pid、cron 表达式、token、SSE 这些词。
- 每个数字后面必须跟一句结论（「全部成功」「现在很闲」「没有调用模型」）。只有数字没有结论，等于没给。
- 真数据先行：先查库拿到今天的真实条数，页面上每个数字都要能追回一条 SQL；拿不到就写「未接」。
- 先出 1–2 张静态稿（手写单文件 HTML，按手机 390×844 截图）让用户挑，**定完再写功能**。他要的是「方案发给我定完再动手」。
- 挑现成开源项目看四项：stars、`pushed_at`（超过半年没推就要按兼容风险计）、open issues 里有没有未修的安全问题、**手机端能不能看**。「13 个页面 + 桌面三栏」在手机上是减分项，不如一屏。

数据源、字段、生成器骨架、人话词表见 `references/status-page-recipe.md`。

## 权限：用户说「你自己弄」时，不要甩命令给他复制

这台机器上的 nginx 在宿主机、agent 在容器里，默认够不着。此时**先自己找通道**，顺序固定：

1. 现有密钥：`ls -l $HERMES_HOME/.ssh/`，逐个 `ssh -i <key> -o BatchMode=yes root@<host> true` 试，成功后后续全走它。
2. 现有口令：工作台登记过的密码文件（600），配 `SSH_ASKPASS` + `setsid -w ssh` 试。
3. 都不行才找用户，而且**一次只要一样：一条把公钥追加进 `authorized_keys` 的命令**，之后永久免密。

绝不把「改 conf → nginx -t → reload」拆成三条让用户逐条粘贴：他粘两遍都没生效，损失的是他的时间和信任。给命令必须自带验证输出和预期回显。

`scp` 目标用 `/root/` 不用 `/tmp/`：`/tmp` 里的同名异物会让 `scp` 报 `dest open ... Permission denied`，看着像网络或权限问题。远端执行长脚本一律落盘再执行（`scp` 过去 → `ssh 'python3 /root/x.py'`），多行 python 内联进 ssh 双引号里，转义必错。

## 免密导航（用户独占、不分享链接时）

用户说「链接不分享给任何人、就自己用、看到登录框就烦」时，默认**全免密**：不设 Basic Auth、不加前端 gate、导航页里不写任何账号口令。这是他个人的稳定偏好，别按「自用就认了 IP + 口令」那套默认给他加框；把公网可达的风险**一次说清**即可，他已知情接受，不要反复拿安全劝他加密码（见铁律 7）。

- 导航页做成单个静态 HTML，深色卡片、手机竖屏单列、零毛玻璃（blur 拖内存，是用户稳定偏好，用实色 + 实边框）；每张卡片背后先 curl 探活（铁律 1），打不开的标注状态但不删。
- 从原门户页改样式时，**删掉整套 JS 锁**：遮罩层、`body` 的 `locked` class、`var KEY`、`localStorage` 记忆、相关 CSS/script 全部移除，`body` 不带 `class=locked`。desc 只写功能，url 只写路径或端口，绝不写凭据。
- 若导航页占用了原首页路径，把原首页（如收音机 PWA）挪到它自己的端口，卡片指向该端口，别让功能丢失。
- 去 nginx 鉴权：注释掉目标 location 的 `auth_basic` 与 `auth_basic_user_file` 两行，`.htpasswd` 文件留在磁盘不动（只是不再引用），备份配置 → `nginx -t` → `reload`。验收看两条：该路径 200 **且响应头无 `WWW-Authenticate`**。
- 改完仍 401 的是应用自己的凭据（WebDAV 的 rclone、控制台登录页），不是网页口令，保留并在交付时点名——判据见「删了 auth_basic 仍有 401」那条坑。
- 验收别只信派出去那条线的自述或报告，自己 curl 一遍首页敏感词计数与关键入口状态码（见 `delegated-work-supervision` 铁律三）。

## 前端「连线解锁」（用户点名要的形态）

后端一律不设口令；页面加载时若无本地标记，就在 `body` 上挂 `locked` class 显示遮罩；口令校验在前端做，成功后写 `localStorage`，刷新不再问。

验收要真验：清掉 `localStorage` 键后 reload，`document.body.classList.contains('locked')` 必须为 `true`；输对口令后必须为 `false`。

## 上游只绑 `127.0.0.1`：宿主机 nginx 够不着

表现：容器内 `curl 127.0.0.1:<port>` 200，宿主机 `curl 127.0.0.1:<port>` 和 `curl <容器IP>:<port>` 都是 `000`。不是端口没发布，是上游只 accept loopback；`docker port` 只列出别的端口，很容易被误读成「没映射」而跑去改 compose。

三条路按代价排序：

1. 改上游 bind 到 `0.0.0.0`——要重启那个服务；若它是 Hermes 自己的 API/dashboard，重启会掐掉当前回合（见 `hermes-runtime-diagnostics` 步骤 7）。
2. 宿主机直连容器 IP——只在上游真绑 `0.0.0.0` 时可行，loopback-only 一律不通。
3. **容器内起一条 TCP relay：`0.0.0.0:<旁路端口>` → `127.0.0.1:<真端口>`**，宿主机 nginx 反代到 `<容器IP>:<旁路端口>`。不动上游、不重启、可回滚——默认选这条。

relay 直接拷 `templates/tcp-relay.py`（asyncio 双工，改两行端口常量）。跑起来先验证 relay 自己：容器内 `curl 127.0.0.1:<旁路>`、宿主机 `curl <容器IP>:<旁路>`，返回 200 或 401 都算通（401 说明上游答了话）。

relay 是普通进程，不挂在 s6 下，网关一重启就没了。配 `templates/relay-guard.sh` 当看门狗（`/dev/tcp` 探活 → 不在就 `setsid nohup` 拉起 → 正常时静默），注册成 `no_agent` cron 每 5 分钟跑一次：脚本型任务零 token，比 agent 型稳。**cron 的 `script` 只收相对 `/opt/data/scripts/` 的文件名**，传绝对路径会被拒。

## 把本机模型服务接成 OpenAI 兼容 API（手机 App 要填的 baseURL + Key）

用户发来手机 App 的「语音/转写」设置页截图（选项「其他云端服务 / OpenAI 兼容」，要填接口地址、API Key、模型，默认提示里写着 SiliconFlow），问「这块怎么填？把 Key 给我」。

**先按用户点名的 provider 办。** 他问「火山的 Key」就先把那把 key 明文给他，再补一句该家能不能直连这种 OpenAI 兼容口（火山方舟无 `/v1/audio/transcriptions`，豆包语音是 `X-Api-Key` 自家协议，都填不了这个页面）；别不声不响拿自建方案顶掉他要的东西，他会直接回「我不要硅基流动的，把火山的给我」。只有他点头用自建口、或要填的就是这个兼容口时，才上下面这套：第三方那把可能早过期（发之前先验活，见 `rootless-service-ops`），而这台容器里本来就常驻着一个 SenseVoiceSmall 转写服务（`/opt/data/scripts/stt_server.py`，`127.0.0.1:8098`，`/opt/data/tools/funasr-venv` 跑），外面包一层 OpenAI 兼容口就完事，零成本、不依赖外网。

1. **网关脚本** `/opt/data/scripts/asr_openai_gateway.py` 绑 `0.0.0.0:8099`（宿主机 nginx 要走容器 IP `172.17.0.2`，绑回环就够不着）。`POST /v1/audio/transcriptions` 收 multipart 的 `file` 字段，`ffmpeg` 转 16k 单声道 wav，转发给 8098，回 `{"text": "..."}`；Bearer 鉴权，key 存 `<本机凭据文件>`（600）。**模型名一律忽略**——App 里填 `FunAudioLLM/SenseVoiceSmall` 或 `whisper-1` 都通，不用为了换名改代码。
2. **Python 3.14 没有 `cgi` 模块**（`email` 也不适合 multipart 流），手写分割：`body.split(b"--" + boundary)`，每段切 `\r\n\r\n`，取 `name="file"` 那段。无 Bearer 返回 401 `invalid api key`。
3. **宿主机 nginx** 在 80 的 default_server 块里加 `location /asr/ { proxy_pass http://172.17.0.2:8099/; client_max_body_size 30m; proxy_read_timeout 300s; }`（`/asr/` 尾斜杠剥前缀，容器 IP 用 `docker ps` 那台，端口用网关的）。
4. **看守**：容器里没有 crontab、s6 只认镜像自带服务，所以挂宿主机 root crontab 每 5 分钟 `docker exec <容器名> bash /opt/data/scripts/asr_guard.sh`（8098、8099 谁不在拉谁，`/dev/tcp` 探活）。
5. **验收三件**：公网 `curl http://<IP>/asr/health` 200；带 Bearer 的 multipart 请求回 200 且是中文正文；不带 Bearer 401。缺一样都不算配好。

**坑：443 已被 `c152-wss.conf`（`server_name <服务器IP>`，自签证书）占着。** 再写一个同 IP 的 443 server 块会冲突并把对讲机 WSS 路由抢走，`nginx -t` 反而只给个 warning。**不要动 443 那块。**

**坑：App 会拦明文 http。** 手机端提示「服务地址非HTTPS，为防泄露不会发送Key」，80 的 `/asr/` 用不了。别去试 9443/8443/8080 这类旁端口（云安全组只放 80/443/8081，外网连不上），也别想给未备案域名签 HTTP-01 证书（会被接入商 reset）。可行路是 Tailscale Funnel 挂一个 `/asr` 路径（合法 https、不用买域名）：宿主机加 `listen 127.0.0.1:18099` 反代块 → `sudo tailscale funnel --bg --set-path=/asr http://127.0.0.1:18099` → 摘掉 443 上别的旧 handler。步骤与坑见 `tailscale-tailnet-ops` 和 `references/openai-compatible-local-gateway.md`。交付时直接把 https 地址给出去。

完整配方（网关脚本要点、multipart 解析、guard 脚本、nginx 块、实测命令）见 `references/openai-compatible-local-gateway.md`。

### 密钥留在服务端，由 nginx 注入（接口路径不能挂 auth_basic）

前端页面不带任何 key，反代时注入。**接口 location 上一律不写 `auth_basic`，改成一段不可猜的随机路径段**：

```nginx
location /chat/api-<随机串>/ {
    # 故意不写 auth_basic：见下面 iOS 那条坑
    proxy_pass http://<容器IP>:8643/v1/chat/completions;
    proxy_set_header Authorization "Bearer <key>";
    proxy_set_header Content-Type "application/json";
    proxy_http_version 1.1;
    proxy_read_timeout 900s;
    proxy_buffering off;
}
```

页面里的 `fetch('/chat/api-<随机串>/')` 与 HTML 同源，无 CORS、无 key 泄露；HTML 自己仍挂口令，所以随机路径只服务「已经登录过的人」。随机串用 `secrets.token_urlsafe(18)` 生成，存 `600` 权限文件（如 `<本机凭据文件>`），构建页面时写进 HTML。`proxy_read_timeout` 给 900s——agent 真干活的一轮远超 60s 默认值，不改就是用户看到 504。

**路由自检**：`GET` 该路径应返回 `405 Method Not Allowed`（说明打到了上游而不是 nginx 的 401 页），`POST` 才该 200。看到 401 就是 `auth_basic` 还留在接口块上。

静态页与 API 前缀共存：`location = /chat { return 301 /chat/; }` + `location /chat/ { alias /srv/www/chat/; index index.html; }`。`alias` 不要配 `try_files`（会按 URI 拼出错误路径），单页直接 `index index.html`。

**手机侧验收**：PWA 头（`apple-mobile-web-app-capable`、`theme-color`）+ 真发一条消息看气泡里出正文。拿 `file://` 打开本地副本测 JS 一定报 `Failed to fetch`（跨源），那只证明 CORS 生效、不证明页面坏；要测逻辑就把 API 地址临时改成本机 relay 并带上 Authorization 头。

### 坑：iOS Safari 在 Basic 认证页面里发 fetch 必报 `The string did not match the expected pattern`

页面本身口令登录正常，一点「发送」就出这个错——不是口令错，也不是 JS 语法错，是 WebKit 对「已经过 auth 的文档里再发受 auth 保护的同源子请求」的老问题。同一路径用 `curl -u` 在服务器侧永远 200，所以光看服务端会误判成「用户输错密码」，白耗一整轮。

处理：把接口拆到**不带 auth_basic** 的随机路径（上一节），页面的口令只管 HTML。改完让用户**关掉整个标签页重开**——旧页面里存着旧 JS，下拉刷新不一定换得掉；新版本把失败分支写成「显示状态码 + 服务器原文」，下一次报错就能直接定位。

同类的「HTML 渲染正常但 fetch 全挂」还有一因：用 `http://user:pass@host` 这种 URL 内嵌凭据打开页面，浏览器会拒绝从含凭据的 URL 构造 `fetch`，页面显示「服务未连接」，服务端 `curl -u` 却一直 200。先让浏览器缓存认证、再切到干净 URL 操作，不要在 JS 或 nginx 上找错。判据：换无内嵌凭据的地址后 fetch 立刻恢复。

附带一条排障口径：用户说「口令肯定对，就是进不去」时，先分清是三种哪一种——①弹框反复弹（浏览器记住了错口令，用无痕窗口隔离）②直接 401 白页（口令/用户名真错，注意 iOS 句首自动大写）③页面开了但发送报错（就是上面这条）。三种原因的修法完全不同，不要一律重发口令。

## 公网侧新端口打不开：先对照实验，再上隧道

新端口 ufw/iptables 都放行、规则也落地，外部仍 `000`，而同机老端口 200——是云安全组在控制台层挡着，iptables 管不到，别再改 nginx 和防火墙。用同一公网 IP 把老端口和新端口一起 curl 做对照，分开「配置错」与「安全组挡」，再决定动不动配置。

绕过用 cloudflared quick tunnel 指向本地 nginx 端口：Basic Auth、根路径反代、密钥注入全留在 nginx，隧道只转字节。另起独立 server 块 + 独立端口做根路径反代，不要挂到已有站点路径下。

- 上游 SPA 若把 `/assets/`、`/api/` 写死成绝对路径，且这两个前缀已被别的服务占用，就不能用子路径前缀反代（补 `location` 会抢别人的路由）——改用独立端口 + 根路径 proxy，从根上绕开绝对路径问题。
- Quick Tunnel 域名是随机子域、服务重建会换，交付时明说不是固定地址；要固定得用 named tunnel + 自定义域名或去控制台放行端口。
- 完整做法（对照实验命令、systemd 单元、逐段验收、浏览器内嵌凭据与 htpasswd 权限两个坑）见 `references/public-entry-via-tunnel.md`。

## 「钥匙页」：把散落的密钥汇总成一页

用户说「所有密钥 API 都汇总到同一个页面」时，做**一个受口令保护的静态页**，不是聊天里发一串 key：

- **渲染时从原文件现读**（`.env`、`<本机凭据文件>`、token.json），生成脚本本身体内不留明文；页面不进 git、`<meta name=robots noindex>`。
- **复用已有的 htpasswd 与入口口令**，不为新前缀另建账号（见下面「口令文件里的用户名」那条坑）。
- **条目要写三样：值、用途（哪个服务/哪个网址）、来源路径**；缺值的卡片显式标红。渲染后必须统计「读不到」的条数，**为 0 才算完成**（常见原因就是目录名拼错，如 `bdpan` 与 `baidupan` 差一个字母）。
- **验证只看两个码**：无口令 401、口令 200，再数一下卡片数量对得上。
- **每天静默重刷**：cron `no_agent` + `deliver: local`，成功后不在聊天里出一行字。
- **不给它做导出。** 用户说「直接发个 PDF」时，“钥匙页”是唯一不能照办的那一份：PDF 能转发、能落进下载目录、能被搜索索引，等于把全部凭据做成一个可发出去的文件。要带走就让他用浏览器打开一次并让浏览器记住口令，同时把这句话说出来，而不是默默不干。
- **交付时把话说全**：这一页等于全部钥匙，别截图外发；并给「手机丢了先改哪四类」的清单。顺带把“只在本机有一份、丢了就全废”的密钥（如备份加密口令）当场标出来，让他存进手机。
- **用户要明文时就在聊天里直接发，别让他自己去文件里翻。** 他在手机上，没有 shell；发完补一句“这个别转发”，比藏着不发有用。与之相对的是**可转发的东西一律不带明文**：PDF、手册、进 git 的 MD、看板导出全部只写口令文件路径。判据是“能不能被带走”，不是“是否敏感”。
- **整机总览（入口 / 端口 / 备份位置 / 灾后重建，不只钥匙）** 见 `server-disaster-recovery` 技能；总册本身也是每天现查重生成的卡片页。

完整配方（条目分组、遮罩开关、部署与验收命令）见 `references/secret-inventory-page.md`。

## 口令轮换：用户说「以后所有密码都用这一个」时

一句「统一口令」在这台机器上至少牵动五种不同机制，逐个改完再验，漏一处就是改了一半：

- **nginx basic auth**：`grep -rn auth_basic /etc/nginx/conf.d/` 定位 location，再 `cut -d: -f1 <htpasswd>` 看这份文件里到底有哪几个账号（同一前缀下常有 `wb` + `shen` 两个，只改一个等于没改）。
- **WebDAV**：口令不在 nginx，在 `rclone serve webdav` 的 `EnvironmentFile` 里（`RCLONE_USER` / `RCLONE_PASS`），改完必须 `systemctl restart`。
- **容器化面板**（Hermes dashboard 这类）：口令在 compose 的 `env_file` 里，**改文件不会改运行中的进程**，要重建容器才生效。
- **宿主机账号**：`printf 'root:%s\n' "$PW" | chpasswd`，改完立刻 `ssh -o BatchMode=yes` 验密钥登录仍然通。
- **文档层**：`/keys/` 汇总页是渲染时现读文件的，轮换后必须重刷一次，否则那一页在说谎。

动作与坑：

- `htpasswd -i -m <file> <user>` 从 stdin 读口令，不出现在 `ps` 与 shell history；但它会重写文件，**先 `stat -c '%a %U:%G'` 记下属主权限，改完还原**，否则 `640 root:www-data` 会变成 600。
- 每份配置先 `cp -a x x.bak-<时间戳>`：回滚只要一条 `cp`。
- 验证按端点列矩阵，不要拿一个口令验全站：对应用户 + 新口令 → 200，错口令 → 401。WebDAV 要用 `RCLONE_USER`（常是 `obsidian`）而不是 nginx 的用户名，且**必须 `PROPFIND` 出 207 才算通**——`GET /dav/` 返回 200 不代表 Obsidian 能同步。
- **没重启就别说「已改」**：容器 env 类口令写完文件后，拿旧进程试一次登录接口（如 `POST /auth/password-login`），新口令仍 401 就说明还没生效，回复里只能写「已写进配置，重启后生效」。
- 交付时必须点名**用户设备上会坏的几处**：Obsidian 同步设置里的口令、浏览器记住的 Basic Auth、PWA 缓存。服务器全绿而手机全红，在他体感里就是「你改坏了」。
- 新口令不写进任何进 git 的文档，只落 600 文件与钥匙页。

## 双机形态：真相源与只读展示端

要挂域名时只有两条路：国内机器 + ICP 备案，或境外机器 + 免备案。默认形态是**状态留国内、只读镜像放境外**，不是把整套服务搬出去。

- 状态面（agent 本体、微信网关、抖音/方舟链路、数据库）留在大陆这台，继续 IP 直连、不挂域名——境外 IP 登录微信个人号有封号风险，为省一次备案把账号链路搬出去是赔本。
- 展示面（静态站、只读快照、对外入口）放境外，坏了重装即可，不影响工作电脑。
- **境外机不反代回大陆**：大陆机房按 Host 头拦未备案域名，CF 回源也一样被挡。改 Host 绕过属于规避备案检测，不做。要免备案就得把内容真放境外。
- 同步只允许 境内 → 境外 单向 `rsync`，反向永不写；副本能回写，冲突就回来了。

备案机制、香港套餐档位对比、Cloudflare Access 做团队登录、单向 rsync 的加固参数，全在 `references/cross-border-hosting.md`。证书选择、备案前先签证书的 DNS 验证路径、当前机器上的探针命令，在 `references/self-host-entry-tls.md`。

## 自用入口：不买域名可以，但「不对外」要核实

用户说「我自己用／就家里人用，没必要买域名」时，**这件事到此为止**：域名 + 备案 + 证书只值得为「要对外分享、要好记地址、要 HTTPS」付钱。他既然认了 IP + 口令，就不要再把备案流程、证书选型摆一遍——那是把已关的决定重新打开。

但「不对外访问」是一句需要核实的话，不能顺着点头：

```bash
ss -lntp | grep -E ':80|:443'      # 0.0.0.0:80 = 全网可达，不是内网
```

`0.0.0.0:80` 说明扫到 IP 的人都能打开登录框，只是被 Basic Auth 挡在外面。交付时把这两句分开说清楚：「不买域名没问题」+「但这个站是公网可访问的，只是加了口令」。**把「加了密码」说成「没对外」，是替用户抹掉一个真实风险。**

真要让「只有家里人能用」落地，只给两条代价最低的路，别整方案：

1. **组网（Tailscale 一类）**：手机装个 App，走加密隧道直连，公网 80 可整段关掉，免费；顺带把明文口令问题一起解决。
2. **不收口也行**：口令设长 + 登录失败限速（fail2ban），并明说「扫站脚本拿到 401 通常就走了」——这是判断，不是保证。

两条都不做也要把风险说成一句话、不打折：「家用网络里被截的概率不高，不必为此特意改」。既不要拿安全逼他花钱，也不要假称已经安全。

## 反代页面改中文 / 注入小脚本（不改上游）

- **先查上游自带的 i18n。** 在静态目录 `assets/*.js` 里 grep `localStorage`、`locale`、`中文`：很多 SPA 已带多语言包（Hermes dashboard 用 `localStorage['hermes-locale']`，bundle 里已有 `zh` 简体中文），只要把默认值写成 `zh` 就全站中文，不要去重写文案。
- **可以用 nginx `sub_filter` 注入一段脚本**：`sub_filter '</head>' '<script src="/<前缀>/zh.js"></script></head>';`。sub_filter 默认只对 `text/html` 生效，**不要再写 `sub_filter_types text/html`**（重复 MIME 会告警）；上游若 gzip，必须加 `proxy_set_header Accept-Encoding "";` 否则匹配不到。
- 注入脚本放 **nginx worker 可读的目录**（`/var/www/xxx/` 755，文件 644）+ `location = /<前缀>/zh.js { alias ...; }` 直出。放 `/opt/...` 下 750 权限的目录会 403；而且 403 的 nginx 错误页也会被 sub_filter 注入脚本——看见注入不代表脚本取得到。
- 脚本职责按页型分：SPA 只需写 localStorage 默认语言 + 改标题；服务端渲染的登录页用 DOM 词典逐字替换（含 JS 事后写进 `.form-error` 的错误文案，要 MutationObserver）。
- 验收：带 Basic Auth 的 curl 看登录页与登录后的 index.html 都含 `zh.js`，再单独 curl 脚本本身 200。完整配方（Hermes dashboard 实例、回滚）见 `references/html-inject-localization.md`。

## 坑

### 坑：前缀反代下绝对路径资源命中根站点，返回 200 但页面白屏

SPA 打包后引用 `/assets/main-xxxx.js`、`/favico/favicon.ico`——**以 `/` 开头就是绝对路径，和它被反代到哪个前缀无关**。浏览器请求的是 `http://host/assets/main-xxxx.js`，命中根站点的 `try_files ... /index.html`，于是回到 **200 + 一段 HTML**，控制台报 `Unexpected token '<'`，页面空白。

判据：该资源的字节数等于根站首页字节数（约 1.6KB），而不是 JS 的几百 KB。

```nginx
location /assets/ { proxy_pass http://127.0.0.1:3000/assets/; proxy_set_header Host $http_host; }
location /favico/ { proxy_pass http://127.0.0.1:3000/favico/; proxy_set_header Host $http_host; }
```

**加之前先确认根站点不占这两个路径**：`grep -oE '(src|href)="[^"]{1,60}"' /srv/www/<root>/index.html`。全是 `./` 相对路径才安全；否则只能给上游独立域名，不能共用前缀。

### 坑：JS 里写死 `/api/...`

页面渲染出来了，顶部却挂着「服务状态读取失败: Unexpected token '<' is not valid JSON」。机制同上：`fetch('/api/status')` 打到根站点拿回 index.html。补一条 `location /api/` 指到上游。`/api/` 是全局前缀，加之前确认没有别的站点在用。

**若 `/api/`、`/assets/` 已经被别的服务占用**，补 `location` 会抢走别人的路由（且 `nginx -t` 照样绿），这条路直接堵死。此时别在前缀上纠缠：给上游一个独立端口、在根路径 `location / { proxy_pass ...; }` 反代，绝对路径请求就都落到自己头上，不用逐个改。判据是先看 `grep -n 'location' /etc/nginx/conf.d/*.conf` 里这两个前缀在不在。相关 JS 写死绝对路径的产物（SPA、PWA 的 `sw.js`/manifest）一律按这个思路处理，不要试图重写打包产物里的路径。

### 坑：删了 `auth_basic` 仍有 401，那是应用自己的

`grep -rn 'auth_basic\|auth_request\|htpasswd' /etc/nginx/` 已清空、reload 了，某条路径仍 401 → 401 来自上游应用（WebDAV、监控面板、admin 后台）。**不要想怎么绕过**：WebDAV 关掉凭据，Obsidian 就再也同步不了。判据：`curl -si 127.0.0.1/<path> | head -8` 看 `WWW-Authenticate` 的 realm 与该 location 是否指向业务端口。这类保留，交付时说明「这是业务凭据，不是网页口令」。

### 坑：curl 全 200 但用户手机仍弹登录框——浏览器缓存了旧 401 challenge

已从 conf 删掉 `auth_basic`、reload 过、服务器侧 `curl` 该路径 200，用户手机打开还是弹「登录 host」框。不是 nginx 没生效，也不是还有一层认证——是**浏览器把这个路径的 Basic Auth 凭据/challenge 缓存住了**，旧标签页或子资源仍带着它。让他清缓存/无痕验证成本很高，而且他常不在设备旁。

修法：加一条**全新的干净别名路径**指向同一目录，浏览器对这条路径没有缓存，直接进。用脚本幂等插入（见铁律 4、坑「补丁脚本不幂等」）：

```nginx
location = /s { return 301 /s/; }
location /s/ {
    alias /srv/www/chat/;   # 与原路径同一目录
    index index.html;
}
```

验证：新别名 `curl` 200 + 标题命中 + 页面关键文案命中；把新路径交付给用户、弃用旧路径。若页面内 JS 写死旧 API 路径，单独确认那条 API 也无需认证（本技能「密钥留在服务端」节的随机路径做法）。

### 坑：headless 浏览器打公网 IP 得到离线恐龙页（chrome-error://chromewebdata）

`new_tab`/`goto_url` 后 `location.href` 是 `chrome-error://chromewebdata/`、标题是个 emoji、`document.body` 空——是这个浏览器会话解析不到公网 IP，不是页面坏。别在激活标签、换 session 上反复试，也别据此改前端。

可信验收走 curl 三件套：① `curl -s -o /dev/null -w '%{http_code}'` 看状态码；② `curl -s <url> | grep -c '<关键文案>'` 看内容；③ 把内联 `<script>` 抽出来 `node --check` 看语法。三样都过就等于渲染可用，不必拿到截图。这正好补上「铁律 1：真实探活」在浏览器不可用时的取证路径。

### 坑：容器内打宿主机公网 IP 的探测结果不可信

容器有 TUN / 透明代理时，`curl http://<公网IP>:80/...` 可能被本地吃掉并返回**别处**的响应：`501 Unsupported method` 却带 `Server: nginx`、`Content-Type` 是 Python 风格、或者干脆全套 401；同一条路径换成**同一 server 块监听的另一个端口**就 200。

别拿这种结果去改配置——会改坏本来是对的配置。可信判据只有两条：**服务器本机 `curl 127.0.0.1`**，和**同一 server 块另一个端口的浏览器渲染**。怀疑命中本地映射时看 `%{time_total}`：几毫秒就到了远端，说明没走真网络。

同一条吞掉公网 IP 的链路也会污染**浏览器**：`goto_url("http://<公网IP>/portal.html")` 可能拿到一个空白页（标题只有一个 emoji、`document.querySelectorAll('.card').length === 0`），看着像门户页坏了。别就此改前端：`curl -s http://<公网IP>/<path> -o /tmp/p.html` 落盘，再用 `file:///tmp/p.html` 打开截图、用 `js()` 取 DOM 验证。落盘那份是服务器真实响应，浏览器直连那份是代理产物。

### 坑：从本机/容器打自己的公网 IP 超时，不等于端口没放行

云主机一般不做 hairpin NAT：宿主机自己 `curl https://<公网IP>:<端口>/` 和容器里同样请求都会 `Connection timed out`，即使该端口对外是通的。反向也不成立：`curl --resolve <IP>:<端口>:127.0.0.1 https://<IP>:<端口>/` 拿 200 只证明本机 listener 在、证书能验，不证明公网可达。两边都测过再下结论，判据是**第三方网络**打一次：

```bash
ssh -o ConnectTimeout=8 <外部主机> "curl -sS -m 10 -o /dev/null -D - https://<IP>:<端口>/<路径> 2>&1 | head -6"
```

同机顺带扫一遍候选端口（`curl -s -m 4 -o /dev/null -w '%{http_code}' http://<IP>:<端口>/`），把「证书不对」「外部不通」「通了」三类分开。外部通而本机超时 = 正常现象，别去改防火墙或 nginx。

### 坑：拿根路径 404 判定「后端没起」

`curl http://host/voice` 返回 404 就断定服务挂了，然后去重启一个本来活着的进程。两层误判叠在一起：

1. **前缀 location 只代理特定路径**（`proxy_pass http://127.0.0.1:8099/voice/`），`/voice` 根本身就可能没有被代理或上游本来 404。判活要打它自己的 health 端点（`/voice/health`），或直接打上游端口。
2. **`ss -ltnp | grep -E ':(80|8081|8082|8083) '` 是端口白名单，会把 8099 这类「你没想到的端口」一起过滤掉**，于是 `ss` 输出空、看起来确实没监听。改 `ss -ltnp | grep <已知端口>` 之前先 `ss -ltnp` 全量看一眼，或直接 `grep -F ':<端口>'`。

顺序固定：读 location 的 `proxy_pass` 拿到端口与路径 → `ss -ltnp` 全量确认监听 → `curl 127.0.0.1:<端口><路径>` 拿真实响应 → 再从公网 curl 一次。

### 坑：接收脚本放在被 `alias` 出来的目录里，等于把源码挂到网上

`/srv/cap/` 既是上传落盘目录、又 `alias` 给了 `location /cap/`，把 `server.py` 也丢进去，那么带口令访问 `/cap/server.py` 就能把源码拉下来（里面有目录结构、鉴权逻辑、后续接口）。**代码与数据分两个目录**：`/srv/capapp/server.py` 跑服务、`/srv/cap/` 只存用户数据，unit 的 `ExecStart` 指前者、nginx 只 alias 后者。改之前先 `curl` 一下服务脚本自己的文件名，确认能 404。

上传类服务固定两条 location，不要合并：`/capup/` 收原始字节（POST，**不挂 auth**——设备端上传不会带口令，只限 `client_max_body_size`）、`/cap/` 浏览与下载（GET，**必须挂 `auth_basic`**）。这两条的鉴权差异要在交付时用一句话说明：任何人知道 `/capup/` 都能往里灌文件。

### 坑：自建后端靠 nohup 拉起，重启即失效

反代指向的 python 服务若是当年 `nohup python3 app.py &` 起的，宿主机一重启就静默 502，而 nginx 配置看起来完美。落成 systemd 单元才是交付完成（`Restart=always` + `RestartSec=3` + `systemctl enable --now`），写完用 `systemctl show <unit> -p NRestarts -p ExecMainPID` 确认接管的是**你起的那个 PID**、重启次数为 0；再 `curl` 一次 health。若单元文件早已存在，`enable --now` 不会重启已在跑的进程，别以为改了 `ExecStart` 就生效了——要重启才能验证。

批量探活用 `printf '%-30s '` 每行一条，或写进文件再读。挤成一行的结果事后无法判哪条是 404，等于白测。

### 坑：`systemctl reload nginx` 返回成功，新 location 却没生效

新加一块带 `auth_basic` 的 location，`nginx -t` 绿、reload 无报错，curl 仍然是 200。用合并配置取证：`nginx -T 2>/dev/null | grep -c 'location /fw/'`——如果是 0，说明跑着的 master 还是旧配置。修法：`systemctl daemon-reload && systemctl reload nginx`（或直接 `nginx -s reload`），再 `nginx -T` 确认那块真在里面，最后才 curl。

还有一种：根站点是 `root /srv/www;`，你刚解包出来的 `/srv/www/<新目录>/` 会被老配置直接当静态文件吐回 200（无口令）——看起来像 auth 没生效，实际是“新目录一落地就被服务了”。两者靠 `nginx -T` 一眼分开：配置里有那块 → 服务端问题；没有 → reload 问题。

`reload` 后立刻在同一条命令里打新 location，可能拿到 nginx 自带的 `405 Not Allowed` 静态 HTML——旧 worker 没退完，请求还按旧配置落到了静态 handler。隔 1–2 秒重发一次再判定；上游返回的 JSON（200/403/404）才是新块确实生效的证据。

### 坑：nginx 补丁脚本不幂等

守卫 `if "location /api/" not in s:` + `assert s.count(anchor) == 1`。少了守卫重跑会插重复块；锚点漂移会把块插进**错误的 server 块**（插进 8083 那份），表现是「改了、reload 也成功，但 80 上一点反应都没有」。

### 坑：`sites-enabled/` 是空的，sed 打在没被 include 的文件上不报错

`sed -i` 对不存在的文件会报错，但对**存在却没被 include** 的文件（或某份早已废弃的 `default`）一句不吭，`nginx -t` 照样绿、`reload` 照样成功，于是「改完了」这个结论完全站不住。定位真实来源只认三条：

```bash
nginx -T 2>/dev/null | grep -n 'server_name\|listen \|location '   # 合并后的生效配置（带来源注释）
grep -rn 'location .*/<前缀>/' /etc/nginx/                          # 谁定义了这个前缀
grep -n 'include' /etc/nginx/nginx.conf                            # 到底 include 了哪些目录
```

先跑完三条再动手；`nginx -T` 里那段 location 上方的注释就写着它来自哪个文件。

### 坑：口令加上了却仍返回 200——备份文件名的语义就是变更时间线

配置目录里 `deploy.conf.bak-<语义>-<时间戳>` 直接记录着「谁哪天去掉了什么」，`bak-nopw-*` 这类命名就指向一次故意去口令。

```bash
ls -lt /etc/nginx/conf.d/ /root/ | head -20      # mtime + 语义名 + 时间戳
```

排查顺序：① 看当前生效配置里目标 location 有没有 `auth_basic`；② 看有没有更晚的 `bak-*` 被装回去覆盖了它；③ 确认 `auth_basic_user_file` 指向的文件存在、用户名对得上。不要因为「我记得加过」就断定是没 reload。

### 坑：用一个口令验全站，会把上游自己的凭据误判成 nginx 没生效

多入口站里每个 location 的上游可能自带认证（WebDAV、管理后台、上传服务），拿别的口令去探只会拿到上游自己的 401，然后你去改本来正确的 nginx。逐个 location 用自己的凭据验；`curl -si` 看 `WWW-Authenticate` 的 realm 能区分是 nginx 的 `Basic realm="<你的 realm>"` 还是上游的。

### 坑：口令文件里的用户名不是你以为的那个

保险箱里的 `xxx_pass` 文件可能早已过期：`.wb_pass` 里存着密码，`/etc/nginx/.htpasswd` 里活的用户名却是 `wb` 和 `shen`（根本不是文档写的 `vault`），拿它去 `curl -u vault:...` 永远 401 188B，看上去像“口令加错了”。排查第一步永远是看文件本身有哪些账号：

```bash
cut -d: -f1 /etc/nginx/.htpasswd        # 真正的用户名
wc -c /etc/nginx/.htpasswd              # 空文件/只有换行也是 401
```

**不要为了试通就改掉既有账号的密码**——用户浏览器里存着能用的那一份，你一改就把别人（包括他自己）锁在外面。新开的前缀（`/live/`、`/dash/`）一律写独立文件 `/etc/nginx/.live_htpasswd`（`640 root:www-data`），账号自取（如 `live`），密码取**用户已在用的那个门户口令**（从前端 gate 的 `var KEY = "..."` 里读，别自己编一串随机串）——手机上只会要求一次 basic auth，且是他本来就会背的那一句。**复制既有 htpasswd 生成新文件会继承 `600 root:root`，nginx worker（`www-data`）读不到**——表现是不带口令 401、带正确口令却 500；`chown root:www-data` + `chmod 640` 再验，原文件权限别动。交付时补一句真相：前端 gate 只是遮罩，`view-source` 能读到口令，知道 URL 的人都能看。

### 坑：拿现成镜像跑 `--read-only` 的 nginx 面板容器，`docker ps` 永远 unhealthy

两个独立原因叠在一起，页面其实一直是好的：

1. **nginx 启动先试写默认日志路径**：`--read-only` + 镜像以非 root（如 `appuser`）运行，报 `could not open error log file: open() "/var/lib/nginx/logs/error.log" failed (30: Read-only file system)`；只挂 `--tmpfs` 又报 `(13: Permission denied)`（tmpfs 默认 root:root 755）。修法：`--tmpfs /var/lib/nginx/logs:rw,size=1m,mode=1777`（Alpine 是 `/var/lib/nginx/logs`，Debian 系查实际报错路径）。临时补容器时要和 `deploy.sh` 里的 `docker run` 一起改，否则下次部署还原。
2. **镜像自带的 HEALTHCHECK 探的是它自己的路由**（如 `/api/sidecar-health`），最小 nginx 配置没有这条 location → 端口通、`curl /healthz` 200、首页正常，状态仍 `unhealthy`。覆盖它：`--health-cmd "wget -qO- http://127.0.0.1:8080/healthz >/dev/null 2>&1 || exit 1" --health-interval 30s --health-retries 3`。

判活只认自己 curl 的 `/healthz` 与首页 HTML，不看 `docker ps` 的 healthy/unhealthy。
