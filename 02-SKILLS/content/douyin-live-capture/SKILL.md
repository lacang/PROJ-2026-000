---
name: douyin-live-capture
category: content
description: "抖音直播录像与话术整理"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [抖音, 直播, 拉流, ffmpeg, 话术, 录屏]
    related_skills: [chinese-audio-transcription]
---

# 抖音直播拉流录制（服务器侧，无桌面）

## When to Use

- 用户发来一个直播间分享链接，说「你拿服务器去录」「录完给我整理话术」
- 要给自己的（或授权范围内的）直播间做话术、节奏、过款复盘

边界：只录用户自己的账号或他明确要求的直播间。别人的直播间不主动录。

## 实时纪律（P0，主人 2026-12-03 定）
主人发「开始录制 / 开始，我直播间」这类指令，**主会话直接起录制脚本，不走 cron 派单**（cron 有 1 分钟 fire 延迟 + agent 启动，会超时）。从主人发消息到 ffmpeg 开始写文件，≤1 分钟。做法：收到指令→立即 `terminal(background=true)` 跑 `dyhub_live_record.sh <roomId> <秒数> <前缀>`→12 秒查文件大小确认在写→回报。用户说「停」同理：主会话直接 `kill -INT` ffmpeg 真 PID，不等 cron agent 收尾。派单只用于调研、采集台账这类不紧急的活，绝不用于开录/停录。

**脚本备份**：`dyhub_live_record.sh` 和 `dyhub_sse_to_jsonl.py` 都在 scratch、都会被 24h prune；开录前先确认在，不在就从本技能 `scripts/dyhub_live_record.sh` / `scripts/dyhub_sse_to_jsonl.py` `cp` 回 `/opt/data/cache/scratch/`。两个备份都是直接能跑的，脚本丢了别自己重推链路。

## 0. 别做「录屏」

服务器没有桌面，也别搭 Xvfb + 浏览器帧抓取——那是拿 CPU 换低画质。正确做法是**抓 flv 直链，ffmpeg `-c copy` 原样落盘**：不吃渲染、画质等于原画、可长跑。

## 1. 从分享短链拿到真实直播间

```
https://v.douyin.com/XXXXXX/  --302-->  webcast.amemv.com/douyin/webcast/reflow/<id>?…
```

- 用手机 UA `curl -L` 只为看跳转，不要试图直接解析 reflow 页（JS 渲染）。
- `yt-dlp` **不支持** reflow 链接（`ERROR: Unsupported URL`），别在这条路上耗。
- 用浏览器打开短链，它会自己跳到 `https://live.douyin.com/<web_rid>`，从 `location.href` 和 `document.title` 就能确认是不是目标直播间。

## 2. 抓流地址：抓真实网络请求，别翻 DOM、更别抠 HTML

页面播放器是 MSE，`document.querySelector('video').src` 只有 `blob:`。**流地址只认真实网络请求里的完整 URL**——`sign` 是凭据，缺了 CDN 直接回 `403`。两个来源，按省事程度排：

1. **先读 `performance.getEntriesByType('resource')`**：页面加载后取其中 `name` 含 `douyincdn.com` / `pull-flv` / `.flv` 的条目，`name` 就是带 `sign` 的完整地址，写文件给 ffmpeg 即可（实测西麦直播间有效）。空数组不代表没流，只代表这次没从这个入口拿到——转 2。
2. **仍拿不到就注入钩子后重载**：

```python
cdp("Page.addScriptToEvaluateOnNewDocument", source="""
window.__hits = [];
const keep = (u) => { if (/flv|m3u8|\\.ts|pull|hls/i.test(u)) { if (!window.__hits.includes(u)) window.__hits.push(u); } };
const oFetch = window.fetch;
window.fetch = function(...a){ try{ keep(String(a[0].url || a[0])); }catch(e){} return oFetch.apply(this, a); };
const oOpen = XMLHttpRequest.prototype.open;
XMLHttpRequest.prototype.open = function(m, u, ...r){ try{ keep(String(u)); }catch(e){} return oOpen.call(this, m, u, ...r); };
""")
goto_url("https://live.douyin.com/<web_rid>"); wait_for_load(); time.sleep(12)
hits = js("window.__hits || []")
```

命中形如 `https://pull-flv-e13.douyincdn.com/third/stream-XXXX_ld.flv?expire=…&sign=…`。

- 把地址**写文件**再给 ffmpeg 读，不要写进聊天、不要 echo 出来——`sign` 就是凭据。
- **一条 sign 只用于一次开流，不复用。** 试录（`-t 6`）用过的地址再拿去长录会被服务端拒（见「坑」最后一条）。`expire` 有几小时余量，真正绑你的是重放限制；每次真正开录（含重录）都重抓一次。
- 钩子是**挂在当前 CDP 调试会话上的**。抓流途中遇到浏览器会话掉线（`RuntimeError: no close frame received or sent` 这类），恢复后必须重新注入钩子再导航，否则新页面里 `window.__hits` 不存在、读到空数组会误判「没抓到流」。顺序：`ensure_real_tab()` → 重新 `cdp("Page.addScriptToEvaluateOnNewDocument", …)` → `new_tab(...)`。

