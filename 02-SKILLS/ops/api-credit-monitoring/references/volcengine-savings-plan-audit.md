---
title: 火山引擎节省计划核查（自动登录 + 抵扣明细算日耗）
type: reference
topic: 火山引擎「AI 节省计划（递减型）」余量与每日消耗的取数路径
---

# 火山引擎节省计划：余量 + 每日消耗 + 花在哪

## 何时用

- 用户说「N 元套餐不足 20% 了 / 这两天消耗大」，要判断还能撑多久、钱烧在哪。
- `balance_check.py` 报火山「登录态失效」，或 `volc_savings_plan_watch.py` 报「页面里找不到 200 元节省计划余量」（档位换了，见末节）。

## 1. 登录态失效时自己登，不等用户扫码

- 凭据在 `<本机凭据文件>.md` 的 `## 火山引擎（console.volcengine.com）` 段（账号/密码；备注常写手机号收不到短信码，用「账号登录」）。密码只在脚本里读，不打印、不进对话。
- 在 CDP 里找 URL 含 `signin.volcengine.com` 的标签（`cdp.pages()`），账号登录 tab 的两个输入框是 `#Identity_input`（账号名/账号ID）和 `#Password_input`。
- 填值必须走 native setter 再派发事件，直接 `el.value=` 页面的 React 状态不认：

```js
const set = Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set;
set.call(el, v); el.dispatchEvent(new Event('input',{bubbles:true}));
```

- 点 `innerText.trim()==='登录'` 的 button；约 5 秒后 `location.href` 落到 `console.volcengine.com/finance/...` 即成功。失败再看页面文本是否有二次验证。

## 2. 精简模式看不到表，「切换到完整模式」才有

- `https://console.volcengine.com/finance/instance/subscription`（watch 脚本读的页）在精简模式下 `body.innerText` 只有侧栏几行字（首页/账单/订阅/发票）。点页面上的「切换到完整模式」会跳到 `/finance/instance-manage`。
- 左侧菜单是 `SPAN`（不是 `<a>`，查 `a[href]` 会空手）：点 `innerText.trim()==='节省计划'` 的 span，URL 变 `/finance/saving-plan`。
- 总览表列：实例ID/名称、产品、配置名称（如 `AI节省计划-递减型-300元-1个月`）、状态（生效中/已用完）、承诺消费金额、当前周期/总期数、**当期剩余金额**（就是余量）、累计节省金额、购买时间、失效时间。
- 同页顶部还有一个「累计节省金额」汇总数，**实测与各实例行相加不一致（15.43 vs 21.53）**：算术用实例行，顶部数只做备注并标「未核」，别拿它下结论。
- 同一账号可能同时存在多笔计划（旧的已用完 + 新的生效中），只读「生效中」那笔算余量，全部实例都要在报告里列出（用户会追「两笔都查了吗」）。
- 详情的折扣查询按钮可点，但这一页正文本身就够把所有字段读齐（承诺、当期剩余、累计节省、购买/失效时间、全预付/递减型/不支持提前抵扣），无需逐个弹窗。

## 3. 抵扣明细：按实例ID筛，翻页会读到重复页

