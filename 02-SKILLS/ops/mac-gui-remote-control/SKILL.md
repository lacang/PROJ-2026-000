---
name: mac-gui-remote-control
description: Use when 要通过 SSH 控制 Mac 桌面 App 的图形界面（点击、打字、切会话、截图取证）。
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [mac, ssh, gui, cgevent, swift, screencapture, electron]
---

# 从 SSH 驱动 Mac 桌面 App 的图形界面

## When to Use

- 用户要在 Mac 上操作某个原生 App（点按钮、输入文字、切会话），而人不在屏幕前
- 要验证桌面 App 装好后界面是否正常、能不能打字发送
- 截图取证判断「他到底点没点」「页面停在哪一步」

## 为什么不用 osascript / cliclick / pyobjc

- `osascript ... tell System Events to click at {x,y}` 在辅助功能未授权时报错（-25200 / -1728），`keystroke` 同样卡权限；授权还得用户本人点一次。
- 这台 Mac 没有 `brew`、没有 `cliclick`，系统 python 里没有 `Quartz`（pyobjc）。别先试着装工具。
- **可用路子**：写 Swift 用 CoreGraphics 的 `CGEventPost(.cghidEventTap)` 在 HID 层发鼠标/键盘事件，从 ssh 直接运作，实测不需要辅助功能授权。见 `scripts/cgevent_helper.swift`。

## 开工前先判：有没有命令行入口，别上来就点 GUI

用户说「用命令行控制这个软件」时，先找 App 自带的 CLI，不要先搭 CGEvent 坐标点击。Electron/Harness 类桌面端常把 CLI 和配套 node 打进 bundle：

```bash
ls "<App>.app/Contents/Resources/runtime/cli/bin/"   # dsh 入口形如 cli/bin/dsh
ls "<App>.app/Contents/Resources/runtime/bin/node"    # 用自带 node 调它
"$NODE" "$DSH" --help
```

找到就用命令行派活/读结果，比模拟键盘干净，也不用管焦点、窗口遮挡和丢字符。**找到入口文件只证明 CLI 存在，不等于它能控制当前这个 GUI 会话**：必须实跑 `--help` 和一次真实任务验证，没验证前别对用户说「命令行能控制」。CLI 报错或连不上再退回下面的 GUI 坐标法。

**dsh 的 `--profile` 是隔离的会话与配置**：GUI 用那个 profile（如 `desktop`，key 配好、能正常回话），`--profile headless` 是另一套 profile + 另一份 key + 另一条会话历史。用 headless 跑通任务只证明「CLI 能派活」，它驱动的不是屏幕上那个窗口、也读不到 GUI 里的对话。用户问「能用命令行控制这个软件吗」时先讲清这个区别，别拿 headless 的成功当「控制了桌面端那个会话」。headless 默认读官方 key，余额不足会报 QUOTA、要独立配 provider 才能跑，但用户若只关心桌面 app 正常回话，就别去折腾 headless 的 key。

另外，无论走 CLI 还是 GUI，都得先能 `ssh mac`；隧道断了的判据和处理见 `mac-remote-file-curation`。

## 流程（顺序别改）

1. `ssh mac 'osascript -e "tell application \"<App>\" to activate"'` 把窗口提到最前。
2. 截图：`ssh mac 'screencapture -x /tmp/s.png'`，scp 回来用 vision 看，确认窗口、按钮、输入框的**像素**坐标。
3. 坐标换算：这台 Mac 截图 2560×1600 是 Retina 2×，逻辑坐标 1280×800。`CGEvent` 用逻辑坐标 → vision 给的像素坐标**除以 2**。（`osascript -e 'tell application "Finder" to get bounds of window of desktop'` 可拿逻辑边界核对。）
4. 编译一次性 helper（Mac 自带 `xcrun swiftc`）：

   ```bash
   scp cgevent_helper.swift mac:/tmp/
   ssh mac 'xcrun swiftc /tmp/cgevent_helper.swift -o /tmp/clicker'
   ```

5. 点击 + 打字，分两步调用，中间留 `sleep 0.5`：

   ```bash
   ssh mac '/tmp/clicker click 780 723; sleep 0.5; /tmp/clicker type "文本"'
   ```

6. 再截图 scp 回来 vision 核实文字**真的进了输入框**——点完立刻打字会丢头几个字符（焦点没落稳），必须看结果，不能假设成功。

## 坑

- **Electron App 的输入框 AX 读不到**：`entire contents of window` 只返回几个元素、没有 AXTextField/AXTextArea。别指望遍历辅助功能树找输入框，一律按截图坐标准确点击。
- **打完的测试文字要清掉，不要发送**：验证完用 `/tmp/clicker cmdA` + `/tmp/clicker delete`（Delete 虚拟键 51）清空，再截图确认只剩占位提示。测试文字误发会真的给 App 派活、烧 token。键位：Cmd+A = 键 0 + `.maskCommand`，Delete = 51，Return = 36。
- **崩溃弹窗会挡住新窗口**：重启 App 前 `pkill -9 -f "<App>.app/Contents/MacOS"`，确认进程数为 0 再 `open -a`，否则老实例/弹窗把新窗口挡在后面，截图只看到弹窗。
- `screencapture` 需要 `sshd-keygen-wrapper` 已有「屏幕录制」权限；能拍到桌面却读不到窗口内容时先查这项。
- `swift -e` 不支持多行（报 `unknown argument: '-e'`），必须写 `.swift` 文件再 `xcrun swiftc` 编译或 `swift file.swift`。
- 跑完删掉 Mac 上的 `/tmp/clicker`、`/tmp/*.swift` 临时文件，不留垃圾。

## 已验证

对 dsh 桌面 App（Electron）实测成功：激活窗口、按截图坐标点击输入框、键入字符串并 vision 确认落入输入框、Cmd+A + Delete 清空无残留。
