# 设备控制配方与场景

## MIOT spec 细节
`get_device_info(spec_type)` 顶层就是扁平的 `properties` / `actions` 两个列表（不在 `services[]` 里，别去遍历 `data.services`），每项：
- `method`: `{'siid','piid'}` 或 `{'siid','aiid'}`
- `rw`: `r` / `rw` / 空（空表示只可调用或特殊通道）
- `value-list`: 枚举值及 `desc` / `desc_zh_cn`，取值含义以这里为准
- `range`: `[min, max, step]`
属性名 `name` 是英文 slug（如 `mode`、`alarm`、`brightness`），`description` 是中英对照。

查属性当前值：`api.get_devices_prop([{'did':did,'siid':2,'piid':3}])`；siid/piid 盲扫 1..6 也行，只看 `code==0` 的项为有效。

## 晚安场景配方（官园主卧）
API 不返回房间，按设备名匹配；新增或改名要同步脚本清单：
- 灯：床头灯、飘窗灯、书桌灯（大灯 zimi.switch.dhkg01 常离线，跳过）
- 门铃开关 chuangmi.plug.m3
- 加湿器 xiaomi.humidifier.p800
- 智能家庭屏：官园主卧只有一台 `Xiaomi 智能家庭屏 6`；另一台 `Xiaomi 智能家庭屏 6 2` 不在此屋，别动

动作与码：
| 设备 | 动作 | siid/piid 或 aiid | 值 |
|---|---|---|---|
| 灯 / 门铃开关 | 关 | 2/1 | False |
| 加湿器 | 睡眠模式 | 2/3 | 1（0=恒湿 1=睡眠 2=强力）|
| 加湿器 | 提示音关 | 5/1 | False |
| 加湿器 | 屏幕微亮 | 6/2 | 0（0=微亮 1=正常）|
| 智能屏 | 低音量（别静音，要能应答） | 2/1 | 10（0-100）|
| 智能屏 | 停闹钟 | siid 6, aiid 1 | 动作 |
| 智能屏 | 睡眠模式 | siid 7, aiid 4 | `mijiaDevice(api,did=..).run_action("execute-text-directive", _in=["睡眠模式",1])`（用户实测口令；无 DND/睡眠属性，只能语音）|
| 小爱音箱Pro | 低音量（别静音，要能应答） | 2/1 | 10（范围 6-100，最低 6，设不了 0）|

音箱音量/静音属性（spec 走代理查）：
- 智能屏 X6A `xiaomi.wifispeaker.x6a`：音量 2/1（0-100）、静音 4/1、停闹钟 siid6/aiid1、进睡眠走 `execute-text-directive`（siid7/aiid4，入参 `["睡眠模式",1]`，用户实测；标准 spec 只有音量/静音/播放/文本/静默执行 5 个属性，**无屏幕睡眠或勿扰属性**，下发后无法回读确认）。**底层 `mijiaAPI` 类没有 `run_speaker_command` 方法**——那是 MCP server 里的函数，直接 `api.run_speaker_command(...)` 会 `AttributeError`；要么用 `mijiaDevice(api,did=..).run_action(...)`，要么经 MCP 工具。
- 小爱音箱Pro LX06 `xiaomi.wifispeaker.lx06`：音量 2/1（6-100）、静音 2/2 和 4/1。
- 两台设备音量都在 2/1，**别静音**——用户唤醒小爱时要听到回复。

脚本：`/opt/data/scripts/goodnight.py`（默认干跑，`--go` 真执行）。

## 场景脚本提速：属性批量下发
`set_devices_prop` 接受 list，一次 HTTP 往返写多个设备的多个属性：**10 项批量约 0.26s，逐项单独调用则每项一次往返，全流程能拖到一两分钟**。
- 做法：把场景里所有 setprop 攒进 `batch=[{'did','siid','piid','value'},...]`，一次 `api.set_devices_prop(batch)`，返回 list 按序对应，逐项看 `code==0`。
- 动作（关机/停闹钟/关屏）不能批量，仍走 `run_action`，但把属性和动作收进**同一个 python 子进程**执行——别为一步动作再起一个 python，重复 `get_devices_list()` 和建连同样拖慢。
- 全流程计时：批量 + 单进程后，晚安 10 秒跑完（此前 1–2 分钟）。

## Mac 屏幕亮度
- 调最低：`osascript -e 'tell application "System Events" to repeat 16 times' -e 'key code 107' -e 'end repeat'`，经 `ssh mac` 执行。107=亮度减，113=亮度加。
- 静音：`osascript -e 'set volume with output muted'`，读音量 `osascript -e 'output volume of (get volume settings)'`。
- **用户要求 Mac 一直醒着、不睡眠**：晚安只降亮度 + 静音即可，**不锁屏、不用 `pmset displaysleepnow` 强制息屏**——强制息屏会让机器进入睡眠、SSH 隧道和 neworld 签到 cron 就够不到，用户会为此发火。小豆豆 Amphetamine 保持开着，系统「显示器关闭时允许系统休眠」不要勾。
- 别去动反睡眠断言：`pmset -g assertions` 里 `caffeinate -dimsu`（SSH 隧道 launchd `com.hermes.mac-tunnel`）持 `PreventSystemSleep` 已连跑数百小时，加 Amphetamine，机器本就不会真睡；`sleep 1` 那条电源设置被断言压着，不用 sudo 去改（`sudo -S` 传密码也会被 guardrail 拦，别绕）。
- 旧做法（已被用户否决）：`pmset displaysleepnow` 能压过 `PreventUserIdleDisplaySleep` 让 `IODisplayWrangler` 从 4=`USEABLE` 掉到 1=`None` 真黑屏，但会让机器睡眠，违背"一直醒着"，别再用。
- 错误语法：`get brightness of displays`（macOS 12 报 -2753/-2741）。

## HomeKit / HomePod 范围边界
米家云 API 与苹果 HomeKit 是两个生态，走米家这条路够不到 HomePod：
- Mac 上 HomePod 的 mDNS（`_airplay._tcp` / `_raop._tcp`）与蓝牙都扫不到；`~/Library/HomeKit/datastore*.sqlite` 加密，读不出配件。
- `shortcuts` 命令存在，但现成快捷指令里没有闹钟/睡眠项，没有可桥接的入口。
- 决策：闹钟让用户在 iPhone「家庭」App 或 Siri 里设一次每日重复，之后自动响；Agent 负责把房间收拾成全黑静音来配合。别在这条路上反复试。
- **HomePod 闹钟是 Siri/iCloud 生态，不走 HomeKit 协议**：Apple 官方文档只给两条路——对 HomePod 说"嘿 Siri，X 点叫我"，或 iPhone「家庭」App；快捷指令设不了，HomeKit 第三方 API 也碰不到。GitHub 搜 `homepod alarm` 零结果，`homekit alarm` 全是防盗报警器，无现成方案。别再查网页版/GitHub 绕行——苹果没有 Home 网页版（iCloud.com 无 Home），旧 Mac 上家庭 App 报"此 Mac 无法再查看此家庭，需要的软件与此 Mac 不兼容"是系统版本太老（macOS 12.7.6）所致。
- **iPad 自动化边界**：系统自带「快捷指令」能做定时/地点/插电/开 App 触发，调 iPad 亮度音量、控制 HomeKit 设备；但碰不到米家设备（米家不在 HomeKit）、也设不了 HomePod 闹钟。iPad 无 SSH，要像 Mac 那样被 Agent 远程驱动得装 a-Shell 之类且不适合常驻。
