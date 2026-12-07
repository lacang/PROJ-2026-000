# soRound_os 移植到 StopWatch C152 + 容器内 ESP-IDF 环境

## 视觉路线定为「移植成熟表盘引擎」
用户否掉 iris 里手绘矢量表盘（原话「画图工具风格」「你觉得这个好看？」），
也否掉「高清底图 + 自己写交互」（「有了底图你两天还是做的像屎」），明确要「移植成熟的表盘渲染项目源码」。
给过两条路线让他挑：A=tinybit/5212（仿真名表）、B=soRound_os（好看现代表盘 + 完整交互），**用户选 B**。
成品定位随之从「世界名表赏析」改成「腕上表盘博物馆」——不再纠结仿真具体名表。
不要再回头做手绘表盘或高清底图方案，这两条已被明确否决。

## 两套候选的判定（源码均已拉全）
- tinybit/5212：百达翡丽 5212A 逐像素重建，栈是 React+SVG + Garmin Monkey C，不是 C152 能编的 C++，绘制层要重写 → 不选。源码约 990 文件。
- soRound_os（soBigRice）：C + ESP-IDF + LVGL 9，466×466 CO5300 圆屏跟 C152 同款，62 款表盘 + 完整交互/动效，源码约 2093 文件 → 选它。主工程 `GeekTool-IDF/`，表盘引擎在 `GeekTool-IDF/main/watchface_*.c/h`（geometry/graphic/draw/catalog/ui/instrument/atelier/studio_draw）。仓库自带 1.75C 开发指南和多个子源码仓。
- 源码落点：`/opt/data/workspace/03_Research/设备/stopwatch-src/mature-render/`（tinybit5212 / soRound_os / watchface_esp32 等）。

## 容器内 ESP-IDF 环境（踩坑要点，装前先读）
- **soRound_os 实际要 IDF v5.5.x，不是 5.3.2**：5.4.2 编译报 `ota_update.c` 用了 5.5 才有的 API。最终可用组合 = IDF tag `v5.5.1` + Python venv `/opt/data/home/.espressif/python_env/idf5.5_py3.13_env` + 编译器 `/opt/data/home/.espressif/tools/xtensa-esp-elf/esp-14.2.0_20241119/xtensa-esp-elf/bin`。5.3.2/5.4.2 环境都留着但别用。
- **`idf_tools.py export` 只要任一工具（openocd/esp-rom-elfs）缺失就整条失败**，连编译器带一起丢 → `xtensa-esp32s3-elf-gcc not found`。正解是绕开 export，直接把编译器 bin 目录前置进 PATH。
- **旧编译器 esp-13.2.0_20240530 仍装在 `/opt/data/home/.espressif/tools/xtensa-esp-elf/` 下，5.5 不认它**：`find ... | head -1` 会抓到旧的、报 `Tool doesn't match supported version ['esp-14.2.0_20241119']`。编译脚本必须写死 `esp-14.2.0_20241119` 全路径，不能 find。
- **Hermes 自带的 `python3` 是 3.14.9，ESP-IDF 不支持**；必须用系统 `/usr/bin/python3.13`。装时 `export PATH=/usr/bin:/bin:$PATH` 前置。
- **`ota_update.c` 里 `HTTP_EVENT_ON_HEADERS_COMPLETE` 在当前 IDF 不存在**，编译报 undefined → 换成 `HTTP_EVENT_ON_FINISH`。第一版用不到 OTA，这里只为过编译。
- 装：`git clone --depth 1 --branch v5.3.2 https://github.com/espressif/esp-idf.git /opt/data/tools/esp-idf`，再 `python3 tools/idf_tools.py install` + `install-python-env`（走代理 `http://127.0.0.1:7890`）。
- `./install.sh` 会在 openocd 上报 `libusb-1.0.so.0: cannot open shared object file` 并删掉 openocd——**openocd 只用于 JTAG 调试，编译固件不需要，忽略**。esp-rom-elfs 也只在崩溃反汇编用，缺了不影响编译。
- **别用 `export.sh`**：它因缺 openocd/rom-elfs 报错，且不会把 IDF venv 塞到 PATH 最前（Hermes 的 3.14 venv 还挡着），`idf.py` 会报 `Cannot import module "click"`。正解是直接拿 venv python 调：
  ```
  VENV=/opt/data/home/.espressif/python_env/idf5.5_py3.13_env/bin
  export IDF_PATH=/opt/data/tools/esp-idf
  export IDF_PYTHON_ENV_PATH=/opt/data/home/.espressif/python_env/idf5.5_py3.13_env
  "$VENV/python3" "$IDF_PATH/tools/idf.py" --version   # → ESP-IDF v5.5.1
  "$VENV/python3" "$IDF_PATH/tools/idf.py" set-target esp32s3
  "$VENV/python3" "$IDF_PATH/tools/idf.py" build
  ```
- 编译入口：`/opt/data/workspace/03_Research/设备/compile_only.sh`（写死上面三个路径、绕开 export 失败）。

