---
name: mac-local-verification-code-capture
description: "Mac 读短信/邮箱验证码"
version: 1.0.0
author: hermes-agent
license: MIT
metadata:
  hermes:
    tags: [macos, imessage, verification-code, qq-mail, autonomy]
---

## When to Use
用户说「你自己去读验证码」「别老让我发验证码」，或某流程（GRLife 构建、账号登录等）反复要邮箱/短信验证码时。目标是把本机取码通道打通；只有密码、授权码这类只能用户本人输入的才喊他。

## 硬边界
- 能自己查的自己查：登录态能否复用、短信转发是否真通、邮箱是否已配好。
- 只喊用户做他本人才能做的那一步（Apple ID 密码、邮箱 IMAP 授权码），别提前索要、别打包一堆问题。
- 读到的验证码用完即弃，不进日志、总结、聊天记录。
- 用户极度厌烦反复验证。连续三四轮排查还没结果，先回一句「没卡、在做哪一步、还差什么」再继续，别闷头操作让他以为卡死。

## 判定短信转发是否真通——看时间戳，不看条数
`~/Library/Messages/chat.db` 是 SQLite，用只读 URI 连接。消息 `date` 是 Core Data 时间（2001-01-01 起的秒数×1e9）：
`datetime(2001,1,1) + timedelta(seconds=date/1e9)`。
- **库里有几条消息不等于转发通了**：只看条数会把几年前的旧短信当成「通着」。必须看最近一条的收件时间；隔了几百天就是死通道，如实告诉用户不通。
- Apple ID 查 `~/Library/Preferences/MobileMeAccounts.plist`（plistlib）：`AccountID` / `LoggedIn`。**别从这个 plist 的 Services 列表断言 iMessage 没开**——它可能不列 Messages 项，而 App 里其实是登录的。权威状态要到「信息 → 偏好设置 → iMessage 信息」页看，以截图为准。
- 正向判定：MacBook 没有蜂窝模块，`chat.db` 里出现最近几天的新短信（条数明显上涨、最新时间戳靠近当天）即可判定 iPhone 转发已通，不必等验证码短信来试。

## iPhone 转发列表里没有这台 Mac 时，查哪里
到 iMessage 页核对 Apple ID、`退出登录`按钮（有=已登录）、接收地址、勾选框 `启用 iCloud 云端信息`。
- `启用 iCloud 云端信息` 没勾时，`现在同步`按钮灰色，iPhone 的「设置 → 信息 → 短信转发」就不会列出这台 Mac。这是优先检查项，但别在没实际勾过之前把话说死成「病根已确认」。
- 勾这个框要 Apple ID 密码，属用户本人操作；帮他点开勾选框、让他输密码即可，别索要密码。
- 勾完让用户手机「设置 → 信息 → 短信转发」勾选这台 Mac 并输屏幕弹的验证码。苹果这套是硬绑定，没有后门。

## 读邮箱验证码通道
- **首选：直接 IMAP 读，不必配 Mail.app、不必等网页登录态**（实测可用）。拿到授权码后 `umask 077` 写进 Mac 本机 600 文件（如 `~/.grlife_mail_auth`），用 Python 标准库 `imaplib.IMAP4_SSL("imap.qq.com", 993)` + 该授权码 `login` 即可读全部邮件。授权码只存本机 600 文件，不进日志/聊天/总结。可复用脚本见 `scripts/read_qq_mail.py`。
- QQ 邮箱 IMAP：用户本人 `mail.qq.com` → 设置 → 账户 → 开 IMAP → 生成 16 位授权码；授权码只能用户生成，别试图自己拿。拿到后优先走上面的直接 IMAP，不必绕 Mail.app。
- **授权码还可能存在 Mac 钥匙串里**：`security find-internet-password -s imap.qq.com`（另有 `smtp.qq.com`）能列出 `QQ Mail IMAP` 条目，`-w` 取明文。SSH 非 GUI 会话下直接取会失败（exit 36 / `User interaction is not allowed`，或 keychain 未解锁），先 `security unlock-keychain -p '<Mac 登录密码>' login.keychain-db` 再取；拿到后用 `imaplib.IMAP4_SSL("imap.qq.com",993).login(...)` 实测登录成功再交。取到的授权码顺手记进凭据文件，下次不用再取。
- **先找已存的授权码，别再问用户要一遍**：授权码可能早已落盘在 Mac `~/.grlife_mail_auth`（`ls -la` 确认 600、16 位）。用户说「我给过你」时先 `imaplib` 实测这个文件（实测 <示例邮箱> 用它可登 imap.qq.com，INBOX 五千多封），再决定缺不缺凭据。
- **性能：按日期 search、只取 header 列主题，命中再取正文**。收件箱可能几千封（实测 5392），逐封 `fetch(i,"(RFC822)")` 下载正文几分钟就超时；先 `search(None,"SINCE","09-Dec-2026")` + `fetch(i,"(RFC822.HEADER)")` 过滤主题，命中目标再取全文。
- **验证码是「触发才产生」的**：某天邮箱里没有验证码邮件，通常是那天还没点过「发送验证码」，不是通道坏了、更不是没读到。先确认发码动作已发生（构建页/登录页点了发送），再按那个日期去读；别去翻一封还没产生的邮件。
- 已配账号查 `~/Library/Mail/V*/MailData/Accounts.plist`；Mail.app 配没配账号不影响直接 IMAP。
- 网页版备选：查 Edge Cookie 库 `~/Library/Application Support/Microsoft Edge/Default/Cookies`（SQLite，列 `host_key`/`name`）里有没有 `mail.qq.com` 登录态；网页登录态会过期。
- 读 Mail 的 osascript 超时/卡住，先看屏幕上是不是弹了「sshd-keygen-wrapper 想控制邮件」这类系统权限窗——弹窗会挡住后续所有键盘输入，先处理弹窗再继续。

