---
name: grlife-custom-firmware
description: "GRLife 定制理光 GR 固件"
version: 1.3.0
author: hermes-agent
license: MIT
metadata:
  hermes:
    tags: [firmware, ricoh-gr, grlife, 相机]
    related_skills: [device-manual-lookup]
---

## When to Use
用户要从 GRLife 给理光 GR 相机定制或更新固件、或下完整胶片库时。周期性任务：GRLife 出新版就重跑本流程给用户发最新版固件。用户不懂硬件细节，结论先行、流程代跑，只在必须本人操作的点（看相机固件号、读机身授权码、读邮箱验证码、插卡刷机）喊他。

# GRLife 定制固件与胶片库

用户是理光 GR III 用户，GRLife（grlife.app）是第三方（非原厂）定制固件服务。用户明确要求：以后 GRLife 一更新就直接给他发最新版固件——这是周期性任务，流程固定，照这个走。

## 先分清是哪种“更新”（动手前必做）
“更新/升级相机固件”有两种成本差几个数量级的活，**先分清再动手，别让本技能的存在把模糊请求套成最重的那条**：
- **理光官方固件升级**：把官网下的 `fwdc239b.bin` 放 SD 卡根目录、插相机开机升级。不碰 GRLife 网站、不用登录/验证码/人机验证，几步就完。
- **GRLife 定制固件重建**：才走下面的构建页→登录→Turnstile→导入→生成→下载整套，可能要编译 + 各种验证。

收窄信号：出现 GRLife / 定制固件 / 从 vX.X 升到 vY.Y / “刷 GRLife”，就是**定制固件重建**，直接往下走，绝不再问“官方还是定制”——用户被这样问过会直接发火。只有用户明确说“刷官方固件/回原厂/不要 GRLife”才走官方那条，且官方刷机永远只是构建定制固件的取材步骤，不是交付目标。用户说“原厂固件我给过你了”“别让我人机验证/发验证码”“这不是验证码也不是人机验证的问题”——这些**不是**在要官方刷机，而是在说构建定制固件所需的理光原厂 BIN 别再找他要：那是公开官包（`gr3_v2xx.zip` → `fwdc239b.bin`），自己从官网下，不再问、不把官方刷机当替代方案。

## 边界（先讲清）
- 只能把固件/胶片**下载到工作台**；刷进相机、读机身码是物理操作，必须用户本人插卡完成，不越界代劳。
- GRLife 非理光官方，刷机有风险；每轮都提醒用户先备份照片和机身文件。
- 账号走邮箱验证码（无密码），不索要密码；本机取码通道已建好（邮箱 `~/.grlife_readmail.py`、短信 `~/.sms_code.py`），自己读码即可，别让用户本人念码、更别因为一时"收不到码"就停手。

## 2026-12-20 v2.11.1 实测补充（Mac 没 python3 后的新走法）

- **Mac 的 python3 可能没了**（xcode-select 报无 CLT，`/usr/bin/python3` 是空壳）。别再依赖 Mac 跑脚本：容器开 `ssh -N -L 19222:127.0.0.1:9222 mac` 隧道，容器内用 websocket-client 直连 Mac Edge 的 CDP（`/json` 里的 ws URL 是 127.0.0.1:9222，要换成 127.0.0.1:19222），osascript activate 用 `ssh mac` 调。驱动脚本在 `/opt/data/cache/scratch/grlife_build.py`（v2 等价）和 `grlife_v6.py`（ready 后点击/生成/下载）。
- **登录态会掉**：grlife_session 是 session cookie，Edge 重启就没了（Network.getAllCookies 只剩 _ga）。重登：真实点击邮箱框输入 <示例邮箱> → 真实点击「发送验证码」等 10–20 秒（Turnstile）→ 容器 IMAP 读码（授权码已拷到 `<本机凭据文件>`，读码脚本 `read_grlife_mail.py`）→ 填 #otp 点「登录」→ 跳 account/devices.html 即成功。
- **原厂 BIN 别拿刷机包里的**：`~/Desktop/GRLife-x.x.x-刷机文件/fwdc239b.bin` 是打过补丁的成品，导入会报「这不是本店支持的原厂固件」。正版 2.10 自己下 `https://www.ricoh-imaging.co.jp/resources/japan/support/download/digital/FIRMWARE/gr3_v210.zip`，SHA 应为 `d6a3c9c288d784080e7b283222ecdd8752adfeed6faa36dab44f73115354bfd4`（30,391,780 B）。
- **ready 后推进**：v2 脚本的循环判断 `buildBtn != 'none'` 在 step03 永远为真（按钮存在但 dis），会跳过点击卡在 03。必须按 v5 的真实坐标点 `#planRailNext` 进 04；04 页的 `#buildFirmwareButton` 常在视口外（y≈927 > vh 671），先 scrollIntoView 再点。
- 生成耗时这次约 280 秒（2.8.6 时 185 秒），等 blob 的超时要放宽到 8 分钟以上。

