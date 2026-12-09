---
name: m5stack-firmware
category: engineering
description: "Use when building or flashing M5Stack ESP32 firmware."
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [M5Stack, ESP32-S3, PlatformIO, 固件, 嵌入式, Cardputer]
    related_skills: [rootless-service-ops, cloud-drive-bulk-fetch]
---

# M5Stack / ESP32 固件：搭环境、写、烧

## When to Use

- 用户买了 M5Stack 板子（Cardputer / Cardputer ADV / StickS3 / AtomS3 / StampS3 / StopWatch）或问“这块板能干什么、要不要买”
- 要在无桌面的服务器上装 ESP32 工具链、写固件、编出 `.bin` 交给用户烧
- 要判定某个淘宝/视频里的设备到底是哪一款
- 做 M5Stack CoreP4X（ESP32-P4 + 480×480 触屏 + C6 SDIO Wi-Fi）的固件——它走官方 ESP-IDF v6.1 例程，不是 PlatformIO；工具链安装坑、独立组件结构、LVGL lv_timer 规避锁 API 见 `references/corep4x-idf.md`。配 HomePod 歌词屏的完整链路见 `synced-lyrics-display` 技能。

**分工前提**：用户出硬件、定用途，环境、烧录说明由助手负责；**固件优先级是“先给别人的成熟包，再谈自研”**。社区里已经有能用的中文固件时，自研版不作为交付物出现——用户对自研固件的评价是“你最多能改改包儿，你写不了包儿”，一旦自研版出现黑屏、英文界面或功能比社区少，信任直接归零，后面再解释都没用。自研只在两个条件同时成立时才提：社区确实没有这个用途，且用户点名要你做。**用户报「某个固件不可用」时先分辨它是基线改造还是从零生成**：只有一份孤立源码、没有 bootloader/分区表/屏幕驱动这些既有件的，就是从零生成，一律作废——不修、不调阈值、不请他陪测，直接换回成熟包。修从零生成的东西等于把自研路线的坑再走一遍，而且用户只会记住「又给我一个不能跑的」。

**没调研就把「不支持」说出口，等于宣判自己白干**：判定某功能「没有 / 不支持 / 走不通」之前，先查官方 wiki + GitHub 源码 + 现成固件（Bruce 这类成熟项目基本都有），拿源码里的字符串和接口名坐实，再下结论。曾经据一块板串口静默就说「Bruce 没有串口 CLI、得自己重新埋点」，而官方 wiki 与 `serialcmds.cpp` / `webInterface.cpp` 里明明有 `info/screen/free`、`/cm`、`/getscreen`——用户为自研包烧了约 10 亿 token 且不如公开方案，为此发火。判「有没有」用源码和文档，不用一次探测失败；判「能不能用」用真机证据，两者都不靠猜。调研没做到位比能力不够更不可接受。

**需求确认要带着调研结果去，别空手问**：用户要的是先把同类产品能做到什么调研清楚、列成带选项的清单让他挑，再落地；还没看过别人怎么做就抛「你要哪些页面/功能」会被直接顶回来。写码前的确认是「拿调研结果确认」，不是从零发问。

**审美判断找公认好看的成熟项目对标，不靠自己主观说好看**：用户判断界面好不好看只认公认参照和真实渲染图，文字描述无效；助手自认好看的科技 HUD 数据面板会被直接否掉。拿成熟项目或真实物件（腕表、官方表盘）当标尺，再出图给他选。

**当裸开发板看，别当整机产品做**：用户明确要求把 Cardputer ADV 当「一块只需要部署那几个功能的 ESP32 开发板」看，而不是当卡片电脑/整机产品去堆体验（原话「就这么简单的几个功能花了那么多算力，做出来还跟屎一样极致的烂」）。几个核心功能真机稳定能用，比套一堆自研 UI 壳、堆一堆没验证的页面值钱；时间算力花在「功能真能用」上，不花在界面包装和炫技上。这条压过本技能里所有「做漂亮界面/加更多功能」的建议——他要的是能用，不是好看，也不是功能多。

**中文是硬门槛**：用户看不懂英文界面（原话“全是英文我哪看得懂”）。任何要推荐或要交付的固件，第一步先确认它有没有中文 UI，判定方法见 `references/cardputer-community-firmware.md`「中文界面固件」一节——按 README 写着 CN 就信，等于把英文包发给他。**只要部分中文就不算交付**（用户「我需要的是全中文啊」）：字典路由的汉化必须量化覆盖率、按缺口补齐再编译，字典漏词时英文原样显示不报错，别把「能显示中文」当成「全中文」；覆盖率审计方法见 cardputer-firmware-compile 技能里的 flipper-zh-localization 汉化参考文件与 zh-coverage-audit.py 脚本。

**长调试的汇报口径**：这类固件调试一拉就是几十轮，用户明确受不了满屏推理（原话“你回消息太满了！忍不了！”）——实测完只回结论 + 关键证据 + 边界，短句，不写过程、不分段汇报。他还有一句口径要一起遵守：这些多半是“常见错误、常规思路”，按常规 bug 查（路径、生命周期、驱动 API 限制），别包装成疑难杂症。汇报时把“帧发出去了”和“目标真的掉线”分开说，不夸大。

**长验证必须并发，别串行傻等**：用户对“干活慢、一条道串行等刷机/等日志”极度反感，视为浪费时间。固件验证链（编译→合并→刷机→等待→拉日志→刷回）整条丢后台 `terminal(background=true)` 跑，不占对话；等待窗口同时开另一条线做纯静态代码复核，两条线并行出结论——曾出现真机验证还没跑完、静态复核已先一步找出两个致命 bug 的情况。回话先说“派了什么”，再等结果，不先铺方案和预计时长。

**用户不在家且说“别停、别二次确认”时，自主推到硬边界再收尾**：编译→推 bin→刷机→抓日志→功能审计整条链自己跑到头，只有“必须真人上手摸/连网/听声音”的项（触摸坐标准不准、IMU 各 App 方向、Wi-Fi/BLE、音频）才算硬边界——这些替不了，明确列出交回；凡靠日志和刷机能自证的项别留到用户回来再说，也别为这些回头找他二次确认。收尾汇报固定两段式：已跑通的（附日志铁证）／剩下做不了的（硬边界），短句、结论先行；他只发一个“？”催进度时回一条当前状态即可，不要重启动整条链。

**互不相关的代码改动并行做，各进隔离副本再合并**：用户要"能并发的都并发"时，把互不依赖的层各复制一份完整工程到 `cache/scratch/<层名>/`，每个代理只在自己副本里改、自己编译，通过后只把改动的那几个文件 `cp` 回主工程，最后全量重编一次。先 `diff -rq --exclude=.pio` 核对各层改的是**不同文件**——同改一个文件的两层不能并行；合并前把主工程将被覆盖的文件备份到 `cache/scratch/before_*`。单板物理刷机链之外，这才是真正能并行的部分。

**嵌套并发不会翻倍，别再往里套**：所有并行层最后都汇到"一次合并编译 + 一块板子串行刷机验证"这个单点，往子任务里再派子任务只增加合并冲突、不提速。用户问"并发里再并发是不是翻倍"时直接说清硬串行点（单板、单射频、物理刷机），别承诺翻倍，也别为了显得在干活就嵌套派单。

## 0. 先定型号，再动引脚

型号错一位，引脚全错，编出来的固件刷上去就是黑屏或死机。识别顺序：屏幕丝印 → 机身贴纸 → 视频/商品页型号 → 最后才靠外观猜。

| 型号 | 核心 | 关键差异 |
|---|---|---|
| Cardputer ADV（K132-ADV） | 可拆 Stamp-S3A（ESP32-S3FN8, 8MB Flash） | 1.14" 屏 + 56 键 + 1W 喇叭 + ES8311 + MEMS 麦 + 3.5mm |
| Cardputer | StampS3 | 上一代，键盘/屏同族 |
| StickS3 | ESP32-S3-PICO-1-N8R8 | 8MB Flash + 8MB PSRAM，ES8311 + AW8737 + MEMS 65dB + 250mAh |
| StopWatch（C152） | ESP32-S3R8 | 16MB Flash + 8MB PSRAM，1.75" 圆 AMOLED 触控 + BMI270 + 震动 |
| CardputerZero | Raspberry Pi CM0（Linux） | **不是 ESP32**，$89，CM0 四核 A53 + 512MB，跑 microSD 系统 |

**易混两对**：`CardputerZero` 是 Linux 掌机，与 `Cardputer ADV` 不是一回事；`StickS3` 是整机，`StampS3` 只是核心模块，两者板定义不同。用户口误很常见（“zero”“s3”），先确认再报规格。

**StopWatch（C152）没有旋钮/表冠**——那是 M5Dial。C152 只有两个可编程按键 + 全屏触摸 + 振动，设计交互别把旋钮当输入。

出厂预装的第三方固件（如 claude-desktop-buddy 这类桌面外设）与本地用途无关，硬件没买错，重刷即可——不要建议退货。

给这些板子做实体件（热靴支架、夹持件、外壳）走 `3d-printable-part-design` 技能，别临时现编建模流程；设备三围和腔体余量都在那里。

## 1. 环境（Linux 无桌面、容器内）

```bash
python3 -m venv /opt/data/tools/pio-venv
/opt/data/tools/pio-venv/bin/pip install -i https://pypi.tuna.tsinghua.edu.cn/simple platformio
export PATH=/opt/data/tools/pio-venv/bin:$PATH
export HOME=/opt/data/home            # 核心目录 = $HOME/.platformio
export HTTPS_PROXY=http://127.0.0.1:7890   # 装平台/工具链必带，直连 GitHub 是 0 字节
pio pkg install -g -p espressif32
```

- **`HOME` 决定 `~/.platformio` 落在哪**，查不到目录时先 `echo $HOME`，别去猜 `<本机凭据文件>`。
- **已有 `packages/`、`platforms/` 缓存就别重建环境**：容器里常缺 `pio` 可执行（只有平台描述缓存），但 `/opt/data/home/.platformio` 下工具链和平台都在。用系统 python 建 venv（`/usr/bin/python3.13 -m venv /opt/data/cache/pioenv`，hermes 自带解释器版本太新、可能没有 pip 也不在 PlatformIO 支持范围），`pip install platformio==6.2.0` 约一分钟，然后 `PLATFORMIO_CORE_DIR=/opt/data/home/.platformio pio run` 直接复用缓存——ADV 整工程从零到 `SUCCESS` 57 秒，不必重下 1 GB 工具链。
- 工具链约 1 GB（`toolchain-xtensa-esp-elf` + `toolchain-riscv32-esp`），装完再看 `packages` 目录大小判断是否真装完：几 MB = 只装了平台描述文件，还没下编译器。
- 后台跑安装时可能出现 `tcsetattr: Inappropriate ioctl for device`——不是故障，重跑即可；装完以 `pio run` 能否编过为准，不以日志尾行为准。

## 1b. 多板型并行编译：零成本把服务器跑满

用户要求零 API 成本把服务器跑满、做大编译工程时，正解是**用本地 CPU 并行编译多个真实板型固件**，不是开付费 agent 任务（无脚本 agent 任务正是烧钱主因）。Bruce 这类大工程在 PlatformIO 下有 90+ 个 env，挑 4 个不同板型同时编、每个独立 build/cache 目录，4 核吃满且成本为零。已验证组合：`m5stack-cardputer`、`Marauder-V4-V6`、`CYD-2432S028`、`elecrow-35B`。

脚本骨架（每个 env 一个后台 `terminal(background=true)`，或脚本内起多个子进程 `wait`）：

```bash
B=<Bruce firmware-main 路径>
PIO=/opt/data/home/.platformio/penv/bin/python
export PATH=/opt/data/home/.platformio/penv/bin:/usr/bin:/bin
export PYTHONPATH=
unset PYTHONHOME PYTHONPATH VIRTUAL_ENV
export HTTP_PROXY=http://127.0.0.1:7890 HTTPS_PROXY=http://127.0.0.1:7890
export http_proxy=$HTTP_PROXY https_proxy=$HTTPS_PROXY
for E in m5stack-cardputer Marauder-V4-V6 CYD-2432S028 elecrow-35B; do
  PLATFORMIO_BUILD_DIR=$B/.pio/build_$E \
  PLATFORMIO_BUILD_CACHE_DIR=$B/.pio/cache_$E \
    $PIO -m platformio run -e $E >log/$E.log 2>&1 &
done
wait
```

- **干净 PATH 是硬要求**：不把 `PATH` 收敛到 penv + `/usr/bin:/bin` 并 `unset PYTHON*`，PlatformIO 的 framework 脚本会 import 到 Hermes 自带 Python 3.14 的 `pathlib`，抛 `TypeError` 秒挂。这不是缺包，是路径污染。
- **干净 PATH 会连带丢掉代理**，必须在脚本里重新 export 大小写两套代理变量，否则卡在 `Installing esp32-core-*.tar.xz Downloading 0%`。
- **每个 env 独立 `PLATFORMIO_BUILD_DIR` / `PLATFORMIO_BUILD_CACHE_DIR`**，否则并行进程抢同一 `.pio` 锁互相阻塞或写坏产物。
- **先单 env 短 timeout 验证再全量并行**：`timeout 180 $PIO -m platformio run -e <env>`，日志满屏 `Compiling ...cpp.o`（如 `IRremoteESP8266`）且 rc=124（超时）＝编译正常只是慢，不是失败；出现 `TypeError` / `FAILED` 才是真失败。别把超时当失败停掉。
- 后台长任务一律走工具的 `terminal(background=true)`，别用 `nohup`/`disown` 包一层；写报告 + 分 env 日志，完成后读 `.rc` 与日志核产物。

## 2. 工程最小骨架

```ini
[env:cardputer_adv]
platform = espressif32
board = m5stack-stamps3
framework = arduino
monitor_speed = 115200
board_build.partitions = default_8MB.csv   ; 8MB Flash 板子的 A/B 双 OTA 分区，不带这行 OTA 无处可写
build_flags = -DARDUINO_USB_CDC_ON_BOOT=1 -DBOARD_HAS_PSRAM=0
lib_deps = m5stack/M5Unified, m5stack/M5GFX
```

- **板定义挑“核心模块名”，不挑整机名**：ADV 的核心是 Stamp-S3A，所以用 `m5stack-stamps3`。整机名在 PlatformIO 里往往不存在，硬塞会报 unknown board。
- **先查变体存不存在，再报 board 名**：`ls $HOME/.platformio/packages/framework-arduinoespressif32/variants | grep -i <型号>`。新整机常常没有变体（StopWatch 就是：只有 dial，没有 stopwatch），Arduino 核心直接编不过。StopWatch 走 M5Stack 自家板包（板管理 ≥3.3.7、开发板选项 `M5StopWatch`、M5Unified ≥0.2.15、M5GFX ≥0.2.21）或自写 board json；先确认路线再答应交付时间。**光看版本号不够，直接 grep 库源码里的 board 枚举**：`grep -rn "board_M5StopWatch" lib/M5Unified/src`，0 命中就说明这一版库不认这块屏和电源管理，编出来的固件刷上去是背光亮、画面全黑——用 0.2.29 给 C152 编固件就是这么翻车的，0.3.0 才有原生支持。同理，拿 `esp32s3box` 这种“同芯片不同整机”的板定义去顶替，Flash/PSRAM 参数对了也没用，屏幕、PMIC、音频的初始化全不对。
- 没有现成板定义时（例如新整机），两条路：优先**自建 board json**（`board = boards/<name>.json`，PlatformIO 支持相对路径），把 `flash_size`、`psram_type`、`partitions` 一次写全；实在不想建就退到同芯片通用板（`esp32-s3-devkitc-1`）+ 显式写 Flash/PSRAM 尺寸。现成模板见 `templates/sticks3-board.json`（8MB Flash + 8MB octal PSRAM）。
- **库版本只钉 M5Unified，不要同时钉 M5GFX。** M5Unified 自己会解析 `M5GFX >= 0.2.35`；再写一行 `m5stack/M5GFX@^0.2.9` 会让 libdeps 反复重下 40 MB 包并以 `PackageException: Could not install package` 收尾，看起来像网络问题，实际是版本约束打架。
- 库能力靠 `#if __has_include(<M5Cardputer.h>)` 兜住：库对新型号支持不全时，退化到只用 M5Unified 的显示与音频 API，而不是让整个工程编不过。
- **中文显示用 M5GFX 内置 efont，别去找第三方字库**：`canvas.setFont(&fonts::efontCN_12)` 就能打汉字（另有 10/14/16/24 号；TW/JA/KR 同族，同一套 API）。它是 U8g2 变体格式，链接器 `--gc-sections` 只保留被引用的字号：12 号 213,444 字节，固件从 1.33 MB 涨到 1.51 MB，8 MB 板完全放得下。**默认 ASCII 字体画中文不报错**——编得过、刷得进，屏幕上是方块或花码；接手别人写的固件发现中文乱码，先查有没有切字体，再怀疑字库。确认字库真进了固件：`readelf -sW firmware.elf | grep efont`，`lgfx_efont_cn_12` 的 size 要等于源码里 `[...N]` 的 N；核单个汉字在不在库里跑 `scripts/check-efont-glyph.py 中文配网`。
- **能编译不等于能操作**：`M5Cardputer` 键盘 API 是否覆盖新型号（ADV 的 56 键矩阵与上代不同）在实机上才验证得了。需要配网/调参这类输入时，优先把交互放在网页端（SoftAP + 表单），不把功能压在未验证的键盘映射上。

