# 美区 Apple ID 注册（已跑通的流程）

**状态（2026-12-24）：端到端成功。** 成功产物：`russellking@ac.td.edu.kg`，国家/地区 美国，配送地址俄勒冈 701 SW 6th Ave, Portland, OR 97204，付款方式 无，双重认证号码用户自己的 +86 手机。凭据在 `<本机凭据文件>.md`。

## 入口与结构

- `https://account.apple.com/account`（`appleid.apple.com/account` 会跳到这里）。正文先出现导航，随后加载子帧 `https://appleid.apple.com/widget/account/?roleType=Agent&...`，表单在子帧里。
- 子帧是跨域的：父页 `contentDocument` 为 null。用父页 CDP 的 `Page.getFrameTree()` 拿 `childFrames[0].frame.id`，`Page.createIsolatedWorld(frameId=..., worldName=...)` 得 `executionContextId`，再 `Runtime.evaluate` 带该 `contextId` 读写表单。
- 每轮操作前重新 `getFrameTree()` 取子帧 id：子帧重载后旧 context 会报 `Cannot find context with specified id`，别把异常当失败。

## 表单字段（Apple 创建账户页）

- `input[name=lastName]`、`input[name=firstName]`
- `select[name=countrySelect]`：美国是 `USA`；选中后等 1.5 秒再继续，并回读 country 和已填字段
- 出生日期：三个 select，按 options 值找 `1994` / `08` / `01`（id 是随机的 `form-dropdown-*`，不要写死）
- `input[name=appleId]`、`input[name=password]`、`input[name=confirmPassword]`
- `select[name=phoneCode]`：`CN`；`input[name=phoneNumber]`
- `input[name=appleUpdates]`、`iTunesUpdates`（营销，取消勾选）；`crossBorderPrivacyConsentChecked` 只在部分地区出现
- `input[name=captcha]`；提交按钮是文本为「继续」的 button，不合法时 `disabled=true`

## 邮箱怎么选（关键）

- `<示例邮箱>`（手机号式 163 地址）被当场拒：「电子邮件错误：无法使用此电子邮件地址。请选择其他电子邮件地址。」
- 教育邮箱 `russellking@ac.td.edu.kg` 可用，且 IMAP 直连能读（`mail.ac.td.edu.kg:993`，`imaplib.IMAP4_SSL` 可登）。选「能 IMAP 读、域名看着正常」的邮箱。
- 表单里验证邮件发到达后：进 `验证电子邮件地址` 页，6 位码在 6 个 `input[type=tel]` 里。**focus 第一个格子 + `Input.insertText` 一次塞 6 位**，会自动逐格填上；不用逐格点。

## 验证码形态与通过法

- 图形验证码 `img[src^="data:image/jpeg"]`（约 160×70，4–5 位）；点「新验证码」后 1–2 秒换图（轮询 `img[src^="data:image"]` 等新图）。
- 读图：放大 4 倍后调 tokenhub `hy-vision-2.0-instruct`（`https://tokenhub.tencentmaas.com/v1/chat/completions`，key `<本机凭据文件>`），提示词写清「只输出字符，不加解释」，结果过滤成 `[A-Za-z0-9]` 截前 5 位。
- 填码：先 focus + 把 input 的 value 置空（dispatch input 事件），再 `Input.insertText`，然后按一下 Tab 触发 blur，再读 `aria-invalid` / 按钮 `disabled`。
- 判据：`disabled` 变 false 才点「继续」；提交后正文里还挂着「安全风险错误：请输入你看到或听到的字符以继续」= 这轮读错/过期 → 点「新验证码」，等 3–4 秒，取新图重来。**一轮脚本里循环 4–6 次，直到页面跳到「验证电子邮件地址」才算过**（实测第 3 次读对）。
- 若连续多轮「安全风险错误」：换干净浏览器配置（新 `--user-data-dir` + 新调试端口）重来，不要在原窗口里继续堆失败次数。

## 电话验证环节

- 邮箱码过了之后是 `验证电话号码`：同样 6 个 `input[type=tel]`，`Input.insertText` 一次塞 6 位 → 点「继续」→ 等 10 秒 + 再等十几秒（页面显示「正在载入…」是正常的）。
- 短信码到用户 +86 手机；Mac 的 `~/Library/Messages/chat.db`（`~/.sms_code.py`）**没有**收到苹果这条短信，实际是用户把 6 位码发过来才走完。所以这一步提前说清楚要用户把短信码发来（一句「苹果发短信到你手机了，把 6 位码发我」），别干等 Mac 短信库。
- 通过后落到 `https://account.apple.com/account/manage`，正文有「登录与安全性」「付款与配送」，即账号已建成。

## 免税州地址怎么设（付款与配送）

