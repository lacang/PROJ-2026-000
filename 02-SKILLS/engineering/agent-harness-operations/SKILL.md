---
name: agent-harness-operations
category: engineering
description: "第三方 agent harness 安装与选型"
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [harness, agent, opencode, dsh, coding-agent, install, npm]
    related_skills: [rootless-service-ops, delegated-work-supervision]
---

# 第三个 agent harness：选型、安装、验证

## When to Use

- 用户问「harness 是不是比现在的好用」「要不要装一个」「他跟你有啥区别」
- 要在这台机器上装 Claude Code / Codex / OpenCode / dsh 这类 coding agent，作为可派活的工人
- 用户问「挂在服务器上占资源吗」

## 先把三者的分界线说清

2026 年的行业口径：**harness = 模型外面的运行时**（循环、工具、上下文管理、权限、沙箱、压缩）。框架是给你积木自己搭，harness 是搭好的整台机器。

分层不是二选一：

- 需要判断、查资料、临场改方案 → 上层 agent（我）
- 已经想清楚、每天重复执行几十遍 → 纯脚本（零 token、不会幻觉）
- 长时间在一个仓库里读-改-跑测试-看报错-再改 → coding harness

**不要把「再装一个 harness」说成「升级」**，那就是多一个能派活的工人，不是另一个我。用户问「他跟你有啥区别」时，四个真实差别点：没有跨会话记忆、不会自己定时动、只在终端/浏览器里而不是在他手机上、模型钉死。它强的地方只有一个：沉得住，长任务不断线。

## 装之前先能回答四个问题

用户几乎必然追问，装之前就想清楚、装完第一句就报：

1. **谁出的**——官方（dsh 之于 DeepSeek）还是第三方（OpenCode 之于 SST）
2. **走谁的账单**——自家 API key、免费网关、是否需要账号
3. **占多少资源**——实测 RSS，不是估
4. **跟现有工具什么关系**——能不能替代，为什么还要它

他在问「你刚才装的是啥」时，说明前面已经没说清。连着装两个不同的 harness 尤其要把名字、出品方、区别一次讲明，否则他会记混。

## 名字一次说全，别丢缩写

用户用语音输入，缩写在转写里会丢信息：只报「dsh」时他可能理解成另一个包的依赖，一句「那得删了」就删错了对象，事后要重装一遍。第一次提到就写全 **DeepSeek Harness（命令 `dsh`）/ OpenCode（`opencode-ai`）**——中文名、命令名、出品方一起给，之后才用缩写。

连着装过两个 harness 时，卸载前必须点明对象：「现在只剩 X，要删的是 X」而不是「那 1.2 G 里有一大半是它的插件包」——后者会被理解成还在说上一个。说清「删 A、留 B」再动手。

## 能不能删、占多大，跑了再说

不要凭印象说「这 1.2 G 有一大半删不掉」。npm 装的依赖全在主包自己的 `node_modules` 里，`npm uninstall -g <包>` 三秒清空，唯一需要手动删的是 home 目录（如 `$DSH_HOME`）。说错这一句，用户会当场反问「你不是说删不掉吗」，之后你报的所有数字他都要打折扣。

规则：磁盘占用、可删性、残留位置这类数，一律先跑命令拿真实值；没跑过就明说这是估的数，别用陈述句。

## 安装：npm 那三堵墙不重复讲

无 root 环境下的前缀、`--allow-scripts`、postinstall 空壳这三个坑见 `rootless-service-ops` 的「安装：不碰系统目录」。这里只补 harness 特有的：

**`node-pty` / `koffi` 这类原生模块不放行，等于命令执行功能是坏的。** 它们靠 install script 编译 prebuild，被 npm 12 拦下后包能装、版本号能打，但一执行 shell 就崩。放行清单要按 npm 自己提示的那串包名全给：

```bash
npm i -g --allow-scripts=pkgA,pkgB,pkgC <主包>
```

