---
name: c152-firmware-ops
version: 1.0.0
author: hermes-agent
license: MIT
metadata:
  hermes:
    tags: [c152, esp-idf, firmware, kanban, automation]
    related_skills: [m5stack-firmware]
description: Use when 编译 C152 固件或推进手表项目。修 ESP-IDF 环境、用 kanban 自运转。
---

# C152 手表固件与项目自运转

## When to Use

要编译/刷 C152 手表固件、ESP-IDF 的 export.sh 或 cmake 报错、或要用 kanban 把手表项目拆成自动流转任务时加载。也要在「C152 语音接不上 DSH/大肥鱼」「查 C152 语音延迟、路由、三模式是否接通」时加载——见下面的语音链路节。

## C152 当前语音链路：c152-bridge，不是小智（用户定死）

用户明确原话「不是小智，小智废掉了」。C152 现在接 DSH/大肥鱼的真机语音链路是 **`c152-bridge.service` + `c152-feiyu-gateway.service`**，不是 `xiaozhi-server.service`，也不是那个僵死的 3081 `dsh --profile c152-feiyu-lab` 进程。小智这条线整体废弃，不只是固件基线（基线节里「不喜欢小智」那条同样生效）。

- 排查「C152 接不上 DSH / 接不上大肥鱼」时，先只读确认这两个 bridge 服务的 active 状态和 journal，**绝不因为看到 xiaozhi 相关进程或服务就去 `systemctl start xiaozhi-server.service`**——这次误启动后已被用户当场纠正、又停回 inactive。
- Bridge 支持三模式：`feiyu`（走 `FeiyuGatewayChat`，失败回退 `DSHHeadlessChat`）、`hermes`（`OpenAIChat("HERMES")`）、`companion`（`OpenAIChat("HUNYUAN")`）；上下文按 `(device_id, model, mode)` 隔离。**源码支持 ≠ 生产接通**：必须查进程 environ 里到底注入了哪些 `*_BASE_URL` / `*_API_KEY` / `*_MODEL`，没注入的模式就是不可用，别凭配置声称已接通。
- 「链路通了一轮」≠「多轮稳定 / 三种大脑都可用 / 全双工已实现」。验收只认真机证据，没测过的模式标「未验收」。
- 完整只读诊断配方（按 turn_id 对事件、拆 asr→tts 延迟、读源码映射、查 key 注入、不产生付费调用），以及「补脱敏耗时日志」的打点与验证手法，见 `references/voice-pipeline-diagnosis.md`。
- 设备**故障**类只读协查（模式切换 / 麦克风 / 黑屏 / 断连 / 充电，按启动编号+会话编号+时间窗串联，三处日志源辨析、事件词汇表、脱敏表格）见 `references/device-fault-forensics.md`；需要先刷带打点固件再定性时的插桩通道、boot 分界与判据在同一文件第 7 节。
- 全双工 continuous 会话协议（一次 session.create、640B/20ms、mute/unmute、插话取消、TTS 不关 ASR）与「不改生产、不占 8765」的 staging 验证流程，见 `references/bridge-continuous-staging.md`。

## 产品需求锚点：平时当时钟，必要时当对讲机

用户对 C152 的最终产品定义（口述定稿，需求全文在 `09_Projects/C152-秒表对讲机/需求.md`）：

- 一期只做「聊通」：按住侧键说话 → 松手自动发送 → 赫尔墨斯回话。半双工，对讲机逻辑，说完自动发，不要多点一下的交互。
- **回话只走屏幕文字，不播语音**（用户原话「文字量太大，念不出来」）。466×466 圆屏一屏放不下长答，所以对讲通道的回话先压成 2~3 行短句再上屏，长了做翻页，别把整段 agent 回答直接塞进去。
- 时钟是常态界面，要好看；秒表按专业运动秒表做：开始/停止/归零、分段计次（可连记几十段）、百分之一秒、倒计时带震动、计完能翻回看每一段。
- 一期 WiFi 直接写进固件，不做配网界面；手机配网/扫码/热点自动跟随、独立快通道模型全归二期，用户明确「先不管 API key 的事」。
- 需求由用户口述、我整理成定稿再开工。问他用业务语言（「你平时计时计什么」「回话你听还是看」），不要把技术层二选一抛给他——他自己说过看不懂技术细节。

## 开工前先扒包、再扫社区（造轮子是这个项目的红线）

用户对「造轮子」的反感是反复强调过的硬边界。任何固件需求的第一个动作都不是写代码，是两步**只读**功课：

1. **把手上已有的包拆开看**：分区表（app 多大、剩余空间多少）、组件与版本（LVGL / esp-sr / 音频链路）、屏幕与触摸驱动、按键映射（按住说话走哪个 GPIO、松手是本地判停还是服务器判停）、屏显文字怎么排、一屏能放多少字。产出一张「它已经白送了什么 / 缺什么」对照表。
2. **扫一遍社区现成包**：`78/xiaozhi-esp32`、`xinnan-tech/xiaozhi-esp32-server`、Bruce、M5Burner CDN、`codex-micro-stopwatch`、LVGL 表盘与运动秒表项目。每个给仓库地址、许可证、最后提交时间、是否明确支持 466×466 AMOLED CO5300 / ESP32-S3R8 / 8MB PSRAM。

两条做完才允许讨论「改哪一处」。报告里必须能数出至少 3 个被比较的方案名与取舍理由——「优先用成熟方案」不是验收断言，「A 认这块屏、B 不认、选 A 因为 X」才是。

别人的研究产出可以直接用，别人的**固件产物**不能进基线：只有孤立源码、没有 bootloader/分区表/屏幕驱动的包一律作废重来，不在上面修补。

## 交互改不动就换基线固件，别无限改源码让用户陪测

用户对「改源码→重编→重刷→请他测」的循环已明确失去耐心（原话「我没时间天天陪你」「让你写的固件都不能跑」）。这是 approach 层面的硬要求，优先于继续调试：

- 自写固件的触摸/进 App/返回问题改了 1~2 轮仍未解决，立即停手，不再推测式改源码，更不要每改一点就请用户实测。
- 正确策略：先刷一个已知能用的原厂/成熟社区固件做基线，确认触摸、进 App、返回都正常，再在可用基线上逐项加功能。这也符合用户「不发明轮子、先能用再谈加功能」的偏好。
- 用户报「某个固件不可用」时先分辨来源：是基线改造，还是从零生成的。**从零生成的（任何模型按一句需求写出来的）一律作废，不修、不调、不请他陪测**，直接回基线。判据是工程里有没有 bootloader/分区表/屏幕驱动这些既有件，还是只有一份孤立源码。
- 「编译通过 + 启动零崩溃」不等于交互可用。连续两版实测仍不行就认定自研路线失败，换基线，不要再调阈值/换事件/加兜底。
- 刷基线优先用**从 0x0 起的完整镜像**（含 bootloader/分区表），能把自写 app 和旧分区表一起覆盖；只刷 app 区会留下新旧混搭。刷完在启动日志里找版本标识（如 `img: ... v5.5.4`）确认跑的是新镜像——只看到 `startup core=OK` / 触摸 ready 不能证明交互可用，仍需用户实测。
- 已知可用固件来源与 M5Burner CDN 直链的挖法见 `references/firmware-sources.md`。

