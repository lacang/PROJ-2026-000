# 用 CDP 驱动 GRLife 构建向导（用户真机 Mac Edge）

适用：登录态可复用、不需要用户本人过 Turnstile 时，把构建向导从导入原厂 BIN 一路跑到固件 ZIP 落盘。用户真机 Edge 开 CDP 端口 9222，容器内 headless 浏览器不在此列。

## 换浏览器实例：起全新 Edge，别在有问题的实例上死磕
当旧实例（9222）发码卡 `Sending`、验证码核验挂死、或 CDP 反复操作把页面 JS 上下文搞乱时，按用户要求"换浏览器"= 起独立实例，原实例别动、别反复 reload：

```bash
nohup "/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge" \
  --remote-debugging-port=9223 --user-data-dir=/tmp/grlife_edge_fresh \
  --no-first-run --no-default-browser-check \
  "https://grlife.app/firmware-store/pro.html?lang=zh-hans" >/tmp/grlife_fresh_edge.log 2>&1 &
```

- 新实例是干净 profile、无登录态，要重走发码登录；先按 `references/login-and-turnstile.md` 关 Tracking Prevention，否则发码被拦。
- 新实例 CDP 换成端口 9223：枚举页 `http://127.0.0.1:9223/json`、WebSocket origin 用 `http://127.0.0.1:9223`。所有探针脚本的端口和 origin 一起改，别只改 URL。
- 旧实例的 cookie 用 CDP `Network.getAllCookies` 也搬不过去（新实例看不到 grlife cookie），别指望迁移登录态，接受重新登录。

## 先复用登录态，别重新发码
- 动手前先查 Edge cookie 库里 `.grlife.app` 的 `grlife_session` 是否存在，存在就直接用现有登录态进构建页，不要重新走验证码/发码（发码常卡在 Sending、邮箱收不到）。
- 查 cookie 只 `select host_key,name from cookies where host_key like '%grlife%'`：**不要查 `expiry_utc` 列**，这个库没有该列，带上就报错。只判断存在与否，值不回显、不写日志。
- 确认登录有效以构建页文本为准：显示「我的账户」= 已登录；文件导入框 enabled。
- **别把渲染时序误判成掉登录**：reload / 登录动作后某几秒构建页可能显示「登录」或未登录态，但账户 tab 同时显示「我的账户」+「你已经登录了」。这个**紧接着 reload 的几秒瞬态**以账户 tab 为准，等渲染完成再读（等几秒重读），别看到构建页一时未登录就断言会话失效、跑去重新发码。曾因此错怪验证码、要把用户拉回来登录，实际会话一直是好的。
  - 但这只管渲染瞬态：**若等了几秒构建页 `loginGate` 仍在、`planRailNext` 仍 disabled、浏览器级 `Network.getAllCookies` 里根本没有 grlife 会话 cookie**，那账户页的「你已经登录了」只是 localStorage `grlife.account-hint.v1="in"` 的假象，不是真登录——这是另一回事，别用上一条把它糊弄过去（见主 SKILL.md 登录判据）。

## 连接与取值（先写对，否则满屏 None 误判卡死）
- 枚举页：`http://127.0.0.1:9222/json`，按 `url` 含 `grlife.app` 且 `pro.html` 选目标 tab；浏览器级 WebSocket 取 `http://127.0.0.1:9222/json/version` 的 `webSocketDebuggerUrl`。
- **别按 `?lang=zh-hans` 或中文文案筛 tab**：reload / 登录后构建页 URL 会丢掉 `?lang=zh-hans` 变成纯 `pro.html`、界面变英文，用语言参数筛会匹配不到。只用 `grlife.app` + `pro.html` 匹配（账户页是 `account`，排除掉）。英文页下按钮/文案按英文找，别只认中文。
- 连 WebSocket 必须带 `origin="http://127.0.0.1:9222", suppress_origin=True`，否则 403。
- `Runtime.evaluate` 参数 `{"id":n,"method":"Runtime.evaluate","params":{"expression":js,"returnByValue":True,"awaitPromise":False}}`，循环 recv 到相同 `id` 的那条。
- **取值只两层**：`msg["result"]["result"]["value"]`。多套一层 `.get("result")` 会让所有表达式返回 `None`，症状是“连 location.href 都是 None”，极易误判成页面卡死。
- **`None` 的另一个来源是 JS 表达式里的变量名写错**：例如点击对象声明成 `const b=...`、合成事件链里却用 `e`，`Runtime.evaluate` 静默返回 `None` 而不抛到 CDP 层，看起来像"按钮点不动"。症状是别的 evaluate 都正常、只有某一条返回 `None` 或点击返回 `None`。先把表达式里引用的变量和声明逐一核对，再怀疑页面逻辑。
- 填 input：`Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,"value").set.call(el,v)` 后 `dispatchEvent(new Event("input",{bubbles:true}))`。复选框**别用 setter**：实测 `checked` setter + `change`/`click` 在这套向导上返回 `False`、按钮不解禁（框架把状态改回去了）；要用完整合成事件链（见文末「合成事件链」）才勾得上、按钮才 enabled。

