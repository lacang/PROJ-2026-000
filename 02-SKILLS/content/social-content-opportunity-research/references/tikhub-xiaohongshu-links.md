# TikHub 小红书链接抓取（实测，一条命令搞定）

**不要开网页。** 小红书网页必落 `website-login/error?error_msg=IP at risk` 风控拦截，浏览器磨十分钟也过不去。**登录态、cookie 都不用碰**——直接走 tikhub，key 在 `<本机凭据文件>`。

## 唯一正确做法

```bash
python3 /opt/data/scripts/social_fetch.py 'https://xhslink.cn/o/XXXX'
```

`social_fetch.py` 已固化平台判断 + 正确端点 + UA + 超时 + 控制字符清洗，直接喂链接即可，可多链接批量、可 `--file`。

## 底层端点（脚本内部，别再临场现拼）

单篇笔记详情吃 `share_text`（短链直接传，**不用先解析笔记 ID**）：

```
GET /api/v1/xiaohongshu/app_v2/get_video_note_detail?share_text=<urlencode 短链>  # 视频笔记
GET /api/v1/xiaohongshu/app_v2/get_image_note_detail?share_text=<urlencode 短链>  # 图文笔记
```

- 响应里 `data.data[]`，第一项可能包一层 `note_list[]`——**两种结构都要处理**，否则解析不到会误判"接口没数据"。
- **2026-12-11 坑**：`app_v2/get_*_note_detail` 传短链/`share_text`/`note_id` 都可能全部返回 HTTP 400（请求失败、不扣费），此时别在 app_v2 上瞎试参数。改用 `GET /api/v1/xiaohongshu/web_v3/fetch_note_detail?note_id=<id>&xsec_token=<token>`（两个参数都必填），数据在 `data.data.items[]`，笔记字段在 `items[0].note_card`（title/desc/user/interact_info/tag_list/video.capa.duration/time）。
- `xhslink.com/o/` 或 `xhslink.cn/o/` 短链用**移动 UA**（iPhone Safari）裸连 302 可解析出 note_id 和完整 xsec_token；桌面 UA 会落到 `/login?redirectPath=...` 拦截。`social_fetch.py` 目前只走 app_v2，遇到 400 需手动走上面的 web_v3 兜底。
- 返回 `code:200` 且 `message: ...will incur a charge` 是正常的（会计费），不是错误。
- 视频笔记标题/正文在 `title` / `desc`（或 `share_info.content`），时长在 `video_info_v2.capa.duration`（秒）。

## 抖音短链两个坑（已固化进脚本）

1. 抖音视频用 `app/v3/fetch_one_video_by_share_url?share_url=`，不是 `fetch_video_detail`（后者 404）。
2. **短链先判类型**：`v.douyin.com` 短链可能跳电商域 `haohuo.jinritemai.com`——那是**商品链接不是视频**，视频接口必然 400。脚本用跳转后的最终 URL 判断，命中电商域直接标 product。

## 铁律

- 社媒链接先走 tikhub，网页是最后手段不是第一手段。
- 任何网络请求带浏览器 UA + 超时；urllib 默认 UA 会被 Cloudflare 403。
- 端点路径猜不中返回 `detail:Not Found` 时，去 `GET /openapi.json` 落盘 `grep` 真实路径，别换前缀瞎试。
