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

## 本地 feiyu CLI 通道（feed / 评论，零成本）

除浏览器页面外，本地还有一条零成本 CLI 通道，用同一套登录态，不走 TikHub：

- 读热评：`PYTHONPATH=<patchright所在site-packages> <本机凭据文件>/feiyu-start.sh douyin comments --vid <aweme_id>`。
- 刷推荐流：`... douyin feed`（刷出来的是推荐页，**目标视频多半不在其中**；已拿到具体分享链接时别指望 feed 能刷到它，直接 `comments --vid` + 浏览器页面读正文）。
- **报 `patchright` 缺失时不要 pip install 进当前 venv**：脚本配置（`feiyu.config.json`）用固定解释器 `/usr/local/bin/python3`，它不加载 venv 的 site-packages；`python3 -m pip install` 也常因 venv 无 pip 失败。正解是找已装 patchright 的用户 site-packages（实测 `<本机凭据文件>/lib/python3.*/site-packages`），用 `PYTHONPATH=<该目录>` 显式注入，先用 `PYTHONPATH=<该目录> /usr/local/bin/python3 -c "import patchright"` 验证再跑。别改全局配置，按调用注入即可。

## 免登录 curl 通道（只要文案、互动数据、评论、mp4）

不需要浏览器登录态，几条 curl 就能拿全单条视频的基础数据（页面被匿名强制登录拦时，这条也常能通）：

1. 解析短链：`curl -s -m 15 -o /dev/null -w "%{url_effective}\n" -L 'https://v.douyin.com/xxx/' -A '<iPhone UA>'` → URL 里带 `/share/video/<aweme_id>`。
2. 分享页 JSON：`curl -s -m 20 -L "https://www.iesdouyin.com/share/video/<aweme_id>/" -A '<iPhone UA>'`，正则 `_ROUTER_DATA\s*=\s*(\{.*?\})</script>` 取 JSON，遍历找带 `aweme_id` 和 `video` 的节点：`desc`（标题文案）、`author.nickname`、`statistics`（`digg_count/comment_count/share_count/collect_count`）、`create_time`、`video.duration`（毫秒）、`video.play_addr.url_list[0]`。
3. 评论：`curl -s -m 20 "https://www.iesdouyin.com/web/api/v2/comment/list/?aweme_id=<aweme_id>&cursor=0&count=50" -A '<iPhone UA>'`，读 `comments[].text / digg_count / user.nickname`（`count=50` 也常只回 10 条，正常）。
4. 下载 mp4：`curl -sL -m 60 "<play_addr.url_list[0]>" -A '<iPhone UA>' -o v.mp4`（playwm 带水印，25 秒约 6–7 MB，`ffprobe` 验时长）。
5. 抽帧：`ffmpeg -v error -y -i v.mp4 -vf "fps=1/2.5,scale=640:-1" f_%02d.png`，再 `ffmpeg -v error -y -i f_%02d.png -filter_complex tile=4x3 -frames:v 1 sheet.png` 一张联络图送 `vision_analyze`。

**什么时候用这条通道：文案和评论都没点名项目时。** 录屏里只要闪过 GitHub 页，联络图上就能读出仓库名和当时的星数；vision 报出的拼写常不准，拿它在 GitHub search API 里搜，凭星数/许可/描述对回唯一仓库，再 `GET https://api.github.com/repos/<owner>/<repo>` 和 README 拿最低配置（vCPU/内存/Docker 之类）。视频画面里的星数是旧数，台账写「视频画面 X，查时 Y」。

## 插件 / 桌面工具类视频的核实通道（npm + GitHub）

视频点名的东西是「插件 / 桌面 agent 的扩展」时，多半就是 npm 包，直接查 npm 最快、免 key：

- `npm view <pkg> version repository.url description license`（一次给存在性、版本、仓库、许可、定位；返回 E404 就换 `npm search <词>` 找个近名的包再 `npm view`）。
- `curl -s https://api.npmjs.org/downloads/point/last-week/<pkg>` 拿周下载，当「是不是现役/热不热」的旁证。
- 再回 `api.github.com/repos/<owner>/<repo>` 拿 `stargazers_count` / `pushed_at` / `license.spdx_id`（仓库 URL 从 npm 的 `repository.url` 拿，别自己猜）。
- 台账用一张小表按「包 / 版本 / 仓库 / 星 / 周下载 / 许可」落四人一组的插件，最省字也最好核。
- **先说清插件是给哪个运行时用的。** 视频讲 DSH（DeepSeek Harness）插件时，我们的底座是 Hermes，这类插件装不到 Hermes 上；回复第一句就点明「这是 DSH 的，不是我们这套」，再给四个的功能和核到的数字，最后问要不要在跑 DSH 的那台装一个——别写成「我们也能装」。
- **「这个插件/Skill 我们能不能装」看 README 的支持 agent 列表 + 机制三件套（钩子 / MCP / 自带 skill）。** 列表里没有 Hermes 就是自动拦截那层接不上；只有 MCP server 能接也没用，省上下文的大头在 agent 的 PreToolUse 钩子里，少了钩子只剩手动调用的工具。README 的安装块要看清是「npm 包」还是「该 agent 自己的插件市场命令」，以及它是否要求登录作者账号。
- **许可写 ELv2 之类要照实写「source-available，非 OSI 开源」。** `license.spdx_id` 回 `NOASSERTION` 时读 LICENSE 头几行：Elastic License 2.0 是「免费自用、不得当托管服务对外卖、不得绕 license key」。同类仓库常同时挂一个收费托管服务（Gateway / Memory，账号+订阅），台账把「插件本体免费」和「托管服务收费」分开写，别合起来说「免费」。

