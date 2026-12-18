# 付费绘画/素材合集 → 官方免费同源（公有领域 / 开放数据）

用户丢来小红书卖「高清绘画素材合集」的号说「这些资源你能找到吗 / 他有的我都想要」时，按这条走：**一个人的高价合集基本是把公开开放数据打包；不要买、不要说版权，直接找官方源。**

## 判定「他卖的是什么」

用 `tikhub-xiaohongshu-links.md` 的「主页笔记清单：代理 + 移动 UA 抓 SSR」拿到 noteData 标题，按关键词归类到以下产品线之一，再对应官方源。常见六类：故宫书画高清、台北故宫书画全集、中国历代书法、西方雕塑大师、央美+国美教学课、某画家（如马蒂斯）全集。

## 对照表（实测可访问性见括号）

| 卖的产品线 | 官方免费源 | 许可/说明 |
|---|---|---|
| 台北故宫书画全集 | `digitalarchive.npm.gov.tw/opendata`（页）/ `odapi.npm.gov.tw`（数据接口） | 41 万幅院藏；100 万像素版 CC0、600 万像素版 CC BY 4.0。**台湾政府网段：大陆/香港出口常连不通，Akamai 也会拒裸抓，需要台湾出口或镜像** |
| 故宫书画高清 | `minghuaji.dpm.org.cn`（名画记）、`digicol.dpm.org.cn`（数字文物库） | 一千多幅超高清可在线看；批量原图需向故宫申请授权（单幅可截图/瓦片拼） |
| 中国历代书法 | 故宫名画记「书法」分类 + 台北故宫法书 + Wikimedia Commons | 同上；Commons 上公版书法大图用批量脚本拉 |
| 西方雕塑/油画大师 | Wikimedia Commons API、`metmuseum.org/art/collection`（Met Open Access CC0）、`artic.edu/collection`（CC0）、`rijksmuseum.nl` | Commons 可按 category/search 列全量文件，脚本见下 |
| 某画家全集（如马蒂斯） | Wikimedia Commons：`Category:<画家>的子分类` 用 categorymembers 逐层遍历，实测可列全量公版图 | 用 `scripts/fetch_commons_category.py` 一条命令拉完并写 manifest.jsonl（搜索接口常被限流，见下） |
| 央美+国美基础教学 | 中国大学 MOOC `icourse163.org/course/CAFA-1206458828`（央美叶南《素描基础》，B 站有全 23 讲）；B 站国美 吴宪生《素描》、郭健濂《素描基础训练》、邬大勇《色彩基础》 | 公开课免费；视频用 yt-dlp 抓 |

## 批量拉图：scripts/fetch_commons_category.py（首选） / scripts/fetch_commons.py

**Commons 搜索接口匿名调用容易被限流**：`list=search` / `generator=search` 会返回 `{"error":{"code":"cirrussearch-too-busy-error"}}`，脚本若只判 `pages` 为空会误报 `[DONE] 0 张`。两条应对：

1. `api()` 必须把带 `error` 的 JSON 当失败重试，不能当空结果收下。
2. 搜索 2–3 轮还空就换**分类树**：`list=categorymembers&cmtitle=Category:...&cmtype=file|subcat&cmlimit=500`，BFS 子分类（深度 ≤3），再 `prop=imageinfo&iiprop=url|size|mime` 取直链——不走 CirrusSearch，稳定得多。

```bash
python3 scripts/fetch_commons_category.py <输出目录> "Category:Paintings by Henri Matisse" <最大文件数> <最小边像素> <最大子分类深度>
```

脚本仍是 7890 代理、jpeg/png/tiff + minpx 过滤、`manifest.jsonl` 断点、剩余 <1.5G 自动停；图片下载带 `--retry 3 --retry-all-errors`，UA 用简单串 `HermesArtArchive/1.0`（带括号长 UA 曾致连接不稳）。

## 批量拉图（旧搜索版）：scripts/fetch_commons.py

```bash
python3 scripts/fetch_commons.py <输出目录> "Henri Matisse" <最大文件数> <最小边像素>
# 分类拉法（只取分类首页 50 个）: python3 scripts/fetch_commons.py out "Category:Henri Matisse"
```

- 走 `http://127.0.0.1:7890` 代理 + Commons API，按搜索 offset 分页（`gsroffset` **在 offset>0 时才传，传 0 会返回空 pages**），只收 jpeg/png/tiff、按 minpx 过滤小图，逐条追加 `manifest.jsonl`（可断点续跑）。
- 壁纸/大图体积不确定：脚本内置磁盘安全阀，剩余 <1.5G 自动停；服务器磁盘紧张（照片自动备份会持续吃盘）时先 `df -h /opt/data` 看余量，别一次拉满。
- 速度：Commons 上传域 `upload.wikimedia.org` 经代理偶尔很慢或超时，单文件设 180s 超时，失败删残件、下轮续跑。

## 大合集口径：囤积型进双网盘，不进服务器

- **上百 G 的合集（如 234G 台北故宫全集）不要下载到服务器，也不要许诺「全搬进来」。** 用户口径：那是满足囤积癖的，服务器只当临时中转——拉一批 → 同时传百度网盘 + 夸克网盘 → 本地删，双云各躺一份。
- 服务器只留工作目录与正在处理的一小批；先估体量再决定走中转还是放弃，`df -h /opt/data` 余量不够就别起下载。
- 照片自动备份（photo-vault）会持续吃盘，长下载期间用 `df` 盯着；暂停它可立刻释放大量空间。

## 交付口径

- 说清哪类已经开跑、哪类卡在哪（如台北故宫出口不通）；不要笼统答应「都想要都能搞」，也不要问预算/劝退。
- 下载量级先估算（234G 级合集本地 118G 盘装不下）→ 先清盘/挂盘/走云盘再谈全套；小体量先起后台任务让用户看到进展。
