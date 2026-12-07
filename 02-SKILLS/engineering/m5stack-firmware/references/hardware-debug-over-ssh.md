# 板子已插在用户 Mac 上：助手自己跑完调试闭环

用户把板子插好、明确说「我连好了你自己连着测」时，别再让他手动刷完再回报现象。目标是把 **读串口 → 判断 → 改 → esptool 重刷 → 再抓日志验证** 整个闭环收在自己手里；对用户只保留必要的物理动作（拔插一次线），不再要求他刷机、按键进下载模式或抄日志。前提是先能用 `ssh mac`，隧道建法见主 SKILL.md 末尾的反向 ssh 隧道一节。本文件从隧道可用开始。

**纪律：定位→改→编译→刷机→验证全程自己做，一个环节都不要回抛给用户。** 不问「你现在刷的哪个版本」（日志/源码里查得到）、不问「要我读串口吗」（直接读）、不请用户帮忙测一遍再回报现象。只有物理重插线这种确实做不了的才留给用户。用户把问题交过来要的是闭环结果，不是一轮轮让他当测试员。

**调试全程对用户只回短句结论，不堆过程。** 长活里连着发 grep 输出、源码片段、多轮推理会把用户逼炸（原话「你回消息太满了」）。源码/日志/编译输出留在工具结果里自己看，对用户只同步三件短句：现在卡在哪、准备怎么改、改完一句结果。要动手就后台跑，别在主回合里长篇汇报；一条长消息替掉十句短汇报，用户只会看到「又满了」。反过来，后台编译/刷机动辄一两分钟也别让用户对着空屏等——他发消息过来立刻回一句「在，正在做什么」，哪怕只有几个字；他把没回应当成你消失了，比消息长更让他急。

## 1. 先确认串口与芯片，再谈别的

```bash
ssh mac 'ls /dev/cu.usbmodem*'                       # 有端口 = 线和下载模式都对
ssh mac 'python3 -m esptool --chip esp32s3 --port /dev/cu.usbmodem14201 --before usb_reset chip_id'
```

- **esptool 的子命令是 `chip_id`，不是 `chip-id`**（后者报参数错）。CLI 一律连字符写法。
- 容器里没有串口时不要试图在容器侧找设备；直接 `ssh mac` 驱动那台机器上的 Python/esptool。
- **复杂的内联 `ssh mac 'python3 -c "..."'` 会被 zsh/引号转义吃掉，反复报语法错或空结果**：别跟引号搏斗。把多行的 Python 脚本写进 `/opt/data/cache/scratch/*.py`，`scp` 到 `mac:~/`，再 `ssh mac 'python3 ~/x.py'` 跑。简单单条命令才内联。更轻的免 scp 做法：本地 `b=$(base64 -w0 script.py)`，再 `ssh mac "echo $b | base64 -D | python3"`——整段是一个不含引号的 token，不经 shell 解析，多行 Python / 中文 / 正则都不会被吃；`-D` 是 macOS 的解码开关（GNU 用 `-d`），本地编码端在 Linux 上用 `-w0` 不换行。刷机链脚本用这种管道传最省事。
- 有独立 esptool 二进制就用它；`python3 -m esptool` 在用户 Mac 装过 esptool 时同样可用，不必先把包里的二进制传过去。

## 2. 串口被占：按 PID 杀，别按脚本名 pkill

`device disconnected or multiple access`、`could not open port` 十有八九是残留读取进程占着端口，不是板子坏了：

```bash
ssh mac 'lsof /dev/cu.usbmodem14201'          # 找占用进程 PID
ssh mac 'kill -9 <PID>'
```

**`pkill -f serial_read.py` 抓不到 `python3 -c '...'` 这种一行式进程**——命令行里没有那个文件名。先 `lsof`（或 `ps aux | grep python`）拿 PID 再杀，杀完立刻重试 `chip_id` 验证端口真 freed。抓日志脚本自己退出时要确保串口 `close()`，别留僵尸。

