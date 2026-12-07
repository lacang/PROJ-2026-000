# 把多个独立模块并成一个多功能固件（Cardputer ADV 实战）

用户要「整合包」时的机制层做法：一个主菜单 + N 个独立模块，共用同一套 WiFi/BLE/存储/UI 驱动。
功能筛选与出处清单见 SKILL.md 第 9 条、攻击能力边界见 `attack-capability-matrix.md`；这里只讲怎么接得上、编得过、不出玄学。

## 1. 页面分派只有一个地方

基工程只有一个 `PageId` 枚举 + `drawPage()`/`handleKey()`/`tick()` 三处 switch。模块自己不许持有页面表。

每个模块只交一对方程：

```cpp
// app_xxx.h —— 五个入口，名字与签名统一，合并时不用改调用侧
void xxxEnter();   // 进页：申请资源、清状态
void xxxLeave();   // 退页：停射频/停服务/落盘
void xxxDraw();    // 只画内容区，状态栏与键帽条由外层画
void xxxTick();    // 主循环推进，内部自己限频
bool xxxKey(int k); // 返回 true 表示已消费
```

`main.cpp` 里就是枚举多一项 + include 一个头 + 三处 switch 各加一个分支。模块内部想加子页（列表/详情），自己用局部状态机，不要把子页塞进全局枚举。

**给用户的「怎么玩」说明层也放在 `main.cpp`**：`HELP_TXT[]` 每页三行常量 + `drawHelp(idx)`，`drawPage()` 开头判标志位优先绘制，任意键关掉。说明文字必须和实际按键对得上（按 `R` 上传就写 `R`），改交互时同步改这张表。

## 2. 并行派活的顺序

1. 先在基工程里 grep 出真实扩展点：`grep -n 'enum .*Page\|case PG_\|drawPage\|handleKey' src/main.cpp`。
2. 把签名原文抄进每个任务文件（不是描述，是代码行），并写明「只许实现这五个函数，不许自建注册表/页面数组」。
3. 每个模块独立工程先各自 `pio run` 编过（截图式验收：`[SUCCESS]` + RAM/Flash 百分比），再往主工程合并。
4. 合并后统一处理三类不一致：重复的静态定义、`static` 写多了导致链接找不到、include 顺序。

子代理跑在独立上下文里，它只会照你给的文字做；说明里写错一个接口名，七份代码就是七套私有框架，合并成本远高于重写。

## 3. 无卡也能跑：复用现成 spiffs 区做 LittleFS

`default_8MB.csv` 在 `0x670000` 有 1.5MB spiffs 分区，直接当文件系统用，**不动分区表**（动表就要重验 bootloader 与回滚路径）。

```cpp
// 首次挂载自动格式化，随后建目录；失败不阻塞启动
LittleFS.begin(true, "/fs", 10);
// 传给 LittleFS 的路径不带 /fs 前缀——挂载点本身就是 /fs
mkdir("/sniff"); mkdir("/badusb"); mkdir("/ir");
```

上层保持同一套语义：调用点照旧写 `/sd/sniff/hs000.pcap`，存储层按前缀分流——`/fs/...` 强制走 LittleFS，其余走 SD；**交给 `LittleFS.xxx` 之前 `mapPath` 必须把 `/sd/` 和 `/fs/` 两个前缀都剥成 `/xxx`**（挂载点已提供 `/fs`，再带就变成 `/fs/fs/...`，父目录不存在、写必失败）。`storeOpen/storeExists/storeMkdir/storeRemove` 五个入口都要按 `isFsPath()` 一致分流，别只在 `storeOpen` 里判。状态栏文案走一个 `storeStateText()` 返回「存储卡 / 内置存储 / 不可用」。这样四个模块一行不用改就都支持无卡。

**新建文件前显式建父目录**：`fopen("w")`/`File` 写模式不会自动 mkdir，`openPcap` 这类地方要先 `storeMkdir("/sd/sniff")` 加 `storeMkdir("/fs/sniff")`；`storeMkdir` 里也要按 `isFsPath()` 分流，卡在 `sdReady()=true` 时对 `/fs/...` 仍走 `LittleFS.mkdir`，别混到 `SD.mkdir` 去。

有限容量的环形覆盖：NVS 存写指针（`Preferences("advui")` 的 `hsidx`），文件 `hs%03d.pcap`，到上限回绕覆盖最旧的那个。不用 mtime 排序——没有 RTC 时时间戳不可靠。

**坑：抓包存了一堆、上传却永远 `exists=0`，先查 `sdReady()` 有没有用 `SD.cardType()` 做实时复检。** 抓包页同时占着 SPI 和 WiFi 跑混杂，`SD.cardType()` 在这种共享/高负载状态下会偶发返回 `CARD_NONE`；只要某次 `sdReady()` 因此翻成 false，`storeOpen()` 把文件写到了卡上，而随后 `storeExists()`/`netupUpload()` 回退到 LittleFS 去 `/fs/sniff/...` 找——写和读落在两个后端，文件明明在卡上却报不存在，现象正是「显示有卡、提示无法打开、传不上去）。**判据：`storeOpen` 与 `storeExists`/`netupUpload`/`storeRemove` 必须走同一个后端判定，且一次抓包会话期间后端选定后不再变。** 修法是粘性挂载：`g_mounted` 一旦为 true 直接返回 true，不再每次 `cardType()` 复检；热插拔交给显式的 `sdForceRemount()`（`SD.end()` + `spi.end()` + 清 `g_mounted/g_everTried/lastProbe`），不要在 `sdReady()` 里隐式翻转。别用「日志里没出现 openPcap/flush 打点」当没执行到的证据——射频页的日志被门控憋着（见 `hardware-debug-over-ssh.md`）。

