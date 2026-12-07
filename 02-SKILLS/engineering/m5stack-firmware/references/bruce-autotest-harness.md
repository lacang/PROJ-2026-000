# Bruce 设备一条指令全自动调试（容器 + Mac 代理）

复用入口：`/opt/data/scripts/bruce_autotest.py`（容器侧编排）、`/opt/data/scripts/bruce_mac_agent.py`（下发到 Mac 执行串口/esptool 原子操作）。报告落在 `/opt/data/bruce_diag/`，经宿主 nginx `/bruce/` + 既有 vault 口令查看。

## 为什么是这个结构

串口物理上在 Mac 上（`/dev/cu.usbmodem*`），容器里够不着。别在容器里装 USB 透传或重造 ssh 通道——`~/.ssh/config` 里 `Host mac` 已经用 2222 反向隧道 + ProxyCommand 打通，免密可用。Mac 上**已有** esptool 4.7.0 与 pyserial 3.5，别再 `pip install`。

一条命令跑完整套：
```bash
python3 /opt/data/scripts/bruce_autotest.py all --bin <整包.bin> --webui --publish
```
流程：下发代理 → `detect`（glob + `esptool chip_id`）→ `scp bin` → `write_flash --verify 0x0` → 等 6 s 重启 → `probe`（串口命令读屏）→ `readlog` → 可选 WebUI → 生成 JSON/HTML 报告 → 发布。

## Bruce 读屏：用内置串口命令，不刷调试固件

来源（已逐条核过源码/文档，不是猜）：
- Wiki `controlling-device/serial`：Bruce 接受串口命令，115200 / 8N1 / 无流控；命令含 `info, settings, screen, free, uptime, i2c scan, storage list/read, webui, loader, nav…`；可用 `curl -XPOST http://bruce.local/cm -d "cmnd=..."`.
- Wiki `controlling-device/headless-mode`：`wifi add <ssid> <pass>` → `webui` → `info` 看 IP。
- Wiki `controlling-device/webui`：WebUI 默认 `admin / bruce`；Navigator 可看屏、按钮可控方向/确认/返回。
- 源码 `src/core/serialcmds.cpp`：`readStringUntil('\n')` 行式命令，回显 `COMMAND: ...`、回包 `# ` 提示符与 `[CLI] Result: TRUE/FALSE`；**非 nav/option 命令执行后调用 `backToMenu()`**——所以每条状态命令后设备回主菜单，探针要逐条发、逐条收。
- 源码 `src/core/wifi/webInterface.cpp`：`POST /cm` 的 `cmnd=nav sel|esc|up|down|next|prev` 可遥控菜单；`GET /systeminfo` 返回 `BRUCE_VERSION` + SD/LittleFS 容量；**`GET /getscreen` 返回 `application/octet-stream`，内容是 `tft.getBinLog()` 的显示指令流，不是 PNG/JPEG**——要还原图像得移植 WebUI 前端解码器，自用不值得。结论：读「当前在哪个菜单、显示什么」优先靠串口文本命令 + 原始回包留证，别承诺截图。

**BLE Nordic UART Service（NUS）是绕开 USB 下载模式死锁的候选控制通道**：源码 `src/modules/ble_api/ble_api.cpp` 的 `BLE_API::setup()` 起一个标准 NUS——service `6e400001-b5a3-f393-e0a9-e50e24dcca9e`、RX 写 `6e400002`、TX notify `6e400003`，广播名 `Bruce`、MTU 517、发射 9 dBm；手机官方 App 就走它。`serialcmds.cpp` 经 `serialDevice` 抽象层收发，命令/回显可走 USB 或 BLE，所以理论上 BLE 发 `info\n`/`screen\n` 能像串口一样读屏和操作、且不受 USB-CDC 进 download mode 影响。设备端是现成的、零改动。**但前提是能有个 BLE 中心去连**：这台 Mac 做不到——见下面的环境坑。别把「设备端有 NUS」当成「已能自动读屏」，中心侧不通就全盘不通。

