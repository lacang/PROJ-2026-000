# ADV / Stamp-S3A：Boot 模式、Download 模式与远程烧录硬件

由 M5Stack 官方原理图 + Espressif 官方文档交叉核出的硬事实，回答「能否不靠人工按 G0 远程进 ROM 下载模式」。这是只读取证结论，不等于实测刷机通过。

## 结论
当前 Cardputer ADV（Stamp-S3A）**无法纯软件远程进入 ROM Download Mode**。原生 USB Serial/JTAG 没有 USB-UART 桥片，板上没有把 DTR/RTS 接到 GPIO0/EN 的自动下载电路；进 ROM 下载的唯一条件是复位瞬间 GPIO0 为低，纯软件做不到。要么物理按 G0+EN，要么外加硬件拉这两根线，要么未来改造 OTA。

## 官方原理图引脚追踪
证据：M5Stack OSS 官方 PDF `Sch_M5CardputerAdv_v1.0_*.pdf`、`Sch_StampS3_v0.3.3.pdf`；网标 `NLG0`、`NLESP0EN`、`NLUSB0D0N/P`、`NLUSB0DU0N/P`。

- **G0 / BOOT**：Stamp-S3A `U1 pin5`、模块座 `M1 pin20 = G0/Boot`。载板 BTN2 → G0，10k 上拉（R18），另加 D1 ESD；无晶体管、无 DTR。
- **EN / CHIP_PU**：Stamp-S3A `U1 pin4 = ESP_EN`，10k 上拉（R7）+ 1µF 到 GND；载板 BTN1 → EN，10k 上拉（R15）。除按键外无其它控制。
- **USB D+/D-**：`U1 pin25 = GPIO19`、`pin26 = GPIO20`，经 D3/D4 ESD 与 L5 共模电感直连 J2 USB-C。**无 CH340/CP210x/FTDI 桥片**。
- **G3 不是 RESET**：官方图上 G3 = `P1-3 → M1-3` 普通 GPIO3；EN 独立 `P2-7 → M1-22`；无 RESET 标号。G3 既不接 EN 也不接 G0。
- **电源**：SW1 经 R9 控 Q3 栅极，Q2/Q3 为 BAT+ → VBAT_IN 的 P 沟道 MOSFET；U3 CN809J 为 USB 理想二极管控制器。

## USB 类型与 DTR/RTS
- 【实测】插线枚举为 `VID:PID 0x303a:0x1001`、产品名 `Espressif ESP32-S3-DevKitC-1-N8` = 原生 USB Serial/JTAG，不是桥接。
- 【源码】`CONFIG_USJ_ENABLE_USB_SERIAL_JTAG=y`、`CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y`、`CONFIG_ESP_CONSOLE_USB_CDC is not set`。
- 【官方文档】esptool 自动复位依赖 DTR/RTS 接 GPIO0/EN；无桥片、无这些线就无法自动进下载，GPIO46 须浮空或低。原生 USB flashing 不支持自动下载时，官方要求手动按住 BOOT(G0) → 复位 EN → 松开 BOOT。
- 判「自动下载有没有」用官方原理图和 esptool 文档，不用一次串口静默或一次探测失败。

## 四种方案
1. **纯软件**：不可行。没有物理拉 G0/EN 的通路。
2. **人按按键**（现行）：电源 OFF → 按住 G0 → 插 Type-C → 松 G0。可靠，但要人在场。
3. **外部 MOSFET/光耦**（最低成本无人值守）：工程上可行（理论，未实测）。两颗开漏 N-MOSFET：漏极分别接 G0 与 EN（载板 P2 排针），源极共地，栅极各串约 100Ω 由控制器驱动。时序：先拉低 G0 → 拉低 EN ≥100ms → 松 EN → 松 G0 → ROM 进下载。安全约束：只开漏拉低、绝不主动输出高（G0/EN 板内已有 10k 上拉）；必须与板共地；栅极限流；上电瞬间别让 GPIO46 被拉高。光耦替代时选低速型、输出侧开漏到板地。
4. **OTA 改造**：工程量最大。当前 `partitions_singleapp_large.csv` 单 factory，无 ota_0/ota_1/otadata，`CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE is not set`。要 OTA 必须重设分区（8MB 双槽各约 3.9MB、零余量）、改 bootloader、加回滚与升级安全策略。工程里的 `partitions_multiboot.csv` 是 16MB LilyGo T-Embed 参考，不可直接套到 8MB ADV。

## 远程电源 OFF/ON
SW1/Q3 控的是电池到 VBAT_IN 的路径，USB 插入走 U3 理想二极管。远程断电需外加电源控制（MOSFET 串进供电路径或等效 SW1 节点），未实测；`M5.Power.powerOff()` 无唤醒源，软件关机后唤不醒。

## 分析官方原理图 PDF 的做法
M5Stack 原理图 PDF 在 OSS（`m5stack-doc.oss-cn-shenzhen.aliyuncs.com`）。容器里常无 `pdftotext`/poppler：用 `pypdf` 抽文本拿网标，用 `pymupdf` 把页渲染成 PNG（`pip install -i https://pypi.tuna.tsinghua.edu.cn/simple pymupdf`）；大图直接送 `vision_analyze` 会超时，先裁剪/缩小到局部（电源区、按键区、排针区）再分析。第三方硬件分析只作旁证，结论以官方 PDF + Espressif 官方文档为准。

## 证据等级
原理图/官方文档 = 【源码】【文档】；VID/PID 与源码配置 = 【实测】【源码】；MOSFET/光耦接线、远程电源、OTA 改造 = 【推断】，未接线未实测，不可写成已验证。