- 点「抵扣明细」tab；表格上方输入框 `placeholder='请输入实例ID'` 填实例 ID（`Spn-...`，取自总览行，去掉复制带出的换行/短横），派发键盘回车。
- 每页最多 50 条（选项只有 10/20/30/40/50），1000+ 条要翻 20 多页；分页器是 `.arco-pagination-item-active` / `.arco-pagination-item-next`。
- **别信行数合计**：逐页点击 next 时常有页面没换就重复读到（同页签名重复）。
- 分页器元素是 `.arco-pagination-item-prev` / `.arco-pagination-item-next`（不是 `-previous`）；点 next 前先看 className 是否含 `disabled`，或直接点 innerText==页码 的 `.arco-pagination-item` 跳页。**每页读完校验两件事：`.arco-pagination-item-active` 的 innerText 等于目标页码、该页行数等于「每页条数」，不满足就重试**。
- **去重按整行 tuple，别拿余额当键**：相邻两笔抵扣的「抵扣前/后余额」可能重合或极近，用 `(抵扣前余额, 抵扣后余额)` 去重会把合法行并掉（实测 1230 行被并成 1077 行）。余额链只用于校验，不做去重键。
- **出任何分项表前先过两条校验**：① 去重后行数 = 页面「共 N 条」；② 首行抵扣前余额 − 末行抵扣后余额 = Σ抵扣金额 = 账单已用额。任一条不过就是抓漏了（本次漏 150 行 → 按单元/按日聚合计 216.91 而非 254.15，低 5%）。发现自己抓漏时别静默重抓：先把表发出去并标口径，重抓放后台。
- **算每日消耗用余额链差分**：找 `抵扣时间 ≤ 当日 23:59` 的最后一行，取其「抵扣后余额」；相邻两天相减即当天消耗，不必把 1200 行加总（加总会因重复/漏页偏）。
- 抓到的 `td` 顺序（26 列，按 innerText）常用索引：`0` Owner、`2` 配置名称、`3` 实例ID、`5` 抵扣时间、`9` 抵扣前余额、`10` 抵扣金额、`11` 抵扣后余额、`18` 被抵扣账单消费时间、`21` 被抵扣产品、`22` 被抵扣配置名称、`23` 被抵扣计费单元。页面改版时先打一行 `len(cells)` 核对再按索引取。
- 「花在哪」看 `23` 计费单元聚合：通常 ~98% 落在一个主模型上（输入/输出/缓存命中 × 空闲/高峰 六格），语音、生图只占个位数元，照实报，别把大头说成语音。

### 3.1 更省事的路：在页面里直接打控制台 API

DOM 翻页很脆（每页只读到 30 行而页面写 50 条/页、active 页码点不动、要翻 20+ 页）。接口就在页面自己的请求里：

- 列请求：`performance.getEntriesByType('resource').map(e=>e.name).filter(u=>/api|bill|saving|query/i.test(u)&&!/\.(js|css|png|svg|woff)/.test(u))` → 见过 `POST https://console.volcengine.com/api/top/bill_volcano_engine/cn-north-1/2020-01-01/ListSavingPlanDetailAPI`。
- 抓请求体：在页面里挂钩 fetch/XHR（`window.__reqs=[]; const of=window.fetch; window.fetch=function(...a){window.__reqs.push({u:String(a[0]),b:a[1]&&a[1].body}); return of.apply(this,a)};` 再加 `XMLHttpRequest.prototype.open/send`），点一下分页触发一次请求，读 `window.__reqs` 里的 body（form-urlencoded，含 `Limit` / `Offset` / `InstanceNo`）。
- 复打：在页面上下文 `fetch(url,{method:'POST',headers:{'Content-Type':'application/x-www-form-urlencoded'},body:'Limit=...&Offset=0&InstanceNo=Spn-...'})`，自带登录 cookie，不用抠 cookie。
- 先只拉一页打印前几百字看响应结构（分页字段名、总条数）再循环；**走 API 一样要过 §3 的两条校验**（去重后行数 = 页面共 N 条、余额链总和 = 已用额）。
- 停后台抓取时别写 `pkill -f crawl_sp3`：当前 `bash -c` 的命令行含这个词，会把自己一起 SIGTERM；用带方括号的模式或按 pid 杀。

## 3.2 权威口径：账单概览 / 账单详情 / 订购订单

抵扣明细是「额度怎么扣的」侧证，金额和用量的硬数在另外三个页面，**别用抵扣明细金额 ÷ 本地 token 倒推单价**。