## 3. 抓启动日志的 pyserial 坑

- **不同板子的 USB-C 口行为完全不同，别把一块板的结论套到另一块。** Cardputer ADV（Bruce）的 USB-C 是原生 USB-JTAG/serial，动 DTR 下降沿就进 `boot:0x23 (DOWNLOAD(USB/UART0))`、app 的串口 CLI `info` 不回包；StopWatch C152 同为原生 USB（`USB JTAG/serial debug unit`，VID 303A/PID 1001）却走 `boot:0xb (SPI_FAST_FLASH_BOOT)`，app 正常运行时 USB-C 直接吐应用日志（`CODEX_MICRO_STOPWATCH_READY`、`POWER wake_source`、`M5PM1 initialized`）。所以「这块板 USB-C 没有 CLI 回包、走不通」只在实测过的那块板上成立；换板、换固件先被动抓一轮启动头看 `boot:0x?`，再定能否读日志，别用旧板的死结论判新板。
- **看门狗无限重启（`rst:0x7 (TG0WDT_SYS_RST), boot:0xb` 后反复 `ets_loader.c 78`）不是真砖，重刷就能救。** 连续被动读到同一段 WDT 复位循环说明 app 起不来但 ROM 下载口还在；直接用 esptool 按分区表重刷三分区、每分区 `verify OK (digest matched)` 后即可恢复。别据这段日志断言硬件报废或劝用户返修。

- **`serial.Serial(port, 115200)` 不设 `timeout` 时 `read()` 会永久阻塞**，脚本卡死。固定 `timeout=0.5`，循环读、按累计时长退出。
- **pyserial 3.5 的构造函数不接受 `dtr` / `rts` 参数**。先 `s = serial.Serial(...); s.open()`，再设 `s.dtr = ...`、`s.rts = ...`。复位信号不对时抓不到应用日志，试 `(True,True)` / `(True,False)` / `(False,True)` 三组。
- **macOS 上 DTR 的 True→False 下降沿才是进 download 的真触发，不是"电平组合"。** `open()` 时驱动先拉高 DTR/RTS，应用置 False 就产生下降沿，日志 `rst:0x15 (USB_UART_CHIP_RESET), boot:0x23 (DOWNLOAD)`。所以"预置 `s.dtr=False` 再 `open()`、之后完全不碰控制线"照样进 download——open 那一下躲不掉。四种组合 + esptool 官方 `USBJTAGSerialReset`/`HardReset` 时序 + `esptool --after hard_reset run` 脱离 download 再被动读，全试过仍回 `boot:0x23` 且无 app 回包时，就是 ROM/S3 原生 USB 的硬件限制，不是配置问题，别再花编译时间试配置。
- **抓启动日志必须 `open()` 同一刻就开后台读线程全程捕获，不能 `sleep()` 后再 `read()`。** ESP32 启动头在 open 后头几百毫秒打完，`sleep(0.5)` 才读会错过，得到 0 字节或 `in_download=false` 的假阴性，把"进了 download"误判成"没进"。全程捕获脚本把每字节带相对时间戳 append 进 buffer，同时记录 open / 改 DTR / 改 RTS 的事件时刻，才能对上"哪个动作触发了复位"——本次就是靠这个抓到 DTR 下降沿那一下涌入的 152 字节下载日志。
- 串口是实时流、不落盘；要留证就把读取结果写到 Mac 上 `/tmp/xxx_serial.log` 再 scp 回来。设备节点拔插会变，抓取脚本带断开重连循环。
- **串口只有 `quad_psram: PSRAM chip is not connected`、没有 `boot fw=`，不等于固件没起来。** 这类自研固件的 `logInit()` 是「串口 + 6KB 环形缓冲 + 后台上报任务」三路：USB-CDC 串口常常只带 ROM bootloader 那 341 字节，应用日志走 HTTP POST 到 `/logup/`，落在服务器上按设备 MAC 命名的日志文件（本机是 `/srv/beat/logs/<mac>.log`，MAC 没就绪时会落成 `00:00:00:00:00:00.log`）。**先读服务器日志**：有 `boot fw=` 和各页 `heap=`/`tick` 埋点就是固件在跑、问题在功能本身；服务器日志也没有才怀疑复位/DTR 时序或固件真没起来。**判断「板子活没活」以服务器日志为准，不以串口为准**——串口读不到应用日志是这块板的常态，不是故障。反复复位后端口会掉（`ls` 报 `no matches found`），这时只请用户拔插一次线，不要重发整包。