## 真机看不到的问题：插桩刷一次、用户操作一次、读日志定性

用户报「显示不全 / 没震动 / 提示不全」这类肉眼手感问题，容器里看不到屏也摸不到震动。盲改功能只会重演「改→编→刷→请他测→还有问题」。正确做法是把一轮盲改换成一轮证据采集（这条优先于继续调功能，和「交互改不动就换基线」同源）：

1. **只加日志、不动功能逻辑**。在关键分支补 `DEVLOG` 打点，目标是能区分「代码没触发」和「代码触发了但真机没效果」。三类必备：入口被提前 return 处打点（如 `pulse_haptic` 因 `haptic_available=false` 跳过，否则永远看不到「没触发」）、用户动作打点（手势/按键/页面切换）、绘制结果打点（toast 的文字宽与实际框宽/x/right，判圆屏裁切）。高频入口要节流（距上次 >1000ms 才打），否则环形缓冲瞬间被冲掉。
2. **刷一次诊断固件**，只让用户在真机上操作一轮（切几次模型、按几次键、反复上滑），然后读服务器 `bridge-events.log`——`DEVLOG` 经 WSS 上报，不必守 USB 串口（通道与判据见 `references/device-fault-forensics.md` 第 7 节）。
3. **按打点结果定性后再定点修**：打点缺失＝代码路径没走到，改逻辑；打点在但底层返回失败＝驱动/硬件层，别再改 UI。这样一次刷机闭环，不陪测。

打点落 `ui_kit.cpp` 的 `namespace ui` 内函数时，`#include "../devlog.h"` 必须放文件顶部、namespace 之外：放 namespace 内会让 `devlog_printf` 声明落进 `ui::`，链接报 `undefined reference to ui::devlog_printf`；调用处写 `DEVLOG(...)` 即可，别改成 `::devlog_printf`（namespace 内无该全局声明会报未声明）。

## ESP-IDF 编译：export.sh 会失败，绕过它

本机 `source /opt/data/tools/esp-idf/export.sh` 在非交互 shell 里必然失败，别再反复试。两个根因：

1. `detect_python.sh` 抓到系统 python3.14，`activate.py` 去找 `idf5.5_py3.14_env`，实际只装了 `idf5.5_py3.13_env`。
2. `activate.py` 强制 gdb/openocd/rom-elfs 全装齐才放行，缺一个就整体失败——这些只是调试工具，跟编译无关。

正确做法：不 source，手动喂环境后直调 idf.py：

```
cd <GeekTool-IDF 目录>
export IDF_PATH=/opt/data/tools/esp-idf
export PATH=/opt/data/home/.espressif/python_env/idf5.5_py3.13_env/bin:/opt/data/home/.espressif/tools/xtensa-esp-elf/esp-14.2.0_20241119/xtensa-esp-elf/bin:/opt/data/home/.espressif/tools/riscv32-esp-elf/esp-14.2.0_20241119/riscv32-esp-elf/bin:$PATH
export IDF_PYTHON_ENV_PATH=/opt/data/home/.espressif/python_env/idf5.5_py3.13_env
python3 /opt/data/tools/esp-idf/tools/idf.py build
```

- kconfiglib 在 py3.13 venv 里，用 `python3 -c 'import kconfiglib'` 验证；系统 venv 里没有。
- 换过 cmake 版本导致 configure 失败时，删 `build/CMakeCache.txt` 和 `build/CMakeFiles/3.31.6` 再编。
- 产物 `build/GeekTool.bin` 约 6.87MB；`idf.py build` 输出里给出完整 esptool 刷机参数（dio/80m/16MB，偏移 0x0/0x8000/0xf000/0x20000/0xe20000）。
- 每次改源码后必须确认改动行还在源码里、bin 时间戳新、符号进了 elf——编过了不等于改动生效。
- **工具链没装齐时别 `idf_tools.py install` 全装**：全装会拉 gdb/openocd，openocd 校验要 libusb，缺库会把整个安装卡死。只装目标芯片需要的：`idf_tools.py install riscv32-esp-elf cmake ninja`（P4/RISC-V），S3/Xtensa 把 riscv 换成 `xtensa-esp-elf`。gdb/openocd 只调试用，编译不需要。

## 编译社区 Arduino sketch（arduino-cli）：工具链必须走 ghfast 镜像

编译 sindney/m5stack_toys 的 StopWatch Multiverse 这类 Arduino sketch 时用 `arduino-cli`（不是 ESP-IDF）。装 `m5stack:esp32` core 会踩工具链下载坑：

- **GitHub release CDN 直连/挂 7890 代理都只有 ~20KB/s**，一个 334MB 的 xtensa 工具链要下几小时，`arduino-cli core install` 直接 HEAD 超时失败。`api.github.com` 快不代表 release CDN 快，两者是不同的限速。
- **正解：用镜像前缀下载 GitHub release CDN**，首选 `https://gh-proxy.com/`（实测约 20MB/s，比 ghfast 快一个数量级），其次 `https://ghfast.top/`（~0.6MB/s）、`https://gh-proxy.org/`（~530KB/s）；直连 0B/s、7890 代理仅 ~12KB/s，都别干等。形如 `curl -L "https://gh-proxy.com/https://github.com/.../xxx.tar.gz" -o <staging文件>`。镜像速度会漂，重要下载前先各测 2 秒选最快的。**限时下载（curl --max-time）会把大包截成半成品**——装前必验完整：`.xz` 用 `xz -t`、`.tar.gz` 用 `tar tzf`，坏包删掉重下，别拿残缺包去装（idf_tools/arduino-cli 都不认，还白耗）。**这条对 PlatformIO 和 ESP-IDF idf_tools 的工具链下载同理适用**——凡是走 GitHub release CDN 的固件工具链，先镜像再手动装。
- core 3.3.10 的 staging 目录是 `/opt/data/home/.arduino15/staging/packages/`，文件名必须与 index 里的 `archiveFileName` **完全一致**（含版本串），arduino-cli 才会认。把下好的完整包放进去，它校验 checksum 通过后跳过下载。残缺包（几十 KB）要删掉重下，否则 arduino-cli 不认。
- 3.3.10 全依赖约 1.4GB：xtensa 工具链 334MB + gdb 36MB + **riscv 工具链 598MB（C152 是 Xtensa，用不到但 core install 无条件要下）** + esptool 82MB + 各芯片 libs。用 `python3` 解析 `package_m5stack_index.json` 的 `platforms[version=3.3.10].toolsDependencies` 拿全量 URL 和 size，逐一下到 staging。
- Multiverse 的 FQBN 在 `scripts/flash.sh`：`m5stack:esp32:m5stack_stopwatch:...,PSRAM=opi,...`，编译时**必须**加 `--build-property "build.partitions=default_16MB"`（分区表以仓库 partitions.csv 为准，app0 在 0x10000）。PSRAM=opi 不能丢，否则 CO5300 屏黑屏。
- 这些库版本正好对上 C152 要求：M5Unified 0.3.0 / M5GFX 0.3.0 / M5IOE1 1.0.9（先 `arduino-cli lib install` 装好）。