## 16MB Flash 适配（soRound_os 默认 32MB，C152 只有 16MB）
三处必改，否则分区超出芯片容量或编译报 app 分区太小：
1. `GeekTool-IDF/sdkconfig.defaults`：`CONFIG_ESPTOOLPY_FLASHSIZE_32MB=y` → `..._16MB=y`。
2. `GeekTool-IDF/partitions.csv`：原表双 OTA 各 8MB + storage + 两个胶囊分区，末分区到 0x1880000 超出 16MB。**删掉 capsule_meta / capsules 两分区**（录音/OTA 迁移高级功能，先砍）。
3. **双 OTA 必须各 7MB（0x700000），不是 5MB**：编出的 `GeekTool.bin` 是 `0x68de50`（约 6.86MB），5MB 槽会报 `All app partitions are too small ... overflow 0x18de50`。最终表：ota_0 `0x20000/0x700000`、ota_1 `0x720000/0x700000`、storage `0xe20000/0x1e0000`；nvs `0x9000/0x6000`、otadata `0xf000/0x2000`、phy_init `0x11000/0x1000`。

## 官方 C152 屏幕引脚以 M5GFX `Panel_StopWatch` 为唯一权威，别从 1.75C 继承
黑屏查到 soRound 的 QSPI 引脚整组抄自 `ESP32-S3-Touch-AMOLED-1.75C（小智板）`，与 C152 完全不同，这是物理黑屏的直接根因之一（配合 IOE1 电源轨）。权威值在官方能点亮的 `M5GFX/src/M5GFX.cpp` 的 `Panel_StopWatch : public lgfx::Panel_CO5300` 实例化段，逐项抄：
- QSPI：`pin_cs=39`、`pin_sclk=40`、`pin_io0=41`、`pin_io1=42`、`pin_io2=46`、`pin_io3=45`、`pin_int(TE)=38`；屏复位不走 GPIO，走 IOE1 的 G5。
- 面板：物理 480×480、有效 468×468、`offset_x=6`、TE `0x1D2=466`（不是 soRound 抄的 466/466 无偏移）。
- 厂商初始化命令序列（`vendor_specific_init`）：`0x11`+delay150、`0xC4 0x80`、`0x35 0x80`、`0x44 0x01 0xD2`、`0x53 0x20`、`0x20`、`0x36 0x00`、`0x51 0xA0`、`0x29`。
- IOE1 完整供电/复位序列含 `IO1(MUX_CTR)`：`0x23=0x00`、P=0b10011101、DRV `0x13` 清 P、MODE `0x03` 置 P、OUT `0x05 |= 0b10011001`，延时后 OUT 清 `0b00011000` 拉低复位、再置回释放。
**只把 `board_config.h` 引脚改对还不够**——分辨率/offset、init 命令、IOE1 电源轨三处都要按官方来，缺一处物理仍黑。
**这段官方引脚修复已真机验证有效**：按上面引脚/init/IOE1 全套改完编译（约 0x68e070）→ 27 块刷入 → 合规抓日志，用户实拍确认圆形屏物理点亮、显示 `soRound OS`。黑屏根因就是这套引脚/init/IOE1，别再回头怀疑屏幕或走 1.75C 引脚的旧版。屏幕点亮后界面停在红字 `Startup check failed / TOUCH`——那是启动自检门禁问题，不是黑屏、不是硬件故障。

**C152 触摸 IC 是 CST816S，不是 soRound 自带的 CST9217**：官方 M5Unified 按板表（`board_M5StopWatch`）写的是 `CST816S` 挂内部 I2C 47/48；soRound 源码只带 `esp_lcd_touch_new_i2c_cst9217`，总线上没有 CST9217 应答 → `check=TOUCH` 失败 → 弹 `Startup check failed`。第一版先把触摸初始化降级为非致命（`touch_init` 失败只 `ESP_LOGW` + `return false`），别为换 CST816S 驱动引入新变量。

**`Startup check failed` 另一根因是启动自检的心跳门禁**：`main/startup.c` 的 `startup_selftest()` / `startup_wait_home()` 等 LVGL heartbeat/frame，在当前移植板上永不满足 → 即使 launcher 已建好也误判失败、表盘揭示不出来。第一版处理：`touch_ready` 失败只告警；`launcher_ready` 通过即 `startup_selftest()` 返回 `STARTUP_OK`，`startup_wait_home()` 直接返回 `STARTUP_OK`，旧等待逻辑用 `#if 0` 包住。源码已改但本次会话未编译/刷机验证，接手先跑编译→推 bin→刷机→合规抓日志一条龙，看表盘是否揭示。

## 刷机：大 ESP-IDF 镜像必须动态分块（否则改写多轮都白费）
16MB 官方刷机布局：`0x0 bootloader.bin`、`0x8000 partition-table.bin`、`0xf000 ota_data_initial.bin`、`0x20000 GeekTool.bin`、`0xe20000 storage.bin`。Mac 侧 C152 端口 `/dev/cu.usbmodem14201`。