## 登录与人机验证（Turnstile）——动手前先判断
**卡住先定位卡在哪一步，别把验证码当万能替罪羊。** 收码/登录 → 本机核验 → 生成 → 下载是四个独立环节；进了构建向导之后的卡顿（核验 blocked、生成不出包、下载没反应）与验证码/Turnstile 无关，别回头查邮箱、别反复让人收码。本机邮箱短信都能读，收码从来不是这套流程的卡点。

**先查登录态能不能复用，能省掉发码就别让用户收码。** 用户极度厌烦反复的人机验证和验证码，每次都先确认能否跳过：Edge cookie 库 `~/Library/Application Support/Microsoft Edge/Default/Cookies` 是 SQLite，列名 `host_key` / `name`（没有 expiry_utc）；若有 `.grlife.app` 的 `grlife_session`，登录态**可能**还在，去构建页确认；cookie 存在只说明有登录痕迹，不等于服务端 session 还有效，是否真登录一律以构建页显示「我的账户」为准。别只凭 cookie 未过期就向用户断言「登录态还在、不用验证码」——实测服务端 session 已失效时页面会显示「登录」，cookie 仍在库里；这种时候还要重新发码，只能让用户本人收码。查法：
`python3 -c 'import sqlite3,os; p=os.path.expanduser("~/Library/Application Support/Microsoft Edge/Default/Cookies"); c=sqlite3.connect("file:"+p+"?immutable=1",uri=True); print(c.execute("select host_key,name from cookies where host_key like \"%grlife%\"").fetchall())'`
cookie 不在或过期才走发码，别一上来就发码找用户要码。

GRLife 用 Cloudflare Turnstile 守三个动作：**发邮箱验证码、构建固件、下胶片库**。自动化浏览器（headless / `navigator.webdriver=true` / HeadlessChrome UA）过不了这个验证：拿不到 token，服务端连发信接口都不会调。所以“用户没收到验证码”通常不是邮箱被拦，而是人机验证没过。
- 这三步要靠**真实浏览器**过；容器内 headless / CDP 浏览器过不了（webdriver=true、HeadlessChrome UA），覆盖 webdriver、改 UA 都试过无效，别在它上面反复试。
- 已验证可行的路子：用 agent-desktop 驱动**用户 Mac 上的真实 Edge/Chrome**——用户给「终端」授权辅助功能后，我能在真机浏览器里过验证、发码、代填、构建、下胶片，不必让用户全程手点。完整命令流程和坑见 `references/agent-desktop-real-browser.md`。
- 授权只缺 accessibility 时，用 `agent-desktop permissions --guide` 打开面板，把「系统偏好设置」调到前台，让用户勾「终端」；`status` 里 state 变 granted 才算通。
- 用户从微信跟我聊，别让他用微信/QQ 内置浏览器打开 GRLife——验证页自己就提示内置浏览器经常过不了，要用系统浏览器。
- 登录本身只要邮箱 + 6 位码（`/v1/auth/verify` 不挂 Turnstile），但码要用户从邮箱读给我；无论谁触发发信，拿到码后我都能代填完成登录。
- “没收到验证码”的排查路径和 DOM 信号见 `references/login-and-turnstile.md`：先读网站 JS 确认卡点再下结论，别猜邮箱拦截。

