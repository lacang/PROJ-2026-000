---
title: 腾讯云账单全产品取数（capi 直调，含服务器/硬盘/带宽/对象存储/TokenHub）
type: reference
topic: 腾讯云费用中心逐笔账单 API：cookie+csrf 直调 capi，汇总+明细分页，ComponentSet 才是钱
---

# 腾讯云账单：全部产品逐笔取数

## 何时用

用户要「腾讯云服务器、硬盘这些花出去的钱」并入总账，或要腾讯云某月的产品/按天明细与现金支出。控制台页面（`console.cloud.tencent.com/expense/*`）只适合看总览，**逐笔金额要调 capi 接口**，不要靠翻页抓文本。

## 1. 前置：登录态与凭据

- 必须先让页面处于已登录状态（`console.cloud.tencent.com/expense/overview` 能读到正文、URL 不含 `login`）。腾讯云登录是会话型，重启浏览器会被踢回登录页。
- 登录页有拖曳/图片选择验证码，脚本硬磕通过率低且耗时；**要么用户自己登一次，要么用账号密码走到验证码就停手让用户点那一下**，别在验证码上耗十几轮。
- 取数需要两样：**全量 tencent cookie** 和页面资源里的 **csrfCode**。
  - cookie：CDP `Network.getAllCookies`，过滤 domain 含 `tencent` / `qq.com` 的条目，拼成 `k=v; k=v`。
  - csrfCode：`performance.getEntriesByType('resource')` 里取 URL 正则 `csrfCode=(\d+)`；cookie 里的 `qcmainCSRFToken`（12 位）**不是**它，拿它调会报 CSRF 失败。
  - 两者都是凭据：写 `/opt/data/cache/scratch/`，权限 600，不进 git、不回显、不在报告里出现。

## 2. 接口形状（不按这个包就报参数错）

```
POST https://console.cloud.tencent.com/cgi/capi
  ?cmd=<Action>&action=delegate&serviceType=billing&secure=1&version=3
  &dictId=2343&sts=1&t=<ms>&uin=<uin>&ownerUin=<uin>&csrfCode=<csrf>
Header: Cookie: <全量 cookie>; Content-Type: application/json
Body: {"serviceType":"billing","cmd":"<Action>","data":{"Version":"2018-07-09", ...} ,"regionId":1}
```

- 响应套三层：`r['code']==0`，数据在 `r['data']['data']['Response']`。
- 报错对照：`code:4 action error` / `code:1216 不合法的云 API 类型` = body 没包 `serviceType/cmd/data`；`code:9 验证CSRF失败` = csrfCode 错或没带。
- 已封装：`/opt/data/scripts/tc_capi.py`（`call(cmd, data, version, service)`，自己读 cookie/csrf 文件）。
- uin 从页面正文（账号信息）或 `qcloud_uid` cookie 取，本次实测形如 12 位数字。

## 3. 两个 Action

### DescribeBillSummaryByProduct（月汇总，产品级）

- `data`: `{"BeginTime":"YYYY-MM","EndTime":"YYYY-MM","Version":"2018-07-09"}`，**只能同月**，跨月报「暂不支持跨月查询」→ 逐月循环。
- 返回每个产品的 `RealTotalCost`（原价）与 `CashPayAmount`（现金）以及 `BusinessCodeName`。
- 会对 2025-01 往前逐月探测：没有消费的月份返回空/0，可以拿它确认账号有账单的起点（实测只有 11、12 两个月有数）。
- 返回里会多一行「月度计费精度差异」（几分钱）——是四舍五入，列为差异项，**当产品报会让人迷糊**。

### DescribeBillDetail（逐笔明细）

- `data`: `{"BeginTime":"YYYY-MM-DD HH:MM:SS","EndTime":"YYYY-MM-DD HH:MM:SS","Limit":300,"Offset":N,"NeedRecordNum":1}`。时间格式错会报 `invalid parameter value #BeginTime #EndTime`；单页上限 300。
- `Response.Total` 给总条数（实测 12 月 3027 条），`DetailSet` 是本页；循环 `Offset += len(DetailSet)` 到 `Total`。3000+ 条要跑一两分钟，放后台进程 + 完成通知，别在主会话里干等。
- **单行没有金额**：行级 `RealTotalCost`/`CashPayAmount` 是 `None`。钱在 `ComponentSet[]` 里，每条有 `ComponentCodeName`、`ItemCodeName`、`SinglePrice`、`TimeSpan`/`TimeUnitName`、`Discount`、`Cost`、`RealCost`、`CashPayAmount`、`VoucherPayAmount`。**聚合一律加 ComponentSet**（`Cost`=原价，`CashPayAmount`=现金）。
- 有用列：`BusinessCodeName`（产品大类）、`ProductCodeName`（规格）、`ResourceName`/`ResourceId`、`ActionTypeName`（包年包月新购/续费/配置变更）、`FeeBeginTime`、`BillDay`、`BillMonth`；`BillDay` 与 `FeeBeginTime` 可能不同天，按天表用 `BillDay`。

## 4. 腾讯云成本构成（读表时先认得这些）

- 轻量应用服务器是**套餐打包**：一台 锐驰型 4核8G/120G 的月费 = 运算组件 + 系统盘（SSD 云硬盘）+ 流量包 三个 Component 相加（实测 110.40 + 27.60 + 92.00 = 230.00）。**「硬盘/带宽」通常已含在套餐里，要按 Component 拆出来报，不是另有一个「云硬盘」产品**；只有后加的数据盘（`轻量应用服务器-云硬盘`，独立 ResourceId）是单独一笔。
- 配置变更（升配）是单独一行，`TimeSpan` 是剩余月数的小数（如 0.870968 月），金额是补差（新价−旧价按剩余比例），别当成第二次购买。
- TokenHub 单独一个 `BusinessCodeName`，部分月份有折扣（原价与现金不同），逐月看两列别只看一列。
- 对象存储可以是 `轻量对象存储（Lighthouse版）` 套餐包，被代金券全额抵扣时现金 0、原价不为 0。
- 明细聚合与月汇总 API 可能差 0.01（分位舍入）。**报告里只用明细合计一个数**，总数=月合计=表内行之和必须自洽。

## 5. 并入全成本总账

- 现金列 = 各产品 `CashPayAmount` 之和；原价列 = `Cost` 之和。按 产品 / 月 / 日 三种聚合一次算完再写表。
- 与火山、DeepSeek 拼总账时单独列出「未对平/未解释」项（额度和票面抵扣差、套餐剩余未花额度、舍入差异），不硬凑平。
- 报告骨架见 `spend-attribution.md` 第 9 节。