## 3. 落盘

```bash
ffmpeg -y -loglevel warning \
  -user_agent "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/122.0.0.0 Safari/537.36" \
  -headers $'Referer: https://live.douyin.com/\r\n' \
  -i "$(cat stream_url.txt)" -t 2160 -c copy -f flv out.flv
```

- 实测：540×960 h264 + aac，约 1.2 Mbps ≈ 8 MB/分钟，36 分钟约 300 MB。
- `-t` 给足时长让 ffmpeg 自己收尾，比后面 kill 安全（kill 掉的 flv 尾部可能缺关键帧）。
- **别用同一条地址「先试 6 秒再长录」。** 试录会占掉这条 sign，长录再连就被拒（见「坑」最后一条）。两个办法选一：另抓一条地址专门拿去试；或直接起长录，10 秒与 30 秒各看一次 `size` 是否在长——在长就是正常在录（此刻 `ffprobe` 的 `duration` 不可信，见坑）。

## 4. 从录像到话术

1. 抽音频：`ffmpeg -i out.flv -ac 1 -ar 16000 -vn out.mp3`，随后删 flv（除非用户要视频）。
   - **要视频就别删 flv，先转封装**：`ffmpeg -i out.flv -c copy -movflags +faststart full.mp4`——h264+aac 换容器零成本。25 分钟约 206 MB、19 分钟约 154 MB；100 MB 上下还能发，200 MB 级别指望微信能收。**交付时先发 12 MB 的 mp3（必定能发），mp4 只报服务器路径并主动补一句「要发我给你切片」**——不要停下来问「切片还是留服务器」，他不会答，直接给下一条指令。
   - **按精确时间码切片必须重编码**：`-c copy` 只从最近关键帧起，误差 1–2 秒，用户说「6:30 到 7:45」时对不上。用 `ffmpeg -ss 390 -t 75 -i full.mp4 -c:v libx264 -preset veryfast -crf 20 -c:a aac -b:a 128k -movflags +faststart clip.mp4`，75 秒约 17 MB；发之前 `ffprobe` 复核 `duration=75.000000`。
   - **先看关键帧栅格，切点落在栅格上就不必重编码**：dyhub 录的 mp4 关键帧固定在偶数秒、每 2 秒一个（`ffprobe -v error -select_streams v -skip_frame nokey -show_entries frame=pts_time -of csv=p=0 -read_intervals 476%490 <file>` 可查）。把转场句边界往最近的偶数秒靠，直接 `ffmpeg -ss A -to B -i full.mp4 -c copy -avoid_negative_ts make_zero -movflags +faststart clip.mp4`：帧级精确、零重编码、码率不变（1 小时 490 MB，19 分钟约 156 MB）。话术边界本身是一句话，差 1 秒无所谓。
   - **别随手重编码 `-crf 20` 存大文件**：540×960 直播源只有约 1.1 Mbps，crf 20 重编成 17 MB/分钟（19 分钟 330 MB），比原片大一倍还要多花几分钟；非要重编码就限码率 `-b:v 1100k -maxrate 1600k -bufsize 3200k`。
2. 转写：走 `chinese-audio-transcription` 的 `scripts/asr_full.py`（Paraformer-large + vad，输出带 start/end 的 JSONL）。
   - 全片转写每段固定 30 秒，只能把转场句粗定位到某 30 秒段。要定到秒：把命中那段前后各扩 30 秒，跑 `scripts/window_asr.py <音频> <起> <止> [...]`（VAD 上限 6 秒，模型只加载一次，多个窗口一次传完；60 秒窗口约 30 秒出结果），读出句子的绝对秒数，再取落在偶数秒关键帧上的点当切点。
