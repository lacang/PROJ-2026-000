# 各站登录通道实测

站点改版很频繁，这里的结论都是**读登录页 DOM 得到的**，不是猜的。动手前重新读一遍页面结构确认，别直接照抄。

## 能走通的

**neworld.tv（代理机场）**
- 登录页 `https://neworld.tv/auth/login` 是 Dashmix 模板，四个框：`注册邮箱`（type=email）、`登入密码`（type=password）、`未设置两步验证可留空`（name=totp）、`输入图形验证码`。按钮「登入」。
- 两步验证没设就留空；图形验证码框在 DOM 里但 `getBoundingClientRect()` 宽高为 0（隐藏）——当前没有图形验证，不用识别。若真显示出来再截图自己识别。
- 填表用 React 原生 setter + `input`/`change` 事件（见 humanized-cdp-ops 参考页），`el.click()` 提交即可，按钮不拦脚本点击。
- 登录成功判据：URL 跳到 `https://neworld.tv/user`，正文出现「剩余流量」「账户余额」「每日签到」。
- 登录态是会话型，Cookie 里的 `uid`/`token` 常只有一天有效期；过期重新登后立刻重导离线 Cookie。账号密码在 `<本机凭据文件>.md` 的 neworld 条目。

**火山引擎（console.volcengine.com）**
- 登录页顶部有两个 tab：「账号登录」（账号名/ID + 密码）」和「手机号登录」。
- 切到「手机号登录」后是 `请输入手机号` + `请输入验证码` + 「获取验证码」三个元素，标准短信通道。
- 页面还挂着「抖音」「飞书」OAuth 入口：若该第三方身份没在火山注册过，扫码后会落到「当前登录方式尚未注册过火山引擎账号」的注册引导，登不进控制台。用户自己的火山是手机号账号（用户说平时直接用手机号登录），直接走手机号登录，别在这个 OAuth 入口上耗一轮。
- 发码按钮「获取验证码」是 `SPAN`。点完若文案仍是「获取验证码」、没有秒数倒计时，别据此判定没发出去，先让用户确认短信是否到达——UI 不刷新和真没发是两回事。
- 切 tab 用 JS `el.click()` 就够（这个站不拦脚本点击），不用发鼠标事件。
- 登录成功的判据：URL 跳到 `console.volcengine.com/finance/overview`，正文出现「可用余额」「月度消费」「可开票金额」。
- 余额就在首页正文前 900 字里，不用点进账单页；后面的资源包列表全是 `¥ 0.00`，别拿它当余额。

**小红书创作者（creator.xiaohongshu.com）**
- 默认就是「短信登录」：手机号 + 验证码 + 「发送验证码」，另有「请选择选项」的下拉（区号，默认 +86 不用动）。
- **必须先勾协议 checkbox**（`input[type=checkbox]`），不勾发码按钮无效。勾选用 JS `c.click()` 即可。
- 发码成功的判据：按钮区变成纯秒数倒计时（如 `176s`），此时按「发送验证码」这几个字去找按钮会找不到，别误判成失败。

**拼多多（mobile.yangkeduo.com/login.html）**
- 登录页两个 tab：`.phone-login` 和 `.qrcode-login`，激活的那个带 `data-active="yellow"`。手机表单是 `input[placeholder=手机号码]` + `input[placeholder=验证码]` + `发送验证码` 按钮 + 协议图标 `i.agreement-icon`。
- 手机号/验证码用 React 原生 setter + `input` 事件填入，逐字回读 value 确认，别只比长度。
- 协议 `i.agreement-icon` 用 **JS `el.click()`** 勾上（class 从 `agreement-icon` 变 `agreement-icon checked`）；在这个元素上按坐标发 mouse click 反而不生效。
- `发送验证码` 按钮对合成事件免疫，JS click / mouse click / touch 都点不出倒计时——别反复磕，让用户扫码或自己点。回读按钮是否变成「重新发送(N)」倒计时来判断短信是否已发：倒计时出现就是发了，哪怕当时没看到任何反馈。
- 登录按钮 JS `click()` 不跳转；真实 mouse click 后要延迟几秒再查，靠标签 URL 是否离开 `login.html`、标题是否变「个人中心」判断成功，别拿点击瞬间的 body 文本下结论。
- 成功判据：URL 跳 `personal.html`，标题「个人中心」，cookie 数比登录前多 1。

