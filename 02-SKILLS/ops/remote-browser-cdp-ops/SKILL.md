---
name: remote-browser-cdp-ops
description: "通过 CDP 驱动已登录远程浏览器"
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
   - 判断隧道/调试端口是否真通，用 `cdp.pages()` 能否返回页面列表，别用 `ss`/`lsof` 看端口——受限用户（如 hermes）的 `ss` 可能看不到别的命名空间的监听 socket，`ss` 报 DOWN 而 CDP 实际能读到标签是常态。
4. 转发会随网络抖动断。断了先看反向隧道还在不在（`ssh root@<host> 'ss -tln | grep 2222'`），隧道自愈后重建转发即可；**不要因为转发断了就重启浏览器**，那会白丢一次登录态。
5. 目标机睡眠等于整条链路断：CDP 调试端口和反向隧道都在那台机器上，它一睡 `ssh` 报 `Connection timed out during banner exchange`、CDP 调用抛 `WebSocketTimeoutException`。排查先 `pmset -g assertions | grep -iE 'PreventSystemSleep|caffeinate|amphetamine'` 看防睡眠断言是否还在，别急着改电源设置或再加防睡眠进程——常驻 `caffeinate -dimsu` 或 Amphetamine 往往已在保底。用户要求机器常醒时，自动化里不要发 `pmset displaysleepnow` 强制息屏。

## 定时/日常自动化：用自有浏览器，别占用用户的 Mac 浏览器

一次性读数（查余额、看控制台、扫码登录）才借用户的浏览器；**每天自跑的签到/巡检一律放自有浏览器**——别把定时任务跑在他 Mac 的 Edge + 调试端口上，那会碰他的标签页、登录态和系统代理设置，而且用户明确反感（「这个破活，别放我浏览器上，你自己不是有浏览器吗」）。

- 容器自带 Chrome for Testing：`ls /opt/hermes/tools/chromium-*`（如 `chromium-1254/chrome-linux64/chrome`，版本目录会换，现找）。无窗口起法：`--headless=new --no-sandbox --disable-gpu --user-data-dir=/opt/data/state/<站点>-chrome --remote-debugging-port=9333`，用 `subprocess.Popen(..., start_new_session=True)` 常驻；cookie/登录态落在 user-data-dir，登录一次长期复用。
- **不要改共享的 `cdp.py`**（它绑死 9223→Mac）；另写 `local_cdp.py`（BASE=`http://127.0.0.1:9333`，`pick()` 直接用 `webSocketDebuggerUrl`、不做 9222→9223 替换），任务脚本 `import local_cdp as cdp`。ensure 函数改成「探 9333，不在就拉起本机 Chrome」。
- 登录：neworld.tv 账密直登（凭据在 `.credentials.md`），首次直接过、无验证码；登录页的图形验证码 input 默认隐藏，只在失败后才出现（`offsetHeight==0` 就不要去填它）。
- 坑：**`--headless=new` 能登录、能读正文，但 Cloudflare Turnstile 只注入 hidden input、不生成 iframe，token 永远为空**——`typeof window.turnstile === 'object'` 也照样（实测 `#checkin-turnstile` 里只有空的 `div`+`input`，等多久都不出）。换真实 UA 去掉 HeadlessChrome 也不行。要过 Turnstile 得用带显示的 Chromium：宿主机有 `/usr/bin/Xvfb` 和 `/usr/bin/chromium-browser`，`Xvfb :77 -screen 0 1280x900x24` + `DISPLAY=:77 chromium-browser --no-sandbox --user-data-dir=... --remote-debugging-port=9333`，容器里 `ssh -N -L 9333:127.0.0.1:9333 root@<host>` 转发后再连 9333。这条有头路线尚未做完整签到端到端验证，切过去后先 `--dry`/单步跑一次再交给 cron。
- 清自己起的浏览器按 PID 或 `pgrep ... | xargs kill`，别 `pkill -f "chromium-1254/..."`——模式会匹配到执行它的 shell 自己的命令行，整条命令被信号 15 打断；非要 pkill 就写带括号的正则（`chromium-125[4]`）。

## 跨域 iframe/OOPIF 表单：直接拿子帧的 DOM

当表单位于跨域 iframe（例如 Apple 的 `appleid.apple.com/widget/account/`）：