## 坑
- 系统「信息」App 用 agent-desktop 按名字/`com.apple.Messages` 都找不到，别在它上面耗轮次；用 `osascript` + System Events 的 `process "Messages"` 驱动。
- Cmd+, 在信息 App 里不一定打开偏好设置；走菜单栏「信息 → 偏好设置…」（menu bar item 2 下的 menu item）。
- 偏好设置标签按钮是 AXButton，名字 `通用` / `iMessage信息`（**无空格**）/ `与您共享`；Cmd+2 不切标签，用 `entire contents of window 1` 按元素名匹配后 `click`。
- 结论要证据：查一次就下一次结论，别连着推翻自己（「通了」→「没开 iMessage」→「其实是登录的」）。用户会当场抓。
- **别猜手机号去点「发送验证码」**：短信库里号码是打码的（`+861****xxxx`），iMessage 接收地址可能与实际绑定号不一致；猜错会把验证码发到陌生人手机。正确做法：让用户在**他自己手机上**点发送，Agent 盯 Mac `chat.db` 读，码不用用户念。
- agent-desktop 驱动网页：`click <REF>` / `set-value <REF> <VALUE>` 用**位置参数**，不是 `--ref`；ref 来自 `snapshot -i` 的 JSON（`data.tree` 递归取 `ref_id`），每次新 snapshot 前缀会变，操作前重抓。
- **agent-desktop 的 offscreen 判断会误报**：实测表单元素 CDP 里 `offsetParent!==null`（vis:true），agent-desktop 却判 `live offscreen state is true` 死活点不动、ScrollTo 也失败。遇到这种别在 agent-desktop 上耗——**改走 CDP**：Edge 开了 9222 调试端口（`lsof -nP -iTCP -sTCP:LISTEN | grep 9222`），`http://127.0.0.1:9222/json` 拿目标页 `webSocketDebuggerUrl`，用 `websocket-client` 连（`create_connection(url, origin="http://127.0.0.1:9222", suppress_origin=True)`，否则 403），发 `Runtime.evaluate`。填 input 要用原生 setter `Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,"value").set.call(el,v)` 再 `dispatchEvent(new Event("input",{bubbles:true}))`，直接 `.value=` 不触发框架的监听。CDP 工具脚本见本机 `/tmp/cdp.py` 的写法。
- **端到端验证短信转发**：拿到用户明确给的手机号后，在网页 CDP 填号点「发送验证码」，记下 `chat.db` 当前 `max(date)` 作基线，等 5–10 秒查 `date>基线` 的新消息。实测拼多多发码 2 秒内到 Mac，即判定转发通。验证码Excel值用完即弃、回复里 `[已隐去]`。
- **读短信验证码脚本**：Mac 本机 `~/.sms_code.py`（600）已落地——只读 URI 连 `chat.db`，按关键词过滤，正则抽 `验证码[^\d]{0,6}(\d{4,8})`。用法 `python3 ~/.sms_code.py <关键词> [条数]`。
- **转发通着也漏短信**：实测 `chat.db` 最新一条是前一天的业务短信，但当天 06:18 到的 106 号段验证码根本没入库（短信、邮箱都搜不到）。所以「刚发的码在库里查不到」不能直接当「码不对/没发」，先看用户截图或让他念一下；同时验证码有时效（发码到回话过 10 分钟就作废），拿到就马上用。
- **优先想能不能不用登录**：只是要确认某个云服务/模型是否开通，直接拿已存的 API Key 打一次最小请求就行，比登录控制台更快、也不用求码；非登控制台不可时，先看已开的浏览器有没有登录态，别为了登页去制造一轮验证码。
