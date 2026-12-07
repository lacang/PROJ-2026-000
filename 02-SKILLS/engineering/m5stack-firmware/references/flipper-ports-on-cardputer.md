# Cardputer ADV 刷 Flipper Zero 移植固件

## “小海豚”就是 Flipper Zero

Flipper Zero 的 logo 是一只海豚，国内社区口语叫“小海豚”。用户说“刷了个小海豚”，指的是把 Flipper 固件刷进 Cardputer，**不是另买了一个硬件**。先把这个理解掰正，再谈能干什么——用户很可能以为那是一块新设备。

## 在维护的几个移植项目

| 项目 | 特点 |
|---|---|
| `ElicoftZ/Flipper-Zero-meets-M5Stack-Cardputer` | 当前首选。README 分 `cardputer` / `cardputer_adv` 两种 board，ADV 有专用合并包；1.16P1 的 `Flipper-cardputer_adv-merged.bin` 为 **2.96MB**，从 0x0 整片烧 |
| `pinchepasta/mostly-a-Flipper` | 备选。Flipper 固件本体移植，兼容 QFlipper 与 M5Launcher |
| `rgomez31UAQ/Flipper-Zero_Cardputer_Firmware` | 同上，README 带设备能力对照表 |
| `JulesHerve/CardputerZero` | Flipper 风格多功能固件，专为 Cap CC1101 & NFC 写 |
| `GeneralDussDuss/POSEIDON` | 键盘优先的渗透固件，宠物叫 Argus 不是海豚 |

都只支持 Cardputer / Cardputer ADV（部分项目还支持 CM0 版 CardputerZero）。

**许可证要先看再推荐**：ElicoftZ / pinchepasta / 已归档的上游 `Sor3nt/Flipper-Zero-ESP32-Port`（2026-11-23 归档）**三个仓库根目录都没有 LICENSE 文件**，GitHub 默认“无许可=保留所有权利”，技术上不允许再分发/修改，且上游 Flipper 固件是 GPLv3 也没被带进来，许可状态是灰的。自己刷没问题，但不能当“可分发固件”打包给用户或挂公网下载页；交付前把这条讲清。

## ADV 上能不能跟 Bruce 双系统共存

不能按“两套都刷进去、开机选”来承诺，原因是字节数不够，不是思路不行：

- ADV 是 ESP32-S3FN8，**8MB Flash、无 PSRAM**（官方规格；两套固件源码都不开 SPIRAM）。
- Bruce 1.17 的 cardputer 包 4.35MB，分区表 `custom_8Mb.csv` 是 nvs + factory 4.875MB + **spiffs 3MB** + coredump，没有 otadata/ota_0/ota_1；源码里 `esp_ota`、`Update.begin` 均 0 命中，**Bruce 不能自刷写、不能切分区**。
- Flipper 移植版的 ADV 配置是 `partitions_singleapp_large.csv`（factory 6MB、无 dual-boot），sdkconfig 里注释直接写明 “8 MB flash and no dual-boot”。
- 两套 app（4.35 + 2.96MB）+ 100KB 引导/分区 + Bruce 的 3MB LittleFS ≈ **10.4MB > 8MB**，放不下。

仓库里确实有 `partitions_multiboot.csv`，但那是给 **16MB** 板（LilyGo T-Embed CC1101）的：ota_0 5MB(Flipper) + ota_1 5MB(Bruce) + spiffs 5.75MB，用 `esp_ota_set_boot_partition()` 切换、两边菜单互设入口。要参考双系统实现就读它。

8MB 双驻留的实测边界（2026-11-28）：两个 OTA 槽的物理上限是每槽 0x3F0000 = 3.9375MB（系统区 128KB 后零余量平分）。`04HM4N/flipper-bruce-dualboot-cardputerADV` 已在 8MB 真机做出双驻留（Flipper 2.86MB + **精简版** Bruce 3.91MB，整包 7.38MB，真机验证过），但官方 Bruce 4.35MB 放不进 3.94MB 槽，且**必须 DIO 刷**（QIO 会让二级 bootloader 挂死、1.2s 反复 WDT 复位黑屏）。结论口径：**“管理多个固件”= SD 卡存 bin + manifest 登记 + 按需烧录；“同时驻留”8MB 上最多两个且每个 ≤3.94MB，官方镜像都不满足。** 正路是 M5Launcher（动态 OTA 槽 + SD 卡当仓库，原生支持 ADV），已装之间重启秒切、不重烧。

## 刷之前必须准备 SD 卡

FAT32 格式化的 microSD，**固件配套的 `sd.zip` 要解压到卡的根目录**。没有这个包，很多菜单项直接报错或空白——不是刷坏了，是缺资源。

## 射频能力取决于模块，不在固件里

ADV 板载只有 WiFi/BLE 和红外发射。Sub-GHz（433/315 抄遥控器、重放）和 NFC 都要插 Cap CC1101（U219）。光刷固件能玩的只有：红外遥控、BadUSB（键盘注入）、WiFi 扫描类、SD 卡里的小应用。