- **整包长写必掉线**：6.5MB 一次 `write_flash` 写到一半芯片停止响应（`StopIteration` / `The chip stopped responding`）。必须切成小块，每块**独立 esptool 会话、独立握手、每块 `--verify`**，不要一个进程连写到底。
- **分块边界不能固定 256KB——要动态避开首字节 `0x3a`**。esptool 看文件首字节判格式：某块首字节是 `0x3a`（ASCII `:`）就当 Intel HEX 走 `loadhex`，第二字节非 UTF-8 直接 `UnicodeDecodeError: 'utf-8' codec can't decode byte 0xb6`。现象极像镜像损坏，实为格式误判。写每块前读首字节，是 `0x3a` 就把边界前后挪几字节，保证每块首字节 != `0x3a`。最终脚本 `soround_flash_v6.py` 靠这条把 27 块全部 `verify OK`。
- **子进程捕获输出用 `stdout=PIPE, stderr=PIPE` 再 `.decode('utf-8','replace')`，绝不用 `text=True`**：esptool 混着二进制输出，`text=True` 自己就会抛 `UnicodeDecodeError`，跟镜像无关。
- **verify 成功标志是 `Hash of data verified.` / `verify OK (digest matched)`**，不是裸 `verify OK` 一个子串——判脚本写错会把成功当失败。
- `erase_flash` 给足超时（约 180s）并带重试；复位循环/握手时序会让首次擦除超时。
- **编译→刷机→验收串成一个后台脚本，别用 grep LOG 的 watcher 空等**：`compile_only.sh`→检查 `BUILD_OK`→`do_flash_verify.sh` 一条龙后台跑。别写 watcher 去 grep LOG 里的 `COMPILE_DONE`——编译脚本把 `=== COMPILE_DONE rc=0 ===` echo 到 stdout、不写进 LOG，watcher 会永远空等（预期该杀掉它）。
- **刷机脚本里 bootloader/partition-table 路径带子目录**：是 `build/bootloader/bootloader.bin`、`build/partition_table/partition-table.bin`，不在 `build/` 根目录；写成根目录会报「缺 bootloader.bin」。推之前用 `find $B -name '*.bin'` 列出五个 bin 核对 basename（bootloader.bin / partition-table.bin / ota_data_initial.bin / GeekTool.bin / storage.bin）再推。
- **`storage.bin` 分块写入偶发 `FAIL` / `allok=False` 不影响 app 启动**：判固件是否活着看日志有没有 `boot:0xb (SPI_FAST_FLASH_BOOT)`（从 flash 正常启动），而不是刷机脚本最后那行 `allok`。storage 是资源区、失败只丢表盘素材；app 分区写对就能起界面。别因为一个 storage FAIL 就整轮重编重刷。
- **改 `startup.c` 补日志要带 `#include "esp_log.h"`**：else 会报 `implicit declaration of function 'ESP_LOGW'`，编译在 `BUILD_FAIL rc=2` 卡住，且脚本里的 `BUILD_FAIL rc=0 中止刷机` 是旧后台任务的迟到输出、不是当前刷机被终止——区分清楚再看日志。

## 进度（中间调试态：当时触摸/IMU 未通；最终四项全修好、表盘点亮，见下文「C152 第一版表盘真正点亮」）
IDF v5.5.1 编译 `BUILD_OK rc=0`。`soround_flash_v6.py` 动态分块刷入 27 块全 `verify OK`。真机复位重抓启动日志：段 0-6 从 0x20000 正常加载、8MB octal PSRAM 识别正常，`I (3642) display: CO5300 panel ready` + `LVGL: Starting LVGL task`——屏幕（QSPI）与 LVGL 表盘正常。

**但日志 ready ≠ 物理亮屏。** 这段是串口自报，不代表物理屏真的亮：C152 的屏幕供电轨与复位走 IO 扩展器 M5IOE1，soRound 这类面向小智板的固件从不初始化它，QSPI 照常握手成功、日志照打 panel ready，物理屏却全黑。用户按物理状态判定「没点亮」时以物理为准，别拿日志 ready 反驳，也别把这段当成整机成功。
**但 I2C 上的触摸和 IMU 都不 respond**：日志是 `W (2167) imu: QMI8658 not found`、一堆 `i2c.master: I2C transaction failed/timeout`、`lcd_panel.io.i2c: panel_io_i2c_tx_buffer(193): i2c transaction failed`（触摸走 I2C，所以根本没有 `CST9217 touch ready` 那行）。当前真机日志**没有** abort/backtrace。屏幕标签出现不等于触摸/传感器能用。

**判当前固件状态别读旧的自检 JSON**：刷机机上的 `selftest_result.json` 常是上一次失败刷机留下的残留（实测读到的是 `flash_ok:false` + `invalid segment length 0xffffffff` + 全 hits=0，与 v6 刷成功后的真实状态完全不符）。改板级配置/重刷后，一律用串口复位重抓实时启动日志判断：打开串口后 `s.dtr=False; s.rts=False` 触发重启、`reset_input_buffer()`、再读 30 秒；不读缓存结果。注意首次只 `readline()` 会得到 0 行（设备没重启、启动头早打完），必须先触发复位。

