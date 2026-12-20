---
name: smart-home-agent-control
category: ops
version: 1.0.0
author: hermes-agent
license: MIT
metadata:
  hermes:
    tags: [mijia, smart-home, agent, mcp]
    related_skills: [smart-home-agent-control]
description: "Use when 要控制米家或 HomePod 等智能家居设备（开灯、设闹钟）。米家登录态本机扫码搬运。"
---

# 智能家居接入 Agent（米家）

## When to Use
用户要 Agent 直接控制家里的米家设备（开灯/关灯/调亮度），或要把智能家居接入 Hermes/MCP。Apple 家（HomePod 闹钟、家庭 App）也归这本，见下面「Apple 家庭 App / HomePod」一节。

目标：让 Agent 在公网服务器上直接控制用户家的米家设备（开灯/关灯/调亮度）。走云端 API，不依赖家庭局域网。

## 选型
- 首选 `Do1e/mijia-api`（mijiaAPI）：Python 库 + CLI + MCP Server，走小米云端，按设备名控制（`device.on = True`、`device.brightness = 60`）。GPL-3.0。
- 不用 python-miio 本地协议——要服务器与设备同局域网，公网服务器够不着。
- Home Assistant + Xiaomi Miot Auto 那套重，只为开灯不必上。
- 接进 Hermes：`hermes mcp add` / `hermes mcp list` / `hermes mcp test <name>`。

## 登录（一次性，本机扫码，登录态可搬运）
认证态就是一个 `auth.json`，与机器无关：可在用户本机扫码后搬到服务器用，这是关键设计。
1. 构造 `mijiaAPI(auth_data_path=PATH)`。**参数名是 `auth_data_path`，不是 `auth_path`**——写错直接 `TypeError: unexpected keyword argument 'auth_path'`。
2. 拆两步，别直接 `login()`：
   - `data = api._get_qr_login_data()` 非阻塞拿二维码；返回 `{"refreshed": True}` 表示 token 仍有效，跳过扫码。
   - 用 `qrcode` 把 `data["loginUrl"]` 生成 PNG（`border=4, box_size=16` 之类，屏幕扫得清）。
   - `api._complete_qr_login(data)` 长轮询阻塞等扫码，成功后自动写 auth.json（默认 `~/.config/mijia-api/auth.json`）。
3. **二维码绝不发微信/IM 图片**——转码压缩后手机扫不出来（用户连扫两次失败）。在用户本机生成后直接 `open <png>` 弹到屏幕上扫。
4. 用户 Mac 扫码最省事：ssh 过去跑脚本、`open` 弹窗，用户手机米家 App 扫一扫确认。
5. 扫完把 auth.json scp 到服务器约定路径，服务器侧 MCP 指向它。

## 接进 Hermes（已验证走通的路子）
关键：**米家 API 必须直连**。服务器全局设了 `HTTPS_PROXY=127.0.0.1:7890`，MCP 子进程继承后列设备会卡死超时。所以别让 Hermes 用 `uvx` 直接拉带 `[mcp]` 的命令——它必然继承代理。用「专用 venv + 清代理包装脚本」：
1. 服务器建专用 venv，装 MCP 依赖（**装包才走代理**）：
   `uv venv /opt/data/apps/mijia-venv --python 3.12`
   `HTTPS_PROXY=http://127.0.0.1:7890 HTTP_PROXY=... ALL_PROXY=... uv pip install --python /opt/data/apps/mijia-venv/bin/python 'mijiaAPI[mcp]'`
   Linux 上 cryptography 有 wheel，装得上；Mac 上不行（见坑）。
2. 写包装脚本 `/opt/data/scripts/mijia_mcp.sh` 并 `chmod +x`，内部清代理再 exec：
   ```sh
   #!/bin/sh
   unset HTTPS_PROXY HTTP_PROXY ALL_PROXY https_proxy http_proxy all_proxy
   export NO_PROXY='*'
   exec /opt/data/apps/mijia-venv/bin/mijiaAPI mcp -p <本机凭据文件>.json
   ```
3. `hermes mcp add mijia --command /opt/data/scripts/mijia_mcp.sh --connect-timeout 60`，提示 `Enable all ... tools?` 回车全开（14 个）。
4. 验证：`hermes mcp list` 看 enabled、`hermes mcp test mijia` 看工具列表，再直连 `mijiaAPI -l` 列设备确认灯名。
5. **已开的会话要 `/reload-mcp`（或新开会话）才加载新工具**，否则 Agent 看不到米家工具；`mcp add` 自己的连通测试通过不代表当前会话能用。

常用工具：`list_devices` / `get_device_property` / `set_device_property(dev_name, prop_name, value)`（开关/亮度）/ `run_device_action` / `run_scene` / `run_speaker_command(prompt)`（小爱音箱执行自然语言）/ `login`+`login_status`（token 过期重扫）。

