---
name: api-credit-monitoring
description: "API 余额额度查询与告警"
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [api, billing, balance, quota, monitoring]
    related_skills: [volcengine-ark-usage, tencent-tokenhub-usage, douyin-live-capture]
---

# 预付费 API 账户余额巡检

## When to Use

用户问“我账户还有多少钱/额度”“某某平台余额还有多少”“今天花了多少钱”“实时看看几个账户”，或者要建一个每日余额巡检。**余额**（还剩多少）和**消费**（今天花了多少）是两件事：余额走下面的 API/控制台路线，服务侧 token 消费走本地 cron 账本（见「算今天的 token 花费」一节）。各云厂商自己的 usage 账本另见 `volcengine-ark-usage` / `tencent-tokenhub-usage`。

## 先分层：API 能查的 和 只能登控制台的

拿到“查看账户”这类需求，**先分类再动手**，不要一上来就去抠 cookie：

| 类型 | 判断依据 | 走法 |
|---|---|---|
| 有公开余额 API | DeepSeek、TikHub | 直接带 Bearer 请求，最稳 |
| 只有控制台 | 火山引擎、腾讯云等云厂商 | 没有余额查询 API。走 CDP 借用户已登录的浏览器读正文（见下节），不要抠 cookie |
| 平台型账号 | 抖音、小红书、微信读书 | 不是“余额”，是行为任务，见最后一节 |
| 流量型账号 | 代理机场（neworld 之类） | 余额常年 0.00，真正要看的是**剩余流量、到期日、当日已用**；走 CDP 读页面 |

第三方 API 中转站（New API 系等）的靠谱度评估、开户、建 key、实测与「钱花在哪 / 谁在调」的中转站账单归因见 `api-relay-station-evaluation`；本技能只管余额查询。

**用户说"所有在用的 API"时先枚举来源，别凭记忆列**：`<本机凭据文件>` 的 KEY/TOKEN/SECRET 键名、`<本机凭据文件>.md` 的 `##` 标题、`06_Operations/API消耗与省钱.md` 的通道调整记录、`config.yaml` 的 providers/fallback 段。只列名字和用途，不回显值。

**先把手上有 key 的查完报数字，再谈要不要碰 cookie。** 用户听到具体金额才算这件事开始了。

## 已验证的端点

```
DeepSeek  GET https://api.deepseek.com/user/balance
          Authorization: Bearer <key>
          返回 balance_infos[0].total_balance（字符串）+ is_available

TikHub    GET https://api.tikhub.io/api/v1/tikhub/user/get_user_info
          Authorization: Bearer <key>
          返回 user_data.balance / free_credit / is_active，api_key_data.expires_at

TikHub    GET https://api.tikhub.io/api/v1/tikhub/user/get_user_daily_usage
          同理，但**会计费**，别拿它做健康检查
```

DeepSeek 的 `is_available=false` 就是账户欠费停机、API 已经不可用；配合负的 `total_balance` 要直接报「欠费需充值」，别只念一个负数字。`balance_infos[0]` 里 `granted_balance` 是赠送金、`topped_up_balance` 是充值金，欠费一般体现在后者。

TikHub 的路径前缀是 `/api/v1/tikhub/user/`。`/api/v1/user/info`、`/user/me`、`/user/balance` 全部 404——猜路径会在 404 里绕圈，直接查 `https://api.tikhub.io/openapi.json` 里的 `TikHub-User-API` 段。

## 控制台路线：借用户已登录的浏览器读数

云厂商没有余额 API 时，别抠 cookie、别碰钥匙串——用 CDP 连上用户已登录的浏览器读页面正文。方法和坑在 `remote-browser-cdp-ops`，各家登录通道能不能走看那个技能里的站点登录通道参考文件。

已验证：火山引擎登录后 `https://console.volcengine.com/finance/overview` 的正文前 900 字里就有「可用余额 ¥x」「月度消费 ¥x」「可开票金额 ¥x」，不用点进账单页。下方的资源包列表全是 `¥ 0.00`，别误读成余额。