## 3. 固件设计规矩

配网、自动连网、WiFi 连不上的排查口径与代码模板见 `references/wifi-provisioning.md`。

**给 StopWatch C152 做名表赏析 / 表盘类页面**：手绘矢量路线与高清底图路线都已被用户明确否决（见下方），别再回头做。iris 加一页要同步改 7 处平行表、漏一处就黑屏的坑见 `references/iris-stopwatch-watch-museum.md`；**现行路线是「移植成熟表盘引擎」——用户二选一选了 soRound_os（C+ESP-IDF+LVGL9，62 款现成表盘），决策经过、ESP-IDF 环境坑、16MB 适配全在 `references/soround-c152-porting.md`，动手前必读。**

1. **先出自检固件，再写业务**。第一版只做：屏幕亮 + 打印型号/分辨率、按键读得到、喇叭放一段、麦克风电平条会动。硬件全绿之后才叠功能，否则出一堆 bug 分不清是代码还是接线。带屏带震动的整机（如 StopWatch 这类圆 AMOLED）自检项固定为：屏方向与圆心对齐、触摸坐标对得上、震动强度分档、IMU 抬手阈值——这四项实测完，后面加什么都在这个底座上，不用回头查硬件。
2. **音量与时长要有上限**。喇叭满功率长时间跑会烧音圈、也会让板子过热；代码里设 `VOL_CAP` 与自动静音超时（无操作 N 秒回落待机）。
3. **无键盘机型（Stick 系列）不能照抄带键盘的交互**。用单键短按/长按循环切模式，屏幕自动轮播状态；每块板子一个用途，别做通用遥控器。
4. **引脚以官方 pinmap 为准，不从另一机型继承**。ADV 与老 Cardputer 键盘矩阵不同，照抄会得到乱码按键。
5. **多板协同时按角色分工**：一块做采集/触发（按键、传感器、NFC 贴卡→HTTP 调用），一块做输出（屏、声、震动）。别指望一块小板同时干完。
6. **主界面做横向滑动卡片（carousel）；网格只在子菜单项目多时兜底，列表一律不做。** 参照物是官方 Launcher 的主菜单和 Sparks 那种彩色卡片：中间一张大卡完整显示（分类小字 + 图标 + 中文名），左右各露出半张缩小、压暗的邻卡，底部一排圆点标当前位置；按左右键切换，主卡缓动滑出、邻卡推进放大。用户对纯网格的评价是「太难看、看着不高级」，对列表是「顾头不顾腚」——拿网格方案出来之前先想到这两条。**卡片上那个快捷键字母是真键位**（W 开扫描、A 去认证、P 开门户），ADV 有 56 键，按字母直达比方向键挪格快得多，它要画成实心彩色徽章，不是装饰。carousel 的坐标、邻卡压暗与「邻卡不画文字」的坑见 `references/ui-mockup-rendering.md`。网格兜底时：一个功能一个格子，格内画图标 + 中文名，选中格整格反色 + 描边，按键只算行列索引（`idx = row*COLS + col`），换页按行滚动。**240×135 上 4×3 的实测数字**：起点 `y=28`（状态栏 13 + 标题 12 + 分隔线）、格子 `55×33`、水平间距 3、垂直间距 2 → 右边界 `4+55*4+3*3=231`、下边界 `28+33*3+2*2=131`，正好剩 4 px 余量。想再留一条底栏提示，`ch` 得压到 29 以下；**先算 `y0 + ch*rows + gy*(rows-1) ≤ H-4` 再画**，算漏就是第三行被底栏压住、文字截断（真踩过，靠看渲染图才发现，光算坐标看不出来）。**写固件前先出设计稿给他挑**：用户判断“界面好不好看”只认图，文字描述无效——用 PIL 按 240×135 真实分辨率渲染 2–3 套配色，放大后横拼成对比图发过去，字体获取、PIL 坑和自检循环见 `references/ui-mockup-rendering.md`；设计稿用的 TTF 只给 mockup，固件里仍走 `fonts::efontCN_12`，别把整套字体编进 bin。**列表式菜单是错的架构**：每加一项就要重算 y 坐标、把下面全部内容往下挪，加到十来项必然挤成一堆——用户对这一步失败的评价就是“顾头不顾腚”。布局常量（列数、格宽、间距、顶栏高）先集中定义一次，功能只往格子里填。
   以下五条是十个社区固件逐行读出来的共同做法，照抄就能少返工：
   - **先定字符格再算行列**：行高（8 px）、列宽（6 px）写成常量，列数 = 屏宽/列宽、行数 = 屏高/行高，再留顶栏底栏；240×135 上自然算出 4×3 或 6×2，不靠手调坐标。
   - **菜单用「标签 + 回调」的数组驱动**：`struct Option { const char* label; void (*fn)(); }`（社区多用 `std::vector<Option>` 配 `loopOptions`），画格子只读 label、回车只调 fn，加功能 = 数组多一行，布局代码零改动。
   - **键盘先试 I2C 再退 GPIO**：ADV 的 56 键走 TCA8418，老 Cardputer 走 GPIO 矩阵；两份实现都留，运行时探测谁在总线上，别按机型 `#ifdef` 硬分叉。
   - **中断里只置标志位，排空 FIFO 放主循环**：ISR 里做 I2C 读、打日志、刷屏都会挂死；边沿用 `FALLING`（INT 低有效），主循环一次把 FIFO 读干净再处理。
   - **清配置用改名不删文件**：重置前把配置改成 `.old`，用户后悔能捡回来，也方便对拍是哪一版坏的。
7. **联网失败必须把原因打到屏幕上，不许盲等超时只返回 false。** `connectSTA()` 超时前存下 `WiFi.status()`，在配网/热点那一屏同时显示失败的 SSID 与状态码（1=找不到这个 AP、6=密码错、4=握手失败、5=连上又掉）。没有这个码，用户能提供的只有“连不上”四个字，一次只能验一个假设。
8. **写新固件前先定架构，不临时发挥。** 开工前先翻 `03_Research/设备/Cardputer固件开发方法论.md`（由 10 个社区优秀固件逐行精读汇总），照它的工程骨架、布局公式、按键状态机、配网流程走；方法论里没覆盖的，先补方法论再写代码。读别人源码要逐行读完，只看 README 或目录结构不算学过——用户原话：“我可以不读代码，但是你一定要一行一行的去读代码”。
   **源码之外还要读别人写的规范，不能只靠自己总结**：各仓库自带的 `docs/`、`CONTRIBUTING.md`、`ARCHITECTURE.md`、awesome 生态清单、ESP-IDF 官方编程指南（重连/NVS/重启策略）、LVGL 的 layout 文档、PlatformIO 的 lib_deps 与 board 规范，都要真读并标出处。方法论里把来源分成两类写——A 是从源码里读出来的做法，B 是文档里写明的规范；两边冲突时单独列出来给结论，不要揉成一段。用户原话：“你自己总结的是一方面，另一方面你也要看别人总结的东西”。
9. **要他「整合一个固件包」时，先交功能清单和出处，确认后才动手。** 每项写清三样：功能名、出自哪个仓库的哪个文件（`repo/路径/文件.cpp:行号`）、是否依赖外接模块；把「板载零外设就能跑」的那批单独标出来，再列被排除的（NFC、Sub-GHz、NRF24、LoRa、GPS 这类要插 Cap 的）。他的原话顺序就是「先给我汇报功能和出处」。整合形态固定为**一个主菜单 + 若干独立模块，共用同一套 WiFi/BLE/SD 驱动**，不是把十来个 app 各写一遍拼在一起——后者加第三个功能就开始互相踩全局变量。

**用户说「参考我自己的 X 项目，把里面的模块放进固件」时，先去读他那个项目，不要先写规格。** 这是把另一个已有软件项目移植进固件，来源是用户自己写的、他熟悉的东西，搬错方向他一眼看穿。三步固定：① 在工作台 `01_Projects/` 找 PROJECT.md、在 `/opt/data/work/` 找本地 clone，PROJECT.md 给设计哲学、源码给真实首屏；② 逐行读首屏代码（`<repo>/app/index.html` 的首屏区块 + 卡片定义 + 核心算法），数清每块的数据来源；③ 按屏幕和 Flash 分诊，写「搬 / 部分搬 / 不搬」三栏结论再动手。

**源项目离线，移植就离线——按它的哲学搬，别按名字发明数据源。**「联网国风时钟」不等于「联网拉免费黄历 API」：用户的历法项目是零联网、纯本地、可离线的，铁律是只显示事实不下断语；搬进 ADV 就保持本地算法为主、联网只做 NTP 校时，把离线项目改造成 API 依赖是背道而驰，而且他最恨假 API 和写死的假数据。小屏只搬能在本地算或查表、断网可用的核心几块，图片素材/完整排盘引擎按 8MB Flash 预算直接砍——只搬重视图的残片就是花架子。分诊判据、四柱口径（用源项目 `resolvePaipanTime`，不用钟面小时÷2）与实战三栏结论见 `references/porting-user-project-to-firmware.md`。
10. **每一页都是「状态栏 + 内容区 + 底部按键提示条」三段，按键表由页面自己声明。** 汉化不止主菜单——分类标签、列表内容（锁/开、5G/2.4）、设置项与取值、计数（「7 个」）、错误提示全中文，交付前把屏幕上会出现的字逐条过一遍。提示条用键帽样式（圆角块里放键名，右边跟动作），按键列表交给同一个 `hintBar(hints)` 组件按总宽居中排，不写死坐标；**页面怎么变提示就跟着变**：主菜单 `左右 切换 / OK 进入 / ESC 返回`，列表页多 `R 重扫`，设置页 `左右 调节`，BadUSB 运行中只剩 `ESC 中断`。新页面没有按键表就是漏做。
   功能页只有三种形态，照形态套，不要每页现编布局：**列表型**（WiFi/蓝牙扫描、文件、设置、红外码库、自检）、**状态型**（去认证、抓握手包、钓鱼门户、蓝牙广播：目标卡 + 两个大数字 + 一行当前动作）、**图形型**（信道占用、信号强度）。套不进去的只有三处，各有固定解法：红外码库按品牌拆小文件逐步读、不整包进内存（ADV 无 PSRAM）；钓鱼门户不滚日志，只显示「已连接 N 台」+ 最近一条，全量落 SD；BadUSB 执行中 ESC 必须立刻中断。三段式坐标、键帽排布、小字号字形坑与右端多列算法见 `references/ui-mockup-rendering.md`。
   **同一份扫描数据做两种视图：列表 + 雷达。** 雷达图是用户点名要的“可视化”——圆心是自己、三道同心圆分近/中/远、青色扇形扫过留尾迹、光点颜色按 RSSI 分档（>-55 红、>-70 橙、其余青）、外圈加半透明光晕、右侧竖排信号最强的五个并标“近/中/远”。**角度必须当面说清是算出来的**：ADV 没有定向天线，测不出方位，用 MAC 哈希取固定角度（同一设备每次停在同一位置，看着像真定位），只有半径（RSSI 换算）是真距离。口径统一为“能看附近有几个热点、谁离得近，不能定位到哪个方向”——界面越像雷达越容易让人以为能定位，先讲原理再给图。
11. **没有 microSD 也必须能正常开机**。`SD.begin` 超时压在 1 秒内，失败不阻塞、不崩溃；依赖卡的入口（红外码库、文件管理、钓鱼门户模板、BadUSB 脚本）卡片灰显、进页提示「未检测到存储卡」，插卡免重启即启用，自检页把 SD 项显示为「未检测到」。抓握手包属于“能抓不能存”——内存里看得到数量、关了机就没。**能根治这条的是 8MB Flash 里划约 2MB LittleFS 预置资源**：二十来个常用品牌红外码、一套门户模板、几个 BadUSB 示例编进固件，卡只用来扩容量和存日志/截图/pcap；**不要为这条去改分区表**：8MB 的 `default_8MB.csv` 本来就在 `0x670000` 留了 1.5MB spiffs 区，直接 `LittleFS.begin(true, "/fs", 10)` 占过来（format 参数给 true，首次自动建好），四模块里 `SD.xxx` 全部收口成一层 `storeOpen/storeExists/storeMkdir/...`，插卡自动走卡、拔卡回落内部——分区不动，G0+插线永远能回下载模式，也不用冒改表刷死的风险。**传给 `LittleFS.xxx` 的路径绝不能带 `/fs` 前缀**：挂载点本身就是 `/fs`，`mapPath` 必须把 `/sd/xxx` 和 `/fs/xxx` 都剥成 `/xxx` 再交给 LittleFS，否则实际写成 `/fs/fs/xxx`、父目录不存在、`open("w")` 必失败且 `exists=0`——这是「挂载成功、写不进去」最隐蔽的一种。做法与目录约定见 `references/multi-module-firmware-integration.md`。
12. **每一页进门前先给一屏「怎么玩」，这是交付要求不是附加项**。把每页三行操作说明写成一张常量表（`HELP_TXT[]`）+ 一个 `drawHelp(idx)`，`drawPage()` 开头判断说明层标志位并优先绘制，任意键关掉再进实际操作。用户的原话是「这些体验的方式方法也要写在这个固件里」「我要自己能够去体验的」——功能能跑但没人知道怎么玩，等于没做。做完 grep 一遍常量表的条数是否等于页面数。
13. **并行把模块派给多个子代理之前，先把基工程里真实的扩展点贴进任务说明，不要凭记忆写接口。** 一次七个模块并行开工，说明文档里写了基工程根本不存在的 `registerPage`/`Page` 结构，七份代码就各自造了一套互不兼容的注册表，合并阶段全靠人肉正则清理；根因是文档错，不是子代理错。派活前固定三步：`grep -n 'enum .*Page\|case PG_\|drawPage' src/main.cpp` 拿到真实分派点 → 把签名原文（含 `Enter/Leave/Draw/Tick/Key` 五个入口的确切名字与参数）写进任务文件 → 再补一句「不许自建页面注册表，页面分派只允许出现在 `main.cpp`」。
14. **用户要「源码保留、固件里去掉某些功能」时，加一层显示白名单，不要删功能数组。** 用户区分得很清：源码留着以后改别的功能用，固件菜单里不出现。功能源码、`MENU[]`、各页 `Enter/Key` 全部保留，只加可见白名单 `static const int VIS[] = {1,2,3,...}`（存真实下标）+ `visPosOf(realIdx)` 反查；菜单数量、左右导航（`(sel+dir+VIS_N)%VIS_N`）、绘制、OK 进入全部走「可见下标 ↔ 真实下标」转换：画卡片用 `MENU[VIS[sel]]`，进入时 `int real = VIS[sel]` 再按真实下标分发，帮助页 `g_help` 也用真实下标。保留「关于本机」作为看固件版本的入口；自检、工具这类低价值展示项从白名单摘掉即可。**直接删 `MENU[]` 条目会让 `g_menuSel`/`g_page` 的硬编码映射整体错位**——第 k 个可见位置不再是原来的功能，点进去进错页或黑页。改完必须真机逐格点一遍验证映射，别把「源码改了」当「固件对了」。
15. **加用户可见的全局开/关设置（如设置页 WiFi 开关）时，落一个全局 enable 门，别只在切换那一刻改 WiFi 状态。** 后台日志上报、心跳、FW 检查会在你关掉后走同一条联网入口把 WiFi 连回来——现象就是「关了又自己连上」。固定四件：全局标志（如 `s_wifiEnabled`）在唯一联网入口（`netupEnsureSta` 内的 `ensureSta`）开头拦截，关时 `WiFi.disconnect(true); WiFi.mode(WIFI_OFF)`、开时恢复；NVS 持久化（`putUChar/getUChar`，默认开）；开机 `settingsApply()` 后按持久化值调一次 `netupSetEnabled()`；切换当下立刻调一次让效果即时生效。验证真关断看服务器日志是否再无心跳/上报，别只看屏幕显示。

## 4. 交付：给 `.bin` 或双击刷机包，别让用户装环境

```bash
pio run                      # 编出 .pio/build/<env>/firmware.bin
```