**服务器日志是跨重启、跨版本累积的，别把历史 boot 行当成当前这一轮。** 同一个日志文件里会同时躺着旧版本的 `boot fw=`、多次新版本 boot、以及几次复位前的残片。判断「这次到底刷的哪个版本 / 有没有真的重启」要按行号锚定：先找到本轮操作最早那条 `boot fw=` 的行号，只统计它之后的日志，别 grep 全文件取最新或最旧一条。用户说「刚才重启了一次」时，也要确认该时刻之后日志里确实多了新的 `boot fw=` 行——没有新 boot 就不能附和「重启了」，可能是上报滞后或根本没重启。

**给射频页（抓包/deauth/蓝牙/探测）埋的诊断打点可能永远传不出来，不是代码没执行到。** `logUploadTask` 里有 `if (!s_radioFree) continue;`，而这些页在 `loop()` 里会 `logSetRadioFree(false)` 独占射频；只要停留在该页，后台就不上报，环形缓冲只进不出，新埋的 `openPcap`/`flush path`/`SNIFF_SAVED` 全憋在板子里。**所以「日志里没出现某打点」在射频页上推不出「代码没跑到」**——这是几轮诊断白忙的根因。要验证这类页：要么让状态机在退页后（`radioFree` 恢复 true）再 `logFlushNow()`，要么把关键打点放到退页/回菜单的路径上，要么换带屏截图或串口等其他通道。埋点前先看这个页有没有把 `s_radioFree` 关掉。

## 4. 改完→重刷→验证的循环

```bash
ssh mac 'python3 -m esptool --chip esp32s3 --port /dev/cu.usbmodem14201 --baud 460800 write_flash --flash_mode dio --flash_freq 80m --flash_size 8MB 0x0 ~/fw_new.bin'
# 输出含 Hash of data verified 才算写入成功
```

- 刷完立刻抓一轮启动日志，确认 `boot fw=<新版本>` 和多页 `heap=` 埋点日志都出来了，再判断功能是否恢复；没日志就是没验证，别下结论。
- **自动化脚本判 PASS/FAIL 的关键词必须来自先抓到的真实日志，不能按猜的标签名匹配。** 先手动被动抓一轮完整启动日志，抄下固件实际打印的字符串（如 `CODEX_MICRO_STOPWATCH_READY`、`Codex Micro StopWatch port boot`、`POWER wake_source`），再按「行内包含」写进判定表。按 `BOOT`/`SELFTEST` 这类想象中的行首标签匹配，会让好板判 FAIL——设备没问题，是测试规则错了。改判定规则后重跑一次确认为准，不要据第一版 FAIL 断言固件坏。
- 修改先攒着一起编、一起刷：源码里同时改了 A/B/C 多处时，逐处单独重刷既慢又分不清是哪处生效。
- 更新包里的固件 bin 后，记得同步刷机页/下载页的文案与版本号（页面是手写的，见主 SKILL.md「往已有下载页追加新包」一节），否则用户照旧文案操作又是一轮返工。

## 5. 编译期 AUTOTEST：让固件自己巡页测量，不靠用户按键

页面进/出门埋点只能被动等用户操作；要主动把每个功能页都触发一遍拿 heap/队列曲线，编一个**只在 `#ifdef AUTOTEST` 下存在**的状态机进 `main.cpp`，正常交付包不含这段（射频页会真实发包/开混杂，绝不能进用户手里的包）：