**环境坑：这台 Mac 的命令行/launchd 会话访问不了蓝牙**。macOS 12.7.6（没有 macOS 13+ 那个蓝牙 TCC 授权项，不是权限没给）；`system_profiler SPBluetoothDataType` 显示 State: On，但从 SSH 跑 bleak 1.1.1（`pip install --user --only-binary :all: bleak`，直接装会因 pyobjc-core 编译失败，必须 `--only-binary :all:` 拉预编译 wheel）报 `BleakError('Bluetooth device is turned off')`；用 `launchctl load/start` 一个 LaunchAgent 放到图形会话跑，结果一样。`blueutil`/`brew` 都没有。结论：想用 BLE NUS 当读屏通道，得另找 BLE 中心（手机 App、另一台有蓝牙的机器、或独立 BLE 网关），别在 Mac 命令行蓝牙上反复试。根因是 CoreBluetooth/TCC 依赖图形会话，headless 命令行拿不到蓝牙 token，给权限也没用；Linux + BlueZ 最稳。

**实测反例（2026-11-26，ADV / MAC b8:1f:3f:70:c4:68，Bruce 汉化补全版）：这块 ADV 上串口命令读屏根本拿不到数据，上面的串口口径只对能正常跑 USB-CDC 的板成立。** 实测：被动读 0 字节；`dtr/rts=False/False` 与 `True/True` 两种组合，逐条发 `info\n`/`free\n`/`screen\n` 全部 0 字节；手动切 RTS/DTR 抓到 `rst:0x15 (USB_UART_CHIP_RESET),boot:0x23 (DOWNLOAD(USB/UART0)) waiting for download`——芯片被按进 ROM 下载模式；连 `esptool --after hard_reset read_mac` 后立刻被动抓，仍回 `boot:0x23 DOWNLOAD`。即这块板的 USB-CDC 一被打开/复位就停在下载模式，Bruce 运行态的 `Serial.println("COMMAND:")` 输出在主机侧读不到。判据：串口 0 字节 ≠ 固件没起来（此时 Bruce 根本没在运行）。

**ADV 上读屏只能走 WebUI 网络接口**（`/systeminfo`、`/getscreen`、`/cm`），且设备须先连 WiFi + 起 WebUI。但 headless 起 WebUI 的前提又是能往串口发 `wifi add`/`webui` 命令——这块板串口发不进去，形成死锁；实测时设备既没开 AP 也没连 WiFi（`arp -a` 无 Bruce、`bruce.local` 不解析），网络路径同样不通。**这条在当前 ADV 上尚未解决**：要么物理按键起 WebUI（用户明确不愿按键），要么另找入口，别宣称已能自动读屏。真要先确认固件活着，看烧录/回读证据，别拿串口 0 字节当结论。

**「开机自启 WebUI」的 bruce.conf/LittleFS 路线也别当成已验证方案**：曾把 `bruce.conf`（`startupApp:"WebUI"`、`wifiAtStartup:1`、`wifi:{}`）用 `pio run -e <env> -t buildfs` 编进 littlefs.bin，刷到 spiffs（分区表 `custom_8Mb.csv` 里 `off 0x4f0000 size 0x300000`，刷前先 `esptool read 0x8000` 回读分区表核对偏移，别假设），再 `--after hard_reset` 复位——ADV 上两次干净重启 `BruceNet` AP 始终没广播。镜像 Hash verified、分区回读一致都通过，但**配置存在 ≠ 功能起来**；后续 `f35d28d3c480` 读源码 + 官方原版对照把真因钉死：WebUI 的 AP **不是开机自启**，要进菜单 `AP mode` 手动开；源码里 `softAP()` 的返回值被丢掉，失败也不报错。用户明确否定「内存/资源不足」这个解释（原话「废不了什么资源钱？对他来说绰绰有余」），别再拿内存爆当结论。这是一条已撞墙的开机自启死路，别再重复尝试，也别把它写进成果。
  **配置读哪份的真相（2026-11-26 读源码确认）**：`main.cpp` 里 `bool checkFS = setupSdCard();` 然后 `bruceConfig.fromFile(checkFS)`——插着 SD 卡时配置从 SD 卡读，LittleFS 那份 `bruce.conf` 根本没被加载。所以往 LittleFS/spiffs 分区刷自启配置，在插卡的板上天然无效，这不只「可能内存爆」而是压根没生效。先查设备当前从哪个 FS 读配置（SD 优先），再谈配置方案；别在 LittleFS 上反复刷配置期望它生效。

