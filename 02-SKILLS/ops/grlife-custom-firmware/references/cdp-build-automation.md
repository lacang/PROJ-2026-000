# 用 CDP 驱动 GRLife 构建向导（用户真机 Mac Edge）

适用：登录态可复用、不需要用户本人过 Turnstile 时，把构建向导从导入原厂 BIN 一路跑到固件 ZIP 落盘。用户真机 Edge 开 CDP 端口 9222，容器内 headless 浏览器不在此列。

## 连接与取值（先写对，否则满屏 None 误判卡死）
- 枚举页：`http://127.0.0.1:9222/json`，按 `url` 含 `grlife.app` 且 `pro.html` 选目标 tab；浏览器级 WebSocket 取 `http://127.0.0.1:9222/json/version` 的 `webSocketDebuggerUrl`。
- 连 WebSocket 必须带 `origin="http://127.0.0.1:9222", suppress_origin=True`，否则 403。
- `Runtime.evaluate` 参数 `{"id":n,"method":"Runtime.evaluate","params":{"expression":js,"returnByValue":True,"awaitPromise":False}}`，循环 recv 到相同 `id` 的那条。
- **取值只两层**：`msg["result"]["result"]["value"]`。多套一层 `.get("result")` 会让所有表达式返回 `None`，症状是“连 location.href 都是 None”，极易误判成页面卡死。
- 填 input：`Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,"value").set.call(el,v)` 后 `dispatchEvent(new Event("input",{bubbles:true}))`。勾复选框同理，用 `HTMLInputElement.prototype` 的 `checked` setter，再派发 `change` 和 `click` 两个事件。

## 状态信号（判断进度看这些，别看按钮）
- `sourceDetails`：`fwdc239b.bin：已通过原厂固件核验，文件没有上传。` = 原厂 BIN 核验通过。
- `buildReadiness` 的 `data-state`：`ready` + `原厂固件已核验，当前方案通过本机预检。` = 可进下一步。预检期间是 blocked，此时点“下一步”无效。
- 生成中按钮 `buildFirmwareButton` 为 disabled、文案“正在生成，请稍候…”，页面显示“本机编译所选功能方案、重封包并执行完整回读…”。1–3 分钟都可能，别据此判失败。

## 向导元素与顺序
1. 四步向导：选机型 → 包含什么 → 原厂固件 → 生成与下载。选机型时**必须选一次版型（Standard）**，否则下一步 disabled 且无提示。
2. 导入原厂 BIN：`DOM.setFileInputFiles` 指向磁盘上真实存在的 `fwdc239b.bin`（假文件会让 `arrayBuffer()` 挂起），再派发 `change`/`input`。等 2–3 分钟让 SHA-256 算完，按上面状态信号确认核验通过。
3. 推进步骤：点 `planRailNext` 从当前步走到下一步。**进生成页那次要等 `buildReadiness` 变 ready 再点**，预检没完成时点击被吞。
4. 生成页勾声明，四个复选框 id：
   - `sourceKeptCheck`（已另存原始 BIN，必选）
   - `cameraBackupCheck`（已备份相机文件，可选）
   - `manualConflictCheck`（相机固件版本与导入 BIN 一致，必选）
   - `firmwareDisclaimerCheck`（同意免责声明，必选）
   三个必选勾上后 `buildFirmwareButton` 自动 enabled。
5. 点 `buildFirmwareButton`，轮询等待，出现“下载固件压缩包（ZIP）”链接即完成。

## 自动把 ZIP 下下来
- 在**浏览器级** WebSocket 上发 `Browser.setDownloadBehavior`：`{"behavior":"allow","downloadPath":"/path/to/dl","eventsEnabled":True}`（页面级 WebSocket 发这个域不生效）。
- “下载固件压缩包（ZIP）”链接是 `blob:` URL：找到它并 JS `.click()` 触发下载，然后轮询下载目录里是否出现 `.zip` 并核对大小。
- 下完按技能主文档的 `build-receipt.json` + SHA-256 校验流程验包。

## 长活安排
生成 + 下载守卫放到后台进程并开完成通知，主会话不要连着 sleep 轮询——用户看不到进度会以为卡死。守卫脚本盯链接出现→点下载→ZIP 落盘→写日志退出，完成后通知主会话再验包。