**预付费「AI 节省计划」（递减型套餐包）的余量在另一个页面**：`https://console.volcengine.com/finance/instance/subscription`（费用中心→订阅→我的订阅），正文里有「AI节省计划-递减型-N元-1个月 … ￥余量 / ￥总量」和实例ID；这份页面有时会重定向到 `/finance/instance-manage` 读不到，稳的入口是 `https://console.volcengine.com/finance/saving-plan` 的「总览」表：每行一个实例，列有配置名称（含 500元/300元档）、状态（生效中/已用完）、承诺消费金额、**当期剩余金额**——多份套餐共存（旧套餐没花完、新套餐刚买）时按实例逐行读，别只看总数，也别把新买的满额当成已开始消费。它跟「可用余额」是两笔钱，别混。overview 的「消费汇总」区也能看到节省计划的扣费额。巡检这类套餐用 `scripts/volc_savings_plan_watch.py`（自带 CDP 隧道自愈 + 低余量 watchdog），按量填空即可。登录态掉了别急着叫用户扫码：火山支持账号密码登录（凭据在 `.credentials.md` 的火山段，控件 `#Identity_input`/`#Password_input`）。要查「档位换没换、这两天每天花了多少、花在哪」，看完整模式 `/finance/saving-plan` 的抵扣明细并按实例ID筛，再用余额链差分算日耗：步骤与列索引见 `references/volcengine-savings-plan-audit.md`。

腾讯云登录后（实测端点）：`https://console.cloud.tencent.com/expense/overview` 正文里有「可用余额 ¥x元」；`https://console.cloud.tencent.com/expense/bill/detail`（费用中心→账单查看→明细账单）正文里有「总费用 X元 = 现金支付 + 分成金 + 赠送金 + 代金券支付」和「最近没有产生费用 / 近6个月消费走势」，用来判断本月有没有出账扣款。`expense/transaction`（收支明细）是废 URL，显示「当前页面无法访问」，别用。腾讯云是会话型登录，重启浏览器后常被踢回登录页要用户重扫；重扫后用 `cdp.pages()` 找 `console.cloud.tencent.com` 且 URL 不含 `login` 的标签再读，别读那个残留的 `cloud.tencent.com/login?s_url=...` 标签。**要腾讯云全部产品（服务器/硬盘/带宽/对象存储/TokenHub）的逐笔账单与现金支出，别靠翻页面**：费用中心 capi 接口直调（cookie + csrfCode），两个 Action、field 结构与坑见 `references/tencent-cloud-billing.md`。

**CDP 建不起来时的离线兜底：离线 cookie 文件。** 若目标 Mac 没有带调试端口的 Chromium（例如只装了 Safari）、CDP 通道根本起不来，可试 `<本机凭据文件>.txt`（Netscape 格式）：`curl -s --max-time 20 -A "<桌面浏览器UA>" -b <本机凭据文件>.txt <console-url>`；覆盖域名、重新导出步骤见 `/opt/data/scripts/WEB_LOGIN_STATE.md`。**用前先看 mtime**：cookie 会过期，过期时 curl 拿到的是 `Redirecting to /signin/login` 或 `Found. Redirecting to .../login`，此时报「需重新登录」、不要继续从正文里找余额。这条只在 cookie 新鲜时有效，是兜底不是常规路线。

**报告前先确认登录态**：URL 还在登录域、或正文是「扫码登录/请输入验证码」，说明根本没进去，此时报的任何数字都是错的。

**读数报错先查登录态，再怀疑选择器/正则**：余额读取返回「读不到/找不到余额」时，第一步先 `cdp.pages()` 列出目标站标签的 title/URL——若全停在 `/login` 或标题是「登录 - XXX」，就是登录态掉了，让用户扫码，不要先去改正则或怀疑页面改版。改选择器是后面的事，先看标签状态这一步最省时间、最 decisive。

**`_read_text` 报「没有该站标签页」不等于真没标签**：重启浏览器后站点被踢回登录域，URL 关键词失配就会这么报。这时用 `cdp.new_tab` 显式打开目标页读一次，若落在登录页就是登录态掉了（按 `remote-browser-cdp-ops` 让用户重登一次），别当成「标签不存在」反复重试。

**建隧道前先确认目标机真有带调试端口的浏览器在跑。** 隧道只是转发：端口那头没有 listener 时 `ssh -L` 照样建起来，但每次连接都超时，很容易误判成网络抖动、反复重建白耗一串调用。先在目标机上确认浏览器带 `--remote-debugging-port=9222` 在运行，再谈隧道；确实没有就直接报控制台路线不通，别在隧道上耗。