## 日榜 / 清单类视频：文案自带仓库清单，按组核星数

日更榜单号（「第 N 期」「往下挖新面孔」）的 `desc` 里直接列着一串 `owner/repo`，清单不用抽帧就能拿：

1. `_ROUTER_DATA` 的 `desc` 里把 1–10 名仓库名逐个抠出来，先看数量对不对（标题说 10 个就得是 10 行）。
2. 仍然抽一次联络图（`fps=1/6,scale=420:-1,tile=2x2` 出 2–4 张），因为**画面才有分组主题和中文外号**（「让AI干活更靠谱」「管家里的事」这类小节标题、每个仓库的一句话定位、片尾的「今日最值得试」）。纯看 desc 只能得到裸仓库名，台账记不成「按什么分组」。
3. 逐个 `GET https://api.github.com/repos/<owner>/<repo>`（带 `<本机凭据文件>`）拿 `stargazers_count` / `forks_count` / `license.spdx_id` / `created_at` / `pushed_at` / `description`，台账写成「视频画面 X → 查时 Y」两列，视频里的星数一定是旧数。**owner 名 404 是常态，不是仓库不存在**：hash 风格的 owner（`pingodotgg` / `theyysidev` / `kali0321` 这类）vision 读错、画面和 desc 互相不一致都会 404；拿 `search/repositories?q=<名>&sort=stars` 对回真名（`pingdotgg/t3code`、`thesysdev/openui`、`kalil0321/reverse-api-engineer`），台账写「视频写作 X，实为 Y」。desc 里的写法比画面可信，但最终以 API 的 `full_name` 为准。
   - 同一 owner 的另一个仓库、或前一天台账已核过的仓库（红榜常与前一期重叠）直接写「同 158 期 / 与昨日 dsh-TUI 同一作者」，不重查不重写。
   - 同一个日更号的期次会隔天连发：开查前先 `grep` 台账里的作者名/抖音号，把前一期整条找出来——作者资料（抖音号、粉丝、AI 声明）原样复用，重叠仓库逐条标「同 台账 NNN」，只对新仓库调 API；中间漏掉的期次照实写「第 N 期未收到」，别把两期并成一条。
   - 作者主页 `https://www.iesdouyin.com/share/user/<sec_uid>` 拿不到 `follower_count`（反爬），台账写「粉丝未取到」，别估。
   - 视频自称的「前 11 单日 +N★」是它自己抓的 trending 快照，不逐个复核，台账标「未核日增」。
4. `license.spdx_id` 返回 `NOASSERTION` 时再调 `/repos/<owner>/<repo>/license` 读 `license.name`（实测苹果研究仓返回 `Other`、`LICENSE`），台账写「非标准许可（Other）」，别写成 MIT 也别笼统写「开源许可」；`license` 字段为 `null` 且 `/license` 也返回空 `license` ＝ 仓库根本没放许可证文件，台账写「仓库未声明许可证」，别归到 NOASSERTION/Other 里，更别写成 MIT。
5. 判断落点：这类日更搬运号的仓库都是真实存在的，但账号本身是批量产出（作者声明「内容由 AI 生成」、粉丝两位数、评 0 藏 1），**不是评测**。给爸爸的结论按「哪个和我们现在这套沾边」点名一两个（如新闻雷达对情报采集管道、DSH 插件对我们 Hermes 装不上），其余一句「与现有栈无关」带过，别逐条吹。

## 本机 ASR 跑不了时：裁底部字幕带拼图读全片

口播类视频（字幕全程在屏、无章节要点）要拿全文，ASR 是首选；但 `import torch` 失败、本机没有 funasr 时不要卡住，字幕带拼图一样能读全，且比整帧拼图更稳：

```bash
ffmpeg -v error -y -i v.mp4 -vf 'fps=1/2.2,crop=iw:ih*0.22:0:ih*0.70,scale=460:-1,tile=4x4' st%02d.jpg
```