**用户问「WebUI 怎么解决内存不足」时按这个答**：ADV 是 8MB Flash、无 PSRAM，屏幕上会出现 `Low RAM after WiFi SD first`。SD + WiFi + WebUI 三件同时开就把本就约 320KB 的堆吃穿——源码 `webInterface.cpp` 其实已做降级：`getscreen` 缓冲与 AsyncWebServer 用 `psramFound() ? ps_malloc : malloc`（约 499-501、764-765 行），mDNS 按空闲堆决定是否启动（约 382 行），文件列表逐条判断空闲堆（约 144 行）。降级只保证不崩，不保证起得来。要稳定的远程控制用有 PSRAM 的 StickS3；STA 连已知 WiFi 比自己开 AP 省掉 DHCP/DNS 那块内存；别在 SD 卡挂载时开 WebUI。**别把「自研一套 WebUI / 重埋功能」当办法**——那是用户明确反对的自造轮子方向，先用官方配置和硬件分工解决。**但为做隔离验证而改官方源码默认值不算自研**：在 `main.cpp` 的 `fromFile()` 之后用官方 setter（`setStartupApp("WebUI")`、`setWifiAtStartup(1)`）覆盖默认值，重编刷入，等于把「配置读哪份 FS」这个变量排除掉，专门验证功能本身——这是区分「配置问题」和「功能问题」最干净的隔离实验，且可回滚（改前备份源码、验完还原）。它是一次性验证手段，不是交付固件，别和「自研固件」混为一谈；没拿到 AP/接口真机回包前，照样不能宣称 WebUI 能用或不能用。

## 四路调研坐实的通道结论（2026-11-26，别再重复试）

用户要「并发调研、别墨迹」后，A/B/C/D 四路只读调研 + 源码 + 官方文档/GitHub issue 坐实：

