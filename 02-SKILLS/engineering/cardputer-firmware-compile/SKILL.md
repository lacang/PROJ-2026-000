---
name: cardputer-firmware-compile
description: Use when 编译 Cardputer/Bruce/ADV 固件. 套用验证过的配置避坑。
version: 1.0
author: Hermes Agent
license: internal
metadata:
  hermes:
    tags: [firmware, esp32s3, platformio, esp-idf, compile]
    related_skills: [c152-firmware-ops, m5stack-firmware]
---

# Cardputer / Bruce 固件编译环境

## When to Use
要在容器里编译 Cardputer/ADV 的 Bruce 或 ESP-IDF 固件、反复卡在 Python 版本/工具链检查/依赖下载/链接阶段时加载，照做别自己另试。

容器里编译 ESP32-S3 固件的环境坑，逐条都是踩过才定下来的，照做别自己另试。

## Python 版本（最容易踩）
- 容器 shell 默认 `python3` 是 Hermes 的 3.14；ESP-IDF 的 venv 是按 3.13 装的（`idf5.x_py3.13_env`）。用 3.14 source export.sh 会去找 `idf5.5_py3.14_env` 而失败。解法：`export PATH=/usr/bin:$PATH` 让 activate 认 3.13。
- PlatformIO 的 pio venv 本身是 3.14，但 framework 脚本会 import 到 Hermes 那个 pathlib 并抛 `TypeError`。解法：干净 PATH `export PATH=/opt/data/home/.platformio/penv/bin:/usr/bin:/bin`，并 `unset PYTHONHOME PYTHONPATH VIRTUAL_ENV`。

## 网络
- GitHub 依赖下载必须 `export HTTP_PROXY/HTTPS_PROXY=http://127.0.0.1:7890`（含小写），否则卡在 `Downloading 0%`。

## ESP-IDF 特有
- export.sh 有完整性检查：`openocd-esp32`/`esp-rom-elfs` 空目录、gdb 版本不匹配（装 14.2、期望 16.2）都会让它失败。这些是调试工具，编译用不到——手工构造环境（`IDF_PATH` + venv python + 编译器 PATH，直接 `idf.py -B build ... build`）绕过 export.sh 的校验。
- 手工环境除了 `IDF_PATH`/`IDF_TARGET`/venv python/编译器 PATH，还必须显式设 `PYTHON=<venv python>` 和一个**非空**的 `ESP_ROM_ELF_DIR`（哪怕指向空目录），并 `unset PYTHONPATH PYTHONHOME VIRTUAL_ENV`。`ESP_ROM_ELF_DIR` 为空会让 `gdbinit.cmake` 的 `file(TO_CMAKE_PATH $ESP_ROM_ELF_DIR ...)` 因参数不足报「must be called with exactly three arguments」——看着像 gdb 工具缺失，其实只是环境变量空。
- BUILD_DIR 用绝对路径、纯 ASCII（如 `-B /tmp/xxx_build`），避免路径解析把 cmake 的 `file()` 调用参数错位。
- 排查 cmake 报错行号前，先确认当前 IDF checkout 的版本与编译时的版本一致——编译后脚本会切回原 tag，此时看源码行号会错位，误判报错位置。
- 系统 IDF 本体只有 v5.5.1；小海豚 fork 要求 v5.4.1，本地 git 有 tag，可 `git checkout v5.4.1`，用完切回原 commit（先记 `git rev-parse HEAD`）。
- **切完 IDF tag 必须同步子模块再编**，否则链接期报 `undefined reference to r_btdm_task_*`（BT controller）或 `esp_wifi_sta_get_reset_param_internal`（esp_wifi/lib）——根因是预编译库还停在旧 tag 的版本。用 `git -C $IDF submodule update --init --recursive components/bt/controller/lib_* components/esp_wifi/lib` 同步；若 esp_wifi/lib 因子模块内有本地改动 `Unable to checkout`，进该子模块 `git reset --hard <sha> && git clean -fd` 再同步。别去改源码符号。
- esp32s3 用 **xtensa** 编译器 `xtensa-esp32s3-elf-gcc`（不是 riscv），在 `~/.espressif/tools/xtensa-esp-elf/esp-14.2.0_*/xtensa-esp-elf/bin`。