## 剩余 I2C bug 根因：soRound 的板级配置是小智板，不是 C152
source 里 `main/board_config.h` 的 I2C 是 `SDA=15/SCL=14`、触摸复位直连 GPIO2——这是给 `ESP32-S3-Touch-AMOLED-1.75C（小智板）` 的配置，不是 C152。

**C152 的真实 I2C 引脚查 M5Unified 的按板引脚表，不要信 ESP32S3 通用默认值**：`M5Unified/src/M5Unified.cpp` 的 `_pin_table_i2c_ex_in[]` 每块板一行，顺序 In SCL, In SDA, Ex SCL, Ex SDA。`board_M5StopWatch`（C152）那行是 `GPIO48, GPIO47, GPIO11, GPIO10`——即内部 I2C **SCL=48 / SDA=47**，外部 PortA SCL=11 / SDA=10。触摸与 IMU 挂内部总线，要 47/48。此前按「ESP32S3 分支 SDA=2/SCL=1」改是错的，那是通用默认、被按板表覆盖；任何 M5 板的 I2C 引脚一律 grep `_pin_table_i2c_ex_in` 取对应板那行。

**已做并实测的最小改动**：`board_config.h` 把 `I2C_SDA 15→47`、`I2C_SCL 14→48`，`TOUCH_RST`/`LCD_RST` 不动。重编重刷后 I2C 从 `transaction timeout` 变成 `I2C transaction unexpected nack detected`——47/48 有按板表依据、方向对了，但总线上没有应答的从设备，触摸/IMU 仍未 respond。引脚不是全部根因。

**触摸初始化 fatal assert 必须改非致命，否则表盘反复重启**：`display.c` 的 `touch_init()` 里 `ESP_ERROR_CHECK(esp_lcd_new_panel_io_i2c(...))` 与 `ESP_ERROR_CHECK(esp_lcd_touch_new_i2c_cst9217(...))` 在 C152 探测失败时直接 abort（日志 `abort() was called at PC ...` + Backtrace + 反复重启），第一版表盘根本稳不住。改成 `esp_err_t terr = ...; if (terr != ESP_OK) { ESP_LOGW(TAG, "... failed (0x%x), continue without touch", terr); return false; }`——探测失败只降级、不致命。`main.c` 里 `touch_ready=false` 本就不会 abort，改这两处即可。`startup check=TOUCH err=ESP_ERR_NO_MEM` 走非致命分支属于预期降级，不是新故障。

**第一版「稳定」的验收判据**（四条同时成立才算表盘稳了，别把「屏幕亮」当整机成功）：`CO5300 panel ready` + `LVGL: Starting LVGL task` + `[abort/backtrace] 0` + 持续 NACK 刷屏但不再重启。此时遗留的是功能问题（触摸/IMU），不是稳定性问题——按这个边界交付，别回退已改的引脚和非致命分支。

**物理黑屏/触摸不 respond 的根因在 IO 扩展器 M5IOE1，不在引脚**：C152 的屏幕供电与复位、触摸复位、音频电源轨都走 IO 扩展器，不是 soRound 的直连 GPIO（官方底座 `codex-micro-stopwatch/src/main.cpp` 用 M5Unified + M5IOE1，可见 `kIoePanelReset=4`、`M5IOE1_Class::gpio5` 音频轨、L3B 共享电源轨）。soRound 的 `idf_component.yml` 原注释「TCA9554 IO 扩展 M1 用不到,先不引入」——它本来就没有任何 IO 扩展器驱动，所以 QSPI 初始化照常成功、日志打 `CO5300 panel ready`，物理屏却因供电轨没开、复位没释放而全黑。用户明确要求「先点亮」时，以物理为准，优先级压过「别深挖」这类保守建议。

**M5IOE1 硬件事实（从官方 M5Unified 源码核实，别猜）**：实体芯片是 **PI4IOE5V6408**，不是 TCA9554；挂内部 I2C（SDA=47/SCL=48），地址 **0x4F**；枚举 `gpio1=0 ... gpio8=7`，物理 G8→bit7、物理 G5→bit4；寄存器全集（官方 `M5IOE1_Class.hpp`）：`UID=0x00`（探测读它）、`MODE=0x03`（1=输出）、`OUT=0x05`、`DRV=0x13`（**0=push-pull 正常驱动，1=open-drain 高阻**）、`I2C_CFG=0x23`（官方 begin 写 0x00 关 idle sleep）。位算法 `_regForPin(reg,pin)=reg+(pin>>3)`、`_bitForPin(pin)=1<<(pin&7)`；pin7/pin4 都落在低字节。**别去加 `espressif/esp_io_expander_tca9554` 组件**——芯片型号错、地址错，只会白编；直接用 ESP-IDF 自带 `i2c_master` 读写 0x4F，无需外部组件。