- 先只出 1 张（`-frames:v 1`）送 vision 验字幕清晰且没裁歪，再放全量；4 分半视频出 8 张、每张 16 条字幕，逐张让 vision「逐行从左到右、从上到下照抄每格字幕，空的写（空）」。
- 裁切位置要按实际分辨率调：720×960（3:4）的视频底部字幕在 `ih*0.70` 起、高 `0.22*ih` 这一带；1280×720（16:9）横屏在 `ih*0.76` 起、高 `ih*0.18`，`fps=1/2.2,crop=iw:ih*0.18:0:ih*0.76,scale=640:-1,tile=4x4` 每张盖约 35 秒，5 分 47 秒视频 10 张读完；9:16 竖屏先抽一帧看字幕在哪再定 y 偏移，别照抄常量。
- 裁带拼图比整帧拼图小得多、字更大，整帧 4x4/480px 超时的素材，裁带 4x4/460px 通常一次就过；同一素材连续两次 vision 超时就停手换法，别切更小图耗轮次。
- 字幕是按句切的，2.2 秒一帧会有重复帧、偶有空格，按时间顺序去重再顺成通稿；口播里被截半句的地方用相邻两帧拼。
- **60–90 秒的口播别整条密采（会出 8–10 张）：先 `fps=1/2` 粗读 3 张拿骨架，空掉的格用 `-ss <起点> -t 16 -i v.mp4 -vf 'fps=1,crop=iw:ih*0.18:0:ih*0.76,scale=640:-1,tile=4x4' -frames:v 1 x1.jpg` 定点 1 秒密采补一张，仍空就 `fps=2` 按 0.5 秒补。** 粗采跳掉的都是只停 1 秒的短句，看到空格是采样问题不是视频没字幕。
- **读字幕带之前先出 1 张 `fps=1/10,scale=640:-1,tile=2x4` 的整帧联络图判画面形式**（真人出镜 / AI 生成虚拟角色 / 影视素材混剪 / 屏上叠书名或商品卡 / 顶部「内容为文字分享交流」这类免责小字）：形式决定后面按口播拆还是按画面拆，也常是判软文、带货、演绎的第一手证据，比读字幕更快。
- **30 秒以内的纯口播别上 FunASR，字幕带拼图就够了，而且采样要密：`fps=1/0.5`。** 1.2 秒一帧会整条跳过短字幕（一句话只停留 1 秒左右），0.5 秒一帧 25–30 秒只出 3 张 4x4、3 次 vision 读全，比 ASR 的模型加载省得多。片尾固定是抖音的「账号搜索引导页」（黑底、头像+抖音号），后几格发黑/没字幕是它，不是漏抓，往前翻到最后一帧有字幕的格就是全文结尾；ffprobe 时长比 `video.duration` 多出的 3–4 秒也是这个尾页。
- 跑后台 ASR 后**先 tail 一眼日志**（`tail -3 asr.log`）再等输出文件：`ModuleNotFoundError` 这类会在几秒内出现在日志里，不看日志就会白等几分钟还当它在跑。

## 「N 段提示词 / N 条原则」类视频：提示词在卡片上，按章节截中心区 + 高清单帧核数字

视频标题或章节要点里出现「提示词1」「提示词5」这类章节名时，交付是那 N 段提示词逐字原文，不是章节摘要的转述。做法：

1. **章节要点当索引**：登录态页面 innerText 里的章节名常直接标出「提示词1：先查根因」「提示词5：按功能拆文件」和时间戳；没标出的段按口播字幕里「给审核的AI发这段提示词」「然后给审核的AI发这段提示词」这类引子找时间点。
2. **只裁画面中心区做 4x4**，整帧拼图会被背景和底部字幕干扰、卡片字被缩太小：
   ```bash
   ffmpeg -v error -y -ss <段起> -t <段长> -i v.mp4 -vf 'fps=1/2,crop=iw*0.86:ih*0.72:iw*0.07:ih*0.06,scale=620:-1,tile=4x4' -frames:v 1 p1_card.jpg
   ```
   一段 30 秒出 1 张就够，让 vision 逐格照抄「画面中央卡片上的文字，不要概括」。提示词常分 3–4 张卡片连续翻页，拼图只读到前半段就把 `-ss` 起点往后延 10–20 秒再出一张补齐。
3. **拼图里的小数字/数量会读错，落定前必须截高清单帧复核**：实测拼图把卡片上的「3 个任务」读成「5 个任务」、把「返工次数 / 额度消耗」串行。对含数字或短句的那一格截原分辨率单帧（`ffmpeg -v error -y -ss <t> -i v.mp4 -frames:v 1 -q:v 2 hi.jpg`）单独送 vision 照抄；口播字幕数字与卡片数字冲突时以卡片高清单帧为准，台账可两个都记。
4. **口播给例子、卡片给原文**：五段提示词各配一个他本人的踩坑故事（APP 卡死查出每次消息全量重写、35 分钟功能审 22 次拖到 4 小时、10 元配音确认等于 3 万字、单文件 8 天改 190 次），台账分两栏落，聊天里给提示词原文 + 每条一句例子。
5. 视频里点名的编排工具（如多 Agent 分工用的 Orca＝`stablyai/orca`）按常规回 GitHub API 核星数许可，台账注明「角色分工是作者自己的用法，不是工具内置」。
6. 片尾的「五句话总结」常是一张整屏列表卡，抽 1 帧 1fps 就能读全，直接逐字抄进台账当原则清单。

