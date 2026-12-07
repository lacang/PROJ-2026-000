# 抖音直播/视频数据面（TikHub）

用途：给对家（或自家）直播间报价、对榜、盯品。所有调用走 TikHub OpenAPI，key 在 `<本机凭据文件>`（600 权限，只读不打印）。

## 端点

| 用途 | 请求 |
|---|---|
| 关键词搜在播直播 | `POST /api/v1/douyin/search/fetch_live_search_v2` `{"keyword","cursor"}` |
| 房间取流地址 | `GET /api/v1/douyin/web/fetch_user_live_videos_by_room_id_v2?room_id=` |
| 主播资料/是否在播 | `GET /api/v1/douyin/web/fetch_user_live_info_by_uid?uid=` |
| 作者作品列表 | `GET /api/v1/douyin/web/fetch_user_post_videos?sec_user_id=&max_cursor=0&count=20` |
| 单作品评论全量 | `GET /api/v1/douyin/web/fetch_video_comments?aweme_id=&cursor=0&count=20` |
| 综合搜索 | `POST /api/v1/douyin/search/fetch_general_search_v2` |
| 直播公屏 | `GET /api/v1/douyin/web/fetch_live_im_fetch?room_id=&user_unique_id=&cursor=` |

参数细节以 `/opt/data/cache/scratch/tikhub.json`（openapi.json 落盘）为准，别凭记忆拼。

## 评论：`aweme_id` 只能用作品接口给的

- `fetch_general_search_v2` 搜回来的条目里，有些 `aweme_id` 去打评论是空的或报错。稳定做法：先用 `fetch_user_post_videos` 按 `sec_user_id` 拿作品清单（带 `digg_count`/`comment_count`），再拿清单里的 `aweme_id` 翻评论。
- 评论数对不上是常态：页面显示 37 条、接口给 19 条，`has_more` 继续翻——报数时写「实得 N 条（页面显示 M 条）」，别四舍五入成「全部」。
- 价值不在数量，在需求词：上架时间、能不能减肥吃、甜不甜、生燕麦还是即食——这是选品和话术的直接输入。

## 公屏：未登录拿不到

- 网页端未登录时聊天区不渲染，只提示需登录；`fetch_live_im_fetch` 在百万粉房间也只回 `WebcastRoomMessage`（“欢迎来到直播间…严禁未成年人…”）和 `WebcastRoomDataSyncMessage`，15–20 秒一条，永远是这两类。
- 结论：想拿真实评论必须有登录态。让用户在自己电脑上扫码登录 `live.douyin.com`，然后 F12 → 网络 → 任一请求 → 复制 `Cookie:` 整行（或右键「复制为 cURL」），助手存 `<本机凭据文件>`（600）。
- `fetch_live_im_fetch`（TikHub）即便带登录态也只回系统公告，不是拿真人弹幕的路。真人公屏弹幕走浏览器 DOM（WebSocket `webcast/im/push/v2` 渲染进 `[class*="chat"]`），具体采集法见 SKILL.md 第 7 节「公屏评论：边播边抓、用干净浏览器、DOM 轮询」。TikHub 这条路只用来搜房间、取流、拉作品评论。
- 真人弹幕是实时的，下播即散，必须在直播进行中采，不能等录像后处理完再回头抓。
- 只用读：不点赞、不评论、不下单；抓完可删文件，用户再重新登录即失效。抓完要跟用户说清风险，建议小的或备用号。
- 拿到登录态后再验一次：公屏出现真实用户名 + 内容的条目才算通，看到系统公告不算。

## 销量：三层估算，都要标「估算」

1. 商品卡「已售 X 件」× 当前价 → 区间 GMV（会含历史累计，只能说量级）。
2. 星图/第三方维度：场观、GMV 区间、转化率。
3. 自抓在线人数曲线：看什么话术冲人、什么动作掉人，比绝对值有用。

抖音不公开单场成交额；不要给一个确定数字。

## 产出形态

- **每场一页**：时间轴 + 话术段 + 同期在线/已售变化 + 评论热词。
- **每日快照**：账号作品数、互动增量、开播时长。
- **周对比**：同品价格、机制、赠品结构变化。

## 成本

- 单号每天 20–40 次调用（作品列表 + 评论翻页），3 个号 ≈ 100 次/天。
- 音频 30 MB/小时（单声道 64k），归档落 `03_Research/对标博主/`。
- 录多路前先确认名单，录完否掉就是纯浪费。