## 状态信号（判断进度看这些，别看按钮）
- `sourceDetails`：`fwdc239b.bin：已通过原厂固件核验，文件没有上传。` = 原厂 BIN 核验通过。
- `buildReadiness` 的 `data-state`：`ready` + `原厂固件已核验，当前方案通过本机预检。` = 可进下一步。预检期间是 blocked，此时点“下一步”无效。
- 生成中按钮 `buildFirmwareButton` 为 disabled、文案“正在生成，请稍候…”，页面显示“本机编译所选功能方案、重封包并执行完整回读…”。1–3 分钟都可能，别据此判失败。
- 核验文案是多个中间态串起来的：`向 GRLife 生成服务申请本次固件的补丁数据…` → `正在本机读取并核验原厂固件…` → `启动本机 Python 运行环境…`，最后落到 ready 的「原厂固件已核验，当前方案通过本机预检。」。`启动本机 Python 运行环境…` 是中间态不是失败；后台守卫超时后要再读一次 `buildReadiness`，别拿守卫最后一帧采样当最终结论——实测守卫报超时后页面其实已经 ready。
- `buildReadiness` 已 ready 但 `buildFirmwareButton` 仍 disabled，说明还停在步骤 03；先点 `planRailNext` 进「04 生成与下载」按钮才解禁，别在步骤 03 反复纠结按钮。

## 向导元素与顺序
1. 四步向导：选机型 → 包含什么 → 原厂固件 → 生成与下载。选机型时**必须选一次版型（Standard）**，否则下一步 disabled 且无提示。选机型/版型这类 framework 单选控件，裸 `.click()`/setter 只改 DOM 的 `checked`、常不更新框架状态（顶部 `This plan` 仍显示 `No camera chosen yet`、下一步依旧 disabled）；改用完整合成事件链（见文末「合成事件链」）或真实指针点击——CDP 取控件盒中心 `click_at_xy`，点完读 `This plan` 文本确认机型/版型/固件号都对再进下一步。曾出现选版型误选成 Diary Edition，必须回退重选 Standard 并核对 `This plan`。
2. 导入原厂 BIN：`DOM.setFileInputFiles` 指向磁盘上真实存在的 `fwdc239b.bin`（假文件会让 `arrayBuffer()` 挂起），再派发 `change`/`input`。等 2–3 分钟让 SHA-256 算完，按上面状态信号确认核验通过。
3. 推进步骤：点 `planRailNext` 从当前步走到下一步。**进生成页那次要等 `buildReadiness` 变 ready 再点**，预检没完成时点击被吞。
   - **每一步都用 `planRailNext`，别用 `continueToCatalog`**：`continueToCatalog` 在「包含什么」步仍 enabled，守卫若优先判它就会在这一步反复空点、永远走不到原厂固件步。认准当前阶段唯一有效的推进控件是 `planRailNext`。
4. 生成页勾声明，四个复选框 id：
   - `sourceKeptCheck`（已另存原始 BIN，必选）
   - `cameraBackupCheck`（已备份相机文件，可选）
   - `manualConflictCheck`（相机固件版本与导入 BIN 一致，必选）
   - `firmwareDisclaimerCheck`（同意免责声明，必选）
   三个必选勾上后 `buildFirmwareButton` 自动 enabled。
5. 点 `buildFirmwareButton`，轮询等待，出现“下载固件压缩包（ZIP）”链接即完成。

