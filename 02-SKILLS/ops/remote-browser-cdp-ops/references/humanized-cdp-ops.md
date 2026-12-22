# 拟人化定时操作（防自动化指纹）

用户要求「每天做、但别让站点看出是机器」时（签到、领取、打卡类），固定钟点和固定点击轨迹本身就是指纹。两处都要每天漂移。机器人验证（Turnstile/hCaptcha）不等于停手：先按用户定的规矩自己过（短信/邮箱码在 Mac 读，见 mac-local-verification-code-capture；用户已把通道备好，不许拿「碰到验证码就停手」当借口；只有限流、封号、判刷屏才停手报告）。

## 随机时刻：cron 每小时触发 + state 文件当天定一次

不要让 cron 直接固定时刻，也别让脚本 `sleep` 几小时（会把 cron 任务挂住、超时）。正确结构：

1. cron 每小时整点（或每若干分钟）触发调度器，脚本每次都很短。
2. 调度器读 state 文件（如 `/opt/data/state/<task>_schedule.json`）；若 `date` 不是今天，就在窗口内随机挑一个分钟存进去（如 `random.randint(8*60, 22*60)`），并置 `done:false`。
3. 当前分钟 < 随机目标 → 静默退出（空输出，watchdog 不投递）。已到目标且 `done:false` → 执行真正的操作脚本。
4. 操作脚本报告成功或「今日已签」→ 置 `done:true`；失败则不置，下一小时再试。
5. cron 走 `no_agent:true` + `script=<调度器文件名>`，`deliver` 明确写 `weixin:<chat_id>`，只有成功/失败才输出，平时静默。

这样时间每天不同、任务每次都短、同一天最多真做一次。state 文件当天首次生成，重入不会重复随机。

## 拟人化点击：CDP Input.dispatchMouseEvent

用 `Runtime.evaluate` 里的 `el.click()` 是纯脚本指纹，要用原生鼠标事件走一遍。核心动作（见部署副本 `/opt/data/scripts/neworld_checkin.py` 可直接抄）：

- **弧线多步移动**：从当前位置到目标分 6–14 步插值，中间加一个随机横向弧度 `bow*4*p*(1-p)`，每步 sleep 0.012–0.045s。直线移动是机器特征。
- **点击点在元素内随机偏移**：取 `getBoundingClientRect()` 中心后，x/y 各加一个不超过元素宽高 25%–30% 的随机数，别每次砸中心。
- **按下与抬起之间随机停 0.05–0.14s**，`mousePressed` 带 `buttons:1`、`mouseReleased` 带 `buttons:0`。
- **每步之间随机停顿** 0.2–1.4s；操作前随机滚动 1–3 次（deltaY 随机正负）。滚动优先用页面内 `Runtime.evaluate` 的 `window.scrollBy({top:dy,left:dx,behavior:'smooth'})`——实测 Edge 对某些标签的 `Input.dispatchMouseEvent` `mouseWheel` 会卡死 30s 无回包（`WebSocketTimeoutException`），漂移随机量照样能靠 JS 实现，别用 mouseWheel 赌。诊断法：`Runtime.evaluate`/`Page.bringToFront` 都秒回、唯独 `mouseWheel` 卡满 30s，就是它。
- **坐标一律实时读**，绝不写死——滚动后元素位置会变。
- **点前把元素滚进视口**：`e.scrollIntoView({block:'center', inline:'center', behavior:'instant'})`，再读中心坐标，避免元素在视口外点到空白。

## 坑