- 先看父页 CDP `Page.getFrameTree()` 的 `childFrames`；有子帧就把 `frame.id` 交给 `Page.createIsolatedWorld(frameId=..., worldName="hermes")`，拿 `executionContextId`，之后所有 `Runtime.evaluate` 都带这个 `contextId`。这样能在子帧里读 `document.body.innerText`、列 input/select、读写值，不用靠坐标也不依赖恒为 null 的 `contentDocument`。
- 子帧一旦导航/重载（页面自身刷新，或代理节点抖动导致加载失败后重挂），旧 context 会销毁，`Runtime.evaluate` 报 `Cannot find context with specified id`，之前填的字段也会被清空。先 `Network.enable` 抓一轮失败请求（`ERR_CONNECTION_RESET` 等）确认是线路抖动还是页面逻辑；换稳定出口后重新 `Page.getFrameTree()` + `Page.createIsolatedWorld()`，从头重填，并在提交前回读每个字段值确认没被重置。
- 重载可能是异步晚到的：拿到新 context 后先等页面稳定再填；关键 select（国家/地区）在提交前必须再核一次值。
- `Page.getFrameTree()` 列不出子帧时（取决于站点/进程模型），才退回父页 iframe rect 的截图法（见下文二维码段）。

## 开标签读页面（复用已登录会话）

要在同一个已登录的浏览器里查多个页面，别重启浏览器，直接开新标签——新标签继承该浏览器 cookie，登录态跟着走：

- 开标签：`urllib.request.Request('http://127.0.0.1:9223/json/new?'+quote(url), method='PUT')`，返回 `id` 与 `webSocketDebuggerUrl`。**必须 PUT**，GET 会被拒。
- 读正文：连 ws（`suppress_origin=True`）发 `Runtime.evaluate`，`expression` 用 `document.title + '|||' + location.href + '|||' + document.body.innerText.slice(0,3000)`，取 `result.result.value`。
- 触发懒加载：读之前连发几次 `window.scrollBy(0,1200)` 并 sleep，商品流/列表多是滚动才渲染。
- 收尾：`GET http://127.0.0.1:9223/json/close/<id>` 关掉测试标签，别在用户浏览器里留一堆空标签。
- 报数字前先验登录态：跳到 `/login`、或正文出现「请登录 / 扫码登录 / 加载中」就是 SPA 空壳，返回 200 也没数据。
- **常驻/不关的标签页 DOM 会停在旧状态**：定时 CDP 任务复用的标签页，正文和按钮可能还是上一次执行留下的（昨天显示「已签到」，今天其实没签）。读状态、判按钮前先 `Page.reload({"ignoreCache":true})` 并 sleep 数秒，再重读。
- **成功判定别只看一个可能异步滞后的状态字段**（如「上次签到时间」）：点完立刻读它常常还是旧值，脚本会误报失败。要认操作当场返回的证据（「签到获得 XXX 流量」之类文本、按钮变成「已签到/已领取」），状态字段只作辅助。判按钮文字用前缀/包含，别用严格等于——状态标签会追加后缀（「已签到 (领取流量)」）。
- **点完主按钮要查有没有弹验证框，别直接读结果文本**：站点加人机验证时，点「签到/提交」不报错、只是弹出一个 `.modal`（如 `#captcha-dialog`「安全验证」），里面确认按钮开头几秒 `disabled=true`。此时立刻读正文拿不到任何结果文案，脚本会一直报「点击后状态未变/存疑」，定时任务每小时重试、刷一堆失败告警。判据：点完读可见 `.modal` 文本 + 确认按钮 `disabled` + `document.querySelectorAll('iframe')`。**人机验证不是停手理由**（用户立的规矩：验证码/短信/邮箱码自己过，只有限流、封号、判刷屏才停手）——先按 `references/humanized-cdp-ops.md` 里的流程等验证组件就绪再点确认，别急着重试或把任务 pause 掉。

## 人机验证加载不出来：先查代理，不要先换验证方式

Cloudflare Turnstile 的脚本从 `challenges.cloudflare.com` 加载。页面点主按钮后弹出「安全验证」但组件空白、`typeof window.turnstile === 'undefined'`、`#checkin-turnstile` 里只有空 div 无 iframe，多半不是站点改版，而是**那台 Mac 的系统代理（ClashX 7890）把这个域名路由到了不通的策略组**。