## 自动把 ZIP 下下来
- 在**浏览器级** WebSocket 上发 `Browser.setDownloadBehavior`：`{"behavior":"allow","downloadPath":"/path/to/dl","eventsEnabled":True}`（页面级 WebSocket 发这个域不生效）。
- “下载固件压缩包（ZIP）”链接是 `blob:` URL：找到它并 JS `.click()` 触发下载，然后轮询下载目录里是否出现 `.zip` 并核对大小。这条只对**刚生成的** blob 成立；若是上一次构建遗留的旧 blob，链接可能是死的，见下一节。
- 下完按技能主文档的 `build-receipt.json` + SHA-256 校验流程验包。

## 构建页已有旧固件时：先确认版本，必要时重新生成
- 构建页可能挂着上一次生成的固件，显示「定制固件已生成」+ 一个 `blob:` 下载链接。这份是旧包：页面**不显示 GRLife 版本号**（配置摘要只给机型/版型/理光底层版本），要确认是不是用户要的那版，只能看更新邮件或下载后验包。用户要新版而页面挂旧包时，别下载旧链接。
- 重做：点 `regenerateFirmware`（「重新生成」）。生成期间该按钮和 `buildFirmwareButton` 都 disabled，1–3 分钟属正常。判定完成要三个信号同时满足：`regenerateFirmware` 恢复 enabled、`downloadFirmwareBin` 的 `href` 已从旧 blob 变成新的、页面含「定制固件已生成」。**必须比 href 是否变化**：只看按钮恢复会把旧包当新包交付。
- 旧 blob 可能是死的：`Runtime.evaluate` 里对旧 `href` 做 `fetch(href).blob()` 或 `.arrayBuffer()` 读 30M 会挂到 CDP 超时（20s/60s 都挂）；对旧链接 JS `.click()` 或用坐标真实点击都不落盘。遇到「下载链接点了没反应 + fetch 读不动」，判为旧包失效，去点重新生成，别在点击方式上来回试。
- CDP 坐标点击前先核对 `getBoundingClientRect()`：实测 `scrollIntoView({block:'center'})` 返回成功但元素 y 仍在 2240（远在视口外），按该坐标发 `Input.dispatchMouseEvent` 等于点空气。指针点击一律用**实时读取**的 rect 中心，并确认 y 落在 `innerHeight` 内。
- 新 blob 取回若也走不通浏览器下载，守卫脚本盯「href 变化 → 落盘 → 写状态文件 + 完成通知」，主会话不要连着 sleep 轮询。

## Turnstile 验证框没渲染：整页 reload 重置
- 症状：`.turnstile-widget` 为空（`innerHTML` 长度 0）、`iframe` 数为 0、页面出现「人机验证遇到网络问题，正在自动重试…」并给「重试 / 取消」。此时点「重试」无效——验证框根本没渲染，没有可过的挑战，别在重试按钮上耗轮次。
- 有效解法：`Page.reload`（可带 `ignoreCache:true`）。reload 后向导回步骤 01，验证组件重新初始化、正常渲染。**但别把 reload 当无损操作**：实测 reload 后页面会从「我的账户」变成「登录」丢掉登录态，尽管 cookie 库里 `.grlife.app` 的 `grlife_session` 仍在且未到期——cookie 存在只是必要非充分条件，服务端 session 可能已失效，reload 会触发一次新的服务端校验把它暴露出来。故：① 先分清卡的是验证框没渲染（才 reload）还是生成慢/卡（那要查 CPU，见下节，别 reload）；② reload 后必须重读页面文本确认「我的账户」还在，否则要重新发码登录，别假设登录态还在直接往向导里冲。
- 触发背景：此前对旧 blob 做 30M `arrayBuffer()`/`fetch` 读到 CDP 超时会把页面 JS 上下文搞乱，随后验证框渲染失败。遇到过 blob 读取超时，先 reload 再重走向导。
- 判据：reload 后核验阶段 `.turnstile-widget` 长度 > 0（实测 106）且不再出现「网络问题」提示，即验证框已恢复。

