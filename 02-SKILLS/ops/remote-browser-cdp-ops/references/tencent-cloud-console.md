# 腾讯云控制台只读取数（轻量 Lighthouse 实测）

全程只用**已登录控制台的 tab** 里 `fetch`，不带 SecretId、不改任何配置。

## 实例身份（容器内直接读元数据）

`curl http://metadata.tencentyun.com/latest/meta-data/<key>` 可通：
- `instance-id` → `ins-xxxx`；`instance-name` → `lh-<appid>-lhins-<短id>`
- `placement/zone`（如 ap-beijing-7）、`placement/region`
- `instance/instance-type` → 底层机型（SA2.LARGE8 之类），**不是**轻量套餐名，别当套餐报
- 轻量实例 ID = `lhins-<instance-name 尾段>`；监控 `Dimensions` 里用的就是它。

## 控制台页面口令

- 实例列表 `console.cloud.tencent.com/lighthouse/instance/index?rid=1`；**直连 `detail?rid=1&id=lhins-xxx` 会被重定向回列表页**，要点列表里的实例名进去（进后 URL 形如 `detail?searchParams=rid%3D1&rid=8&id=lhins-xxx`）。
- 详情页 `document.body.innerText` 就有：套餐名（如「锐驰型实例」）、CPU/内存/系统盘、`流量包 无限流量（峰值带宽 - 200Mbps）`、到期时间。无限流量套餐没有月额度、也没有流量超量计费项。
- 费用中心：`/expense/bill/view?tab=overview` 月度总费用（未出账月也能看）；`tab=detail`（点「L3-明细账单」）逐行明细。
- 流量明细导出（`/expense/bill/dosageDownload`）只覆盖 CDN/VOD/COS 等，**不含轻量流量**。

## 监控：DescribeMonitorData

POST `https://console.cloud.tencent.com/cgi/capi?cmd=DescribeMonitorData&action=delegate&serviceType=lighthouse&secure=1&version=3&dictId=2486&sts=1&t=<ms>&uin=<uin>&ownerUin=<uin>&csrfCode=<抓到的码>`

Body：
```json
{"serviceType":"lighthouse","cmd":"DescribeMonitorData","regionId":"8","data":{"Namespace":"qce/cvm","MetricName":"wan_outtraffic","StartTime":"2026-11-01T00:00:00+08:00","EndTime":"2026-12-01T00:00:00+08:00","Period":3600,"Dimensions":"[{\"unInstanceId\":\"lhins-xxx\"}]","Version":"2020-03-24"}}
```

- 响应在 `data.data.Response.DataPoints`（JSON 字符串）→ `JSON.parse(...)[0].Points` 是数组，长度 = 区间小时数 + 1（末点是结束时刻）。
- 指标名：`wan_outtraffic` 公网出、`wan_intraffic` 公网入（单位 Mbps，峰值封顶就是套餐带宽如 200Mbps）；还有 `cpu_usage`、`mem_used`、`mem_usage`、`lan_outtraffic`、`lan_intraffic`、`lan_outpkg`、`lan_inpkg`、`wan_outpkg`、`tcp_curr_estab`。
## Period 语义（踩过大坑，先验后算）

- `Period=60`：返回该分钟内的均值（10s 采样均值）。**只有它是均值。**
- `Period=300` / `3600`：返回该周期内的**最大值**，不是均值。实测同一小时 60s 点均值 21.35 Mbps，而 `Period=3600` 返回 119.03，恰好等于该小时分钟点的最大值。
- 所以算流量必须逐日 `Period=60`（1440 点）：`GB = mean(Points) × 86400 ÷ 8 ÷ 1024`。拿小时点 `sum(值 × 3600)/8` 会放大约 8–10 倍，报出去的数字要作废重算。
- `Points` 里有 `null`（未开通/无数据），要 `[v for v in pts if v is not None]` 再算，并记下第一个/最后一个非空点来标真实覆盖时间。早期按 `Period=86400` 查常得 0 个有效点；`Period=60` 能取到实例开通后至今的逐分钟数据（实测 30+ 天前仍可取）。

## 云监控 vs 主机计数器的系统性偏差

在 9 天对齐样本（主机 `sar -n DEV` 的 eth0 日累计 vs 云监控 60s 均值日积分）里，云监控入向高 2.4 倍、出向高 2.0 倍，逐日稳定；开机后 66 分钟的 `/proc/net/dev` 交叉验证同样约 2.1–2.4 倍。报「多少 GB」时以主机计数器为准，并把云监控口径同时列出与标注「偏高约 2 倍」。差异原因现有数据判不了，标未知，别编。
- 实例开通前全是 `null`；不是「数据过期」。查开通时间可看账单（新购那条的 billDay）。
- 直接拼 URL 拿结果会 401/redirect，必须从页面 `fetch` 带 cookie；`csrfCode` 同一个会话内可复用。

## 账单：resourcebillv2 getResourceDetail

POST `https://buy.cloud.tencent.com/cgi/v2/resourcebillv2?action=getResourceDetail&t=<ms>&uin=<uin>&csrfCode=<码>&lifeId=<抓到的>&_pn=%2Fexpense%2Fbill%2Fview&reqSeqId=<任意>&regionId=8`
Content-Type: `application/x-www-form-urlencoded`

Body（form）：`payerUin=<uin>&childUin=<uin>&pageSize=1000&pageNo=1&beginTime=YYYY-MM-01+00%3A00%3A00&endTime=YYYY-MM-DD+23%3A59%3A59&serviceName=feeCenter&conditions%5BhideFreeCost%5D=0&conditions%5BbeginBillDay%5D=YYYY-MM-01&conditions%5BbeyondBillDay%5D=YYYY-MM-DD&needRecordNum=1&needConditionValueCache=1&conditions%5Berror%5D=false`

- `data.detail[]` 关键字段：`billDay`、`businessCode`（`p_lighthouse`＝轻量应用服务器；`p_lmp`＝TokenHub 等）、`componentCodeName`、`itemCodeName`、`usedAmount`、`usedAmountUnit`、`realTotalCost`、`payModeName`、`actionTypeName`、`resourceId`。
- `pageSize` 实际上限 1000：一个月的账单里别的产品记录可能上千条，轻量那几行会落到 **pageNo=2**，两页都翻并按 `businessCode` 过滤。
- 轻量套餐费用拆三行：`系统盘`＋`流量包`（如 200Mbps 带宽）＋`运算组件`；没有「流量超量」「优选流量包」行就说明期间没有超额流量费用。
- 想确认这台机器哪天开通的：翻最早有 `p_lighthouse` 记录的月份，新购行的 `billDay` 即开通日。

## 已登录态复用

登录态存在 chrome 的 user-data-dir 里（见 SKILL.md 常驻 Chromium 一节）。从 `about:blank` 或别的 tab 直接 `Page.navigate` 到控制台 URL 即可；登录成功判据：页面正文出现「选博」「主账号」等账号字样且 URL 不在 login 域。