**IOE1 初始化必须按官方三件套顺序，漏一步就物理黑屏（2026-11-27 查官方 `codex-micro-stopwatch/src/main.cpp` + `M5IOE1_Class.cpp` 定位）**：官方每个 pin 都是 `setHighImpedance(pin,false)` → `setDirection(pin,true)` → `digitalWrite(pin,...)`。**之前移植只做了后两步，漏了关高阻**——引脚停在 open-drain/高阻，L3B 共享电源轨（物理 G8）没真正驱动到屏/触摸/音频，于是 QSPI 照常握手、日志打 `CO5300 panel ready`、LVGL 起来，物理屏却全黑。三件套对应寄存器：① `DRV(0x13)` 清位（=push-pull）；② `MODE(0x03)` 置位（=输出）；③ `OUT(0x05)` 置/清位写电平。
**必须读-改-写，不能整字节写**：官方 `bitOn()/bitOff()` 都是 `readRegister8`→改一位→`writeRegister8`；直接 `i2c_master_transmit(dev,{reg,val},2)` 整字节写会把其余 6 个引脚一起覆盖，误伤别的电源轨。写法：先用 `transmit_receive(dev,&reg,1,&val,1,...)` 读回当前值，与/或上 mask 后再 2 字节写回，最后 `i2c_master_bus_rm_device(dev)`。
初始化放在 `init_i2c()` 之后、`display_init()` 之前：pin7（物理 G8）走三件套拉高开 L3B 电源轨；pin4（物理 G5）三件套后拉低约 20-30ms 再拉高释放 CO5300 复位。**物理 G4 是触摸 reset，别拉**——官方注释明确拉低它会让睡眠中的屏无法触摸唤醒；`PYB_L3B_EN`（=7，物理 G8）才是 L3B 电源。三件套版编译产物 `GeekTool.bin 0x68e0b0`，编译过 ≠ 点亮，仍需真机按电源键后抓日志确认 `C152 IOE1 ready` 与物理屏。

**`i2c_master` API 名**：IDF 5.5 删除设备用 `i2c_master_bus_rm_device(dev)`，不是 `i2c_master_delete_device`（后者编译报 undefined）。

**这段 IOE1 修复在会话结束时未获真机验证，别写成「修好了」**：补丁编过、刷入 27 块 verify OK，但重抓启动日志 0 行、esptool `chip_id` 握手超时，物理是否点亮未确认。判「芯片假死」前先 `ps` 杀掉残留的串口探测/esptool 进程——实测有个 `chip_probe.py` 残留进程吃满 CPU 占住串口，导致后续所有握手超时；清掉再谈物理断电重启。分两步验证，别一次改一堆致分不清哪处生效。

**正常态串口读到 0 字节 / 启动日志 0 行，不等于固件没跑或砖了——先排这几条已验证的假因，别重复试**：
- ROM 下载模式能通信、27 块 `verify OK`、readback `0x0` 是 `e9 03...`（bootloader）、`0x20000` 是 `e9 07...`（app）、`0xe20000` 是 `MSDOS5.0`（FAT storage）——写入是好的，别从「日志 0 字节」倒推成写坏了。
- **别改 console 主通道**：把 `CONFIG_ESP_CONSOLE_UART_DEFAULT` 换成 USB Serial JTAG 主 console 试过，日志仍 0 字节，已回退。原配置 `UART_DEFAULT=y` + `SECONDARY_USB_SERIAL_JTAG=y` 历史上就从 USB 口完整输出过 65KB 启动日志（样本 `/opt/data/cache/douyin_bootlog.txt`）；备份 `/opt/data/cache/sdkconfig.bak.console`。
- **`读回 0x6d91b0: 全ff(空!)` 是误报**：app 镜像实际结束在 `0x20000 + 0x68e040 = 0x6ae040`，`0x6d91b0` 超出写入范围，读全 ff 正常，不能当「刷机写坏」判据。
- **IOE1 / 无 IOE1 都试过，都不是日志 0 行的原因**：A/B 回退后两种版本都 0 行，别在这上面反复编译重刷找日志。
- **上面那条 `chip_probe.py` 残留进程杀干净后，单纯复位再读串口（如 `reset_read_serial.py`）仍可能 0 字节**——启动头在打开串口那一刻就打完了，事后读不到。正解是把「刷 app 分区」和「读日志」放进同一进程：只刷 `0x20000` 的 app（`flash_then_capture.py` 路线），刷完立刻开串口从 `open()` 那刻全程捕获 60 秒，别在刷机脚本退出后再单独抓。

## 移植固件的全功能审计：按硬件依赖分类，别按 App 列表逐个试
用户要「把所有功能都确定一下」时，别逐个 App 试着点（26 个 App、62 款表盘，逐一真机试不现实）。先把源码里注册的功能列全（`main/*.c/*.h` 数注册 App），再按**硬件依赖**分桶，每桶给一个「在本机能不能用」的结论：
- 纯软件/屏幕类（时钟、日历、倒计时、秒表、设置、表盘等）：只依赖屏幕 + LVGL，屏幕点亮即全部可用。
- I2C 硬件类（触摸、水平仪/IMU、抬腕）：依赖触摸/IMU 在总线上应答。
- 网络类（天气、股票、OTA、Wi-Fi）：依赖 Wi-Fi 连通。
- 蓝牙类（双机联动、HID 鼠标、媒体）：依赖 BLE。
- 音频类：依赖 IOE1 供电轨 + 音频编解码。
这样「哪些能用、哪些要等硬件适配」一眼清楚，也不会把「屏幕上能看到图标」当成「功能可用」。审计产物落盘成 `.md` 而不是口头结论。

