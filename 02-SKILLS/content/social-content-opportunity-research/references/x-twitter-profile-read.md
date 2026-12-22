# 读 X（Twitter）博主主页与单帖（无登录态）

用户甩 `https://x.com/<handle>?s=21` 这种主页链接要你「去看一下这个博主」时用。

## 首选：FxTwitter 公开 API（2026-12-22 实测，容器直连可用，不用代理）

把 `x.com` 换成 `api.fxtwitter.com`，HTTP GET，返回结构化 JSON。

```bash
# 单帖（带 handle）——实测 200，字段最全，首选
curl -s -m 15 "https://api.fxtwitter.com/<handle>/status/<status_id>"
# 单帖（不带 handle 也行）
curl -s -m 15 "https://api.fxtwitter.com/status/<status_id>"
# 用户资料——对 elonmusk 实测 200；对 0xbawan 返回 404 User not found（接口查人偶发查不到）
curl -s -m 15 "https://api.fxtwitter.com/<handle>"
```

- 单帖 JSON：`tweet.text`（原文）、`tweet.author{name,screen_name,followers,description}`、`tweet.likes/retweets/replies/views`、`tweet.created_at`、`tweet.media{all,photos,mosaic}`。
- 主页时间线/历史推文列表 FxTwitter **不提供**，只有单帖和用户资料；用户资料 404 时不是说号不存在，单帖里的 `author` 字段照样有简介和粉丝数。
- 直连测试：不加 `-x http://127.0.0.1:7890` 也 200，和 x.com 本体的 403 不同；带不带代理都行。
- 拿不到 status_id（只有主页链接）时：先 web_search 搜 handle + 关键词定位单帖链接拿 id，或退回下面 r.jina.ai / teapawt 读时间线。

## 备用：r.jina.ai + teapawt 镜像（主页时间线）

容器里直连 x.com 不通（curl 000），浏览器开 x.com 403。走代理 `http://127.0.0.1:7890`。

```bash
# 1) 主页时间线（r.jina.ai 渲染，能拿到置顶几条的全文、互动数、发帖时间）
curl -s -m 40 -L -x http://127.0.0.1:7890 \
  https://r.jina.ai/https://x.com/<handle> -o <handle>_profile.md

# 2) 镜像站时间线（更长，滚动多几条）——teapawt 系镜像在墙外可用
curl -s -m 40 -L -x http://127.0.0.1:7890 \
  https://r.jina.ai/https://teapawt.org/<handle> -o <handle>_teapawt.md

# 3) 单帖 + 回复串（镜像编号；单帖优先用上面 FxTwitter）
curl -s -m 35 -L -x http://127.0.0.1:7890 \
  https://r.jina.ai/https://www.teapawt.net/<handle>/status/<status_id> -o post.md
```

- `https://x.com/<handle>/articles` 会跳登录页（`final URL` 带 `redirect_after_login`），读不到就是读不到。
- `xcancel.com` 已停（451）。nitter 实例多半连不上，别在它们身上花时间。
- 个人站点（如 `wobu.si`）经 r.jina.ai 可能 422 超时（重 JS SPA）；子站/小游戏（如 `xs.wobu.si`）可读。主站挂了就在回答里写明「主页没打开」。
- 用户要求：FxTwitter 读不到、主页/列表接口失败时，自动换其他公开检索方案（r.jina.ai、teapawt、web_search 聚合站），不要卡在一个接口上。

## 补全人物背景（web_search 能补到更多镜像和聚合站）

搜 handle、昵称、简介里的口头禅、项目名。常能搜到：`awesomebuilders.dev/u/<handle>/<status_id>`（单帖全文）、`teapawt.org/<handle>`、`lanbuzhu.org/data/a/<handle>`（涨粉数据）、`security.twstalker.com/<handle>`（简介快照）。这些比主页首屏多出「早先职位 / 项目名」这类背景。

## 读后怎么交付

1. 用 python 从 md/json 里按「蒸馏 / 造人 / 开源 / 教程」等关键词切片读全文，不要只读开头首屏那几条。
2. 交付三层：他是谁 → 他在做的事情（可落成编号）→ 用了什么载体/工具（工作流）。每条都带原文依据。
3. 若用户接着说「我也想要一个这样的」：先给「选项＋每条代价」，再问一句要哪条；调研底稿写进 `03_Research/<主题>-调研.md` 并 commit。备选路通常三条：用对方提的那款现成产品 / 在自家栈上用现有生成与出入口造 / 开源本地方案（要显卡）。把「数据在谁手里」「国内门槛」照实写。
4. 调研底稿照实写哪些数据没拿到（如主页打不开、articles 要登录），不编。

## 坑

- 用户给的 `?s=21` 是分享参数，去掉不影响。handle 里带数字字母直接拼到 URL 上即可。
- FxTwitter 用户资料接口对个别 handle 报 404（0xbawan 实测），别据此说号没了——用单帖 `author` 字段或 r.jina.ai 时间线核对。
- r.jina.ai 不加 `-x` 代理在容器里是 000（不是 404）；看到 000 先想代理。
- 用 web_search 搜到的 colab.google 链接常是噪声（无关的 notebook 结果），忽略。
