# Cardputer / ADV 社区固件地图

用户问“这板能干什么”时，先按这张表报**现成能刷的东西**，再谈自研。只看手上那版自研固件就下判断，会被当成“把设备说成垃圾”。

## 出厂固件到底有什么

M5Stack 出厂 UserDemo（`m5stack/M5Cardputer-UserDemo`）随批次略有差异，常见项：

- Wi-Fi 扫描（列 SSID + RSSI）
- 录音回放（麦克风 → 喇叭）
- ESP Chat（ESP-NOW 点对点，需另一台同固件设备）
- 红外发送（手工输码）
- Set WiFi、Timer、Pika Python REPL
- **Keyboard：把 Cardputer 当 USB / 蓝牙键盘用** —— 最被低估的一项，接电脑或手机即可用

实机照片（2025 批次 ADV）主界面只有三项：`Scan` / `Record` / `Chat`，选中靠方向键、回车进入、Esc 返回。这些都是**自检**，不是生产力；但要先承认它们证明了硬件全好。

## 社区清单（按星标，2026-11 实测）

**启动器 / 系统（最省事的入口）**

- `bmorcelli/Launcher` — **250+ 预编译 app**，手机浏览器点着装，不用编译不用插线；`bmorcelli.github.io/Launcher/catalog.html`
- `indecenti/NucleoOs` — 50+ 应用 + 浏览器里的网页桌面 + 离线 AI + GB/GG 模拟器
- `jblanked/Picoware` — 明确支持 ADV 的多端固件
- `echo-lalia/MicroHydra`、`RetiredWizard/PyDOS`、`beryllium-org/Micro` — MicroPython 类 OS
- `terremoth/awesome-m5stack-cardputer` — 总索引，找新项目从这里翻

**遥控（红外）**

- `geo-tp/Ultimate-Remote` — **3498 个遥控配置、636 个品牌**，支持 ADV；首推
- `VolosR/M5CardRemote`

**游戏**

- `geo-tp/Cardputer-Game-Station-Emulators` — NES/SNES/GB/GBC/MD/NGP/WonderSwan 十种主机
- `Logimancer/Cardputer-doom`、`iele/M5Cardputer-C64-Emulator`、`matthew-5pl/gb_cardputer`
- `acpayers-alt/raising-hell-cardputer`（电子宠物）、`genkigenki/hotspot-arcade-cardputer`

**音乐 / 媒体**

- `CHARL3X/GLIDE-Synth-Cardputer-ADV` — 可弹合成器（滑音）
- `urtubia/miniacid` — Acid 风小鼓机
- `m0rg0t/catputer` — ADV 专属离线 lo-fi 电台 + 像素猫
- `cyberwisk/M5Cardputer_WebRadio`、`bomberman30/AdvanceOS-for-cardputer`、`geo-tp/M5Cardputer-Audio-Stream-Server`

**AI**

- `dakshaymehta/cardputer-claude-os` — Claude Buddy(BLE) + Push-to-Claude 语音
- `bryant24hao/ClawPuter` — 像素宠物 + 语音对话
- `therezor/cardputer-ai` — 8M 参数小模型**完全离线**跑在板上

**无线电 / 传感 / 定位**

- `d4rkmen/plai` — ADV 上的 Meshtastic 节点；`Stachugit/MeshCore-Cardputer-ADV`
- **Cap LoRa-1262（SX1262 + GNSS）专用，刷前先看这三行**：`anton-vinogradov/meshtastic-adv`（键盘优先的 Meshtastic 客户端，专为 ADV + Cap LoRa-1262 写）、`zbruceli/meshcore_cardputer`（MeshCore，含独立 GUI）、`yuiseki/m5-cardputer-meshtastic-map`（叠离线矢量地图，看对方位置）
- `nongxl/SkyCompass_CardputerADV` — 天空罗盘，用 Cap LoRa-1262 的 GNSS 定位显示日月行星方位（中文项目，认星/户外好用）
- `marceld23/CommPuter`（离线 LoRa 地图 messenger）、`Lewis-Peter/cardputer-adv-firmware`（40 app，含 LoRa/GNSS）
- `Zeloksa/Cardputer-ADV-CSI-Radar`、`skizzophrenic/Cardputer-CSI-Human-Detector` — 用人体走动扰动 Wi-Fi CSI 做存在/动作检测
- `wisnc/stellar-map` — 星图

**工具**

- `aat440hz/SSHClient-M5Cardputer`、`TelnetClient-M5Cardputer`
- `VoidNoi/BadCard`（BadUSB / DuckyScript）、`BruceDevices/firmware`、`GhostESP-Revival/GhostESP`、`7h30th3r0n3/Evil-M5Project`
- `bmorcelli/io433` — 433 MHz 嗅探（**需外接射频模块**）

## Bruce 固件（多功能主力，认准官方仓 + 按板选包）

Bruce 是 Cardputer 系列最主流的多功能固件（WiFi/BLE/红外/RFID/BadUSB 等），官方仓已迁到 `BruceDevices/firmware`，Releases 发预编译整包。**按板选包，绝不混刷**：Cardputer/ADV 用 `Bruce-m5stack-cardputer*.bin`，StickS3 用 `Bruce-m5stack-sticks3*.bin`；两者板定义与分区不同，写错就是黑屏、要进下载模式救。

中文包按板不同、别张冠李戴：
- ADV：`sunshinexk/Bruce-Cardputer-zh`，版本跟官方主版本走（如 `Bruce-m5stack-cardputer-1.17-zh.bin` 对应 1.17-zh），release 附 SHA256。
- StickS3：`CNDDVP/Bruce-CN`，版本可能落后官方（如 `Bruce-CN-m5stack-sticks3.bin` 对应 1.16.1-cn），发布页未必给官方 SHA256——只能核字节数 + 本地哈希 + 写入回读一致，别宣称“官方校验通过”。