## C152 第一版表盘真正点亮：四个错芯片/错引脚的根因与真机铁证（2026-11-27 全部实测确认）
上面「IOE1 修复未获真机验证」是旧状态。后续一次会话把 C152 从黑屏做到表盘稳定，根因共四处，按官方源码逐项坐实，别再回头猜：

1. **QSPI 引脚抄错机型**：soRound 原用 `CS=12/SCLK=38/D0=4/D1=5/D2=6/D3=7/RST=GPIO1/TE=13`，是一块 1.75C 小智板的配置。权威来源是官方 `codex-micro-stopwatch/.pio/libdeps/m5stack-stopwatch/M5GFX/src/M5GFX.cpp` 的 `Panel_StopWatch`（约 643 行起）：`CS=39/SCLK=40/D0=41/D1=42/D2=46/D3=45/TE=38/RST=NC`（屏复位走 IOE1 G5）。改对引脚后物理屏才亮。分辨率也按官方：物理 480×480、有效 468×468、`offset_x=6`、TE=`0x1D2=466`、80MHz，不是 soRound 的 466×466。init 命令换成官方序列：`0x11 delay150`、`0xC4 0x80`、`0x35 0x80`、`0x44 0x01 0xD2`、`0x53 0x20`、`0x20`、`0x36 0x00`、`0x51 0xA0`、`0x29`。**判「引脚对不对」只认官方 Panel_StopWatch 那几行，别从别的机型继承。**

2. **IOE1 供电序列要按官方完整版**：在前面三件套基础上补 `0x23=0x00` 关 idle sleep、`DRV(0x13)` 清位关高阻、`MODE(0x03)` 设输出，上电掩码含 MUX_CTR（物理 G1）/TP/OLED/L3B 多路，`P=0b10011101`。日志出现 `C152 IOE1 ready: ... (官方序列)` 且物理点亮才算数。

3. **触摸真芯片是 CST816S，不是 CST9217**：soRound 默认驱动 `esp_lcd_touch_cst9217`（地址 `0x5A`、16 位寄存器、D000 格式），C152 实际是 **CST816S@0x15、8 位寄存器**（官方 `M5GFX/src/lgfx/v1/touch/Touch_CSTxxx.cpp`，SDA=47/SCL=48/INT=GPIO13、原始坐标 `x/y_max=233`）。只改地址没用，协议不同。正解：按官方 8 位寄存器协议（`tx_param`/`rx_param`，读 `0x02` 起 6 字节，`num=read[0]&0x0F`、`x=d[2]|((d[1]&0x0F)<<8)`、`y=d[4]|((d[3]&0x0F)<<8)`）自建组件，原始坐标 ×2 映射到 468 有效区。日志 `CST816S touch ready` 即驱动通，坐标未真机校准前别写「触摸准」。**组件必须放 `components/esp_lcd_touch_cst816s/`（标准本地组件目录），放 `managed_components/waveshare__...` 会被 IDF 组件管理器忽略致编译失败**；`main/CMakeLists.txt` 的 REQUIRES 加 `esp_lcd_touch_cst816s`。开机 I2C 扫描（1..126 `i2c_master_probe`）扫到 `0x07/0x32/0x4F/0x68/0x6E`，**扫不到 0x15 是正常的**——CST816S 无触摸时省电不应答，别据此判触摸坏。

4. **IMU 真芯片是 BMI270@0x68（CHIP_ID=0x24），不是 QMI8658 也不是 MPU6886**：soRound 原硬编码 QMI8658（`0x6b/0x6a`、WHO=0x05），I2C 扫描发现在 `0x68`，先误改成 MPU6886（读 `0x75` WHO 不匹配），靠诊断日志 `probe @0x68: reg0x75=0x00 reg0x00=0x24` 才确认 BMI270。**判 IMU 型号用「读寄存器打印出来看」，别连猜两版重编重刷**。BMI270 必须走官方 8192B config 上传流程（`codex-micro-stopwatch/.../M5Unified/src/utility/imu/BMI270_config.inl`）：软复位 `CMD(0x7E)=0xB6`、`PWR_CONF(0x7C)=0x00`、分块上传 config、`INIT_CTRL(0x59)=0x01` 等 `INTERNAL_STATUS(0x21)`、`PWR_CTRL(0x7D)=0x0E`，读 `ACC 0x0C`/`GYR 0x12` 大端。**config 复制成 `bmi270_config.h` 要给 C 编译用**：官方 `.inl` 是 `static constexpr const uint8_t`，C 下报 `expected ';' before 'const'`；改 `static const uint8_t` 并加 `#include <stdint.h>`。日志 `BMI270 ready (chip=0x24, 8192 config bytes)` 即成功。

