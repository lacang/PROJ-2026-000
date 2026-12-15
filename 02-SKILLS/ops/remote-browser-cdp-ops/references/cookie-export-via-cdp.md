# 从已登录浏览器导出 cookies.txt（CDP 法）

## 何时用
- 用户要给自己本地的应用（yt-dlp、ZeroTube、下载器）喂 Netscape 格式 `cookies.txt`，且浏览器里已经登录。
- 优先于解密浏览器 cookie 数据库：macOS 上解 Edge/Chrome cookie 要读 Keychain 的 `XXX Safe Storage`，`security find-generic-password -w` 会弹授权框，SSH/无人值守时屏幕关着点不到，直接卡死。CDP 法完全不碰钥匙串。

## 步骤
1. 确认浏览器带 `--remote-debugging-port` 在跑（见 SKILL.md 通道节），`curl http://127.0.0.1:<port>/json/version` 有 JSON。
2. 取**浏览器级** ws：`/json/version` 的 `webSocketDebuggerUrl`，不是某个标签的。
3. `import websocket; ws = websocket.create_connection(url, suppress_origin=True)`。
   - **必须 `suppress_origin=True`**：带 Origin 头会被拒，报 `Rejecting incoming connection because an Origin header was set... pass --remote-allow-origins=<value>`。改 origin 字符串没用，只有不带 Origin 才行。
4. 发 `Storage.getCookies`（浏览器级，一次拿全部域）→ `result.cookies`，每条形如 `{domain, name, value, path, expires, httpOnly, secure, sameSite}`。别依赖 `Network.getAllCookies`，部分版本没有。
5. 只保留目标域（如 `google`/`youtube`），写 Netscape 格式 TSV：首行 `# Netscape HTTP Cookie File`，之后每行 `domain\tTRUE/FALSE\tpath\tsecure\texpiry\tname\tvalue`；domain 以 `.` 开头的域标志写 TRUE。
6. `chmod 600` 后交给目标应用。

## 坑
- 导出后目标站若仍在浏览器里开着，session cookie 会被轮换，刚导出的很快失效。导完让用户关掉该站标签/浏览器（先征得同意）。
- 只导用户点名的域、只给用户的设备；不做全量导出给第三方（见 SKILL.md 安全边界）。
- **文件在、格式对、正则也过，都不等于真登录**：ZeroTube 的 `signed_in()` 只查 `SAPISID` 正则，cookie 被轮换后它仍返回 True，但 yt-dlp 实测报 `The provided YouTube account cookies are no longer valid. They have likely been rotated in the browser`。真验证必须走会实际发请求的判定——`sign_in_works()` / `cmd_account()`，成功须返回账号 `name` 且**没有** `expired` 字段；再看业务层（订阅源拉回的是真订阅频道，不是 popular 兜底）。别只数行数、grep cookie 名或信正则函数。
- **导出后浏览器继续用会轮换 session，导出的副本随之作废**：所以「用户刚在浏览器里登好」不等于导出的 cookie 还活着；导完立刻验，验失败就现导一次覆盖，不要拿旧导出反复试。真要保住副本，导完请用户关掉该站标签（先征得同意）。
- **导出脚本要放到 Mac 上跑时，别用嵌套 heredoc 写远端文件**（`ssh mac 'bash -s' <<'OUTER'` 里再嵌 `cat > ~/x.py`）：`~` 会被本地 shell 展开，文件落到本地而非远端。可靠做法：本地写脚本到 scratch，再 `ssh mac '/usr/bin/python3 -' < /local/script.py` 用 stdin 喂给远端 python，脚本内一律用绝对路径（如 `/Users/<user>/youtube_cookies.txt`）。websocket 握手仍要 `suppress_origin=True`。
- **CDP 取全部 cookie 用 `Network.getAllCookies`**（浏览器级 ws 或任一页面 ws 均可）：返回项含 `{domain, path, secure, expires, name, value}`，直接映射成 Netscape 七列；`expires` 为 -1/0 或非正数写 0（会话 cookie）。`Storage.getCookies` 在部分版本没有，作为备选。
- Keychain 解密作为备份路线：密钥 = `PBKDF2-HMAC-SHA1('peanuts', b'saltysalt', 1, 16)`，cookie 值 `v10`/`v11` 前缀后是 AES-CBC（IV=16 个空格）。**ssh 会话里 `security find-generic-password -w` 往往静默返回空串而非报错**——别把「命令没报错」当成取到密钥；先用 `security find-generic-password -s "<service>"` 确认条目存在，再判 `-w` 输出是否为空，空就直接走 CDP。