- **自研固件必须自带中文界面**：菜单标签、状态提示、网页表单全中文，`fonts::efontCN_12` 是默认要求而不是加分项。交付前截图或逐条核一遍屏幕上出现的字，别留英文按钮。接手别人固件做汉化、要摸清可翻文案有多少时，先读 `references/l10n-string-extraction.md` 的扫描方法（按渲染调用点定位，全量扫字符串会卷进一半协议名/设备名噪音）；现成工具在工作台 `09_Projects/ADV-MSP/04_资源库/scan_strings.py`。
- 用户手上是手机或普通电脑，**不要让他装 PlatformIO / Arduino IDE**。
- **`.pio/build/<env>/firmware.bin` 不能直接刷 0x0**：那是 app 镜像，真实落点 0x10000，写 0x0 会盖掉 bootloader（ROM 下载模式能救回，但用户会以为板子坏了）。0x0 只对整包成立。**烧录地址和该不该有 boot_app0，一律以该工程构建产物里的 `flasher_args.json` 为准，不照搬别的项目、不猜**。Arduino 核心默认 `default_8MB.csv` 是双 app 槽 + OTA，需四段齐全，漏一段能刷过但不一定能起：

```bash
E=/opt/data/cache/pioenv/bin/python     # 装了 esptool 的那个 venv
$E -m esptool --chip esp32s3 merge-bin -o full.bin --flash_mode dio --flash_freq 80m --flash_size 8MB \
  0x0 bootloader.bin 0x8000 partitions.bin \
  0xe000 $HOME/.platformio/packages/framework-arduinoespressif32/tools/partitions/boot_app0.bin \
  0x10000 firmware.bin
```

  `boot_app0.bin` 在 Arduino 核心包目录里，不在 `.pio/build/`；PIO 默认不编 factory bin。省掉它等于丢了 OTA 数据分区初值，首刷可能起不来或双分区状态错乱。**但 ESP-IDF 工程（如 Bruce 移植）常用单 factory 分区表（`singleapp_large` 这类），无 OTA，`flasher_args.json` 只列 bootloader(0x0) / 分区表(0x8000) / app(0x10000) 三段——这种情况不需要也不该加 boot_app0**，从别处捡来的 `boot_app0.bin`（比如 c152 工程的，开头字节 0x01）混进去反而有风险。esptool v5 只认连字符（`merge-bin`、`--flash-size`），下划线旧写法会打 deprecation 警告。
- **合并别人的工程产物时用 `--flash_mode keep --flash_freq keep`，不要沿用自己那套硬写 `dio`/`80m`**：bootloader 头里已经带着它编译时的 flash 参数，硬改会让镜像头和引导段不一致；只有自己编 bootloader 且确定要某个模式时才显式写。
- **分区布局以真实 `partitions.bin` 为准，别假设是 `default_8MB.csv`**：社区工程常用自定义 csv（单应用槽那种：app0 在 0x10000、size 0x7E0000，coredump 在 0x7F0000），app 能占到 7.9 MB，`pio run` 报的 Flash 百分比也是相对这个槽。逐条读 32 字节条目直到 `0xFF`，**不要按 magic 值过滤**——同一张表被不同工具打出来可能是 `aa 50` 也可能 `50 aa`，拿 `<H` 比 0xAA50 会把整张表判空，然后误以为 bin 坏了。**字段顺序是 `magic(2)+type(1)+subtype(1)+offset(4)+size(4)+label(16)+flags(4)`，label 在 offset/size 之后**；按「label 在前」解会把所有 offset/size 读成 0，得到一张全 0 分区表，看着像 flash 被擦过，实为解析字段错位。
- **只有源码、没放成品的社区固件，本地编一份再打包是合法交付**（作者 pin 死版本就是为了可重现）：`curl -o r.zip https://codeload.github.com/<owner>/<repo>/zip/refs/heads/main`（`git clone` 走 https 偶发 TLS 中断，重试或直接换 codeload）、`cp -n src/secrets.h.example src/secrets.h`、`cp -n src/config_local.h.example src/config_local.h` 补配置，`PLATFORMIO_CORE_DIR=/opt/data/home/.platformio <venv>/bin/pio run -e <env>`，再按仓库自己的 csv/板型合并。交付话术写“作者只放源码，这是用他的源码按他 pin 的版本编的”，**不要说成作者官方成品**。
- **判设备上现在跑的是哪版固件，用 read_flash + 字符串提取，不靠猜、也不靠开机日志**：先 `esptool chip_id` 对 MAC、`flash_id` 对容量确认设备健康，再 `read_flash 0x0 0x100000 head.bin` 只读 1MB（含 bootloader/分区表/app 头），按 0x8000 分区表解析出 factory 偏移，从 factory 区提取字符串：ASCII 搜版本串（`Bruce`、`1.17`），中文汉化用 UTF-8 三字节正则（`[\xe4-\xe9][\x80-\xbf][\x80-\xbf]` 两连以上）扫——设备清单记着「中文版」而 flash 里能数出几百条中文界面串（`主菜单`、`保存` 这类）才算坐实，汉字直接 grep 必落空。**生产固件（Bruce 这类）运行中不吐串口日志，esptool hard_reset 后抓 9 秒空输出是常态。**Bruce 的串口 CLI 只能执行命令/读屏（`info/screen/free` 等），主菜单导航没有串口输入路径**（`Serial.available()` 只在 JS 解释器和 BLE 串口用到）——「进某菜单、对着遥控器收一发」这类真机操作验证，agent 通过串口替不了，必须用户物理按键，别在电脑侧空等。**，别拿「日志空」当身份证据。烧录任何新固件前先 `read_flash 0x0 0x800000` 全量备份（USB 限速约 9KB/s，8MB 约 15 分钟，可后台跑），当前固件随时可恢复——备份是 R3 烧录的前置步骤，不是可选项。**全量 read_flash 大块在 USB-CDC 链路上必丢数据**（报 `Corrupt data, expected 0x1000 bytes but received 0x…`，921600/460800 都中）：备份/取证一律 230400 波特 + 256KB 小块 + 每块失败自动重试 + 拼回整包，Mac 与容器两侧 sha256 一致才算完成；小块方案一次过、大块方案反复丢。**读回反复失败（换波特率、换更小的块都报 `Corrupt data`）就停手，别因为「写入通常不受影响」跳过备份直接刷**——没有可靠回滚就别冒险，先让用户换 USB 线／换串口／换一台电脑再试备份；这点在无登录态容器里尤其成立（够不到 Mac 的 USB，只能准备脚本由用户在本机跑）。
  **`verify_flash` 和 `read_flash` 是两条路，别混为一谈**：verify 的摘要比对在 stub 内部完成、不把整片读回主机，所以读回 corrupt 的板子照样能 `verify OK (digest matched)` / `Hash of data verified`。写入是否成功以 verify 为准，别拿读回失败否定一次成功写入。对**有公开 SHA、本地已落盘且哈希一致的第三方 release**（用户明确点名要刷的版本），回滚就是重刷这一份原包，读回备份不是唯一退路：引导区几段小备份成功 + 写入 + verify OK 即可推进，不必为整片读不回来卡住；自研／一次性固件仍按上面的严格全量备份执行。
- **体检任何 bin 先跑 `scripts/inspect-firmware-bin.py <bin>`**：一次给出大小、0x0/0x10000 魔数、分区表逐条、app 槽容量、中文串条数与样例，省掉手敲四段 heredoc。该脚本按 0x0 整包布局解析；拿 app-only 的 `firmware.bin` 喂它会打出乱码分区表（一堆 `_ERR_NOT_ENOUGH_`），别据此判 bin 坏了——先 merge-bin 成整包再体检。裸 app bin 的 0x10000 处不会是 0xE9，而常是某段 ASCII 日志串的首字节（实测见过 0x72=`r`，来自 `ress 0x%3X - PC` 这类串）；合格整包 0x10000 必须是 0xE9，用这条把 app-only 和整包分开。
- **发出去之前验整包结构，别只看大小**：`d[0]==0xE9` 是 bootloader、`d[0x10000]==0xE9` 是 app magic，两处都在才算合格整包；再 `d.find(b'<AP热点名>')` 对一下是不是这一版。**app 镜像叫 `_app.bin`、整包叫 `_full.bin`，不许混用**——交付物里出现“_full 其实是 app 镜像”，用户拿它写 0x0 就是黑屏。
- **分区表没变时只刷 app 到 0x10000 更划算**：NVS（0x9000 起）不在 app 区内，写完 BLE 配对 bond 与 WiFi 凭据都还在，用户不用重新配对——相机遥控、配网类固件尤其在意这一条。只有换了分区表或 bootloader 才需要 merge-bin 整包刷 0x0。
- **双用途包分两个文件夹，别混在一起**：`firmware/` 只放整包（插线用），`ota/` 只放 app 镜像（网页升级用）；双击脚本只扫 `firmware/*.bin`，天然不会把 OTA 镜像刷到 0x0，用户也不会在网页里传错整包。说明文档里把“网页只认 ota/ 那个”写成一句白话。
- **网页烧录（esptool-js）只在 https 或 localhost 下可用**——WebSerial 要 secure context。自建站挂在裸 IP 的 http 上时这条路直接死，别先答应。用户端是 Mac 时优先给下面的双击包。
- **iPad / iPhone 永远刷不了 ESP32，别让用户去配线试**：Safari 任何版本都没有 Web Serial，而 iOS/iPadOS 上所有浏览器（含用户自己装的 Chrome）底层都是 WebKit，所以“换个浏览器”无效；这是软件层封锁，买 OTG 转接头、集线器、串口线都救不回来。唯一理论出路是 ESP32-S3 烧 UF2 bootloader 变成 U 盘、用「文件」App 拖 .uf2——但那个盘是几十 MB 的 FAT 小分区，iPadOS 认不认、让不让写**没验证过**，只能当“值得试，别承诺”。结论：把“首次必须有一台能插 USB 的电脑”当硬前提讲清楚，再谈后面的 OTA。

### 一次给多台设备：上服务器一个页面，不要一条条发

用户手里已经有好几台时，他的原话是“你直接给我一个服务器的地址，我上那上面去拿，是不是比较省事，然后你直接把教程写在那上面”。照办，别纠结发附件。

1. 本地建 `cache/xxx_build/`：`files/`（zip 包 + 每块板的**单独 .bin**一并给，Windows/Linux 用户走 `esptool` 不用解包）+ `index.html` + `sha256.txt`；容器里没 `zip` 命令时用 `python3 zipfile` 并保住 0755。
2. `tar czf` → `scp` 上去 → 宿主 `mkdir /srv/www/<前缀> && tar xzf` → `chown root:webdev; chmod -R a+rX`。
3. nginx 加一块 `location /<前缀>/ { auth_basic "vault"; auth_basic_user_file /etc/nginx/.wb_htpasswd; alias /srv/www/<前缀>/; index index.html; }`——**用宿主上已在用的那份 htpasswd、不新建账号**，手机只弹一次口令。
4. 页面内容固定五块，全中文：哪台设备刷哪个（卡片，不用表格—— 390px 宽的表格会挤成两行）＋ 每个包的下载按钮与 sha256 ＋ 进下载模式（**逐型号写**）＋ Mac 三步 / Windows 四条命令（`pip install esptool`、`erase-flash`、`write-flash 0x0`）＋ 故障表（充电线、没进下载模式、串口被占、刷完黑屏）。顶上加一个「打印这页」。
5. 验收不能只看 401/200：逐个文件 `urllib` 带 Basic 头下载回来算 sha256，与本地值逐条对齐，并核 `Content-Length`。老配置的 `root /srv/www/` 会把刚解包的新目录直接当静态文件吐回来（200、无口令），看起来像“auth 没加上”，先确认配置真生效再说。
6. 用户口述的设备数可能与记录不符（“三个”“四个”混着说）——页面按实际做，回话最后一句直接问缺的那台型号，不要猜。

### 往已有下载页追加新包：页面是手写的，不是目录列表

`/fw/` 这类站点是 `autoindex off` + 手写 `index.html`，**文件 scp 进 `files/` 只让直链生效，页面上不会自己长出来**——用户会连着说两次「Fw 上没有啊」，而你每次 curl 直链都返回 200。上传后两件事必须同一轮做完，别等他来催：

- 把 `index.html` 拉回本地，在「下载」那节最前面插一张卡片（标题带「最新」、主按钮是一键包，`.bin` 与手册 PDF 降为次按钮），再 scp 回去。样式抄页面里现成的 `.card`／`.btn`／`.btn.alt`，不要另起一套皮肤。
- **两层验收都过才算上架**：文件层 `curl -u wb:$P -o /dev/null -w '%{http_code} %{size_download}' …/files/<名>` 要 200 且字节数等于本地；页面层 `curl -s -u wb:$P …/<前缀>/ | grep -c '<包名>'` 要 ≥1。只验文件层就是这个坑的全部成因。
- **先传文件、两端 MD5 对上，再改 index 文案；顺序反了会出现「页面指向不存在文件」的中间态。** 先把页面文字 sed 成新版本再去 scp bin，一旦 scp 因目标格式不对而静默失败（见上文密钥坑），页面已经指向一个不存在的文件，用户点下载直接 404。传文件是第一步、文案是最后一步，两者同一轮做完。
- 核文件在不在目录里按名字精确查（`find /srv/www -name '<名>'`），**不要看 `ls | tail` 的窗口**：目录里几十个中文名 zip 混着 .bin，字母序会把新文件挤出窗口，看着像没传上去，白重传一轮。
- **换版本时把服务器上的旧 zip 删掉、页面主按钮指到新名**：同一个包留两三个版本并排，他必然点错那个，然后再来一轮「刷完没变化」。只保留最新一个 + 单独的 `.bin`／手册做次按钮就够。

### 设备自己从服务器拉升级：直链必须免口令

固件里的升级地址是设备自己去 GET 的，**不会带账号**。把 bin 挂在 `auth_basic` 的下载页（`/fw/` 那种）下，浏览器里输口令能看，设备拿到的是 401——人测一次就误判“地址没错”。单开一条公开路径，只放 `.bin`：

```nginx
location /ota/ {
    alias /srv/www/ota/;
    autoindex off;                        # 不给目录列表
    add_header Cache-Control "no-store";  # 设备每次拿最新的
    location ~ ^/ota/(?!.*\.bin$) { return 404; }   # 其余一律 404
}
```

改完 `nginx -t && systemctl reload nginx`，然后**从外部机器 curl 验收**（不看配置看结果）：`curl -s -o /tmp/a.bin -w "%{http_code} %{size_download}\n"`，要 200、字节数等于本地 bin、sha256 一致；再确认 `/ota/` 和 `/ota/x.txt` 都是 404。整套判据已写成脚本：`scripts/verify-ota-url.sh <直链URL> [本地bin]`，每次都跑它，别手敲四遍 curl。

固件端三件事一起做，少一条“预置地址”就是空话：

1. **NVS 空值也要回落**：`g_otaUrl = prefs.getString("ota_url", DEFAULT_OTA_URL); if (!g_otaUrl.length()) g_otaUrl = DEFAULT_OTA_URL;`——写过空串的老设备否则永远拉不到。
2. **网页留改的口**：`/cfg` 表单 + `/save` 落库；只把地址写死在代码里，换服务器就得整机重刷。
3. **跟随跳转 + 超时**：`http.setFollowRedirects(HTTPC_STRICT_FOLLOW_REDIRECTS)`、15 s；首页信息区把“升级源”那一行打出来，排障时一眼看出设备实际在拉哪个 URL。

- **带 WiFi 凭据的 bin 走 `/fw/`，永不进 `/ota/`。** `/ota/` 是免口令、给设备自己拉取的分区，而密码是明文，`strings` 一条命令就读出来——放进去等于把家里密码挂公网。放之前把这条代价当面说清，让他知情决定，zip 里的 read-me 也写一句“别转发”。

升级文件固定同名覆盖（如 `adv.bin`），上传一次全体设备下次拉取即生效；带版本号的历史 bin 另存进需要口令的下载页，给人手动取。

### Mac 双击刷机包（用户零安装）

zip 里放：`START.command` + `tools/esptool`（x86_64）+ `tools/esptool-arm64` + `firmware/*.bin` + `read-me-first.txt`。脚本骨架直接抄 `templates/flash-mac.command`。

- **他说「我需要的是一键包」时，交付物是一个 zip，不是页面上散着的四个下载按钮**：主按钮必须是 zip，`.bin`／手册降成次按钮。包内固定 `START.command` + 整包 `.bin` + `README.txt` + 手册 PDF，整体夹在一层 `<设备>-v<版本>/` 目录里（**恰好一层**：用 `os.walk(base)` 打包时 arc 要写 `'<设备>-v<版本>/' + os.path.relpath(full, base)`；若写成相对更上层 `out/`，会把构建目录名也带进去，解压后套两个文件夹，用户双击找不到 `START.command`）；除 `START.command` 与手册外文件名全 ASCII（中文名跨系统解压乱码），`zipfile` 写 `external_attr` 保住 0755。`START.command` 仍按下面的规矩**自带 esptool 二进制**——退化成 `python3 -m pip install esptool` 时，没装 Python 或 Python 不带 pip 的 Mac 会卡死在第一步，而这一步就是「一键」的全部意义。手册 PDF 用 `print-pdf-pack` 的深色终端模板，直接塞进包里，别让他去别处下第二份。