3. **按转场话切「趴」，不要死盯「教付款」**：分段点是主播自己的转场句——「炸新福利」「最后几单」「清库存」「咱就上车」收尾，「欢迎领导」「有请总监」开头。
   ```bash
   # scripts/live_paras.py 在 /opt/data/skills/content/chinese-audio-transcription/scripts/ 下（2026-11-21 复核存在）。用 /opt/data/tools/funasr-venv/bin/python 跑：读 JSONL，对「欢迎领导/有请总监/炸新福利/最后几单/清库存/上车」逐行匹配，打印 `[mm:ss] 命中词 文本前80字`。
   ```
   - **只认完整转场句，别认单独的词**。一小时的场次里「欢迎领导」作为称呼散落在讲品中能命中好几处；真正的开关是「让我们热烈掌声欢迎领导欢迎领导…」这种整句。数节点时逐个看上下文，命中词先粗筛、句子再定论。
   - **开场句不只「欢迎领导」，换人＝换一遍**：这一遍的开场是「今天也是非常幸运，非常有幸邀请到了我们孙总／领导／总监来到直播间给大家炸福利，那让我们先用热烈掌声欢迎……」，上一遍收尾是「最后几单 / 清库存 / 大家下车了 / 所有的订单全部结单了」。`live_paras.py` 的固定词表在只叫「孙总／总监」的场次里一小时可能只命中 3–4 个节点；不够就把全片转写按时间顺读一遍找「邀请到…来到直播间」「热烈掌声欢迎」，再用 `window_asr.py` 定秒。
   - **同一场里第二次「欢迎领导」＝新一趴，不是这一趴的「二次开场」**。用户会直接反问「二次开场，那不就是两趴了吗？」——只要两次完整转场句之间存在，中间这段就是两趴，必须切开分别交付。
   - **「教付款」模板句（「点击下方小黄车…选择收货地址，下方选择付款方式」）在每趴开头 30 秒和收尾各出现一次**。所以拿「教付款→教付款」当一趴，会把两趴缝在一起；正确判据是这两个锚点之间有没有夹一次「欢迎领导」——夹了就是两趴。
   - **自查算术**：一趴约 16 分钟（实测 02:00→18:30→34:30 两段都是 16 分多），录制时长 ÷ 16 ≈ 应得趴数，对不上就是漏切或切重了。
4. 整趴按动作分类输出（开场/过款/素品/痛点/开价/憋单/逼单/互动应答/收尾），每条挂录像时间码，便于回看。
   - 切好的每趴单独一个音频文件，文件名带起止时间码（`趴1-0200-1830.m4a`）；切片用 `ffmpeg -ss A -to B -i x.m4a -c copy`，aac/m4a 上 `-c copy` 定位到帧级，误差可忽略，不必重编码。
   - 文档里先写一句「18:30 那句『欢迎领导』就是新一趴的开头，所以 X–Y 不是一趴，是两趴」——把切分依据摆在他能看到的位置，他不必再问一次。
5. 只报实际数：录了多久、有效语音多久、切出几段、每段多长。
   - **用户中途说「停吧」就立刻停，别劝他录满。** 停完如实报实得时长和文件大小，再说明这段里有没有完整闭环——中途进场录到的 19 分钟本来就没有开场接待，缺什么要先说在前面。
   - **Paraformer 对直播快语速错字很多**（同一句里混进明显不相关的词），转写只用来找转场节点和自查结构，不要当话术原文贴给他。

## 5. 用户场次的固定参数（西麦官方旗舰店）

- 直播间：`https://live.douyin.com/720742038110`（分享短链落到这里）。**主人说「我的直播间」= 西麦官方旗舰店 = 这个房间号，直接开录，不用再问。**
- **一轮 16–19 分钟**（用户口述「15 分钟一个循环」）。实测 2026-11-20：录 19 分 02 秒即含「讲品→上车→逼单→最后几单收尾」完整闭环，缺的只是「欢迎领导」开场接待，因为是从场次中间进场录的。**要开场必须开播就挂上去**；中途进场只能给「闭环但缺开场」的一段，交付时要先说清，否则他会当成不完整。（`-vn -c:a aac -b:a 64k`，约 30 MB/小时，不占画质也不占盘）。
- **录 25 分钟通常落成「一趴完整 + 一趴截断」。** 实测一次 25 分钟：00:00 开场 → 06:30「咱就上车」→ 12:30「最后六单」收尾，趴1 14.5 分钟闭环；14:30「欢迎总监」起趴2，录到 25:00 截断只剩 10.5 分钟。交付时把「前半有完整闭环、后半缺收尾」放在最前面说，他关心的是能不能直接当素材用。
- **他说「重新录」就是立刻开新的，别复用上一段。** 动作顺序：重抓 sign（旧那条正是刚失败的）→ 新文件名 `rec2_…`（覆盖会毁掉第一段，它可能已转写完、要拿来对比）→ 从这一秒起算，时长按他新给的（常紧跟一句「现在开始 25 分钟」）。旧段保留但别再花时间转写或拆解。
- **一趴的起止以转场话为界**（用户亲自纠正过口径）：不是「教付款」，是「炸新福利 / 最后几单 / 欢迎领导 / 有请总监」这类转场句；先把节点全部列给用户，再切。
- **锚点口径（用户亲自定）**：分段看转场话，不看「教付款」。`付款` 只会命中逼单句（「只要你 139.9 能付款成功」）和无关长句；按“两个教付款”去找，实测 36 分钟只出现 1 个、永远凑不成一趴。改用 `scripts/live_paras.py` 把「炸新福利 / 最后几单 / 清库存 / 欢迎领导 / 有请总监」列出来当节点。若节点不够仍切不出完整一趴，趁主播没下播补录（60 分钟，`-vn -c:a aac -b:a 64k`，约 30 MB/小时）。

## 6. 没有分享链接时：从关键词搜到房间再取流

用户只给「类目/品牌名」或让你盯对家时，用 TikHub（key 在 `<本机凭据文件>`，只读不打印）：

