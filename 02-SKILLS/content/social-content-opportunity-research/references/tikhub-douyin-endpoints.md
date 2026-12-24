# TikHub 抖音端点速查（实测）

基址 `https://api.tikhub.io`，鉴权头 `Authorization: Bearer <key>`。
**端点清单以 `GET /openapi.json` 为准**（300+ 抖音端点），不要凭记忆拼路径。

**请求必须带浏览器 UA。** 只发 `Authorization` 会被 Cloudflare 拦成 `403 error code: 1010`（HTML 错误体，不是 JSON）——key 明明有效却全端点 403，极易误判成“余额没了/权限没了”。固定带上：

```
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36
Accept: application/json
```

`urllib` 默认 UA 是 `Python-urllib/3.x`，必挂。

## 先向自己回答三个问题

| 问 | 怎么问 |
|---|---|
| 这个端点要 GET 还是 POST？ | `openapi.json` → `paths[<path>].keys()` |
| 多少钱、限多少速？ | `GET /api/v1/tikhub/user/get_endpoint_info?endpoint=<path>` → `{endpoint_cost, allow_free_credit, rate_limit}` |
| 今天用了多少？ | `GET /api/v1/tikhub/user/get_user_daily_usage` |

响应码语义：`401` = key 错；**`402` = key 有效但余额/免费额度不足**；`405` = 方法不对；`429` = 太快。

## 榜单类（POST，body {"page":1}）

| 端点 | 返回什么 |
|---|---|
| `/api/v1/douyin/billboard/fetch_hot_total_low_fan_list` | **低粉爆款榜** |
| `/api/v1/douyin/billboard/fetch_hot_total_high_play_list` | 高播放榜 |
| `/api/v1/douyin/billboard/fetch_hot_rise_list` | 飙升榜（要 `page` / `page_size` / `order`） |
| `/api/v1/douyin/billboard/fetch_hot_account_list` | 热门账号 |

低粉爆款榜返回结构 `data.data.objs[]`，关键字段：

```
item_id  item_title  nick_name  item_url
fans_cnt     粉丝数（分母）
play_cnt     播放量（分子；榜单里这个字段是真值）
like_cnt  follow_rate  like_rate  score（官方爆款分）
publish_time  item_duration  media_type
```

**一页约 9 条**，取 2–3 页就够。

## 详情（GET）

`GET /api/v1/douyin/web/fetch_one_video?aweme_id=<id>`

```
data.aweme_detail:
  desc             文案（常以话题开头，很短）
  duration         毫秒，除 1000 得秒
  statistics       digg_count / comment_count / share_count / collect_count / play_count
  author           nickname / sec_uid / follower_count
  text_extra       [{cha_name}]   话题标签
  video.play_addr.url_list[]         mp4 直链，下载视频本体用；挑带 definition=720p 或 item_id= 的那条
  video.duration                     毫秒
```

**响应里可能夹裸控制字符**（0x00–0x1f 混在字符串里），直接 `json.loads` 会报 `Invalid control character at: line 1 column N`。解析前先清洗：`clean = re.sub(r'[\x00-\x1f]', lambda m: '\\u%04x' % ord(m.group()), raw)`，再 `json.loads(clean)`。

**更常见的污染来自终端回显，不是 API 本身。** 用 `execute_code` 的 `terminal()['output']` 接住 curl 输出再 `json.loads`，回显会注入控制字符，`strict=False` 也救不回来（继续报 `Expecting ',' delimiter`）；regex 清洗同样不可靠。**正确做法：curl 直接 `-o /path/file.json` 落盘，再 `json.load(open(path))` 读文件**，全程不让响应经过终端返回值。排查时先看落盘字节数是否合理（几十 KB），异常小就是被截断了。

**`play_count` 对他人作品基本恒为 0** —— 不是“列表不填、详情就有”：`app/v3/fetch_one_video` 实测同样返回 0。真实播放只有**榜单里的 `play_cnt`** 可信；拿不到就明说，用 `digg_count` 做代理并在结论里标注。

`collect_count` 是可拿到的，**收藏率 = collect_count / digg_count** 是判断“内容被当资料存”的关键比值。

## 评论（GET）

`GET /api/v1/douyin/web/fetch_video_comments?aweme_id=<id>&cursor=0&count=20`

→ `data.comments[]`，每条含 `text`、`digg_count`。
**这是“为什么爆”的唯一证据来源**：高赞评论往往是用户用一句话复述自己的处境，那句话就是**转发理由**。

### 从短链到评论（用户说"看评论"时走这条）

`fetch_video_comments` 只认 `aweme_id`，用户丢的是短链，所以要先解析：`v.douyin.com` 短链 → `curl -sIL` 跟到 canonical 拿到 `aweme_id` → 分页拉评论（`count` 上限 20，翻页喂上一页的 `max_cursor`，看 `has_more` 决定停，循环里 sleep）→ 按评论 ID 去重 → 落盘 JSON → 词频统计做画像。

