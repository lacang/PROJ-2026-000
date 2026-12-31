---
name: github-repo-research
description: "GitHub 仓库挖掘与工具清单核验"
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [github, research, api]
    related_skills: [personal-knowledge-workspace]
---

# GitHub 仓库调研

用户说"去 gh 查一下 X"时的标准打法：先搜、再验、再取内容、最后给能直接用的东西。

## When to Use

- 用户说「去 GitHub / gh 查一下 X」、「GitHub 上有没有做 X 的」
- 用户甩来一组项目/工具（榜单截图、九宫格、链接清单）问「有没有有用的」——这是筛工具可用性，不是选题分析
- 需要按主题找开源工具、数据集、资料库，而 web_search 只能给博客不给仓库
- 需要在仓库里取一手内容（清单、词表、配置模板），而不只是推荐链接
- 用户接着问某个被推荐的开源项目/App「这玩意靠谱吗 / 安全吗 / 能不能装」——按 `references/project-trust-audit.md` 做信任审计（源码扫描、APK 哈希与签名证书、无 CI、配套闭源 App、下载渠道），结论分「靠谱面 / 不靠谱面 / 一句可执行结论」

不适用：已知仓库名只查单个 README（直接 raw.githubusercontent 一次就够）；查代码内容用 `search/code`（需 token，且限流更严）。

## 一、搜索

带 token，别裸打。未认证搜索 10 次/分钟就 429，一轮查询打满就全空。token 在 `<本机凭据文件>`（600 权限，只读不打印）：

```bash
TOK=$(cat <本机凭据文件>)
curl -s -H "Authorization: Bearer $TOK" -H 'Accept: application/vnd.github+json' \
  "https://api.github.com/search/repositories?q=<词>&sort=stars&order=desc&per_page=12" \
  -o /opt/data/cache/scratch/gh_<词>.json
```

查询词多打几种形态再合并：裸词、`topic:<词>`、`<词>+in:name,description`、`<词>+list`、`<词>+awesome`。同一个词在不同形态下命中的是完全不同的仓库集，只打裸词会漏掉小众但正中的项目。

**中文或带空格的关键词用 `urllib.parse.urlencode` 组 URL**，不要手拼 `q=小说+skill+created:>2026-11-01`：手拼的字符串会被服务端当成非法参数，回来的不是 JSON（`Expecting value: line 1 column 1`），白烧一轮配额。

**找某个博主／创作者本人的仓库时，按建仓日期切，不按星数猜。** 先把分享链接解成正文和发布时间（抖音短链：`curl -s -o /dev/null -w '%{url_effective}' -L <短链>` 取到 `video/<id>`，再用 TikHub `fetch_one_video` 拿 `desc` 与 `create_time`），然后用 `created:>YYYY-MM-DD` 加主题词搜、按 stars 排序：建仓日期与发布日同一天、README 关键词对得上的才是本人。星数最高的通常是被转发带火的机构项目，不是作者那个。

**UGC（短视频字幕/截图/弹幕）里的项目名会拼错：`search/repositories?q=<名> in:name` 返回 `total_count=0` 时，先 `search/repositories?q=<名>&sort=stars&per_page=5` 看头几名，按星数量级和 description 对回真名（`pingodotgg/t3code` → `pingdotgg/t3code`、`theyysidev/openui` → `thesysdev/openui`），或 web_search 这个名字找正确拼写和 owner，再回 GitHub 搜，别判定「仓库不存在」。视频把 `SkillSpector` 写成 `SkillSpecter`（少一个 c），直接搜零结果，`web_search("<名> GitHub AI agent")` 一下就带出正确名与 owner。高重名项目一定要先拿到 `full_name` 再下结论；台账里把视频拼写和真名都记上。

**查某个仓库这两天的新分支 / 新 PR（私有仓库）时，本地 clone 和 code search 都不可靠，走分支列表 API。**

