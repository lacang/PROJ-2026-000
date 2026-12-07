# 小海豚（Flipper-Zero-meets-M5Stack-Cardputer）U219 编译配方

验证结果：2026-11-29 在容器里**完整编成**，`Project build complete`，`furi_esp32.bin` 2.9M（SHA `92555417d576566e018f78c185c5707da6584c859f7d03551dcbb648a2d5200d`）、ELF 32M，Flash 占 52%。

## 拉取源码

仓库 Public，分支名是 `Main`（不要把分支名拼进 URL）：

```bash
env HTTPS_PROXY=http://127.0.0.1:7890 HTTP_PROXY=http://127.0.0.1:7890 \
  git clone --depth 1 -b Main \
  https://github.com/ElicoftZ/Flipper-Zero-meets-M5Stack-Cardputer.git \
  /opt/data/cache/scratch/dolphin_real
```

完整源码约 237M。核对：`find applications -name application.fam | wc -l` 应为数十个（不是 0）。

## 编译前修补（四件，缺一编不过）

1. `fam_config.py` 的 APPS 列表里有 `"tagtinker"`，但本 fork 没带它的 `application.fam`，不注释就会报 `Missing application manifest for 'tagtinker'`。把那行改成 `# "tagtinker",` 并加简短原因注释。注意 patch 时别把相邻两行挤成一行（曾把 `"rgb_led", "game15",` 并到一起）。
2. 保持 IDF 在 v5.4.1（见 SKILL.md 的版本切换规则），记下原 commit 供切回。
3. `applications_user/flipper_zero_rgb_led/views/rgb_led_default.c` 的 `#include <RGB_LED_icons.h>` 改为 `#include <rgb_led_icons.h>`——生成的头文件是小写，大小写不匹配报 `fatal error: RGB_LED_icons.h: No such file or directory`。别用从 fam_config 剔除 rgb_led 的办法，CMake cache 不重配仍会编它，直接改 include 最干净。
4. 装 Pillow（PNG 图标生成要 PIL）：`pip install` 用清华源 `https://pypi.tuna.tsinghua.edu.cn/simple`，官方源会超时。

## 可复现编译命令

手工构造环境绕过 export.sh 完整性检查；`ESP_ROM_ELF_DIR` 必须非空，`PYTHON` 必须显式设。切到 v5.4.1 后**先同步子模块**再编：

```bash
IDF=/opt/data/tools/esp-idf
PY=/opt/data/home/.espressif/python_env/idf5.4_py3.13_env/bin/python
GCC=/opt/data/home/.espressif/tools/xtensa-esp-elf/esp-14.2.0_20241119/xtensa-esp-elf/bin
git -C "$IDF" rev-parse HEAD > /tmp/idf_orig_commit   # 先记
git -C "$IDF" checkout -q v5.4.1
# 关键：切 tag 后预编译库还停在旧版本，不同步则链接报 undefined reference
env HTTPS_PROXY=http://127.0.0.1:7890 HTTP_PROXY=http://127.0.0.1:7890 \
  git -C "$IDF" submodule update --init --recursive \
  components/bt/controller/lib_esp32c3_family components/esp_wifi/lib
cd /opt/data/cache/scratch/dolphin_real
export IDF_PATH="$IDF" IDF_TARGET=esp32s3 PYTHON="$PY"
export IDF_PYTHON_ENV_PATH=/opt/data/home/.espressif/python_env/idf5.4_py3.13_env
export ESP_ROM_ELF_DIR=/opt/data/home/.espressif/tools/esp-rom-elfs/20241011
export PATH="$GCC:/opt/data/home/.espressif/python_env/idf5.4_py3.13_env/bin:/usr/bin:/bin"
unset PYTHONPATH PYTHONHOME VIRTUAL_ENV
export HTTP_PROXY=http://127.0.0.1:7890 HTTPS_PROXY=http://127.0.0.1:7890
$PY "$IDF/tools/idf.py" -B /tmp/dolphin_build_u219 \
  -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.m5stack_cardputer_adv" \
  build
git -C "$IDF" checkout -q "$(cat /tmp/idf_orig_commit)"   # 切回
```

固件产物在 `/tmp/dolphin_build_u219/` 下：`furi_esp32.bin`（约 2.9M）和 `furi_esp32.elf`（32M）。

## 报错对照

