# Bruce 中文固件 + U219/CC1101（Cardputer ADV / StickS3）

用户两块板现在刷的都是 Bruce 中文第三方固件，不是自研包。Sub-1GHz 帽是官方 U219（CC1101 + ST25R3916 NFC）。这份是反复折腾后定下来的操作口径，照做，别每次重翻 Bruce 源码。

## 中文包来源（ADV / S3 绝不交叉刷）

- ADV（Cardputer）中文包：`sunshinexk/Bruce-Cardputer-zh` 的 `Bruce-m5stack-cardputer-1.17-zh.bin`。
- S3（StickS3）中文包：`CNDDVP/Bruce-CN` 的 `Bruce-CN-m5stack-sticks3.bin`；刷前 `erase_flash`，再 `write_flash --flash_mode dio --flash_size 8MB --flash_freq 80m 0x0`。
- 官方原版 Bruce 是英文菜单，中文来自这两个独立 fork。两块板 bin 互不通用，写反即黑屏：刷前必 `esptool --chip esp32s3 -p <port> chip_id` 对 MAC（ADV `b8:1f:3f:70:c4:68`，S3 `1c:e4:cb:65:e0:98`）。
- GitHub 直连大 bin 会被限速截断（文件大小一路变），用 `https://ghfast.top/https://github.com/<owner>/<repo>/releases/download/...` 镜像一次拿满，本地 + 刷机机两端核字节数和 SHA256。

## U219 / CC1101 引脚：板级预设已对，不用改

- Cardputer 板级预设：CS=5、GDO0/io0=15、SPI SCK=40 / MISO=39 / MOSI=14、SW0=13，与 U219 帽逐项对应。
- 曾查到通用默认 `CAP_CC1101_SS_PIN=-1` 差点以为要改引脚——那是通用默认值，不是这块板的预设，别被带偏。
- SD 卡配置文件是 `/brucePins.conf`：Bruce 认到 SD 卡就读它，没插/没挂载才回退机身。真要手写完整段要写全 `CC1101_Pins`（sck 40 / miso 39 / mosi 14 / cs 5 / io0 15 / io2 -1）。**用户担心改坏把卡内配置删了，反而回到干净默认（5/15）；重刷只写机身 flash、不覆盖 SD 卡，不用恢复这个文件。**

## 引脚定案依据与 SW1 驱动（2026-11-28 原理图+源码双源，别再重新查）

- 官方依据是 `docs.m5stack.com/en/cap/Cap_CC1101` 的 PinMap 两表 + 原理图 `SCH_Cap_CC1101_SCH_V0.3_20260528.pdf`：CC1101_CS=G5、CC1101_RF_SW0=G13、CC1101_G0(GDO0)=G15、SCLK=G40/MOSI=G14/MISO=G39；NFC（ST25R3916）CS=G6、IRQ=G4，共用同一组 SPI。**拿这套官方映射去仲裁一切第三方固件，别拿第三方固件互相对。**
- **SW1 不是 ESP32 的 GPIO**：U219 的两个 SP3T 开关（U4/U5，BGS13SN8E6327XTSA1）的 V1 端接 `CC1101_RF_SW1`，这条网络是 **CC1101 自己的 GDO2 引脚（pin 3）经 R4 330Ω** 过来的，不连 MCU；要强制高低只能写 CC1101 的 `IOCFG2` 寄存器（`0x2F`=GDO2 强制低、`0x6F`=强制高）。所以能写 CC1101 寄存器的固件就能切全部频段，不需要额外接线。
- Bruce 已实现三频段自动切换（`src/modules/rf/rf_utils.cpp:432-446` 的 `setMHZ` wrapper）：`band = freq<374 ? 0 : (freq<650.5 ? 1 : 2)` 分 315/433/868-915，SW0 按 band 拉电平、IOCFG2 按 band 写 0x2F/0x6F，10ms 结算延时；`Init()` 会重置 IOCFG2，所以每次设频都重写。
- **坑：`rf_jammer` 直接调 `ELECHOUSE_cc1101.setMHZ()` 绕过这个 wrapper，跨频段跳频时天线路径不跟着切**，结果是跨频段干扰收不到（Bruce 作者注释里自己写明）。修法是把 rf_jammer 也走 wrapper。真机若某频段收不到，先怀疑 SW0/SW1 组合（Bruce 注释提醒官方文档真值表曾与 M5 驱动不一致），别先怀疑射频硬件。
- **仲裁引脚矛盾的方法（可复用）**：原理图 PDF 用 `pypdf` 的 `extract_text(visitor_text=...)` 提取文字坐标，按 y 坐标对齐推连接关系（同一水平线上的网络名/元件脚就是一条网），再用固件源码里的显式引脚定义交叉验证——两源独立一致才算定案，单靠一方都别下结论。**别拿扁平文本的「同行相邻」当连接关系**：不传坐标的 `extract_text()` 会把同排的 `CC1101_G0` 和 `CC1101_RF_SW1` 挤在一行，看着像直连，据此就能把上面已坐实的 SW1 结论整个推翻——原理图文字没有空间信息，同行不等于同网。要改判只接受坐标对齐 + 源码寄存器行为双重交叉。