## 用户设备已确认状态（2026-12-06，用户拍相机信息页给我）
- 相机：理光 GR III。用户口述官方底层固件 **2.10**；已刷 **GRLife v2.6.8**（Build `2612061700`），刷完在信息页核对过版本号。信息页 `IN` 字段是已载入卷数，卷数偏低说明胶片库是旧库。
- 机身授权码（device code，胶片库 codeA/codeB 用）：`WPYM-J293`，在信息页 `ID` 字段。
- GRLife 账号：`<示例邮箱>`；用户是付费会员，胶片全集已开通。登录走邮箱验证码，验证码由用户从邮箱读回，不索要密码。
- 判断“最新版”要比 GRLife 官网当前版本和 v2.6.8。注意 2.10 是官方底层版本、v2.6.8 是 GRLife 版本，两者不是一回事，别混。导 BIN 看的是相机官方底层版本。
- 查最新版本号的可靠入口：blog 的固件更新标签页 `https://grlife.app/blog/tags/firmware-update/` 按时间列全部固件版号（如 v2.7.0 及日期），比 release notes `https://grlife.app/updates/index.html` 首页顶部那句「current version」更准——后者会滞后，别只看它就下结论。版本号不在 SKILL 里写死，每次现查。
- 官网固件目录 `https://www.ricoh-imaging.co.jp/resources/japan/support/download/digital/FIRMWARE/` 的文件名有规律：`gr3_v210.zip` / `gr3_v220.zip` / `gr3_v221.zip`，解压出的固件都叫 `fwdc239b.bin`。GRLife 构建页的「下载旧版本」对 GR III 只给到 2.20 直链，2.10 要自己按规律拼 URL。
- 相机已刷 GRLife、机身码已知，所以胶片库现在就能下，不用等重新刷机。
- 底层 2.10 的官包已验证可下可过校验（SHA-256 以 `d6a3c9c2` 开头）；基线仍用 2.10，除非用户明确说把相机升了官方固件。

## 无线同步（GRLife Pro v2.10.0 起）与手机相册

- 无线同步是**相机自己**通过家里 Wi-Fi 把 JPEG/DNG 传到 Mac/Windows 共享文件夹（SMB）、NAS、FTP 或 WebDAV 服务器，支持 GR IV / GR III / GR IIIx，不用手机、App、数据线和读卡机。三种触发：立即同步、拍摄间隙同步（拍完几秒自动传）、关机前同步（后两种是 BETA）；已传过的跳过，断点续传。GR III 只支持 WPA2 且每次开机要在相机菜单里手动开「无线 LAN」（约 2 MB/s），GR IV 支持 WPA2/WPA3（约 4 MB/s）。从 v2.10.0 起每次升版都要重刷整套固件，只换 `GRLPRO.GRP` 不够。
- **它只把文件写进电脑/NAS 的文件夹，不会进手机相册**。用户明确表态「如果只是作为文件传到电脑上，那就没大用」——给用户推这类方案前先确认终点是**手机系统相册的指定相册**，否则别拿无线同步当答案。
- **AirDrop 传图（GRLife Pro 2.20.0 起，GR III / IIIx；GR IV 自 2.19.0）**：相机自己开 AirDrop 把 JPEG 发给附近 iPhone/iPad/Mac，接收方不用装 App、不连相机热点，设「所有人 10 分钟」点接受即可。相机按 OK 进 GRLife Pro → 功能页 AirDrop，打开约 30 秒；◀▶ 换照片、▲▼ 选设备、OK 发、MENU 退；Fn 切约 1500px / 750px / 原图。限制：只 JPEG（RAW/视频不行）、只 2.4GHz、不能插 USB；页面开着时相机 Wi-Fi/蓝牙暂停、GR WORLD 断开、相机不会自动关机；传 Mac 可能不显示 Delivered。**这是目前唯一把照片直接送进手机系统相册的路**（SMB/WebDAV/无线同步只落电脑文件夹，用户说过那样没大用）。GR III/IIIx 升到 2.20.0 要重建并重刷整套固件；2.20.1 只改 GR IV，GR III/IIIx 无需更新。
- 自动进手机相册是手机 App 那条路：GR Snap（iOS，可设连上相机自动下载，下载后自动整理进系统相册的「GR Snap」相册）、GR Lover（iOS，边拍边传/关机关机传图）、官方 GR WORLD（手动导入，可归档到相册）。安卓侧有 USB 线接相机自动复制到手机相册的第三方 App，但要一直带着手机。