## 推书软文：书名是改过的，到番茄用作者笔名反查真身

「科普」壳的推书视频点名的书名基本是推文化名（防平台查导流），笔名也可能同音不同字。用户追问「这书真的假的 / 下载下来」时，按作者笔名去番茄反查：

1. `web_search "<笔名> 番茄小说"` 定位作者页 `https://fanqienovel.com/author-page/<id>`（站内搜索页 `/search?keyword=` 会 404、`/api/author/search/search_book/v1` 回「参数有误」，别在这两个上面耗）。
2. `curl -s -A '<桌面 UA>' https://fanqienovel.com/author-page/<id>`，正则 `/page/(\d{15,25})` 抠出全部 book id。
3. 逐个 `curl -s https://fanqienovel.com/page/<id>`：**书名只从 `<title>` 读**（`…完整版在线免费阅读_<真书名>小说_番茄小说官网`），简介从 `"abstract":"…"` 读。页面正文和 `"book_name"` 字段被私有区字符（`\ue4eb` 这类）混淆，读出来是乱码，别拿它当书名。
4. 台账两栏写「视频说《X》→ 番茄实名《Y》」，笔名不同字也照记（视频写「临安」，实名「苓安」）；作者页常挂同书多个别名（关键词页 / 搜到的另一书名），一并注明「同书别名」。
5. 简介对得上写「疑似对应」，对不上写「番茄未定位到对应书」，不硬凑。

## 仓库已下架（404 / 账号被封）的核实通道

视频推的开源项目可能发布几天就下架。判法固定四步，缺一步都别下结论：

1. **判死**：`GET /repos/<o>/<r>` 回 404 时同时查 `GET /users/<owner>`（也 404＝账号被封或已改名，不是自己拼错）、`search/repositories?q=<名>`（0 条）、raw / releases / codeload / web.archive（全 404）。全 404＝仓库或账号已下架；只有 repo 404 而 user 正常＝仓库删了或改名。owner 拼写错的话先按「日榜」那节对回真名。
2. **拿索引快照写「它当初是什么」**：web_search 仍会返回已删仓库的 README / package.json / release 正文以及当初的创建日期、许可、附件名（搜 `"<仓库名>"`、`"<owner>/<repo>"`、`"<附件名>.tgz"`、仓库名+关键词）。台账据此写「某日建仓 / MIT / Release 附件 xxx.tgz / README 自述：…」，状态写「已核实仓库已失效（原 MIT，快照核实）」——别写「查无此项目」，也别把快照说成现在还在。
3. **评论区是旁证**：「GitHub搜不到了 / 好像404了 / 咋搜不到呀」常与「有没有投毒 / 有后门」同时出现；作者签名「文件群里取」＝只剩私域转传。这时判断直接写「原件已不可得，流传的包来源不可考，不建议捡」。
4. **给同赛道还活着的替代**：GitHub search 按赛道关键词（`dsh jailbreak plugin`、`破甲`、`dsh-plugin`）找还在的仓库，各给一句星数+许可。DSH 破甲类实测活着的：ADWMC/helm-d（AGPL-3.0）、pugyy/dxkjailbreak（MIT）、superj0107/dsh-pojia、QINGFENGQVQ/dsh-apollo-armor、Minglink/dsh-infinite-gen-n、Water-Run/deepseek-harness-uncensored（DSHU）。这类一律只能装在 DSH 上、装不到 Hermes，回复第一句就要点明运行时归属。

## 步骤（顺序固定）

1. **解析短链**：`new_tab('https://v.douyin.com/xxx/')` → `wait_for_load()` → `js('location.href')`。
   - URL 含 `/video/<aweme_id>` = 单条视频（继续）；含 `/share/user/` 或 `sec_uid=` = 作者主页（转案例卡流程，别往下走）；含 `/note/<id>` = 图文笔记（多图、无视频流，按步骤 3 读 innerText + 逐图 vision，不要按步骤 4 找视频直链）。
   - 落地第一件事仍是**按纪律落台账**（原始链接/作者/数据/要点），抓到后回填。
2. **读页面状态只用 `js()`，不要用 `page_info()`**：`page_info()` 在抖音视频页会抛 `TypeError: Cannot read properties of null (reading 'scrollWidth')`（它读 `documentElement.scrollWidth` 时页面尚未就绪）。改用：
   `js('JSON.stringify({url:location.href,title:document.title,text:document.body.innerText.slice(0,3000)})')`
