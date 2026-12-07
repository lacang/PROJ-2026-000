# 理光 GR × M5Stack StickS3 遥控固件（工程卡）

开源项目 `sky18Dragon/RICOH-GR-Live-View-Shooting`，GPL-3.0。硬件是 **StickS3**（ESP32-S3-PICO-1-N8R8，8MB Flash + 8MB PSRAM，1.14" 屏、A/B 两键、250mAh），**不是 Cardputer**——没有键盘，交互只能靠单键短按/长按切模式。

## 机型与状态（动手前先核这张表）

| 机型 | 链路 | 状态 |
|---|---|---|
| GR III | BLE（GR III Family UUID + 动态六位 Passkey） | 已实现，仍需完整独立回归 |
| GR IIIx | 同 GR III | 已实机验证 |
| GR II | 仅 WiFi，走官方 GR Remote HTTP 接口 | 已实机验证 |
| GR IV | BLE | 已实机验证 |
| GR III HDF / IIIx HDF / IV HDF | 同对应机型 | 实验性 |

开机首次必须选相机代际，选错代际直接连不上。

## 发布通道与升级

GitHub Releases，正式版 v4.0.0。资产六项：

- `-merged.bin` 整包 → 写 **0x0**（升级用这个）
- `-firmware.bin` → app 镜像，落点 0x10000
- `-partitions.bin` → 0x8000
- `-binaries.zip`、`-sha256.txt`（先核 sha256 再打包给用户）

**上游没有 OTA。** WiFi 全部分给连相机热点取景，所以每次升级必须插线。
正因为 WiFi 被相机占用，**直接往这份代码里加 `ArduinoOTA` 也没用**——推送方不在相机的网里，永远连不上设备。要加就加开机窗口：开机时按住 Button A 约 1.5 秒 → softAP + `WebServer` + `Update.h` → 手机连热点开 `192.168.4.1` 传 app 镜像 → 写完自动重启；正常开机不经过这段，对取景/快门零影响（骨架见 `templates/ota-window.cpp`）。
分区表本来就是 `default_8MB.csv`（app0/app1 各 3.3MB + otadata），不用改就能写。实测编出来 1.7MB / 3.3MB（51%），余量充足。
**只刷 app 到 0x10000 不会丢配对**：NVS 在 0x9000 起、不在 app 区内，ble bond 与 WiFi 参数都还在，用户不用重新配对——改固件后优先只刷 app。
trunk 上的提交常比 release 新（GR II 支持就是 release 之后才合并的），非 GR II 用户不必追。

## 交互与行为（改代码前先懂这个模型）

- Button A 按一次 = 自动对焦 + 拍摄（GR III 不需要按第二次）
- 竖持 = 保持 BLE 快门、关掉 AP；横持 = 开 AP、连相机 WiFi、起 LiveView
- LiveView 期间保持 BLE 连接
- 退出顺序有讲究：先 HTTP `WLAN Finish` → 断 WiFi → BLE 关 AP；顺序错会留下挂死的 AP
- 保存 BLE 身份 / bond / WiFi 参数，二次连接走快速重连（所以整包重刷后配对信息通常还在）

## 电源与 LED（板级硬件，别照固件 README）

用户会问「怎么关机」「关机了灯一直闪正常吗」。这类是**板级硬件行为**，不是这份固件定义的——先查 M5Stack 官方该型号文档/产品页，别从固件 README 或常理推：

- **关机**：官方硬件是**双击电源键**。固件 README 里那句「长按电源键约 1.2 秒」不是板级权威，别照抄给用户。
- **绿灯**：官方定义为**下载模式指示**。插着 USB 时闪多为供电/充电显示；拔线后仍闪，社区建议短按电源键复位（这条未经现场验证，说的时候标出来）。
- **B 键**：长按约 3 秒是**清除 BLE 配对**，不是关机——别当电源键用。
- 这份固件**不负责关闭相机**：关机只关遥控器这块 S3，相机要另外关。

判断口径：灯亮/闪不等于「没关死」或「刷坏了」，先分清是板级指示还是固件状态再答。

## known issues（按用户会遇到的顺序）

- 快门失败、提示为空 → 先查相机 SD 卡满（同一错误码 `writeValue failed, rc: 384`）
- 快门键 0.5 秒内连按会被判成一次误触确认
- GR IV 横屏时 BLE 快门写操作阻塞约 12 秒
- GR IV LiveView 首帧约 1 秒
- 长时间开 LiveView 有 RAM 碎片问题

## 交付与烧录

- 进下载模式：长按侧面复位键约 2 秒、等机身内绿灯闪再松手；插线不一定进得去
- Mac 用户走双击包（见 SKILL.md「Mac 双击刷机包」）：`firmware/` 只放 merged.bin（插线用），`ota/` 只放 app 镜像（网页升级用），双击脚本只扫 `firmware/*.bin`，两个不会混
- 交付时把 GR III 的“已实现待回归”说在前面：取景偶卡、快门偶失败属版本已知状态，不是刷坏了

## 想改造时

仓库是 PlatformIO 工程，环境名 `m5stack-sticks3`。改之前先按「刷原版 → 配对/快门/取景三条跑通 → 记踩点」走一遍，否则分不清是代码问题还是相机侧问题。