## 控制设备：先查 MIOT spec，别猜方法名
拿到设备和它的 `spec_type` 后，用这套真实接口，别照 README 猜方法名：
- `api.get_devices_list()` → 设备列表，含 `did` / `name` / `model` / `spec_type` / `isOnline`。
- `from mijiaAPI.devices import get_device_info`；`get_device_info(spec_type)` → 完整属性/动作表，每项带 `method.siid/piid/aiid`、`value-list`（含中文 desc）、`rw`。**要控制某属性前先查这里**，取值含义（如 mode 1=睡眠）都在 value-list 里。
- 读：`api.get_devices_prop([{'did':..,'siid':..,'piid':..}, ...])`；写：`api.set_devices_prop({'did':..,'siid':..,'piid':..,'value':..})`；动作：`api.run_action({'did':..,'siid':..,'aiid':..})`。
- 坑：库里**没有** `get_device_spec` / `get_properties` / `get_homes` / `get_devices_by_room`。猜这些名字会一路 AttributeError，白耗轮次。
- 坑：`get_device_info` 访问的 miot-spec.org 是国外站，**必须走代理**（`HTTPS_PROXY=http://127.0.0.1:7890` 等），否则 `GetDeviceInfoError`。这与米家 API 调用直连相反：查 spec 走代理，调设备直连，别混。
- 坑：`get_device_info(spec_type)` 要传**完整 urn**（如 `urn:miot-spec-v2:device:speaker:0000A015:xiaomi-x6a:1`），从 `get_devices_list()` 的 `spec_type` 字段原样取；传裸 model（如 `xiaomi.wifispeaker.x6a`）会报 `GetDeviceInfoError`。
- 坑：`get_devices_list()` 不返回房间字段，只有 `home_id`。用户要求"只看某个房间"时只能按设备名匹配，动手前先把该房间设备名清单跟用户确认，别把 home_id 当成房间。

## 场景脚本（晚安 / 全黑 / 离家等）
用户要"一句话触发一串设备动作"时，做成一个脚本，别临时手敲一串命令：
- **默认干跑，`--go` 才真下发**。契合用户全局"对外发送默认干跑"的偏好；先跑干跑版把每个动作打印给用户看，确认后再执行。
- 每个动作单独 try/except + 打印 `[干跑]/[完成]/[失败]/[跳过]`，设备离线就跳过，一个失败不要中断其余动作。
- 涉及服务器外的机器（如 Mac）时，脚本里 ssh 过去执行，保持同一套日志格式。
- Mac 调到全黑静音：**用系统自带命令，不装任何工具、零资源占用**。亮度键 `osascript -e 'tell application "System Events" to repeat 16 times' -e 'key code 107' -e 'end repeat'`（107=减，113=加）；静音 `osascript -e 'set volume with output muted'`，读音量 `osascript -e 'output volume of (get volume settings)'`，经 `ssh mac` 执行。别用 `get brightness of displays`（macOS 12 报 -2753/-2741），也别为调亮度/静音装 brightness 之类工具。
- 音箱/智能屏晚安：**降到低音量，不要静音**。用户唤醒时要听到回复，`mute=True` 会把应答一起掐掉。音量一般 `siid=2 piid=1`（见 reference）。
- 智能屏进睡眠：用户实测语音口令「睡眠模式」最准，`mijiaDevice(api,did=..).run_action("execute-text-directive", _in=["睡眠模式",1])`；X6A 标准 spec 没有屏幕睡眠/勿扰属性，只能走语音指令，「关闭屏幕」「勿扰模式」不如「睡眠模式」准。**别用 `api.run_speaker_command`**，底层类没这方法。
- Mac 晚安只降亮度 + 静音，**绝不锁屏、绝不睡眠、别用 `pmset displaysleepnow` 强制息屏**——用户明确要这台电脑一直醒着（小豆豆 Amphetamine 别关，系统「显示器关闭时允许系统休眠」别勾），机器睡了 SSH 隧道和签到 cron 就够不到。降亮度到最低即可。
- 属性下发用 `set_devices_prop(list)` 批量 + 单进程，别逐项调用、别为一步动作另起 python（详见 reference）。
- 完整设备码与晚安配方见 `references/device-control-and-scenes.md`。

