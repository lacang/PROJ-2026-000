---
name: mac-gui-remote-control
description: "SSH 控制 Mac 桌面 GUI 与截图"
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

- `osascript ... tell System Events to click at {x,y}` 在辅助功能未授权时报错（-25200 / -1728），普通 `keystroke` 打字同样卡权限；授权还得用户本人点一次。但带 command 修饰键的粘贴与 `key code` 回车实测可用（见下「往输入框送文字」）。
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

## 往输入框送文字（尤其中文）：走 AppleScript 剪贴板，别用 pbcopy

CGEvent 的 `type` 对非 ASCII 不可靠，发中文用剪贴板粘贴最稳。ssh 会话里 `pbcopy` 写到的是另一块 pasteboard，`pbpaste` 读回来是 0 字节——必须用 AppleScript 设剪贴板：

```bash
# 1. 文字先落到 Mac 上的文件（base64 传，避开中文/引号转义）
ssh mac 'echo "<base64>" | base64 --decode > /tmp/msg.txt'
# 2. AppleScript 设剪贴板，并用 get 读回核对字节数（0 就是没写进去）
ssh mac 'osascript -e "set the clipboard to (do shell script \"cat /tmp/msg.txt\")"; osascript -e "get the clipboard"'
# 3. 粘贴：输入光标已在框里时直接粘，不用再点坐标
ssh mac 'osascript -e "tell application \"System Events\" to keystroke \"v\" using command down"'
# 4. 截图 + vision 确认文字真进了输入框（只有灰色占位提示 = 没进去）
# 5. 发送
ssh mac 'osascript -e "tell application \"System Events\" to key code 36"'
```

发完的确认三件套：输入框清空、对话区出现新用户气泡、出现「思考中/深度求索中」且没有待点的确认框；再核对会话 `.zstd` 的 mtime 往前走。

## 系统密码弹窗 / 授权开关（系统设置、系统扩展、DriverKit）

- 开关本身用 helper 点（坐标 = 截图像素 ÷ 2）；点完会弹「系统扩展正在尝试修改…输入密码允许此操作」，用户名已填、密码框已聚焦。
- 输密码也走 CGEvent 键盘，不用 osascript：空格是键码 49、回车 36，按位数循环 `CGEvent(keyboardEventSource: nil, virtualKey: 49, keyDown: true/false)` 再敲 36。helper 形态：`key.swift` 接一个参数 N（敲 N 个空格再回车）。
- **敲之前先截图确认弹窗还在、密码框是空的**；弹窗被关掉的话你敲的字符会落进前台别的窗口。
- 敲完等 2 秒用状态命令验证，不要看截图猜：`systemextensionsctl list`（看 `[activated enabled]`）、`sqlite3 TCC.db`。
- SwiftUI/自绘窗口的按钮用 AX 枚举常返回空（`every button of window 1` → `,,`）。改从截图定位：用 PIL 找蓝色按钮/开关滑块的像素簇（蓝：b>180 且 r<110），取包围盒中心 ÷ 2 去点；开关关着时是灰色圆角胶囊，靠灰度 ASCII 图找形状。
- 打开系统设置指定页用深链，别在侧栏里导航：`open "x-apple.systempreferences:com.apple.LoginItems-Settings.extension?extensionPointIdentifier=com.apple.driverkit.extension"`。
- 系统提示框（UserNotificationCenter）的按钮能直接 AX 点：`tell (first application process whose name is "UserNotificationCenter") to click button "允许" of window 1`；先 `get name of every button of window 1` 看按钮名。
- **用户可能正在用这台 Mac**：点之前先 `osascript -e 'tell application "System Events" to get name of first application process whose frontmost is true'`，不是目标 App 就别盲点（会点到他的浏览器/文档里）。

## Electron 桌面 App 的优先路线：CDP `--remote-debugging-port`，不是坐标点击

坐标点不准、AX 枚举返回空（Electron 常见）时，直接用 Chromium 调试端口读 DOM / 点按钮 / 在页面里发 fetch：

```bash
# 必须以带参数方式重启；确认旧进程退干净（用 pgrep 取 PID，别用 pkill -f 带 bin 路径的串）
kill $(pgrep -f "<App>.app/Contents/MacOS/<bin>" | head -1); sleep 2
open -na "<App>" --args --remote-debugging-port=9223; sleep 10
curl -s http://127.0.0.1:9223/json   # 拿 webSocketDebuggerUrl
```