## 并行度（关键）
- 多环境并行 LTO 链接会把 7.5G 内存 + 1.9G swap 吃爆，表现为 40 分钟 timeout 停在链接阶段、只生成 bootloader/partitions.bin 没有 firmware.bin。**必须串行编译**。增量缓存留在 `.pio/build_$ENV`，串行补编只需几分钟（实测 209 秒）。

## 路径与验证
- PlatformIO 的 firmware.bin 在 `.pio/build_$ENV/$ENV/firmware.bin`（双层子目录），不是 `.pio/build_$ENV/firmware.bin`；脚本里判断错了 merge 就不会执行。
- merge 命令：`python -m platformio pkg exec -p tool-esptoolpy -- esptool.py --chip esp32s3 merge-bin --output X 0x0 bootloader.bin 0x8000 partitions.bin 0x10000 firmware.bin`。
- 用 SHA256 对比重编产物与原版，可验证可复现构建（实测 Bruce m5stack-cardputer 重编 SHA 与原版逐字节一致）。

## 小海豚（Flipper-Zero-meets-M5Stack-Cardputer）
- **不是死路，能编**。正确仓库 `https://github.com/ElicoftZ/Flipper-Zero-meets-M5Stack-Cardputer`，分支 `Main`，Public、237M 完整源码、有预编译固件。之前记的「已私有/空壳/401」全错：clone 返回 401 是把分支名拼进仓库名写成 `...-Main` 导致的错误 URL；`applications/` 不空，.manifest 文件名是 `application.fam`（86 个）。完整可复现编译命令见 `references/dolphin-u219-build.md`。
- 报 `Missing application manifest for 'tagtinker'` 不代表源码残缺：这是 `fam_config.py` 的 APPS 列表里硬编码了 `tagtinker`，而本 fork 没带它的 `application.fam`。把那行注释掉即可，别据此判源码坏死。
- 用户说某硬件能用、且有人已部署成功时，不要拿 README 的 UNTESTED 标注去反驳、更不要据此判死路——按用户的硬件事实去编、去验证。README 明写 NFC 是 PN532 over I2C、ST25R3916 只出现在注释，但这不等于 U219 上不能用；真机是否读卡留给设备验证，不在编译阶段下结论。

## 配件支持与汇报（用户硬要求）
- 「编过」不等于「配件能用」。用户要的是功能完备、配件完美支持、配套文件丰富：板级头文件里的外设引脚必须按官方 PinMap 逐个对齐，错位就等于该外设没支持。判据是对照官方原理图/文档定案，不是对照 fork 源码现状——移植 fork 的引脚常整体错位。CC1101/U219 的正确值与 SW1 身兼二职的坑见 `references/dolphin-u219-build.md`。
- 汇报固件成果时按层分开、如实标注，别把「编过」说成「全部能用」：① 固件本体能否启动 ② 各外设引脚是否已对齐 ③ 驱动是否真的匹配硬件（编译通过但驱动对不上＝该外设点不亮，必须点名）④ 配套文件是否备齐。哪层没验证就写未验证。
- 判断编译真成功只认产物，不认脚本 exit code：脚本里 `tee` 会掩盖内部 RC，之前多次 exit 0 但内部 `BUILD_RC=124`。认 `Project build complete` + `furi_esp32.bin` 非空 + ELF 非 0 字节。链接中 ELF 显示 0 字节是正在写，不是失败。
- Bruce（PlatformIO）单环境 `pio run -e <env>` **不打印 `Project build complete`**（那是多环境 run 的串）；成功判据改为日志 `[SUCCESS] Took ...` + 显式记录的 `BUILD_RC=0` + 合并 bin 有效（magic e9 / 分区 0x8000 处 aa50）。
- 仓库自带配套资源（如 `sdcard.zip`）就是「配套文件丰富」的现成来源，解压入库即可，别自己从零攒。容器里常没 `unzip`，用 venv python 的 `zipfile.ZipFile(...).extractall(...)` 解压。
- 审计「固件到底有哪些功能」看 `fam_config.py` 的 `APPS` 列表（这才是真编译进固件的集合），别拿 `find -name application.fam` 的全量清单当真；板级排除逻辑（如无 RDM6300 排除 lfrfid、无 PSRAM 排除 wolf3d）在文件尾部 `_boards_without_*` 集合里，逐个核对。硬件本身没有的（BOARD_HAS_*=0）不算固件缺功能。