- **字符串命中≠运行时触发；判据落在服务端独立落盘文件，别依赖 logbuf 队列。** 编完 strings 命中只证明宏进了固件，不证明状态机真跑：诊断包刷进去后日志若只有 `DRAW page=0`/`tick page=0`、始终没有 `BEGIN pages=`，就是 `autoTestDrive()` 没被调用，别因为 strings 命中就当成在跑、反复重编重刷找别的方向。同理设备日志是「攒批 POST + 射频页 `s_radioFree` 门控」，页内打点常整段憋住吐不出来（本次 `logq` 78→149→归零，`MON verdict`/`BEGIN` 一条没上来）。可靠做法：判定/上传后用 `netupLogPost("<专属MAC名>", body, len)` POST 到 `/logup/?mac=<名>`，服务端按该 mac 落成独立文件（如 `ZMONRES.log`），自动化直接 `cat` 那个文件判；上传成功判据同理——传固定名最小样本，`stat` 服务端落盘文件。
- **编译开关走环境变量，不走 `--project-option`**：`PLATFORMIO_BUILD_FLAGS="-DAUTOTEST=1" PLATFORMIO_CORE_DIR=<core> <pio> run -e <env>`。这一版 PlatformIO 的 `pio run` 不认 `--project-option`，会直接报错。编完 `strings firmware.bin | grep -E "BEGIN|ALL DONE"` 确认宏真进去了，再按正常四段 merge-bin 刷 0x0。
- **导航直接赋值，不要模拟方向键**：`g_menuSel = p.idx; g_anim = false; g_carPos = g_carTarget = (float)(p.idx/3);`。模拟左右键触发菜单 `startAnim` 动画，动画每帧重置 `g_menuSel`，状态机卡在导航页出不来，日志刷屏 `key=2 page=0`。
- **每页一个触发档**：进页自动采集（探测/微震/听声）、进页后一次 OK（抓包/蓝牙广播）、先 R 扫描再两次 OK（去认证）。每步 `LOG_I("AUTO", ...)` 打 step/heap/logq，出门 `RESULT` 再打一次 heap。
- **退出走真实按键路径**（`handleKey(K_ESC)` 或页面自己的返回），保证 `xxxLeave()` 真被调用，否则测的是「没清理」的假象。
- **状态机别拆独立 `.h`**：它要访问 `main.cpp` 里的 static `g_menuSel`/`handleKey`，单独头文件拿不到，直接内联进 `main.cpp`。
- **日志是攒批 POST 的，有约 10 秒滞后**：`logq` 涨到几百上千时更明显。只看到 `ENTER <页>` 就判崩溃/卡死，多半是上报还没到——每页工作约 7 秒再加批次滞后，等够了看 `RESULT` 再下结论。反复「等 90 秒没结果就改代码」会把正常滞后当 bug，改出一堆无用变更。

**读 heap 曲线前先分清埋点相对动作的顺序，否则会定位到错的页。** 页面自己的 `LOG_ENTER` 在 `xxxEnter()` 真正申请资源（如 `bleBegin()`）之前，而 AUTOTEST 的 `ENTER <页> heap=` 打在 `handleKey(K_OK)` 之后——后者是「进页并初始化完」的堆，不是「进页前」的堆；把两者搞混会把内存崩塌错算到相邻页头上。**定位「内存在哪一步掉的」看 `LEFT <上一页>` 与 `ENTER <下一页>` 两个相邻打点的差值**，再确认差值覆盖的那一步到底做了什么（页面切换、协议栈 init、还是 WiFi 模式切换），别只盯名字像元凶的那个页。实测一条：heap 从 `LEFT SNIFF=146864` 掉到 `ENTER BLEADV=31816`，崩塌在切换点而非 BLEADV 自身循环里。