判据（在目标机跑，两条对照）：

- `curl -s -o /dev/null -w '%{http_code} %{time_connect}\n' --max-time 8 https://challenges.cloudflare.com/turnstile/v0/api.js`（走系统代理）→ `000` 且 `time_connect≈0`
- `curl --noproxy '*' ...`（直连）→ `302/200`，说明是代理问题不是墙

修法：把 `challenges.cloudflare.com` 加进 macOS 系统代理旁路域名，而不是改 ClashX 订阅 yaml（ClashX 会把它覆盖回滚）：

```bash
# 先读现有列表照抄，保留原有每条
networksetup -getproxybypassdomains Wi-Fi
printf '%s\n' "<mac密码>" | sudo -S networksetup -setproxybypassdomains Wi-Fi \
  "192.168.0.0/16" "10.0.0.0/8" "172.16.0.0/12" "127.0.0.1" "localhost" "*.local" \
  "timestamp.apple.com" "sequoia.apple.com" "seed-sequoia.siri.apple.com" "challenges.cloudflare.com"
curl -s -o /dev/null -w '%{http_code}\n' --max-time 8 https://challenges.cloudflare.com/turnstile/v0/api.js   # 应为 302
```

改完要 `Page.reload({"ignoreCache":true})` 再验 `typeof window.turnstile === 'object'`——旧标签页里脚本失败已被缓存，不刷新还是 undefined。

排查节点只读别改全局：ClashX 的 external-controller 是 `127.0.0.1:9090`，secret 用 `defaults read com.west2online.ClashX api-secret` 读；`GET /proxies` 看各策略组当前 `now`，`GET /proxies/<urlencoded 节点名>/delay?timeout=5000&url=https://...` 只测速不切流。确实要临时切 `🔰 节点选择` 时先记下原 `now`，`PUT /proxies/<urlencoded 组名>` 送 `{"name":"<节点>"}`，结束后必须 PUT 回原值——切全局节点会影响他整机所有流量。

- **页面那个「Cloudflare Turnstile 加载失败？切换到 hCaptcha」链接（`#switch-to-turnstile`）只是备胎**：切过去会渲染 hCaptcha 并弹人工图题（如「点击与同列其他对象不同的对象」「找出移动方式不同的图标」的 4×4 网格动图），静态截图和 vision 都判不准。别把它当自动过关路线；正路是修通 Turnstile 让 token 自动生成（实测 20–30 秒出 `cf-turnstile-response`）。
- 验证 token 到没到的判据是 `input[name=cf-turnstile-response]` 的 `value.length` 与 `#captcha-submit` 的 `disabled`。token 到了按钮才可用；鼠标点「确认签到」有时弹窗没关，补一次 JS 直点（`b.click()`）即可，别重复跑整个流程。
- 定时任务复用的标签页还常带上次的失败状态（「请再试一次 ⚠️」），先 reload 再操作。

## 填输入框

- **三击清空，不要用 Cmd+A**：`Input.dispatchKeyEvent` 带 `modifiers:4` 的 selectAll 在远端常无效，旧值留在框里，新值追加成 `13125413125444496496` 这种拼接串。可靠做法是 `Input.dispatchMouseEvent` 连发 `clickCount:3` 的按下/抬起，再覆盖输入。
- **`Input.insertText` 会静默吞字**：一次性塞 11 位手机号可能只落 10 位，页面不报错、按钮也不主动变灰。稳定写法是逐字符 `Input.dispatchKeyEvent`（`type:"char"`，每字符间隔约 0.08s）。
- **填完逐字比对读回值**，不要只比长度。不一致就整串重来，不要在残值上追加。
- **别填隐藏框**：同一页常有几个同 placeholder 的 `input`，先用 `filter(i=>i.offsetParent)` 收窄，再取第一个。填错一次页面不会有任何提示。

## 点按钮