**CDP 隧道会断，读之前先探活**：脚本连容器 `127.0.0.1:9223`，它转发到 Mac Edge 的 `9222`。`curl -s http://127.0.0.1:9223/json/version` 有 `Browser` 字段才通。探活只认真正的 CDP 请求（这个 curl 或 `cdp.pages()` 有返回），**别拿 `ss -ltn | grep 9223` 判死**——hermes 用户可能看不到已建立的转发 socket，`ss` 报 DOWN 而 CDP 实际可用，照着 ss 反复重建隧道只会白折腾、还把好隧道杀了。断了用 `ssh -o ExitOnForwardFailure=yes -N -L 9223:127.0.0.1:9222 mac` 重建——**必须丢进后台常驻任务**，`ssh -f -N -L ...` 在当前 ssh 配置下会挂住不返回，别在前台等它。Mac 侧 Edge 要以 `--remote-debugging-port=9222` 启动。`browser_exec` 工具是独立 harness 会话（about:blank），不是用户 Mac 的 Edge——操作真实浏览器、读登录态必须走 CDP 9223，别拿 browser_exec 去判断。

**登录态掉了、要用户扫码时，把二维码送微信里给他扫**：CDP `Page.bringToFront` 激活登录标签 → `Page.captureScreenshot` 存 PNG → 回复里用 `MEDIA:/绝对路径` 发图（微信原生出图）→ 让用户扫完回一声 → 再读正文。腾讯云登录页默认就是「微信登录」二维码，清晰可扫。一次一家，扫完立刻读数、再切下一家，别把三个登录页一起甩给用户。

**用户要求登录态持久化，别反复扫码**：用户明确要登录态存到服务器本地、能长期复用（诉求是「不能老让我给你扫码」）。每家登录成功后就把该站登录态导出到服务器本地受保护文件（600 权限、不进对话/不进 git），下次读数前先恢复；真掉了才让用户扫一次。别把「每次都让用户重扫」当默认做法。实现前先确认哪种导出/恢复方式在当前 CDP 通道下可行，别空口承诺。

## 流量型账号：代理机场（neworld）

没有 API，走 CDP 读 `https://neworld.tv/user` 正文即可：`剩余流量`、`今日用量`、`累计用量`、`还有 N 天到期（具体时间）`。

**签到状态不能用按钮文案判断。** 实测签到成功后按钮会变成「已签到」，但也可能仍是「签到」、点下去才弹「今天已经签到过了」；两种表现都出现过。正确判据是页面上的 **`上次签到时间：YYYY-MM-DD` 是否等于今天**；拿按钮文字或 `disabled` 属性判断不可靠。

**签到现在带真 Cloudflare Turnstile。** 点「签到」后会弹 `#captcha-dialog`「安全验证」，`#checkin-turnstile` 里要等 `input[name=cf-turnstile-response]` 出 token（20–30 秒）才能点 `#captcha-submit`。组件空白、报「Turnstile 15 轮没出 token」时先查 Mac 系统代理是否把 `challenges.cloudflare.com` 档了（判据与旁路修复见 `remote-browser-cdp-ops` 的「人机验证加载不出来」节）；弹窗里「切换到 hCaptcha」是人工图题备胎，不要走。鼠标点确认有时弹窗不关，脚本已加 JS 直点兑底。

**签到要领流量（512MB）必须先切选项。** 签到卡里有两个 radio：`input[name="checkin_type"][value="traffic"]`（领取流量）和 `value="time"`（领取时长），**默认勾的是 time**，直接点「签到」会领到 4 小时时长，每天一次改不回来。要先点 traffic 的 **label**（约 106×36，比 13×13 的 input 好命中）再点按钮。元素坐标随滚动变化，点前用 `e.scrollIntoView({block:'center'})` 滚到视口中央再读 `getBoundingClientRect()` 中心。结果弹窗是「签到获得了 X」+「好」按钮，关掉再复读确认。现成脚本 `scripts/neworld_checkin.py`。