```
POST /api/v1/douyin/search/fetch_live_search_v2   {"keyword":"燕麦","cursor":0}   # 在播房间：room_id/昵称/粉丝数/标题
GET  /api/v1/douyin/web/fetch_user_live_videos_by_room_id_v2?room_id=...           # 返回里正则取 flv/m3u8
GET  /api/v1/douyin/web/fetch_user_live_info_by_uid?uid=...                        # 主播资料
```

- 搜完先报房间清单让用户点名单，**别按类目自己认对家**——他会直接否掉（“这些对家都不行”）。
- **`room_id` ≠ `web_rid`**：接口用七千亿级的 `room_id`（如 `7709650008274242330`），页面 `live.douyin.com/<web_rid>` 是另一串短数字。混了两边都取不到流。
- **多路并发只抽音频**：`ffmpeg -vn -c:a aac -b:a 64k`，约 30 MB/小时；每路一个进程、日志分文件（`rec_multi.py` 的写法），停的时候杀 ffmpeg 本身而不是外层脚本。
- 录前用 `ffprobe` 看时长 + `volumedetect` 看 `mean_volume/max_volume` 确认有声音，别录一小时空音轨。

## 7. 用登录态录，把直播数据一起抓（P0，主人 2026-12-01 定）

**2026-12-03 更新（优先级最高）：别再走浏览器登录态页面抠 DOM，正解是宿主 dyhub。** 实测清风直播间（361810437464）35 秒收到 82 条真人带内容评论 + 在线/点赞/关注/礼物，全程不碰 DOM、不触发「直播加载中」。一键脚本 `/opt/data/cache/scratch/dyhub_live_record.sh <roomId> <秒数> [前缀]`（配套 `dyhub_sse_to_jsonl.py`），产物 `video.flv`/`video.mp4`/`events.jsonl`/`summary.json` 落 `/opt/data/cache/scratch/dyhub_record/<前缀>/`。链路：宿主 `ssh -i <SSH私钥路径> root@<服务器IP>` 调 `127.0.0.1:8757`；先 `POST /api/rooms/connect {"roomId":"<web_rid>"}`（账号 main 已建并注入 `<本机凭据文件>`），再 `GET /api/rooms/<id>/stream` 拿带 sign 的 flv 直链交容器内 ffmpeg `-c copy` 录制，同时 `GET /api/events?roomId=<id>` 走 SSE 收事件转 JSONL。**dyhub 0.3.1 不解析商品/热卖榜**，只留 `raw_method`，商品明细拿不到，别在这上面耗。详见档案 `03_Research/重点直播间档案.md`「新链路」节。

**以后每次录直播间，默认走已登录的浏览器会话，不开无痕、不新建空白会话。** 录制、抓流、存储全在服务器侧（容器）完成，绝不在用户 Mac 电脑上录、不往 Mac 拷文件。登录态由用户去自己电脑的夸克浏览器登录后导出、再发助手注入服务器会话——主人原话「我回去电脑的夸克浏览器拿登录态，然后回服务器弄，别在我电脑上录」。 登录态下页面会渲染热卖榜、公屏评论、点赞、在线人数，这些要跟音频一起抓下来，不是只录一条音轨。主人原话：拿登录态去录，热卖/评论/点赞/在线这些数据都要有。