- **状态机 `case` 里声明变量要用 `{}` 包住整个 case**：在 `case X:` 下直接写 `int vpos = ...` 会编译报 `jump to case label crosses initialization of 'int vpos'`，编译期就 FAILED，而 `tail` 输出还常把真正的错误行截掉、只看到 `FAILED` 二字。带局部变量声明的 case 一律写成 `case X: { ... break; }`；编译失败时先 `grep -i error` 拿完整报错，别只看 tail。

- **`trigger=2`（去认证：先 R 扫描再两次 OK）有三个独立时序陷阱，缺一个就「进了页但没真发射」**，日志表现都是只有 `enter`/`TRIG1`/`TRIG2` 却没有任何发射记录：
  - **扫描要等完成，不能发完 K_R 下一 tick 就确认**。`WiFi.scanComplete()` 要 1–3 秒，立即按 OK 时 `g_apN=0`，确认键被 `if (g_apN>0)` 吞掉，两次 OK 全白按。K_R 后插 `AT_SCANWAIT`，轮询 `WiFi.scanComplete() >= 0`（`== -2` 是还没开始，跳过）或超时约 6 秒再进 TRIG1。
  - **进页后说明层会被页面重设，吃掉后续扫描键**。AT_OPEN 里 `g_help=0` 后 `handleKey(K_OK)` 进页，页面 `Enter` 又把 `g_help` 设回去（去认证是 2 层），紧接着的 K_R 被说明层吞掉（日志里 `help=2`）。进页后**再清一次 `g_help=0`**，别靠多按几次键去猜说明层数。
  - **每秒 fps 日志要发射满 1 秒才打**。`tx fps=%u sent=%u` 打在 tick 的 1 秒窗口结算里，TRIG2 后一个 tick 就离页永远看不到。两次 OK 后插约 1.5 秒 dwell 再进离页，让打点有机会触发；同时给发射循环加一条 `LOG_I` 打 `fps/sent/run/fail`，否则只能看到「进了发射态」而看不到发了多少。
- **新增 `-D` 宏激活某文件里的 `#ifdef` 代码后，必须全量 clean 重编，别信增量编译。** 若那段被宏保护的代码所在文件本次没被编辑，PlatformIO 增量编译不会重编它——宏确实进了固件（strings/别的文件命中），但那段代码没被重新编译进去，表现成「状态机/逻辑死活不触发」。编译日志看有没有列出那个文件（如 `main.cpp`）；没有就先 `pio run -t clean` 再 `pio run`，确认编译日志出现该文件再刷。判据是编译日志列出目标文件，不是 strings 命中。
- **判定/上报必须放在联网恢复之后，别在射频页里就 `netupLogPost`。** 用专属落盘文件当判据时，常见写法是刚判完就 `netupLogPost("ZMONRES", ...)`，可此时还在 deauth/抓包页、STA 未恢复、`s_radioFree=false`，POST 必失败且无任何提示，服务端文件永远不出现，误判成「功能没跑」。固定顺序：先离页/停射频 → `netupEnsureSta()` 恢复联网 → 再 POST 判定文件；或在离页路径里兜底重发一次。判「上报有没有发出去」仍以服务端文件为准，不追设备自报的 `code=`。
- **关键自检放开机首帧，别放状态机末尾 `AT_FINAL`。** 状态机常在中途某页卡住（这次只到 `ENTER SETTINGS` 就停，`ALL DONE`/末尾自检永远不执行），放在末尾的上传自检根本没跑——日志里没有 `CAPUP` 不等于上传坏了。要开机必定执行的自检，直接放进 `if (!at_started) { ... }` 首帧，别依赖整条巡页链走完。
- **验证「上传/写入成功」把判据落在服务端副作用，不落在设备日志自报。** 设备日志走同一块 WiFi、攒批 POST、射频页还被门控，自检的 `code=%d` 打点经常拿不到（这次只剩 `BEGIN pages=1`）。硬判据是服务端可观测副作用：让自检传一个固定名字的最小样本（如现成的 `netupSelfCheck()` 写个合法 pcap 真 POST 一次），然后直接 `stat` 服务端落盘文件在不在、大小对不对。落文件 HIT 就是成功，比追设备日志可靠得多，也不用等真实抓包凑齐完整四步握手。
- **「功能能不能用」只认真机动作日志，不认「代码删了闸、串编进固件」。** 用户问「去认证/某功能现在能用了么」时，即便硬闸已删、发射函数完整、`strings firmware.bin | grep 'direct start'` 能看到字串，也只能答「代码具备、没实测」；要看到 `direct start`/`tx fps`/`sent` 这类真实动作日志才说能用。把「代码存在/配置存在」当「能力可用」正是用户反复纠正的毛病。日志停在 `enter`/`TRIG2` 而没有 `direct start` 就是没发射，明说，不脑补成「能用」。
## 6. 抓包链路闭环：全帧抓取自检包，绕开 UI 状态机和真实客户端