- 本地 clone 的 origin 是 `https://github.com/...` 且没带 token，`git fetch origin` 报 `Invalid username or token`，本地分支停在旧提交；不能据本地分支列表判断「没有新分支」。
- `GET /search/code?q=repo:<o>/<r> <词>` 对私有仓库返回 `total_count=0`（未建索引），0 不是「不存在」；全球搜能出结果不代表能搜自己的私有仓。
- 列全量分支用 `GET /repos/<o>/<r>/branches?per_page=100&page=N`，再对每个候选 `GET /commits/<sha>` 取 `committedDate` + 首行标题，在 Python 里按日期倒序排。GraphQL `refs(first:100, refPrefix:"refs/heads/", orderBy:{field:TAG_COMMIT_DATE})` 回来的不是时间序，别信它的顺序。
- 看分支改了什么：`GET /repos/<o>/<r>/compare/<base>...<head>` 取 `ahead_by` 与 `files`；读分支里的文件用 `curl -H "Accept: application/vnd.github.raw" "https://api.github.com/repos/<o>/<r>/contents/<path>?ref=<branch>" -o 文件`。
- PR 状态：`GET /repos/<o>/<r>/pulls/<n>` 看 `state / merged / mergeable_state / head.ref / base.ref`；PR body 里出现 `<!-- CURSOR_AGENT_PR_BODY_BEGIN -->` 这类标记说明是外部 agent 代提交的，body 常写明「先给工程负责人审」这类前置条件。
- 语音转文字把「天枢」写成「天书」；他口中的「天枢」指过多个东西：lacang/nexus（Nexus iOS）、lacang/nexus-dsh（Nexus-DSH）、天枢公司指挥台（Hermes 看板上的多智能体调度）、以及第三方 Primordial-Order/Tianshu-harness。别抓到一个就交差：先把相关仓库的分支按提交日期排出来，挑近两天有新分支或 PR 的那个；同时只读查 `/opt/data/kanban.db` 的 tasks 表（created_by、tenant、workspace_path）看有没有对应的派活记录来印证是哪套在跑。
- 他只给了带方向性的线索时，先穷举再答：把 lacang 名下所有仓库的 `branches` 与 `pulls?state=all` 全拉下来按日期排，再逐个比对，别报一条就交差；一次没对上就扩大范围，禁止回一句「你给个线索」把活推回去。
  - 出处：2026-12-29 03:20 找「服务器上的多智能体调度工具」，第一次猜成 DSH Super-agent，第二次只报了 nexus-dsh 的 PR#1，两轮都被否。

## 二、必守的两条命令形态

**`-o 文件`，不要管道回读。** `terminal()` 的 stdout 约 20KB 截断，直接 curl 到 stdout 会切在 JSON 中间，`json.loads` 报 `Expecting ',' delimiter` 或 `Invalid control character`。必须落盘再用 `json.load(open(fn))` 解析。这一步没有绕过方法，别试纠正字符串转义。

**仓库改名/搬家会 301，必须读回 `full_name` 确认。** `pr3y/Bruce` 现在是 301 到 `BruceDevices/firmware`；curl 不带 `-L` 拿到空 body，`json.loads` 报 `Expecting value: line 1 column 1`，很容易误判成「仓库不存在」。一律 `-L`，并把返回的 `full_name` / `html_url` 打出来核对——对不上说明读的是旧名转发或别人的 fork，星数、版本、release 全是别人的。

**要读仓库里多个文件时，先一次取全树，不要逐个 `contents`。** `https://api.github.com/repos/<o>/<r>/git/trees/<branch>?recursive=1` 落一个 JSON，本地筛路径（`[p for p in paths if 'cardputer' in p.lower()]`），再只取真正要读的那两三个文件。曾为找某个 build env 在不在，循环拉了 50 个 `.ini`，两分钟和上下文全花在无关文件上，而一次 tree 调用就能列出全部命中。

**跨多个仓库拉 metadata 时逐个落盘 + 短超时，别一次并发全拉。** 一轮里同时拉九个仓库的 README/metadata 会整体超时，只落两个文件、汇总脚本还没跑完；改成逐仓库短超时、每个仓库单独写 `<name>.meta`，超时也只丢一个、进度可续。汇总时直接读盘上的 `.meta`，别在内存里攒全部结果——中途挂了还能读盘重算。

**网络极慢（十几 KB/s）又必须拿一整个私有仓库的指定提交时，别硬扛 git clone / codeload。** git fetch 报 `early EOF` / `fetch-pack: unexpected disconnect`，codeload tarball 下到一半截断，`curl -C -` 续不上（响应没有 content-length、不支持 Range）。改成：`api.github.com/repos/<o>/<r>/git/trees/<commit>?recursive=1` 落盘拿到全树（每条 blob 带 sha 和 size）→ 只挑要的目录（脚本/后端/顶层文档，跳过几十 MB 的 evidence、资源目录）→ 线程池 6 并发逐文件 `curl -sL -H "Authorization: Bearer $TOK" -o <out> https://raw.githubusercontent.com/<owner>/<repo>/<commit_sha>/<path>` → 落盘后校验 `os.path.getsize(out) == tree 里的 size`。

**raw 路径里的 sha 必须是 commit sha；写 blob sha 会返回 14 字节的 `404: Not Found`，curl 退出码仍是 0。** 所以不能信「下载成功」，一律按 size 校验，14 字节的文件删掉重拉。