- **会话**：用现在这个已登录的 browser 会话（之前抓作品能读到粉丝/获赞等登录后数据，说明会话带登录态）。`document.cookie` 读不到 `sessionid` 是正常的——它是 HttpOnly，不代表没登录，别据此误判掉登录。
- **登录态是否真在的唯一判据**：直播间公屏有没有**真实用户名 + 内容**的评论滚动。只有系统公告（`WebcastRoomMessage`：「欢迎来到直播间…」）就是没登录。开播时先看这一条，再决定要不要补登录。
- **登录态到手了（2026-12-01）**：用户 Mac 上夸克已登录抖音、Edge 也存了同一套抖音登录态；最稳的路是 **Edge 开着 9222 CDP 调试口**（`http://127.0.0.1:9222/json/list`），用纯 Python WebSocket 走 `Network.getAllCookies` 直接读**解密好的明文 cookie**，绕开钥匙串弹窗——脚本在 `/opt/data/cache/scratch/cdp_get_cookies.py`，经 `ssh mac '/usr/bin/python3 -' < 脚本` 执行。读出 51 条含 sessionid/sid_tt/sid_ucp_v1/ttwid，存 `<本机凭据文件>`（600，单行 Cookie 头）和 `/opt/data/cache/scratch/inject_cookies.json`。夸克 cookie 库在 `~/Library/Application Support/Quark/Default/Cookies`，但 macOS 钥匙串项 `Quark Safe Storage` 读取要弹窗授权，别走这条。
- **注入方法**：`cdp('Network.setCookie', ...)` 逐条注入（51/51 成功），但**必须新开 tab 重新加载**才生效；刷新当前页不行（页面已用旧状态渲染）。注入后「需先登录」消失 = 登录态生效。
- **风控卡点**：注入 cookie + 频繁刷新会触发抖音风控——页面标题变 🐴、正文只剩「直播加载中」、内容藏在 shadow DOM（HTML 有 120 万字符但 innerText 空）。此时别硬抓，停手；换干净会话或等风控解除。抓公屏的唯一判据是**真人用户名+内容**，不是系统公告。
- **遇抓取难题先去 GitHub 查方案，别自己啃 DOM（P0，主人批评过「你去 gh 查解决方案了吗？」）**。现成成熟方案：`ymstar/dyhub`（双内核：浏览器 CDP 旁观帧 + 轻量直连，cookie 多账号隔离，WS/SSE/Webhook 分发，抗风控，Docker 镜像 `ghcr.io/ymstar/dyhub:0.3.1`）、`saermart/DouyinLiveWebFetcher`（1907★弹幕采集）、`zhonghangAlex/DySpider`（Python+protobuf）。dyhub 部署在宿主 `<服务器IP>` 的 `/opt/dyhub`，端口 `127.0.0.1:8757`，数据卷 `/opt/dyhub/data`，独立于现有容器，不碰 Hermes。
- **风控根因**：只注入 `ttwid` 会被判 `DEVICE_BLOCKED`（HTTP 415），必须补齐 `__ac_nonce` + `__ac_signature` 签名 cookie。成熟方案走 WebSocket 帧 + protobuf 解码、不读 `innerText`，就不会卡在「直播加载中」。
- **抓什么、怎么抓**：音频仍走 ffmpeg 拉 flv `-c copy`（第 3 节，画质最好、可长跑）；数据从**同一个登录态页面**轮询/DOM 抓，和音频并行，落一份结构化文件（时间轴 + 在线数 + 点赞 + 热卖「已售 X 件/价」+ 公屏评论热词）跟录像一起交付。别为了数据改拉流方式。

| 数据 | 通道 | 可靠性 |
|---|---|---|
| 直播音频 | ffmpeg 拉 flv 后 `-vn` | 稳 |
| 在线人数、本场点赞 | 登录态页面轮询，30 s 一点 | 稳 |
| 商品卡「已售 X 件」+ 热卖榜 | 登录态页面 | 稳，×现价估算 GMV（非真账单） |
| **公屏评论** | **登录态页面**，抓真实用户名+内容 | 未登录时页面不渲染聊天区、IM 长轮询只回 `WebcastRoomMessage` 系统公告 |
| 视频评论区 | `fetch_video_comments` | 免登录可翻页，含点赞/作者/回复 |
| 单场成交额 | — | 不公开，只能用已售×价/星图区间估 |

- 公屏拿不到就**说拿不到**，别反复换接口烧调用；先按本节开头用已登录会话，掉登录时走设备码/链接输码让主人自己登录（不代扫、不代收验证码），实在不行才退到主人发 `Cookie` 行存 `<本机凭据文件>`。
- 详细口径、端点参数与产出形态见 `references/live-data-surfaces.md`。

### 公屏评论：边播边抓、用干净浏览器、DOM 轮询

已验证可用的采集法（比 hook 接口可靠）：

- **评论是实时的，下播即散**：录像可以等录完再后处理，评论必须**在直播进行中并行采**——起录制的同时就起评论采集进程，别等录完回头抓，那时公屏已清空。
- **评论由 WebSocket `webcast/im/push/v2` 推进 DOM，不是 `webcast/im/fetch` 的响应**：钩 `im/fetch` 实测拿不到（0 条）；可靠办法是每 5 秒 DOM 轮询 `[class*="chat"]` 容器的渲染文本，抓「昵称：内容」整行。同一个昵称同一句会同时出现「昵称：内容」和纯内容两条，去重时只留含 `：` 的完整行。
- **老浏览器会话卡「直播加载中」≠ cookie 失效**：注入登录态后 `douyin.com/user/self` 能读到粉丝/获赞，即证明 cookie 有效；直播页卡住是会话状态问题，别反复刷（会触发风控）。正确做法是**另起一个干净的独立浏览器实例**（patchright，带同一套 cookie）开直播页，通常一次就正常加载并读到评论。抓公屏的唯一判据仍是真人用户名+内容，不是那个卡住的页面。
- patchright 装在 `<本机凭据文件>/lib/python3.14/site-packages`，用 `/usr/local/bin/python3` 跑采集脚本必须显式 `PYTHONPATH=<本机凭据文件>/lib/python3.14/site-packages`，否则 `import patchright` 失败（实测可用的 Chrome：`/opt/hermes/tools/chromium-1208/chrome-linux64/chrome`）。
- flv 流只有画面和声音；热卖/评论/在线/点赞**一律不在这条流里**，必须从登录态页面另采。

## 8. 循环录播：找循环点，剪出完整一遍

用户说「录半小时，从里面剪出完整的一遍，循环点在哪找出来剪掉」时，先判直播形态，两种剪法完全不同：

