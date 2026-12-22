# dsh-mobile 设备存储与配对状态机（桌面版 0.9.x 插件源码实测）

插件 `~/.dsh/profiles/desktop/node_modules/dsh-mobile/lib/index.mjs` 里的 `AccessController`。界面上「加一台设备」唯一正路是开配对窗口扫码；下面是不走界面的底层事实，做排查或想「直接加设备」时用。

## 状态在哪

| 文件 | 内容 |
|---|---|
| `~/.dsh/mobile-access/remote/devices.json` | 远程通道设备表（局域网侧另有自己的表，两边不互通） |
| `~/.dsh/mobile-access/setup.json` | 局域网网关配置（网卡、3443、`upstreamOrigin` 指向 App 自己的端口） |
| `~/.dsh/mobile-access/remote/provider.json` / `<channel>/control.json` | 当前通道与开关 |
| `~/.dsh/mobile-access/remote/origin/config/{settings,upstream}.json` | origin 通道配置 |

配对窗口（pairingWindow）**只存在网关内存里，全磁盘没有任何文件**——别去翻目录找码。

## devices.json 一条记录长什么样

```json
{"version":2,"devices":[{"id":"<32 hex>","label":"iPhone · Safari",
  "tokenDigest":"<sha256 hex>","createdAt":1797968574412,
  "expiresAt":1805744574412,"lastSeenAt":1797968818557,
  "nativeInstanceId":"<64 hex>"}]}
```

- `tokenDigest` = `sha256(deviceToken)` 的 hex。`deviceToken = randomBytes(32).toString("base64url")`，43 个字符，**是设备自己持有的凭证，由服务端生成的，别和 43 位的配对码混为一谈**（配对码是 `opaqueToken()` 另一次随机，窗口 2 分钟、一次性、sha256 也只存内存）。
- `expiresAt = createdAt + 90 天`（7776000000 ms）。`nativeInstanceId` 是安装实例标识，照抄现有那条即可。
- 设备上限 `maxDevices`，超了配对报 409 `device_limit`。

## 关键约束：设备表只在初始化时读一次

- `AccessController.initialize()` 把 devices.json 读进 `this.devices`；之后 `authorizeDevice`/`requireDevice` 只查内存数组（按 `timingSafeEqual(sha256(token), tokenDigest)`）。
- 所以**手写 devices.json 不会当场生效**：要 App 重启（或插件重载）才会被读进去；而重启会让正在用的会话断几秒。改文件前先备份，重启后再验。
- **没有「加设备」的管理接口**，也没有 CLI 子命令。`dsh-mobile` 的 CLI 只有 `setup` / `extension create` / `purge --yes` 三条。
- 手写记录重启 App 后确实生效（2026-12-23 实测）：用 `Cookie: dsh_ma_device=<token>; __Host-dsh_ma_device_id=<id>` + `Origin: <publicOrigin>` POST `https://<publicOrigin>/mobile-access/auth/renew` 返 200 并下发 session/csrf。**要打到设备表对应的那条网关**：手写记录进 `remote/devices.json`，对应 origin 远程网关（3444 / funnel 域名）；局域网 3443 有自己独立的设备表，打 3443 永远 401，别拿它判「没生效」。
- 但手机 App 那边没有填 deviceToken 的入口——App 只能扫码或输 43 位配对码，配对码与 deviceToken 不是同一串。所以「底层直加设备」替代不了扫码，答复用户时要讲清这一层；Safari 也只在已持有 cookie 时能用，新设备还是得走配对链接。
- 配对成功怎么判：看 `remote/devices.json` 里有没有新出现一条 `label` 形如 `iPhone · Safari` 的记录（`lastSeenAt` 为当年时间即可，无需调接口）。每点一次生成只配一台设备，两台设备要开两次窗（旧码一开新窗就失效）。
- Cookie 名：`dsh_ma_device` / `dsh_ma_session` / `dsh_ma_csrf`（HTTPS 下 `__Host-` 前缀版）；session 是短期的，重启后浏览器会拿 deviceToken 换新 session。

## 管理 API 为什么 curl 打不开窗

- 网关校验 `Origin == 自己的 base URL`，不匹配一律 `403 {"error":"forbidden"}`，且 Origin 是 JS 不能改的头，在页面里 fetch 也白搭。
- App 自己的端口（`setup.json` 的 `upstreamOrigin`，每次启动会变，如 54689）直呼返 `401 unauthorized`；origin 通道后端 3444 无论换哪个 Origin 都 `403 forbidden`。
- 结论：**curl 或裸页面 fetch 打不开窗（缺鉴权头），但 CDP 页面上下文带 `x-dsh-mobile-desktop-admin: dsh-app://app` 头能直接 POST `/api/mobile-access/remote/pairing/open` 返 201 + pairUrl**（见主技能那节）；不带这个头才回 403。点 UI 按钮是下策，容易点到别的卡片切走 provider。

## 读源码的正确姿势

- CDP 连 `127.0.0.1:9223`：用 python `websocket-client` 时要 `create_connection(url, suppress_origin=True)`，否则握手 403（「Rejected an incoming WebSocket connection from the http://127.0.0.1:9223 origin」）。页面 ws URL 每次重启 App 都变，先 `curl -s http://127.0.0.1:9223/json` 取。
- 跑插件的 node 脚本：Mac 上没有系统 node，`runtime/bin/node` 是 sh 包装（`exec "$DSH_DESKTOP_NODE_EXECUTABLE"`，没设环境变量就 `exec: : not found`）。稳妥写法：`ELECTRON_RUN_AS_NODE=1 "/Applications/DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness" <script.js>`。
