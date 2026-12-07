# 浏览器登录态兜底：整串 Cookie 绑定网盘 CLI

只在设备码授权确实走不通、且用户已在他自己的浏览器登录并明确让你从那儿拿登录态时使用。设备码仍是首选。

## 为什么磁盘解密不是路

macOS Chromium 系浏览器把 cookie 用 v10 加密：要解锁 keychain、走 PBKDF2(saltysalt) + AES-CBC，再自己处理 PKCS7 padding。即便解出，BDUSS 也可能是过期值或与用户手贴的不是同一账号——两套凭据长度不同、首字符就不同，无法事先分辨哪个有效。磁盘库只作为确认字段存在的线索，不作为凭据来源。

## 能通的那条路

1. **确认目标浏览器带调试端口**（常见 9222），且站点标签页处于已登录状态：
   `curl -s http://127.0.0.1:<port>/json/list`，找目标域名的 page 标签。
2. **先在页面里自证 cookie 有效**，再动 CLI：通过该标签的 CDP 连接执行
   `fetch('/api/list?dir=/&num=10&page=1&clienttype=0',{credentials:'include'}).then(r=>r.text())`。
   返回 `errno:0` 且带真实文件列表 → cookie 有效，后面若失败就是 CLI 的请求形态问题；返回未登录 → 回浏览器重登，别在 CLI 上空耗。
3. **读实时整串**：CDP `Network.getAllCookies`，取所有 `*.baidu.com` 且值非空的项，按 `name=value;` 拼成整串。用仓库里的 `scripts/cdp_cookies.py`，它用纯标准库实现 WebSocket 握手与帧收发，无需装 websocket-client：
   `python3 cdp_cookies.py --port 9222 --domain baidu.com --out /path/to/cookie.txt`（脚本只打印字段名和长度，不打印值）。
4. **CLI 用整串登录**：`BaiduPCS-Go login -cookies="$(cat cookie.txt)"`。输出文件权限设 600。
5. **验收闭环，缺一不可**：`who` 看账号 → `quota` 看配额 → `ls /` 出真实文件列表 → 造小文件 `upload` → `download` 回来逐字比对内容 → 清理测试文件与目录。只验 `who` 或只验上传成功都不算绑好。

## CLI 形态坑（BaiduPCS-Go v4.0.2 实测）

- **四项 cookie 不够**：只传 BDUSS/STOKEN/PTOKEN/BAIDUID 时，`who` 报账号名、`quota` 报真实配额，但 `ls` 报 `代码 -6 请重新登录`。这是 cookie 不全（新 `pan.baidu.com/api/list` 接口要完整头），不是账号过期、不是代理、不是 UA。别再试改 UA 或 `fix_pcs_addr`，直接换整串。
- **整串要多域名**：BAIDUID 之外还有多个 STOKEN 等项分布在 `.baidu.com` 子域，过滤时按后缀域名取全部，不要只取四个名字。
- **`download` 忽略 `--outdir`**：文件落在默认 `~/Downloads/<uid>_<用户名>/`，去那里校验，别因为指定目录里没有就以为下载失败。
- **Cookie 有寿命**：过几天到几周会失效，到时按上面第 1–3 步从同一浏览器重抓整串重新 `login`，不用用户扫码。

## 安全

- 整串 cookie 等于账号完全控制权：只写 600 文件，绝不进聊天、日志、总结或 git。
- 只取登录态，不改密码、不翻其它站点标签。