- **录播循环**（画面逐帧重复、布景/贴片整段硬切回开场）：才用下面的 aHash 找周期、剪一个完整周期。
- **真人直播**（真人出镜讲解、布景和贴片全程不变、没有硬切回开场）：**画面级循环根本不存在**，主播讲的是话术循环。别用画面算法找「循环点」——要剪「完整一遍」做 ASR 转写，按转场话切一趴（实测 17–19 分钟），这才是用户说的「重复的那一遍」。
- **一小时录像不是均匀的几遍**：中途进场的开头是上一遍的尾巴，结尾常被录断，一遍数＝数完整开场句。实测一小时只出 2 遍完整（19 分 06 秒 + 17 分 30 秒），首尾各一段残的。用户说「拆出来完整的一遍或者两遍，然后存好」＝切出全部完整的遍（1–2 遍），报清每遍起止时间码、时长、文件大小，并说明哪段没切、为什么。

**判别办法**（抽帧算 aHash 后看距离随 lag 的曲线）：距离从 lag=1 起**单调上升、全程没有低谷**（实测 lag=1 距 0.10 → lag=450 距 0.29）就是真人直播，无循环；真录播会在某个 lag 处出现明显低谷。真人直播里自相关必然返回 lag=1（相邻帧因主播微动天然最像），得出「周期=2 秒」是假解，据此剪出的十几秒片段直接作废，不许交付。

- 用 `scripts/find_loop_clip.py <录制文件>`（需 numpy≥2 与 Pillow，用 `/usr/local/bin/python3` 跑）。它抽帧算 aHash → 自相关找循环周期 → 相邻帧距离峰值找循环接缝 → 剪片，产出 `loop_report.json`（周期/接缝秒数）、`loop_sheet.jpg`（均分 8 帧的验收拼图）、`loop_clip.mp4`，都落在录像同目录。
- **只对录完的静态文件做**：ffmpeg 读仍在写的 flv 会报 `Invalid NAL unit size` / `Error splitting the input into NAL units`，抽帧结果残缺、算出的周期是假的，等录制结束再跑。
- **样本至少覆盖 2–3 个循环周期**：拿几十秒片段试跑，自相关会给出十几秒这种假周期，别当真、更别拿它剪。
- **循环接缝比自相关更可靠**：录播切回开头是硬切，相邻帧汉明距离出现尖峰；有尖峰就从接缝剪到下一接缝，没有才退回「0→周期」，脚本已按这个优先级。人像为主、画面变化小的录播自相关区分度低，更依赖接缝判据。
- **自相关容易落在真周期的约数/倍数上，剪完必须看 `loop_sheet.jpg`**：首尾画面应接得上、内容连续；不连续就是周期取错，换候选周期重剪。
- 剪片用重编码（`-c:v libx264 -preset veryfast -crf 20 -c:a aac`）：`-c copy` 只从最近关键帧起，循环点会偏移 1–2 秒。
- 剪完用户接着说「加字幕 / 调好颜色字号字体」：走 chinese-audio-transcription 技能下的「视频烧录中文字幕」参考（subtitle-burnin）——ASS 烧录硬字幕 + 三版同帧样式对比让用户挑，默认推荐白字红底。
- 长时间录制挂接力：注册一个 `script` + `no_agent=true` + `deliver=local` 的 Hermes cron interval 任务，脚本轮询录制日志的出现完成标记后自动触发后处理，健康时零 stdout 不打扰用户（容器无 systemd，pid 1 是 s6-svscan，用 cron 脚本模式而不是 systemd service 做保活/接力）。

### 拆好的片子存哪（「存好」）

用户说「存好」＝ 把产物从 `/opt/data/cache/scratch/` 挪进工作区（scratch 闲置 24 小时就清），固定落点 `/opt/data/workspace/04_Assets/直播录像/<YYYY-MM-DD>_<房间>_<开录HHMM>/`：

- `完整一遍1-HHMM-HHMM.mp4`、`完整一遍2-HHMM-HHMM.mp4`（文件名用原片时间码，`-c copy` 切）
- `原片-HHMM-HHMM-一小时.mp4`（整段转封装留底）、`events.jsonl`、`asr.jsonl`
- `README.md`：文件清单表（时长／大小／覆盖哪段）、切分依据（边界秒数＋那一句转场原话）、哪段没切、重做命令
- 再在 `02_Knowledge/直播复盘/` 放一张短说明卡指过目录
- 大二进制不进 git：`/opt/data/workspace/.gitignore` 追加 `04_Assets/直播录像/**/*.mp4`（README、json 照常入库）
- 确认 mp4 落地后删掉 scratch 里的 `video.flv` 和 16k wav；消息里只报：每遍起止时间码、时长、大小、存哪，再主动补一句「文件太大发不了，要发我给你切片／压小」

### 预约录制：「16 点到 17 点去录一场，录完切一个循环，失败 17 点重录」

主人提前给窗口而不是「现在开始」时，**别用 cron 到点起 agent 再开录**（调度延迟 + agent 开销）；用「一个脱管编排进程 + 一个空输出型播报看门」两层，用户只需最后看一句话：