这类签到已经接入 Cloudflare Turnstile（不是纯点击），定时任务依赖验证组件能加载——链接链路一断就每小时报「未出 token」，先修通道、别把任务 pause 掉。**定时签到要跑在自有浏览器（容器 Chromium / 服务器 Xvfb Chromium），不要占用用户 Mac 的浏览器**；无头模式能登录但出不了 Turnstile token，得用带显示的 Chromium，做法与坑见 `remote-browser-cdp-ops` 的「定时/日常自动化」节。拟人化点击轨迹与随机时刻调度的完整做法见 remote-browser-cdp-ops 技能的 humanized-cdp-ops 参考页。

## 两个必踩的坑

**Cloudflare 1010。** 裸 `curl` 或 Python 默认 UA 打 TikHub 会返回 `403 error code: 1010`，意思不是 key 错、不是没权限，是浏览器完整性检查。换成常见桌面浏览器 UA 立刻恢复：

```
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36
```

看到 403 + 1010 不要急着换 key、也不要默认要挂代理（这个域名直连是通的）。

**key 不在 config.yaml 里。** DeepSeek 的 key 在 `<本机凭据文件>` 的 `DEEPSEEK_API_KEY`，config.yaml 只写了 provider 和 base_url；用 `awk` 从 config.yaml 里抠 `sk-` 会得到长度 8 的垃圾并返回 401。抓 key 一律读 `.env`，且不要把值打印到对话里——只说长度或前 6 后 4。

## 算今天的 token 花费（cron 账本）

用户问「今天花了多少钱」时，除了查各家余额，还要算服务侧实际烧掉的 token。口径：

- 账本：`/opt/data/cron/usage_audit.jsonl`，一次 cron 跑动一行，字段含 `ts`、`job_id`、`total_tokens`（部分行有 `None`）。
- **时间戳是 UTC**：北京时间某天 = UTC 前一天 16:00 到当天 16:00。按北京时间窗口聚合，别按 UTC 自然日切，否则差 8 小时。
- 聚合容错：字段可能是 `None`，用 `g(x,k)=x.get(k) or 0` 再求和，不然直接 TypeError。
- 单价从 `/opt/data/workspace/06_Operations/API消耗与省钱.md` 读，当前口径约 `¥0.1 / 百万 token`；单价会变，每次读文件确认，别写死。
- `job_id` 对 `/opt/data/cron/jobs.json` 里的 `id` 才能报出是哪个任务烧的钱，列消耗前几名比总数更有说服力。
- **主会话（当前对话）不进这个账本**，只统计 cron。报数时必须说明「不含本次对话本身」，别让用户以为这是全部支出。

余额接口（DeepSeek/TikHub）只给余额、不给当日消费；火山控制台收支明细要逐笔看日期才知道今天有没有扣款（最近一笔若是旧日期，就是今天没花）。

**各平台账户余额的「每日快照 + 日消耗台账」是另一类消费账**（上面的 cron 账本只算服务侧 token，不等于各平台余额变化）。用户要「各项目余额、每日消耗都得有」时，按 `references/daily-balance-ledger.md` 做。

要回答「这钱花在哪个项目、有没有浪费、怎么优化」时，按会话/项目把 token 折成钱做逐项归因：会话 token 账在 `/opt/data/state.db`，**单价必须取自供应商账单页的「单价」列（火山账单概览/详情明细里用量和单价是两张现成的列），严禁用「账单金额 ÷ 本地 token」反推**——本地 state.db 的 token 比供应商账单用量少记 3~6 倍（输入约 2.9×、输出约 4.1×、缓存命中约 5.7×），反推出来的单价会虚高同样的倍数，用它算的金额和渠道比价结论方向都是错的（曾据此得出「火山比官网贵 2.7 倍、建议切走」，实际走节省计划是 4.6 折）。本地 token 只用来排相对结构和占比，绝对金额一律以供应商账单为准，未拿到账单前标「待核实」不给结论。**「全部成本」= 所有供应商 + 所有产品**：他说「我所有花出去的成本都算进去」「总的」时，服务器、云硬盘、流量包、对象存储、TokenHub、DeepSeek 充值全部进总账，不能只报 AI token；按供应商 × 月 出表（现金与原价分两列），带日均；缺的那家标「缺」并自己去登（有凭据别推给他）；未对平差额单列不硬凑。口径与表骨架见 `references/spend-attribution.md` 第 9 节。