- `clone ... 401` → URL 写错（分支名 `Main` 被拼进仓库名），用上面正确 URL。
- `Missing application manifest for 'tagtinker'` → 注释掉 `fam_config.py` 里的 `"tagtinker"`。
- `gdbinit.cmake:40 file FILE(...) must be called with exactly three arguments` → `ESP_ROM_ELF_DIR` 为空，设成非空路径（指向空目录也行）。
- `CMake Error` 但行号与源码对不上 → IDF 已切回 v5.5.1，重新 checkout v5.4.1 再看。
- `xtensa-esp32s3-elf-gcc: command not found` → PATH 里没加 xtensa 编译器目录。
- `ModuleNotFoundError: No module named 'PIL'` → 装 Pillow，用清华源。
- `fatal error: RGB_LED_icons.h: No such file or directory` → 改 `rgb_led_default.c` 的 include 为小写。
- 链接期 `undefined reference to r_btdm_task_recycle` / `r_bt_bb_isr`（BT）或 `esp_wifi_sta_get_reset_param_internal`（WiFi）→ 切 IDF tag 后子模块没同步，见上方 `submodule update`。
- esp_wifi/lib 子模块 `Unable to checkout ... You have local changes`：进该子模块 `git reset --hard <sha> && git clean -fd`，再回上层同步。

## CC1101 / U219 引脚对齐（配件能用的关键）

依据官方原理图 `SCH_Cap_CC1101_V0.3`，Flipper 移植三仓的 CC1101 引脚整体错位，编译过不代表 SubGHz 能用。骨级配置在 `components/furi_hal/boards/board_m5stack_cardputer_adv.h`，`BOARD_PIN_CC1101_*` 必须改成官方值：

| 宏 | fork 原值（错） | 官方正确值 |
|---|---|---|
| `BOARD_PIN_CC1101_CSN` | 13 | **5** |
| `BOARD_PIN_CC1101_GDO0` | 5 | **15** |
| `BOARD_PIN_CC1101_SW1` | 未配 | **15** |
| `BOARD_PIN_CC1101_SW0` | 未配 | **13** |
| SCK/MISO/MOSI | 40/39/14 | 40/39/14（不动） |

**SW1 坑**：`furi_hal_subghz.c:463,704` 的频段切换逻辑包在 `#if SW0 != UINT16_MAX && SW1 != UINT16_MAX` 里，SW1 留空则整段不编译，等于没频段切换。原理图上 `CC1101_G0` 经 R4=330Ω 接到 `RF_SW1`，即 **SW1 = GDO0 = G15**（板内共网络），所以 SW1 也要设 15。真值表：`RF_SW0/SW1 = 1/0 → 433M`、`0/1 → 315M`、`1/1 → 868/915M`。官方定案详见 `01_调研/D_U219引脚仲裁.md`。

## NFC 事实（已移植成功并编译通过，2026-11-29）

**结果**：官方 ST25R3916 HAL 已完整移植进本 fork 并编译通过（`BUILD_RC=0`）。最终产物 `Dolphin-U219-cardputer_adv-ST25R3916.bin`（SHA `a83494b7177b753d6188a4c9249afef27fd3fd6c797b1bbd1226204419187902`，2026-11-29 审计修复 IRQ 后重编），原 PN532 版 `..._cardputer_adv.bin` 保留不覆盖。方案与回滚见 `05_Agent/018_小海豚NFC改造方案.md`。**真机贴卡仍待用户验证**——编译过≠NFC 能用。

### 移植踩坑（按顺序，全部已解决）

1. **官方驱动/HAL 搬进来后 include 报错**：官方 HAL 的 `#include <drivers/st25r3916.h>` 被 IDF 判成 lfrfid 的头 → 统一改 `<lib/drivers/st25r3916.h>`，`CMakeLists.txt` 的 `INCLUDE_DIRS` 加 `../../lib`，`st25r3916.c`/`st25r3916_reg.c` 加进 SRCS。
2. **timer 是 STM32 `LL_TIM_*` 专有代码**：`furi_hal_nfc_timer.c` 用 `cat >` 重写成 ESP32 `esp_timer` one-shot（write_file 覆盖已存在文件会被拒）。**重写后必须把该文件加进 CMakeLists SRCS**，否则链接报一堆 `furi_hal_nfc_timers_init / furi_hal_nfc_timer_*` undefined。
3. **缺 `digital_signal/presets/nfc/iso15693_signal.h`**：sparse 拉 `lib/digital_signal` 整套复制到 `lib/digital_signal/`；`digital_sequence.c` 原是 STM32 TIM2+DMA，用 ESP32 GPIO 翻转+忙等重写（保留 alloc/register_signal/add_signal/transmit/clear/free API），CMake 加 4 文件。上层还缺 `signal_reader/parsers/iso15693/iso15693_parser.h` → 写同签名 ESP32 stub（返回空帧），只影响 listener 卡模拟发射，poller 读卡/MIFARE/MFKey32 不走此路径。
4. **最大坑：本 fork MIFARE 协议层深度绑定 PN532**。`mf_classic_poller_i.c` 调本 fork 自加的 `furi_hal_nfc_pn532_mf_auth/is_authed/deauth`（PN532 硬件 crypto1），官方 HAL 没有。但该文件内置了标准软件 Crypto1 + `iso14443_3a_poller_txrx_custom_parity` 路径。**解法**：在 HAL 补 3 个恒失败/false 兼容 stub（`mf_auth` 返回 `FuriHalNfcErrorCommunication`、`is_authed` 返回 false、`deauth` 空），上层 `if(pn532_auth)` 恒 false，自动 fall through 到软件 crypto1——ST25R3916 标准认证方式，一行上层逻辑未改，比替换整个协议层（牵动 `.h` 的 mode 字段）稳得多。