## PlatformIO 工程（Codex greenfield 这类）编译：工具链手动装，别干等 0%

Codex 交付的 `C152/greenfield` 是 PlatformIO 工程（`platformio.ini` + `src/main.cpp`，`platform=espressif32@6.12.0`、`framework=arduino`），ESP-IDF 和 arduino-cli 两套命令都不适用。先认清工程类型再选编译路线，别把 PlatformIO 硬套进另一套。

- PIO core：`/opt/data/home/.platformio/penv/bin/pio`；编译前 `export PLATFORMIO_CORE_DIR=/opt/data/home/.platformio`，再 `pio run -e m5stack-stopwatch`。
- 平台 6.12.0 已在缓存，但工具链（`toolchain-xtensa-esp32s3`、`toolchain-riscv32-esp`）下载走 GitHub release CDN，直连和挂 7890 都 0% 卡死——按上节 ghfast 手法镜像下载。真实 URL 从 `~/.platformio/.cache/http/` 里 grep 工具链名拿到，别猜。
- **先看 `platformio.ini` 的 platform 版本再决定编译路线，默认服务器**：6.12.0 用容器工具链（见上镜像手法）；**8.0.0 要 toolchain 14.2.0、容器缓存只有 8.4.0，先按上节镜像手法在服务器手动装 14.2.0 再编**，别默认去用户 Mac 上编——用户已明确电脑零负载、只作显示确认（见 USER 偏好）。只有用户当场明确允许时才用 Mac（Mac 已装 14.2.0 全套，约 1–2 分钟出固件），命令：`ssh mac 'cd <工程>; export PLATFORMIO_CORE_DIR=/Users/xuanbo/.platformio; /Users/xuanbo/Library/Python/3.9/bin/pio run -e m5stack-stopwatch'`。
- **Mac 上同名 greenfield 工程可能是落后快照**（源码缺新文件、DEVLOG 计数为 0），别直接覆盖它、也别拿它当用户要的那版。把服务器上的最新源码 scp 到 Mac 一个**新临时目录**再编，刷机也指向这新目录的产物。判新旧看 `src/main.cpp` 字节数与 `DEVLOG` 命中数，别信目录名。
- `riscv32-esp` 在 platform.json 里标 `optional`，但 PIO 仍无条件要下，C152 用不到也得装。
- **判工具链包完整用 `tar tzf <包>`，不要自设大小阈值**——整包可能只有几十 MB，按大小猜会把完整包误判失败丢掉（踩过：67MB 完整包被 100MB 阈值扔了，白下几分钟）。
- 别同时开 PIO 和 arduino-cli 两条编译线抢带宽；杀进程用显式 PID，别 `pkill -f '<工具名>'`——命令行自身含该字符串会把自己也匹配杀掉（退出 143）。
- 手动装包必须写对 `.piopm` 清单：`spec` 键必填、`spec.owner` 必须与 platform.json 一致（工具链是 `espressif`、framework 是 `platformio`）。framework 官方 CDN 被拒时可从上上游源码手装注册，但要在交付里标注可复现性偏差。完整配方、git 镜像与 esptoolpy 坑见 `references/platformio-build.md`。

## 动画帧刷进去黑屏但串口正常：JPEG 被存成 progressive
M5GFX/TJpgDec 解码器只支持 baseline JPEG，不支持 progressive（渐进式）。用 PIL 存帧图时若带 `progressive=True`，帧会解码失败→屏幕纯黑，但程序照跑、串口照打帧号、刷机段全 OK，极易误判成硬件坏或刷机失败。判断法：读 JPEG 字节找 SOF marker，`0xFFC0`=baseline(可用)、`0xFFC2`=progressive(会黑)。存帧必须是 `img.save(..., quality=91, optimize=True)`，**禁用 progressive**。C152 动画固定 baseline。

## greenfield 绿地固件刷完黑屏但程序在跑：AMOLED 没 wakeup

Codex greenfield（PR #2）编译出的固件刷进去后，绿灯常亮、触摸/按键全响应、串口能抓到 `detected board=30 name=M5StopWatch` 和 `touch probe ready`，**但屏幕全黑**——这是那份"尚未真机验证"代码的坑，不是刷机失败、不是硬件坏。原因是 M5.begin() 后 AMOLED 没显式唤醒+设亮度（默认亮度 127 仍不点亮）。修法在 `src/main.cpp` 的 setup()，M5.begin() 之后加：

```cpp
M5.Display.wakeup();
M5.Display.setBrightness(255);
```

然后重编、只重刷 app 区即可（bootloader/分区表不用动）。刷前身份核验照旧用 `--before default_reset`（跑着 app 时 no_reset 读 MAC 为空会误判）。

判定顺序：绿灯常亮+触摸有反应=程序在跑，先查屏幕唤醒，别急着重刷整片或怀疑排线。抓日志确认程序在跑要用 RTS 复位主动抓（见下方"抓交互日志的坑"），被动抓 0 字节不代表没跑。I2C `ack wait` 在屏幕初始化阶段是 Verbose 级探测警告，不影响触摸和主流程，别当成致命错误。

## 让角色在 C152 上动起来：图片切帧做待机动画

用户给多姿势参考图要「她在表上动起来」时，走「切帧 → 编成 PROGMEM 数组 → drawJpg 循环 → 只刷 app → 串口验收」流程。完整配方见 `references/idle-animation-from-image.md`。硬点：真图按入站目录找、别信消息里给的路径；网格先用 vision 确认再等分切；动画叠在 greenfield 的 wakeup+setBrightness 底座上，别另起炉灶；每帧先清屏再画、屏幕不写任何调试文字。

**C152 屏是 468×468 圆形可视区（驱动有 6px x 偏移），不是 466 方形。** 图片帧要做成 468×468 正方形、角色缩到约 88% 并居中、四周留安全边，否则圆屏一裁就缺角。背景用四角采样的纯深蓝色，**别用「放大模糊整格当背景」**——模糊背景会和前景人物叠出一圈不自然光晕（用户一眼看出「人物周围一圈那个」）。画帧必须用完整参数 + `datum_t::middle_center` + `scale_x=1.0f` 明确居中 1:1；5 参数 `drawJpg(data,len,0,0,w,h)` 的 datum 默认是 `top_left`，只从左上角贴着画、根本不居中——用户报「图不居中、右下角不全」先查这个，别当成切帧的错。详见 reference 第 1/3 节。

