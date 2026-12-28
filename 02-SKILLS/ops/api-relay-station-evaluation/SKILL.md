---
name: api-relay-station-evaluation
description: "API 中转站靠谱度核查、开户建 key 与实测"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [api, relay, 中转站, 开户, key, 评估]
    related_skills: [api-credit-monitoring, remote-browser-cdp-ops, account-signup-automation]
---

# 第三方 API 中转站：靠谱度核查、开户、建 key 与实测

## When to Use

用户丢来一个 API 中转站域名/账号，说「去看看靠谱不」「账号开好了帮我建个 key」「这个站怎么样」，或让你把它接进某处用。交付 = 一句结论 + 证据（价格倍数/域名年龄/支付/测评）+ 建好的 key 落盘 + 一句建议。

## 口径与结论

- **「X 折」换算**：0.4 折 = 官方价 4%，0.3 折 = 3%，1.5 折 = 15%。官方价 3–5% 的基本不是官方直连（号池/逆向），随时断，不能当主力。
- 结论三档：能用 / 能用但不稳 / 别用；给 3–4 条证据，最后一句建议（先充多少、别做什么）。用户要的是判断，不是资料堆。
- 对外只说结论和数字，不回显密钥。
- **报价先说人话再上术语**：写倍率/折扣时同时给实例（官方 100 元它收 150），否则用户会问「1.5 倍是啥意思」（2026-12-28 17:45）。
- **调研第一轮把档位摆全**：按价格档全列（含 0.3 倍档的低价高风险站），标明实测与否，再逐项问他要哪些，别只给「相对靠谱」那一档（2026-12-28 17:17 只给中高价档，他连追两句「我要低价站」）。

## 流程（按顺序）

1. **外部先查（不用登录）**：search 域名 + 「靠谱 / 跑路 / 避雷」；再按域名查第三方榜：
   - `https://veridrop.org/leaderboard/<domain>`（实测中位分、协议）
   - `https://aizz123.vip/en/relays/<domain 用连字符>`（分组倍率、pass rate）
   - `https://modelleaderboard.ai/en/providers/<domain>`（可达率、track record、有无第一方实测）
   - `https://tokenprice.cc/llm-gateway/...`、`https://mozhenzhen.com/providers/...`
   - **同名不同站是常态**（同一品牌名在 .vip/.ai/.xyz 各有站点），只认用户给的域名，别把别家评分套上来。
2. **域名年龄**：容器常没 whois 命令，用 Python socket 直连 whois 服务器：`.vip` → `whois.nic.vip:43`，`.com/.net` → `whois.verisign-grs.com:43`，发 `domain\r\n` 读完。看 Creation Date（不到 3 个月 = 新站）、注册人国别、是否隐私保护。
3. **登进去看站内**：公告页、/pricing、/wallet、/docs 各读正文，拿关键词过滤：退款、发票、实名、主体、公司、协议、隐私、渠道、起充、赠送。记下：分组名和折扣、充值档位、支付方式（微信/支付宝/USDT/兑换码）、有没有退款与发票。
4. **建 key**：/keys 页。有「一键创建密钥」就用推荐档；要选分组/档位走完整表单。建好 UI 只给掩码，**完整 key 的取法见 `references/new-api-key-retrieval.md`**（New API / one-api 系面板）。要「所有模型都能用」的 key：UI 里不一定有这个档，group 设 `default` 再 `PUT /api/token/` 改成 `auto` + `auto_groups:["default","image"]`，拿 `/v1/models` 数模型验收（35 个 = 31 文本 + 4 生图）；详细分组口径见该 reference。
5. **实测**（不花钱）：
   - `GET https://<站>/v1/models` 带 `Authorization: Bearer <key>` → 列模型，看覆盖（GPT/Claude/Gemini/DeepSeek/生图）。
   - `POST https://<站>/v1/chat/completions` 一句 hi → 返 `insufficient_user_quota` / 「用户额度不足 ¥0」= **key 有效、接口通，只差余额**；404/401 才是地址或 key 不对。
   - 站内 `/api/...` 不建议裸 curl（要页面 session，返 401）。
6. **落盘**：`/opt/data/.<site>_key`（600，单行完整 key）+ `<本机凭据文件>.md` 加一段（平台 / 地址 / 账号 / 密码 / 密钥 / 备注）；调研结论追加到 `/opt/data/workspace/03_Research/API中转站调研_<date>.md`。密钥不进聊天。
7. **回话**：结论先行（如「能用但别当主力」）+ 实测结果 + 价格倍数 + 3–4 个红绿点 + 一句建议（先充多少、改强密码、别喂敏感数据）。

## 红旗 / 绿旗（照这个给结论）

红旗：域名 <3 个月、找不到主体/备案/退款条款、只有在线客服（AI 转人工）、官方价 3–4%、公告里有故障记录、只能微信收款 + 发兑换码自己贴、外面到处是 aff 返佣推广、注册只要用户名密码不绑邮箱、卖「独享号」客户端。

绿旗：老域名（一年以上）、有主体和发票、有退款规则、第三方榜有多次独立实测且分高、接口 /v1/models 模型齐全、群里有长期用户。

## 其它坑

- 充值：多数低价站是微信付款 → 自动发兑换码 → 自己去钱包页粘贴兑换，不是在线网关；¥30 左右起充，充多送比例。
- 测评平台分数多是 12 月初一次性的扫描，别当长期保证；看「有没有第一方 API 实测」字段。
- 用户让你建 key 就是授权用他给的账号密码登录：账号密码从聊天/凭据库取，不回显到结果里；图片验证码自己读（见 reference 里的做法）。
- **密钥要发给用户时**：Hermes 消息正文会把 `sk-` 开头的长串自动打码（用户收到成 `sk-wN1...TWZq`），不是微信干的；把完整 key 写进 txt 用 `MEDIA:/path` 附件发，或拆成两段发，并在正文说明接法。
- **绝不凭记忆背写密钥**：回话里要给密钥必须先从落盘文件原样读出来（`cat /opt/data/.<site>_key`）再粘贴；凭印象补中间串会发出假 key，发出去收不回。发现写错立刻重读文件发正确值、声明前值作废。同一个教训适用于从文件里来的任何需复制的值（token/编号/口令）。
- 同一站的分组会拆细/改名（今天只有 Codex/Claude/Gemini/Grok/DeepSeek 档，昨天还在的「通用」不在 UI 里）：重建 key 前先看 `/api/pricing` 的 `enable_groups` 和已有 token 的 `group` / `auto_groups`，别照旧 UI 标签填。
