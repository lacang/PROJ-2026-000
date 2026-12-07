---
name: mail163-web-bulk-ops
description: Use when bulk-deleting 163 mailbox rows in web UI.
---

# 163 邮箱网页批量操作

## 前置
- 账号口令存 `<本机凭据文件>`（600），脚本内 `open()` 读取，不得硬编码。
- 登录框在跨域 iframe 内，只能坐标点击 + `Input.insertText`。**坐标会漂**：版面受促销位与滚动位置影响，同一账号框时有 ±10px 位移，写死的坐标必然点空。规则是**先 `capture_screenshot()` 看当前版面再取坐标**，每次重新确认识别位置，不要复用上文数字。
- 登录态**当天第一批调用就用完**：清未读、读验证码、转发这类活全塞进同一个 browser_exec。会话一丢，重新登录大概率无提示地被弹回登录页，比一次多干点活贵得多。
- 页面弹回登录页且无任何提示时，不要再换坐标连点三次——先截图看有没有滑块或风控提示。三次提交仍无进展就停下，改走「让用户开 IMAP 授权码」或「让用户直接贴邮件里的链接」。
- **IMAP 不能拿网页登录密码直连**：`imaplib` 只会回 `LOGIN Login error or password error`。163 要的是「客户端授权密码」，须在网页端开启 IMAP/SMTP 服务（通常要手机验证）后生成。所以不要为了取一封验证码去写 IMAP 脚本，先问有没有授权码。
- 登录后 `sid` 短命，**必须单次 browser_exec 内完成 登录→进收件箱→操作**，跨调用会丢页面。

## 关键坑（都实测过）
- `element.click()` 和 `click_at_xy()` 对 163 的 nui 组件**无效**（勾选框不选中、删除按钮无反应）。
- `cdp('Input.dispatchMouseEvent')` 会 `timed out after 5s`（Input 域被页面卡住），重试也不稳。
- **可用方案：JS 合成鼠标事件**，对目标元素直接派发：
  ```js
  const o={bubbles:true,cancelable:true,view:window,button:0};
  el.dispatchEvent(new MouseEvent('mousedown',o));
  el.dispatchEvent(new MouseEvent('mouseup',o));
  el.dispatchEvent(new MouseEvent('click',o));
  ```
  事件必须发在**处理函数所在的那个元素**上（删除按钮要发在 `.nui-btn` 内部 div，发在父级 `.nui-toolbar-item` 无效——事件不向下传播）。

## 选择器
- 列表容器：`[id$="_ListDiv"]`，直接子元素中 class 含 `rF0` 的才是邮件行（其余是日期分组头 `tb0`）。
- 行内容：`innerText` 以 `|` 分隔（发件人|主题|日期）。
- 未读判定：行内**不存在** `[class*="nui-ico-read"]` 即未读。
- 选中判定：行 class 含 `ij0`。
- 勾选框：行内 `label.nui-chk`（合成事件目标）。
- 删除按钮：`[...document.querySelectorAll('.nui-btn')].find(e=>/删\s*除/.test(e.textContent)&&e.getBoundingClientRect().top<140)`。
- 翻页：文本 `下一页` 的最后一个元素，合成事件即可（不需要可见/滚动）。

## 批量删除循环
每轮：扫当前页行 → 勾选「未读且非保留」全部行（合成事件，无需滚动）→ 点删除 → sleep 6。目标为空则翻页，翻不动即结束。48 封约 7 轮、<90s。

删除后列表自动重排，**每轮重新扫描**，不要缓存行索引。

## 验证
`(document.body.innerText.match(/有\s*(\d+)\s*封未读/)||[])[1]` 为 0 才算删完；同时确认保留邮件仍在列表里。