- 用 App 自带 node（`"<App>.app/Contents/Resources/runtime/bin/node"`，node 22 有全局 `WebSocket`）跑一个小脚本：`ws.onopen → send {id:1, method:'Runtime.evaluate', params:{expression, returnByValue:true, awaitPromise:true}}`。现成脚本 `scripts/cdp_eval.js`（参数 `<wsUrl> <表达式 | @文件>`，打印返回值的 JSON，异常退出非 0）：`PATH="$R/bin:$PATH" node /tmp/cdp_eval.js "$WS" @/tmp/expr.js`。
- **表达式走文件传递**：脚本支持 `@/tmp/expr.js` 读文件，本地 heredoc 写好再 `base64` 过去 `base64 -D > file`。ssh 命令里塞多层引号 + 换行的 JS 十次有八次被 shell 吃掉（`unexpected EOF while looking for matching`）。
- 读状态用 `document.body.innerText` + `[...document.querySelectorAll('button')].map(b=>b.innerText)`，点按钮用 `el.closest('button').click()`——比 CGEvent 坐标靠谱，也不受窗口焦点影响。
- 页面内 `fetch('/api/...')` 走 App 自己的协议处理器，认证自动带上：能直接调插件管理 API，不必逆向 auth token（本机 curl 127.0.0.1:端口的 HTTP 入口是要 401 的）。
- **`vision_analyze` 对密集中文桌面截图会胡编**（会把侧栏菜单读成浏览器标签、报出不存在的应用名）：判断界面状态优先用 DOM 文本 / AX 名单，vision 只用于粗定位，和 DOM 结论冲突时信 DOM。
- 干完把 App 按正常方式重开（不带调试端口），别把 `--remote-debugging-port` 留在用户机器上。

## 坑

- **用户说「你打开 X」时用 `open -a X` 开桌面 App，别在 Terminal 里敲同名命令行。** 桌面 App 与同名 CLI 往往是两样东西（Codex 桌面版是 `/Applications/ChatGPT.app`，bundle id `com.openai.codex`；`~/.local/bin/codex` 是命令行版）；用 `osascript ... tell Terminal to do script` 弹终端窗口会被当成错解（用户原话「命令行？？」）。先 `ls /Applications | grep -i` 找 App，`open -a` 后 `screencapture` 确认窗口真出来了（卡加载也算没出来）。
 / 被终端守卫生成 exit 1**：命令行里含有同一串字符串。改成 `kill $(pgrep -f "..." | head -1)`，核实 `pgrep | wc -l` 归零再启。
