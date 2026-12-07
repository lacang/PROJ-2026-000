# 直播深挖：评论采集与「循环点」判断（2026-12-02 实测）

## 评论/弹幕怎么读
- 评论**不走** `webcast/im/fetch` 接口：hook 这个接口抓不到请求；评论是 websocket 推来后渲染进 DOM 的。
- 正解：登录态浏览器（patchright + `<本机凭据文件>-ai/douyin-cookies.json`）打开直播页，从 `[class*="chat"]` 容器直读 `innerText`，按「昵称：内容」完整行去重（裸内容行是同一条的碎片，丢掉）。实测采到 500 条原始→281 条去重。
- 旧 browser 会话反复卡「直播加载中」，但**登录态本身有效**（`/user/self` 能读到账号）。换独立进程/干净浏览器就正常加载，别在卡住的会话上反复 new_tab 刷新——会触发限流，越刷越锁。
- 登录态注入：`cdp('Network.setCookies', cookies=[{name,value,domain,path,expires}...])`，domain 用 `.douyin.com`；`Storage.setCookies` 因 browserContextId 参数报错不可用。

## 「循环点」判断的坑
- `postprocess.py` 用 aHash 自相关找周期，对**真人直播会误判**：相邻帧（步长2秒、主播动作慢）天然最相似，argmin 永远落在 lag=1 → 假「2秒循环」，据此剪出的 16 秒成片是废的。
- 诊断法：打印 `dist(i,i+L)` 随 lag 的曲线。真人直播单调上升（2秒 0.098 → 8分钟 0.29），**没有周期谷 = 没有像素级循环**。
- 真人带货的「重复」在**话术层**不在画面层。要找「一趴」边界用 ASR 转写逐字稿：FunASR 在 `/opt/data/tools/funasr-venv/bin/python` + `scripts/asr_full.py`，首次自动下 ModelScope 权重约 880MB，纸巾带货热词版 `scripts/asr_full_tissue.py`，约 10.7x 实时。
- 清风原木纯品 2026-12-02 那场是**单场话术推进**（周年店庆→22大提→黑金抽纸→教下单→感谢关注），不是录播循环——「找循环点剪完整一遍」这个前提本身不成立，先跟用户确认。

## 环境细节
- patchright 装在 `<本机凭据文件>/lib/python3.14/site-packages`，`/usr/local/bin/python3` 是 3.14.9；调用要带 `PYTHONPATH=<本机凭据文件>/lib/python3.14/site-packages`。
- Chrome：`/opt/hermes/tools/chromium-1208/chrome-linux64/chrome`，headless 可正常加载直播页。
- 推特视频：yt-dlp 已装（2026.11.23，Tsinghua 镜像装）；x.com 经代理 `127.0.0.1:7890` 返回 200，直连返回 000。色情内容红线：不下、不存、不传。