## 深度汉化（用户硬要求）
- 用户要「深度汉化」时，Flipper 系 fork（小海豚）与 Bruce 机制不同：Flipper 系是硬编码英文+绘制层拦截（流程见 `references/flipper-zh-localization.md`）。但**实测：本项目的 Bruce（firmware-main，BRUCE_VERSION=dev）根本没有 i18n 机制**——无 `bruceTranslate()`/translate、无语言包/字典 JSON、无语言配置项，UI 字符串全是源码硬编码字面量；`SMOOTH_FONT` 只是 `#define 1`（TFT_eSPI 内置点阵字体），无 CJK 字库。所谓 Bruce JSON 字典+bruceTranslate 不适用于此版本。
- Bruce 汉化只能改源码显示字符串层：二级菜单标签在 `src/core/menu_items/*.cpp` 的 `{"label", cb}` 字面量；**顶层菜单名 `getName()` 是逻辑标识**（`disabledMenus` 隐藏应用 + 串口 `appname.equalsIgnoreCase()` 依赖），只能加显示名覆盖函数（如 `main_menu.cpp` 的 `zhDispName()`），绝不可改构造名。
- Bruce-ZH 资源目录（`06_Resources/Bruce-ZH`）实为 Flipper 线资源：sdcard.zip 是 Flipper SD 包，manifest 指向 zh_dict.c/u8g2 wqy12，language/dictionaries/fonts 均空——**不能当作 Bruce 中文语言包复用**。
- Bruce 中文字体是硬骨头：TFT_eSPI `drawString()` 在 `font==1` 会改用 `setFreeFont()` 载入的 GFXfont（TFT_eSPI.cpp:5566），可生成子集 GFXfont（Pillow+NotoSansSC，Adafruit 1bpp 格式）；但 `loopOptions()` 用固定行高（FG*LH/FM*LH）排版，中文 12–16px 会行重叠——字体接入=排版改造+真机迭代，单回合别虚报完成，先生成字库作 staging asset 并如实标注 layout=false。
- 核心结论：有统一绘制入口（`canvas_draw_str`→`u8g2_DrawUTF8`）就单点拦截查表替换，不用改几千处源码；u8g2 自带 wqy12 GB2312 全汉字库（208KB），不用另找字库。
- **刷出来「一半中文一半英文」＝字典漏词，不是机制/字库/刷机问题；交付前必须做覆盖率审计**，方法见 `references/flipper-zh-localization.md`「覆盖率审计」节，脚本 `scripts/zh-coverage-audit.py`。
- **汉化有两层，别只做一层就报全中文**：① 字典 hook 层（`zh_lookup` 拦 `canvas_draw_str*`，覆盖按钮/菜单/状态文字）；② 数组字面量层（应用名/菜单项写在 `application.fam` 的 `name=`、`generated/applications.c`、各 `*_scene_start.c` 数组里，不走 hook，必须直接改源码字符串）。覆盖率审计只统计 ①，所以「覆盖率 90%」≠ 界面全中文——截图里 `Applications / Pong / Universal Remotes` 这类残留就是 ② 没改。
- **翻译口径（用户硬要求）**：信达雅；先找中文世界现成译名，按 `references/flipper-zh-localization.md`「译名来源」的优先级查，找不到才用中英对照（`中文(English)` 短格式），**禁止自己造译名**——自造过 `泛洪`（应 垃圾信息）、`寻找Flipper`（应 查找我的设备）、`学习新遥控器`（真机 UI 是 学习新遥控），全被现成译名打回。