- 坐标取 `getBoundingClientRect()` 的中心；用文字节点的估算位置会偏几十像素。
- 点之前用 `document.elementFromPoint(x, y)` 确认命中的就是目标元素，命中父容器说明坐标落在空白上。
- **同名文字多个元素时按文字点会点错**：`click_text` 命中第一个匹配，而页面顶部导航（如「登录」路径）常与表单提交按钮同文字，结果点到导航条、提交根本没发生。用表单 action 容器 / 按钮 class（如 `accsys-tp-btn--primary`）或 rect 位置区分，点完用 `elementFromPoint` + 「是否离开登录页」验证，别只看「点了」。
- **截图和 DOM 会打架，以 DOM 为准**：登录页/多视图页里 `captureScreenshot` 拍到的视图和 `Runtime.evaluate` 读到的 input 可能不是同一个——截图是「登录方式选择页」，DOM 里却有一套位于视口下方（y>844）的表单。表单在视口外时 `elementFromPoint` 返回 null、元素不可交互，此时无论怎么 click/touch 都点不动。判断「当前真正显示的是哪个视图」用 `elementFromPoint` + 表单 rect 的 inView，别信截图，也别信 DOM 里存在这个元素就等于可点。
- **视口高度分场景，别一概加高**：vw 单位的手机 H5 把 390×844 加高到 1100/1400，表单会按 CSS 比例等比下移（y 从 931→1187→1487），永远差约 87px 点不到，这种别加高、改用真实 mouse click 走它认的那套事件。但固定桌面宽度的 PC 版式（如 GRLife 构建页）底部按钮只差一点在视口外（cy 略大于 innerHeight）时，`Emulation.setDeviceMetricsOverride` 把 height 调大（如 1000）能把按钮拉进视口，再实时重读 rect 中心发真实坐标点击即可，实测有效。两类页面别混用结论。
- **Taro / React Native Web 页面（京东秒送等）不认 `element.click()` 和合成 pointer 序列**，换几种点法页面都不动；只能 `Input.dispatchMouseEvent` 发真实 mousePressed/mouseReleased。先滚动进视口再取 `getBoundingClientRect()` 中心，坐标随滚动重算。
- **按钮可能只绑 `onMouseDown`、没有 onClick**：读 `Object.keys(el).find(k=>k.startsWith('__reactProps$'))` 里的 `on*` 键即可看出。这种按钮发 `mouseReleased`/`click` 不会触发，要发 `mousePressed`，或直接调 props 里的 `onMouseDown`。
- **操作项可能藏在「更多」下拉里，初始不可点**：目标按钮文字相同但 `x=0,y=0`、`rc.width=0`。先点开同行的「更多」（用 rect 的 y 区分导航「更多」和行内「更多」），再重扫可见元素取坐标；用 `rc.width>0` 判真可见，别拿隐藏元素的旧坐标去点。
- **破坏性操作是两步确认**：关机/删除这类按钮点完弹确认框（「确认XX吗？」+「确定」），必须再点一次「确定」才生效。点完第一步用正文关键词判是否出确认框，别以为一次点击就完事；确认框的「确定」坐标同样取 rect 中心。
- **判死要拿网络证据**：`Network.enable` 之后点一次，抓 9 秒。**0 个请求 = 手势根本没生效**（被行为检测拦了），不是表单校验失败。此时不要在同一按钮上换十种点法，直接告诉用户这家网页端点不动、换站或让他手动登一次。

## 手机 H5 在桌面宽屏上错位时

用 vw 单位布局的手机 H5 在 1252px 桌面视口里会被放大错位、元素尺寸算成 0、根本点不到。先 `Emulation.setDeviceMetricsOverride {width:390,height:844,deviceScaleFactor:1,mobile:true}` 让页面按手机尺寸重排再操作；完事 `Emulation.clearDeviceMetricsOverride` 还原。截图交给 vision 定位坐标时也要 dpr=1：`captureScreenshot` 在 dpr=2 下返回 2 倍像素，而 `Input.dispatchMouseEvent` 用的是 CSS 像素，坐标会差一倍、点偏。

## 登录态失效时的优先级（爸爸 2026-12-12 立的规矩）

1. **凭据库里有的密码，直接用**（`<本机凭据文件>.md`，内部读取、绝不回显、不向用户索取新密码）。密码框能填就填，别先去找用户。
2. **用户说"账号/邮箱/Key 就在我电脑上/我邮箱里，自己读"时，真的自己去读，别再回头问他一遍**：电脑浏览器已登录的走 CDP，邮箱本地缓存（如 `~/Library/Mail`）先 grep，凭据库先翻。反复追问账号/邮箱是明确的挨骂信号——一次读不到再换通道，不要停下来问。读到也只在机器之间传递，不回显到聊天。
3. **优先走验证码通道**（短信/邮箱验证码）：码自己从 Mac 读（`~/.sms_code.py` / 邮箱授权码），填完提交；实在读不到才请用户念，一次只发一家、说清是哪个平台。
4. **上面都不行，再联系用户扫码**。扫码是最后一步，不是第一步。