## Apple 家庭 App / HomePod（没有 CLI，只能走 Mac 上的图形界面）
- HomePod 没本地 API/CLI：pyatv 只能读播放状态、调音量，设不了闹钟和计时器。HomePod 的闹钟只在「家庭」App 里管（macOS 15 家庭 App 打开 HomePod 卡片就有闹钟/计时器区块），或对 HomePod 喊 Siri。
- 家庭 App 无 AppleScript 字典，Shortcuts 里也没有设 HomePod 闹钟的动作，别绕这两条，直接驱动家庭 App 界面。
- 前提：Mac 的 Apple ID/iCloud 得先登录正常——HomeKit 数据走 iCloud 同步，没登录时 `~/Library/HomeKit` 是空的、家庭 App 看不到任何设备；登进去后要等几分钟数据才落下来。
- 坑：家庭 App 写「此 HomePod 和此 Mac 接入同一网络时，才可查看和管理闹钟」不一定真不同网。先核实同网段：`ssh mac 'ping -c1 woshi.local'`、`dns-sd -B _airplay._tcp local.`，对比 `ipconfig getifaddr en0`（家庭网 192.168.31.x）。**别去取 Mac 的 SSID 对账**：macOS 15 上 `wdutil info`（含 root）/`ipconfig getsummary en0`/`system_profiler SPAirPortDataType` 的 SSID 都是空的，白耗轮次。同网段仍报就重开家庭 App（`osascript -e 'tell application "Home" to quit'; open -a Home`）再看；重启后它回首页概览，要再点一次 HomePod 卡片才回到闹钟区。还不行就不是网络，是家庭 App 的判定问题（论坛说法：HomePod 放在默认房间会这样，换到具名房间可恢复，未在本机验证）——直接告诉用户卡在哪，别耗着。
- 闹钟参数（几点、只响一次还是每天重复）用户不会主动给：他说「你可以设闹钟了」就先回一句「几点、每天还是明天一次」，同时并行去验通道。
- 状态核实靠截图 + 视觉：`ssh mac 'screencapture -x /tmp/x.png'` 后 scp 回来读；不要猜界面。

## 环境
- 服务器 Linux（全局 Python 3.14，代理 127.0.0.1:7890）；米家专用 venv 是 Python 3.12：`/opt/data/apps/mijia-venv`，包装器 `/opt/data/scripts/mijia_mcp.sh`，登录态 `<本机凭据文件>.json`。装包走代理，调用直连。
- 用户 Mac：Intel x86_64 / macOS 12.7.6 / xuanbo / 无 brew / 系统 Python 3.9.6；`uv` 与 Python 3.12 已装在 `~/.local/bin`，7890 代理开着。Mac 上装包/克隆也必须带 7890 代理。
- `ssh mac` 走 127.0.0.1:2222。

## 坑
- **构造参数名 `auth_data_path`**：写 `auth_path` 直接 TypeError，别照 README 的 CLI `-p` 猜构造参数。
- **`[mcp]` extra 在 Intel Mac / macOS 12 装不上**：它拉 fastmcp→joserfc→cryptography，cryptography 51 走 maturin/cargo 源码编译，`MACOSX_DEPLOYMENT_TARGET=10.12` 下 cargo 失败（exit 101）。**只为扫码登录时别装 `[mcp]`**：`uv run --python 3.12 --with mijiaAPI --with qrcode --with pillow` 核心包秒装；MCP 只放服务器上跑。
- **扫码超时**：`_complete_qr_login` 长轮询会超时（超时报「超时，请重试」）；先把二维码弹到屏幕再起轮询，别先起轮询再慢慢找码。
- **二维码传输压缩**：IM 图片转码会破坏定位符；视觉模型误判「不是有效二维码」也不必信——标准库 qrcode 生成的就是有效的，问题在传输。
- **auth.json 含 token，按凭据处理**：落 600 权限文件，不进日志、不进聊天。
- **装包走代理、API 调用直连，必须分开**：全局 `HTTPS_PROXY` 设着时，米家 MCP 继承后代号调用超时。用包装脚本内部 `unset` 代理，别指望传 `--env 'HTTPS_PROXY='` 空值——空值会让 `hermes mcp add` 直接报 `Connection closed`，绕过不了继承。
- **`uvx`/`uv run --with` 在 `mcp add` 的连接超时窗口内装不完 `[mcp]` 依赖**：先把依赖预装进专用 venv，`--command` 直接指向 venv 里的可执行文件或包装脚本。
- **`mcp add` 有 y/N 确认提示**：非交互时用 stdin 喂 `y`（如 `<<< "y"`），否则配置不落盘。

## 验收状态（已全部验证通过）
- 用户 Mac 屏幕扫码成功，auth.json 从 Mac scp 到服务器 `<本机凭据文件>.json`（600 权限）。
- MCP 加入 Hermes，`hermes mcp list` 显示 mijia 14/14 工具 enabled，`hermes mcp test mijia` 连通。
- 服务器直连列出 40 个设备；`mijiaDevice(api, dev_name='床头灯')` 读到开关/亮度/色温/模式属性，控制能力齐全。
- 操作档案在 `/opt/data/workspace/06_Operations/米家设备接入Hermes.md`，已记 lore。
- token 约 30 天过期，过期后用 `login`/`login_status` 重新扫码；Mac 上 `~/.config/mijia-api/auth.json` 留有副本可重拷。