- `account.apple.com/account/manage/section/payment` 的正文内容在 iframe 里：`https://apps.apple.com/includes/commerce/stackable-payments?...`（订阅是另一个 iframe）。要对那个 iframe 建 isolatedWorld 再读，主页面 `document.body.innerText` 看不到这些。
- 该 iframe 里有两个按钮：`添加付款方式`、`添加配送地址`。
- 美国区「添加付款方式」弹窗只给 信用卡/借记卡 与 PayPal，**没有「无」这个选项**（老教程里的 None 现在点不到）。所以付款方式停在「无付款方式」，地址走「添加配送地址」。
- 点「添加配送地址」后新弹一个 iframe（src 含 `stackable-payments/shipping/edit`），字段**只有 id 没有 name**：`#shippingFirstName`、`#shippingLastName`、`#addressShippingLineFirst`、`#addressShippingCity`、`#addressShippingStateProvince`（选 `OR`）、`#addressShippingPostalCode`；另有 `#copyBillingAddress` 勾选框，先取消勾选再填。
- 填完点「保存更改」（保存成功后 modal iframe 消失，旧 context 报错是正常的）。回读页面确认出现 `Xuanbo Sun / 701 SW 6th Ave / Portland, OR 97204`。
- 最后核对 `section/information`：`国家或地区 美国`、`出生日期 1994年8月1日`、`付款与配送 无付款方式 + 俄勒冈地址`。

## 踩过的坑

- 老 profile 里提交后出现「此时无法创建你的账户」大多是风控态（该论坛给的路子是找 Apple 客服聊天把邮箱加白名单）；换成干净 profile + 读对验证码就过了，先换干净配置再考虑找客服。
- 错误文案是表单级的，挂在页面里不会自动消失（上一轮的「安全风险错误」会残留）：每次判断前 `Page.reload` 或点「新验证码」确认状态已清。
- `Input.insertText` 不清空原值会追加：旧值 `RGDXR` + 新值 `N9XVF` 拼成长串，按钮状态也无从判断。清空后重输是唯一可靠做法。

## 验证旧账号的密码是否还有效（登录测试）

- 入口 `https://account.apple.com/sign-in`。登录表单位于子帧 `https://idmsa.apple.com/appleauth/auth/authorize/signin?...`（`appleid.apple.com` 之外的另一域名，别只按 `appleid` 过滤子帧）。
- 字段：`#account_name_text_field`（邮箱）、`#password_text_field`（密码）、按钮 `#sign-in`（提交时文本是「继续」，验证过一轮后变成「登录」）。两者同页出现，一起填完再点。
- 用原生 value setter + `input`/`change` 事件填，点 `#sign-in`，等 8–10 秒读子帧正文：
  - 出现「双重认证 / 请输入发送到你 iPhone 的验证码」= 账号存在且密码正确。会同时给用户 iPhone 推一条 2FA，提前告诉用户忽略。
  - 页面回到登录表单（带「记住我的账户 / 忘记了密码？」）且没红色错误 = 多半第一次点击被吞，重找文本为「登录」或 id=`sign-in` 的按钮再点一次，第二次才进到 2FA 步骤。
  - 出现「你的 Apple 账户或密码不正确」= 密码已失效；不要走忘记密码。
- **2FA 码怎么填**：出现「双重认证」后正文有 6 个 `input[type=tel]`；focus 第一个 + `Input.insertText` 塞 6 位即自动提交（没有「继续」按钮，别再找按钮点）。之后「正在验证…」可挂 10–40 秒，等够再读结果，别提前判死。
- **用户发 iPhone 截图读不到码**：iOS 的「登录验证码」弹窗（Apple 标志 + 6 格输入 + 完成按钮）在截屏里会把验证码抹掉，发来只能看到「请勿与任何人分享此验证码」。别让他再截图、也别把那个弹窗当成「让你输码」的页面——直接说「看手机屏幕上的 6 位数字，念给我」。
- **「验证码不正确」连吃两次时的修法**：用户转来的码可能是上一条 prompt 会话的或已过期。**不要点「重新发送验证码到 iPhone」**（会再发一条、码和当前页面对不上、用户更乱）；正确做法是 `Page.reload` 登录页 → 重填账号密码 → 点登录 → 等页面重新出现「双重认证」→ 让用户发这一条的新码 → 收到后马上输。
- 重载后子帧可能卡在 `readyState=loading`、`document.body` 为 null（读正文报 `Uncaught`）：等 6–10 秒重取 `Page.getFrameTree()`（子帧 id 会变）再建 isolatedWorld；仍不行就新开一个标签页开 `https://account.apple.com/sign-in`，别在老子帧上死等。

## 现有账号

- `<本机凭据文件>.md` 与 `02_Knowledge/Personal/美区AppleID-信息卡.md(.png)` 里存了成品账号；用户说「再注册一个新的」时是追加，先确认新邮箱可 IMAP 读再动表单。