反例（12-12 踩过）：凭据库没有腾讯云密码，却去试别的平台通用密码、找验证码、差点走重置密码流程，最后还是让用户扫码——绕了十几轮。正路是：先翻凭据库→没有验证码入口→直接找用户扫码。

**设备入网授权：`tailscale up` 打印的网页 auth URL 常被挡回 `login.tailscale.com` 要另登一次**（那个会话和你已在电脑浏览器里登录的会话不同步）。别在 URL 上纠缠，也别去邮箱翻验证码——用户说「用我邮箱/我电脑上就有，自己读」时，就是让你走已登录浏览器。在用户已登录的控制台经 CDP 生成一次性、短期、single-use 的 auth key，用它 `up --authkey=<key>`，用完即删。适用于 Tailscale、ZeroTier 之类 CLI 设备 enrollment 的授权关口。

Tailscale 生成 auth key 的实测要点：
- 正确路径是 `https://console.tailscale.com/admin/settings/keys`（`Settings → Keys`）。`/admin/settings/auth-keys` 是 404 空壳，别用记错的 URL 空跑一轮。
- 从已登录标签页开新标签继承会话：`PUT http://127.0.0.1:9222/json/new?<url>`，连 ws（`suppress_origin=True`）读正文确认是 Keys 页（出现 `Generate auth key…`）再动手。
- 点 `Generate auth key…` 开对话框；描述框是 React 受控输入，普通赋值不生效，用原生 setter + 事件：`Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(i,'名字'); i.dispatchEvent(new Event('input',{bubbles:true}))`。非复用/非临时/无 tag 是默认，保持即可；expiration 默认 90 天。
- 点确认按钮 `Generate key`（用文字匹配但排除 `auth` 字样，避免点回开框按钮）。新 key 只在正文里出现一次，形如 `tskey-auth-...`，用 `document.body.innerText.match(/tskey-auth-[A-Za-z0-9-]+/)` 提取。
- **密钥绝不回显到聊天、不写日志**：在 Mac 上把提取结果写入本机文件（如 `python3 cdp_eval.py "<match表达式>" | tr -d '\n\r' > /tmp/ts_authkey`），后续 SSH 用 `AUTHKEY=$(cat /tmp/ts_authkey)` 变量带入命令，全程不打印明文。
- `tailscale up --authkey='<key>' --hostname=<名字>` 要带 `timeout 60`，否则会挂住等交互登录；开头先 `pkill -f 'tailscale up'` 清残留。登完 `tailscale status` + `tailscale ip -4` 验证，再从另一节点回连确认。

**绝不擅自重置密码**：用户没明确说"重置"就不碰找回/重置流程，那会改掉用户的账号凭据。

## 登录通道：先判后动

先读登录页结构（可见 `input` 的 placeholder + 正文里的「验证码 / 密码 / 扫码」字样），判断这条通道能不能走，再决定要不要动手：

**先确认登录态落在谁的会话里**：用户在他自己电脑浏览器登录，不会给容器/harness 浏览器写入登录态；扫码二维码也只在生成它的那个浏览器会话里生效。所以「我在电脑上登录好了你来拿」通常白等一轮——要读登录态数据时，要么用设备码/授权链接点确认（跟浏览器会话无关），要么按本技能的 CDP 流程在已授权的那个浏览器里重新登。别在不同步的两个会话之间反复找 cookie。

| 通道 | 判据 | 处理 |
|---|---|---|
| 手机号 + 短信验证码 | 有「获取验证码/发送验证码」+ 验证码输入框 | 能全自动走到发码，剩一步等用户念码 |
| 只有账号 + 密码 | 只有 `type=password`，没有验证码入口 | 默认不收密码、交给用户自己登；**用户明确授权用本地已存凭据代登时可以试**——从凭据库内部读、绝不回显，只试一次 |
| 只有微信/第三方扫码 | 出现 `open.weixin.qq.com/connect/qrconnect` 之类 iframe | 用户就在电脑前、看得到屏幕时，把二维码截清楚发他，他本人扫；只有远程用户确实看不到屏幕才判死。**别默认「扫不了自己屏幕的码」就停**——会话型登录（腾讯云等）被踢回登录页时，截二维码发用户扫是正路 |