- `https://console.volcengine.com/finance/bill`（账单概览）：产品汇总表一行一个计费单元，直接给 用量(千tokens) / 单价(¥/千tokens) / 原价，合计行等于该月该产品原价。要一个月的真实用量只读这一页就够，不用翻明细。
- `https://console.volcengine.com/finance/bill/detail`：顶部三视图 账期(月) / 按天 / 明细；明细视图的表格列是 计费单元 / 用量 / 用量单位 / 单价 / 原价 / 节省计划抵扣（每页固定 10 行、几千行，翻不完，别靠它统计总量）。
- 打开方式：老的 finance 标签可能停在 `ERR_PROXY_CONNECTION_FAILED`（Edge 实例的代理配置指向失效端口），别拿它判网络不通；`cdp.new_tab(url)` 新开的同页能正常加载（Mac 侧直连 `console.volcengine.com` 返回 200/302）。
- 订购订单：`/finance/order`，表格列 Order号 / 支付单号 / 商品名称 / 交易类型 / 状态 / 原价 / 应付 / 创建时间；默认 10 条/页，点 `.arco-pagination-item` 的页码翻页。
- 节省计划的现金支出口径来自订单：`AI统一节省计划-递减型-N元-1个月`，额度 N 元、原价约为额度的一半、再叠一笔约 8% 优惠（实测 200 元额度实付 99.80、300 元额度实付 138.00），等效额度成本 46~50%。
- 抵扣规则：抵扣明细逐行有「抵扣折扣 1.000000」「账单抵扣率 100%」= 1 元额度抵 1 元刊例原价；每行另记的「节省金额」= 被抵扣原价 × 8%，只是购买优惠的摊销展示，**不要与额度消耗相加**；「抵扣金额」是额度扣减额，不是现金。
- 月账单「原价」会把用量原价和套餐购买金额加在一起（例：712.52 = 用量 393.77 + 计划 250 + 生图 3.6 之类），拆开看，别把买套餐的钱算成用量。
- 交付口径写成四行：刊例原价 / 账单抵扣额 / 套餐额度消耗 / 真实现金（订单实付）。额度消耗与账单抵扣额对不上时（实测差 60.58 元）标未解释，别倒推平账。

## 4. 报告口径

- 先给「剩 ¥X（Y%）」，再给「每天约 ¥A，剩这么点约撑 N 小时，用完转按量原价」，最后才是一行为什么（哪个模型、什么活）。
- 用完前提醒一句是否续费/充值，把决定交给用户；别替他决定。
- **他直接问「要不要现在再买一档」时给明确结论，不只摆数字**：先报「剩 ¥X（Y%）+ 近三天日均额度消耗」，换算还能撑多久（例：剩 35.82、日均 ~100 额度 → 今晚见底），再给一句建议：现在买 / 买哪档 / 大概撑几天 / 不买就从今晚回按量原价。推荐口径：「一档一档往上买、额度递减多付不冤，别一次买大」。
- **读不到订阅页标签时的路**：`volc_savings_plan_watch.py` 报「失败：没有订阅页标签」是页面没开（或被关了），不是登录掉了——直接 `cdp.new_tab('https://console.volcengine.com/finance/saving-plan')`（完整模式）或 `/finance/instance/subscription` 开一个，等 10~15 秒再读 `document.body.innerText`，表格里的「当期剩余金额」就是余量。新开标签可能被跳到 `/finance/instance-manage`，在页内点「节省计划」菜单再读。`cdp` 模块里是 `Tab` 类（`cdp.Tab(ws_url.replace('127.0.0.1:9222','127.0.0.1:9223'))`），**没有** `cdp.CDP`。
- `volc_savings_plan_watch.py` 的 `INSTANCE_HINT` 写死了套餐名（例如「AI节省计划-递减型-200元」）。档位换掉（200→300）后正则匹配不到，cron 每天报「结构可能变了」；把 `INSTANCE_HINT` 改成实际「配置名称」再验证一次 `--json`。