## RF 设置正确路径

- `RF 设置 → RF 模块 → M5 Cap`（`M5_RF_MODULE`，屏幕显示 `M5 Cap`），频率选 `433` / `433.92MHz`。
- 不要选 `CC1101`（那是 `CC1101_SPI_MODULE`，外接 SPI 模块用）；不要动 `RF TX 引脚` / `RF RX 引脚`。
- `M5 RF433T` 页（Groove U/W/Y、ADV 3/4）是**单引脚 433MHz 发射模块**的接线预设，不是 CC1101 Sub-1GHz 帽的路径，别在这里选。
- 主菜单进 `Radio Frequency (CC1101) → 扫描/复制 → RF SCAN COPY`。

## 怎么判定 CC1101 真的在工作（判据分三层）

1. 菜单出现 `CC1101` / `M5 Cap` —— 只说明驱动和板级选项存在，不等于芯片初始化成功。
2. 进到 `RF SCAN COPY`，显示 `433.920MHz AM` + `Waiting for a signal...` 且无报错 —— 芯片初始化成功、SPI 通信正常（初始化失败会直接报错、进不了扫描界面）；`Waiting for a signal...` 是正常待机等空中信号，附近无 433 设备就会一直停在这。
3. 扫到频率/地址/数据包/波形 —— 这才是接收功能真在工作的硬证据。没这一层别报「接收功能验证通过」。

## SD 卡素材补齐（sd_files 审计，2026-11-26）

官方 `github.com/BruceDevices/firmware` 的 `sd_files/` 只有 273 个文件 / 3.9 MB：themes(6)、infrared(219)、interpreter(24)、ssid_list.zip、portals(en/pt-br 各 5)、BadUSB(4)、nfc(2)、根目录散件。**没有 wordlists、没有 .sub、没有 bruce.conf、没有 telegram 脚本**，别只拉官方仓库就报补齐。缺口来源可用 `notyetaperson/T-files`（`wordlists/100k-most-used-passwords-NCSC.txt` 99840 行、`subghz/*.sub`）；T-files 的 `payloads/.../Telegram_*` 是 Linux 键盘记录/反弹壳，与 Bruce 无关且越界，不纳入。

三个必踩的路径坑：① `ssid_list.zip` 里才是 `ssid_list.txt`（15000 行），Karma 只读根目录 txt，不认 zip；② 当前主线 `karma_attack.cpp` 读 `/PortalTemplates/*.html`（根目录平铺），`custom_ir.cpp` 从 `/BruceIR` 起，`interpreter.cpp` 依次找 `/scripts`、`/BruceScripts`、`/BruceJS`——官方 sd_files 的 `portals/`、`infrared/`、`interpreter/` 布局旧版认、新版不认，两套目录都要放；③ `bruce.conf` 是 JSON（`config.h` 的 `filepath`），缺失字段回退默认，交付用 `bruce.conf.example`，真放 `/bruce.conf` 会覆盖设备现有设置。

现成落地产物在 `/opt/data/workspace/03_Research/设备/bruce_sd_素材包/`（571 文件，逐文件来源/SHA 见 `素材清单.csv`，审计见 `审计报告.md`）；先复用，别重新逐个下载。笔记工具会自动给包里 `.md` 加 YAML 头，清单的 SHA 要在文件全部落盘后重算并全量复核，否则会出现假的不一致。

## MIFARE 破解字典 keys.conf：默认只有 3 个 key，自己合并权威源

Bruce 破解 MIFARE Classic 先试内置 key、再试用户字典。内置只有 3 个（`FFFFFFFFFFFF`、`A0A1A2A3A4A5`、`D3F7D3F7D3F7`），远不够，必须补 `/BruceRFID/keys.conf`。

- 机制（`src/core/mifare_keys_manager.cpp`）：SD 优先、LittleFS 兜底、双向自动同步；每行一个 12 位**大写** HEX，`//` 与 `#` 是注释，`isValidHexKey` 严格卡 12 位——长度不足或小写直接忽略，生成时别用小写 hex。
- 从公开权威默认/常见密钥库合并去重，不要自己编：proxmark3 的 `client/dictionaries/mfc_default_keys.dic`、MifareClassicTool 的 `assets/key-files/extended-std.keys`、flipperzero-firmware 的 `nfc/assets/mf_classic_dict.nfc`。三源合并去重后约 2500 个唯一 key，覆盖默认/弱口令卡；真随机强密钥无效，那种只能走 MFKey32/Nested 嗅探（Bruce 源码有 `MFKey32v2`/`MFKey64`/`crypto1`/`ST25R3916._mifareAuth` 工具链，但要在真机上验，别只凭源码字符串报 L3）。
- 资源包按 Bruce **源码实际读取的目录**组织，不要只按官方 `sd_files/` 布局：红外 `/BruceIR/*.ir`、JS `/scripts`→`/BruceScripts`→`/BruceJS`、WiFi 字典 `/wordlists`、门户 `/PortalTemplates/*.html`、MIFARE `/BruceRFID/keys.conf`；同时保留官方原始目录做旧版兜底。