Bruce 运行时串口几乎不吐应用日志（被动读可能 0 字节），别拿串口判定起没起来，靠屏幕目视确认。整包写 0x0，`Hash of data verified` + 回读前 64 字节逐字节一致只证明写进去了，不代表菜单显示或功能可用——交付时把“写入成功”和“功能可用”分开讲。

## 与“小海豚”的差距（回答口径）

- **有**：红外发射（可配接收模块学码）、BadUSB、433/315 收发（接 Grove 射频模块，`io433`）
- **板载没有**：NFC/RFID、Sub-GHz 前端、蓝牙破解（只能扫）
- **插上 Cap 就补上两块**：`Cap CC1101 & NFC（U219）` = CC1101 收发 + ST25R3916 读写/模拟，配 `shlxz/CapLab`（Sub-GHz 抓包重放 + NFC 读写克隆）或 Bruce 的 ADV-Cap 适配版（`hacktherev/bruce-cardputer-adv-m5stack-cap-cc1101`、`techzt13/sentinel`）
- **官方 RF433 Unit 是现成的，不要自研**：`BruceDevices/firmware` 原生支持 `Unit RF433R`（SYN513R 收）与 `RF433T`（SYN115 发），录码/重放是菜单功能

结论一句话：**半个 Flipper**——红外与 BadUSB 开箱可用，433 加模块能用，NFC 要 U219 这块 Cap。滚动码（KeeLoq/HCS301）重放无效，这条对任何设备（含 Flipper）都成立，先讲明白再谈预期。

## 中文界面固件（用户看不懂英文，先过这一关）

社区固件九成只有英文。推荐前先分两类，别把英文包当成“能玩”。

**带真中文的（2026-11 实测可从 bin 里抽出上万条中文串）**

- `KyleBing/m5stack-cardputer-sparks` — ADV 专用自定义固件，界面确实全中文（bin 里能抽出一万条中文串），功能多（联网、词库、截图录制、IoT 控灯）。**但 v1.14 的 8 MB merged 整包在实测的 ADV 上刷完是彻底黑屏：无背光、无反应、不开机**，只能进下载模式重刷救回。中文诱人，但推荐顺序排在能开机的选择之后；要试它，先把“能救回来那版”的整包放手上。
- `Lewis-Peter/cardputer-adv-firmware` — 40 app 中文固件，硬件按 ADV 写（TCA8418 键盘、ST7789 240×135、8 MB 无 PSRAM），文档全中文。**只放源码、无 release 资产**，必须本地编：平台 pin `espressif32@7.0.1` + `framework-arduinoespressif32@3.20017.241212`、`board = esp32-s3-devkitc-1`、`board_build.partitions = max_app_8MB.csv`（单应用槽，app0 在 0x10000、size 0x7E0000）；`src/secrets.h.example`、`src/config_local.h.example` 必须先复制成非 `.example`（空值即可）才编得过。实测 app 3,693,841 字节、整包 3,759,744 字节，RAM 35.8%、Flash 44.7%。“一个固件装几十个功能且全中文”目前最靠谱的形态。
- `hansgao0422/Meshtastic-CardputerADV-CN` — Meshtastic 2.8.0 汉化，ADV 专用（factory.bin + littlefs.bin 两个资产）。**只刷 factory 时抽不到几条中文**，语言/字库大概率在 littlefs 里，界面可能仍是英文；要刷就把 littlefs 按对应分区一起写。
- `lichen79/xiaozhi-cardputer-adv` — 小智语音助手，中文对话，界面含简体/繁体选项，单 bin 写 0x0。

**验证一个 bin 到底有没有中文**（README 写 CN 不算证据）：`strings` 只出 ASCII，要按原始字节统计 UTF-8 三字节中文序列，并把能解码的串打出来看是不是界面文案：

```python
import re
d = open('x.bin','rb').read()
strs = re.findall(rb'(?:[\xe4-\xe9][\x80-\xbf]{2}){2,}', d)
print(len(strs), [s.decode('utf-8','ignore') for s in strs[:20]])
```

上万条 = 整套中文 UI；几百条 = 零散巧合或几个词；个位数 = 没汉化。同一招也能用来判断整包是不是那一版（配合 `d[0]==0xE9`、`d[0x10000]==0xE9` 的结构校验）。

**“为什么每次只能玩一个功能”的正确答法**：Flash 里同时只能驻一个固件，这是硬件事实，不存在“都塞进去”。想要开机菜单逐个选，就刷启动器/OS 类固件（Launcher、MicroHydra、NucleoOs、CardputerXL），它们本身是固件，app 在 SD 卡或内置——这才是“一机多选”的落地形态。注意 `szuszjan/cardputer-xl` v1.2 的 merged 包在 ADV 上实测刷完只有背光、画面全黑，同类的第三方 8 MB 融合整包也有直接写到彻底不亮的案例，推荐顺序统一排在实测能开机的选择之后；蓝屏或不亮都不等于板子坏，重刷已知能开局的那版即可盖回。

## 判断口径

1. 先答“社区已经有哪些成熟固件”，给名字 + 一句用途，别先讲限制。
2. 再答自研能补什么（要接服务器、要私有链路的部分）。
3. 最后才讲硬件上限（8 MB Flash、无 PSRAM、1.14" 240×135、键盘手感硬、ADV 红外只有发射）。
