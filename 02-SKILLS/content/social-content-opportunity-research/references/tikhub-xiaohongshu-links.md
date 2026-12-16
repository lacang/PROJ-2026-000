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

## 深挖：图片与评论（`social_fetch.py` 不抓这两样，需手动）

`social_fetch.py` 只给标题/正文/作者/赞评数。要拆成品工具、看真实界面或看用户反馈时，得自己再拉两样：

**1. 短链解析拿 note_id + xsec_token**（图片/评论接口要 note_id）：
```python
# 必须移动 UA（iPhone Safari），桌面 UA 落 /login 拦截
UA = 'Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15 ... Safari/604.1'
r = urllib.request.urlopen(urllib.request.Request('https://xhslink.com/o/XXXX', headers={'User-Agent': UA}))
final = r.geturl()   # https://www.xiaohongshu.com/discovery/item/<note_id>?...&xsec_token=<token>
# note_id 在 URL path 最后一段；xsec_token 用 parse_qs 从 query 取
```

**2. 图片列表**：`get_image_note_detail` 的 `data.data` 里，图片字段名是 **`images_list`**（不是 image_list/images），每张取 `url_default`/`url_pre`/`url`/`url_rs` 或 `info_list[0].url`。下载时 URL 把 `http` 换 `https`，带 `User-Agent` + `Referer: https://www.xiaohongshu.com/`，存 .webp 后用 vision_analyze 逐张看。`data.data` 可能是 list 且第一项再包一层 `note_list`——**先解这两层再取 images_list**，否则拿到 0 张误判无图。逐张看时某一张报 `Request timed out` 是视觉模型抖动，换 `hy-vision-2.0-instruct` 重试同一张即可，别跳过它凭空猜界面内容——拆成品工具时每张截图都是证据，缺一张判定就少一处依据。

**3. 评论**：`GET /api/v1/xiaohongshu/app_v2/get_note_comments?note_id=<id>`，数据在 `data.comments[]`（注意此处是 `data.comments`，和详情的 `data.data` 层级不同），子回复在 `sub_comments[]`；默认只回约 15 条，作者置顶/回复常在子评论里，信息量大。`Bearer` key + 浏览器 UA。

**层级差异速记**：详情＝`data.data[]`（可能套 `note_list`）；评论＝`data.comments[]`（套 `sub_comments`）。别用同一个路径去取，这是最易踩的解析坑。

## 主页分享链接（profile）——单篇脚本无解，换读法

短链 302 的最终 URL 是 `/user/profile/<id>`（不是 `/discovery/item/<id>`）时，这是**作者主页分享**，`social_fetch.py` 的单篇笔记接口解析不出来，别在它上面反复试参数。正确做法：

- 移动 UA（iPhone Safari）裸连短链拿 302 最终 URL，先确认是 `/user/profile/` 而非单篇。
- 主页分享页用 `web_extract` 直接读即可拿到作者名、小红书号、IP 属地、简介、关注/粉丝/获赞与收藏的**约数**——这类页面不像单篇那样必落 `IP at risk`，可以读。
- 口令里的数字（如“3841 次赞与收藏”）和页面约数（如“1K+”）对不上是正常的：页面只给约数。**台账里如实标注口径差异，不逐条核对、不编精确值。**
- 简介里提到的项目/产品/账号，用 `web_search` 去官网 + GitHub 核实本体再落笔，别照抄营销话。
- 双落盘：台账写链接条目；若项目是工具/硬件/开源项目，去 `工具线索速查册.md` 对应分类加一行，标“已核实（官网+GitHub）”并回链台账条目号。

## 抖音短链两个坑（已固化进脚本）

1. 抖音视频用 `app/v3/fetch_one_video_by_share_url?share_url=`，不是 `fetch_video_detail`（后者 404）。
2. **短链先判类型**：`v.douyin.com` 短链可能跳电商域 `haohuo.jinritemai.com`——那是**商品链接不是视频**，视频接口必然 400。脚本用跳转后的最终 URL 判断，命中电商域直接标 product。

## 铁律

- 社媒链接先走 tikhub，网页是最后手段不是第一手段。
- 任何网络请求带浏览器 UA + 超时；urllib 默认 UA 会被 Cloudflare 403。
- 端点路径猜不中返回 `detail:Not Found` 时，去 `GET /openapi.json` 落盘 `grep` 真实路径，别换前缀瞎试。