- **cron 脚本用错解释器报 No module named websocket**：cron 的 `no_agent` 脚本用默认 venv python（`/opt/hermes/.venv/bin/python3`）执行，它不加载 `~/.local/lib/python3.x/site-packages`，而 `websocket-client`（cdp.py 依赖）常只装在 `/usr/local/bin/python3` 的 user site 里。表现：脚本 `import cdp`→`import websocket` 直接 ModuleNotFoundError，`deliver` 收到失败。修法两条都可：①脚本顶部探针 `try: import websocket
except ImportError: os.execv('/usr/local/bin/python3', ['/usr/local/bin/python3', os.path.abspath(__file__)]+sys.argv[1:])`——注意判断条件用 `sys.executable != _PY` 的原始路径比较，**别用 os.path.realpath 比**，venv python 和 `/usr/local/bin/python3` 的 realpath 都指向同一基础解释器会相等、导致 re-exec 不触发；②调度器里显式 `PY='/usr/local/bin/python3'` + `subprocess.run([PY, CHECKIN])`。改完用 cron 实际用的那个解释器（`python3 脚本.py`）端到端跑一次验证，别只 `py_compile`。
- **隧道僵死导致连续失败**：ssh 转发隧道 `9223→9222` 会随网络抖动断，旧 ssh 进程可能僵死但仍占着 9223 端口，此时带 `ExitOnForwardFailure=yes` 的新隧道会直接失败，任务报「CDP 隧道连不上」并连续失败。自愈脚本重建前必须先清掉旧隧道：容器内常没有 `fuser`/`lsof`/`ss`，用 `pgrep -f 'ssh.*9223:127.0.0.1:9222'` 拿 PID 再 `os.kill(pid, SIGTERM)`（别用 `pkill -f`，模式会匹配到调用方自己的命令行把自己杀掉），sleep 1 后再起新 ssh。诊断：先 `curl -s --max-time 4 http://127.0.0.1:9223/json/version` 看有没有 `"Browser"`，没有就是隧道断了；Mac 侧 `curl 127.0.0.1:9222/json/version` 正常就说明是隧道问题、不是浏览器挂了，别重启浏览器白丢登录态。
- **调试浏览器本身被关是最常被漏掉的分支**：报「CDP 隧道连不上」时，若 Mac 侧 `curl 127.0.0.1:9222/json/version` 也是空、目标机 `ps` 里没有带 `--remote-debugging-port` 的浏览器进程，就不是隧道僵死，而是那个专用调试浏览器被关/被升级重启了——隧道建起来也连空气。三处交叉确诊：容器 `curl 9223/json/version` 连接被重置（curl 退出码 56）、Mac `curl 9222/json/version` 无返回、`ps` 无 remote-debugging 进程。修法：按主技能「通道」节重新拉起带调试端口的浏览器 + 重建隧道；并把「先查 9222、浏览器不在就拉起、再重建隧道」固化进操作脚本的 ensure_tunnel，别只清隧道，否则下次浏览器又被关还是同一个故障。这是重复出现的故障，不是一次性。
- **自愈逻辑要单独验**：调度器判断「今天已签到」会静默返回、根本不调用 ensure_tunnel，所以拿调度器跑不出隧道自愈路径。要单独 `python -c "import 脚本; print(脚本.ensure_tunnel())"` 验证，先手动杀隧道确认真断了再测（返回 True 且 9223 恢复才算数）。
- **单选项要点 label 不要点 13px 的 input**：radio/checkbox 的 input 常被 CSS 缩得很小或藏起来，点它容易落空。`e.closest('label')` 拿外层标签（大得多）再点；点完读 `input.checked` 确认真的选中了。
- **判成功别只认「上次签到时间」字段**：neworld 实测该字段会滞后——当天签到成功后仍停在前一次日期，脚本据此判「未签」就误报失败、还去点那个已隐藏的按钮。可靠判据是三处交叉：①「签到」按钮变 `d-none`（`getBoundingClientRect().width==0`）、「已签到」按钮可见；②正文出现「签到获得了 X」；③「上次签到时间」若已刷新才算旁证。看到「已签到」可见且「签到」不可见，就算今日已签，直接跳过，别再找隐藏按钮。注意「已签到」按钮文字带后缀（如「已签到 (领取流量)」），判断要用 `.trim().startsWith('已签到')`，别用 `=== '已签到'` 严格相等，否则认不出、又去找隐藏按钮、误报「找不到签到按钮」。
- **奖励必须显式选完再核对**：neworld 是「512MB 流量 / 4 小时时长」二选一，页面 radio 默认勾的是 `time`（时长），不主动改就领成时长。用户点名要流量时，先 `input[name=checkin_type][value=traffic].click()`，再读 `input[name=checkin_type][value=traffic].checked` 确认为 true 才提交；提交后按「签到获得了 X」文案核对到底拿到哪个。用户要流量却领成时长是办错事，不能靠「按实际文案报告」带过。
- **读状态前一律无条件强制刷新，别信缓存 DOM**：签到脚本每次运行开头就先 `Page.reload({ignoreCache:true})`，不要只在报错/超时后才刷——常驻标签页跨天不刷新会累积旧 DOM，前一天签完的「已签到」画面一直留着、「签到」按钮隐藏，脚本严格找「签到」按钮就报「找不到签到按钮」；这文案看着像元素缺失，其实是陈旧状态，reload 即恢复。轮询等正文长度 > 500 再读。实测踩过：缓存页上同时有「已签到」按钮和「签到获得了 4 小时时长」，看着像今天签过，真实状态却是登录态已过期、URL 停在 `/auth/login`。刷新后先看 `location.href`，含 `/auth/login` 就按登录失效处理，缓存页上的「已签到」「上次签到时间」一概不作数。这也正是「上次签到时间」滞后的由来。
- **签到按钮后面可能多了一道安全验证**：站点加人机验证后，点「签到」会弹 `#captcha-dialog`（标题「安全验证 / 请完成以下验证后再签到」），2026-12-22 实测：刚弹出时 `#checkin-turnstile` 里确实只有 hidden input、`#captcha-submit` 是 disabled，但**等约 10 秒** Cloudflare Turnstile 会自己注入 token 到 `input[name=cf-turnstile-response]`，`#captcha-submit` 随即变可点，点了就弹「签到获得了 X 小时时长」。所以流程：点签到 → 轮询 `#captcha-dialog` 可见且 `input[name=cf-turnstile-response].value` 非空（最多 15 轮 × 2 秒）→ `#captcha-submit` 可点后点它 → 轮询「签到获得了」/「已签到」最多 8 秒。「切换到 hCaptcha」是陷阱，切过去是 checkbox+挑战图，反而变人工。之前脚本点完 1-2 秒就读结果，连报 8 次「存疑」就是这个原因。诊断这类连续失败的签到时先把 cron output 里的失败分成两类：**「存疑/状态未变」= 页面流程变了**（去真机页面看有没有弹框、按钮是否 disabled、多余 iframe）；**「CDP 隧道连不上」= 链路断了**（Mac 侧 9222 正常就是隧道问题），两类根因不同，别只修隧道。
- **先 `--dry` 演练**：拟人脚本正式跑前先加 `--dry` 只打印将点击的元素坐标，确认定位对了再真点，避免每天在错误位置乱点却记成成功。