- **脚本里出现 `pip install` 就等于把「一键」交给运气。** Mac 上装 esptool 会在拉依赖时调编译器，命令行工具链路径一旦失效就整单崩：`xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: ...`，脚本再 fallback 到 venv 也照样失败（venv 里同一个 pip、同一套工具链），用户看到的是「两条路都不行」。这条只有用户能解，且只有一条命令：`xcode-select --install` → 系统弹窗点安装 → 等 5–10 分钟。因此包内 `tools/esptool` 二进制是硬要求，不是优化项；确实拿不到二进制时，把这条命令写进脚本失败分支的**第一行**，并把浏览器兜底 `https://espressif.github.io/esptool-js/`（https，满足 WebSerial 的 secure context）写成第二条路。
- **非要留 pip 兜底，别用 `--only-binary :all:`**：esptool 的依赖里有个只发 sdist 的包（`reedsolo`），这条参数会让整单安装静默失败、错误信息还指向别处；用 `--prefer-binary`，缺的纯 Python 包走构建、不碰编译器。
- **`/dev/cu.usbmodem*` 有端口 = 线和下载模式都对**，剩下的问题全在主机侧软件。看报错先按这条分界：端口出来了就说「板子和线没问题，是电脑上装不上工具」，能把排查范围从「板子被刷坏了」一步压到软件层，省掉一轮换线换口。

- **第二台设备的一键包不是重写，是复制骨架换料**：拿已验收过的包目录，只换 `firmware/` 里那个 bin 和 `read-me-first.txt`，`START.command` 与 `tools/` 原封不动（它自己扫 `firmware/*.bin`）。每台设备一个 zip，命名 `<字母>-<设备>-v<版本>-mac.zip`。省下来的是重新验证脚本的时间，风险为零。
- **read-me 逐机型写，不套用**：进下载模式的按键组合、屏幕表现出来的现象都不一样（ADV 是侧面开关拨 OFF + 按住 G0 + 插线；StopWatch 类似但无键盘），把每台设备的按键写成它自己能看的句子，不要在同一个文件里写三套并列。
- **不改代码只换包的场合，先验旧 bin 再看要不要重编**：既有整包只要结构校验通过（见上一节 magic 检查）、字符串是本版本，就直接拿来打包；重编一遍工具链要几分钟，且可能引入无关变更。仅当源码在这次会话里改过才重编。

- **用官方 esptool 独立二进制，别要求 Mac 装 Python**：GitHub release 的 `esptool-v<X>-macos-amd64.tar.gz` / `-macos-arm64.tar.gz`，Mach-O 头 `MIN_MACOSX` 是 10.13（v4.12 与 v5.6 实测一致），老 Intel Mac 跑得动。
- **tarball 里 4 个可执行文件共 60 MB，只拷 `esptool` 那一个**（13 MB）。`espefuse` / `espsecure` / `esp_rfc2217_server` 用不上，带上是白送 45 MB；且 PyInstaller 产物已压缩，gzip 压不动，别指望打包能瘦。
- **v5 的 CLI 是连字符**：`write-flash`、`--before default-reset --after hard-reset`。下划线写法仍能跑，但会打 deprecation 警告；新写法在 v4 上不认，所以带 v5 工具就统一用连字符。
- **打包必须保住 0755 权限**：容器里常常没有 `zip` 命令，用 `python3 zipfile` 显式写 `zi.external_attr = (st.st_mode & 0xFFFF) << 16`。丢了权限，解压后双击脚本毫无反应，用户会以为是包坏了。包内文件名用英文，中文说明写进 txt 内容——中文文件名跨系统解压会乱码。
- **交付前做三项机械校验，别靠“看着对”**：`bash -n START.command` 查语法；用 `python3 -c "import zipfile;zipfile.ZipFile(p).testzip()"` 验 zip 完整（容器里常没有 `unzip`）；确认 `tools/esptool` 是目标架构——`file` 命令不存在时读前 8 字节，`cf fa ed fe 07 00 00 01` 是 64 位小端 x86_64，`cf fa ed fe 0c 00 00 01` 是 arm64。
- **导入第三方固件先核 SHA-256**：release 一般附 `...-sha256.txt`，`sha256sum` 对上再打包；对不上别发，整包写 0x0 出错是直接黑屏。
- **固件经只能传文本的连接器（GitHub 连接器、聊天）进来时会是 base64**：仓库里放 `xxx.bin.b64` + `SHA256SUM`，先 `base64 -d fw.b64 > fw.bin`、`sha256sum fw.bin` 与 `SHA256SUM` 逐字核对，再 scp 到刷机机二次核对一致才烧。base64 本身不提供完整性，必须靠明文 SHA256 坐实——解码出的字节数和哈希都要对。拿到孤立 `bin` 时按说明里指定的烧录地址走（merged 整包填 0x0、app-only 填 0x10000），分不清就按 `inspect-firmware-bin.py` 的 magic 判据认。
- **Gatekeeper 一定拦**：说明第一句写“第一次右键 → 打开 → 打开”；脚本自身开头跑 `xattr -dr com.apple.quarantine .`，否则独立 esptool 会被系统杀掉。
- **脚本自己扫 `firmware/*.bin`**：只有 1 个就直接刷，多个列菜单选。以后新固件丢进同一文件夹就能刷，不用重打包重发。
- **输出必须全中文**：用户明确反感界面上蹦英文。用 `while read` + `case` 把 esptool 的英文行逐条映射（连接、芯片、写入百分比、校验通过、串口打不开/连不上板子），原始英文仍 `tee` 到 /tmp 日志留排障。翻译时句子结构中文、型号/地址/数字保留原样。
- **系统低于 10.13 的老 Mac 这条路走不通**：先问系统版本再承诺，不要发了 28 MB 包才发现跑不了。
- 把 `.bin` 文件直接发进聊天（`MEDIA:` 路径），不要只给服务器路径。
- 首次烧录说明写清：进下载模式的按键组合、串口波特率、烧完自复位。**逐型号写，不套用**——ADV 是侧面开关拨 OFF + 按住 G0 + 插线通电；StickS3 是长按侧面复位键约 2 秒、等机身内绿灯闪再松手（官方 Download Mode 文档），直接插线不一定进得去。
- **ADV 机身 Type-C 就是烧录口，别让用户拆模块。** 官方文档写明机身 USB-C 直连 Stamp-S3A 的原生 USB-OTG，没有 CH340/CP210x 桥片。进下载模式：侧面电源开关拨到 OFF → 按住 G0 → 插 Type-C 通电 → 松开。正因为走原生 USB，Windows 免驱，安卓 OTG 理论上可行、实测成功率看 App 是否支持 CDC。
- **OTA 的路子分两种，先看 WiFi 归谁用**：设备自己那套 WiFi 空闲（自写固件、配网+网页控制台），首版就上 `ArduinoOTA` + `Update.h`，首烧之后全走无线。但设备常态把 WiFi 当 STA 去连别人的热点（相机 AP、路由器）时，`ArduinoOTA` 是废物——推送方根本不在那个网里，连不上设备。这时改用**开机 OTA 窗口**：开机时检测某键按住 N 秒 → 进 softAP + `WebServer` + `Update.h` 模式 → 手机连热点、浏览器开 `192.168.4.1` 传 bin → 写完自动重启；正常开机不经过这段，零影响。骨架抄 `templates/ota-window.cpp`。
- **设备端“免登录”时，写死的是设备令牌，不是 API key。** 用户要“刷完就能用、连上任意 WiFi 就自动通”时：服务器 IP、端口、路径、**设备令牌**编进固件（或存 NVS）；模型 API key、服务器登录口令、SSH 私钥一律不进固件——固件能被 dump。令牌单独一条、只授那一个接口、服务端能一条命令换掉并按 IP/令牌限流，泄露面才可控。交付说明里把令牌值、轮换方法、服务端校验位置写在一起。
- **新机型（StopWatch 这类）首版就带网页 OTA**：SoftAP + 网页传 bin + 从服务器拉取，把插线次数压到首次那一次。用户问“是不是还得买台电脑调设备”时，答案取决于固件有没有 OTA，而不是他该不该买电脑。
- **接线次数压到一次**：用户问“必须用电脑吗”的真实答案是：首次需要一台有 USB 的主机（iPad/iPhone 见上条），之后靠 OTA。给别人的固件加 OTA 时权限也要提一句：写前校验、写坏不砖，插线照样能救。
- **配网默认走 SoftAP，不让用户把密码交出来；他明确要“开机自动连”时写死进固件，但先把代价讲明白。** 写死凭据的做法与坑见 `references/wifi-provisioning.md` 第五、六节。SoftAP 配网：无凭据时开热点，手机连上后浏览器填 SSID/密码，存 NVS 后重启；连上后屏幕显示内网地址，网页 `/update` 上传 bin、`/pull` 从服务器取 bin。旧版固件出问题时用串口 `esptool.py erase_flash` 清 NVS 重配。**路由必须按 AP/STA 分支**：`server.on("/", []{ g_apMode ? PAGE_AP : PAGE_HOME; })`——只写一个 `PAGE_HOME` 时，配网页那段 HTML 写了等于没写，用户在热点里打开 `192.168.4.1` 只看到控制台，会直接以为“网页配网没做”。STA 模式下再留一个 `/cfg` 指向同一张表单，换 WiFi、换服务器地址都不用重刷。这也是刷坏旧固件后的救援口：AP 模式同样挂着 `/update`，手机传个新 bin 就回得来，不必插线。
- **买来的板子可以让卖家代烧自定义 bin。** 让卖家刷“官方固件”不解决问题——官方固件没有 OTA；要刷自己编的 bin 并说明烧录地址 0x0。这能把用户侧的电脑需求降为零。
- **刷之前先跑出厂固件**，确认屏、键盘、喇叭、麦克风都是好的。没基线，后面出问题分不清是硬件还是代码。
- **“会不会刷成砖”分三层答，别笼统说“不会”**：① 应用层写坏（OTA 断电、传错型号、刷到一半拔线）——`default_8MB.csv` 是 app0/app1 双 OTA 分区、无 factory，升级只写没在跑的那份，坏一份不影响运行；两份都坏则开机黑屏，但 **ROM 下载模式在芯片里**，插 Type-C 重刷 0x0 即恢复。② 分区表/bootloader 写坏——同样靠 ROM 下载模式救回。③ 真救不回来：eFuse 写了安全启动/Flash 加密又丢密钥、Flash 芯片物理损坏。
- **余量按分区算，不按整片 Flash 算**：8 MB 板的 app 分区通常 3.3 MB，`pio run` 的 Flash 百分比是相对它。用户问“以后还能加功能吗”，答能 + 报剩余 MB 与 RAM 百分比 + 说明硬件边界（无 PSRAM 就只能 SD 流式）。
- **没实现的兜底不许先讲**：交付前 grep 代码确认每个承诺（恢复模式按键、OTA 回调、断网回热点）。文档写了不等于固件里有，用户会照着这些话操作。

## 5. 买之前：按用途判，不按新奇度

用户连发商品链接问“要不要买”时，判断口径固定：

1. **与手上已有的重复度**：同一颗芯片、同一条音频链、同一块屏，多买一块只多一个闲置。
2. **它独有的那一样东西**能不能换成一个具体用途（圆屏+震动、摄像头、网口）。说不出用途就不买。
3. **到手价**按官网价 × 汇率 + 运费估，写区间，不写点值。
4. **先玩明白已有的再补**。三块板还没写过一个固件时，第四块的边际价值接近零。
5. **Cap 扩展件先认官方还是第三方**：官方 `Cap CC1101`（SKU **U219**）= CC1101(sub-GHz) + **ST25R3916 NFC**（读卡与卡模拟都有），单 RP-SMA 口、14 针 Cap-Bus，只适配 Cardputer-Adv / CardputerZero，老 Cardputer 无扩展总线、StickS3 插不了；**ADV 上只有一个 Cap 插槽**，插了 CC1101 就插不了 Cap LoRa-1262，两者互斥。淘宝在卖的多数是**第三方「CC1101+NRF24 二合一」**（约 ¥115–170），没有 NFC 芯片，刷卡功能靠固件补不回来——标题里没有 NFC / ST25R3916 / U219 的一律当无 NFC。

   **已经入手 CC1101+NFC（U219 型）那块，就不要再买 CC1101+NRF24 的 Cap**：两块共用同一颗 CC1101，多花的 30 美元只买到一颗 nRF24，其余全是重复。nRF24 单独买裸模块（¥30–50）用杜邦线接机身 18 针 SPI 就够，接线是 `CSN=GPIO6`、`CE=GPIO4`，Bruce 可在两块射频间切换（社区自动切换方案：`pingequalab/cardputer-adv-cc1101-nrf24-auto-switch`）。第三方整块 Cap 报价：MTools 自家 `C1101 nRF24 RF CAP`（SKU **MTC11N24CAP**，$29.99，非 M5Stack 原厂）、`PINGEQUA Hydra RF 424`（$40，开源）、Hacker Warehouse Asia 同款 $40。采购顺序固定：先 U219 型打通 Sub-GHz 与刷卡，等真要 MouseJack 再加裸 nRF24。三根天线立着那个造型来自 `Cap LoRa-1262`（**SX1262 LoRa 868–923 + AT6668 GNSS**，约 ¥200+），它自身就带 GPS，别再单买 GPS Unit；用途与 CC1101 不重叠：LoRa 远距低速，做不了 433 遥控和刷卡。**频段按国内规矩判**：433 ISM 限 10 mW、CC1101 的 +10 dBm 正好合规；868–923 在国内不是开放频段，LoRa 的 +22 dBm 属于违规发射，只能自己家里玩。官方 Cap CC1101 常年缺货，别为现货加价。**想玩的是无网远距通信而不是拄码**（几公里内组网发消息、发定位），官方有 Cardputer Mesh Kit（ADV + LoRa 套装）刷 Meshtastic 就成，跟 CC1101 的目标不重叠，别指望一个模块两样都干。参数表、频段对照、替代路线（StickS3 + NFC Unit）见 `references/cap-modules-and-bands.md`。**缺货时去哪买、怎么核支付通道、给用户写代买话术**走 `hardware-buying-research`——U219 常年官方无货，分销店（MTools、The Pi Hut、Botland）与二手是常规路，官方价 $18.95 别当参考价加价买。

推荐语气按事实走：能买就说能买并给理由；“先别买”时给出等什么条件再买。

## 6. 遥控类需求：先找现成固件，再判协议

用户说“想把这块板做成某台设备的遥控器”时，顺序固定：

1. **先搜现成开源固件**。成熟项目已经做过配对、协议、功耗和 3D 打印支架，自己重写一遍只是重复踩坑。例：理光 GR 系列遥控/取景（`sky18Dragon/RICOH-GR-Live-View-Shooting`，GPL-3.0），**跑在 StickS3 上**（不是 Cardputer；无键盘机型，交互只能单键短按/长按），仓库带热靴 STL/STEP。发布走 **GitHub Releases**：`merged.bin` 整包写 0x0、`firmware.bin` 落 0x10000、`partitions.bin` 落 0x8000、外加 `binaries.zip` 与 `sha256.txt`；M5Burner 目录里可能也有条目但版本未必同步，以 Releases 为准。**这个固件没有 OTA**——WiFi 全留着连相机热点取景，每次升级都得插线，这点必须提前讲。
   **先读仓库 `docs/known_issues.md` 和实机验证矩阵，按用户实际机型核状态**：GR II / GR IIIx / GR IV 已实机验证，**GR III 只到「已实现、仍需完整独立回归」**，HDF 变体属实验性。机型落在未验证列时，顺序是“刷原版 → 跑通配对/快门/取景三条 → 记下踩点 → 再谈改造”，别一上来改代码。开机首次要选相机代际，选错连不上。快门报 `writeValue failed, rc: 384` 或提示为空，先查相机 SD 卡满——相机侧同一个错误码。整机链路、资产清单、已知问题见 `references/ricoh-gr-sticks3-remote.md`。
