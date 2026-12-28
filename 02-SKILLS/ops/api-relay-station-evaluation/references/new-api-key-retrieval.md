# New API 系中转站：登录、建 key、分组口径、取完整 key

适用于用 New API（one-api 分支，页面里带 `newapi:theme` 缓存键、路由 /pricing /keys /wallet /profile、接口 /api/... 和 /v1/...）搭的中转站面板。

## 登录页

- 常见字段：用户名或电子邮件 + 密码 + **图片验证码（6 位）** + 「我已阅读并同意」勾选。
- 这些是 React 受控输入：普通赋值不生效，必须用原生 setter + 事件：
  ```js
  const set = (el, v) => { const s = Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set; s.call(el,v); el.dispatchEvent(new Event('input',{bubbles:true})); };
  ```
  用 `inputs.find(i=>i.name==='username')` / `i.type==='password'` / `placeholder` 含「验证码」定位；勾选 `#legal-consent` 直接 `.click()`。
- 图片验证码：`document.images` 里 `naturalWidth===240` 的那张（`querySelectorAll('img')[1]`），`src` 是 `data:image/png;base64,...`；把 base64 存成 png、放大 3–4 倍交 vision_analyze 读 6 个字符再填。CSRF 式防重放：提交失败要换新图（点「换一张」）重新读。
- 点**文字完全等于「登录」**的 button 提交；用 `/登\s*录/` 这类模糊匹配会命中「使用 Google 账号登录」→ 被弹去 Google OAuth，白跑。跳 `/dashboard/overview` 即成功。
- 不要用鼠标坐标盲点（页面布局会变，坐标可能落在别的按钮上）；用 JS `el.click()`。

## 登录后的鉴权（无需抓包）

- 页面把 JWT 放内存、cookie 里只有 refresh：在页面 JS 里 `POST /api/user/auth/refresh`（`credentials:'include'`，body `{}`）→ `data.access_token`。
- 之后每个站内 API 带 `Authorization: Bearer <access_token>` + `New-Api-User: <用户 id>`（`GET /api/user/self` 里 `id`）。
- access_token 不要打到工具输出里（会被掩码或泄露）——拿它直接在同一段 JS/Python 里发下一个请求；只打印状态码、条数、名字等非敏感字段。
- `GET /api/group` 在无 Authorization 时返 401，属正常。分组清单可从公开的 `GET /api/pricing` 汇总 `enable_groups` 字段得到。

## 建 key / 分组口径

- 键页 `/keys` 的「创建 API 密钥」弹窗：名称 / 分组 tab（Codex、Claude Code、Gemini、Grok、DeepSeek、🎨生图）/ 卡片档位（经济 0.3 折、标准 0.4 折、企业 1.5 折）/ 「同时开通生图」开关 / 过期（永不）/ 数量 / 无限配额。
- **UI 分组 ≠ API group 值**：UI 显示「通用·标准」= API `group: "default"`（31 个模型，不含生图）；只选「Codex·标准 + 同时开通生图」= `group: "auto"`, `auto_groups: ["codex","image"]`（15 个模型）；「Codex·经济 + 生图」= `group: "auto"`, `auto_groups: ["codex-eco","image"]`（13 个模型）。
- 弹窗里**没有「通用」tab**，想建「全模型 + 生图」的 key（约 35 个模型，含 Claude/GPT/DeepSeek/Grok + 4 个 gpt-image）要两步：建完用 `POST /api/token/` 建（body：`{name, remain_quota:0, expired_time:-1, unlimited_quota:true, model_limits_enabled:false, model_limits:"", allow_ips:"", group:"default"}`）→ 再 `PUT /api/token/` 同一结构加 `id` 且 `group:"auto"`, `auto_groups:["default","image"]` → 用 `/v1/models` 验证模型数（应 35）。
- 返回：POST 成功返回 `{"success":true,"data":{}}`（不返 key）；列表 `GET /api/token/?p=1&size=20` 返回的 `key` 字段是**打码的**（如 21 字符 `wN1P**********TWq`）——别当成真 key 写盘。

## 取完整 key

1. 回到 `/keys` 页，点该 key 行里的掩码文本 → 弹「完整 API 密钥」popover；页面里会有一个 `<input>`/`<textarea>` 的 value 是 51 位完整 `sk-...`。**先查这个**：
   ```js
   Array.from(document.querySelectorAll('input,textarea')).find(i=>i.value&&i.value.startsWith('sk-')&&i.value.length>40).value
   ```
   实测该 input 里就是完整 key（51 位），但别把它打到工具输出——直接赋给变量写 `/opt/data/.<site>_key`（600）。
2. 若该 input 也是掩码（或不弹 popover）：
   - hook XHR 拿页面 Authorization 头（SPA 用 XHR/axios，改 `window.fetch` 常抓不到），或直接用上面 refresh 拿的 token；
   - 取 token id（`GET /api/token/?p=1&size=20` 的 `id`）→ `POST /api/token/<id>/key`，body `{}`，带 Bearer → `{"data":{"key":"<48位、不带 sk- 前缀>"}}` → 完整 key = `sk-` + `data.key`。
   - 不带 Authorization → 401 `AUTH_UNAUTHORIZED`；GET 打同一路径 → 404（relay 兜底）。
3. 取回后立刻 `GET /v1/models` 数模型 + 调一条 chat 验证，再写凭据表；验证不过不要写进凭据表。

## 其它

- SPA 未知路径会返 200 的 HTML 壳（不是接口），判「接口存在」只看 JSON 结构。
- 站内 `/api/...` 走页面 cookie/JWT；裸 curl 拿 401 是正常。
- 用户删掉旧 key 要「重建一个所有模型都能用的」：先看 `/api/pricing` 的 `enable_groups` 和已有 token 的 `group/auto_groups` 判断哪个组合覆盖全模型，别凭 UI 标签猜。