## 桌面客户端需求：给原生 .app，别拿网页版/CLI 顶

用户说「桌面客户端」「在我 Mac 上装一个 X」，要的是能双击的原生 app，不是 web、不是命令行、不是 SSH 隧道。用户会明确拒绝网页版替代，别主动推。

- 先确认官方桌面版是否支持目标机（芯片 + macOS 版本），不支持再找社区版，不要默默退回 CLI 或 web。
- 大文件下载失败别当死结，按 `references/desktop-client-install.md` 探源 + 裸连，几十 MB 到几百 MB 的包都能拿下。
- 装完自己截图核实桌面图标和打开的窗口，别让用户自己看。

## 验证：不看 --version，跑一个真实任务

只看到 `added N packages` 或版本号 = 没装好。在空目录里派一个自验证的小活：

```bash
mkdir -p /opt/data/cache/scratch/harness-test && cd $_
<harness 的非交互模式> "创建 hello.txt 写入当前日期时间，然后读回确认"
ls -la && cat hello.txt
```

判据三条：文件真的在、内容真的对、它自己执行过验证（日志里有它跑的命令和回读结果）。三条都中才算通。

## 免费模型通道：四个必查项

免费档不是白给，四件事决定它能不能用来跑私有代码：

1. **限时**——官方常写 for a limited time，不公布截止日，随时可能停，不能当基础设施依赖
2. **参数缩水**——免费档上下文/输出常砍到付费档的几分之一（200K vs 1M 这种），写小脚本够，啃大仓库会卡
3. **按 IP 限速**——连着跑几十轮会被卡，长任务要么降频要么换付费 key
4. **数据留存政策**——**这一项必须查**。同一批免费模型里有的零留存，有的免费期内收集数据用于改进模型，用错档等于把私有代码送出去

另外：部分网关的免费模型只在该应用内可用，拿它的接口给别的程序调会直接 403。这是供应商政策，不是故障。

## 资源口径要实测，不要估

后台起服务 → 等 20~30 秒加载完 → 看 RSS：

```bash
ps -eo pid,rss,pcpu,args --sort=-rss | grep '[d]sh web' | awk '{printf "%.0f MB, CPU %s%%\n", $2/1024, $3}'
```

实测锚点：`dsh web` 约 413 MB、启动瞬时 17% CPU、空闲近 0；整包装下来约 600 MB 磁盘。跟用户现有负载对比着说——服务器 7G 内存可用 4G，一成占比可以接受，但**别跟 whiper 类模型同时跑满**，两个凑一起就开始吃 swap。

探活返回 401 是好事：说明界面默认有访问控制，挂公网不是裸奔。

## dsh 本机已验证事实（2026-11）

- 二进制在 `<本机凭据文件>/bin/dsh`（早期在 `.npm-global`）；`which dsh` 报 not found 只说明 PATH 没带它，不等于没装——先 `export PATH=<本机凭据文件>/bin:$PATH DSH_HOME=<本机凭据文件>` 再 `dsh --version`。DSH_HOME 不带会落到别处另建一套 profile。
- profile 在 `<本机凭据文件>/profiles/<name>`（headless、web、sdk、sdk-minimal、acp 等；web 是 3080 工作台，headless 是派单/桥接）。两端版本各拿一遍：服务器是 `.dsh_npm` 那个 `dsh --version`，Mac 桌面端是 app 包内 CLI（见 references/dsh-plugin-install.md）。`dsh plugin [--profile X] add <pkg>` 是把参数转发给该 profile 目录里的 **pnpm**，不是 npm；npm 12 那套 `--allow-scripts` 在这里不适用，postinstall 被拦要用 pnpm 的 allow-builds。
- 社区插件都是 npm 包，用包名不要用 github 链接：`dshmarket`（插件市场）、`dsh-better-sidebar`（文件树/侧边对话）、`dsh-context`（token 与花费）、`billion-context-dsh`（ACP 自动压缩）、`dsh-memsearch`（跨会话记忆）。这些都不是 DeepSeek 官方，报状态时要标发布者与权限。
- 小红书类分享链接的笔记正文不用登录就能拿：`curl -sL -A '<iPhone UA>' '<链接>'`，正文在 `<meta property="og:description">` 里，比开浏览器稳。
- 抖音单条视频能直接读：分享页 `_ROUTER_DATA` + 评论 API + 下 mp4 抽帧，做法在 `social-content-opportunity-research` 技能的抖音零成本读取参考页里。`web_extract` 拿不到时不要只停在搜标题。