用户追问「是不是某某（蜂群/并行/风控）太费钱」时，**先用 `state.db` 里 `sessions.source` 分组把窗口内 token 折成占比再答**（`sessions` join `session_model_usage`，按 source 聚合 input/output/cache），别凭印象认账：实测主力永远是 `weixin` 主会话（几千轮带 25–41k 上下文，占七成多），`oneshot`/`subagent` 那几路一次一块多反而便宜。

用户追问「哪部分资源消耗比较多、哪部分是无意义消耗、准确给出来、后面怎么优化（工程问题）」时，交付是**总盘分两块（Token 调用 vs 服务器/硬盘等基础设施）+ 角色分摊表 + 项目表 + 最贵会话榜 + 三档判定（可砍 / 有价值 / 可忽略）+ 对应整改令 P1-P3 的招**，分摊配方与判定规则见 `references/spend-attribution.md` 第 10 节。交付必须是明细全表（MD + CSV），不是概要，步骤与口径见 `references/spend-attribution.md`。**窗口按用户问的来**：他说「最近这么长时间」「这些项目」指的是 state.db 全量历史（跨几周、几千元级别），不是当前付费套餐覆盖的那一两天；拿套餐窗口去交差会被一句「N 块才包含几个项目」打回。

## Codex 用量额度：查当前 + 搭「快见底」告警

Codex 查的是 rate limit 用量百分比，不是钱，端点走 `codex_reset.py status --json`（从 `aaamosh/codex-reset` 的 raw 下载到服务器，只读；`consume` 才会花重置卡，别碰）。它读 `/root/.codex/auth.json` 的 token 请求 `chatgpt.com/backend-api/wham/usage`。只看 `usage.rate_limit.primary_window`（5h）和 `secondary_window`（7d）的 `used_percent` + `reset_after_seconds`，别把账号 email/account_id 回显到对话里。

**cron/ssh 启动的脚本继承不到登录 shell 的代理。** 在脚本开头显式注入 `http_proxy/https_proxy`（本机 `http://172.18.0.1:7893`），否则 `chatgpt.com` 在容器里直接 network unreachable——grep 报错会误导成脚本逻辑错。

**「快见底告警」用三层 watchdog，别让 agent 每半小时空跑：**
1. 服务器侧只读判定脚本：查用量，超阈值才输出一行告警，否则输出空；把「是否已告警」写状态文件做去重——跨过阈值报一次、回落后复位、再跨再报，输出必须稳定无时间戳。
2. 本地 `scripts/` 下的 monitor 脚本：ssh 过去跑那个判定脚本，原样透传输出。
3. cron 走 `monitor=` 模式（输出变化才唤醒、空输出静默），`deliver` 明确写 `weixin:<chat_id>` 别靠 origin 解析。

**cron 的 `script` 路径必须相对 `/opt/data/scripts/`。** 绝对路径或带 `~` 的会被拒（`Script path must be relative to /opt/data/scripts/`），建任务时直接给文件名。

**压低阈值做端到端验证时，改阈值和恢复之间必须等后台 agent 真跑完。** 否则 agent 执行时读到的已是恢复后的脚本、输出为空，那条告警根本没发——结果只能按「已有微信通道推断」，等于没验到。run 阻塞/看 `agent.log` 的 delivered 记录等干净验证法见 `proactive-followup`。测试用的状态文件和临时脚本收尾要清掉，别留成下次误报。

## 现成脚本

`scripts/volc_savings_plan_watch.py`（部署副本 `/opt/data/scripts/volc_savings_plan_watch.py`）巡检火山递减型节省计划余量，自带 CDP 隧道自愈与低余量 watchdog；`--json` 出数字、默认仅低于阈值才输出，`INSTANCE_HINT` 里的套餐名按实际改。

`scripts/neworld_checkin.py`（部署副本 `/opt/data/scripts/neworld_checkin.py`）拟人化签到领流量：`--dry` 演练、`--force` 忽略已签判断。配套的 `/opt/data/scripts/neworld_checkin_scheduler.py` 做每天随机时刻调度，cron 每小时触发它。

`scripts/balance_check.py`（部署副本 `/opt/data/scripts/balance_check.py`）已接好 DeepSeek、TikHub，火山和腾讯留成 `ok: None` 的占位行，接上以后把函数塞进 `PROVIDERS` 字典即可。用法：