**用户授权代登时的三条纪律**：① 密码从本地凭据库（如 `<本机凭据文件>.md`）内部读取，不打印、不写日志、不回显；② **只试一次**——错误密码返回「账号不存在或密码错误」，换密码重试有账号锁定风险，绝在同一登录页循环试多个密码；③ 凭据库里的密码是**平台专属**的，同一邮箱在 A 平台的密码基本不适用于 B 平台，别拿别处密码硬试。试一次失败就如实报「没有这个平台的凭据」，请用户本人登或补录；用户坚持「凭据在你那」时，先核实凭据库是否真有该平台条目，没有就照直说，不要用别的平台密码硬凑。

**会话型登录被踢回登录页时别在登录方式上试错**：不要进「找回账号 / 忘记密码 / 重置密码」流程——用户没授权改密码就绝不动。直接截二维码发用户本人扫。截二维码用 `Page.captureScreenshot`，dpr=2 屏幕上图是 DOM 尺寸的 2 倍（截图 2504px 宽 / 视口 1252px 宽），DOM 里二维码的 rect 坐标要 ×2 才是截图像素坐标，按 1× 裁会裁偏；裁完交给 vision 确认四角齐全再发。

**微信登录二维码在跨域 iframe 里时，按父页面 rect 截图裁**：`open.weixin.qq.com/connect/qrconnect` 这类 iframe 常是 OOPIF，跨域 `contentDocument` 恒为 null，`Page.getFrameTree` 可能列不出子帧（能列出 `childFrames` 就按上一节用 `Page.createIsolatedWorld` 读子帧 DOM）；列不出时在**父页面**取 iframe 元素的 `getBoundingClientRect()`，先 `scrollIntoView({block:'center'})`（二维码常在首屏下方，不滚截不到）再 `Page.captureScreenshot` 拍整页，按该 rect 乘 dpr 用 PIL 裁出并放大 2–3 倍，交 vision 确认三个定位角都在再发。发整页不裁、或按猜的坐标裁，用户扫的是一张废图。腾讯云扫码成功后会跳「关注公众号」绑定页，点「跳过，以后设置」才进费用中心；余额在 `console.cloud.tencent.com/expense/overview` 读（可用余额 / 现金 / 赠送金 / 欠费 / 冻结）。

发码前一句「接下来这条是 X 的验证码」，**一次只发一家**。几家短信同时到手机，用户分不清码对应哪家，回一句「全部」就卡死了。

## 登录后确认

读 `location.href` 和正文开头：还停在 `/login`、或正文是「扫码登录」「请输入验证码」，就是没进去。控制台登录成功的判据是 URL 离开登录域并且正文出现业务名词（「可用余额」「账单」「订阅」）。

**扫码登录三条（2026-12-17 夸克踩过）**：① 出码前先确认承载登录的那个浏览器进程是独立的、能活过这次扫码——共用会话一重启登录态就丢，白扫；② 用户说「好了」也要自己读登录态验证，没登进去就直说「没登上，换新码」，不能因为他说好了就当成功（那晚连问「登上了吧 / 上去了吗」三次）；③ 同一张码失效就立刻补新码，别让用户对着一张废码反复扫。