## 走不通的

**腾讯云（cloud.tencent.com/login）**
- 登进控制台之前先看元数据，别把「没登录」当成「什么都拿不到」：容器内 `curl http://metadata.tencentyun.com/latest/meta-data/{instance-id,instance-name,placement/zone,placement/region,instance/instance-type,payment}` 能直接读实例 ID、机型、可用区和计费方式（实测 ins-hl7npdxj / SA2.LARGE8 / ap-beijing-7，基础网络实例），无有效响应才说明本机不是腾讯云实例。**套餐里的月流量额度、账单、超额费用 metadata 不给，只能登控制台看**；报告时把两部分分开写。
- 「微信登录」是默认 tab，二维码在 `open.weixin.qq.com` 跳域 iframe 里、且落在首屏下方（780×437 视口约 y=100–300）；iframe 是 OOPIF、`Page.getFrameTree` 看不到它，先滚动再按父页面 iframe rect 截图裁图（见主技能登录通道节）。
- 入口：微信登录、邮箱登录、QQ、小程序公众号、子用户、通行密钥。会话型登录，重启浏览器常被踢回登录页。
- 「邮箱登录」下是 `请输入邮箱地址 / DNSPod账号` + `请输入腾讯云账号密码` 两个框，没有验证码入口。切 tab 用 `el.click()` 即可（不拦脚本点击）。
- 提交按钮在表单 action 容器里（`accsys-tp-btn--primary`，居中坐标约 y=458），**不是**页面顶部导航那条 y≈28 的「登录」——按文字点会命中导航、提交不发生，要用表单容器内按钮坐标并用 `elementFromPoint` 确认命中。
- 实测：用凭据库里的 QQ 邮箱 + 该邮箱在凭据库存的密码（Z-Library 条目下）登录，返回「账号不存在或密码错误」——那个密码是 Z-Library 的，不是腾讯云的。凭据库没有腾讯云专用密码条目。
- 结论：没有腾讯云专用凭据时别循环试密码（锁定风险）；请用户本人扫码或补录腾讯云账密。用户坚持「凭据在你那」时先核实凭据库是否真有该平台条目，没有就如实说，不拿别平台密码硬凑。若用户开屏微信扫一次，扫完 cookie 在浏览器里，CDP 可直接读。
- 登录成功判据：URL 离开 `cloud.tencent.com/login`，正文出现「可用余额」「费用中心」「账单」。

**微信读书（weread.qq.com）**
- 页面上的「登录」是 `A` 标签，`href` 为 null，`el.click()` 和鼠标事件都不打开弹窗。
- 真正的登录界面在点击后出现的 iframe：`open.weixin.qq.com/connect/qrconnect?appid=...`，约 300×377。**只有微信扫码，没有验证码/密码**。
- 判据：`document.querySelectorAll('iframe')` 里出现 `open.weixin.qq.com`，就是这条路对脚本关死了。

**抖音创作者（creator.douyin.com）**
- 登录页有「验证码登录」tab，切过去后有手机号 + 验证码两个框，「获取验证码」是 `SPAN`。
- 该按钮的 `__reactProps$*` 里**只有 `onMouseDown` 和 `onKeyDown`，没有 `onClick`**，且 `DOMDebugger.getEventListeners` 返回空（事件委托在 React root）。
- 填好手机号后发 `mousePressed`、发 `click`、直接调 props 的 `onMouseDown`，三种都不产生任何网络请求（`Network.enable` 抓 9 秒，0 请求）。结论是行为检测拦住了脚本手势，**这条不要继续磕**，直接告诉用户网页端登不上。
- 旁边还有 `rc-verifycenter`（滑块验证中心）的 iframe，虽然默认 `0×0` 不可见，但说明这个站的登录链路上挂着验证服务，成功率本来就低。

## 通用判据

- 判断「登录态」别靠页面能不能读到文字：未登录的首页也能读到分类、书籍数。看 `document.cookie` 数量（微信读书未登录只有 2 个匿名 cookie）、正文里有没有「登录/扫码登录」、URL 在不在 `/login`。