2. **先判遥控协议，再答应功能**：红外（视距、3–8 米、不能穿墙）vs 433/315 MHz 无线（道闸、卷帘门、部分灯控）vs BLE（相机、部分音箱）vs 私有 2.4G。红外做不了道闸和门禁——那是 433 MHz 遥控，要另配 CC1101 且只能复制固定码，滚动码复制不了。
3. **红外这一侧很划算**：StickS3 自带 IR 收发，做空调/电视/投影遥控只要学会“学码 + 发送”两段逻辑；用 IRremoteESP8266 收码存表，再照着发。**ADV 只有 IR_TX、板上没有接收头**——“录入/学习”在 ADV 上不成立，要么外接一颗 VS1838B 接收头，要么从键盘手输十六进制，别在页面上摆一个永远学不到的“学习”按钮。
    **不要假设品牌都是 NEC。** 写码表之前先看手里的 `.ir`/协议实现：Flipper-IRDB 里 `protocol:` 是 `RAW` 的条目（小米电视就是）每键是一整段示波器波形，必须把脉冲数组原样内置、`IrSender.sendRaw(puls, n, 38)` 发出去，按 NEC 折算成 `0x7788` 那种四字节码是错的；空调类更常见的是自定义状态帧（志高 ZH/LT-01：12 字节整帧、偶数字节 = 相邻奇数取反、头 6100/7400、位 500 + 1800/600、38 kHz，参考 ESPHome `components/zhlt01`），**每次按键都要发完整状态**（电源+模式+温度+风速），只发一个“温度+”脉冲空调不认。键表加一个 `int8_t raw` 字段（-1=NEC、-2=自定义协议、>=0=原始波形下标）就能在同一页容纳三类。协议细节与帧构造见 `references/multi-module-firmware-integration.md`。
4. **用户要刷“小海豚”这类第三方多功能固件**：那是 Flipper Zero 的移植（logo 是海豚，社区口语就叫“小海豚”），不是另买了一块硬件，先掰正这个理解。刷之前讲清三件事：要 FAT32 的 SD 卡并把配套 `sd.zip` 解压到根目录、Sub-GHz/NFC 靠 Cap CC1101（板载只有 WiFi/BLE/IR）、Cap 的频段切换要固件自己实现。项目清单与坑见 `references/flipper-ports-on-cardputer.md`。
   **ADV 对标 Flipper 的射频缺口盘点**（已 curl/文档核实）：板载 IR 只有发射（GPIO44，无接收），接侧面 Grove 口的 `Unit IR`（940nm 发射 + 38kHz 硬件解调接收，约 ¥27.5）可补"学码"，Grove 与顶部 Cap 口独立、可同时插；Sub-GHz（315/433/868/915）+13.56MHz NFC 靠官方 Cap CC1101（U219，含 ST25R3916）已齐；**唯一补不齐的是 125kHz 低频 RFID**（EM4100/HID Prox/T5577 门禁卡）——M5Stack 官方至今无 125kHz 模块（社区仅请愿），Flipper 靠独立线圈，ADV 怎么插都补不上，别答应。电商搜"射频"时：`Unit RFID2`（WS1850S，13.56MHz）比 U219 上的 ST25R3916 弱一档、433 收发模块（RF433T/R）与 CC1101 重复、UHF-RFID 用不上，都别买；只有 F08 测试卡（¥15.99）值得拿来测 Cap 的 NFC。
    **Unit IR 怎么固定**：板上有 2 个乐高兼容孔、ADV 底座也有乐高孔。ADV 黑色安装条上是 4 个圆孔（左右各 2），圆孔无螺纹；中间 2 个金黄色小孔是黄铜螺纹嵌件、锁底座外壳用的，不是模块固定孔（照片实证）。磁吸螺母套件（A184）吸不上——ADV 机身是塑料、底座磁铁朝外吸铁，磁吸螺母没有吸附面。
    固定两方案：① 官方 Clip-B Brick Kit（A148-B，约 $1.5，淘宝十几块）——一套只有 1 个 Clip、1 个 GoPro 支架、1 块 28×28×8mm Technic 板件、1 个积木件，**不含小圆柱插销，且一套只能固定 1 个 Unit**；② 更直接的是不要那块压板，用两根乐高 Technic 销钉穿过 Unit IR 和两个底座圆孔锁住：建议长 16mm、直径约 4.8mm（乐高 Technic 标准，M5 孔标称约 4.7mm 过盈配合），买灰色带环槽/带摩擦纹的，光面销会松；混合装 12/16/20mm 各几根先试 16mm。销钉规格是依据 Unit IR 板厚 8mm 推的，到货先用实物比孔距和直径再定。**别用螺丝固定 Unit IR**：M5 乐高孔是无螺纹光孔，上螺丝要从背面塞螺母，而 ADV 底座背面是电池仓、塞不进螺母，里面还有 1500mAh 电池，拧深有顶到电池的风险。接收头朝外露，别闷在贴腿那侧。
    **多个模块同时挂**：ADV 只有 1 个 HY2.0-4P Grove 口，Unit IR（GPIO/UART）与 DoF10 十轴（I2C）协议不冲突，可用无源一分三扩展器（¥23.9）同时接；但 Grove 只出 3.3V，DoF10 标 5V 也能 3.3V，若姿态漂移或红外距离变短就是供电不足，拔掉单测。

**用户口述的固件昵称先对号入座再动手，别当成新需求从头调研**：「小海豚」＝ Flipper Zero 移植固件（见下）；「火焰固件」＝用户口中的 Flame Box 陀螺仪整包，跑在 StickS3 上、烧 0x0 的 merged 包。这类昵称他只说名字不说型号和版本，先去会话历史和工作台项目目录（如 `09_Projects/flamebox-sticks3/` 的核验报告）把固件来源、SHA、目标板查出来，再认板开刷——不要每次都当成全新固件搜一遍。

**用户实际刷的是 Bruce 中文固件时**（现在两块板都刷它），中文包来源、U219/CC1101 引脚、SD 配置优先级、RF 设置路径、以及「怎么判定 Sub-1GHz 帽真的在工作」的判据层次，全部读 `references/bruce-cn-firmware-cc1101.md`——别再临时翻 Bruce 源码，也别把「菜单里有 CC1101」当成芯片初始化成功。

**要一条指令跑完整套自动调试（检测→刷机→串口命令读屏→日志→报告→网页发布）时**，读 `references/bruce-autotest-harness.md`，入口是 `/opt/data/scripts/bruce_autotest.py`。Bruce 自带串口命令和 WebUI，读屏不需要刷调试固件；板子没插就干净失败，不伪造回包。

## 7. 能力问题怎么答（“这板能刷多少功能”“撑得住吗”）

**汇报这板子的任何进展，一律带能力分级（用户定的验收原则，四级不能混着说）**：L1 知识确认（文档/引脚表/源码注释）、L2 硬件通信验证（芯片被枚举、寄存器读回预期值）、L3 功能验证（真实信号/真机输出跑通一次）、L4 完整能力（长时间稳定、多条件切换）。查到引脚 ≠ 芯片能被识别 ≠ 功能能用 ≠ 稳定；同一固件的不同能力项分开评级（SubGHz 深不代表 NFC 深）。对外说「到 L2」，不说「已支持」。配套落点是固件 manifest 的验证字段。**用户拍板的五级工程纪律（每级只有对应证据成立才能置 true，没证据一律 false）**：
- `build_verified`：编译通过（`BUILD_RC=0`、无 undefined reference）。只证明能编。
- `static_verified`：二进制内容检查通过（中文串、字典、字库符号真在产物里；中文用原始字节查而非 `strings`）。
- `flash_layout_verified`：固件结构完整、每个文件烧录地址正确（镜像头 magic、分区表、文件长度、哈希、备份哈希全部核对）。到这一级才叫「可烧录候选」。
- `flash_verified`：真实设备成功烧录并启动。
- `functional_verified`：中文菜单、字典、长文本、边界显示经真机实际操作通过。
`functional_verified=false` 时任何能力不得标 L3+。**编译成功、静态验证、可烧录候选、设备启动、功能验证是五件完全不同的事，绝不合并成一个「完成」**；没上机就只说「可烧录候选」，绝不说「能用」。旧清单可能只有历史三布尔 `built` / `flashed_on_device` / `functional_verified`，读旧清单按对应关系理解；给 manifest schema 加这五级字段时设为推荐项、单独对新清单强制检查，别直接塞进 `required`，否则历史清单全部校验失败。

**汉化/改造别人的固件后，交付前做一轮功能静态回归，证明没把原有功能改没**：① `git diff` 看改动落在哪些目录——汉化应只碰 GUI/显示层，功能目录（CC1101/NFC/SubGHz/GPIO）出现改动必须有正当理由（如移植修复），否则就是误伤；② `nm firmware.elf`（或 `readelf -sW`）数关键功能符号在不在、对比改动前后数量（subghz/cc1101/nfc/gpio 常各数百上千条），符号还在说明功能代码没被删；③ grep 不到某功能名不等于功能没了——可能走了适配层（SD 卡走 FATFS 适配 `fatfs_compat.c` + `volume_count`），按适配层名字再查。静态回归只能说「没发现误伤证据」，不能替代真机功能验证。

- **要做“攻击类/渗透测试”固件时，先分清哪些不用买模块**：BadUSB HID、Evil Portal 钓鱼热点、WiFi deauth + 握手包捕获**都是板载能力**（S3 自带 USB-OTG 与 2.4G 射频），零成本就能出效果；要扩射频才需要 CC1101（¥20–40 裸模块，只能打固定码老设备）、NRF24（¥30–50，MouseJack 劫持无线键鼠）、NFC 模块（¥100–150，只能破 MIFARE Classic）。**优先级 CC1101 > NRF24 > NFC**，NFC 性价比最低。别把“抓到握手包”说成“破解了 WiFi”——还得跑字典，WPA3 直接没戏。社区里攻击类功能覆盖率只有 27–45%，做透就是差异化；每类攻击的真实边界、接线与合规前提见 `references/attack-capability-matrix.md`。
- **microSD 只买 32GB 及以下的 SDHC**：32GB 以上出厂是 exFAT，ESP32 的 SD 库基本不认，手格 FAT32 还要赌固件支不支持。32GB U1/C10/A1 一张 ¥25–30，装几百个 app、几十小时 16 kHz 录音绰绰有余。二线品牌（banq 这类）京东自营可以用，但到手先跑 H2testw/f3 验真实容量——虚标卡会静默写坏文件系统和配置。
- **回答“这板能干什么”前，先扫社区生态，再谈自研。** 手上自研固件薄不等于设备能力薄：GitHub 上 `cardputer` 相关仓库 1900+，成熟项目一大把。扫一遍（`api.github.com/search/repositories?q=cardputer&sort=stars&order=desc` 或 `terremoth/awesome-m5stack-cardputer`），先报现成能刷的（Launcher 250+ 预编译 app 一键装、`Ultimate-Remote` 3498 个遥控配置、Game Station 十种主机、Meshtastic、CSI 人体检测…），再报自研能补什么，最后才讲硬件上限。清单与判断口径见 `references/cardputer-community-firmware.md`。要量化“大家都在用哪些功能”，做覆盖度矩阵而不是凭感觉列清单，方法与典型结果见 `references/feature-coverage-survey.md`。功能清单按**管理 / 攻击 / 展示 / 应用**四类分，用户明确要求侧重通讯、信息、攻击三类——排序表和整合方案都按这个权重给，不要四类平均分配篇幅。只报“我写了五个功能、但没应用”会被正确理解成“把设备说成垃圾”。
- **出厂固件先认账再贬。** 它能证明屏/键盘/喇叭/麦/网卡全好，而且里面有 **Keyboard 模式（USB/蓝牙键盘）**和红外发送——比任何自研自检固件都实用。别把它说成“只有三个演示”。
- **出厂菜单到底有哪三项**（ADV 实测）：`Scan`＝WiFi 扫描（列 SSID 与 RSSI）、`Record`＝麦克风录回放、`Chat`＝ESP-NOW 点对点（需第二台同固件的机器）。操作是方向键选、`Enter` 进、`Esc` 退。带用户玩按“Scan 证明网卡、Record 证明麦与喇叭、Chat 没第二台就跳过”讲，一轮三五分钟就能确认硬件全绿。
- **WiFi 扫描能答什么、不能答什么**：能拿到 SSID / BSSID / 信道 / 加密类型 / RSSI，能估大概距离；**不能定到户**——信号穿墙、同一路由的双频同名、运营商默认名（`CMCC-`、`ChinaNet-`）都让“哪家用哪个 AP”退化成猜。值钱的三个用途：测自家覆盖（拿着走一圈看 RSSI 从 -40 掉到多少）、挑 2.4G 信道（看邻居挤在 1/6/11 哪个）、查设备还在不在线。用户想回答“附近有没有人、动不动”时要改口径：那是 **CSI**（人体扰动信道状态）的活，不是 SSID 列表，现成固件有 `Cardputer-CSI-Human-Detector`、`Cardputer-ADV-CSI-Radar`。被动收广播合法，据此破解/蹭网是入侵，不教也不做。
- **用户问“这板能接到什么信号、能看见什么我看不到的东西、传感器不用不是浪费吗”时，不要列硬件清单，直接把板载接收链做成可玩的页面。** 五个已验证能实现的：探测嗅探（手机 probe request 泄露连过的 WiFi 名）、人体感知（CSI 看有没有人在动，只认动不认静）、蓝牙真身（从苹果广播 0x004C 读出是手机/耳机/AirTag，心率带直接标红）、听声（手写 FFT，另开 16–24 kHz 超声视图）、微震仪（六轴当振动传感器）。全部零外设、只被动接收，符合“不伤害”边界。API 细节、硬件坑与中文拼音输入法（Unihan + GB2312 4000 字自造拼音表）见 `references/onboard-sensing-pages.md`。
- **问“能不能做罗盘 / 看风水 / 定坐向”**：先报硬件缺口——ADV 板载 BMI270 没有磁力计，定不了真北，必须外挂 BMM350（Unit BMM350 U231，或含气压计的 Unit DoF10 U230）。喇叭的永磁体是固定方向的**硬铁干扰**，贴机身安装也能靠软件补偿（转一圈拟合圆心 → 存 NVS），精度 2–3°，播放声音时音圈交变磁场会让读数抖零点几度，测量模式先静音。能算的是 24 山坐向、磁偏角、九宫飞星、点位轨迹；算不了的是峦头（山形水势、寻龙结穴）——口径统一为“很准的电子罗盘加排盘器，不是会看风水的先生”。选型表、校准步骤、安装形态（机身卡座 vs 手持探杆）见 `references/sensors-and-compass.md`。
- **问「能不能同时装十几个固件 / 做个多系统底座」时，先把「管理」和「驻留」分开，再用字节数回答。** 管理 N 个固件 = SD 卡存镜像 + manifest 登记 + 按需烧录，任何板子都成立；同时驻留 = 每套镜像 + 它必需的文件系统 + bootloader/分区表全塞进 Flash，才配说「能」。算法固定：镜像大小取 release 资产 JSON 里的 `size` 字节（不是 README 的「约 3MB」），文件系统需求读它自己的分区 CSV，再加 bootloader/分区表/NVS 约 0.1MB，与 `flash_size` 比。ADV 实测口径：Bruce 1.17 的 cardputer 包 4.35MB 且自带 3MB LittleFS，Flipper ADV 合并包 2.96MB（单 app 6MB 分区），两套官方镜像合计约 10.4MB > 8MB，**官方镜像不能双驻留**。8MB 双 OTA 槽的物理上限：系统区约 128KB（bootloader+分区表+nvs+otadata），剩余 7.875MB 按 64KB 对齐平分 = **每槽 0x3F0000 = 3.9375MB，零余量**；`04HM4N/flipper-bruce-dualboot-cardputerADV` 已在 8MB 真机做出双驻留（Flipper 2.86MB + **精简版** Bruce 3.91MB，整包 7.38MB），但官方 Bruce 4.35MB 放不进 3.94MB 槽，且该方案**必须 DIO 刷**（QIO 让二级 bootloader 挂死、1.2s 反复 WDT 复位）。正路是 M5Launcher（`bmorcelli/Launcher`，MIT）——常驻启动器 + 按固件大小动态建 OTA 槽 + SD 卡当 bin 仓库，原生支持 ADV，已装之间重启秒切不重烧；槽的数量被 Flash 大小卡死，不是固定两个。
- **没算完字节数之前，既不说「能同时装」，也不说「绝对装不下」。** 前者把「SD 卡里存着」当成「能启动」，后者忽略了重编缩小镜像（砍掉自带文件系统、两套共用一张 4.4/3.3MB 表）这条未验证路线——正确说法是「现有镜像不行；重编后是否可行属实验，要真机验证」。ADV 上换固件天然是烧录动作（R3），任何「一按就切」都得先有一个能自刷写的引导器，现有 Bruce 源码里没有 `esp_ota` / `Update.begin`，切换不可能靠它自己完成。
- **先算账再表态**。Flash 与 RAM 用量报百分比（`pio run` 末尾就有），别说“够用”。录音类问题直接给除法：16 kHz/16 bit 单声道 = 32 KB/s，8 MB PSRAM 只够 **4 分半**；两小时要 230 MB，必须 microSD（ADV 有卡槽 + 1500 mAh）或边录边传（256 kbps，断网即丢）。
- **分四层回答**：一定能做 / 大概率能做 / 勉强能（会卡）/ 做不到。不要给一锅“都行”。
- 没有 PSRAM 的板（ADV）在长录音、大缓冲上要提前说限制；有 PSRAM 但电池小的板（StickS3 250 mAh）限制在续航而不是内存。
- **“这板到底能干嘛”先给三个能落地的用途，再给三个干不了的**。无键盘小机（StickS3 这类 1.14"/250 mAh/无 SD）真正值当的只有三条：红外遥控（自带 IR，学码+发送）、语音速记（ES8311+MEMS → WiFi 传给服务器转写）、接 Grove 模块当专用传感器节点。干不了：打字（无键盘）、读长文本（屏太小）、长录音（8 MB PSRAM 约 4 分半且无卡槽）、提词器。列十项“能力”用户拿不走，三加三的结构他才知道该开哪一块。
- **问“语音输入走服务器还是本地、成本差多少”**：设备只当麦克风，识别放服务器；WAV 直传不编 MP3；faster-whisper 非流式；自建 CPU whisper 成本接近零。格式、三路线成本、流式取舍、API key 不进固件这些细节见 `references/voice-input-architecture.md`；本地 vs 国内云 vs 海外实时的每分钟单价与月费对照见 `references/voice-cloud-cost.md`。