**评论画像要能读出"内行在质疑什么"，不只是数词频。** 例：技术炫酷类视频的高赞评论常集中在"开源框架 / threejs / 前端 / 甲方快乐屏"，这是内行在质疑技术含量、不是夸内容——把这类信号和单纯的高频词分开标注。抓取脚本读凭据文件、值不进聊天不落台账；评论 JSON 落在 scratch 即可，不必进 workspace。

**评论区观点是网友说法、不是核实过的事实。** 评论里点名的项目/公司/投资关系，照实记录为"评论提及、未外部核实"，不要当成结论往外说。

## 关键词搜视频（POST）

```
POST /api/v1/douyin/search/fetch_video_search_v2
body: {"keyword":"短视频运营","cursor":0,"sort_type":"0","publish_time":"0","filter_duration":"0"}
```

- `sort_type`：0 综合 / 1 最多点赞 / 2 最新；`publish_time`：0 不限 / 7 最近一周 / 180 最近半年；`filter_duration`：0 不限 / 0-1 一分钟内 / 1-5 / 5-10000。
- 结果**不在 `data.data` 里**，也不在 `data.business_data[0]` 本身：每项在 `data.business_data[i].data.aweme_info`。字段同 `fetch_one_video` 的 `aweme_detail`（`aweme_id / desc / item_title / statistics / author.follower_count / duration / create_time`）。扫错层级会以为「没返回数据」。
- **带版本号的 `fetch_video_search_v5` 用同样的 keyword 也会 400**（它要 offset/page/search_id/backtrace 一整套翻页游标，首轮空串也未必过）；不带版本号的 `fetch_video_search` / `fetch_general_search` 是 404。v2 最省事，翻页用 `cursor`（第二页起常 400 就只取首面，一页够凑初始样本）。
- 搜索结果页每个关键词约 8 条，多条关键词去重后几十条就能看开头文案规律。

## 作者作品（GET）

`GET /api/v1/douyin/web/fetch_user_post_videos?sec_user_id=<from detail>&max_cursor=0&count=20`

→ `data.aweme_list[]`。

**已知缺口**：列表项里的 `statistics.play_count` 恒为 0（`app/v3/fetch_user_post_videos` 与 `web/` 版本一样），所以“后续作品播放中位”算不出来。**换端点救不了**——改用点赞数做代理指标并在结论里标清，或者直接用点赞中位。**算不出来就写算不出来，不要拿 0 当中位数。**

`sec_uid` 只能从**详情**里拿（榜单不给），所以“追一个作者”必须多花一次详情调用。

**分页**：`count` 上限 20，翻页喂上一页返回的 `data.max_cursor`，看 `data.has_more` 决定是否继续；循环里 `sleep(0.5–1s)`，否则 429。按 `aweme_id` 去重再落盘——页边界会重复吐同一条。

## 按昵称找人（用户搜索，POST）

用户只给一个昵称（"搜一下叫白格尔的"）时走这里。**不要用浏览器开 `douyin.com/search`**——站内搜索会落到验证码中间页（拖动/点选那种），那是反爬在拦，不是网络问题，在浏览器里磨十分钟也过不去。

```
POST /api/v1/douyin/search/fetch_user_search
body: {"keyword":"白格尔","cursor":0,"douyin_user_fans":"","douyin_user_type":"","search_id":""}
```

`douyin_user_fans` 留空=不限，或填 `0_1k / 1k_5k / 5k_10k / 10k_100k / 100k_1M / 1M_`。

**解析陷阱**：结果不在顶层。`data.user_list[]` 每项的 `dynamic_patch.raw_data` 是一段 **JSON 字符串**，要再 `json.loads` 一次才拿到 `user_info`（`nickname / unique_id / follower_count / sec_uid`）。直接扫 `user_list` 找不到 `nickname`，会误判成“接口没返回数据”。

同名号一次回来一堆，按 `follower_count` 降序取最大那个再让用户确认，别把 500 粉的同名号当目标。

## 作者主页（GET）

`GET /api/v1/douyin/web/handler_user_profile_v4?sec_user_id=<sec_uid>`

→ `data.user`：`nickname / unique_id / signature / follower_count / following_count / total_favorited / aweme_count / ip_location`。

**`signature` 是判断定位最好的材料**——简介里他自己写的“我做什么、不做什么”比任何作品标题都准，对标卡里要引原文。

## 从分享链接进入（用户丢一条 v.douyin.com 短链时）

用户转发过来的短链要先判类型——**可能是单条视频，也可能是博主主页**，处理路径完全不同：

```bash
curl -sI -o /dev/null -w '%{redirect_url}' 'https://v.douyin.com/XXXX/'
```

- 跳到 `.../share/video/<aweme_id>` → 单条视频，走详情
- 跳到 `.../share/user/<sec_uid>?` → **博主主页**（分享文案里带“查看TA的更多作品”就是这种），走 profile + 作品列表

`sec_uid` 就在跳转 URL 的 `sec_uid=` 参数里，不用额外调用。**别因为短链打不开视频就回“链接无效”。**