### 两个反复踩的 C 小坑

- `furi_hal_gpio_read_port_pin` 官方签名 `(GPIO_TypeDef* port, uint16_t pin)` 第一个参数是**指针**；写成 `uint16_t port` 报 `makes integer from pointer without a cast`。补的实现用 `(void* port, uint16_t pin)` + `(void)port;` 忽略即可。
- `UNUSED(x)` 宏定义在 `components/furi/core/core_defines.h`，`furi_hal_gpio.c` 没 include → 用 `UNUSED(port)` 会链接报 `undefined reference to UNUSED`；跟该文件其它代码一样用 `(void)port;`。新写的 stub 文件统一用 `(void)x`。

### 底层事实

**IRQ 大坑（审计发现，必查）**：板级头 `board_m5stack_cardputer_adv.h` 里 `BOARD_PIN_NFC_IRQ` 原是 `UINT16_MAX`。`furi_hal_resources.c` 用 `#ifdef BOARD_PIN_NFC_IRQ` 判断——宏只要定义了就取该值（65535），不进 `#else` 的默认 4。`furi_hal_gpio_init_ex()` 的 `is_valid` 守卫会跳过无效 pin（中断没注册），`furi_hal_gpio_read_port_pin()` 遇该值返回 false → `furi_hal_nfc_get_irq()` 恒 0 → RXE/TXE/场检测事件全读不到、读卡超时。**编译期零报错**。修复：把板级头该宏改成 `4`（U219 cap NFC IRQ 走 GPIO4），读取守卫用 `pin>=48`。教训：引脚映射必须回读板级头 `#define` 实值并跟一遍 `#ifdef` 分支，绝不能凭文档/草稿声明认定已配。
- U219 NFC = **ST25R3916 over SPI**：CS=6 / IRQ=4 / SCLK=40 / MOSI=14 / MISO=39（与 CC1101 共用 SPI3）。新增 `furi_hal_spi_bus_handle_nfc`（复用 SPI3，5MHz，mode 0）、`gpio_nfc_cs`（GPIO6）、`gpio_nfc_irq_rfid_pull`（GPIO4，见上必须确认板级头宏=4）。原固件走 PN532 I2C（addr 0x28，IRQ/RST 未配有 shift 警告），移植版已消除该警告。
- 官方源码 sparse checkout：芯片驱动 `lib/drivers/st25r3916*.c/h`、NFC HAL `targets/f7/furi_hal/furi_hal_nfc*.c`、digital_signal `lib/digital_signal`、parser `lib/signal_reader`。早期 `find -iname '*st25r3916*'` 返回空是用了旧路径 `lib/st25r3916`。归档在 `03_固件/dolphin_nfc_port_source/`。
- IDF 恢复陷阱：多轮脚本各把启动 HEAD 记进 `idf_orig_commitN.txt`，中途手动 checkout v5.4.1 会让后续记成 v5.4.1。收尾务必校验 `git -C $IDF rev-parse HEAD` == 最初 `fcae32885b0296b32044cb99ecbdc50d98dddb83`（v5.5.1），不对手动 checkout 回去。
- 用户说 U219 能用、群里有人部署成功=硬件事实，别拿 README 的 PN532/UNTESTED 反驳。汇报分层：编译通过 ✓ / 真机 NFC 未验证。

## 配套文件

仓库自带 `sdcard.zip`（2374 条目，1929 文件，27M），就是配套文件来源，解压入库即可。容器常没 `unzip`：

```bash
PY=/opt/data/home/.espressif/python_env/idf5.4_py3.13_env/bin/python
$PY -c "import zipfile; zipfile.ZipFile('sdcard.zip').extractall('/out/dir')"
```

内容含 218 个 `.ir` 红外码库、大量 `.fap` 插件、nfc/apps_data 资产等。