**表盘只给用户看，不给你调试。** 任何状态/诊断文字（BUTTON/GESTURE/TOUCH/帧号/提示语）一律走串口，绝不 `drawCenterString`/`drawString` 画到屏幕——触摸误触发会把文字层叠在画面上，真机就是"图+底部文字条"。用户报"画面位置有问题"时，先查自己代码里所有往屏幕写文字的调用，别拿"你碰到屏幕了"去解释——把自写代码造成的现象赖到用户操作上是错误诊断，用户会直接纠正。

## 串口活着 ≠ 屏幕在显示；用户不回应就退到已认可固件

C152 动画/显示类改动验收时，串口帧日志在滚、flash verify 通过、hash 一致，都只能证明程序在跑、写入正确，**不能证明屏幕亮、画面正确**。显示是否正常只有用户肉眼看真机才知道，容器里没有任何手段替他确认——别把"串口在跑、帧在跳"当成动画已验收。

- 换大帧数/大固件后黑屏，先把证据链拆两类：程序活着（`[loop]`/`[anim]` 在滚、无 crash）与显示正常（用户实拍）。前者齐全后者缺，只能停在"疑似显示问题"，不能宣布修好、也不能断言根因（数据量/帧间隔/解码时序都没坐实就别写成结论）。
- 定位显示问题做对照实验要**固定所有代码、只改一个变量**：把 draw 代码和帧间隔逐字照抄已验证能亮的版本，只换帧数据。分组逻辑+帧间隔+数据量同时变就无从归因。
- 需要用户肉眼确认、但他连续不回应（clarify 超时两轮以上）时，别反复追问同一件事、也别继续凭猜测来回重刷：把设备**恢复到上一个他已明确认可、确认能显示的固件**（known-good bin），只留一个需要他确认的问题交回去。设备停在"状态不明的实验版"比停在已知可用版本更糟。
- 这与"交互改不动就换基线"是同一原则：证据不足以证明可用时退回已验证可用状态，把不确定的部分明说，不让用户陪着逐版试。

## 赛博鱼缸主屏替换 SDF 脸：编译坑与双通道日志闭环

用 `aquarium::draw()` 替换 `face::update()`、编译开关 `-DC152_AQUARIUM` 时，本轮实测踩过这些编译坑（一次记全，别再逐个撞）：

- `state` 是 `std::atomic<UiState>`，`(int)state` 直接报 `invalid cast from type std::atomic to int`。所有处一律 `(int)state.load()`。`page` 是普通枚举，可直接 `(int)page`。
- 渲染块里新声明的 `aquarium::Overlay ov` 会和同函数已有的 `ui::VoiceOverlay& ov` 撞名报 `conflicting declaration`。取不同名（如 `aov`）。
- `aquarium.cpp` 放在 `src/aquarium/` 时，`devlog.h` 在 `src/`，include 写 `../devlog.h`（不是 `../../`）。`ui/ui_kit.h` 里的 `kBrains`/`kBrainCount`/`kNoBrain`/`Brain` 都在 `namespace ui`，引用要加 `ui::` 前缀；字体 `vlw_cjk_title_mid` 在 `ui/fonts/vlw_cjk_title_mid.h`，aquarium.cpp 要自己 include（ui_kit.cpp 里那份是 static 链接，拿不到）。
- 鱼缸模式下 `draw_voice_character()` 开头只检查 `canvas_ok`，不能再检查 `face_ready`（后者含 `face::begin()`，内部缓冲失败会挡住鱼缸）。`#if/#else/#endif` 配对改完必须 grep 复核一遍。
- 鱼素材转 RGB565：黑背景像素写成 `0x0000`，运行时 `pushImage(x,y,w,h,px,(uint16_t)0x0000)` 透明跳过。镜像数组在 init 时预生成放 PSRAM，运行时只贴图不逐像素算。
- **深色/黑色主体素材（潜水员黑色装备、暗色鱼）用通用亮度阈值抠背景会挖空躯干**：通用转换器按亮度阈值（如 `sum<92`）判背景，阈值会顺着主体自身的暗部钻进去；加上固件把 `0x0000` 当透明键，真黑装备在屏上直接消失，只剩残缺骨架。判据：原图完整但 RGB565 还原图残缺＝转换挖空，别去怪原图、也别先怀疑硬件。修法：这类主体单独写转换器——阈值只认纯黑（`sum<36`）且只挖连通到画面边缘的背景（四边 flood fill），主体内部即使纯黑也改写成 `0x0001`（极暗但非透明键）保住黑色装备。转换后用 vision 看还原图确认躯干实心、装备连成一体再刷机。亮色重画原图若不彻底（仍有黑色部件）不能替代这一步。

**真机报「鱼花屏 / 倒着漂 / 死机黑屏」逐项定性（别再重演）**：

- **花屏＝字节序，不是素材坏**：M5GFX 的 `pushImage(data,(uint16_t)transparent)` 在 `_swapBytes=false`（默认）时走 `create_pc_tr(...,swap=false)` → 把源当 `swap565_t` 解释。素材是标准 RGB565（`((r&0xF8)<<8)|((g&0xFC)<<3)|(b>>3)`），被当 swap565 读就红黄颠倒、整片乱色。UI 元素用 `drawPixel` 走另一条转换路径所以正常，只有 pushImage 的鱼花——用户说「别的都正常就鱼花」第一嫌疑就是这个。修法：贴图前后临时 `c.setSwapBytes(true)` / `c.setSwapBytes(false)`，让源按标准 rgb565 转换；透明色 `0x0000` 两种格式都是全 0，不受影响。别去改素材字节序（字节交换≠swap565，会把 R/B 互换，踩过又撤销）。
- **花屏第二种根因＝运行时缩放**：`pushImage(x,y,dw,dh,px,trans)` 的 `dw/dh` 必须是**源数组**宽高，不是目标尺寸。想把素材动态缩放就传缩放后的 `dw/dh`，M5GFX 会按这个宽度去解释源数组行距→读错位整片乱色（`AQUA_SAMPLE got=39c7 want=2966` 这种对不上）。正解是缩放只在素材生成阶段做（按体型分级导出不同宽度），运行时固定用 `pushImage(x,y,s.w,s.h,px,trans)` 1:1 贴图；边界裁剪也用 `s.w/2` 不用 `(s.w*scale)/2`。真要运行时缩放只能上 `pushImageRotateZoom(...)`，但那是仿射变换、开销待测，别在收尾阶段临时换。判据：画面坏且 `AQUA_SAMPLE got≠want` 又排除字节序时，先 grep 有没有传缩放尺寸的 pushImage。
- **倒着漂＝素材朝向和 flip/vx 没对齐**：先用 vision 确认素材鱼头朝哪边（本批 5 种全朝左）。`flip=0` 用原图、`flip=1` 用镜像，vx 符号必须和头朝向一致：头朝左→`flip=0` 配 `vx<0`，镜像头朝右→`flip=1` 配 `vx>0`，即 `f.vx=(f.flip?1:-1)*spd`。反弹处 `vx=-vx; flip=!flip` 同步翻转保持自洽。判方向只读 `AQUA_FISH` 的 vx/flip 即可，不用看画面。
- **「死机黑屏」多半是刷机重启那一下**：日志侧证伪法——`C152_BOOT` 次数对刷机次数、grep `Guru Meditation|panic|WDT|LoadProhibited|stack overflow|rst:0x`，无崩溃且连续运行 heap 稳定就是显示层观感，不是固件崩。uptime 掉回小值是刷机复位，别误判自重启。
- **自验通道（用户要求「不用上手操作就知道运行怎么样」的落地）**：在 `draw()` 里画完鱼后 `c.readPixel(cx,cy)` 读回第 0 条鱼中心像素，与素材源同址像素比对，`logStatus` 每 10s 打 `AQUA_SAMPLE got/want`。两值相等＝颜色正确、花屏修复；不等＝字节序/贴图还有问题。这样刷机后读日志就能定性颜色，不靠用户看屏。
- **刷机脚本**：`flash_diag.sh` 是 bash，必须 `bash flash_diag.sh`，用 `python3 flash_diag.sh` 会 `SyntaxError: invalid syntax`（踩过一次，白等）。刷前 unload launchd 串口采集、刷完 load 恢复，否则 flash_id 被占。
- **「鱼不会动/颤颤巍巍飘」＝静态图平移，不是 bug 是没动画**：整张精灵 pushImage 平移 + 正弦上下抖，看着就是僵着飘。真·摆尾做法：init 时为每种鱼预渲染 `SWIM_FRAMES=8` 帧到 PSRAM，沿体轴行波 `dy=amp*a²*sin(ph-k*a)`（a=头到尾归一化 0→1，尾端 amp≈9px、头端 0），左右方向各存一套；运行时按 `phase*(N/2π)%N` 换帧指针，贴图开销不变。同时把速度从 16~46 提到 30~72、摆尾周期压到约 1.1~1.8s，才像活鱼。别用逐像素 drawPixel 做摆尾，太慢；预渲染帧是唯一低开销解。日志验：`AQUA_INIT swim_frames=8` + `AQUA_FISH vx` 幅度 + `AQUA_SAMPLE got=want`（切帧不能引入花屏）。