## 用户明确授权代登的处理

站点只有账号+密码时默认停手（见主技能「登录通道」表）。但用户明确说「邮箱+密码就行、两步验证跳过、图形码你自己识别」并给出凭据时，按其指令办，别拿默认规则挡回去：

- 密码只从用户给的截图/消息读，用完把含明文密码的临时脚本**立即删除**（如 `/opt/data/cache/scratch/` 下的一次性登录脚本）。
- 成功登录后把凭据补进 `<本机凭据文件>.md`（600 权限），下次不用再问；回复里绝不回显密码。
- iPhone「密码」app 截图里密码字段默认是空的（要用户点一下才显示）；账号和域名能读出来，密码读不出来就让用户点开再截或直接给。
- 登录成功后重新导出离线 Cookie（离线文件很快过期，会话型尤其），用探到的带 websocket 模块的解释器跑导出脚本，别写死解释器路径。
- 凭据已存进 `.credentials.md` 后，日常签到脚本自带登录探测：`location.href` 含 `/auth/login` 就从凭据文件正则取「账号」「密码」两行（不回显），自动填 `#email`/`#passwd` 并点 `#login-dashboard`，再轮询确认 URL 离开登录页。若弹出图形验证码挑战（`login-challenge` 不再 hidden 或验证码 `img` 有 src），停手告知用户，别猜码。