## DSH 社区插件的评估与安装

用户问「这几个插件要不要装 装上吧」时，别只看星数：先两端口 `dsh --version` → `npm view <pkg>@<ver> engines.dsh peerDependencies --json` 对兼容区间（最新版常要求比现装机更高的 DSH，就按区间退一版 `--save-exact` 钉住）→ 保险装到服务器 `headless`+`web` 与 Mac `desktop` 三个 profile → `plugin list` + `--dump-config` + `dsh_bridge.sh` 让它列自己的工具名做端到端验。装完按「用处/代价/风险」说明装哪几个、跳过哪几个（代价看系统提示词增量、包体积、许可附加条款；风险看是否把内容发第三方、是否要额外代理层）。Mac 上 CLI 在 app 包内、`desktop` profile 不能 `--dump-config`、生效要重启 app（先查有没有会话在写）。重启 dsh web 用 `start_dsh.sh`，并先告知中断窗口。命令与坑见 `references/dsh-plugin-install.md`。

## 已验证的两种配置

装法、非交互调用、key 注入、启动参数见 `references/verified-harnesses.md`。

## 持续同步上游与竞品：比什么、比完怎么判

用户把「时刻跟最新款 agent 同步」当长期主线时，要建的是**机制**而不是一次性调研。机制分两半：取数（写脚本，见 `hermes-runtime-diagnostics` 的「空输出型巡检」）与判据（下面这些）。

### 比什么，不能比什么

- **版本号只能自家比**。Hermes 自己看 Docker Hub 的 stable/canary tag，Claude Code 看 npm dist-tag，Codex 看 GitHub releases。**四条版本号节奏完全不同，拿「我 v0.x 他 v2.x」说落后多少是无效对比。**
- **能比的是能力条目**：changelog 里的功能名词（新工具、新机制、新默认行为），逐条抽成「源/版本/内容」三元组做指纹，与上次存的指纹做差集。新增条目就是这次要看的。
- 抓不到网络时不要输出「无更新」——那就是静默假成功，与“真的没变化”同形。

### 判据：真正的差距只有三样

外面那批工具（Claude Code、Cursor、Devin、Manus、Operator）宣传上差异几十项，**架构层面的真差距只有三样**：

1. **并行子代理**
2. **Hooks + 细粒度权限**
3. **上下文分层**

其余（插件市场、计划模式、出图、自托管 runner）都是产品包装，或者已经有等价物。先查自己的框架是否**本来就支持、只是没开**——很多“缺的能力”其实是配置项没启用，不是没有。

### 补不补：按自用场景算账，不按“他有我没有”

判据是「单用户自用」而不是「多租户生产」。同一批差距，优先级可能完全相反：

| 能力 | 在单用户场景的实际价值 |
|---|---|
| 检查点/回滚 | **最高**。改坏一份配置/脚本/固件源码，没有任何退路；一个 `pre_tool_call` 钩子在覆盖前快照就够了 |
| 并行工作树（git worktree） | 低。同时只推一条线时，多一份工作树的收益远小于维护成本 |
| 沙箱隔离 | 低。只跑自己的代码、只碰自己的机器，隔离解决的是不存在的问题 |

**“能直接拿过来用” ≠ “应该拿过来用”。** 报结论时把「值不值得补」与「好不好补」分开说。