## 8. 边界

- 声学、射频类实验只在**自己家里、自己的设备上**做。带出门、进别人店里、进直播间一律不做；替家人配门卡可以，碰别人的卡片和设备不做。这条不因用户要求放松。

  **“不伤害”要落成动作，不能只靠动机**——法律看行为不看动机，取证时不问心里怎么想。每次动手前固定四条：
  1. 靶场全是自己的：旧手机、旧路由、自己的电脑；单独开访客网络，不接主网，测完把那个网络删掉。
  2. 抓到的东西不落地：握手包、抓包、日志看完就删，不进云盘、不进工作台。手里没有他人数据，就不构成“非法获取”。
  3. 射频守频段：CC1101 只在 433 ISM 小功率发（+10 dBm 合规），315/868 是另一套管制口径；deauth 只打自己那个 AP，测完立刻停，别波及邻居同频设备。
  4. 钓鱼门户用自己编的 SSID，不模仿附近真实商家名，否则从“研究”变成“冒充”。
  做内容时讲原理与装置，不讲“怎么打某个品牌路由”——平台按传授犯罪方法处理。
- **“音频干扰”要拆成三件事再回**，每条都带硬件上限，别一律说“能做”或“不能做”：
  - 白噪声掩蔽：只对隔墙、远距离有用；桌上 60 cm 的录音笔无效（人声 70–80 dB，压到同等水平人先聋）。近距离靠流程管控——设备不进房间、换软装房间、手机屏幕朝下放桌中央。
  - 音响测试：扫频/粉噪/反馈探针，正当用途，照做。
  - 超声波：整机自己发不出来——ES8311 采样率上限 48 kHz，声学输出上限 24 kHz；超声要 25–40 kHz 压电换能器阵列 + MOSFET 驱动 + 12 V，MCU 只当控制器（键盘/网页调参）。效果是**让录音变糊，不是让设备瘫痪**：1–3 米、要正对麦克风、手机降噪能削掉一部分，设备也坏不了。安全底线：只在自己场所用，小孩与猫狗听得见，短时测试、不对着人耳；不带进他人店铺/直播间/演出。

## 坑

- **坑：用户问板子的硬件行为（怎么关机、某个灯为什么闪）时，拿固件 README 或常理作答，被一句「去查硬件本身」顶回来。** 固件 README 写的是**这份固件**的交互，不等于**这块板**的硬件定义——本次 README 写「长按电源键约 1.2 秒关机」，官方硬件文档给的是双击电源键关机；绿灯官方定义为下载模式指示，不是「没关死」或「在充电」。这类问题一律先查板子的官方硬件文档/产品页，把结论拆成「固件层行为」和「板级硬件行为」两层说；查不到就明说去查官方资料，别用「应该是」填。灯或按键的官方定义也可能与某个具体固件的实现不同，先确认问的是板子本身还是板上跑的那份固件。

- **坑：用户说表「僵死、触摸只能在亮灭之间切、进不了功能页」先别改触摸驱动，那是锁屏设计。** 先用 vision 看实拍：表盘时间/日期/图标正常渲染、无花屏＝固件活着，不是死机。真因常在 `lock.c`——锁屏期解锁只绑 BOOT 侧键、上滑手势被刻意注释掉，触摸只触发 idle 重置把屏从熄屏拉回全亮，于是「碰一下亮、过会儿又暗」，永远停在表盘。改法是给 `watchface_root()` 加 `LV_OBJ_FLAG_CLICKABLE` + `LV_EVENT_GESTURE` 回调（`LV_DIR_TOP` 时 `lock_set(false)`），侧键解锁保留；判据与完整改法见 `references/soround-c152-porting.md`「表盘只认 BOOT 侧键解锁」一节。
- **坑：刷大 ESP-IDF 镜像（>5MB）用整包长写或固定边界分块，改写多轮都白费。** 整包一次 `write_flash` 写到一半芯片停止响应；固定 256KB 分块则必有一块首字节是 `0x3a`（ASCII `:`），被 esptool 当 Intel HEX 走 `loadhex`，第二字节非 UTF-8 就 `UnicodeDecodeError`，看着像镜像坏了实为格式误判。正解：动态分块保证每块首字节 != `0x3a`，每块独立 esptool 会话 + `--verify`，子进程捕获用 PIPE + `.decode('utf-8','replace')` 不用 `text=True`；verify 成功认 `Hash of data verified.` / `verify OK (digest matched)`。完整脚本与地址布局见 `references/soround-c152-porting.md`。

- **坑： Bruce 等带 git submodules 的工程用 `git clone --depth 1` 或下载 zip 快照后，7 个子模块目录（lib/Adafruit-BusIO、DisplayDrivers、SensorLib、XPowersLib、ESP32_Button、RotaryEncoder、Adafruit-PN532）是空的，编译报 `MissingPackageManifestError: Could not find library.json/library.properties/module.json`。** 根因是 depth-1 / zip 不拉子模块，不是源码坏了。修法：读 `.gitmodules` 拿到每个子模块的 owner/repo，用 `https://ghfast.top/https://github.com/<owner>/<repo>/archive/refs/heads/<branch>.zip` 逐个下载（ghfast 绕过直连 TLS 中断；分支先试 main 再试 master，404 就换），解压后把顶层目录内容移进对应 `lib/<name>/`，确认每个目录有 `library.properties` 或 `library.json` 再编译。补完子模块后 `pio run` 才能过。

- **坑：想用 `-O2` 优化却在 `build_flags` 里写，结果被平台注入的 `-Os` 覆盖，编出来还是 `-Os`。** espressif32 平台在 `build_flags` **之后**注入 `-Os`，写在 `build_flags` 里的 `-O2` 会被它盖掉且无任何提示。修法：`platformio.ini` 另加一段 `build_unflags = -Os` 显式剔除，`build_flags` 里写 `-O2` + `-ffunction-sections` + `-fdata-sections`（配合已有的 `-Wl,--gc-sections` 才真回收未用段）。改完核对编译日志里的实际 flag，别只看 ini 写了什么。-O2 的体积通常比 -Os 涨约 5%，8MB 板放得下。

- **坑：往 FW/下载页 scp 文件不带服务器密钥时返回码骗人，文件其实没上去。** 直连 `scp file root@host:/path` 在这个环境下可能 exit 0 但目标文件不存在，随后 `md5sum` 目标返回空串——看着像"MD5 不一致"，实际是没传。固定带 vault 私钥（`scp -i <vault私钥> ...`），上传后立刻两端 `md5sum`，本地与远端都非空且相等才算成功；只有 MD5 一致才去远程更新 index 的版本引用。

- **坑：设置页增删一项要同步改多个平行的显示数组/下标，漏一处就「设置关不掉 WiFi」这类半生效。** 本次加 WiFi 开关同时动了：设置项名字数组、`vals`/值数组、每项显示值 `g_setValues[][]` 的第二维大小、`adjustSetting()` 的 switch case、左右导航取模、关于本机入口的比较下标、以及 `Settings` 结构体 + NVS load/save。任何一处没改全就出现「项数对不上」「调节写到别的项」「开机不恢复」——所以加一项后 grep 该项名字串，确认显示数组、值数组、case、导航模数、持久化字段五处都在。
- **坑：长实验会话收尾打包，先确认当前源码是不是要交付的那个版本，别把没验证的实验代码带进正式包。** 本次源码 `app_deauth.cpp` 里留着从未真机验证过的「边发边抓+满功率」实验改动，而板上跑的正式包是另一版；编译通过只说明能编，不说明这是要交付的功能集。打包前先 `md5sum` 当前源码与 dist 里已验证正式包对应的源版本做比对，或明确列出本次要带的功能清单，再决定保留/回退实验文件；否则一次「加个小开关」的交付会夹带一堆未验证行为，出问题分不清是哪处。
- **坑：用户说「刷完还是旧版本」先查写死的版本串，别先怪刷错包，也别只改一处。** 版本号常散在好几处硬编码：自检/关于页的 UI 串（`pages.cpp` 里的 `"v0.8.0"`）、开机日志的 `fw=` 串（`main.cpp`）、日志上报 URL 里的 `fw=`（`netup.cpp`）、心跳上报 JSON 里的 `"fw":"1.1.1"`（`main.cpp` 的 `reportBeat()`）。**心跳这处最容易漏**：用户在心跳页/服务器设备列表里看到的就是它，只看 UI 串和串口日志会以为「版本号删了、看不到版本」。它们跟真实编译版本互相脱节——只改 UI 那处，用户看自检页是新版、服务器后台和串口日志仍是旧号，又来一轮「刷完没变化」。定位顺序：`grep -rn '固件版本\|v[0-9]\.[0-9]\|fw=\|VERSION' src/` 把所有出现处一次列全 → 逐处改成同一版本 → 重编 → 对裸字节 `open(bin,'rb').read()` 搜新串确认进了固件。先查这个再谈重刷，省掉整轮重打包。
- **坑：拿设备截图去改源码前，先确认截图里的界面在当前源码里真的存在。** 截图显示的对话框/功能若在源码里一条都搜不到，设备跑的就是另一版固件，改当前源码等于白改。中文界面多为字库码点绘制，直接 `grep` 汉字常落空——用 Python 正则 `[\u4e00-\u9fff]` 扫全部 `.cpp/.h` 的字符串字面量，再看 `tools/genfont.py` 字表：字表里只有「上下选择 / 确认进入 / 返回上级」这类通用词、却没有截图里的整句时，就是版本不符。先一句话确认设备当前版本，再决定改哪份源码。
- **坑：功能「无法启动」只盯第一个明显的判断，漏掉后面整条预检链。** 沿「按确认 → 预检 → 真正动作」逐段追：第一个闸（SSID/权限硬判断）去掉后还起不来，往往是后面的预检在依赖「使用时根本不在场的基础设施」（要连自有网、ping 自有网关、读在线状态），现场条件不满足就一直中止。诊断法：把每个中止分支的原因打到屏幕上，按现场现象定位到具体那一段；只有该预检的输入在现场确实不存在时才谈移除，并守住「边界」节的射频/对象约束，不为让它跑起来就突破不伤害底线。移除后再 grep 真正的动作函数，确认里面没有第二道重复检查（如发射函数里又查一次 SSID）。
- **坑：功能「起不来 / 坏了」先分清「从未启动」还是「启动后失败」，别拿配置没生效当功能故障。** Bruce 的 `startupApp` / `wifiAtStartup` 在 `main.cpp` 里经 `bruceConfig.fromFile(setupSdCard())` 读取——插着 SD 卡就从 SD 读，刷进 LittleFS/spiffs 那份根本不加载。曾把 WebUI 自启配置刷进 LittleFS、见 AP 没广播就断言「WebUI 因无 PSRAM 内存不足起不来」；真相是配置从没被读过、WebUI 压根没启动，谈不上内存爆，这个结论被用户「有没有可能 WebUI 本身是好的、只是配置原因」翻案。下「功能坏 / 内存不够 / 不支持」结论前，先确认功能是否真被执行到：查配置读哪份 FS、启动分支进没进、有没有真机日志；分开「没触发」和「触发了但失败」，两者修法完全不同。判「配置生效没」靠源码读取路径 + 真机回包，不靠「我刷进去了」。
- **坑：WPA 握手抓包一直只有 24 字节空头，先查 EAPOL-Key 的 Key Info 字节序，别先查存储/上传。** `sniffParseFrame()` 里若写成 `ki = (p[off+6]<<8) | p[off+5]` 就是读反了；正确是 `(p[off+5]<<8) | p[off+6]`（Key Info 是大端 uint16，版本在 bit0-2、类型在 bit3）。`sniffParseKeyInfo()` 按大端取位，字节序一错 `k.type` 恒为 0，`sniffClassifyMsg()` 直接返回 0，所有握手帧被丢弃——抓→存→传链路全是好的，就是帧从没进 ring。判据：改成大端后同一环境立刻抓到 M1/M3 真帧（Key Info 0x008A/0x01CA）。另外单射频边发 deauth 边抓时，EAPOL 帧会被管理帧洪泛挤出环形缓冲，诊断副本要给 EAPOL 单独留一段环形区。

