---
title: 抖音单条视频零成本读取（浏览器登录态）
type: reference
topic: 不花 TikHub 费用，从用户自己的登录态页面读全一条抖音视频
---

# 抖音单条视频零成本读取

## 何时用 / 何时不用

- **用**：用户甩来单条抖音分享链接（`v.douyin.com/xxx`），并要求省钱、用自己的登录态看、不走 TikHub 计费。单条视频的文字要点、互动数据从页面就能读全。
- **不用**：博主**作品全量**抓取、跨几十条的分页统计——那仍走 TikHub `fetch_user_post_videos`（见 `tikhub-douyin-endpoints.md`）。小红书链接走 `tikhub-xiaohongshu-links.md`。

前提：浏览器会话里已有用户的抖音登录态。匿名会话会被强制登录拦住，那时才退回 TikHub。

## 步骤（顺序固定）

1. **解析短链**：`new_tab('https://v.douyin.com/xxx/')` → `wait_for_load()` → `js('location.href')`。
   - URL 含 `/video/<aweme_id>` = 单条视频（继续）；含 `/share/user/` 或 `sec_uid=` = 作者主页（转案例卡流程，别往下走）；含 `/note/<id>` = 图文笔记（多图、无视频流，按步骤 3 读 innerText + 逐图 vision，不要按步骤 4 找视频直链）。
   - 落地第一件事仍是**按纪律落台账**（原始链接/作者/数据/要点），抓到后回填。
2. **读页面状态只用 `js()`，不要用 `page_info()`**：`page_info()` 在抖音视频页会抛 `TypeError: Cannot read properties of null (reading 'scrollWidth')`（它读 `documentElement.scrollWidth` 时页面尚未就绪）。改用：
   `js('JSON.stringify({url:location.href,title:document.title,text:document.body.innerText.slice(0,3000)})')`
3. **从 `document.body.innerText` 直接读，多数情况到这一步就够了**——不下载、不转写：
   - **章节要点**：AI 生成、带时间戳的分段摘要。知识/技术类视频这里是全文骨架（实测「垃圾佬 AI 服务器十条铁律」十条全段给全），这是登录态页面**比纯文本抓取多出来的东西**。
   - 标题文案、发布时间、作者名 + 粉丝/获赞、合集第几集。
   - **互动数据**：一串裸数字，顺序固定为 **赞 / 评 / 收藏 / 分享**（如 `1.9万 / 980 / 1.3万 / 3937`，第三位是收藏、第四位是分享）。拿裸数字靠 `document.body.innerText`；DOM 的 `[data-e2e="like-count"]` 等选择器在这版页面返回 `null`，别指望它们给数。
   - **工具名线索**：搜索框预填词和「大家都在搜」常就是视频讲的工具/项目名。拿到词先 `web_search` 确认，命中就直接读 GitHub/README 拿功能与用法，省掉抽帧这一步——认工具名优先走搜索，不要先抽帧。