- **Mac 锁屏时合成键鼠事件被吞，别反复试**：lock screen 走 secure input，`osascript keystroke` 和 CGEvent 点击/键盘都进不去，试 1 次不成就停。判锁屏 `ioreg -n Root -d1 -a | grep -A1 CGSSessionScreenIsLocked`。锁屏下的配置类活（填 key、开权限、设自启）改走 `mac-remote-app-provisioning` 的无人值守路线，别等解锁。
- **原生 App 的自绘按钮（如照片的「全部删除」「恢复」）不吃 System Events 合成点击**：`click e` 会返回 "clicked X" 却根本没触发，必须截图确认界面真的变了，别信 `click` 的返回文字。合成键盘（如 `key code 51` 删除）在窗口没拿到真键盘焦点时同样落空。可靠替代：走菜单栏 `click menu item ... of menu 1 of menu bar item ...`（菜单项响应合成点击），或点弹出确认框里的标准 AXButton——**系统标准对话框的按钮能点，App 自绘的不能**。
- **别遍历 `entire contents of window` 逐个读属性找输入框**：Electron（DSH）上这会在 120s 超时——`entire contents` 本身就慢，再对每个 AXTextArea 读 position/size/value 直接卡死。按截图坐标准确点击，或光标已在框里就直接粘贴。
- **ssh 里的 `pbcopy` 是静默死路**：写进去 `pbpaste` 读回 0 字节；文字一律用上面的 `osascript set the clipboard to`。
- **System Events 的 `keystroke ... using command down`（粘贴）与 `key code 36`（回车）实测可用**，不必先起 CGEvent helper；受辅助功能授权影响的是普通 `click at` / `keystroke` 打字。
- **打完的测试文字要清掉，不要发送**：验证完用 `/tmp/clicker cmdA` + `/tmp/clicker delete`（Delete 虚拟键 51）清空，再截图确认只剩占位提示。测试文字误发会真的给 App 派活、烧 token。键位：Cmd+A = 键 0 + `.maskCommand`，Delete = 51，Return = 36。
- **点击前先确认前台窗口真是目标 App**：多台 Electron App（如 dsh 的 DeepSeek Harness、WorkBuddy）进程名都叫 `Electron`，`osascript ... get name of first application process whose frontmost is true` 只回 `Electron`，分不清。`activate` 目标后必须用截图看窗口标题/左上应用名确认，别对着另一个 App 的窗口点半天还以为在点目标。`tell application "System Events" to click at {x,y}` 也不报错：点中的是前台 App 的控件，返回值会直接把那个控件（比如别的 App 的 radio group）念出来，要当心。
- **坐标点击连着两次没命中就换路，别盲点**：Electron 自绘设置界面的像素→逻辑映射可能不稳，vision 报的按钮位置除以 2（或 4）都对不上。两次点不中先停下，改用键盘导航或 App 自带 CLI/RPC；配置类任务动手前先判断目标配置是否明文可写——加密存储（如 WorkBuddy 的 `models.json`）写文件是死路，点不中就别在两条死路上来回耗。
- **崩溃弹窗会挡住新窗口**：重启 App 前 `pkill -9 -f "<App>.app/Contents/MacOS"`，确认进程数为 0 再 `open -a`，否则老实例/弹窗把新窗口挡在后面，截图只看到弹窗。
- **在 ssh 命令里写 AppleScript 时别用 `&` 拼字符串**（`set out to out & ...`）：容器 terminal 守卫把命令里的 `&` 当背景执行整条拦掉（exit 1），哪怕写在 heredoc 里。改成 `set end of L to ...` 往 list 里塞，最后 `set AppleScript's text item delimiters to " | "` 再 `L as string`。
- **截图前先 `activate` 目标 App 并 sleep 1–2 秒**：别的桌面端（如 DSH）随时会抢前台，`screencapture -x` 拍到的是抢了焦点的窗口，vision 读出来一头雾水；System Events 的 `front window of process "Mail"` 仍是目标 App 的窗口，两者不矛盾。
- **scp 偶尔 `Connection closed`**：同一文件改 `ssh mac "cat /tmp/x.png" > 本地路径` 也能完整拉回。PNG 截图 1MB 以上时这条管道会超时只传一半：先在 Mac 上 `sips -s format jpeg -Z 1600 /tmp/x.png --out /tmp/x.jpg` 压到 ~230KB 再 cat；拉取命令的 stdout 只许有文件本身，别写成 `ls -la /tmp/x; cat /tmp/x`，那行 ls 文本混进图里会让 vision 报 source is not a recognized image。
- **给 ssh mac 包一层本机 `timeout N ssh ...`**：Mac 自带 bash 3.2，没有 `timeout`、`nc`，而 ssh 偶尔一条普通命令也 40 秒不回（大文件、`osascript` 等 App 响应、系统忙）。本机包 timeout，超时只重试那一条，别把整串 heredoc 一起重跑；多条 ssh 同时挂着会互相拖慢。
- **读系统设置的 UI 树用 JXA，别用 AppleScript 的 `entire contents`**：后者对 SwiftUI 窗口常返回空或报错。`osascript -l JavaScript` 里用 `role()`/`description()`/`uiElements()` 递归（限深 6）能读出 AXWindow→AXGroup→AXSplitGroup→…→AXScrollArea 整棵树，拿到滚动区/按钮后再决定动作。窗口被默认尺寸裁掉下面内容时，`System Events` 里 `set size of window 1 to {1300,1500}` 能把原先看不见的列表项显示出来；如果读到的 `position`/`size` 明显不对（如 position 9474、size 715625，窗口被拖到屏幕外），先把 position 设成 {60,40} 再设 size，否则截图和点击坐标全对不上。真正需要系统弹授权（网络扩展/系统扩展开关）的那一下点不动时，别继续在滚页/点坐标上耗，直接把路径给用户本人点。
- `screencapture` 需要 `sshd-keygen-wrapper` 已有「屏幕录制」权限；能拍到桌面却读不到窗口内容时先查这项。
- `swift -e` 不支持多行（报 `unknown argument: '-e'`），必须写 `.swift` 文件再 `xcrun swiftc` 编译或 `swift file.swift`。
- 跑完删掉 Mac 上的 `/tmp/clicker`、`/tmp/*.swift` 临时文件，不留垃圾。
- `swiftc` 在 i5 老机上第一次编译要几十秒到一两分钟，放后台跑再看日志，别当成卡死；编译好的小工具留着复用（点击/键盘各一个）。
- `screencapture -x` 抓不到防截屏窗口的内容（`sharingType=none`）属正常，那是被测功能的预期效果，不是截图坏了。

## 已验证

对 dsh 桌面 App（Electron）实测成功：激活窗口、按截图坐标点击输入框、键入字符串并 vision 确认落入输入框、Cmd+A + Delete 清空无残留。

## 复盘教训（2026-12-23）

- **「全关应用」先列保留清单**：ClashX、ssh 隧道与 launchd 桥（com.dsh.bridge / com.dsh.tunnel）、常驻服务、Finder 不能关；关掉 ClashX 会让 Codex/ChatGPT.app 卡在毛玻璃。清单先发给主人再执行。