**要扫码就用自建常驻 Chromium，别用 harness 内置浏览器**：`browser_exec` 的浏览器受 `<本机凭据文件>` 里 `BROWSER_SESSION_TIMEOUT=300` / `BROWSER_INACTIVITY_TIMEOUT=120` 管，闲置两分钟就连进程一起收走，下次调用是新实例——用户扫完码回来 `location.href` 已经回到 `about:blank`，登录态没了（夸克、腾讯云都白扫过）。自己的做法：
- `chrome --headless=new --no-sandbox --disable-dev-shm-usage --remote-debugging-port=9334 --user-data-dir=/opt/data/cache/chrome-<站点> --window-size=1280,1200`，用 `subprocess.Popen(..., start_new_session=True, stdout=log, stderr=log)` 起，脱离会话常驻；cookie 落在 user-data-dir，扫码成功后进程和登录态都还在。
- CDP 客户端里端口常是模块级常量（如 `qcdp.BASE = 'http://127.0.0.1:9333'`），换端口要先改它；出码后把该 tab 的 `webSocketDebuggerUrl` 写进文件，用户回「好了/看看」时直接 attach 复查，别重开标签重登。
- 登录页默认不一定停在微信扫码页签：先 `[...document.querySelectorAll('a,div,span,li,button')].filter(e=>e.innerText.trim()==='微信登录').pop().click()`，等 3–5 秒再找 `iframe[src*="open.weixin.qq.com"]`，取它 `getBoundingClientRect()` 后 `Page.captureScreenshot` 整页、PIL 按 rect 裁并放大 3 倍。

## 控制台只读取数：复用页面自己的 capi 接口

云控制台（腾讯云等）页面上的图、表都是页面 JS 调自家接口拉的。不想点 UI 一个个翻，就在**已登录的那个 tab 里** `fetch` 同一接口带 cookie 回数据，比模拟点击稳、也快：

- 先抓真实请求：`Network.enable` → `Page.reload` → 用 `ws.settimeout(2)` 在循环里 `ws.recv()` 十几秒，收 `Network.requestWillBeSent` 里 `cmd=` / `action=` 的 URL 和 `postData`。控制台接口形如 `console.cloud.tencent.com/cgi/capi?cmd=<Cmd>&action=delegate&serviceType=<svc>&...&csrfCode=<页面会话里的码>`，POST JSON 体里是 `{serviceType, cmd, regionId, data:{Action 参数}}`；`csrfCode`/`uin` 从抓到的 URL 里照抄即可。
- `Runtime.evaluate` 发 `async` IIFE + `awaitPromise`，`credentials:'include'`；返回的 `DataPoints` 之类常是**二次编码的 JSON 字符串**，JS 里 `JSON.parse` 后再 `JSON.stringify` 回来，Python 再 `json.loads` 一次，别把字符串当对象用。
- **Period 语义先验证再积分**：腾讯云监控 `Period=60` 返回周期内均值，`Period=300/3600` 返回周期内**最大值**——把小时点当均值积分会把流量放大近 10 倍（实测同一小时 60s 点均值 21.35 Mbps，`Period=3600` 返回的 119.03 恰等于该小时分钟点的最大值）。要均值就逐日 `Period=60` 取点再平均：`GB = mean(Points) × 86400 ÷ 8 ÷ 1024`。`null` 点单独计数别当 0 混进均值；实例开通前全是 `null`，不是 0。
- **云监控比主机计数器高约 2 倍**：同一时间段，60s 均值积分比主机 `sar -n DEV` / `/proc/net/dev` 高 2.0–2.4 倍（跨多日稳定复现）。报数字时两个口径都列，以主机计数器为准；差值原因现有数据判不了就标未知，不要硬编解释。
- 账单明细接口分页有页数上限（每页 1000 条，目标行可能在第 2 页），按 `businessCode` 过滤后算清「该产品本月只有哪几行」，才能下「没有超额/流量费」这种结论。
- 只读：只发查询类 cmd，不点任何保存/新建/续费；查完把结论和口径（时间范围、换算方式）写给用户。

腾讯云轻量服务器的具体接口、指标名和账单字段见 `references/tencent-cloud-console.md`。

## browser_exec（本机 harness 浏览器）小抄