**双通道日志闭环（用户明确要求「不用上手操作就知道机器运行怎么样」）**：

- 固化一条 10 秒 `HEARTBEAT`（uptime/page/state/bridge/mic/spk/bat/chg/vol/brain/fps/render_us/free_int/free_psram/aqu），加 `AQUA_STAT`（鱼数/远近/state）+ `AQUA_FISH`（每条鱼坐标/速度/朝向）+ 页面状态切换 `PAGE_CHANGE`/`STATE_CHANGE`。这些都是 DEVLOG，天然走串口 + WSS 双通道。
- **云端**：服务端 `/var/lib/c152-bridge/logs/bridge-events.log`，从容器 `ssh -i <SSH私钥路径> root@<服务器IP> tail` 读。
- **串口**：设备 USB 插在 Mac 上，必须在 Mac 起常驻采集，否则串口那路没人收。用 pyserial 写 `serial_capture.py`（`/usr/bin/python3` 自带 pyserial），带 5MB 轮转保留 3 份；挂 launchd `com.c152.serial-capture.plist`（`~/Library/LaunchAgents/`，RunAtLoad+KeepAlive），开机自启+崩溃自拉起。**注意 launchd 进程和手动 nohup 进程会抢同一串口，只留一个**。
- 一键体检脚本容器侧 `c152_logcheck.sh` 聚合两路日志 + 采集健康。工作样板在 `/opt/data/cache/scratch/c152_work/`。
- 鱼缸是整屏动效，无法用旧版 face 的脏矩形（push 只要 7ms），只能整屏推（约 32ms），fps≈9。这是画质换帧率的取舍，别为省几 ms 引入残影；要提速就降推屏分辨率或减鱼数，但会掉画质。

**「海洋馆」升级：体型/纵深/行为分化（2026-12-07 v3 最终版教训）**：用户嫌「鱼堆一块、每条都一样、背景不像海」时，按这套改，别再堆鱼数：
- **体型差靠素材生成阶段定宽，运行时绝不缩放**：鲸 400px vs 斗鱼 55px 约 7 倍差距。1:1 `pushImage(x,y,s.w,s.h,px,trans)`，边界裁剪用 `s.w/2`。运行时缩放会踩前面说的花屏坑。
- **实景背景**：代码画的水草/光柱换成整屏 JPG→480×480 RGB565 头文件（约 450KB 放 flash）做 `sea_bg.h`。逐点 `setSwapBytes` 慢，可在生成头文件时把每像素高低字节预交换成 swap565，`pushImage` 默认解释即可——但实测整屏 23 万像素贴图本身就是约 35ms 瓶颈，预交换只省约 2ms，fps 锁 9 时 render 约 57ms 仍不掉帧，可接受，别为省这点反复折腾。
- **行为分化才是「每条鱼不一样」的关键**：按真实推进方式分类，每类独立时钟时钟 t、别共用摆尾 phase：cruise(鲸/鲨/金枪鱼直线巡游微起伏)/glide(蝠鲼/龙鱼大幅正弦起伏)/paddle(海龟/潜水员慢速小起伏)/dart(海豚/斗鱼高频变向乱窜)/jet(乌贼 dirMul 2.6 冲刺/0.18 滑行交替)/pulse(水母几乎不横移、大振幅上下浮沉)。`AQUA_FISH` 日志带 `bh` 字段便于只读核验。
- **防堆叠**：同屏 11 条足够，用显式 `kInitX[11]`/`kInitY[11]` 站位表把巨物上下错开、大鱼中层、小鱼沉底，中间留白。破万点：本地先用 Python 把 RGB565 头文件还原成 PNG 布局模拟，vision 核验散开/体型/背景后再编译刷机，省真机往返。
- **固定同屏+边界反弹再怎么调仍是「假」：要真实感必须上分幕调度+进出场+steering（v4 教训）**。同屏固定名单必然让不同体型同框、让鱼永远杵在镜头前、让每条鱼沿同一套边界反弹轨迹死循环——这是架构问题，调站位/加行为标签救不了，得换成下面这套：
  - **分幕轮播做体型带隔离**：按体型分幕（巨物幕=鲸/虎鲸/抹香鲸/大白鲨，大型幕=蝠鲼/海龟/海豚/潜水员/金枪鱼，小型幕=龙鱼/斗鱼/锦鲤/乌贼/水母），一次只演一幕，上一幕鱼全部离场后下一幕才进场——从根上杜绝不同体型同框。GitHub 上成熟的鱼群/boids 模拟（Craig Reynolds steering behaviors、keijiro/Boids、EvolutionAquerium）核心就是 seek/waypoint + 转向力限制 + spawn/despawn，借鉴思路而非整库移植（低资源 ESP32 塞不下）。
  - **生命周期 ENTER→ACTIVE→LEAVE→WAIT**：每条鱼从场外游入、游出、冷却后再被调度，坐标越过边界就切 LEAVE，别在边界硬反弹让它永远在场。日志要能验幕切换、进场/离场、模式切换计数、坐标速度，否则刷机后无从只读核验。
  - **Reynolds steering + 行为状态机替代正弦反弹**：seek 转向力朝 waypoint，按物种掩码随机交替巡游/上浮/下潜/转向/窜动/悬停六种模式、各带冷却时间，避免同一种模式一直循环；运动方向覆盖上下左右高低。