4. **只有需要画面级识别时才下载**（搜索词猜不出、要看清屏幕上某段操作怎么做时）：
   - 先读 `video.currentSrc`：它常已是完整的 mp4 直链（URL 带 `mime_type=video_mp4`），可直接下载。只有它是 `blob:` MediaSource 时才退到 `performance.getEntriesByType('resource')` 筛 `douyinvod.com` / `.mp4`（`media-video-avc1` 视频、`media-audio-und-mp4a` 音频）。
   - 页面显示 `00:00 / 00:00` 表示还没起播，`currentSrc`/`duration` 可能为空，等几秒再读。
   - **下载必须带 Referer 和桌面 UA**：`curl -A 'Mozilla/5.0 (...) Chrome/...' -e 'https://www.douyin.com/' -o out.mp4 '<直链>'`。裸 curl 会被 CDN 的 openresty 挡回 403（Forbid_code 020200），只返回一个几百字节的 HTML 错误页，别当成视频坏。
   - **注意 DASH 分片**：视频和音频常是两个独立 URL，一个 URL 不等于完整有声视频；必要时用 ffmpeg 把 avc1 + mp4a 合流。
   - 抽帧识别文字时把图切小：`ffmpeg -v error -y -i in.mp4 -vf 'fps=1/6,scale=480:-1' -q:v 5 f_%02d.jpg` 逐张送 `vision_analyze`；大尺寸拼图（tile 5x4 之类）容易在 vision 超时。
   - 要限定取几帧就用 `-frames:v N`，不要写 `-vsync 0`（新版 ffmpeg 已移除该参数，报 `Unrecognized option 'vsync'` 直接退出）。
   - 登录态浏览器在 Mac、ffmpeg 常在容器：按 `Mac 上 curl 下载 mp4 → scp 回容器 → 容器 ffmpeg 抽帧` 走，别在 Mac 上找 ffmpeg。
   - 要一眼扫全片找线索，直接对源视频用 tile 滤镜出一张联络图，省掉先切帧再拼接：`ffmpeg -v error -y -i in.mp4 -vf 'fps=1/4,scale=540:-1,tile=2x4' -frames:v 1 grid.jpg`；2x4 是 vision 能读全的上限，别再放大。
   - 联络图上某个小字（如角落的仓库标签）看着像地址但核 404，先回原始帧高分辨率复核：`ffmpeg -v error -y -i in.mp4 -vf "select='between(t,26,32)',scale=1080:-1" -frames:v 4 hi_%02d.jpg` 再送 vision。低分辨率拼图的小字很容易被读成根本不存在的地址，没在第二张高清帧里出现就别写进台账。
5. **短视频不做逐字稿**：读到要点就停，不要再上 FunASR 一整套——用户明确说发的短视频都不需要逐字稿。

## 坑

- 别默认先跑 `social_fetch.py`：单条视频从登录态页面就能读全，走 TikHub 是白花钱，用户会纠正。
- 用户一次甩多条链接时**逐条落盘、逐条读**，每条独立记，别把上一条的待办串台或漏掉。
- 转发率/收藏率按 SKILL.md 的比值公式算（分享/点赞、收藏/点赞）；页面裸数字要自己除，不要凭印象判爆款。
- 收藏位和分享位最容易记反：顺序固定为赞/评/收藏/分享，分享在第四位。确认方法是先试 `document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT)` 找到第四位数字所在元素，看它祖先是否带 `video-share-icon-container` / share 图标，带则是分享。页面换版后这个语义类名可能不匹配（实测 `[class*=某旧类名]` 选择器落空）——别就此改猜，退而取四个单数字文本节点各自的祖先链 `className`：四个槽位各有一个稳定且互不相同的一级类名，实测某一版为赞 `Lr3l3ZEc` / 评 `x6d7guxH` / 藏 `urITFwDq` / 享 `mvwEat0w`。这类 hash 名随版本变，务必在 ≥2 条不同视频上确认签名一致再用，不当永久常量。不要把顺序写成赞/评/分享/收藏。
- 个位数互动不要算比值：赞 3 / 藏 4 这种小样本，藏>赞、享>赞都是噪声、无统计意义，照实记数、不写「收藏率 133%」这类结论。分享率接近点赞率（如 0.85）在话题型短片上是真信号，但同样只在点赞上千时才当数。
- 分享短链可能不是同一条内容：文案与短链实际标题对不上时如实标注、让用户确认，不擅自判定。
- 抽帧读到的仓库地址与搜索结果对不上时，别把主流项目当成视频里那个：搜索常返回同类的星数最高项目，而视频里可能是小众 fork 或已删的仓库。`web_extract` 核仓库地址 404 时，台账标「fork 归属待确认」，只把可核的功能/版本/星数写成事实，不把猜的 owner 写进去。
- 图文笔记（`/note/<id>`）没有视频流，别去读 `video.currentSrc` 或 `performance` 里的 mp4；它是几张到十几张静态图，互动数据照读，要点可能只在图里、innerText 为空时逐图 `vision_analyze`。