**启动自检会挡第一版表盘，必须放行**：`startup.c` 的 `startup_selftest()` 在触摸失败时 `return failed(STARTUP_TOUCH,...)`，且 `startup_selftest`/`startup_wait_home` 都等一个移植版永远不满足的 LVGL 心跳/传输计数门禁，超时就显示 `Startup check failed`+`TOUCH` 卡死。放行法：触摸失败改 `ESP_LOGW(...continue without touch...)`（记得 `#include "esp_log.h"`，否则 `implicit declaration of ESP_LOGW` 编译失败）；两处自检在 `launcher_ready` / 封面揭示后直接 `return (startup_result_t){STARTUP_OK,ESP_OK};`，旧心跳等待用 `#if 0` 包住（注意别留多余 `}`）。

**第一版成功的真机铁证（拉完整 bootlog 才能看到，分类摘要里没有）**：`startup core=OK` + `startup check=OK` + `startup home frame=1` + `GeekTool M2a up — 左右滑/箭头切换...`，且 `abort/backtrace/Guru Meditation/assert failed` 全 0。只 grep 短日志会漏，要 scp Mac 上的 `bootlog_compliant.txt` 全文逐行看。成功后残留的 `nack detected`（几百条/30s）来自 CST816S 省电轮询，属非致命噪音，别为消它去用 INT 电平门控读取（`0xFA=0x20` 是变化脉冲，门控会漏触摸）。要压这批日志噪音就在 `app_main` 开头加 `esp_log_level_set("i2c.master", ESP_LOG_NONE);`——只降日志等级、不碰触摸逻辑，比 INT 门控安全。

**编译验证改动前必须先 grep 确认改动还在源码里**：带自动回滚的改动脚本在前一轮失败时会把 `main.c` 还原；若回滚后紧接着直接调 `idf.py build`，编出的是不含改动却照样显示 `Project build complete` 的「假成功」固件，白刷一轮。编译时把 `grep -n <改动标志> main.c` 和 build 放进同一条命令，行号打出来才算数。

**macOS 抓日志的隐蔽坑：pyserial `close()` 触发 DTR 挂断脉冲把设备按回 `boot:0x3 (DOWNLOAD)`**。抓完 `sys.stdout.flush(); sys.stderr.flush(); os._exit(0)` 跳过 `close()`，open 前后 `dtr=False/rts=False`，脚本才稳定。整套流程（编译→推 5 bin→分块刷机→抓日志）写成单脚本后台跑，输出重定向到日志文件看结果，别同步等。推 bin 偶发 `FAIL` 就带 3 次 scp 重试。刷机用动态分块（每块首字节 != `0x3a`，避免被 esptool 当 Intel HEX），见前面坑条。

## U219 NFC 真机判据
Cardputer ADV + U219 跑 TAG-O-MATIC：NTAG215 读到 135/135 页全满 → ST25R3916 NFC 与天线正常；MIFARE Classic 1K 只读到 UID/ATQA/SAK、数据块报 `Failed reading data blocks` 是加密卡无密钥所致，**非硬件故障**。判 U219 NFC 好坏用 NTAG215 全页读，别用 M1 读块失败下结论。测读写/克隆用可写的 CUID 卡或喂默认密钥（FFFFFFFFFFFF / A0A1A2A3A4A5）。


## C152 触摸坐标镜像坑（2026-11-27 实测修复）
- soRound 模板 `display.c` 的 `tp_cfg.flags.mirror_x/y=1` 是旧 1.75C 残留，必须改 0。
- 原因：`esp_lcd_touch_get_coordinates()`（LVGL port 走它）在软件层做 `x=x_max-x`/`y=y_max-y` 镜像；C152 官方触摸 `offset_rotation=0` 不镜像，留 1 会让触摸坐标上下左右整体翻转。
- 判据：改 0 后抓日志见 `CST816S touch ready` + `startup check=OK` + 零崩溃；坐标精度仍需真机点按校准。
- NACK 噪音来自 CST816S 空闲睡眠不应答 + LVGL 几十 ms 轮询；INT 配 0xFA=0x20（2ms 变化脉冲），贸然加 INT 门控会漏首次触摸和滑动，勿动。

## C152 音频：单颗 ES8311 同时做 DAC/ADC，不是 ES8311+ES7210
soRound 模板（源自小智 1.75C）音频是 `ES8311(输出@I2S0) + ES7210(输入@I2S1/TDM)`，PA 走 GPIO，供电调 AXP2101 PMIC。C152 这三项全错，按官方 M5Unified `M5Unified.cpp` 的 `_speaker_enabled_cb_stopwatch` / `_microphone_enabled_cb_stopwatch` 逐项改：