## 真机验证：先看隧道，别假设通

隧道随 Mac 睡眠会断。判据：`ssh -F <本机凭据文件>/config mac 'echo MAC_OK'`，或用 `watch_verify_kit` 的 probe/list 脚本。USB VID/PID `303a:1001`（Espressif）才是 C152，串口如 `/dev/cu.usbmodem14201`。

核验过的脚本包在 `/opt/data/workspace/03_Research/设备/watch_verify_kit/`（probe/list/flash/README），参数与 flash_args 一致。刷机是破坏性操作，必须用户拍板，别自作主张。

## 刷前先验设备身份，别认端口认 MAC

同一个端口 `/dev/cu.usbmodem14201` 上插的可能是 C152 也可能是 ADV，不能凭端口判断。刷前先读一次身份：`/Users/xuanbo/Library/Python/3.9/bin/esptool.py --chip esp32s3 --port /dev/cu.usbmodem14201 flash_id`（Mac 上的 esptool 在 `~/Library/Python/3.9/bin/`，v4.7.0；参数名是 `--before no_reset` / `no_reset_no_sync`，**下划线，不是 `no-reset`**，写错会报 invalid choice）。

- C152：MAC `cc:68:c7:8b:ec:74`，Detected flash size **16MB**。
- ADV：MAC `b8:1f:3f:70:c4:68`，**8MB**。

身份对不上就停，别硬刷——刷错设备真毁。端口名随重插变化，C152 重插后可能枚举成 `/dev/cu.usbmodemCC68C78BEC742`（名字里就带 MAC `CC68C78BEC74`），先 `ls /dev/cu.usb*` 找当前端口，别认死 `14201`；刚插拔瞬间报 `port is busy or doesn't exist` 是暂时的，重列端口再读。
- **芯片正在跑 app（非 bootloader）时 `--before no_reset flash_id` 会返回空 MAC，不是报错**：刷完复位后立刻复读身份，grep 出 `MAC: ` 为空，脚本里 `echo "$MAC" | grep -q <真MAC>` 会误判「身份不符」直接停。复读身份一律用 `--before default_reset`（实测能稳定读出 cc:68:c7:8b:ec:74 / 16MB），别用 no_reset。

连接报 `Failed to connect: No serial data received` 时先用 `--before default_reset`，但新插上、处于关机/休眠的 C152 四种复位参数（default/no_reset/usb_reset/no_reset_no_sync）都可能全失败——这时不是刷机障碍，是手表没开机：让用户**短按一次实体电源键**开机，端口重新枚举后再读身份。开机后绿灯闪、屏幕不亮是固件没跑/卡 download 的正常态，不影响刷机。分清两种状态：连不上（`No serial data received`）靠电源键开机；连得上但卡 download（`can not exit the download mode over USB`）先按上一节 `ESPTOOL_TESTING=1` 软件复位，电源键只是兜底。

## 备份读整片必 corrupt，别再耗——回滚靠官方整包

C152 的 USB Serial/JTAG 链路长距离读 flash 会 CRC 失败，这是硬伤，实测三种打法全败，不要再逐个试、更别挂后台耗几小时：

- `read_flash 0x0 0x1000000` 整片读 ~200KB 处报 `Corrupt data, expected 0x1000 bytes but received 0xfcf`。
- 降速 `--baud 115200` + 512KB 分段、每段重试 3 次：段 0 三次全失败（`expected 0x1000 but received 0xec3`）。
- `--no-stub` 115200 读前 4MB：到 50%（0x200000）报 `Failed to read flash block (result was 01090000: CRC or checksum was invalid)`。

结论：**拿不到有效整片 bin**，别声称已经备份。回滚底用官方小智 v2.6.0 合并镜像 `/opt/data/firmware/xiaozhi-stopwatch-v2.6.0/merged-binary.bin`（11,374,509 B，sha256 前缀 `eeef93…`，已校验），M5Burner 或 esptool 整片写回。刷机前若要留一手，最多花一次限时尝试（≤150s），失败就按官方镜像回滚处理，直接往下走。

刷机同理：**别写 16MB 整片 merged.bin**（写了就得读回校验，必踩 CRC）。改用分区写入，只写有效数据（bootloader+分区表+boot_app0+app 约 760KB），esptool 自带 `Hash of data verified` 校验，够用。这个打法已实测成功刷入 StopWatch Multiverse。

## 刷机断链：小分段 + 每段重试，别整包硬写

C152 走 USB-Serial-JTAG，整包或 512KB 大段写到 70~76% 必断（`The chip stopped responding` / `StopIteration`）。已实测的打法：

- GeekTool.bin 用 `split -b 131072 -d` 切 128KB 段，从 `0x20000` 起按 `0x20000 + i*131072` 逐段 `write_flash`，每段独立起连接、断链自动重连重试 3 次；进度写文件可续刷。小分区（bootloader 0x0 / partition 0x8000 / ota 0xf000）一次写完通常稳。512KB 段会在 76% 断，别用。
- **Arduino/PlatformIO 工程的 app 偏移是 `0x10000`，不是 ESP-IDF GeekTool 的 `0x20000`**：greenfield 固件按 bootloader 0x0 / partitions 0x8000 / boot_app0 0xe000 / app 从 0x10000 起分段写（`0x10000 + i*131072`）。刷前以工程分区表为准，别套 ESP-IDF 的偏移。8 个分区/段全部出现 `Hash of data verified` 才算写入成功。
- storage 在 `0xe20000`（1.9MB），单独刷、失败单独重试即可；它失败跟 app 无关，别跟着整包重来。
- 刷完必须读回校验：`read_flash 0x20000 <len>` 与 GeekTool.bin 逐字节比；app 头应 `e9 07 02 ...`。**"写成功/verify OK" 只证明 ROM 写入，不代表固件能跑**——曾出现 app 区被擦掉没写回、表卡 DOWNLOAD 模式的假"砖"，硬件从未坏。
- 抓日志脚本 open 前设 `s.dtr=None; s.rts=None`（不驱动引脚，避免 DTR 脉冲把芯片按回 download），文件用 `with open(out,'w') as f: f.write(text)` 写完正常退出。**别用裸 `open().write()` + `os._exit()`**：`os._exit()` 跳过所有缓冲区 flush，会把刚写的日志文件和 stdout 都截成 0 字节（踩过：CAPTURED 那行和文件内容全丢）。若打印计数用 `print(..., flush=True)`。
- 工具在 Mac `/tmp/c152flash/`（bin/分段脚本/进度），容器经 `ssh -F <本机凭据文件>/config mac` 驱动。
- **自写分段刷 app 脚本别用 `set -e`，且「Hash of data verified」必须按段级临时文件判、别 grep 整个日志**：`set -e` 会让身份核验那步 `flash_id | grep MAC:` 没匹配就整脚本退出（报 perl locale warning 后静默死）；grep 整个日志则第一段成功后后面全被误判成功。正确写法：每段把 esptool 输出重定向到段临时 `seg.out`，只 grep 它判成功，3 次重试。
- **分区表刷坏会变砖，唯一的稳修是 platformio 官方全套 upload**：只分段写 app 却中途被干扰，会把 app 分区头写坏，启动报 `invalid segment length 0xb9cd04f1` / `OTA app partition slot 0 is not bootable` / `No bootable app partitions` + bootloop。这时别再分段补，直接 `cd <工程>; pio run -e <env> -t upload --upload-port <port>` 全套刷（bootloader+分区表+app），`PIO_UPLOAD_EXIT=0` + `Hash of data verified` 才算恢复。
- **launchd 采集服务的 KeepAlive 是刷机反复失败的隐形真凶**：`launchctl stop com.c152.serial-capture` 会因 KeepAlive=true 立刻被拉起重新抢串口，导致 esptool 报 `Serial data stream stopped` / `Packet content transfer stopped (received 0 bytes)` / `device disconnected or multiple access on port?`，刷机看似在跑其实全失败。刷机前必须 `launchctl unload <plist>` + `pkill -9 -f serial_capture.py` 彻底停，确认 `ps aux|grep serial_capture.py|wc -l`=0 再刷；全部完成并验证启动后才 `launchctl load <plist>` 恢复。全套脚本样板 `/opt/data/cache/scratch/c152_work/flash_full.sh`。