## 小海豚移植版的 NFC：当前 fork 接不上 U219，别盲目开编

用户会拿博主「小海豚能用 NFC、我的功能不能比他少」来压任务。动手前先分清三件事，别一上来就编：

- **先分清硬件形态**：U219（Cap CC1101 & NFC for Cardputer Adv）里的 ST25R3916 走 **SPI**（CS=6、IRQ=4，共用 SCLK=40/MOSI=14/MISO=39，官方 docs + 原理图坐实）。**M5Stack 另一款 PaperMono 用的是同一颗 ST25R3916 但走 I²C**——接口接法是唯一区别。所以凡写着「ST25R3916 @0x50 I2C 自动探测」的固件/文档，指的是 I2C 那个硬件形态，**不能套到 U219 的 SPI 接线**；把两者当成同一颗芯片的两种配置，是整套误会之源。
- **README 声称支持 ≠ bin 真做了**：ElicoftZ fork 的 `Beta_Firmware/README.md` 写「ST25R3916@0x50 可插拔 I2C 后端、自动探测 PN532@0x24 / ST25R3916@0x50」，但当前源码 `components/furi_hal/furi_hal_nfc.c` 只有 PN532 over I2C（Grove SCL=1/SDA=2、板级默认 0x28）的实现，`0x50` 命中的是 ISO14443 协议字节与 HALT 命令，**不是芯片地址**。判「支持哪颗芯片、走什么接口」读源码里的驱动文件和接口名，不读 README 一句话；README 描述的 pluggable 后端可能根本不在这个源码快照里。
- **上游 Flipper 原版不能直接搬**：`flipperdevices/flipperzero-firmware` 的 `furi_hal_nfc.c` 是 **STM32 HAL**（ST25R3916 走 STM32 的 SPI 驱动），跟 ESP32 移植版的 HAL 不同，直接替换编译不过。要从 Beta / Espressif 侧的 ESP32 实现入手，别做「把上游原版拷进来」这种无效劳动。
- **博主的 NFC 到底用什么硬件没坐实**：逐字稿/画面提到 MFKey32、本机破解、密钥这类菜单，但没有证据表明博主用的就是 U219——很可能他插的是 Grove 口 I2C 的 PN532/NFC 模块。要先向他核实硬件与固件版本，别默认「他能用＝我这套 U219 也能用」。
- **先查 Bruce 已有的能力再决定要不要编**：Bruce 自带原生 ST25R3916 SPI 驱动（`src/modules/rfid/ST25R3916.cpp`）与 tag_o_matic（NTAG215 读卡，真机 135/135 页验过），走的就是 U219 的 SPI。用户要「NFC 功能不比博主少」时先确认 Bruce 已经覆盖哪些，避免为了一个手上已有的能力去重编小海豚。详见 `bruce-cn-firmware-cc1101.md`。

## Cap CC1101 的坑

- **只有一个 Cap 插槽**，插了 CC1101 就插不了 Cap LoRa-1262，两者互斥。
- **频段切换要固件实现**：315/433/868/915 四个频段靠 G13（ADV）当 SW0、CC1101 的 GDO2 当 SW1 组合切换。移植固件没写这段就只能用一个固定频段。M5Stack 官方发了切换例子，第三方固件跟进有先后——推荐前先看目标固件的 issue / README 有没有提频段切换。
- **Flipper 移植三仓的 CC1101 引脚整体错位，别指望它在 ADV 上射频能通**：它们把官方 CS=5 当成了 GDO0、把官方 SW0=13 当成了 CS，且完全没有 SW0 控制（对照官方 PinMap，`bruce-cn-firmware-cc1101.md` 里有定案依据）——这正是它们 README 写「ADV 的 SubGHz/NFC/nRF24 是 early bring-up、未做硬件验证」的真正原因，不是硬件问题。要用它的射频必须先改 `board_m5stack_cardputer_adv.h` 的 CSN/GDO0 并补 SW0 控制，还得处理 SPI3 与 SD 共线的锁。
- **第三方 CC1101 模块顶不了**：Cap 口是 14 针专用总线，淘宝裸模块是排针或 Grove，飞线也不匹配固件引脚定义。

## Mac 侧准备（用户不想装环境时）

ESP32-S3 走原生 USB-CDC，macOS 12 免驱，插上就出 `/dev/cu.usbmodem*`；设备没插时列表为空是正常现象，别据此说“串口驱动有问题”。最小工具链一条命令：`python3 -m pip install --user esptool`，验证 `python3 -m esptool version`（2015 Intel Mac + 系统 Python 3.9 实测可装 4.7.0）。要图形化刷机或跑 OTA 再谈 PlatformIO / ESP-IDF，别一上来给 2015 机器装 1GB 工具链。

## 合规

Sub-GHz 发射受《无线电管理条例》管，433 ISM 限 10 mW。自己家里扫自己的设备可以，碰别人的门禁、卷帘门、车不做。