## NFC（ST25R3916）：Bruce 原生支持，别另找模块也别套 I2C 说法

- **Bruce 自带原生 ST25R3916 SPI 驱动**：`src/modules/rfid/ST25R3916.cpp`，按官方 U219 引脚（CS=6、IRQ=4，共用 SCLK=40/MOSI=14/MISO=39）走 SPI，不需要 PN532、不需要 I2C。配套 tag_o_matic 真机读过 NTAG215（135/135 页全满）。用户拿博主「小海豚能用 NFC、我的功能不能比他少」来要求时，先核 Bruce 这里已有的能力，别默认要重编小海豚或另买 PN532。
- **别把 I2C 版 ST25R3916 套到 U219**：M5Stack PaperMono 用同一颗 ST25R3916 但走 I²C（各种「@0x50 自动探测」说法的来源）；U219 是 SPI 形态，两者接线不同，面向 I2C 的「@0x50 支持」对 U219 无效。
- **启动日志出现 `ST25R_Pins` / `CC1101_Pins` 只证明配置存在**，不等于 NFC/433 功能验过；读卡、收发要真卡/真遥控器，agent 远程做不了。manifest 里 `functional_verified=false` 就不能标 L3，测试 verdict 只能到 INCOMPLETE。

## 串口/日志边界

- Bruce 正常运行默认不吐串口日志，被动读 5 秒 0 字节是预期，不据此判故障，也不能当初始化成功证据。
- 屏幕状态目前只能靠用户拍图、助手读图判定；远程串口拿不到硬件识别的硬证据，别把「读不到日志」说成「识别失败」或「识别成功」。

## WebUI 自启配置读哪份（2026-11-26 源码实证，别再踩）

- `main.cpp` 是 `bruceConfig.fromFile(setupSdCard())`；`BruceConfig::fromFile(checkFS=true)` 走 `getFsStorage(fs)`，该函数**优先 SD，没插/没挂载才回退 LittleFS**。所以把 `startupApp=WebUI`/`wifiAtStartup=1` 写进 LittleFS 的 `/bruce.conf` 再刷到 spiffs（`0x4f0000`），只要设备插着 SD 就**根本不被读取**——`BruceNet` AP 没出现不等于 WebUI 坏了。别再靠 LittleFS 配置验证自启。
- 真要验 WebUI 能否起：绕开 SD，改源码在 `fromFile` 后 `setStartupApp("WebUI")`/`setWifiAtStartup(1)` 重编刷机，或把正确 `bruce.conf` 放到 SD 上。原生接口 `/systeminfo`、`/getscreen`、`POST /cm`，AP 网关 `http://172.0.0.1`（不是 `192.168.4.1`）。
- 曾据一张 `Low RAM after WiFi SD first` 历史截图断言「WebUI 因内存不足起不来」，被用户当场纠正「有没有可能 WebUI 本身是好的、只是配置错了」——那结论没有真机证据。ADV 无 PSRAM，源码在 screen buffer / AsyncWebServer / mDNS / 文件列表处有 `psramFound()?ps_malloc:malloc` 降级，但那是源码降级，不是 WebUI 真跑起来的证据。判「起不来」必须有本次真机 AP/WebUI 回包，不靠截图和推断。

## 读屏/自动化通道现状（别假设串口能读）

- USB 口是 native CDC（`serialDevice=&USBserial`）：本机 ADV 上 `/dev/cu.usbmodem14201` 被动读、各 DTR/RTS 组合发 `info/free/screen` 全 0 字节，打开串口即 `dtr/rts=true` 触发 `rst:0x15 ... boot:0x23 (DOWNLOAD)`。运行态串口这条路在本机走不通，别据此判固件没起，也别泛化成「Bruce 没有 CLI」（wiki 和 `serialcmds.cpp` 里命令是有的）。
- 源码有标准 Nordic UART Service（`BLESerialService.cpp`：NUS UUID `6e40000{1,2,3}-b5a3-f393-e0a9-e50e24dcca9e`，广播名 `Bruce`），理论可做 CLI/读屏通道，但 BLE 非开机默认（要菜单开），未真机验证可用。
- 调试 Mac：macOS `12.7.6`，无 `brew`/`blueutil`，系统 Python 老；`python3 -m pip install --user --only-binary :all: bleak` 能装（1.1.1），但 SSH/launchd 跑 CoreBluetooth 都报 `Bluetooth device is turned off`——是 headless 访问不到，不是权限问题（12.7.6 无相关 TCC 项），别再让用户「给权限」。