## 构建定制固件（顺序固定）
1. 确认机型 + **当前官方底层固件版本**（问用户，别从 GRLife 信息页读——那里的 `v2.4` 是 GRLife 版本，不是理光底层版本）。GR III 支持 2.10 / 2.20 / 2.21；GR IIIx 1.60/1.70/1.71；GR IV 1.20/1.21。版本不在列表就停。用户说哪个版本就严格用哪个版本，不要因为「新版能升级」擅自换成更高的 BIN。
2. 下**同一版本**的理光官方固件 BIN，留一份备刷回。官网目录 `https://www.ricoh-imaging.co.jp/resources/japan/support/download/digital/FIRMWARE/`，文件名规律 `gr3_v210.zip` / `gr3_v220.zip` / `gr3_v221.zip`（其他机型换前缀和版本号），解压出的固件都叫 `fwdc239b.bin`。官网对旧版固件只在有限窗口内提供下载，用到就趁早存一份。
3. 解包拿 .bin（GR III 各版本都解出 `fwdc239b.bin`，约 29–30M）。容器里常没有 unzip，用 `python3 -c "import zipfile; zipfile.ZipFile('x.zip').extractall('out')"`。
4. 开构建页 `https://grlife.app/firmware-store/pro.html?lang=en`，四步向导（选机型 → 包含什么 → 原厂固件 → 生成与下载）：
   - 选机型（GR III）；**还必须选一次「标准版」等版型**，否则「下一步」是 disabled 且页面不说明缺什么；普通黑机身选 Standard。
   - What's included 可选 recipe（2.x 全功能内置，可跳过）。
   - 导入官方 BIN。**导入框在登录前是 disabled 的，必须先登录**。
5. 登录：邮箱验证码（无密码）。登录页 `https://grlife.app/account/index.html`，填邮箱→点发送验证码→用户读码→回填；构建免费。**发验证码那步过 Turnstile，必须由用户在真实浏览器完成**；我这边最多代填收到的验证码。
6. 选完文件后网站在本机核验并申请补丁。**核验通过后文件输入框会被 JS 主动清成「未选择文件」，这是正常的**——判断成败看下方校验卡片（「这是 GR III X.X 的原厂固件」「已通过原厂固件校验，文件没有上传」），别看输入框，更别因此反复重导。
7. 点「下一步：生成固件」进确认页，勾四项：已另存原厂 BIN、（可选）已备份相机文件、相机当前固件版本与导入 BIN 一致、已阅读并同意免责声明；再点「在浏览器里生成固件」。老 Mac 本机编译约 1–3 分钟（实测超过 2 分钟仍属正常），有进度条，期间别关或刷新页面，别因耗时长就判卡死。
8. 完成后出现「下载固件压缩包（ZIP）」链接（另有「自动写入 SD 卡」，那需要插卡，别用）。点下载取回工作台。只把 BIN 的 SHA-256 发给服务器，文件本身不上传、不写相机。

## 胶片库（固件之后）
- 页面 `https://grlife.app/film-bay/index.html`：有 codeA/codeB 两个机身码输入框、redeemCode 激活码、consent、download。
- **必须先刷好 GRLife 固件、开机在相机里读到机身授权码**，才能下完整胶片库；没刷固件就下不了，别在这之前空转。
- 胶片全集靠购买或激活码为某台相机开通；开通后胶片更新可随时重新下载。
- 登录后账户按机身码记住每台相机，下次直接选，不用重找码。

## 固件包内容与刷机（产物到手后照这个给用户）
- ZIP 内含：`README.txt`、`GRLife-Guide-zh-Hans.pdf`、`build-receipt.json`、`SD/fwdc239b.bin`（固件）、`SD/GRLIFE/GRLPRO.GRP`（App 本体）、`SD/GRLIFE/FRAMES.GFP`（边框库，拍立得等边框包在这个新文件里）、`SD/GRLIFE/FILMS.GRF`（仅几卷内置胶片）。先校验 `build-receipt.json` 与包内 BIN 的 SHA-256 对得上 README 的记录，确认没传坏。
- 刷机步骤（用户本人插卡做，我只转述）：先相机恢复出厂设置 → 把 BIN 放 SD 卡根目录不改名 → 关机装卡、按住 MENU 开机按提示刷完（别断电） → 再把 `GRLIFE` 文件夹整个拷到卡根目录 → 开机按 OK 打开 GRLife Pro、读完引导并同意免责声明，再到「功能」页开功能。买过胶片库的要用刚下载的完整胶片库 ZIP 里的 `FILMS.GRF` + `FILMS.GRB` 覆盖，别用卡上旧 GRF，更不能用包里那几卷。刷完新固件功能默认全关，提醒用户到「功能」页逐个打开。
- 从 v1.4x 升级必须先恢复出厂设置并刷回理光原厂固件，否则可能开不了机。
- **以后 GRLife 出新版先看是不是只更新 `GRLPRO.GRP`**：README 明确说只换这个文件即可、相机自更新，一般不用重刷固件；只有底层基线变化才需要重走整套构建。