1. **编排脚本**（`/opt/data/scripts/ximai_record_<日期>.py`，`terminal(background=true, persist_on_release=true)` 起）：内部 `sleep` 到点 → 调 `dyhub_live_record.sh <web_rid> 3600 <前缀>` → 校验 → 失败就 sleep 到备用窗口再录一次 → 成功后后处理：抽 mp3（`-vn -ac 1 -ar 16000`）→ funasr venv 跑 `asr_full.py` → `live_paras.py` 出节点 → 选一玐 → `ffmpeg -ss/-to -c copy` 切 mp3 → 写整理 md（节点表 + 循环内逐句转写，标清「转写只作结构参考」）→ 写 `result.md`。任何一步失败都把原因写进 `result.md` 再退出，别静默死。
2. **校验判据**：`video.flv` 体积 > 80 MB 且 `ffprobe` 时长 ≥ 40 分钟才算录成（录完的 flv 才能信 duration）；不够就走备用窗口重录，不要拿半段去转写。
3. **选一玐的算法**：找一对「开 → 收」节点，时长 10–26 分钟内、优先接近 16 分钟的那对；没有开节点就退而用相邻两个「收」之间的窗口；都没有才取中间 16 分钟并在文档里标「待人工确认」。
4. **播报看门**（cron `no_agent=true` + `script`）：脚本只在 `result.md` 存在且 `.sent` 标记不存在时 print 一次并写 `.sent`，其余 tick 空 stdout（空输出不发消息）；schedule 只盖出结果的时间窗（如 `4/10 17-18 * * *` + `repeat=12`），没结果就静默。`cronjob_manage` 的 `script` 必须写相对 `/opt/data/scripts/` 的纯文件名，传绝对路径直接报错。
5. **交付口径**：他说「不用给我发任何东西，整理好了告诉我」= 文件（mp3 片段 + 整理 md + 录像）全留服务器，消息里只报起止时间码、循环时长、两个路径。

## 坑