- **串口：软件无解，别再试 DTR/RTS 组合**。ESP32-S3 原生 USB CDC 一 `open()` 就复位进 `boot:0x23 DOWNLOAD`；GitHub issue/官方文档确认 S3 不像 C6 有 `USB_SERIAL_JTAG_USB_UART_CHIP_RST_DIS` 位可关。DTR 未置位时 CDC 无设备→主机数据，这是逐条发命令全 0 字节的直接原因。想从 download mode 硬复位出来重新采样 boot strapping 脚，用 `esptool --after watchdog-reset`（全系统复位），`--after hard-reset` 只做 core reset、不重新采样，芯片会一直留在 download mode。
- **"串口无解"已穷尽到无需再验，这是闭账清单**：固件层和时序层能变的都变过，仍稳定 `boot:0x23 DOWNLOAD` 且无 app CLI 回包——① `ARDUINO_USB_CDC_ON_BOOT` 1→0 重编刷入（app 层配置动不了 ROM 层 strapping，纯浪费一轮编译）；② 四种 DTR/RTS 组合；③ esptool 官方 `USBJTAGSerialReset`/`HardReset` 时序；④ 预置 DTR/RTS=False 后不碰控制线被动读；⑤ `esptool --after hard_reset run` 脱离 download 再被动读。Mac 只枚举出一个 `USB JTAG/serial debug unit`（VID 303a PID 1001，ROM 层口），没有独立 app CDC 口。死结到此为止，别再为"换个配置就能读"重编。
- **用户质疑"真的无解吗"时按目标拆开答，别把"一条路无解"说成"整件事无解"**：① "刷机是否正确"已由 `Hash of data verified` + `-- verify OK (digest matched)` 铁证，不依赖串口也不依赖 app 运行；② "app 能否交互"才受 USB 口限制。明确讲清哪些已证明、哪些因缺观测而未证明、未证明那部分需要什么（UART0 接 USB-UART 转换器，或物理看屏幕确认 Bruce 界面），让用户自己定要不要走硬件。实验包验完立刻刷回基线正式版并核 `verify OK`，不留实验固件在板上。
- **WebUI**：AP 非开机自启、要进菜单手动开，见上文真因段。
- **BLE NUS**：通道成立，所有串口命令能走蓝牙；但 `Toggle BLE API` 默认关闭，要先 SET > Config > Advanced 打开一次；中心端用 Linux/BlueZ，Mac headless 不行。
- **第一下启动死锁（核心症结）**：Bruce 三条控制通道——WebUI 的 `AP mode`、BLE 的 `Toggle BLE API`、串口的 `SET > Config > USB Serial`——**全都要先手动进一次菜单才开**，默认全关。所以冷启动没有任何一条能自动连上，「一条指令全自动」必须先解决「第一下怎么不靠按键打开某条通道」（正在走的路：把 BLE API 做成开机自启）。别宣称已能全自动，也别把「设备端有 NUS/有串口命令」当成「已能自动连」。
- **串口 HWCDC 改造（把 `ARDUINO_USB_MODE` 由 1 改 0，想让运行态 `Serial` 走 USB-Serial-JTAG 从而可读）：别试，编译不过**。2026-11-26 实测：改 `boards/m5stack-cardputer/m5stack-cardputer.ini` 的 `-DARDUINO_USB_MODE=1`→`0` 后 `pio run` 立刻报 `src/core/USBSerial/USBSerial.h:24: expected primary-expression`（`USBSerial(Stream *in = &Serial)` 默认参数）与 `include/globals.h:56: 'USBSerial' does not name a type`；把默认参数改 `nullptr`、clean 重编仍失败——是 Bruce 源码自身 `USBSerial.h`/`SerialDevice.h` 继承链 + 32 位下同型 `println` 重载的缺陷，不是配置问题。改前务必备份 ini、头文件和 `.pio/build/.../firmware.bin`，失败后完整还原到 `git diff` 为空。**结论：靠改 USB 模式让运行态串口可读此路不通，别再花时间重编，也别因此回退汉化包。**
- **一键脚本 `bruce_autotest.py` 两个曾导致假失败的 bug，已修，别再回退**：① 下发到 Mac agent 的固件路径必须是绝对路径 `/Users/xuanbo/<basename>`——ssh 非交互 shell 不展开 `~`，传 `~/xxx.bin` 会让 agent 的 `os.path.isfile` 恒假、报「bin 文件不存在」，刷机根本没执行却看着像 ok=false。② 读屏成功判定必须基于真实非空回包（`bytes>0` 或回包含 CLI 结果），不能用 `bool(probe)`——7 条全 0 字节的空记录也曾被误判成功。修完 `python3 -m py_compile` 两个脚本都要过。

## 测试项长期 skip/fail，先查框架自身，别当成硬件事实

框架里某项长期 skip（如 `boot_log_clean`）时，默认先怀疑测试链自身有 bug，而不是接受「设备不支持 / 固件不打日志 / 功能未验证」这类结论。同一批 skip 里曾一次挖出两个纯框架 bug：

