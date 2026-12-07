---
name: remote-browser-cdp-ops
description: Use when driving a logged-in remote browser via CDP.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [cdp, browser, remote, gui, automation]
    related_skills: [api-credit-monitoring, account-signup-automation, mac-remote-file-curation]
---

# 在远端已登录的浏览器里操作页面

## When to Use

- 用户说「你能不能直接点」「用我电脑上的浏览器看看」「那个站我登过」。
- 要读只有登录态才看得到的数字：云控制台余额、创作者后台数据。
- 用户授权远程操作他的机器，同时要求不提取 cookie、不给密码。

范围是**读页面 + 定点操作**。不适用于批量导出账号数据、爬全站、代刷平台任务。

## 三条路，只有 CDP 能自动走完

| 路线 | 实际结果 |
|---|---|
| 读浏览器 cookie 库 | 要钥匙串解密（会弹窗，屏幕关着看不到）；而且全量 cookie 等于拿到所有账号的钥匙 |
| 系统级点击（osascript / System Events） | sshd 会话没有辅助功能权限，报 `-1728`；`launchctl asuser` 报 `Operation not permitted`，进不了图形会话 |
| CDP（远程调试端口） | 不需要辅助功能权限、不碰钥匙串；能读正文、定位元素、发输入、点按钮、回读验证 |
| agent-desktop（无障碍树驱动真实浏览器） | 用户给「终端」授权辅助功能后可用；**Cloudflare Turnstile 等人机验证只有真实浏览器能过**，headless/CDP 会被识别挡住。完整流程见 grlife-custom-firmware 技能下的 agent-desktop-real-browser 参考页 |

代价只有一个：浏览器要带 `--remote-debugging-port` 重启一次。标签页会保留，但**登录态不能假设全部保留**——重启后逐站验证：会话型登录（如腾讯云）常被踢回登录页要用户重登，持久型（如火山、neworld）一般还在。别因为「上次还在」就跳过验证直接报数字。

## 通道

1. 重启浏览器带调试端口。**必须拆成两条 ssh**，合成一条会 exit 1：
   - `ssh <host> 'killall "Microsoft Edge"; sleep 4'`
   - `ssh <host> 'open -a "Microsoft Edge" --args --remote-debugging-port=9222; sleep 12'`
   - 验证 `ssh <host> 'curl -s http://127.0.0.1:9222/json/version'` 有 JSON 才算起来。
2. 服务器侧转发：`ssh -f -N -L 9223:127.0.0.1:9222 <host>`。**别给这条命令追加远端 `sleep`**（`... <host> 'sleep 600'`）——`-f` 加远端命令会让调用一直等到命令结束，工具调用直接超时。也别用 `pkill -f '9223:127.0.0.1:9222'` 清旧隧道：模式会匹配到执行它的 shell 自己的命令行、把自己杀掉。从 agent 工具里建隧道最稳的是后台跑裸 `ssh -N -L ...`（不带 `-f`、不带远端命令）。
3. 客户端连 ws 时把 `webSocketDebuggerUrl` 里的 `127.0.0.1:9222` 换成 `9223`，并带 `suppress_origin=True`。少任一处都是握手失败，报错文案（`Connection refused` / Origin 被拒）指不出真正原因。
4. 转发会随网络抖动断。断了先看反向隧道还在不在（`ssh root@<host> 'ss -tln | grep 2222'`），隧道自愈后重建转发即可；**不要因为转发断了就重启浏览器**，那会白丢一次登录态。

## 填输入框

- **三击清空，不要用 Cmd+A**：`Input.dispatchKeyEvent` 带 `modifiers:4` 的 selectAll 在远端常无效，旧值留在框里，新值追加成 `13125413125444496496` 这种拼接串。可靠做法是 `Input.dispatchMouseEvent` 连发 `clickCount:3` 的按下/抬起，再覆盖输入。
- **`Input.insertText` 会静默吞字**：一次性塞 11 位手机号可能只落 10 位，页面不报错、按钮也不主动变灰。稳定写法是逐字符 `Input.dispatchKeyEvent`（`type:"char"`，每字符间隔约 0.08s）。
- **填完逐字比对读回值**，不要只比长度。不一致就整串重来，不要在残值上追加。
- **别填隐藏框**：同一页常有几个同 placeholder 的 `input`，先用 `filter(i=>i.offsetParent)` 收窄，再取第一个。填错一次页面不会有任何提示。

## 点按钮

- 坐标取 `getBoundingClientRect()` 的中心；用文字节点的估算位置会偏几十像素。
- 点之前用 `document.elementFromPoint(x, y)` 确认命中的就是目标元素，命中父容器说明坐标落在空白上。
- **按钮可能只绑 `onMouseDown`、没有 onClick**：读 `Object.keys(el).find(k=>k.startsWith('__reactProps$'))` 里的 `on*` 键即可看出。这种按钮发 `mouseReleased`/`click` 不会触发，要发 `mousePressed`，或直接调 props 里的 `onMouseDown`。
- **判死要拿网络证据**：`Network.enable` 之后点一次，抓 9 秒。**0 个请求 = 手势根本没生效**（被行为检测拦了），不是表单校验失败。此时不要在同一按钮上换十种点法，直接告诉用户这家网页端点不动、换站或让他手动登一次。

## 登录通道：先判后动

先读登录页结构（可见 `input` 的 placeholder + 正文里的「验证码 / 密码 / 扫码」字样），判断这条通道能不能走，再决定要不要动手：

**先确认登录态落在谁的会话里**：用户在他自己电脑浏览器登录，不会给容器/harness 浏览器写入登录态；扫码二维码也只在生成它的那个浏览器会话里生效。所以「我在电脑上登录好了你来拿」通常白等一轮——要读登录态数据时，要么用设备码/授权链接点确认（跟浏览器会话无关），要么按本技能的 CDP 流程在已授权的那个浏览器里重新登。别在不同步的两个会话之间反复找 cookie。

| 通道 | 判据 | 处理 |
|---|---|---|
| 手机号 + 短信验证码 | 有「获取验证码/发送验证码」+ 验证码输入框 | 能全自动走到发码，剩一步等用户念码 |
| 只有账号 + 密码 | 只有 `type=password`，没有验证码入口 | 停。密码不收，交给用户自己登一次 |
| 只有微信/第三方扫码 | 出现 `open.weixin.qq.com/connect/qrconnect` 之类 iframe | 停。截图发给用户也没用——他自己的手机扫不了自己屏幕上的码 |

发码前一句「接下来这条是 X 的验证码」，**一次只发一家**。几家短信同时到手机，用户分不清码对应哪家，回一句「全部」就卡死了。

## 登录后确认

读 `location.href` 和正文开头：还停在 `/login`、或正文是「扫码登录」「请输入验证码」，就是没进去。控制台登录成功的判据是 URL 离开登录域并且正文出现业务名词（「可用余额」「账单」「订阅」）。

## 安全边界

- 不全量导出 cookie、不读钥匙串、不改密码、不收密码。
- 只操作用户点名的站点和标签页，不顺手翻别的。
- 验证码只从用户口中拿，不猜、不落盘、不写进总结。
- 只有登录态才可见的账号数据，只报用户问的那几个数字。

## 参考

- `references/site-login-channels.md`：各家站点实测的登录通道与判死结论，动手前先看一眼。
- `references/humanized-cdp-ops.md`：用户要「每天做但别像机器」时的随机时刻调度 + CDP 拟人鼠标轨迹，及用户明确授权代登的处理。
- `scripts/cdp_form.py`：三击清空 + 逐字符输入 + 安全点击 + 网络抓包判死，直接复用别手写。