**部署脚本要校验 `git rev-parse HEAD^` 或 `git diff HEAD^ HEAD` 时，光有 tarball 不够，要一个带历史的真 git 仓库。** 慢网下用稀疏部分克隆，只拉 commit+tree 不拉 blob：

```bash
cd <空目录> && git init -q && git remote add origin https://github.com/<o>/<r>.git
git config credential.helper '!f() { echo username=x-access-token; echo password=$GH_TOKEN; }; f'
GH_TOKEN=$(cat <本机凭据文件>) git -c http.version=HTTP/1.1 fetch --filter=blob:none --depth=2 origin <commit_sha>
git sparse-checkout init --cone && git sparse-checkout set scripts prototype docs tests tools
git checkout -q FETCH_HEAD
```

`--depth=2` 让 `HEAD^` 就是父提交（`git rev-parse HEAD^` 能对上）；`git diff --quiet HEAD^ HEAD -- <未检出目录>` 只比 tree 里的 blob sha，不会触发拉 blob；工作树里跳过的目录会被当成未改动，所以 `git diff --quiet HEAD -- <已检出目录>` 干净。

**宿主仓库 origin 是 `git@github.com:...`、容器里没有 SSH key 时**，给容器 git 全局加两条，让脚本里原有的 `git fetch origin` 直接走 HTTPS + GH_TOKEN：`git config --global url.https://github.com/.insteadOf 'git@github.com:'` 和上面的 credential.helper（helper 从环境变量 `$GH_TOKEN` 读，不把 token 写进配置文件）。

**`HEAD` 当分支名取原文。** 不知道默认分支时用：

```bash
curl -sL 'https://raw.githubusercontent.com/<owner>/<repo>/HEAD/<path>' -o out.txt
```

列目录：`https://api.github.com/repos/<owner>/<repo>/contents/<path>`（同样 `-o` 落盘）。

**github.com 被墙/代理不稳时（clone 报 GnuTLS handshake failed），走 gh-proxy 前缀**：

- 源码 tarball：`https://gh-proxy.com/https://github.com/<owner>/<repo>/archive/refs/heads/main.tar.gz`，下完 `tar xzf ... --strip-components=1 -C <dir>`。
- release 大文件同样加前缀；单次常在中途被掐，**用循环 `curl -sL -C - --retry 3 -m 900 -o <file>` 续传到预期字节数（对比 GitHub API 的 `assets[].size`）再解压**，不要第一次失败就换源或判不可用。
- 本机国内镜像可替代通用发行包：Adoptium JDK 走 `https://mirrors.tuna.tsinghua.edu.cn/Adoptium/<major>/jdk/x64/linux/`（直连 200）。
- `api.github.com` 若间歇 000，README/单文件仍可走 `raw.githubusercontent.com` 经 `http://127.0.0.1:7890`。
- `web_extract` 后端配成 ddgs（只搜索不取正文）时会直接报错，别在它上面重试：GitHub 正文改用 `curl -s --proxy http://127.0.0.1:7890 https://api.github.com/...` / `raw.githubusercontent.com` 落盘，或直接 `git clone --depth 1`。
- 若 `api.github.com` 正常而 `github.com` 解析到非 GitHub IP（DNS 污染）导致 `git fetch/push` 报 GnuTLS：起本地 CONNECT 代理把 github.com 指到真 IP（140.82.121.4:443），git 用 `-c http.proxy=http://127.0.0.1:8443`；gh-proxy 前缀只解决下载，不解决 git 协议，`http.version=HTTP/1.1` 也不解决。

## 三、验号：名字重合率高得离谱

搜 `kink` 命中的是 Python 依赖注入容器和 Kubernetes CLI；搜 `bdsm` 命中的是 Bash 数据库管理器和 Bootstrap 条纹生成器。**按名字判断相关性一律无效**，必须看 description 和 README 才能确认。

**判定顺序：description → 取 README（`HEAD/README.md`）→ 星级与 license → 有没有活链接（`*.github.io`、自托管域名）。一个仓库如果 README 里只有徽章没有内容，基本是壳。**

**「本月神级/最新项目」这类榜单用 `created_at` 与 `pushed_at` 验，别照搬视频的「本月新」框架。** 这类合集里多数仓库建于数月之前、只是最近才被带火。两个时间一起看，才能分清是「本月新建」还是「本月翻红」，交付时如实点破，不把营销话术当事实复述。

搜 issue/PR 时命中不等于方案存在：必须逐条拉 `/pulls/<n>` 看 `merged` / `merged_at`，未合并的只能写作「社区尝试」，不能算可复用实现。中文关键词噪声大（如「关闭TTS」多命中播放 bug），要结合正文判定。