- **只有一颗 codec：ES8311@7 位地址 0x18，DAC/ADC 共用**，没有 ES7210——I2C 扫描无 0x40 可坐实。麦克风走 ES8311 ADC 寄存器（`0x0D/0x0E/0x14/0x17/0x1C`），不是独立 codec。
- **官方引脚**：MCLK=18 / BCLK=17 / WS=15 / DOUT=21 / DIN=16；输出 I2S0、输入 I2S1，两 port 共享 MCLK/BCLK/WS（靠 audio_bus 互斥，通常不会同时初始化）。
- **供电走 IOE1，不碰 PMIC**：音频电源=物理 G3（bit2），PA=物理 G10（bit9），位号=物理 G 号减 1。`c152_audio_power(enable)` 用 IOE1 读-改-写 `0x13`(push-pull)/`0x03`(output)/`0x05`(电平)，总线句柄存静态变量供音频模块调。`power_audio_on()` 走 AXP2101@0x34 ALDO1，C152 扫描无 0x34，此函数不适用，别调用（原 `audio_out.c hardware_init()` 里那次调用要换掉）。

**沿用 esp_codec_dev 框架，别推倒重写**：先确认 ES8311 驱动支持 ADC 再动手——`es8311_codec_cfg_t` 用 `ESP_CODEC_DEV_WORK_MODE_ADC`，源码有 `es8311_set_mic_gain`、`ADC_REG17/15`（`managed_components/espressif__esp_codec_dev/device/es8311/es8311.c`）。改动只落在 `board_config.h`（引脚/port 宏）、`audio_out.c`、`audio_mic.c` 和 `main.c` 里新增的 `c152_audio_power()`。

**esp_codec_dev 三个易错点**：
- `ES8311_ADDR = ES8311_CODEC_DEFAULT_ADDR = 0x30` 是 8 位写地址，ctrl 接口内部右移一位得 7 位 0x18——别以为 0x30 填错。
- `pa_pin = -1` 时驱动跳过 GPIO PA 控制（`if (pa_pin >= 0)` 才配），正好让 PA 改由 IOE1 G10 管；`hardware_deinit()` 里调 `c152_audio_power(false)` 关 PA 省电去底噪。
- I2S channel 用 `I2S_CHANNEL_DEFAULT_CONFIG(AUDIO_I2S_PORT_OUT, I2S_ROLE_MASTER)`、`audio_codec_i2s_cfg_t.port = AUDIO_I2S_PORT_OUT/IN`，别写死 `I2S_NUM_0`；`board_config.h` 要 `#include "driver/i2s_std.h"`。
- 麦克风 RX 用 std 2-slot（不是 TDM），DIN=`AUDIO_DIN`，MCLK/BCLK/WS 与输出共用。

**验证边界**：`audio_bus_ready()` 只查 mutex 建好、不探测 codec，startup 的 AUDIO 绿灯不代表喇叭会响。改完能证明的只有「配置与官方一致 + 编译过 + 启动不崩」；喇叭发声、麦克风收音、增益/底噪是硬边界，只能真人上手确认，别从日志写「音频已通」。

## 表盘只认 BOOT 侧键解锁：碰屏进不了功能页的判因与改法
- 用户描述「手表僵死、碰屏只在亮灭之间切、进不了任何功能页」时，**先用 vision_analyze 看实拍图**：表盘时间/日期/Wi-Fi/电量正常渲染、无花屏无乱码＝固件活着，问题在导航逻辑，不在触摸驱动、更不是死机。别一上来就改触摸或怀疑刷坏。
- 真因在 `main/lock.c` 的锁屏设计：`lock_set(true)` → `watchface_show()` 显示全屏表盘，`s_locked=true` 期间解锁**只绑 BOOT 短按**（`button_cb` 里 `lock_set(!s_locked)`）；上滑解锁被刻意删掉（注释「表盘上滑不再解锁——避免看表盘时误触解锁」）。触摸本身注册进了 LVGL（`display.c` 的 `touch_init` → `lvgl_port_add_touch`，日志 `CST816S touch ready`）也通，碰屏只是 `powersave_cb` 见 idle 重置把屏从 CALM/OFF 拉回 SCR_FULL，于是「碰一下亮、过会儿又暗」，永远停在表盘。
- 改法（改交互，别动触摸驱动）：在 `lock_init()` 里取 `watchface_root()`，加 `LV_OBJ_FLAG_CLICKABLE`（否则全屏表盘收不到手势）并挂 `LV_EVENT_GESTURE` 回调，回调里 `lv_indev_get_gesture_dir(lv_indev_active()) == LV_DIR_TOP` 时 `lock_set(false)`；BOOT 侧键解锁保留。表盘是挂在 `lv_layer_top()` 的 466×466 对象、默认 `ui_obj_set_gesture_bubble(wf_screen,false)`，加 CLICKABLE 只影响它自己收手势，不动快捷面板下拉热区（那是 `LV_DIR_BOTTOM`，方向不冲突）。
- 编译前把 `grep -n <改动标志> main/lock.c` 和 `idf.py build` 放同一条命令（见前面「编译验证改动前先 grep」条），确认改动真在源码里再编。上滑能否解锁、BOOT 键是否仍可用是硬边界，刷完让用户上手确认，别从「编过了」写成「修好了」。
- 刷机等依赖不可靠隧道的动作，用 **cron 触发式**（每 15 min 探隧道，通了就刷、刷成功写 marker 后永久静默），不要用 `while true` 常驻守护 + 固定超时——后者 40 分钟等不到隧道就放弃退出，用户到家后还得重来。触发式无超时、不常驻、成功即停。