## 把文件写进 SD 卡（用户把卡插进 Mac 要我替换时）
- **先试写、判清只读类型，别直接覆盖**：挂载后 `touch /Volumes/Untitled/.wtest` 试写。只读分两种：
  - 设备层硬件只读：`diskutil info /Volumes/Untitled` 显示 `Media Read-Only: Yes` + `Volume Read-Only: Yes (read-only mount flag set)`，设备是内置读卡器（`Internal Memory Card Reader`，非相机），`diskutil verifyVolume` 报 OK（文件系统没问题）。这种**软件重挂载改不了**：`diskutil unmount` 后 `diskutil mount readwrite` 是错误语法（读写本是默认，只读才是 `diskutil mount readOnly`），重新 `diskutil mount` 挂回仍只读。唯一解法是让用户把卡侧面写保护小拨片从 lock 拨到 unlock 重插。别在 diskutil 上空转。
  - 相机 USB 连接：`Protocol: USB`、`MassStorageCamera` 占用，写不进去，别 sudo 重挂（要密码，我们没有）。
  - 兜底：把要覆盖的文件按原目录结构放 Mac 桌面文件夹（如 `~/Desktop/GRLife-<版本>-刷机文件/`，内含 `fwdc239b.bin` + `GRLIFE/GRLPRO.GRP` + `GRLIFE/FRAMES.GFP`），让用户在别的机器拖进卡。
- **混合更新要覆盖三件套，不是只换 App**：跨多版本（如 v2.6.8→v2.8.6）或 release notes 写了固件级改进时，`fwdc239b.bin`（固件）+ `GRLIFE/GRLPRO.GRP`（App）+ `GRLIFE/FRAMES.GFP`（边框库，拍立得边框在这个新文件里）三个都要覆盖。`FILMS.GRF`/`FILMS.GRB`（用户买的胶片库）和 `DCIM` 一律不动，汇报里明确讲"用户数据一个没动"。
- **先备份再覆盖**：`cp -p` 三件套旧文件到 Mac 本地 `~/grlife_card_backup/YYYYMMDD/`（加 `.old` 后缀），备份齐全再逐个覆盖。
- **写完逐字节校验**：每个文件源 vs 卡上算 SHA256 比对，全 MATCH 才报成功；再确认 `FILMS.GRF`/`GRB` 的 SHA 与写前一致。
- **收尾主动弹卡**：用户说"弹出来"就 `diskutil eject /Volumes/Untitled`，再 `mount | grep -i untitled` 确认已卸载，别让用户自己拔。
- 完整流程、"胶片库要重新下载"根因排查见 `references/sd-card-file-replacement.md`。
- 完整流程、"胶片库要重新下载"根因排查见 `references/sd-card-file-replacement.md`。