- **坑：deauth/disassoc 这类管理帧用 `esp_wifi_80211_tx` 发射返回 `0x102`（日志 `unsupport frame type: 0c0`），别在 UI 时序、扫描、WiFi 模式、残留硬闸上打转——是驱动层 `ieee80211_raw_frame_sanity_check()` 拦的。** `libnet80211.a` 这个检查只允许 beacon/probe/action/non-QoS data，管理帧（deauth 0xC、disassoc 0xA）被挡下，`esp_wifi.h` 里该 API 的注释也写明了支持范围，先读注释再动手。修法是链接期用同名强符号覆盖：建 `wifi_sanity_override.cpp` 定义 `extern "C" int ieee80211_raw_frame_sanity_check(...)` 恒返回 0，`platformio.ini` 的 build_flags 加 `-Wl,--allow-multiple-definition`；先验符号真进了产物（`nm firmware.elf | grep -i ieee80211_raw_frame_sanity_check` 看到 `T`），再真机测。自测绕开 UI，打 `sent=N fail=N` 才算数。详见 `references/attack-capability-matrix.md`「WiFi deauth 发射」一节。
- **坑：几个互不相关的功能一起失效，先查共享资源耗尽，别逐个修功能。** 去认证、抓包、探测、微震、听声同时「没功能」，大概率不是五个独立的 bug，而是它们共用的东西崩了——典型是 heap 被吃到几千字节、日志队列打满（日志里 `heap=3000`、`logq=6143` 这种）。先拉一次运行日志看 heap/队列随页面切换的曲线：进某页后 heap 断崖式下跌就是那一页的大块分配或协议栈问题，而不是那个功能本身没写。修法顺序是先给每个页面进/出门埋带 `heap` 的日志（`LOG_ENTER/LOG_LEAVE` 自带 `ESP.getFreeHeap()`），拿真机数据定位到具体页，再谈改代码；凭静态阅读说「接线完整、功能都在」当成修好，用户一句「一个都没改好」就把信任打没了。真机已确认的一条具体机制：**NimBLE 的 `BLEDevice::init()` 一上来常驻 70–100KB，而 `stopScan()/stopAdv()` 都不还内存**——无 PSRAM 的 ADV 总共才约 320KB 堆，一个蓝牙页就吃掉五分之一且退出不还，后续所有页在低位硬撑、连锁失效。修法是给共享 BLE 单例加引用计数（进页 `hold()`、离页 `release()`，计数归零才释放）。**释放方式按版本实测二选一，别默认 `deinit(true)` 一定有效**：理论路径是 `BLEDevice::deinit(true)`（`release_memory` 必须显式传 `true`，默认 `false` 不退堆；deinit 前把各页缓存的 `BLEScan*/BLEAdvertising*` 置空，否则下次 init 拿到悬空指针、表现为「第二个蓝牙页一点就重启」）；但 arduino-esp32 8.0 上实测 `deinit(true)` 反复 init/deinit 后堆并不回到基线（heap 仍卡在约 30 KB），这时改走**栈常驻**——init 一次，release 归零只 `stop()` advertising/scan、不 deinit，后续蓝牙页复用同一栈。判据统一为 AUTOTEST 连进两次同一蓝牙页，第二次仍能起、heap 回到基线才算真修好——按这个结果选 deinit 还是常驻，不按文档假设。
- **坑：拿本地 ELF 直接 addr2line 解串口崩溃栈，行号对不上还当结论。** 真机 `abort()`／Guru Meditation 会打印 backtrace 和 ELF SHA（`0d3a93964` 这种短哈希）；解栈必须用**与设备上那版固件完全一致**的 ELF——先比对串口打印的 ELF SHA 与本地 `firmware.elf` 算出的 SHA，不一致就是两版固件，addr2line 给的函数/行号只能当方向参考，不能定根因。这次就是串口 `0d3a93964` vs 本地 `45ee81af` 不匹配，只读出「BLE 扫描回调 → Service UUID 解析 → `std::vector` 扩容 → abort」这条方向，精确根因要靠新包复测确认。工具链自带 addr2line：`toolchain-xtensa-esp-elf/bin/xtensa-esp32s3-elf-addr2line -e firmware.elf <pc>`。另记：8MB 无 PSRAM 的 ADV 上 BLE 扫描回调里解析广播、频繁 `std::vector` 重分配容易在低 heap 下 abort，修法是回调整体 try/catch + 限制解析数量 + 避免在回调内重分配。
- **坑：把串口日志当文件找。** 串口输出是实时流、不落盘；要留证据就在 Mac 上 `cat /dev/cu.usbmodemXXXX 115200 > /tmp/adv_serial.log`（设备节点拔插会变，抓取脚本要加断开重连循环），或用 `screen /dev/cu.usbmodemXXXX 115200` 实时看（`Ctrl+A` 松手再 `Ctrl+D` 退出）。旧固件若只在自检页写过 `Serial.*`，坏功能不会打印任何东西，串口里除了崩溃 backtrace 看不到原因——排障前得先给功能页埋进出门/按键日志，否则等于没有可观测性。
- **坑：把 M5GFX 的 efontCN 当成“灰度字库”，以为换个 bin 就能改善显示。** efontCN 是 U8g2 **1-bit** 字模（字模头 `y 0 3 2 …`：bits_per_0=3、bits_per_1=2，`U8g2font::drawChar` 只取两色），没有抗锯齿；想让大字号的汉字变细腻只能自写字模渲染层。**小屏上的“字难看”先量比例再谈位深**：ADV 16px / 135px = 11.9% 屏高，看着正常；同一个 16px 放到 466×466 的 StopWatch 上只占 3.4%，观感差距来自字号与屏幕尺寸失配，不是点阵位深。给大屏板子定字号按“屏高的 10–12%”起步，别照抄小屏的 px 值。
- **坑：自造点阵中文字库用多级灰争取“细腻”，小屏上反而笔画忽粗忽细。** 灰阶在笔画边缘铺半透明像素，斜笔/钩笔吃到的灰比横竖多，视觉上粗细不匀；同一字号下纯二值（单阈值约 110）是 1 px 实心，横竖撇捺宽度一致。**判“字好不好看”按目标显示尺寸下的笔画均匀度，不按“清不清楚”**——按清晰度选会选到发虚的灰阶版。改字体前必须按真实字号逐字 A/B 渲染、放大横拼对比；字号要跟着屏高走（屏高 10–12% 起步），别靠渲染缩放放大，缩放会糊。阈值、字节布局和 A/B 做法见 `references/ui-mockup-rendering.md`「自造点阵中文字库」一节。
- **坑：装平台不带代理。** 国内直连 GitHub 是 0 字节且不报错，表现成“卡在 Downloading 0%”，容易误判成网断了。先 `curl -I https://github.com` 看返回码，再决定挂不挂代理。
- **坑：第三方固件 fork 编不过就一直修工具链，其实源码树本身不完整。** fork 报 `KeyError: 'tagtinker'`、全仓无 `manifest.txt`、`applications/` 是空壳、`git rev-parse` 无输出＝不完整克隆，换 IDF tag、补调试工具、手工喂 env 全是白费。动手修环境前先 `git rev-parse HEAD`、`find . -name manifest.txt | wc -l` 确认源码树完整；重 clone 若 401（仓库私有/删除）就果断放弃这条路线，转去编源码完整、依赖缓存可用的成熟工程，别在第 N 轮环境调试上继续烧时间。
- **坑：原生 USB（TinyUSB CDC）板在跑着第三方固件时，用 esptool 软件复位拉不进 download 模式。** `--before usb_reset` / `--before default_reset` 都拉不动，自动轮询等 download 窗口必然超时（等满 15 分钟也是非零退出）。原因是这类板（ADV/Stamp-S3A）走原生 USB Serial/JTAG，**没有 USB-UART 桥片，板上也没有把 DTR/RTS 接到 GPIO0/EN 的自动下载电路**——esptool 依赖的那套自动复位根本不存在，纯软件进不了 ROM 下载模式。软件侧到这个硬边界就停：刷回/换固件需要物理拉 G0+EN（G0 → 断电 → 插线 → 松 G0）或外加硬件，留给用户，别半夜无限轮询、也别反复要求他按键。引脚追踪、G3 误区、MOSFET 方案与 OTA 前提见 `references/adv-boot-download-mode.md`。
- **坑：把 ADV 的 G3 当复位/RESET 脚、以为它能控制 EN 或 G0。** 官方 Cardputer-Adv 原理图上 G3 就是普通 GPIO3（`P1-3 → M1-3`），EN 是独立网络（`P2-7 → M1-22`），无 RESET 标号；G3 既不接 EN 也不连 G0。要复位只能动 EN，别拿 G3 冒充。
- **坑：`esptool flash_id` 报 `No serial data received` 就换参数反复重试。** 这条表示设备没在下载模式，不是波特率/芯片参数问题；按纪律立即停，等用户物理操作进下载模式再识别一次。
- **坑：esptool v4.x 把 `--flash_mode/--flash_size/--flash_freq` 写在 `write_flash`/`verify_flash` 子命令之前，报 `invalid choice: 'dio'` 写入失败。** 这三个是子命令参数，必须写在子命令**之后**：`esptool --chip X --port P write_flash --flash_mode dio --flash_size 8MB --flash_freq 80m 0x0 bin`；写在前面 v4 会把 `dio` 当子命令解析。失败发生在参数解析阶段、Flash 未动，改脚本命令顺序重试即可，别改参数值、别换口、别升级工具。
- **坑：识别显示 `Flash type set in eFuse: quad (4 data lines)` 就把配置从 `dio` 改成 qio/qout。** 2 线模式写 4 线 Flash 能成功、只是慢一点，参数值与配置一致才关键；为「看起来匹配」临时改 flash 参数或升级工具只会引入新变量，保持原配置。
- **坑：把“平台装好”当“能编译”。** 平台只是板子描述，编译器是随后单独下的工具链；`packages` 只有几 MB 时编译必然失败。
- **坑：把机身 USB-C 当“只供电”。** ESP32-S3 走原生 USB-OTG 的板子（ADV 就是），Type-C 既能烧也能串口，没有桥片；反过来，误以为要拆核心模块会让用户白拆一遍。查官方文档“Download Mode”那一段确认，不靠印象。
- **坑：拿视频里的外观当型号结论。** 同系列外形接近，靠丝印和屏幕上的字确认；用户口述的型号名（zero / s3 / adv）经常对应另一款产品。
- **坑：把“能编译”当“能在实机跑”。** 板子到手前的一切都是未验证；交付时明确说“未上机”，不要把猜测写成结论。
- **坑：一次性写完大固件再刷。** 硬件自检没过就叠功能，出问题没有可回退的基线；每加一层功能前先确认上一层在实机上还正常。
- **坑：把“编过”当“功能都有”。** 代码里没写的东西（恢复模式、A/B 切换、断网回落）不会因为说出口就存在；交付清单逐条 grep `src/` 对一遍再报。
- **坑：把“背光亮、屏发蓝、画面全黑”当成刷成砖。** 背光和板上状态灯亮着说明固件在跑，只是显示初始化没对上（板级定义错、库版本不认这块屏、固件与机型不匹配）。判断口径：灯亮或屏发亮 = 可以救，重刷正确固件即可；真砖是灯全灭、插线也进不了下载模式。先给这个结论再谈重刷，否则用户会以为要返修。
- **坑：C152/StopWatch 物理黑屏时，拿启动日志里的 `CO5300 panel ready` 当「屏幕已亮」，或把 M5IOE1 当 TCA9554 去补驱动。** 屏幕供电与复位走 IO 扩展器 M5IOE1（实体是 PI4IOE5V6408，内部 I2C 地址 0x4F，寄存器 MODE=0x03 / OUT=0x05），面向小智板的固件从不初始化它——QSPI 初始化照样成功、日志照样打 panel ready，但物理屏因供电轨没开、复位没释放而全黑；拿 TCA9554 组件去补会挂错芯片和地址，越补越偏。判「是否点亮」以物理为准，日志 ready 只证明 QSPI 链路通；移植到 C152 必须先在 `init_i2c()` 之后、`display_init()` 之前显式初始化 IOE1 的电源轨与复位脚。C152 硬件细节见 `references/soround-c152-porting.md`。
- **坑：第三方整包黑屏后接着试下一个整包。** 8 MB 融合整包写 0x0 后“完全黑、无反应、不开机”（连背光都没有）＝这次写入出的组合起不来，不是板子废了。顺序固定：拨 OFF 再 ON 真断电重开一次 → 仍黑就进下载模式重刷**已知能开局**的那版（自己验过的整包或用户确认能用的那版）把机器拉回来 → 再回头查原因。拿没验证过的候选整包一个接一个往上试，每试一次用户就多信一分“板子被刷坏了”。
- **坑：退出功能页别用 `WiFi.mode(WIFI_OFF)` 了事，会把后台心跳/日志上报一起掐死。** deauth 这类页为独占射频，进页时把 WiFi 切 STA/开混杂；若 `xxxLeave()` 用 `WiFi.mode(WIFI_OFF)` 收尾，退页后设备不再重连，心跳和日志全断，诊断日志卡在 `tick page=0` 而 `logq` 只涨不落。退页应主动 `netupEnsureSta(6000)` 恢复 STA 重连，把射频还给后台上报任务。判「退页有没有恢复」看服务器日志是否重新出现 `beat=`/新页 `heap=` 埋点。
- **坑：给用户加「常驻 WiFi 开关」别只调一次 `WiFi.mode(WIFI_OFF)`，会被后台联网任务顶回来。** 日志上报、心跳、抓包上传都会调 `netupEnsureSta()`/`ensureSta()` 重连 STA，关掉几秒后 WiFi 自己又回来了。正确做法：设全局 `volatile bool s_wifiEnabled`，开关时改标志并主动 `WiFi.disconnect(true); WiFi.mode(WIFI_OFF);`，同时在 `ensureSta()` 开头 `if (!s_wifiEnabled) return false;`——从源头拦住所有后台重连路径。开关状态存 NVS（`prefs.putUChar("wifi", on)`），开机 `settingsLoad()` 后 `netupSetEnabled(settingsGet().wifiOn != 0)` 恢复。设置项取值显示「开/关」、`adjustSetting()` 里切换后立刻调 `netupSetEnabled()`。
- **坑：让设备「边抓包边上传」。** ESP32-S3 只有一个 2.4 GHz 射频：开混杂监听或当 AP 时就同时占着它，STA 连不上路由器，上传必失败且现象像「服务器挂了」。时序固定为 抓 → 停监听 → 切回 STA 连网 → 流式 POST → 成功后删本地。大文件（pcap、录音）用 `HTTPClient::sendRequest(Stream*, size)` 流式发，不要先读进内存——ADV 没有 PSRAM。
- **坑：SD 卡「挂上了」不等于「能写」。** `SD.begin()`/`SD.cardType()` 成功、`storeOnSD()=1`，但 `SD.open(path, FILE_WRITE)` 返回空文件（`opened=0`、随后 `exists=0`）——别再往「路径漂移」「卡没插好」上查。两处修：① 把 SD SPI 时钟从 20 MHz 降到 4 MHz（`SD.begin(cs, spi, 4000000, ...)`），高时钟下这类卡能挂载但写失败；② 给存储层加强制路径前缀，以 `/fs/...` 开头的路径直接走内置 LittleFS，让 pcap 这类小文件绕开问题卡（`storeOpen/storeExists/storeRemove` 都按前缀选后端），写成功的文件名要原样记进当前路径变量，保证后续读回/上传走同一后端。**同一次 slot 分配只调一次**——回退重试时两次调用 `takeSlot()` 会跳过编号、让文件名和 NVS 指针对不上。
- **坑：绕开 SD 后 `opened` 仍是 0，先查 LittleFS 路径有没有多套一层 `/fs`。** `LittleFS.begin(true, "/fs", 10)` 之后，挂载点已经是 `/fs`，`LittleFS.open("/fs/sniff/x")` 实际找的是 `/fs/fs/sniff/x`，`dirfs=0`、`exists=0`、`opened=0`，而 `total`/`used` 显示文件系统明明挂好了——现象极具迷惑性。判据：`storeExists("/fs/sniff/x")` 和 `LittleFS.exists("/sniff/x")` 必须等价。修法是 `mapPath` 对 `/sd/` 和 `/fs/` 两个前缀都剥成内部 `/xxx`，`fsReady()` 里建目录也写 `mkdir("/sniff")` 而非 `mkdir("/fs/sniff")`。诊断时直接打一行 `LittleFS.open("/sniff/x", FILE_WRITE)` 的裸结果，一步区分是路径前缀问题还是挂载问题。
- **坑：存储写回退到 LittleFS 后，读/存在检查/删除必须对称回退，别只改 `storeOpen`。** `SD.open(path,"w")` 失败回退 LittleFS 写成功后，`storeExists()`/读/`storeRemove()` 若仍按 `/sd/` 前缀查 SD，就出现「写进去了但 `exists=0`、`upload no file`、上传自检 `code=-2 打不开文件`」——写落一个后端、读查另一个后端。修法：`storeOpen`/`storeExists`/`storeRemove` 三处都做「SD 路径先试 SD、失败再回退 LittleFS」的对称分支，`storeRemove` 的 `SD.remove()` 也判返回值、失败再删 LittleFS。判据用服务端落文件，不追设备自报的 `code=`。
- **坑：`fopen("w")` 不建父目录，新建抓包文件前必须先建目录。** `open` 返回失败、`exists=0` 却查不出原因，八成是 `/sniff` 目录从没建过——`fopen`/`File` 的写模式不会自动 mkdir。在 `openPcap` 里显式 `storeMkdir("/sd/sniff")` 和 `storeMkdir("/fs/sniff")`。`storeMkdir` 必须先用 `isFsPath()` 判前缀：卡在 `sdReady()=true` 时，写死走 `SD.mkdir("/fs/sniff")` 会在卡上建出一个名字带 `/fs` 的怪目录，内置 FS 侧仍没目录。
- **坑：把 C++ 头 include 进 `extern "C" {}` 里。** 模块源码里为了调 `esp_wifi_*` 把 `extern "C" { #include "esp_wifi.h" }` 写对了，却顺手把 `ui.h`/`storage.h`/`pages.h` 也塞进去，编译过、链接报一堆 `undefined reference`（C 链接名去查 C++ 符号）。`extern "C"` 只包纯 C 头，自己的头一律留在外面。
- **坑：只验源码不验二进制。** 改了别人仓库的固件，要确认新代码真被链接进去：AP 名/口令/URL 这类 ASCII 字串可以 `strings firmware.elf | grep`，但**中文字串用 `strings` 看不到**（它只打可打印 ASCII）；改用原始字节搜 `open(elf,'rb').read()` 后 `"升级模式".encode() in raw`。这一步五分钟，能避免把“改了没编进去”的包发给用户。
- **坑：字库生成脚本的补丁成了死代码。** 往 `genfont.py` 的 `collect_chars()` 里加常用字时，插入点落到 `return sorted(chars)` 之后，等于没加且一条报错都没有——编出来的固件仍是原来那几百字，屏幕上大量豆腐块。每次改完立刻 `grep -o 'CN_COUNT = [0-9]*' include/font_cn.h` 核对数字，并 `stat` 确认 `font_cn.h` 的修改时间早于 `firmware.bin`（后台跑生成脚本时尤其要看）。
- **坑：改字库位深只改了生成端，没改所有解析/渲染端。** 自研点阵从 2bit/px 4 级灰改成 1bit/px 二值时，`pack()` 每行字节数、头文件 `struct bmp[N]`、以及每个渲染函数（原尺寸 / 放大 / 缩到小字号三处）的 stride 与移位必须同时改；漏一处就整屏错位或全是灰块。模拟器常另存一份 `src/ui.cpp` 和 `include/font_cn.h`，固件改完要对两份施加同样改动再跑模拟器截图，并 `readelf -sW firmware.elf | grep CN_GLYPHS` 核字库大小（应等于字数×(每字字节数+码点2字节)）。选二值阈值时以 A/B 生成脚本里那一行的字体+阈值参数为准，别只信图上小字标注（容易被读错）。
- **坑：把语音转写里的“固件”当成“稿子/股价”。** 这几个词在他的语音里几乎每次都被转成同音字，而他确实也会聊稿子，所以不能只靠词面判断。判据是**当时手上在干什么**：正在折腾烧录、编译、设备，一律按“固件”理解并一句话确认；顺势展开写稿或选题的工作流就整轮跑偏，要花好几轮才拉回来。
- **坑：把「方向键要按 fn」当成 ADV 的硬件设计。** Cardputer ADV 的四个独立方向键经底库 remap 后就是 `;` `.` `,` `/` 四个字符，**不需要 fn**；只有老 Cardputer 才要 `fn + ;.,/` 组合。`kbd.cpp` 里写成 `if (fn) { up = hasChar(';') ... }` 就让方向键在菜单里全部失灵，用户会描述成「必须按 fn 才能选」「蓝牙广播和红外页光标不动」——一个 `if` 卡死三个页面，而那两个页面自己的 `handleKey` 其实是对的（它们只是收不到方向事件）。键表任何地方出现 `if (fn)` 都当 bug 处理。
- **坑：把「任意键继续」写成只认回车。** 按键层只产生有限的 KeyId（方向/OK/ESC/R）时，按字母根本没有任何事件，提示写「按任意键」而实际只有 OK 生效。两条修法任选：给 `kbdPoll` 加一个 `K_ANY`（任意字符键首次按下时产生一次，用 `keysState().word` 与上一帧比对做边沿），或提示层直接读 `word.size() > 0` 做上升沿检测。交付前用「按 a、按 3、按空格」各试一次。
- **坑：一次按键弹出多个动作、文字重复 N 遍、光标一次跳 N 格，先数 `kbdPoll` 把同一按键发了几个 KeyId，别当 N 个独立 bug 分页面修。** 症状里反复出现的同一个数字（弹 3 个、文字 3 行）就是「一次物理按下产生 N 个逻辑事件」的指纹，根因在输入层不在各页面。`kbdPoll` 既给命名键发 `K_R`/`K_OK`，又用 `keysState().word` 上升沿给「任意键继续」发通用 `K_ANY`，同一字符就被发两次（命名键那次已表达意图，`K_ANY` 必须排除已识别的命名键）；再叠加自动重复（首次 400 ms、之后每 120 ms 连发），按住稍久就是 3 次以上。`handleKey` 入口已有 `key=%d page=%d help=%d` 日志，一次短按若打印多行即坐实重复事件——先修输入层去重，别去每个页面里堵。
- **坑：自检读 WiFi MAC 前先 `WiFi.mode(WIFI_STA)`。** 射频没就绪时 `WiFi.macAddress()` 返回空串或全 0，自检误报「无线芯片自检失败」（而抓包、扫描其实都正常）。改 `esp_read_mac(mac, ESP_MAC_WIFI_STA)` 直接读 eFuse，不开射频、不受 STA 状态影响，记得 `#include <esp_mac.h>`。
- **用户 Mac 上装不了或不想装环境时，走反向 ssh 隧道 + 自愈循环**：Mac 侧 `ssh -R 2222:localhost:22 -N tunnel@<服务器>`，容器侧 `~/.ssh/config` 用 `ProxyCommand` 穿服务器得到 `Host mac`，之后 `ssh mac '<cmd>'` 直接使唤那台机器刷机。**macOS 上放后台必须 `</dev/null >/tmp/x.log 2>&1 & disown`**，只写 `nohup ... &` 会被 zsh 以 `[1] + suspended (tty output)` 挂起（后台进程仍想写 tty），用户看到的是“跑完了但没生效”。外面套 `caffeinate -i` 防睡眠、`while true; do ssh ...; sleep 3; done` 自愈，并先把公钥写进服务器账号的 `authorized_keys` 免掉每次输密码。**发这条命令时明确要求用户贴完别关终端窗口**——很多人贴完就关，后台 ssh 随之被带走，隧道又断。**判据**：`Connection timed out during banner exchange` 是 Mac 睡了或隧道转发端没应答，不是服务器 2222 的问题（服务器侧 `ss -tn | grep :2222` 会看到 CLOSE-WAIT 堆积）。**会话在、转发没起**：跳板机 `ps aux | grep 'sshd: tunnel'` 有会话但 `ss -ltnp | grep 2222` 无监听，说明认证过了但 `-R` 转发没建起来（多半 `ExitOnForwardFailure` 挡掉或中途换过网），让用户原样重跑自愈命令，别在容器侧反复试。**半死的隧道最阴险：服务器 `ss -ltnp` 仍显示 2222 LISTEN、`</dev/tcp/127.0.0.1/2222` 也通，但 Mac 侧进程已僵，任何 `ssh mac` / `scp` 都卡住**——`scp` 停在 sftp 子进程几分钟不报错，别当成「文件大传得慢」，直接 kill；`ssh` 加 `ConnectTimeout` 也救不了 banner 阶段假死。这种状态服务器侧修不了，把那条自愈命令原样发给用户在 Mac 上重跑。隧道通了之后，靠 SSH 自己跑完读串口 / esptool 重刷 / 抓日志验证的闭环、以及串口占用清理，见 `references/hardware-debug-over-ssh.md`。
- **坑：用户手上不止一块板、只说“刷”时不先确认当前物理接的是哪块就直接写包。** 不同机型的固件 bin 互不通用（板定义、分区、音频链全不同），把 S3 的包写进 ADV 或反过来就是黑屏、要进下载模式救。每按一次“刷”之前都先 `esptool --chip esp32s3 -p <port> chip_id` 读 MAC、再核对 USB 序列号，和刷机台账里记的板卡标识逐一比对；对不上就让他换板，绝不靠猜。每块板的序列号/MAC 记进台账，刷前必查。
- **坑：直接跑现成刷机脚本，脚本里写死的固件 SHA 还停在上一版，校验那步必失败。** 刷前 `cat` 脚本把硬编码的期望哈希（`FW_SHA=` 之类）抄出来，和本次 release 的 `SHA256SUMS` / 实测 `shasum -a 256` 逐字比；对不上说明脚本是用旧包写的，换正确哈希或换包，别让脚本替你选版本。脚本注释里的板型、Flash 容量同样可能是另一块板的遗留（本次脚本写「16MB flash」，实测待刷板是 8MB），一律以刷前 `chip_id` / `flash_id` 实测为准，不读注释。脚本里若有 `read -r _` 等用户按键进下载模式，走 SSH 闭环时改成 `--before default_reset` 全脚本化，别把物理按键带回自动化链路。
- **坑：为抓启动日志用 pyserial 打开串口并动 DTR/RTS，把芯片按进了下载模式。** 真触发是 DTR 的 True→False 下降沿（macOS pyserial `open()` 驱动先把 DTR/RTS 拉高，应用随后置 False 就产生下降沿），日志是 `rst:0x15 (USB_UART_CHIP_RESET), boot:0x23 (DOWNLOAD)`；读到的是下载日志或 0 字节，看着像“固件没起来”。预置 `s.dtr=False` 再 `open()` 也挡不住这一下。抓日志必须从 `open()` 那一瞬就开后台读线程全程捕获（见 `references/hardware-debug-over-ssh.md`），别 `sleep()` 后才 `read()`——启动头早打完，会误判 `in_download=false`。别据这段日志断言固件没启动，刷机正确性以 `Hash of data verified` / `-- verify OK (digest matched)` 为准。
- **坑：外设拔掉后串口日志突然全无声，先做两次只读探针再决定要不要重刷。** ① `esptool chip_id` 读到芯片/MAC/容量 = USB 和芯片都活着；② `esptool read_flash 0x0 0x1000 /tmp/now_4k.bin`，和已知好备份的前 4KB 各算 sha256 对上 = bootloader/分区表完好。两条都过就证明问题在运行时状态、不在 flash 内容，做一轮 `write_flash 0x0 <已知好整包>` 见 `Hash of data verified` 即恢复固件，别反复盲刷。重刷后若被动抓日志仍只回 `boot:0x23` 那 152 字节下载头，多半是每次 open 串口/跑 esptool 又在重新 assert DTR（见上一条），不是外设没拆净；原生 USB 板没有软件复位能退出 download，物理断电/重插是脚本侧够不到的硬边界，留给用户，软件侧别再重试。
- **坑：刷完机芯片停在 `boot:0x3 (DOWNLOAD(USB/UART0))` / `waiting for download`，用 esptool `hard_reset`、RTS/EN、USB-Serial-JTAG 复位都出不来，就反复重刷。** strapping 只在 power-on reset / RTC WDT / brownout / SWD reset 时锁存，USJ reset 不重新锁存；正解是**物理短按一次电源键**（官方：单击电源键 = 开机/复位），软件发任何复位都无效。ROM 能握手、能读 MAC/PSRAM 就说明芯片健康，别从「日志 0 行」倒推成写坏。抓日志只用合规脚本：`open()` 前后都显式 `s.dtr=False; s.rts=False`、全程不 assert。**「卡在 DOWNLOAD 要按电源键」多半是抓日志脚本自己 assert DTR/RTS 按出来的假象**——改用合规脚本重刷 app 后直接抓，日志出现 `boot:0xb (SPI_FAST_FLASH_BOOT)` 就证明 app 已从 flash 自然启动，全程不用用户动手。用户对被要求按电源键极度反感（原话「别他妈让我按了」「你自己摁不就得了」），**穷尽脚本侧手段（合规抓日志 + 重刷 app）之前绝不让他碰按键**；真到必须物理复位时，也要自己先把能做的做完、把动作压到最少，别把他当远程测试员。也别在旧后台任务失败时对用户说「刷机终止了」——先看是不是上一版脚本的迟到输出，当前任务是否还在跑。
- **坑：移植模板固件到新板，只修当前报错的那个子系统，其余硬件配置还停留在供体板。** soRound 源自小智 1.75C，QSPI/I2C/触摸/IMU/音频/PMIC 六套配置全是那块板的；修好屏幕又冒出触摸、再冒出 IMU、再冒出音频。接手先把所有碰硬件的模块（各 `board_config`、各驱动 init）与官方同板源码逐项 diff，并用开机 I2C 扫描确认总线上到底有哪些芯片，一次性列全错项再改，别每个都靠黑屏/无应答倒逼才发现。逐芯片改法见 `references/soround-c152-porting.md`。
- **坑：拿启动日志里的 "xxx ready" / 自检绿灯当「硬件能用」。** `audio_bus_ready()` 只查 mutex、startup 的 AUDIO 灯只查初始化流程走过，都不探测 codec 是否真应答；屏幕 `panel ready` 同理（见前面 IOE1 条）。日志能证明的只有「软件初始化走完、没崩」；喇叭响不响、麦克风收不收、触摸准不准、IMU 方向对不对是硬边界，必须真人上手确认。汇报时把「配置对、能编译、不崩」和「物理功能待验」分开说，别用绿灯当硬件通过的证据。
- **坑：开机 I2C 扫描扫不到某芯片地址，别据此断定「这块板没这个硬件」。** 很多外设（codec/传感器）电源轨走 IO 扩展器，板级初始化没开电时芯片不上电、自然不应答——早期扫描无 codec 地址就判「无音频硬件」是错的，官方板级源码里 Speaker/Mic 一直在用。判「有没有」以官方板级源码和引脚表为准，扫描只回答「当前配置下谁在应答」；先按官方序列开电源轨再重扫。
- **坑：ADV 回主菜单后除 G0 外按键全失灵、串口刷 `Found 0 I2C devices` / `TCA8418 init failed`，先别改引脚配置、更别让用户按键试错。** ADV 的 TCA8418 键盘走内部 I2C，官方正确配置就是 `SDA=8 / SCL=9`、地址 `0x34`（web 核实过），这几个值是对的、不是配错。整条总线一个设备都扫不到（正常还应有 codec 0x18、IMU 等）说明 I2C 被整体拉死，最常见是顶部插着的 Cap（NFC/Sub-1GHz 那块）接触不良或短路把 SDA/SCL 拖死——先拔掉外接 Cap 再开机验证，别去改固件引脚。**用户可能归咎于「红外模块」：ADV 板载 IR 只有发射、走 GPIO44，不在 I2C 总线上，拔它不会让 `Found 0 I2C devices` 恢复；别顺着用户猜的那个模块白拔一轮，把物理动作对准 Cap。** TCA8418 初始化失败后 Bruce 会降级成老 Cardputer 的 GPIO 矩阵键盘，而 ADV 键盘不是这个硬件，于是只剩走独立 GPIO 的 G0 有反应、其余全废——这就是「G0 好用、方向键和菜单选项全失灵」的因果链，别把它当软件层的 `if(fn)` 方向键 bug（那条见上面另一坑）。拔 Cap 是物理硬边界（agent 远程做不了）；拔掉仍扫不到再从软件侧重编。
- **坑：刷完黑屏就一轮轮盲编译盲刷，刷两次还黑才回头找根因，用户直接质问「你有没有去找找原因」。** 黑屏先停手，从已知能点亮的官方底座/例程找这块屏的真实引脚与初始化序列，和当前工程逐项 diff（QSPI 引脚、分辨率/offset、init 命令、电源轨/复位的 IO 扩展器序列），每处改动标清「依据哪一行源码」，改一处、编一次、刷一次，别一次改一堆分不清哪处生效，也别用「可能是这个」当依据。
- **坑：GitHub Releases 的大 bin 直连被限速截断，文件大小一路变（如 968K→1.6M→1.86M），拿半截包去刷就是黑屏。** 换 GitHub 加速镜像前缀 `https://ghfast.top/https://github.com/<owner>/<repo>/releases/download/...` 通常一次拿满；拿到后按 release 页标的字节数 + MD5/SHA256 校验，本地和传到刷机机后再各算一遍，一致才继续。截断文件删掉重下，别拿半截包凑合。
- **坑：自动化接管串口调试时，先把端口占用和超时处理干净，否则会误判成「板子掉了 / 固件没起来」。** 用户把板子插好、授权你「自己连着测」时，走 `ssh mac` + pyserial/esptool 全自动，别再让他手动按键刷机；只有物理重插 Type-C 这一步留给他。必踩的几个：① 残留的 `python3 -c` / 串口读取进程占着 `/dev/cu.usbmodem*` 时，esptool 报 `device disconnected or multiple access to serial port`——先 `ps` 找 PID `kill -9`，别怀疑线或板子。② pyserial 读取不设 `s.timeout`（0.3–0.5 s）会永久卡在 `s.read()`，脚本挂死。③ pyserial 3.5 不能在 `serial.Serial(...)` 构造里直接传 `dtr=False, rts=False`；先 `serial.Serial()`、再赋 `s.dtr/s.rts`、最后 `s.open()`。④ esptool 子命令是 `chip_id`（下划线），`chip-id` 不认。⑤ 刷完 hard reset 后串口常只打印到 `E (369) quad_psram: PSRAM chip is not connected, or wrong PSRAM line mode` 就停，DTR/RTS 复位组合会造成这种假象，别据此断定固件没启动——**自研固件的 `logInit()` 是「串口 + 环形缓冲 + 后台 HTTP 上报」三路，USB-CDC 串口常常只带 ROM bootloader 那几百字节，应用日志走 HTTP POST 到服务器**。先读服务器日志文件确认 `boot fw=` 和各页 `heap=` 埋点在不在（路径见 `references/hardware-debug-over-ssh.md`），在就说明固件活着、问题在功能本身；服务器日志也没有才请用户重插一次线再抓。**注意：设备节点拔插后可能整个消失（不只是换号），`ls /dev/cu.usbmodem*` 查不到时就是 USB 掉线，不是脚本问题。** **但先排除 zsh 通配符空匹配的假象**：zsh 下通配符无匹配会报 `zsh:1: no matches found: /dev/cu.usbmodem*` 并直接不执行命令，看着像「没有串口」，其实端口一直在。本次设备插着、在下载模式，`/dev/cu.usbmodem14201` 从头到尾都在，就是被 zsh 空匹配误判成「无串口」，白等很久、反复让用户拔插。**列端口一律用 Python `glob.glob("/dev/cu.*") + glob.glob("/dev/tty.*")`**（不受 shell 通配符影响），再对找到的口跑 `esptool chip_id` 确认，绝不拿 `ls /dev/cu.*` 的空匹配当结论。多个串口时（Mac 上常混着 `Bluetooth-Incoming-Port`、蓝牙音箱等），按名字含 `usbmodem` 优先选 ESP32 口，别取列表首个——首个常是蓝牙端口，`device_connected` 这类测试会把蓝牙口当设备、证据写错。
- **坑：按 JSON over stdin/stdout 设计的远程 agent 脚本，被调用时必须带上它的 CLI 入口参数（如 `--once`），无参运行会静默不读 stdin、返回空。** 症状极具迷惑性：直接命令行调用 agent 有输出、经测试框架调用返回空列表（port_list 报「未发现设备」而设备明明在线）——先比对两条调用路径的命令差异（多半是少了 `--once` 这类参数），再怀疑链路或设备。配套：esptool hard_reset 后设备 USB 重新枚举有 1-3 秒窗口，「设备在线」类测试会在这个窗口假失败，device 类测试要带重试或先跑 ping 自检。