3. **从 `document.body.innerText` 直接读，多数情况到这一步就够了**——不下载、不转写：
   - **章节要点**：AI 生成、带时间戳的分段摘要。知识/技术类视频这里是全文骨架（实测「垃圾佬 AI 服务器十条铁律」十条全段给全），这是登录态页面**比纯文本抓取多出来的东西**。摘要异步渲染：第一次读 innerText 时「章节要点」标题后面可能只有视频标题、一条时间戳都没有，等 4–8 秒重读 `document.body.innerText` 就有，不需要刷新或重开页面；不要当成「这条没有章节要点」直接跳去抽帧或转写。等两轮（约 8 秒）重读仍没有带时间戳的段落，才算真的没有——30 秒级短口播本来就常没有章节要点，这时直接走第 4 步抽帧，别再空等。**章节要点不是只在长视频里有**：90 秒出头的单人自述也有 3 段章节（引言/观点/新项目），而且分享页 `_ROUTER_DATA` 里没有章节字段不代表没有，登录态页面才看得到。**章节要点里的专名和结论会错**：项目名常被同音写成另一个拼法，作者口播里的「永久开源」「支持某系统」也会被原样抄进摘要——章节只当索引找线索，项目名、许可、收费、平台支持一律回仓库核。
  - 时长从 `document.querySelector('video').duration` 取秒数自己换算（本页的封面/合集列表里也会出现别的集数时长，别拿错）；未起播时是 0，等几秒再读。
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
   - 登录态浏览器在 Mac、ffmpeg 常在容器：按 `Mac 上 curl 下载 mp4 → scp 回容器 → 容器 ffmpeg 抽帧` 走，别在 Mac 上找 ffmpeg。容器直接 `curl` douyinvod 直链（带 Referer + 桌面 UA）实测也下得动，下不动再挂 `-x http://127.0.0.1:7890`。
   - 要一眼扫全片找线索，直接对源视频用 tile 滤镜出一张联络图，省掉先切帧再拼接：`ffmpeg -v error -y -i in.mp4 -vf 'fps=1/4,scale=540:-1,tile=2x4' -frames:v 1 grid.jpg`；2x4 是 vision 能读全的上限，别再放大。**vision 超时先原样重试一次**（超时多是瞬时，同一张 2x4 拼图重试常直接过），仍超时再**把同一份素材重切成 2x2、单帧 420px 的两张**（`-vf 'fps=1/4,scale=420:-1,tile=2x2' -frames:v 2 g%02d.jpg`），别重试原来那张大图；分两张读全 8 格比一张 2x4 稳。**重切后的 2x2 仍超时（同一素材连续两次超时）就停掉 vision，改走转写**，别在拼图上再切更小图耗轮次。
   - **用户问的是「他讲了什么、有哪些方向」而不是「画面里是哪个工具」时，直接走转写，跳过抽帧。** 联络图只回答屏幕上的字，口播的论证结构和方向清单只在音频里；3 分钟视频（playwm 直链 `-A '<iPhone UA>' -e 'https://www.douyin.com/' -m 180` 一次能下全约 37 MB，`ffprobe` 验时长）。转写别临场写脚本：`sed 's/hotword=.*/hotword="<该领域专名> …")/' /opt/data/scripts/asr_funasr.py > asr_<名>.py` 换掉原文件里写死的带货 hotword，再 `(nohup python3 asr_<名>.py v.mp4 out.txt 200 > asr.log 2>&1 &)` 放后台（execute_code 的 `terminal()` 没有 background 参数，子 shell 的 `nohup &` 是唯一能起后台的写法），进度看日志与输出文件是否生成。
   - 联络图上某个小字（如角落的仓库标签）看着像地址但核 404，先回原始帧高分辨率复核：`ffmpeg -v error -y -i in.mp4 -vf "select='between(t,26,32)',scale=1080:-1" -frames:v 4 hi_%02d.jpg` 再送 vision。低分辨率拼图的小字很容易被读成根本不存在的地址，没在第二张高清帧里出现就别写进台账。
5. **短视频默认不做逐字稿，但用户明确要求时立刻做**：默认读到要点就停，别主动上 FunASR（用户说过发的短视频一般不需要）。但用户明确说「下载下来转文字」时照做，不要拿默认规则挡明确指令。
   - **关键：页面章节要点（innerText 摘要）会漏核心内容。** 实测一条搞笑口播，摘要只给「许愿暴富」大意，完整转写才露出硬期限、奖惩条款、反测试这些真正值钱的结构。用户要文字时，摘要不可当完整内容交差——摘要是索引，不是全文。
   - **拿视频直链**：`js('(document.querySelector("video")||{}).currentSrc')`。视频没起播时为空（页面显示 `00:00 / 00:00`），等几秒再读；标签页可能被回收成 `about:blank`，发现就 `new_tab(url)`+`wait_for_load()` 重开，等 `readyState=4` 再取。页面里常有两个 video，取有真实 mp4 src 的那个，跳过 `blob:`。
   - **下载带 Referer + 桌面 UA**：`curl -sL -A 'Mozilla/5.0 (...) Chrome/...' -e 'https://www.douyin.com/' -o video.mp4 '<直链>'`。
   - **转写用现成脚本，别临场写**：`/opt/data/scripts/asr_funasr.py`（FunASR Paraformer，入参 `src out secs`，内部 ffmpeg 解码 mp4）。复制一份、把 `hotword` 换成该视频领域的专名再跑；≤2 分钟整段一次跑完，约 1 倍速，模型加载要约 1 分钟。
   - **同音误识按语境校正，留两份**：专名（GPT / SaaS / MRR / 模型名 / CLI 等）常被同音写错。校正稿 + 原始 ASR 两份都留，校正稿注明改了哪些。