### “被完全替换”的正确回应

用户担心「模型一换我就没了」时，不要说“我不会被替换”。真正的护城河不在模型，在**不绑定模型的那一层**：入口（反代/手机页/聊天平台）、工作台与记忆、技能库、隧道、固件包、已建的服务。模型是可替换的零件，这些东西不是。判断一项投入值不值得，问一句“换模型后它还在吗”。

## 装完没活就卸，别占磁盘

装完当天就验证通、但没有活要派时，直接卸干净。用户会算账：`dsh` 连依赖 1.2 G、671 个包，白占着就是负担。重装只要 30 秒，成本远低于长期占用。

卸载三步（顺序不能错）：

```bash
# 1. 先停服务。pkill -f "dsh web" 会连自己一起杀（命令行里含同样的串），改用端口或精确 PID
ps -eo pid,args | grep -E "npm-global.*dsh" | grep -v grep   # 找 PID
kill <pid>
# 2. 卸包
NPM_CONFIG_PREFIX=<本机凭据文件>-global npm uninstall -g @deepseek-ai/dsh
# 3. 清 profile 和残留（npm uninstall 不删 $DSH_HOME）
rm -rf <本机凭据文件> <本机凭据文件>-global/lib/node_modules/@deepseek-ai <本机凭据文件>-global/bin/dsh
```

卸载后必须复验三处：`bin/` 为空、`lib/node_modules/` 为空、端口已释放。只看到 `removed N packages` 不算完。

重装命令存下来（带全部 allow-scripts，否则 shell 执行功能是坏的）：

```bash
NPM_CONFIG_PREFIX=<本机凭据文件>-global npm i -g \
  --allow-scripts=@deepseek-ai/dsh-subprocess-local,koffi,node-pty,@google/genai,protobufjs \
  @deepseek-ai/dsh
```

**重装后必须再跑一遍真实任务**：home 目录删过之后 profile 会重新初始化，版本号照常打得出来，但 key 装载、profile 组合这些环节都重走了一遍，不验等于没装。

## 给 Hermes 装 skill/插件：官方命令失败就手动 clone

需要装第三方 skill/插件时，若 `hermes plugins install <owner>/<repo> --enable` 因网络/TLS 中断装不上、带 `HTTPS_PROXY=...` 重跑也不落位（`plugins list` 查不到），走手动路径：

```bash
# 1. 先探活哪个代理端口通（本容器 7890 通常通，7891/1087 常不通）
curl -s -o /dev/null -w "%{http_code}" -x http://127.0.0.1:7890 --max-time 8 https://github.com

# 2. 带 git 级代理浅克隆（env 变量不管用时用 -c）
git -c http.proxy=http://127.0.0.1:7890 -c https.proxy=http://127.0.0.1:7890 \
  clone --depth 1 https://github.com/<owner>/<repo>.git /opt/data/cache/scratch/<repo>_src

# 3. 把仓库的 skills 目录拷进本地技能树（按类别放）
cp -R /opt/data/cache/scratch/<repo>_src/skills/* /opt/data/skills/software-development/<repo>/
```

装完必须 `skill_view(<某个 skill 名>)` 能读出来才算装好——只看到文件落盘不算，这是「文件存在≠能力可用」的具体落点。本地技能树是 `/opt/data/skills/<category>/<name>/SKILL.md`，不是 `$HOME/.hermes/skills`；`~/.hermes` 在容器里对不上实际加载路径。

## 别做的事

- **没有具体的活要派就先别装。** 装之前先想清楚它要接手哪一类任务，否则装了只是占 600 MB。
- **不要顺手开公网入口。** 要挂出去得配密码 + 反代，先说资源和步骤再问，别自己动 nginx。
- **不要拿免费档跑长期依赖。** 它随时会停；要么接付费 key 走官方 API，要么只在临时小事上用。
