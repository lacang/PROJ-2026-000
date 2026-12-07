# DSH IM 网关插件：安装与企业微信接线

用成熟插件 `xmanrui/dsh-im` 把 IM 平台接进 DSH，不自己实现 IM 协议。这是 DSH 官方生态里 star 最高的 IM 网关，支持企业微信、微信、飞书、钉钉、Telegram 等多渠道。

## 安装（web profile）

```bash
export DSH_HOME=<本机凭据文件> DSH_TELEMETRY_DISABLED=1
export PATH=<本机凭据文件>/bin:$PATH   # pnpm 在这里
dsh plugin --profile web add -w @xmanrui/dsh-im
dsh plugin --profile web list              # 见到 @xmanrui/dsh-im 即成功
```

- **必须装在 web profile**。headless profile 只服务命令行 `dsh headless` 桥接；IM 网关的多渠道配置界面在 web profile。
- 装完**重启 `dsh web`** 才加载插件。重启后用 `dsh plugin --profile web list` 确认识别，别只凭「装上了」。
- 验证要拿到实证（页面里出现 IM机器人 配置项 / 插件 list 命中），不能把「包在磁盘上」当成渠道可用。

## pnpm 前置（安装脚本转交给 pnpm）

`dsh plugin` 内部转发给 pnpm。若报缺 pnpm：

```bash
npm install -g pnpm
```

本环境系统 npm 全局前缀指向只读目录（`/opt/hermes/tools/.../lib/node_modules`，EACCES），直接全局装会 `exit 127`。改前缀到可写目录再装：

```bash
export NPM_CONFIG_PREFIX=<本机凭据文件>
npm install -g pnpm
# 之后把这个 bin 加进 PATH：export PATH=<本机凭据文件>/bin:$PATH
```

装插件时 dsh-im 会拉 git 依赖，pnpm 默认可能拦构建脚本；如遇依赖未构建，检查 pnpm 的 `onlyBuiltDependencies`/构建脚本策略，而不是放弃插件路线。

## 企业微信两种模式

| 模式 | 通道 | 需要 | 公网回调 |
|---|---|---|---|
| 智能机器人 aibot | WebSocket 长连接 | Bot ID + Secret | 不需要（首选） |
| 自建应用 | HTTP 回调 | CorpID + AgentID + Secret + Token + EncodingAESKey | 需要（30987 或 nginx `/wecom-app-callback/` 反代） |

- 两者都支持「已有机器人凭据」手动填写——**无需扫码**。用户不能扫码时走这条。
- 长连接模式对自用最省：不用域名、备案、公网回调，符合用户「不为自用加成本」的偏好。

## 凭据边界

- 企业微信管理员权限只有用户本人有，助手拿不到也不该建应用/改绑定——这是必须回到用户的硬边界，披露需求即可，不要反复请示能自学部分。
- 用户给出 Bot ID/Secret 后写进 600 受控文件，任何输出不回显式值。
- 重启 web 会轮换 DSH Web token：同步更新 `<本机凭据文件>`、宿主机总览页、以及工作台页里 iframe 的 token，否则工作台 DSH 面板会 401。

## 概念：通道 ≠ 智能体

企业微信/微信是 DSH 的**接入通道**，对话的仍是同一个 DSH。做「智能体聚合工作台」时，只把实际智能体（Hermes、DSH）放成卡片，通道放到智能体的连接设置里，不单独给企业微信建「智能体卡」——否则会被用户纠正。

## 绑定与诊断：绕过 Web UI 的 HTTP 管理 RPC

Web 界面不可达时（例如浏览器环境访问公网 IP 落离线页），不要卡在 UI——插件把管理接口注册成 DSH 的 HTTP RPC，可直接用带登录态的 curl 调用。以下锚点对应 dsh-im 5.10.0。

- 认证：先拿启动链接 token 换 cookie。`GET /?token=<token>` 返回 303 + Set-Cookie；后续请求用 cookie jar（带 cookie 的 `GET /` = 200）。`/api/dsh-im/wecom` 只接受 POST（GET = 404）。DSH Web 常绑在内网地址（如内网 IP:3080），从容器内调。
- 端点：`POST /api/dsh-im/wecom`。路径规则 `dsh-im{channel}`，channel=`/wecom` → 端点 `dsh-im/wecom`。Content-Type 必须 `application/json`。
- 请求信封：`{"type":"client-request","rpcId":"<任意uuid>","method":"dsh-im/wecom","payload":{"method":"<endpoint>","payload":{...}}}`。响应信封 `{"type":"server-response","rpcId":...,"result":{"ok":true,"value":{...}}}`。
- 常用 `payload.method`：`connection.status`（payload 空对象）、`bot.bind-credentials`、`bot.reconnect`、`bot.delete`、`provision.begin/poll/cancel`。
- 绑定：`"method":"bot.bind-credentials","payload":{"botId":"<Bot ID>","secret":"<Secret>"}`。成功返回 `ok:true`，bots 里出现 `appIdMasked`（掩码形式）即凭据已被接收——注意「绑定成功」不等于「连接成功」。
- `bot.reconnect` 的 payload 只接受 `{botId, sendTest}`，`sendTest` 必须是 `true` 或省略——传 `false` 会判 bad-request。
- 凭据从 600 文件读进请求体，打印前把值替换成 `[REDACTED]`；请求体临时文件用完即删。

## 诊断连接失败：别信被包装的 timeout，用 SDK 直连揭底

插件 `connection.status` 常把真实错误包装成 `connection.monitor / connection.poll / timeout` + "will retry"。**这个 timeout 不是网络故障的证据**，别据此去翻代理/防火墙。排查顺序：

1. 先测 WebSocket 握手：用 `@wecom/aibot-node-sdk` 附带的 `ws` 连 `wss://openws.work.weixin.qq.com`，几百毫秒内 OPEN 即网络层正常（走不走代理都测一遍）。
2. 再直连 SDK 拿权威错误：`require('@wecom/aibot-node-sdk').WSClient`，`new WSClient({botId, secret, maxReconnectAttempts:0, maxAuthFailureAttempts:1})`，监听 `authenticated`/`connected`/`error` 后 `connect()`；`error` 事件带官方原始错误码，是插件包装前的真相。
3. 拿到码再定性。已确认 `853000 = invalid bot_id or secret`（诊断链接 `open.work.weixin.qq.com/devtool/query?e=853000`），根因在凭据本身：机器人没在控制台保存、Secret 被「随机获取」重新生成导致旧的作废、或 Bot ID 复制时被截断。

判定为凭据无效后回到用户：让其点「保存」、重新完整复制 Bot ID、当场重新获取新 Secret（只显示一次）发来；拿到后重绑。不要拿同一组无效凭据反复重试。