**同一现象的第二种成因：写了回退、读侧没跟着回退。** 与上面 `cardType()` 翻转不同，另一种「抓到了、传不上、`exists=0`」是 `storeOpen()` 写模式在 SD 打开失败时回退到了 LittleFS，而 `storeExists()`、读模式 `storeOpen()`、`storeRemove()` 仍按 `/sd/...` 只查 SD——文件明明刚写进内置 FS，上传时按卡的路径去查必然不存在，删本地也删不掉。判据：只要写路径有「SD 失败→LittleFS」回退，`storeOpen`(读)、`storeExists`、`storeRemove` 三处必须做**对称回退**（SD 侧打开/存在判断失败就再查一次 LittleFS），否则刚写的文件读不出来。改的时候五个入口一起看，别只改写入那处——这是「读写走同一后端」原则在回退场景下的具体形式。诊断时让自检写固定名小文件、立刻 `storeExists` 一次，能一步看出写读是否落在两个后端。

**写头判断「假成功」前先 `flush()`，否则 `File.size()` 会读到 0 而误判文件没写进去。** 刚 `print`/`write` 完 pcap header 就查 `file.size() < 24`，缓冲没刷盘时 `size()` 可能还是 0，于是把正常文件误判成「SD 假成功」、触发本不该有的 LittleFS 回退。写头后先 `flush()`（或 `close()` 再重开）再看真实 size；判断写入是否成功最终以服务端落盘文件为准，别信设备自报的 size/code。

## 4. 抓完再传：单射频时序 + 流式 POST

ESP32-S3 只有一个 2.4 GHz 射频，监听/AP 与 STA 互斥。固定的用户可见流程：

1. 抓包期间 `esp_wifi_set_promiscuous(true)`，此时不连网。
2. 按键结束 → 停混杂 → `WiFi.mode(WIFI_STA)` + `WiFi.begin()` 等连上。
3. `HTTPClient::sendRequest(Stream*, size)` 把文件流式发走（不要读进内存，无 PSRAM）。
4. 服务端 2xx 才删本地，否则保留并提示重试。

服务端只收原始字节：`POST /<前缀>/?name=xxx.pcap`，落盘到数据目录；浏览走另一条带口令的 location。这样设备侧不需要任何凭据。

## 5. 苹果弹窗广播（BLE，纯娱乐向）

沿用 `ckcr4lyf/EvilAppleJuice-ESP32` 的 Continuity 载荷：音频类 31 字节（头 `1e ff 4c 00 07 19 07`），设置类 23 字节；只广播、不连接、不采集。

```cpp
BLEAdvertising d;
d.addData((char*)pkt, n);     // 不要用 std::string 重载，签名不匹配
BLEAdvertising::start();
```

退页必须 `BLEAdvertising::stop()`，否则一直播。界面上把「仅广播、不收任何数据」写清楚。

## 6. 红外：三类协议共存

键表加 `int8_t raw`：`-1` = NEC 四字节，`-2` = 自定义状态帧，`>=0` = 原始波形下标。发射函数按字段分流，页面与按键逻辑完全不用分叉。

- **NEC**：`IrSender.sendNECRaw(raw, 1)`。
- **原始波形**（小米电视这类私有协议的 `.ir`）：脉冲数组原样内置，`IrSender.sendRaw(puls, n, 38)`；末尾用 `puls[n++]=500; puls[n++]=0;` 收尾。
- **志高 ZH/LT-01**（ESPHome `components/zhlt01` 权威实现）：12 字节整帧，`m[7]` = 电源|风向|风速，`m[9]` = 模式|(温度-16)，`m[11]` = 遥控器 ID `0xD5`，偶数下标 = 相邻奇数取反；时序 `6100/7400` 头、位 `500` + `1800`(1)/`600`(0)、38 kHz。**每次按键发完整状态**，温度/模式在模块内用静态变量记住。

ADV 只有发射没有接收头：录入功能不成立，只能外接 VS1838B 或键盘手输 hex。

## 7. 编译期固定坑

- `-DARDUINO_USB_MODE=1`：BadUSB 走 USB-OTG HID 时必须开，否则 `USBHIDKeyboard` 不生效或编不过。
- 补 `-I$PROJECT_PACKAGES_DIR/framework-arduinoespressif32/libraries/FS/src`：`USBMSCFS.h` 找不到 `FS.h` 就是这个。
- `extern "C"` 只包 `esp_wifi.h` 这类纯 C 头；自己的 `ui.h`/`storage.h` 放外面，否则链接期一堆 `undefined reference`。
- 字符流输入：`M5Cardputer.Keyboard.keysState().word` 按边沿去重后逐字符吐出，封装成 `kbdPollChars(char*, int)`；不要在主循环里直接读 `isPressed()`，会一次触发多次。
- 编译只证明链接通过。真机行为（射频、LittleFS 首次格式化、HID、红外发射、BLE 广播）一条都没验过，交付时必须写明未上机。