## 四、取真内容：数据多半藏在 HTML/JS 里

这类项目的数据（清单、词表、选项枚举）极少放在独立的 `.json`，通常内嵌在单文件 HTML 的 JS 变量或 `<textarea>` 里。做法：下载主文件后，用 Python 正则搜一个**确定会出现的业务词**，从命中位置往回找容器起点：

```python
import re
txt = open('/opt/data/cache/scratch/raw.txt', encoding='utf-8', errors='replace').read()
m = re.search(r'<textarea id="Kinks">(.*?)</textarea>', txt, re.S)
```

如果搜 `var xxx = {` 只找到函数定义，说明数据是另一个变量名或另一个文件——先列 contents 把候选文件全列出来，再逐个搜关键词，不要在同一个文件里反复猜变量名。

## 五、交付形态

用户要的是"能拿走用的东西"，不是链接清单：

1. **能直接用的排最前**（在线表单、生成器、可自托管的站点），带一句它到底解决什么问题。
2. **中文能读的排第二**（有简繁中文内容的站/仓库），英文源只在没有中文替代时列。
3. **真正的内容本体**放最后——搜到的一手数据要译成中文、按原结构组织，用户读的是这份，不是链接。
4. 敏感题材（私密、成人、健康）落 `/opt/data/workspace/02_Knowledge/Personal/私密-*.md`，文件当附件发出去，聊天里只给要点。`.gitignore` 只覆盖 `私密-*.md` 一种扩展名：新格式（`.html` 等）必须先加一条 `02_Knowledge/Personal/私密-*.<ext>`，再 `git check-ignore -v <文件>` 确认命中，否则私密文件会跟着 workspace 一起进仓库。
5. 一手内容是**评分清单／问卷**时，交付形态不是翻译稿，是能填的单文件网页——见 `single-file-web-tool` 技能。
6. 用户要「查底／验明正身」时，交付是逐项给出 `full_name` + 星数 + 到底干嘛 + 风险提醒（license 是否 AGPL、作者是否声明仅供个人试验），不是链接清单；拼错的名字、夸大的「本月新」都在正文里点破。

输出全程简体中文，仓库名、URL、命令保留原文。不写"调研报告"式的小标题堆叠，直接给清单和结论。

## 六、用户说「有没有用的工具」时：筛工具，不做选题

用户甩来一组项目问「有没有有用的」，**默认交付是工具可用性判断，不是选题／蹭热度分析**。用户纠正过这一区别——他不要选题，要看哪个工具真能用。按他自己的目标筛：跟他已有能力重合的、游戏／健身类、作者自述仅供个人试验的、纯选题调研工具，一律判「不推荐」并给一句原因；真正能落地的才深挖 README、安装、实测。

装 Python 工具／从 git 拉包**必须带本机代理**：pypi 直连会静默超时，`uv tool install` 挂死、重试无效。带 `HTTPS_PROXY=HTTP_PROXY=ALL_PROXY=http://127.0.0.1:7890` 再装。这是安装 FIX，不是「这个源不能用」的结论。

**判断工具是否真正可用靠一次最小实测，不看 star 数或 README 承诺**：装完先 `--version` 通，再拿一个已知样本跑一遍最小模式。扫描／审查类工具一律用本地模式（`--no-llm`），不把用户内容发给外部模型。给 skill 做安全扫描用 SkillSpector，CLI 细节与误报判读见 `references/skill-vetting.md`。

**「靠谱吗」的信任审计**（拉源码 grep 埋点/外联/危险 shell、APK 核 sha256 与签名证书、dex 扫 tracker、无 CI 的不可复现性、闭源配套 App、第三方下载站、结论三段式）见 `references/project-trust-audit.md`。

## 七、别做的事

- 不要为了省 token 只打一个查询词就下结论——搜 6–9 种形态是这类活的下限。
- 不要列出没有访问验证的仓库就当推荐：先看 `*.github.io` 或 demo 站能不能打开。
- 不要在回复里罗列所有命中的仓库。用户要的是三五个能用的，横向罗列三十个等于没做。
- 报数量（几组、几项、几个仓库）必须从解析后的结构数出来：`len(cats)`、`sum(len(c["items"]) for c in cats)`。凭读完的印象写数会错——看着像有二十几组的表实际是 16 组 115 项，写错之后既要改文档又要向用户更正。
- 用户把自己收到的段落原样贴回来时，不要再复述一遍，也不要问「你要我做什么」：那是「这段不行／我要能用的版本」的信号，按交付形态升级一档去做（清单→可填页面，摘要→能直接跑的成品）。