- **跳到 `www.iesdouyin.com/share/user/<sec_uid>?...` 时**：`sec_uid` 是 `/share/user/` 后面的路径段（不是查询串里的 `iid=`，那是另一个 id，拿错会参数错）。直接拿它调 `web/handler_user_profile_v4` + `web/fetch_user_post_videos` 两步，别绕。
- **`social_fetch.py` 只认单条视频，主页短链会返回 `{"error":"未能解析","http":400}`**——这不是链接无效，是脚本只接了视频解析；按上面两步手调端点。

**单条视频不必手动解析出 aweme_id 再调详情**——有直接吃短链的端点：

```
GET /api/v1/douyin/app/v3/fetch_one_video_by_share_url?share_url=<urlencode 后的完整短链>
```

返回里作品在 `aweme_detail`（有的版本要向下挖一层），含 `desc / author.nickname / video.play_addr.url_list[0] / statistics / duration`。这条会计费。备用：`app/v3/fetch_one_video_v3?aweme_id=` 或 `app/fetch_one_video?aweme_id=`。

**坑：用户复制的整段分享口令不能整串当 share_url。** 像 `9.94 复制打开抖音...https://v.douyin.com/XXXX/ E@H.ip 01/26 ... :1pm` 这种，只取 `https://v.douyin.com/XXXX/` 部分；整串喂进去报 `400 Bad Request`。

**坑：`fetch_one_video_by_aweme_id` 端点不存在（404）。** 别拿解析出的 aweme_id 去拼这个路径。稳定做法：`curl -sIL` 把短链跟到 canonical `https://www.douyin.com/video/<aweme_id>`，再把这个 canonical URL 当 `share_url` 喂给 `fetch_one_video_by_share_url`——实测这样 200；直接喂短链或喂裸 aweme_id 都可能失败。多个端点里挑能返回 200 且 body 够大的那个，别在第一个 400 就判"链接无效"。

**端点路径猜不中一律返回 `{"detail":"Not Found"}`，别换着前缀试 `fetch_video_detail` / `fetch_video_info` 浪费调用。** 正确动作：`GET /openapi.json`（3MB+）落到文件，用 `grep -oE '/api/v1/douyin[a-zA-Z0-9_/{}/.-]*' | grep -i '<关键词>' | sort -u` 列出真实存在的路径，再从结果里挑。端点名和上表的记录可能随版本变化，**openapi.json 是唯一权威**。

**快速搞懂一个视频讲什么**：拿到 `play_addr.url_list[0]` 直接 `curl -L` 下载（几十 MB），再 `ffmpeg -vf "fps=1/30,scale=640:-1,tile=4x4" -frames:v 1 sheet.jpg` 把整片抽成一张 4×4 缩略图（30 秒一帧，8 分钟片正好 16 帧），交给视觉模型逐帧读字幕/画面即可总结出内容，不必逐帧看完或转写整段音频。

**坑：第一条 `url_list` 常常下到坏流，换后面几条。** 实测有的视频 `url_list[0]`（CDN 主节点）下载字节数看着正常，但 `ffprobe` 报流是 `unknown,video`、`ffmpeg` 抽帧直接 `Decoding requested, but no decoder found for: none`、一张图都出不来——不是视频坏了，是那个 CDN 节点吐的流损坏。**遍历 `url_list` 里剩余地址（不同哈希前缀 = 不同节点）逐个试**，换一条往往就是正常的 `hevc,video` 或 `h264`，抽帧立刻成功。别在第一条失败时就判“视频解析不了”。另：HEVC 流本身 ffmpeg 能抽帧，别看到 `hevc` 就以为不能用；要警惕的是 `unknown`。判断顺序：`ffprobe -show_entries stream=codec_name,codec_type` → 有 `unknown` 就换地址 → 能抽一帧再批量抽 12/16 帧拼图。

**浏览器只用来确认“这是谁”。** 短链在浏览器里跳过去后立刻取 `document.body` 是 null（SSR 还没挂载），等 5–8 秒改取 `document.documentElement.innerText`，能从文本里读到昵称、粉丝、获赞、作品数、抖音号、IP 属地。拿到 `sec_uid` 后仍走 API 取结构化作品数据，不要靠滚页面凑数。

**大肥鱼容器实测补充（2026-12-18）**：`feiyu-start.sh douyin comments` 直接跑会 `ModuleNotFoundError: No module named 'patchright'`，要加 `PYTHONPATH=<本机凭据文件>/lib/python3.14/site-packages`；就算加上，带登录态打开抖音视频页也会卡在「加载中」/导航超时、评论读到 0 条。别在浏览器上磨，直接走 TikHub `web/fetch_one_video` + `web/fetch_video_comments`（带浏览器 UA，curl `-o` 落盘再解析），文案、统计、热评一次齐。

## 平台覆盖（同一套 key）

douyin ~328 · tiktok ~164 · instagram ~93 · bilibili ~88 · weibo ~56 · xiaohongshu ~45 · zhihu ~41 · kuaishou ~38 · youtube ~34 · reddit ~28 · twitter ~25

端点数来自 `openapi.json` 实际统计，可直接用来回答“它到底覆盖多广”。