```
python3 /opt/data/scripts/balance_check.py          # 人读，一行一家
python3 /opt/data/scripts/balance_check.py --json   # 机读
```

系统 `python3` 可能没装 `websocket-client`，一跑 CDP 就 `ModuleNotFoundError: websocket`。**不要写死解释器路径**——venv/解释器会被重建，旧路径会失效（曾指向已不存在的 `/opt/data/cache/pioenv/bin/python`）。跑之前当场探测哪个解释器带该模块：`for p in /usr/local/bin/python3 /usr/bin/python3; do "$p" -c "import websocket" 2>/dev/null && echo "$p OK"; done`，用探到的那个跑完整脚本；`/usr/local/bin/python3` 通常带。容器 python 常没有 pip、ensurepip 也会失败，别指望现场装。DeepSeek/TikHub 走 HTTP 那部分只用标准库，任何 python3 都能查——可先用系统 python 把这两家的数字报出来，再慢慢修 CDP。

CDP 读登录页/抓二维码用 `scripts/cdp_tool.py`（list/read/activate/shot/js/open），比每次手拼 `Runtime.evaluate` 省事。**它的第二个参数是 URL 或标题关键词，不是标签序号**——`cdp_tool.py read 5` 会返回 `NO_TAB`，要写 `cdp_tool.py read volcengine`；不带参数就是列标签。先空跑一次拿关键词再读。

输出带币种符号（`¥`/`$`），因为 TikHub 计美元、DeepSeek 计人民币，混着报会让人误判还剩多少。两处改动后记得同步：skill 里的副本和部署副本。

**接到「内耗治理 / 生产力最大化」类执行令时**：第一批只做只读基线审计（cron 独立 job 数分三档、压缩重复与中止、复盘增量的下限、重复工具调用连击、简单任务委派、首请求上下文构成、按 provider 定位本地与账单差额），落报告 + `cache/scratch/governance_baseline.json` 供后续每 3 天对照，再进实施批；测法、口径与硬约束见 `references/internal-waste-audit.md`。

## 报告口径

用户报的套餐档位/平台和台账里的记录对不上时（例：说「300 元套餐」，台账里只有 200 元节省计划）：**先照台账那份去核实，别硬把旧记录套到新说法上**。读不到就报「没记过这个档位」，同时把当天能读到的数字全报出来（DeepSeek/TikHub 不需要登录），并直接问是哪家、哪个套餐。用户说过「你自己去登录」之后就不要再把登录推给他：凭据在手就自己登（火山账号密码可登），确实没凭据/撞上二次验证才说一句请他登。

一行一家，只给数字和异常；没接通的那家直说“需 cookie”，不要含糊成“查询失败”。用户对“钱在动”很敏感，顺带说一句本次对话本身消耗了多少（前后两次余额差）比任何形容词都有说服力。

## 边界：不要代做平台“每日任务”

用户提到“抖音/小红书的每日领取”“微信读书每日阅读任务”时，先分清是不是真有这回事，再明确回绝不可做的那部分：

- **微信读书**：每日阅读得书币是真实机制，但靠客户端检测真实翻页与停留时长。脚本伪造阅读会被拒付，重则限号，不建议自动化。
- **抖音 / 小红书**：普通用户没有“每日签到领钱”，只有创作者任务、直播任务和平台活动，全在 App 内。网页端接口是另一套且风控严，硬上有实际限流风险——而这类账号本身是用户做 IP 的资产，不值得为几毛钱去冒。

可以承诺的是：每天的余额巡检、该充值的提醒、账目对账。不承诺代签到、代刷时长。用户报出具体平台和额度时再单独评估那一家。

## 复盘教训（2026-12-23）

- **禁止用「总金额 ÷ token」反推单价**：同一模型不同渠道单价差数倍，本地 token 又常少记（实测少记 2.9–5.7 倍），反推出来的价是错的，还容易据此给错的路由建议。只用官方刊例 + 供应商账单明细交叉验证，写清刊例价/账单抵扣/额度消耗/现金四种口径。
- **账单要一次汇齐**：登录态失效时自己用存档的短信/邮箱验证码登录，不让主人扫码或重登；涉及的几家供应商同一次拉完再报，不半份给。
