# DeepSeek Search / Fetch（实测可用的搜索与抓取后端）

## 端点

| 能力 | 方法 | URL | 请求体 |
|---|---|---|---|
| 搜索 | POST | `https://api.deepseek.com/v1/tools/search` | `{"query": "...", "count": 5, "need_content": false}` |
| 抓取 | POST | `https://api.deepseek.com/v1/tools/fetch` | `{"url": "https://..."}` |

鉴权：`Authorization: Bearer $DEEPSEEK_API_KEY`（与模型同一个 key），`Content-Type: application/json`。

## 搜索参数

| 字段 | 类型 | 说明 |
|---|---|---|
| `query` | string | 必填，自然语言即可 |
| `count` | int | 1–50，默认 10 |
| `need_content` | bool | true 会顺带抓正文，**返回体显著变大、时延上升**；只要标题与摘要就传 false |

返回 `results[]` 每项可用字段：`title`、`url`、`snippet`、`summary`、`rerank_score`、`authority`、`date`、`site_name`。`rerank_score` 可自己再排一次；`authority` 高（≥3）的站点在描述里标一句，用户读得快。

## 抓取返回

`{title, content}`，`content` 是 Markdown，导航噪声比通用抓取器少。超长页面会被截断——要完整正文时分段取，别指望一次拿全。

## curl 自检

```bash
KEY=$(grep '^DEEPSEEK_API_KEY=' <本机凭据文件> | cut -d= -f2-)
curl -s -m 30 https://api.deepseek.com/v1/tools/search \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"query":"中文长尾 query","count":5,"need_content":false}'

curl -s -m 60 https://api.deepseek.com/v1/tools/fetch \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/article"}'
```

## 计费与免费政策

- 两个独立工具接口按**成功请求**计费（文档标价量级 5 元/千次，以官网计费页为准）。
- 模型调用内触发的服务端搜索另有免费政策（自公告时点起仅计 token）。两者不是一回事，别把“免费”套到独立接口上。

## 坑

- `need_content: true` 会把每条结果都抓一遍，50 条时又慢又贵；分两步（先搜、再按需 fetch 前几条）通常更快。
- 中文 query 不要手拼 URL，全走 JSON body。
- 返回无结果不等于失败：先看 `results` 是否为空数组，再决定要不要报错。