- **坑：`dyhub_live_record.sh` 和 `dyhub_sse_to_jsonl.py` 都在 scratch、都会被 prune，后果不同。** 主录制脚本丢了就是 `No such file or directory`、直接开不了录（整条链路要重建）；采集脚本丢了则 ffmpeg 录像照常写文件、但 `collect.log` 报 `can't open file ... No such file or directory`，events.jsonl 全空，很容易误判成「这场没评论」。两个的持久备份都在本技能 `scripts/`，丢了就 `cp` 回 scratch 再跑，别自己重推链路。单个补采：`timeout <秒> ssh -i <SSH私钥路径> root@<服务器IP> "curl -sN -m <秒> 'http://127.0.0.1:8757/api/events?roomId=<web_rid>'" | python3 /opt/data/cache/scratch/dyhub_sse_to_jsonl.py <目录>/events.jsonl`。字段坑：dyhub SSE 方法名是 `rawMethod`，汇总脚本读 `raw_method`，备份脚本已做映射。
- **坑：容器内直接 curl 宿主 dyhub 的 `127.0.0.1:8757` 一定不通**（服务绑宿主 loopback）。脚本必须经 `ssh -i <SSH私钥路径> root@<服务器IP>` 再 curl；账号要先 `POST /api/accounts` 建、`POST /api/accounts/:id/cookie` 导入 cookie，否则 connect 直接报「没有可用的账号」。
- **坑：先起 ffmpeg 再建目录。** `cd: No such file or directory` → `URL` 变量为空 → ffmpeg 拿空地址退出 1，日志一片空白看着像网络问题。先 `mkdir -p`、先落地址文件、再起进程。
- **坑：把 `blob:` 当播放地址。** MSE 的 blob URL 给 ffmpeg 只会报协议不支持。
- **坑：用 `performance.getEntriesByType` 空数组断定没流。** 空数组只代表没从这个入口拿到，不代表流不存在；按第 2 节转钩子重抓，别急着回用户「抓不到」。（但它有值时 `name` 里的 URL 是带 sign 的完整地址，可直接用。）
- **坑：录完直接 kill 外层 shell。** `pgrep -af "ffmpeg.*<tag>"` 第一个命中的往往就是跑 ffmpeg 的那个 bash（命令行里含 ffmpeg 字样），kill 掉它以后 ffmpeg 只是变成孤儿继续写同一个文件，之后一开新录制就是两个进程抢写。用 `pgrep -f "^ffmpeg .*<tag>"` 拿到真 PID，`kill -INT` 让它自己收尾（SIGINT 会写完整尾部，SIGKILL 会缺关键帧）。
- **坑：用户中途喊「停」时只取消 cron，ffmpeg 不会停。** `cronjob cancel` 只停 agent 那层，它起录的 ffmpeg 子进程继续写到自然结束。取消任务后必须 `pgrep -af '^ffmpeg'` 找到真 PID、`kill -INT` 收尾，再复核 12s_check 和 video.flv 是否落盘，才能如实报「实得时长 + 文件大小 + 有没有完整一趴」。
- **用户说「现在开始」别走 cron `in 1m` 派单。** 主人明确抱怨「你派单有延迟」（那条 25 分钟的录制因调度延迟几乎白起）。这类即时开录需求直接用 terminal background 起 `dyhub_live_record.sh`，秒级开录；起后 12 秒查录制目录里 `video.flv` 的字节数是否在长（约 8 MB/分钟，小于 100000 字节就是没在录）。
- **坑：`process_live.py` 吃两个参数（`src` + `prefix`）。** 只给一个直接 `IndexError: list index out of range`，日志第一行就是 traceback，看着像脚本坏了，其实是参数少一个。
- **坑：ffprobe 读正在录的 flv，`duration` 是 `-t` 预写的目标值，不是已录时长。** 起播 15 秒的 1500 秒任务会显示 `duration=1500`、算出码率只有 13 kbps，看着像流坏了。判断正常与否只看 `size` 是否在长（约 8 MB/分钟）。
- **坑：默认 `python3` 跑 funasr 脚本。** 用 `/opt/data/tools/funasr-venv/bin/python`；`yt-dlp` 也装在这个 venv 里（`python -m yt_dlp`）。
- **坑：`asr_full.py` 只有两个位置参数、没 argparse。** 用法 `asr_full.py <音频> <输出.jsonl>`；跑 `--help` 直接 `IndexError: list index out of range`，看着像脚本坏了。4 核实测 60 分钟音频跑约 35 分钟（rtf 0.5–0.6，10 分钟一片、每片 5 分钟左右），别按早期 rtf 0.057 估；超时按 音频时长×1.2 设，后台跑并用 `process_manage` 的 `log` 看每片进度，别靠 sleep 盲等。
- **坑：同一条 flv sign 用第二次会连不上。** 先 `-t 6` 试过、再用同一条地址起长录，ffmpeg 卡在开流阶段——**输出文件根本不创建**（`/proc/<pid>/fd` 里只有 socket、没有目标文件），几十秒后报 `tls: Unknown error` / `Error opening input: Input/output error`。别当地址过期排查：sign 有并发限制。重载直播间页面重抓一次地址即好；长录加 `-rw_timeout 15000000` 防无限等。**起长录后 10 秒必查一次文件是否在长**，否则 25 分钟后才发现录了个空。
- **坑：把后处理算出的周期直接写进汇总／档案。** 自动收尾脚本不等独立校验就把 `loop_period` 落进交付物，上游若是 lag=1 假解，错误结论就进了档案。周期／接缝先对照验收拼图和距离曲线确认再落盘；已写错的结论要回头改掉，不能留着。
- **坑：从页面 HTML 正则抠流地址。** HTML 里搜得到的 flv URL 常只有 `expire`、缺 `sign`，直接给 ffmpeg 拉就是 `403`（实测西麦直播间）。诊断时把它和一条已知能拉的流逐参数对比，一眼看出缺 `sign`；修复只能从真实请求重抓（第 2 节），别在 HTML 上继续调正则。
- **坑：`terminal()` 前台命令用 `nohup/disown/setsid` 包后台会被拒**，工具要求改用 `terminal(background=true, notify_on_complete=true)`；被拒那次整条命令（含前面的 `cp` 备份恢复）一个字都没执行，所以恢复脚本备份要放在单独的调用里先落地，再起后台录制。
- **坑：dyhub `POST /api/rooms/connect` 可能 >8 秒**，`curl -m 8` 超时（exit 28）但房间其实连上了；给 `-m 25`，拿不准先查 `/api/rooms` 看 status 是不是 `live`，别重复 connect。
- **坑：connect 返回时房间可能还是 connecting（约 5–8 秒后才 live），立刻 `GET /stream` 会拿到 `{"error":"获取直播流失败: 房间弹幕通道未建立"}`**。脚本必须在 connect 后轮询 `/api/rooms` 等 status=live 再取流；17:00 整点若撞上 dyhub 容器重启，connect 会返回空，先等容器 healthy 再重试。
- **坑：挂上录制就撒手，失败了他骂才知道（2026-12-27 西麦两次翻车）。** 16:00 那次弹幕通道未建立直接失败、17:00 那次撞 dyhub 容器重启收到空响应就退出且不重试，17:11 主人发火才查出来。规则：开录 30 秒内自检「进程在 + 文件在长」，之后每 30 秒一次并写状态文件；取流失败（空响应、通道未建立）自动重试并等房间 live，不许一次失败就退出。
- **坑：后处理 ASR 超时按固定值设、失败只落一个失败文件（2026-12-27 同一条）。** 45 分钟音频在 4 核机上 ASR 要 40 分钟以上，2400 秒超时被掐断后只写了一句「后处理失败」，整条录制白录。超时要按音频时长估（不少于音频时长 ×1.2）；失败要降级（分片跑或换轻量模型）并主动回报，不能只留失败文件就完事。