## 刷完/操作后卡在 DOWNLOAD 模式：先试 ESPTOOL_TESTING 强制复位，别急着叫用户按键

卡 download 时读寄存器判类型（`/usr/bin/python3` 里 `from esptool.targets.esp32s3 import ESP32S3ROM`；`esp=ESP32S3ROM(port,baud=115200)`；`esp.connect(mode='usb_reset')`；再 `esp.read_reg(esp.GPIO_STRAP_REG)` 与 `esp.read_reg(esp.RTC_CNTL_OPTION1_REG)`，读前 `os.environ['ESPTOOL_TESTING']='1'`）：

- `force_dl=0` 但 `SPI_BOOT_OK=False`（如 `GPIO_STRAP_REG=0x23`）＝ GPIO0 strapping 拉低进的 download。esptool 正常会在 `_check_if_can_reset()` 报 `can not exit the download mode over USB` 并 SystemExit，所以刷机的 `--after hard_reset` 落不回 app。
- **软件解（2026-11-29 实测成功）：设环境变量 `ESPTOOL_TESTING=1` 再跑 esptool，跳过 strapping 检查、强制 hard_reset**。命令：`ESPTOOL_TESTING=1 esptool.py --chip esp32s3 --port <port> --baud 115200 --after hard_reset chip_id`，出现 `boot:0x2b (SPI_FAST_FLASH_BOOT)` 即成功退出 download，无需物理断电/电源键。
- 复位后立刻抓日志（脚本 `s=serial.Serial(); s.port=...; s.baudrate=115200; s.dtr=None; s.rts=None; s.open()`，不驱动引脚），能看到正常启动与应用日志。
- 兜底才是让用户**短按一次实体电源键**做 power-on reset（长按会关机），重新枚举后再抓，应见 `boot:0xb/0x2b (SPI_FAST_FLASH_BOOT)` + `startup core=OK err=ESP_OK`。容器够不着电源键时才走这步。

## ADV 键盘全失灵（仅 G0 有反应）：多半是外接帽拉死内部 I2C 总线

M5Stack Cardputer ADV 开机停在 Bruce 菜单、`;`/`.`/`,`/`/`/Enter 导航键全失效、只有 G0 硬件键有反应。先确保正常 boot（非 download，见上节）再抓启动日志：

- 故障态：`Found 0 I2C devices (SDA=8/SCL=9)` → `TCA8418 键盘初始化失败` → 降级成"标准 Cardputer" GPIO 矩阵键盘（ADV 根本不是这硬件，所以除 G0 外全废）。
- 引脚 SDA=8/SCL=9、TCA8418 地址 0x34 是官方正确配置，别往"固件引脚配错"方向查。
- 音频 codec(0x18)、键盘(0x34)、IMU(0x69) 同挂内部 I2C。全部扫不到＝整条内部 I2C 总线被拉死，典型原因是外接 NFC/SubGHz/红外帽短路或接触不良。
- **处理：让用户拆除可疑外接帽再复测**。恢复态应见 `Found 3 I2C devices (0x18/0x34/0x69)` + `Attempting to initialize TCA8418 at 0x34` 后无 Failed + 一路到 `stage=first-mainMenu`。2026-11-29 拆红外帽后实测键盘恢复正常。
- 抓日志必须 `s.dtr=None; s.rts=None`；pyserial 默认拉 DTR/RTS 会把 ESP32-S3 拽进 download，导致日志 0 字节——这是反复"抓不到日志"的根因，别再改复位时序瞎试。

## 触摸解锁需求锚点：单击 PRESSED，不是上滑 GESTURE

用户对 C152 的明确要求是「碰屏幕就能用/碰屏幕进功能页」（原话「触摸屏有反应，但是只是触摸屏有反应，然后进不去菜单」）。实现在 `main/lock.c`：给 `watchface_root()` 加 `LV_OBJ_FLAG_CLICKABLE`，挂 `LV_EVENT_PRESSED` → `lock_set(false)`；上滑 `LV_EVENT_GESTURE`+`LV_DIR_TOP` 和 BOOT 短按只作保留。别只做手势解锁——`launcher.c` 里 `lv_indev_set_gesture_min_distance(id, 64)`，单击位移不够阈值、GESTURE 不触发，会白刷一轮。这条是用户实测打脸后确认的，别再用「上滑解锁」交付。

## 菜单可见但点不进 App / 出不来：别陷在 LVGL 源码推测里

症状：能进菜单、能左右滑，但点图标进不去 App、`g_back` 退不回主屏，卡死在菜单。

- 这条源码路线已经把 `launcher.c` 的点击判定改了个遍（位移门槛 22→16、手势门槛 64→24、RELEASED 自读坐标改 `LV_EVENT_CLICKED`、`g_back` 改 PRESSED + 加大点击区、加 EVT 日志、加上滑进 app 兜底），重编重刷多版，始终没达到可用交互。**不要再沿这条推测路线继续改**——按「交互改不动就换基线固件」处理。
- 本项目 LVGL 是 **10.0.0**（`include/lvgl/lv_version.h`）。手势与点击互斥：`gesture_sent=1` 后点击被掐断；GESTURE 需同时过 `gesture_min_distance`(默认50) 和 `gesture_min_velocity`(默认3)，`scroll_limit` 默认 10。源码层调这些门槛容易顾此失彼。
- 架构疑点（未坐实）：表盘 `watchface_root()` 在 `lv_layer_top()` 全屏 466×466，我曾给它加 `LV_OBJ_FLAG_CLICKABLE` 做碰屏解锁；layer_top 上全屏可点击对象会挡住下面 launcher_screen 里图标的命中测试。真要继续源码路线，先查这个命中遮挡。
- 别过早宣布修好：编译 OK + 启动零崩溃只证明固件在跑，不等于交互可用。