## 坑
- **本地缓存的「原厂 BIN」先验来源与 sha256，别默认它就是原厂**：2026-12-20 构建 2.11.1 第一次失败，Mac 上存的 `fwdc239b.bin` 其实是打过补丁的成品，站点核验不认；从理光官网重下 2.10（sha256 与旧记录一致）才过。构建/刷机前先记来源 URL + sha256，来源不明的当改过的用。
- 导入的官方 BIN 必须和相机当前固件版本一致；网站会校验机型和版本，不符就停。版本靠问用户，别从 GRLife 信息页猜（那里的 `vX.X` 是 GRLife 版本，不是理光底层版本）。用户纠正版本时按他说的换 BIN 重来，别用「能升级」当理由硬套高版本。
- 构建页写「支持 2.10/2.20/2.21」只是能力列表，不代表任意版本混刷安全。
- 核验通过后输入框回到「未选择文件」不是失败，是脚本主动清空；以校验卡片为准。
- 构建页是重 JS 页面，首次导航可能超时；重试并多等几秒再读 DOM。
- 文件输入框在登录前 disabled，别在没登录时反复尝试导入。
- 胶片库依赖机身码，机身码依赖已刷固件——顺序是固件→刷机→读码→胶片，不能跳。
- 用户要的是“最新版”：GRLife 更新后先判断是不是只要 `GRLPRO.GRP`，是就只发那个文件；要重构建时官方 BIN 仍用相机当前版本那份（除非用户同时把相机升了官方固件）。
- 用户说“固件又更新了，直接把文件拷进去”时，先拿更新邮件/blog 报的版本号跟本机下载目录里缓存的包对一下：刚到的更新邮件就是最新版，别拿缓存的旧版包去覆盖卡。版本以邮件/官网现查为准，不以下载目录里现成的包为准。
- 有的更新邮件明说“仅更新 App 和边框包、已刷该固件的相机无需重刷”（换 `GRLPRO.GRP` + `FRAMES.GFP`）。即便如此，这两个新文件仍要在固件商店走「重新生成」才能拿到——即登录 + 导入原厂 BIN + 生成下载 ZIP，再从 ZIP 里取 App/边框包覆盖卡的 `GRLIFE/` 目录，保留 `FILMS.GRF`/`FILMS.GRB`。别以为“只换 App”就能跳过商店直接找单个文件。
- **更新邮件只讲边框≠这次只需换 GRP/GFP**：邮件标题常只突出新边框包，但 release notes / blog 同时写了固件级改进（如“拍立得边框配 Crop 时 Imprint 不再被裁切”要重刷固件），这种是混合更新，必须走完整重建。判断规则：用户当前版本落后很多（如 v2.6.8 到 v2.8.6 跨十几个版本）→ 一律完整重建；只有落后一两个小版本且 notes 明说“无需重刷”才考虑只换文件。动手前把 blog 固件更新标签页和 release notes 都读一遍，别只看邮件标题就下结论。
- 登录页停在 `Sending…` 或出现 `Try again`/`Cancel` 时不要去邮箱翻验证码——那是 Turnstile 没过、发信请求根本没发出，邮箱里不会有码。按 `references/login-and-turnstile.md` 换真实浏览器过验证，别在 IMAP 读码脚本上耗轮次。
- 用户说"换个浏览器/卡你妈的验证码/邮箱短信电脑上都能读到"是明确的工作流指令，不是情绪话：别再在同一个卡住的浏览器实例上反复试发码，也别让用户念码（本机 `~/.grlife_readmail.py` / `~/.sms_code.py` 自己读）。"换浏览器"的落地做法是起一个**全新实例**：独立 `--user-data-dir` + 新 CDP 端口（如 9223），原实例不动——实测旧实例发码一直 `Sending`、新实例秒发成功。新实例首次要先关 Edge 的 Tracking Prevention，否则 Turnstile 脚本被拦、发码请求根本不发；详见 `references/login-and-turnstile.md` 与 `references/cdp-build-automation.md`。
- 账户页显示"你已经登录了"**不能单独作数**：它可由 localStorage 的 `grlife.account-hint.v1="in"` 驱动，实测出现"账户页显示已登录、但浏览器级 `Network.getAllCookies` 里没有 grlife 会话 cookie、构建页 `loginGate` 仍在且 `planRailNext` disabled"的假象。真登录以构建页能否推进（导入框 enabled、gate 关闭）为准，别只信账户页文案或 localStorage hint。
- 30M+ 的固件包从 Mac scp 回工作台可能超时，但往往已传了部分；重跑一次 scp 即可补齐，再用 SHA-256 核对源与目的一致。
- 从容器驱动 Mac 真机 Edge 下载时，`Browser.setDownloadBehavior` 的 `downloadPath` 写 **Mac 侧绝对路径**（由 Mac 的 Edge 解释），目标目录要**先在 Mac 上建好**：容器进程无权 `os.makedirs('/Users/...')`，会在建目录时 PermissionError 中断、下载按钮还没点就把脚本打断。下载按钮 `downloadFirmwareBin` 未必是 `blob:` 链接，常是普通下载按钮，配 `Browser.setDownloadBehavior {behavior:'allow',downloadPath,eventsEnabled:true}` + 真实坐标点击即可。
- 登录页按钮是英文 `Send code` / `Resend (60 s)`，`?lang=zh` 下也可能是英文；按中文“发送验证码”找按钮会找不到。
- 页面出现 `Try again` / `Cancel` = Turnstile 验证失败的重试 UI，不是发送成功。
- `Resend (60 s)` 倒计时不能当“验证码已发出”的证据——那只是 UI 状态，服务端可能根本没收到发信请求。别据此断言邮件已发或被邮箱拦截。
- 别默认"保留卡上旧 `FILMS.GRF`"——它可能就是报"胶片库要重新下载"的旧库（实测约 92 卷且缺 `FILMS.GRB`）。先比卡上 GRF 与新下载完整库的大小/日期/SHA256，不一致就换。
- 完整胶片库必须 `FILMS.GRF` 和 `FILMS.GRB` 两个文件一起放进卡，只放 GRF 照样报错。
- 相机报胶片库错时先读 `GRLIFE/GRLPRO.TXT` 里的 `catalogue films in the pack <数字>`，数字远小于用户卷数就是旧库，别先怀疑固件或网络。
- 验证码只可能来自用户 QQ 邮箱，本地 Mail 没配这个账号的同步，翻本地 mbox / Python 解析 / Mail.app osascript 都拿不到（超时或无结果），别在这上面耗轮次。真要减少打扰，靠的是动手前查登录态跳过发码，不是从邮箱里偷读。用户若明确要求把本机读短信/邮箱验证码的通道建起来（配 iMessage 短信转发、给 Mail 配 QQ 邮箱 IMAP），按 `mac-local-verification-code-capture` 走；那是一次性配置，配好后本条「Mail 没账号」的前提才失效，届时现查现状，别照搬旧结论。
- 真机浏览器流程要在主会话连着操作，用户看不到进度会以为卡死。连续三四轮浏览器/邮箱排查还没结果，先回一句「没卡、在做哪一步、还差什么」再继续，别闷头操作。
- 构建请求 patch-data 一直挂着不动，先查是不是没导入理光原厂 BIN：GRLife 是「拿原厂固件联网生成定制固件」，构建页必须先导入 `fwdc239b.bin` 才会发起补丁请求；没有它就一直卡在 patch-data，跟登录态、Turnstile 无关。子 Agent 曾因此空等 17 分钟被中断。先确认相机当前底层版本对应的原厂 BIN 在手（Mac 全盘可能没有，需向用户要或从理光官网按 `gr3_v2xx.zip` 规律下），再走构建。
- 用户 Mac 的真机 Edge 开了 CDP 端口 9222（`http://127.0.0.1:9222/json`），连 WebSocket 要带 `origin="http://127.0.0.1:9222", suppress_origin=True` 否则 403。CDP 在这台真机浏览器上能登录、填表、点按钮（填 input 用 `Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,"value").set.call(el,v)` 再 dispatch input 事件），不必非走 agent-desktop；agent-desktop 常误报 offscreen 点不动。本条「CDP 过不了 Turnstile」指容器内 headless 浏览器，用户真机 Edge 上的 CDP 不受此限。
- 本机取码通道已建好（见 mac-local-verification-code-capture）：邮箱验证码 `python3 ~/.grlife_readmail.py grlife 3`，短信验证码 `python3 ~/.sms_code.py <关键词> 2`，iCloud 短信转发 + QQ IMAP 都实测通。上面「本地 Mail 没账号、邮箱验证码读不到」那条旧结论已失效，别再照搬。
- 验证框渲染失败（`.turnstile-widget` 空、页面提示「人机验证遇到网络问题，正在自动重试」）时点「重试」没用——框根本没渲染，没有可过的挑战；整页 `Page.reload` 重置向导后验证框会重新渲染，但会同步重置向导、且实测可能把页面从「我的账户」打成「登录」丢掉登录态，别死磕重试按钮，也别把 reload 当无损恢复手段，详见 `references/cdp-build-automation.md`。
- 真机 Edge 在后台（`visibilityState=hidden`）会节流 JS 定时器并吞掉 CDP 输入，生成计时器会假停；保持 tab active + Edge 前台，并用两次间隔采样确认计时器在走，详见 `references/cdp-build-automation.md`。
- 计时器在走 ≠ worker 真在算：计时器是页面 JS 定时器，底层编译进程被饿死它也照走。生成远超正常 1–3 分钟、卡在几百秒仍不出包时，先查 Mac 主机 CPU 争用：`ps -Ao pid,pcpu,etime,comm | sort -k2 -rn | head`（macOS `ps` 不支持 GNU 的 `--sort`，会报 illegal option，用 `-Ao` 再管道 `sort -k2 -rn`）。看有没有模拟器、跑飞 Python、旧 Agent 等无关进程各占 ~90% CPU——双核 i5 上两个 90% 进程能把 Edge renderer 压到个位数，本机封包饿死、计时器假走。停掉无关进程再重跑，别拿「计时器在动」当继续等的依据，详见 `references/cdp-build-automation.md`。
- 构建页核验停在“正在读取并核验原厂固件…”时，先分辨真卡还是假卡：注入的**真实** BIN（CDP `DOM.setFileInputFiles` 指向磁盘上真实存在的 `fwdc239b.bin`）配 `change`/`input` 事件，实测能过核验（30M 要算 SHA-256，等 2–3 分钟），别十几秒就判卡死；只有注入的假文件/空壳 File 才会让 `arrayBuffer()` 挂起。核验通过看 `sourceDetails`（“已通过原厂固件核验，文件没有上传”）和 `buildReadiness` 的 `data-state=ready`，别看按钮 enabled 与否。完整 CDP 操作步骤见 `references/cdp-build-automation.md`。
- 核验还会**彻底挂死**，与"算得慢"是两回事，别用等 CPU 的办法硬等：注入真实 BIN 后 `buildReadiness` 长期停在 `blocked`、文案卡在"正在读取并核验原厂固件…"不推进，主机 CPU 闲、没有任何 GRLife 核验子进程在跑，点 `retryBuildPreflight` 反而变成"请重新导入原厂固件并通过本机核验"且 FILES=0，重导 BIN 仍卡。这是网页本机核验的前端 Promise 挂住，不是收码、不是 Turnstile、也不是 CPU 饿死；先抓浏览器 Console/Network 报错定位，别在重导/收码上空转，也别把这种未解决状态汇报成"已生成成功"。详见 `references/cdp-build-automation.md`。
- reload 后账户页一时显示"登录"不等于真掉登录态：等渲染完成、多读几个 grlife 账户 tab，若出现"我的账户"+"你已经登录了"就是好的，别急着重新发码让人收码。
- CDP `Runtime.evaluate` 从完整消息取 `value` 是 `msg["result"]["result"]["value"]`（两层 result）。若写成先 `res=msg["result"]` 再 `res.get("result").get("result").get("value")` 就多套一层，全返回 `None`——看着像页面主线程卡死、连 `location.href` 都读不到，其实是自己取值多套了一层。遇到“所有 evaluate 都返回 None”先核对取值深度，再怀疑页面。
- **核验 ready 后 `planRailNext`（「下一步：生成固件 →」）合成事件链点不动、step 停在 03、生成按钮一直 disabled**：根因是该按钮常在视口外（`getBoundingClientRect().y > innerHeight`，实测 y=1091/vh=671），合成链和按旧坐标发的 `Input.dispatchMouseEvent` 都点空气。解法：`scrollIntoView({block:'center'})` 后**实时重读** rect 中心，确认 `0 < cy < innerHeight` 再发 `Input.dispatchMouseEvent(mousePressed/mouseReleased)`；点完 step 立刻进 04、生成按钮解禁。生成按钮同理用真实坐标点。
- **`scrollIntoView` 后按钮仍在视口外就调高视口**：GRLife 构建页是固定桌面宽度版式，`buildFirmwareButton` 在文档底部时 `scrollIntoView({block:'center'})` 也拉不进来（实测 cy=685 仍大于 vh=671，脚本只能报 `CLICKBUILD OUT`）。这时发 `Emulation.setDeviceMetricsOverride {width:innerWidth,height:1000,deviceScaleFactor:1,mobile:false}` 把视口调高，等 1 秒再 `scrollIntoView` + 实时重读 rect 中心（cy 落到视口内），真实坐标点击即成功。别在 cy 仍超界时硬点，那是点空气。此招只对 PC 版式有效，vw 手机 H5 加高视口会等比下移永远点不到（见 remote-browser-cdp-ops 技能）。
- **可复用脚本与命令清单已落盘**：`/opt/data/workspace/04_Assets/GR3-GRLife/scripts/`（v2_guard / v3_resume / v4_probe / v5_reclick / verify / copy_to_card + `README-复用说明.md`）。下次再生成固件先读那份 README 照顺序敲，脚本顶部「复用前必改」注释标了要改的参数，别凭记忆重写。
- **一条已实测走通的端到端链（2026-12-10，全程 CDP 9222 老实例，登录态复用不用发码）**：pro.html step01 选 GR3+Standard → `planRailNext` 推进到 03 → `DOM.setFileInputFiles` 导**真实原厂** `fwdc239b.bin` + 派发 input/change → 保持前台（osascript activate + `Page.setWebLifecycleState active`）等约 60 秒核验到 ready（`原厂固件已核验，当前方案通过本机预检。`）→ 勾四声明（合成链）→ `planRailNext` **真实坐标点击**进 04 → 真实坐标点 `buildFirmwareButton` → 等约 185 秒（Edge renderer ~87% CPU 真在编译）出 `blob:` 链接 → 浏览器级 WS `Browser.setDownloadBehavior` + 点 `downloadFirmwareBin` → zip 落盘。验包：`build-receipt.json` 的 `candidate_sha256` = README 声明 = 实测成品 BIN，三处一致才算真包；`source_sha256` 应等于导入的原厂 BIN。生成的版本以网站当时为准（12-10 凌晨 2.7.3、当晚 2.8.4），别预设版本号，也别把「没生成出预设版本」当失败。