## 坑

- 别默认先跑 `social_fetch.py`：单条视频从登录态页面就能读全，走 TikHub 是白花钱，用户会纠正。
- **别先上 yt-dlp 下抖音单条**：匿名会话里 yt-dlp 报 `Fresh cookies needed`，CDP `Network.getAllCookies` 也可能返回 0 条（未登录）——这条是死路，别在导 cookie 上耗时间。登录态浏览器页面的 `video.currentSrc` 直接给 mp4 直链，拿它走 curl 最快。
- 用户一次甩多条链接时**逐条落盘、逐条读**，每条独立记，别把上一条的待办串台或漏掉。
- 转发率/收藏率按 SKILL.md 的比值公式算（分享/点赞、收藏/点赞）；页面裸数字要自己除，不要凭印象判爆款。
- 收藏位和分享位最容易记反：顺序固定为赞/评/收藏/分享，分享在第四位。确认方法是先试 `document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT)` 找到第四位数字所在元素，看它祖先是否带 `video-share-icon-container` / share 图标，带则是分享。页面换版后这个语义类名可能不匹配（实测 `[class*=某旧类名]` 选择器落空）——别就此改猜，退而取四个单数字文本节点各自的祖先链 `className`：四个槽位各有一个稳定且互不相同的一级类名，实测某一版为赞 `Lr3l3ZEc` / 评 `x6d7guxH` / 藏 `urITFwDq` / 享 `mvwEat0w`。这类 hash 名随版本变，务必在 ≥2 条不同视频上确认签名一致再用，不当永久常量。不要把顺序写成赞/评/分享/收藏。
- 个位数互动不要算比值：赞 3 / 藏 4 这种小样本，藏>赞、享>赞都是噪声、无统计意义，照实记数、不写「收藏率 133%」这类结论。分享率接近点赞率（如 0.85）在话题型短片上是真信号，但同样只在点赞上千时才当数。
- 分享短链可能不是同一条内容：文案与短链实际标题对不上时如实标注、让用户确认，不擅自判定。
- 抽帧读到的仓库地址与搜索结果对不上时，别把主流项目当成视频里那个：搜索常返回同类的星数最高项目，而视频里可能是小众 fork 或已删的仓库。`web_extract` 核仓库地址 404 时，台账标「fork 归属待确认」，只把可核的功能/版本/星数写成事实，不把猜的 owner 写进去。
- **工具推广/宣传类短视频里的浏览器界面是画出来的 mock，仓库 URL、星数、页面布局都是假的，同一支片子里画面之间就会自相矛盾。** 实测一条：一格画着 `github.com/AgentReach/agent-reach` 和「125 stars」，另一格写 `Panniantong/Agent-Reach` 和「125.1K★」，真实仓库是 Panniantong/Agent-Reach、126,367 星。按**项目名**走 GitHub search / `GET /repos/<owner>/<repo>` 拿 `full_name` 和星数定案，画面里的 URL 只当线索；台账照记「视频画面 X → 查时 Y」，并注明画面内自相矛盾，别照画面对链接。
- 图文笔记（`/note/<id>`）没有视频流，别去读 `video.currentSrc` 或 `performance` 里的 mp4；它是几张到十几张静态图，互动数据照读，要点可能只在图里、innerText 为空时逐图 `vision_analyze`。
- **判未登录态别只看「登录」两个字**：页面导航栏常驻「登录」入口、评论区写「请先登录后发表评论」，但标题、时长、赞评藏享数字照样渲染出来了——这算读到了，照常落台账，别因为看到登录入口就退 TikHub。真正的未登录是：标题/数字全空、只剩「加载中」/「视频数据加载中」、`document.title` 为空或只是个 emoji。等 8–10 秒重读一次仍如此才改走 TikHub，别 reload 多轮。
- **登录态页面读不出来时先判死、再退 TikHub，别反复等。** 页面停在「加载中」且 `comments --vid` 回来 `{"count": 0, "comments": []}` 时，「真的没评论」与「CLI 没取到数」同形——不能把 0 写进台账当事实。区分办法：页面正文正常渲染并明写「抢首评」或「暂无评论」（同时互动栏评论位是 0）时，0 就是真事实，照写不用退 TikHub。等 8–10 秒重读一次仍空白才改走 TikHub：`GET /api/v1/douyin/web/fetch_one_video?aweme_id=` 拿 `item_title` / `desc` / `author.follower_count` / `statistics`（含 `collect_count`），`fetch_video_comments?aweme_id=&cursor=0&count=20` 拿热评；两条都要 `-o` 落盘再 parse（见 `tikhub-douyin-endpoints.md` 的控制字符坑），台账抓取通道如实写「TikHub」，章节要点那一栏写「页面未取到」，不编。
- **退 TikHub 后要抽帧时，直链从 detail.json 拿。** `data.aweme_detail.video.play_addr.url_list[0]`（共 3 个备用 CDN）配 `-A <桌面UA> -e https://www.douyin.com/` 直接 curl；该 CDN 常很慢，前台 180s 超时只下来几 MB 时**别从头重下**，用 `curl -C -` 断点续传再跑一轮就能补齐。部分下载的 mp4 也能 ffprobe 出总时长、也能出前面若干帧，先看前段已能拿到大意；要全片就续传后再抽。
- **抽帧联络图 4x4、单帧 480px 宽，vision 能逐格读字幕**（字幕短句清晰可读）；画面里同时有竖排身份标和底部字幕时，让 vision 按从左到右、从上到下逐格报字幕，比笼统问「讲了什么」准。一张 4x4 拼图读 132 秒的口播/信息卡视频一次就够，`fps=1/8` 即可，不必先切帧。
- **画面水印里的作者昵称/抖音号会被 vision 读成另一个名字**（实测把「老陈嘿嚼」读成「老陈聊潮」）：作者昵称与抖音号一律取 `_ROUTER_DATA` 的 `author.nickname` / `author.unique_id`，画面水印只用来校对，别把读出来的名字当作者名写进台账。
- **商品卡/清单类穿搭视频（「原版 → 平替」逐件对照）**：46 秒、6 组对照，一张 `fps=1/3,scale=440:-1,tile=4x4` 联络图就能读完 16 格（每格上半原片截帧、下半品牌+品名+售价+双语字幕），片尾最后一两格是搜索引导页不算漏。**品牌名/品名/价格这类小字必须逐条截原分辨率单帧复核**（`ffmpeg -v error -y -ss <t> -i v.mp4 -frames:v 1 -q:v 2 hi.jpg`），拼图会把生僻字读错，实测「暮棕查卡靴」被读成「暮棕壹卡靴」。这种视频的数据判断看比值：收藏率远高于转发率＝资料型清单（存起来当购物对照），不是社交货币型；作者签名挂商务微信的就是带货号。
- **vision 读卡片上的小字会串句，只有名字/编号/数字能当事实。** 拼图里插件名、大数字、片尾对比（装前→装后）读得准，每条功能描述的小字常被重组成错的句子（半句截断、词序打乱）。台账把功能写成「视频称…」或改回 npm `description` / README 的说法，别把 vision 的转述当引文；「装之前 1,284,930 → 装之后 974,555」这类数字照抄并注明口径未说明。
- **免登录 curl 通道对中等长度视频也走得通，不必先开浏览器登录态。** 132 秒视频照样能拿到 `_ROUTER_DATA` 全部互动数据、19 条评论、`play_addr` (playwm) 直链，`curl -sL -m 120 -A '<iPhone UA>' -e 'https://www.douyin.com/' -o v.mp4` 下到 8.6MB 完整 mp4。用户在车里/半夜甩链接时，先跑这条，成了就省掉浏览器那套。
- **口播里的项目成绩回官方 API 核，不照抄。** 视频说「XX 突破 N 万 Star」时：`curl -x http://127.0.0.1:7890 -A 'HermesArtArchive/1.0' https://api.github.com/repos/<owner>/<repo>` 读 `stargazers_count` / `forks_count` / `license.spdx_id` / `created_at`；owner/repo 不确定先用 web_search 定位。台账写「某日读：Star N、Fork M」，再和口播数字对照——核实到的比口播更值钱。录屏里的星数常是旧截图（实测视频画面 3.8k、当天 API 已 11 万），一律以 API 为准并在台账注明「视频画面显示 X，实际 Y」。
- **口播里的部署/硬件要求回官方 docs 源文件核，再对宿主余量。** 官方文档就是仓库里的 md：`curl -sL https://raw.githubusercontent.com/<owner>/<repo>/main/docs/docs/install/requirements.md` 直接读原文（比抓渲染后的文档站快，不受 JS 影响；路径不对就 `search/repositories` 或看仓库目录猜 docs/ 下的 .md），逐条对视频说的内存/CPU/磁盘/数据库口径，台账写「与官方一致 / 不一致」。推自托管工具时顺手 `ssh <宿主> 'free -m; nproc; df -h /'` 看余量，把官方最低要求和实际剩余内存、磁盘并排写进台账「和我们」一行（如最低 6GB 内存而宿主只剩 6.1GB、盘剩 71G 装不下 200G 级库），给「能不能装、缺什么」的判断。
- **口播自称「某人作品贡献者 / 提交 N 次没被采纳」用 PR 搜索核。** `search/issues?q=repo:<owner>/<repo>+author:<login>+is:pr` 加 `+is:open` / `+is:merged` / `+is:closed` 各取 `total_count`，台账写「共 N 个 PR，开 X / 关 Y / 合并 0」；0 merged 就不在仓库 contributors 列表，自称「最大贡献者」照实标注「自称，无 PR 进主干」，但 PR 数可能比口播更多——不因身份自称就否掉整条。账号（login）怎么定：视频作者→项目 NOTICE/README/PR 里点名的维护者账号，再对照 GitHub 用户主页的姓名/bio 坐实。
- **口播说「永久开源」先读 LICENSE / NOTICE / README，不是看标签。** 「源码公开」＋ PolyForm Noncommercial 这类＝非商用许可，**不属于 OSI 开源**；常见形态是历史提交保持 MIT、新加部分限非商用（NOTICE.md 会明说哪部分适用哪个许可）。同时读 README 的收费口径：是否要求登录作者自家账号、按积分计费、无需自备 API key——这决定「开源免费自托管」成不成立。跨平台也要看 README 表格：macOS 完整、Windows/Linux 常只是命令行预览，评论区问安装包就是旁证。
- **GitHub 搜索 API 不带 token 会很快 429/rate limit，且限流响应体 `total_count` 是 null 不是数字。** 用 `<本机凭据文件>` 加 `-H 'Authorization: Bearer <token>'` 再调；解析 JSON 后用 `json.load(..., strict=False)`（描述里有控制字符），并先判 `d.get('message')` 为空再信 `total_count`，否则会把限流当成「0 条结果」。
- **许可类文件是真源，仓库描述只是门面。** 描述写「源码公开，新增部分限非商用」、license API 返回 `NOASSERTION` 时，去读 `NOTICE.md` / `LICENSE` / `LICENSES/` 拿准确说法（哪些提交按 MIT、哪些按非商用、商业授权怎么申请），台账按它写。
- **视频说「完整清单在评论区置顶」时，置顶常常并不存在。** `douyin comments --all` 拉到的全部评论里找不到那条清单、只有作者一句「我发过，沉底了」时，别卡在评论区也别编：名字清单回登录态页面的章节要点里读（分层列名很常见），台账写「视频称清单在置顶，实际评论无此条」，抓取通道照实写章节要点。
- **口播的「累计 N 万 Star」用逐个仓库实读星数累加核对，并注明口径。** 一屏 15 个工具时先按章节要点里的名字映射到 owner/repo，逐个 `GET /repos/...` 拿 `stargazers_count` 与 `license`，再求和与口播数字比；同名多仓（如 `bytedance/UI-TARS` 与 `bytedance/UI-TARS-desktop`）会让总数差三四万星，台账要写清按哪个口径算、合计多少，别只写「对得上」。章节要点里的项目名常被同音写错（Immich 写成 lmmich），拼写对不上的先用 GitHub search 按星数/描述对回真仓库再记。改过名的仓库 API 会回 301（Open Interpreter 迁到 `openinterpreter/openinterpreter`），curl 加 `-L` 并记最终 `full_name`。
- **联络图 4x4 会漏条目：视频自称「N 点」而格子里只数出 N-1 条时，别按缺条写台账。** 抽帧间隔落在文字切换中间，某条卡片可能整格没被采到（实测「部署前留心 4 点」16 格里只出现 3 条，第 4 条只在切换前后某一秒出现）。用 `ffmpeg -v error -y -i v.mp4 -vf 'fps=1,scale=720:-1' t_%02d.jpg` 出逐秒帧，按时间段找到那张卡片单帧送 vision 补齐，补齐后再逐条核官方文档。
- **免登录 `statistics` 可能整块是 0，登录态页面的点赞位也可能只渲染一个「赞」字没有数字。** 实测 `digg_count/comment_count/collect_count/play_count` 全 0 而 `share_count` 有数，同时登录态页面互动栏显示「赞 / 抢首评 / 收藏 / 1」。这时台账照实写「赞 页面未显示 / 评 0 / 藏 1 / 享 1」，**不写 0 也不自己填**；`抢首评` 就是评论为 0 的坐实。
- **评论 API 返回 `"comments": null` 不是空数组**（`status_code.StatusCode: 0`），与「真没评论」同形——判法同上：看页面是否明写「抢首评 / 暂无评论」，别把 null 当抓取失败，也别当评论数未知去退 TikHub。
- **`_ROUTER_DATA` 里 `author.follower_count` 常是 null，而 `author.signature` 里的「粉丝692427262」这类数字是粉丝 QQ 群号，不是粉丝数。** 台账写「粉丝未取到」，别把群号当粉丝数填进去。
- **`desc` 可能只有 hashtag、没有正文标题**（如 `#玩机 #玩机技巧 #安卓`）：这时内容全在画面里，直接抽帧读屏，台账照实记「正文仅 hashtag」，别当数据缺失。
