# 历史链接补录台账（用户问"之前发的呢"）

用户发过的链接散落在历史里，台账当初只记了当前批次。问他"之前发的呢"时，不要辩解、不要只补几条，直接全量翻出来补录。

## 唯一可信来源：gateway 入站日志

用户真正发来的每条消息都在 `/opt/data/logs/agent.log*` 里这行：

```
gateway.run: inbound message: ... msg='<原文>' reply_to_id=...
```

正则抓 `msg='(.*?)' reply_to_id=`，再从中匹配社媒域名（`v.douyin.com|iesdouyin|xhslink.cn|xiaohongshu.com|b23.tv`）。按发来时间排序、按文案前 N 字去重。

**别去这两个地方白费功夫**：
- `/opt/data/sessions/request_dump_*.json`：只是早期某一个会话的逐次请求快照，覆盖面极窄，扫全目录也几乎捞不到社媒链接。
- `/opt/data/sessions/sessions.json`：只有会话元数据（token、成本、origin），没有消息正文。

## 短链被日志截断的还原

gateway 把 `msg` 截到约 120 字，短链常常只剩前缀（`.../Bk`、`.../kapF6`、甚至只剩 `v.douyin.com`）。还原办法：

1. 全盘正则扫**完整** token：`logs/tool-audit.jsonl`、`cron/output/**/*.md`、`cache/scratch/*`、`workspace/**/*.md`——agent 当轮用的完整短链会留在工具调用和输出里。
2. 用截断 token 做前缀匹配补全（`Bk` → `BkUTOJDpKJ8`）。候选唯一才采信，多个候选或找不到就**如实标"未留存 / 日志截断"**，绝不编一个看起来像的链接。
3. 小红书 `xhslink.cn/o/XXXX` 这类短链本身在日志里就是完整的，不用补。

## 补录进台账的规矩

- 每条记：完整（或标注残缺）链接、平台、作者、标题文案、发来时间、抓取状态、备注。已有解析文档的指向文档路径，别重复抓。
- **抓取状态如实标"待抓"**：补录的目的是备查，不是把历史全抓一遍。tikhub 按次计费，全量抓会白白烧钱；用户点名哪几条要正文，再用 `social_fetch.py` 抓回归填。
- 与台账已有条目去重（同一视频可能有短链版和 iesdouyin 版，标注"疑似同视频"即可，不要擅自删）。
- 追加到新"历史批次补录"段落，更新 frontmatter 的 `最后更新`，git commit，然后核验：`grep -c '^- 链接：'` 应等于本批 + 历史条目数之和。