要证明「抓→存→传」真能落地非空 pcap，但 AUTOTEST 巡页状态机不稳（卡 `ENTER SNIFF`、`key=5 page=0`、无 `TRIG1`）、真实客户端握手又不可控时，别再死磕 UI 状态机。在隔离副本上编双宏验证包，开机直调底层 API：

- **宏一 `SNIFF_ALLFRAMES`**：在 `sniffCb` 的 `s_total++` 之后，对所有 `len>=30` 帧执行 `ringPush`（按 `REC_CAP` 截断），不再只写 EAPOL 握手帧。没有它，周围没客户端握手时 ring 永远空，落盘只有 24 字节头，证明不了写盘/上传链路。
- **宏二 `SNIFF_CAPTURE_SELFTEST`**：`setup()` 的 `WiFi.begin()` 之后 `xTaskCreate` 一个开机 task，延时约 6 秒等 boot/WiFi/netup 稳定，然后 `sniffEnter()` → `sniffKey(K_OK)`（beginSniff）→ 循环 `vTaskDelay(250ms)` + `sniffTick()` 约 10 秒 → `sniffKey(K_R)`（endSniff + 上传），结束 `vTaskDelete(NULL)`。**task 里必须自己周期性调 `sniffTick()`**：drain 平时由 UI 层驱动，脱离页面后没人调，ring 写了也不落盘。
- 两个宏只在隔离验证包的 `platformio.ini` 定义，正式包一律不带（编译日志里确认目标 `.cpp` 被重编，见上一节增量编译坑）。

**验收判据是服务端落盘 pcap 的结构解析，不是设备日志自报、也不是只看 `size>24`。** 先记 `/srv/cap/*.pcap` 基线大小和 mtime，刷验证包、等约 30 秒，找新落的文件。`scp` 回来逐字节解析：magic `d4c3b2a1`（小端）、版本 2.4、链路类型 `105`（802.11）、逐记录按 `16 字节记录头 + incl_len` 走到文件尾且完全对齐、记录数 >0、帧长范围合理（首帧是 Beacon subtype=8 即正常）。结构对齐到 EOF 才能排除「size 涨了但是半截文件/垃圾数据」。

**验证完立刻刷回干净正式包、清掉验证产物**，只保留解析过的 pcap 证据副本；收尾清单见下一条。

- **诊断包跑完立刻把干净正式包刷回去再收尾；而且修复要真编进新正式包才算闭环。** AUTOTEST/带打点的诊断包留在板上，用户下次开机就是会真实发包/开混杂的版本。诊断结束马上 merge-bin 刷回不含 `AUTOTEST` 的正式包、`Hash of data verified` 后再回报，别让用户手里留诊断包。**在含修复的诊断包上验证通过 ≠ 板上正式包有修复**：若修复只改在源码里、正式包还是旧版本号，板上仍是坏的。收尾四件事缺一不可——升版本号并全局替换所有硬编码处（见主 SKILL.md「版本号」坑）→ 重新编译正式包（不带 AUTOTEST）→ 刷回板上 → 同步 FW 页文案与版本号 → 确认 `boot fw=<新版本>`。