## 隐藏 tab 会节流定时器并吞掉输入：保持前台 + 双采样
- 症状：`document.visibilityState=hidden`（Mac 前台是别的 App、Edge 在后台）时，生成计时器停在某个秒数不动、CDP 指针事件也不进 renderer。
- 三件套一起上：`Page.setWebLifecycleState {state:"active"}` + `Emulation.setFocusEmulationEnabled {enabled:true}`，并反复用 AppleScript `tell application "System Events" to set frontmost of process "Microsoft Edge" to true` 把 Edge 顶到前台；守卫每若干轮重复一次防止被切回后台。单靠 `Target.activateTarget` 不一定能把 visibility 从 hidden 改回来。
- 判断“真慢”“被节流”“假进度”三态：间隔 8 秒读两次 `buildProgressElapsed`，秒数冻住 = tab 被节流，先恢复前台；秒数跟着涨通常是在算，但**涨不等于 worker 真在算**——计时器是页面 JS 定时器，即使底层编译进程被饿死它也会照走。本机重封包正常 1–3 分钟、老 Mac 实测可到 200 秒以上；若已走到几百秒仍不出包，别据「计时器在动」判为在算继续等，先查主机 CPU 争用（见「编译饿死」一节）。

## 编译饿死：无关进程抢满 CPU，计时器假走
- 症状：生成计时器均匀上涨、远超 1–3 分钟仍不出包（实测空转到 500+ 秒），`downloadFirmwareBin` 一直是空 href；但页面没报错误。此时别再等，也别 reload（会丢登录态，见上节）。
- 根因：本机封包是重 CPU 活，双核 i5 上若有无关进程各占 ~90% CPU（实测模拟器 `program` 91%、跑飞 Python 88%，分别开了 2.5 小时 / 18 小时），Edge renderer 只剩个位数百分比，编译被饿死，页面 JS 定时器照走形成假进度。
- 诊断命令（macOS）：`ps -Ao pid,pcpu,etime,comm | sort -k2 -rn | head`。注意 macOS `ps` 不支持 GNU 的 `--sort` / `-eo ... --sort`，会报 `illegal option --`；必须用 `-Ao` 再管道 `sort -k2 -rn`。看 CPU 榜首是不是 Edge renderer 之外的进程。
- 处理：确认后停掉无关进程（先看清是什么、能不能停，别误杀用户正在用的东西），再重走生成。CPU 让出后 Edge renderer 会从 ~8% 跳到 30%+。注意已经饿死跑到几百秒的那一轮通常废了，停进程后要重新生成而非继续等旧计时器。
- **停无关进程后仍不出包，要分辨是编译饿死还是核验挂死**：两者都会 `downloadFirmwareBin` 空 href，但核验挂死时 CPU 已闲、计时器可能假走却不推进 `buildReadiness`，见下一节。别在两种卡点间反复 reload。

## 本机核验挂死：第三种卡点，不是收码也不是 CPU
- 症状：导入真实 BIN 后 `buildReadiness` 长期停在 `blocked`，文案卡在 "Reading the complete official BIN and checking its identity and digest…" 或 "Reading and verifying the official firmware on this device…" 不动；CPU 闲、**没有任何 GRLife 核验子进程在跑**；点 `retryBuildPreflight` 后提示变成 "Import the official firmware again and pass local verification" 且 FILES 回到 0；重新 `DOM.setFileInputFiles` 导入仍卡。
- 判定：这是网页本机核验的前端 Promise 挂住，不是网卡、不是验证码、不是 Turnstile、也不是编译饿死（CPU 闲 + 无子进程是关键区分）。重试和重导都无效，别在这上面耗轮次。
- 下一步：抓浏览器 Console / Network 报错，看核验请求是本地 Python runtime 没起来、BIN 摘要校验失败、还是页面 bug；再看 `fwdc239b.bin` 是否需要独立做 SHA-256 / 身份校验。这是尚未有通解的状态，查到明确报错前别把它汇报成"已生成成功"或"就差收码"。

## 合成事件链能驱动表单控件
- 原生 setter 只改 `checked`/`value`、裸 `.click()` 常不更新框架状态；完整合成链 `pointerdown → mousedown → pointerup → mouseup → click` 实测能勾上四个复选框、点动 `planRailNext` / `buildFirmwareButton` 并让框架响应。setter/裸 click 无效时优先换这条链，再退到坐标真实点击。

## 长活安排
生成 + 下载守卫放到后台进程并开完成通知，主会话不要连着 sleep 轮询——用户看不到进度会以为卡死。守卫脚本盯链接出现→点下载→ZIP 落盘→写日志退出，完成后通知主会话再验包。
