# Health Auto Export（iPhone → 自建端点）

官方文档：`https://help.healthyapps.dev/en/health-auto-export/automations/`、`/automations/deep-link/`、`/automations/rest-api/`。

## 基本规则

- 目的地选 **REST API**：填一个 URL（自定义 `http://` 地址可以，不必 https）；可选自定义 header，写成 `键,值,键,值`（值里不能有逗号）。
- **一条自动化 = 一个 Data Type**：`healthMetrics`（所有指标或指定 metrics）、`workouts`、`symptoms`、`ecg`、`stateOfMind`、`cycleTracking`、`medications`。要「全部」至少建 `healthMetrics` 一条，其余按需各建一条。
- Date range（REST API 才有这些选项）：Default = 前一天 + 今天到运行时刻；Since Last Sync；Today；Yesterday；Previous 7 Days。**没有「全部历史」**——历史全量走健康 App「导出所有健康数据」得 `export.xml`（几百 MB 到 GB 级，不能走自动化）。
- Summarize Data：开 = 按时段聚合（`aggregatedata=true&interval=hours`）；关 = 逐条读数（更「完整」，体积大很多）。
- 格式选 JSON v2（`format=json&exportversion=v2`）。
- 自动化是否要付费订阅：**未核实**，以 App 内为准；要收费就改 iOS 快捷指令通道。
- 周期只是「最短间隔」，iOS 决定实际调度时刻（受后台限制）；不会精确每小时。

## 深链一键建自动化

`com.HealthExport://automation?` 后跟 URL 编码参数（`scripts/hae-deeplink.py` 生成）：

| 参数 | 值 |
|---|---|
| `url` | 完整 URL 编码的接收地址（含 token） |
| `name` | 自动化名字（URL 编码） |
| `enabled` | `true` 才自动跑；省略或 false = 建好后待用户在 App 里手动开 |
| `datatype` | `healthMetrics` 等 |
| `format` / `exportversion` | `json` / `v2` |
| `metrics` | 逗号分隔的精确指标名（带空格与大小写），省略 = 全部指标 |
| `period` | `none`(Default) / `lastsync` / `today` / `yesterday` / `previous7days` |
| `syncinterval` | `minutes` / `hours` / `days` / `weeks` |
| `syncquantity` | 正整数，默认 5 |
| `notifyonupdate` / `notifywhenrun` | 布尔，定时推建议 `false` 免通知刷屏 |
| `headers` | `键,值,键,值`，值内不能有逗号；空格 `%20`，`&` `%26` |

- 链接别太长：指标列表越全越长，超长会创建失败；用「省略 metrics」拿全部比列清单稳。
- 在微信里 custom scheme 不一定可点：让用户「复制整行到 Safari 地址栏打开」。
- 深链失败时给手动路径：Export → Automated → New Automation → REST API → URL → JSON → 全部指标 → Sync Frequency。

## 备用通道（免费、不装 App）

iOS 快捷指令：「查找健康样本」→「获取 URL 内容」POST 到接收端点（header 里带 token），可定时自动化触发；或在快捷指令里直接 `POST https://api.github.com/repos/<u>/<r>/dispatches`（`Authorization: Bearer <PAT>`，`{"event_type":"..."}`）+ GitHub Actions 写入。缺点是要在 iPhone 上手工建快捷指令，配置项多，不如 HAE 深链省事。

## 首次验收

建好后先在 App 里点一次 **Run Now**，看服务器 `ingest.log` 有 `post bytes=... pushed`、仓库 `health/raw/<日期>/` 出现 JSON；再确认定时自动跑（HAE 每天在后台跑几次，受 iOS 限制）。