- **`js()` 返回的是 Python 值，不是 JS 值**：字符串切片写 `s[:n]`，别写 `.slice(0,n)`——Python str 没有 slice，一写就 AttributeError 把整个调用炸断、前面刚填的表单白填。`.slice()` 只能出现在传给 js() 的 JS 表达式字符串里。
- `new_tab` 报 `FileNotFoundError`（harness socket 不在）时，先 `ensure_real_tab()` 再 `new_tab()` 就好，不是站的问题。
- 读剪贴板：`js("navigator.clipboard.readText()")` 常报 `Document is not focused`。先 `cdp('Page.bringToFront')` + `cdp('Browser.grantPermissions', permissions=['clipboardReadWrite'], origin='https://…')`，再 `cdp('Runtime.evaluate', expression='navigator.clipboard.readText()', awaitPromise=True, userGesture=True, returnByValue=True)`。
- 抓页面自己发的请求（含 Authorization 头）：改 `window.fetch` 常抓不到（SPA 走 XHR/axios 或早绑了原始 fetch）；改 `XMLHttpRequest.prototype.open/setRequestHeader/send` 记 URL/头/body 才稳。hook 只对装之后发出的请求生效，装完要再点一次触发。
- 图形验证码：`document.images` 里找 `naturalWidth===240` 那张，取 `src` 的 data URL base64 存 png → vision_analyze 读字符 → 填进去（React 受控输入用原生 setter + `input` 事件）。
- 页面内容空白但 HTTP 200：SPA 还在渲染或路由未命中，等 3–5 秒/重新 goto 再读；别直接判站点挂了。

## 安全边界

- 不全量导出 cookie、不读钥匙串、不改密码、不收密码。
- 只操作用户点名的站点和标签页，不顺手翻别的。
- 验证码（短信/邮箱）自己做：Mac 上 `~/.sms_code.py` 读短信、邮箱授权码读邮件（见 `mac-local-verification-code-capture`）；用得到的码自己填，不再回头让用户念。只有真拿不到码、或站点弹图形点选挑战过不去时才找用户。码只用于当次提交，不落盘、不回显、不写进总结。
- 只有登录态才可见的账号数据，只报用户问的那几个数字。

## 坑：新版 Edge 拒绝在默认 profile 上开 CDP

第二个干净实例（不动默认 9222 那个）：`"/Users/xuanbo/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge" --user-data-dir=/tmp/edge2 --remote-debugging-port=9224 about:blank`，再 `ssh -f -N -L 9224:127.0.0.1:9224 mac` 转发；客户端模块（如 mac_cdp）的 BASE 是常量，另存一份或改 BASE 指向 9224。被站点风控拒签时用这个干净实例重来，别在旧 profile 里继续堆失败次数。

Edge 136+/159 的 `--remote-debugging-port` 在默认 user-data-dir 下不监听，stderr 写 `DevTools remote debugging requires a non-default data directory`。解法：把 `~/Library/Application Support/Microsoft Edge/Default`（去 Cache）和 `Local State` 拷到独立目录（如 `~/edge-cdp`），启动加 `--user-data-dir=$HOME/edge-cdp`。Mac 上 Edge 装在 `~/Applications/Microsoft Edge.app`（原 /Applications 里的没了，重装时官方 fwlink 给的是 .pkg，用 `pkgutil --expand-full` 解包拷 app），LaunchAgent `com.dashao.edge-cdp` 每 5 分钟探 9222 并拉起。

## 坑：火山登录的二次验证弹窗

账号密码登录后弹「需要额外认证」modal，输入框 `id=VerificatonCodeInput` 在 modal 里（`offsetParent` 可能是 null，按可见性过滤会漏）；用原生 value setter + `input` 事件填码，再点 modal 里的「好的」。手机收不到短信时找用户要 6 位码。登录后页面要等几秒才渲染出订阅列表，立即读正文会得到空壳。

## 参考

- `references/site-login-channels.md`：各家站点实测的登录通道与判死结论，动手前先看一眼。
- `references/humanized-cdp-ops.md`：用户要「每天做但别像机器」时的随机时刻调度 + CDP 拟人鼠标轨迹，及用户明确授权代登的处理。
- `scripts/cdp_form.py`：三击清空 + 逐字符输入 + 安全点击 + 网络抓包判死，直接复用别手写。它在技能目录、不在 `/opt/data/scripts`；`import cdp_form` 前把技能 scripts 目录加入 `sys.path` 或拷到与 `cdp.py` 同目录，否则 ModuleNotFoundError。
- `references/cookie-export-via-cdp.md`：要给本地应用喂 `cookies.txt` 且浏览器已登录时，走 CDP `Storage.getCookies` 导出 Netscape 格式，绕开钥匙串弹框。
- `references/tencent-cloud-console.md`：腾讯云轻量（Lighthouse）控制台只读取数——监控 DescribeMonitorData 指标与换算、账单 resourcebillv2 明细字段、实例 ID 从元数据取。
- 拿到流量数字后的归因 / 监控误差核查流程：`server-traffic-attribution`