- **agent 适配器类必须包装框架会调的每一个 op**：适配器类只实现了 `port_list()`，框架却调 `agent.serial_read()`，抛 `AttributeError` 后被框架统一转成「无证据 skip」。判据：把框架实际调用的 agent 方法名逐条列出，缺一个补一个；包装按契约返回约定结构（成功 `{lines,contains_boot}`、失败带 `_error`），别让异常被吞成 skip。
- **只读串口别驱动 DTR/RTS**：agent 的 `serial_read` 若用 `serial.Serial(port, baud)` 构造，pyserial 默认拉 DTR/RTS，把 ESP32-S3 原生 USB 拽进 download、读到 0 字节。改成 `serial.Serial()` + `dtr=None/rts=None` + `open()`。这与「运行态交互 CLI 读不到」是两回事——启动期 RAMLOG 用不驱动引脚的方式能抓到完整记录，别把「抓到 boot 日志」和「能读交互 CLI」混为一谈。
- 两个 bug 都修掉后 `boot_log_clean` 从长期 skip 变成真机 pass（干净启动日志、无 panic/异常复位），`device_connected` pass。印证「skip 先查框架」。

**precondition 项 fail 就让它 fail，别拿别的产物冒充**：manifest 声明的构建产物本地从没编出来时，`build_present` 报「文件不存在」是如实反映「未本地构建」，属真实待办。从设备读回的全量备份是出厂固件、不是声明的构建产物，不能用它把这条变绿——证据纪律：编译成功、烧录成功、功能验证成功是三级不同的事，precondition 造假等于把这三级糊成一级。

## 验收与坑（都是实测踩出来的）

- **板子没插时必须干净失败**：Mac 上没有 usbmodem 端口时 `detect` 返回 rc=3，`all` 写一份「未检测到设备」的报告后退出，**绝不继续刷机或伪造探针数据**。曾实测 `ports: []`，脚本没有误动作。
- **pyserial 3.5 的 DTR/RTS**：先 `serial.Serial()` 构造，再赋 `s.dtr=False; s.rts=False`，最后 `s.open()`；直接在构造函数里传会报错。抓日志时别乱动 DTR/RTS，否则把芯片按进下载模式。
- **probe 7 条命令全 0 字节的成因要查到底，别急下「Bruce 不支持串口命令」的结论**：Bruce 源码确实有 `info/screen/free/...`（见上文），先按 `boot:0x23 DOWNLOAD` 判断是否被按进下载模式（DTR/RTS 问题），再判断是不是这块板的 USB-CDC 本身在运行时不挂应用串口输出。本次两条 DTR/RTS 组合、被动读、`esptool --after hard_reset` 全试过仍 0 字节 + download mode，最后定位为板级 CDC 限制，不是命令格式错（命令 `
` 结尾是对的）。
- **esptool v4.7 的 `write_flash` 支持 `--verify`**，判据是日志里出现 `Hash of data verified.`；只有 exit 0 才算刷成功。
- **`_watch` 子目录**：任何写报告的入口都要 `os.makedirs(path, exist_ok=True)`——watch 模式第一次跑就因目录不存在崩在 `result.json` 上。
- **CLI 里声明的子命令必须真实现**：`report` 曾经只是 `lambda:0`，等于对外承诺了一个空壳。已改为从 `result.json` 重建顶层页。
- **`report` 默认选哪一轮**：`watch` 每轮刷新 `_watch/result.json`，按 mtime 取会永远选中它那份薄快照。默认要排除 `_watch` 与 `selftest`，优先最近一轮真实 `all`。
- **自检数据不能留在顶层页**：`selftest` 会重写 `ROOT/index.html` 并打「模拟自检数据」红字；收尾必须跑一次 `report` 把顶层页切回真实状态再发布。
- **nginx 401 vs 403**：目录空时带口令也返回 403（autoindex off），不是鉴权坏了。先发布 `index.html` 再验；判据是 无口令 401 / 带口令 200 且正文含中文关键串。
- **资源**：同口径基线（只 `import resource`）12,500 KB；自检 25,140–26,164 KB；watch 连跑 3 轮 RSS 恒为 26,028 KB，无增长；自检 CPU 0.0005 s。绝对量与稳定性都在自用范围内，没有后台常驻进程。