## 抓交互日志的坑：完整数据在文件里，且开串口会复位

- `capture_compliant.py` 的 stdout 只是分类摘要；**全部日志行写在 `~/soround_flash/bootlog_compliant.txt`**。只 grep stdout 重定向的文件会误判「没有事件」——我踩过，白让用户操作一轮。
- 抓用户交互事件时，`dtr/rts=False` 仍可能把芯片复位（日志出现 `rst:0x15 (USB_UART_CHIP_RESET)`），抓到的是重启启动日志而非交互。要用 `dtr=None, rts=None`（不驱动引脚），open 后先 `sleep(2)` 再 `reset_input_buffer()`，这样表不被重启、能正常操作。
- **要抓开机启动日志（板型识别、stack trace、应用 ready 行）时反过来：主动拉 RTS 复位再抓。** 空闲时程序只 setup 打一行、loop 不输出，被动抓 15 秒也是 0 字节，别误判「固件没跑」。做法：`s.dtr=False; s.rts=True; sleep(0.15); s.rts=False` 触发 EN 复位，`sleep(0.3)` 后 `reset_input_buffer()` 再读。实测一次抓到 2200+ 字节，里面有 `detected board=30 name=M5StopWatch`、`power wait_ready ... ready=1`、应用 `touch probe ready` 等判定信息。被动抓（dtr/rts=None, 不复位）和主动抓（RTS 脉冲复位）用途不同，别混。
- **Mac 上跑串口抓日志脚本用 `/usr/bin/python3`（自带 pyserial），不是 esptool 那个 Library 路径。** `/Users/xuanbo/Library/Python/3.9/bin/` 下只有 `esptool.py`，没有同名 python3；用那条路径报 `no such file`。esptool 走 Library 路径、pyserial 抓日志走 `/usr/bin/python3`，两者分开记，别混用。

## 项目自运转：用 kanban，不靠人盯

用户明确要求「从架构/机制解决，不接受保证」。执行队列是 `hermes kanban`，不是给用户看的进度看板：

- 每项目一个 board（手表是 `watch`）。当前 board 可能是别的（`nipo`/`default`），建卡前先 `hermes kanban boards switch watch`，否则卡落错 board。
- 活拆成卡：`hermes kanban create "标题" --body-file <文件> --assignee default --idempotency-key <key>`。长 body 用 `--body-file`，多行和以 `-` 开头的行才不会被 shell 吃掉。
- `hermes kanban dispatch` 让 gateway 里的 dispatcher 自动认领→派生 worker→隔离执行→完成流转；失败/超时自动回收。建卡后不必手动盯。卡状态 ready→running→done，用 `hermes kanban show <id>` 看。
- 外部状态（隧道）用 cron 的 `no_agent=true` + `script` 做 watchdog：状态不变静默（空 stdout 不投递），变化才叫人。脚本放 `/opt/data/scripts/`，`script` 字段只写文件名，绝对路径会被拒。
- 可并行的独立活用 DS：`bash /opt/data/scripts/dsh_bridge.sh "任务"`，它自己写产出，主会话只核验。
- 与 Codex 协作的审批从简：她报过来的固件/改动直接测、直接用，不再往回加审批环节等用户逐次拍板（用户明确「把审批流程弄简化一点，她报过来你就赶紧测」）。用户当场配合刷机并说「编完直接刷」时，编译→刷机连着做，中间别停等许可；但刷前验设备身份这一步不能省（见下节）。
- board 和 cron 是持久基础设施，下次会话接着用，别重建。

## 当前基线：小智官方固件 v2.6.0，别再回自研触摸路线

**用户偏好更新（2026-11-28）：用户明确说「我不喜欢小智」。不要再默认推荐刷回或恢复成小智固件当基线。用户提「C152 恢复/换系统」时先问清目标系统，别把小智当默认答案。下面小智相关内容是历史事实与技术参考，不是当前推荐。**

**选型时别把许可证当用户决策点：用户明确「许可证我才不关心」。许可证可以作为我核验的事实留档，但不要拿它当劝退理由或让用户拍板的选项——他选固件只看好不好玩、能不能跑。这是他「别让我看技术细节」偏好的延伸。**

自研 soRound_os/GeekTool 触摸固件（进不了 App、回不了主屏、划不动）已明确判失败并弃用。C152 现在的可用基线是**小智 AI 官方 C152 固件**：

- 来源：`78/xiaozhi-esp32` release `v2.6.0_m5stack-stopwatch.zip`，解出 `merged-binary.bin`（11,374,509 字节），从 `0x0` 起整片刷。启动证据 `boot:0x2b (SPI_FAST_FLASH_BOOT)`、8MB PSRAM、`CO5300 2.2.0` 屏；配网热点 `Xiaozhi-EC75` + 页面 `192.168.4.1`。用户实测已进入配置模式并跟小智聊上。
- 刷机用严格校验：全片擦除后按 128KB(131072B) 分 87 段逐段 `write_flash`，**只认 `Hash of data verified`**。`Writing at 0x` / `Chip erase completed` 都不算成功——之前用宽松匹配误报成功整晚，实际 app 区没写进去，屏幕亮但进不去系统。段中途 `The chip stopped responding` 就重试该段。
- 换模型（最省事，不用部署）：登录 `xiaozhi.me` 控制台 → 设备管理 → 找到设备 → 配置角色，可选 DeepSeek V3 / Qwen Max 2.5 / DouBao 1.5 Pro / Qwen 2.5；**保存后必须在手表上发起新对话才生效**，光保存不算。账号在用户手机上，我登不进去，要用户本人操作。
- 官方云端不支持填自有 API key 或任意模型（官方 Q29 明说需在服务端实现）。要接自己的 key / agent 只能自建 `xiaozhi-esp32-server` 或桥接，属另一档工程，先别动手，等用户确认。
- 用户吐槽默认模型弱但认可其对话顺滑；方案必须保住顺滑体验，别引入笨重交互。
- **先分清用户说的是哪套系统**：手表（小智固件）的云端模型，和 Hermes 这个 agent 用的 provider/模型，是两套独立配置。用户说「接不上自己的模型 / 接上你 / 接上 Codex」时先确认指哪一套——凡是「给 Hermes 换 provider、接自有模型或 Codex」都属于 `hermes config set` / provider 配置任务，不是刷手表固件；把助手本体接进手表从来不是需求。混淆两套系统会白刷几轮固件，还被当成没听懂需求。