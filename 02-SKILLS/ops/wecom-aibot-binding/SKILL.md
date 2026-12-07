---
name: wecom-aibot-binding
description: Use when 要把 DSH/Hermes 接企业微信长连接或排障853000。用dsh-im RPC绑定并验证。
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [wecom, dsh, hermes, 长连接, im]
    related_skills: [weixin-dsh-bridge]
---

# 企业微信 AI Bot 长连接接入

## When to Use
要把 DSH 或 Hermes 接进企业微信智能机器人（API 模式 + 长连接）、绑定/更换 Bot ID+Secret、或排障 `853000` / `connection.poll timeout` 时用。企业微信是接入通道，不是第三个智能体。

企业微信「智能机器人」是接入通道，不是第三个智能体；一个机器人 = 一组 Bot ID/Secret = 绑一个智能体。DSH 与 Hermes 各需独立机器人凭据。配置页选「API模式」+「使用长连接」（URL回调关闭）才给 Bot ID + Secret；Secret 只显示一次。

## DSH（xmanrui/dsh-im 插件）
- 插件：`dsh plugin --profile web add -w @xmanrui/dsh-im`（v5.10.0），依赖 pnpm：`NPM_CONFIG_PREFIX=<本机凭据文件> npm install -g pnpm`（系统 npm 全局目录只读）。
- Web 绑在 `172.17.0.2:3080`（`dsh web --host 172.17.0.2 --port 3080 --no-open`），强制 token 登录。
- 凭据写 `<本机凭据文件>`（600），值不回显。
- 登录：读 token（`/opt/data/cache/dsh-web.log` 或 `<本机凭据文件>`），`curl -c jar 'http://172.17.0.2:3080/?token=...'` → 303 + Set-Cookie；带 cookie 访问 `/` 应 200。
- RPC：`POST http://172.17.0.2:3080/api/dsh-im/wecom`，`Content-Type: application/json`，body：`{"type":"client-request","rpcId":"<uuid>","method":"dsh-im/wecom","payload":{"method":"bot.bind-credentials","payload":{"botId":"...","secret":"..."}}}`。GET 该路径 404、POST 空 body 200 即路由通。
- 其它 method：`connection.status`（payload `{}`）、`bot.delete`（`{"botId","confirm":true}`，漏 confirm 报 bad-request）、`bot.reconnect`（`{"botId"}` 或加 `sendTest:true`；`sendTest:false` 被拒）。
- 结果在 `result.value.bots[]`，看 `state`/`connected`/`bot.appIdMasked`/`stats.messagesReceived`/`health.lastConnectedAt`；绑定后等 8–12 秒复查稳定性。
- 换凭据先 `bot.delete` 删旧再绑新，避免两个 bot 并存。

## Hermes（原生支持）
官方文档 `https://hermes-agent.nousresearch.com/docs/zh-Hans/user-guide/messaging/wecom`：AI Bot WebSocket 网关 `wss://openws.work.weixin.qq.com`，无需公网端点/webhook。配 `config.yaml` 的 `platforms.wecom.extra`（bot_id/secret/dm_policy/group_policy）或 `.env` 的 `WECOM_BOT_ID`/`WECOM_SECRET`，再 `hermes gateway`。`hermes gateway setup` 可扫码创建，但本用户无法扫码，走手动凭据。

**重启 gateway 会连带掐断当前微信会话（本用户正靠微信跟我对话）**：`kill` 主进程后 s6 自动拉起，微信凭据不动会重连，但断连期间的 inbound 靠 `Redelivered recovered final response` 补发。务必一次写对配置再重启，别反复试错。

**必填开关**：`WECOM_DM_POLICY=open`（或 allowlist）必须配 `WECOM_ALLOW_ALL_USERS=true`，否则 gateway 启动直接拒绝退出——日志 `Refusing to start: wecom has dm_policy/group_policy set to 'open' but neither GATEWAY_ALLOW_ALL_USERS nor WECOM_ALLOW_ALL_USERS is enabled`，微信也会一起挂。这次就是这样把通道整断了约 27 分钟。写 `.env` 时三个键一起写：`WECOM_BOT_ID`/`WECOM_SECRET`/`WECOM_DM_POLICY=open` + `WECOM_ALLOW_ALL_USERS=true`。

**验证落地**：`grep -i wecom /opt/data/logs/gateway.log` 看 `Connecting to wecom...` → `✓ wecom connected` → `Connected to wss://openws.work.weixin.qq.com`；心跳 `Unrouted websocket payload dropped: cmd='(empty)' req_id=ping-...` 是正常的，无害。端到端仍需本人在企业微信发消息，`gateway.log` 出现 `inbound message: platform=wecom` 才算真通。

## 排障
- `853000 invalid bot_id or secret`：官方明确凭据无效、重试无用。用 SDK 直连探针先定位，别归咎网络：加载 `@wecom/aibot-node-sdk` 的 `WSClient`，`setCredentials(botId,secret)` + `connect()`，监听 `authenticated`/`error`。实测 wss 握手约 151ms 正常；超时/853000 都是凭据问题。
- 配置页没点右上角「保存」凭据不生效；「随机获取」Secret 后再获取一次会使旧值作废；Bot ID 在手机截图里常被 `...` 截断，务必点复制拿全。
- 端到端必须本人在企业微信发一条消息，`stats.messagesReceived` 从 0 变 1 才算真通，agent 无法代点手机。
- 所有 Bot ID/Secret/token 值不进对话、不进日志，只写 600 文件。
