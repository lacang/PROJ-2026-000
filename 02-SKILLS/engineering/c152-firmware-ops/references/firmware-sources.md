# C152（M5Stack StopWatch / 微雪 1.75C）已知固件来源

自写固件交互迟迟不可用时的退路：先刷基线确认硬件与触摸正常，再逐项加功能。

## 先分清硬件版本，别混刷

- M5Stack StopWatch（SKU C152）：社区资料写触摸 IC 为 CST820B，M5Unified 管理，分区 app0@0x10000。
- 微雪 ESP32-S3-Touch-AMOLED-1.75C：触摸 IC 为 CST9217；v1.0.2 把 `LCD_RESET` 从 GPIO2 改到 GPIO1。
- 两者屏幕/触摸型号和引脚不同，固件不能盲目互刷。刷错表现为屏幕黑或触摸无反应。

## 原厂固件（首选基线）

- **不要再找 `flore2003/m5-stopwatch` 的 `backups/factory-full-16MB.bin`**：仓库里只有 `factory-full-16MB.bin.sha256`，没有 bin 本体，直接下载 404。本地那个校验值文件同样没有对应镜像，别拿它确认什么。
- **原厂固件的可靠来源是 M5Burner 公开 API + 官方 CDN**（无需 GUI、无需登录）：
  1. 列固件：`https://burner.m5stack.com/api/v1/firmwares?search=stopwatch&pageSize=100`，rows 里按 `sourceType=OFFICIAL` + `supportedDevices[].deviceCode=STOPWATCH` 筛。官方固件叫 **StopWatch User Demo**，`firmwareId=1897200000000000047`。
  2. 列版本：`https://burner.m5stack.com/api/v1/firmwares/{firmwareId}/versions`（公开返回，含 `binFileName`）。`/api/v1/versions/{versionId}` 要登录、返回 401，别用。
  3. CDN 直链：`https://m5burner-cdn.m5stack.com/firmware/{binFileName}`。**哈希命名的文件能 200**（v0.5 的 `6ea670900726398df06ab72c2915db3e.bin`，3.85MB，是从 0x0 起的完整镜像：头部 `e9 03 02`、0x8000 有分区表 magic `aa 50`、IDF v5.5.4）；描述性命名的（如 `C152-StopWatch-UserDemo-V1.0-Di-20261127_0x0.bin`）拼各种路径都 404——优先下哈希命名的版本，别在最新版的直链上耗时间。
  4. 下载后 `sha256sum` 存档，scp 到 Mac `/tmp/c152flash/` 再刷。
- 完整镜像从 0x0 起按 128KB 分段写（3.85MB ≈ 30 段），沿用 SKILL.md 里的分段+重试+进度续刷法；不要整包硬写。

## 官方教程列出的固件（M5Stack StopWatch 文档页 docs.m5stack.com/en/core/StopWatch）

UiFlow2、Arduino IDE、**Xiaozhi 小智 AI 语音助手**（经 M5Burner 刷，需配服务器/说话，对应「服务器对话」类需求）、出厂固件使用教程、GeaStack 固件移植。

## 其他社区固件（按需求挑）

- `sindney/m5stack_toys/stopwatch_multiverse`：四 App launcher（秒表/水平仪/Badge/USB Drive），**屏幕轻点进聚焦 App、A+B 返回**，Arduino + M5Unified，最贴近「碰屏进 App」需求；注意它用的是 CST820B。
- `jacobe603/m5stack-stopwatch-reference`：硬件验证过的多 App 固件，但明确「Touch never opens an app; that stays a button」，进 App 靠实体键，不满足碰屏进 App。
- 微雪官方 releases（`waveshareteam/ESP32-S3-Touch-AMOLED-1.75C/releases`）：LVGL demo v9、esp-brookesia 等 combined zip；注意 v1.0.2 标注实机验证未完成、仍是 draft，优先用 v1.0.1 附件里的 factory recovery。

## 判断顺序

1. 硬件版本对不对（CST820B vs CST9217、LCD_RESET 引脚）。
2. 优先从 M5Burner API/CDN 拿官方 StopWatch User Demo 整包刷基线；别去找 flore 的 16MB dump（只有校验文件、无本体）。
3. 基线正常后再选带目标功能的社区固件；仍不行才考虑在可用基线上改源码。
