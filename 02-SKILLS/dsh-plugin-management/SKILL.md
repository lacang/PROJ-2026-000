---
name: dsh-plugin-management
description: "DSH 插件安装、卸载、多端同步与 Super-agent 派活"
version: 1.1.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [dsh, 插件, plugin, super-agent, 多端]
    related_skills: [dsh-mobile-app-connect, dsh-cross-host-bridge]
---

# DSH 插件管理（多端安装 / 卸载 / 升级）

## When to Use
用户要把某个 DSH 插件装到「每一个 DSH」/ 指定某台 DSH 上、卸载、升级，排查「装了没反应」，或要把一条任务交给 DSH 的 Super-agent（脚本派活，见下文），或要查服务器/Mac 两端 Super-agent 的进度与成果，或用户问「DSH 现在在跑什么/有没有进行中的任务」，或用户只说「服务器上多智能体调度的工具」问它现在什么情况。

## 实例盘点（这台环境）
- 服务器容器（DSH 0.2.2-rc.5）：`DSH_HOME=<本机凭据文件>`，profiles：`web`（`dsh web` 3080 在跑，主目标）、`headless`（微信 `/dsh`）、`acp`、`sdk`、`sdk-minimal`、`c152-feiyu-lab`（dsh-feiyu 网关，无 web UI）。
- Mac 桌面端（0.3.0-rc.4）：`~/.dsh/profiles/{desktop,web,headless}`；App 在 `/Applications/DeepSeek Harness.app`，**Mac 的 PATH 里没有 node/pnpm/dsh**，一律用 App 自带 CLI：`/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh`。
- **带 Web 面板的插件（super-agent、mobile-remote 等）只装带 web app 的 profile**（服务器 `web`、Mac `desktop`/`web`）；`headless`、`c152-feiyu-lab` 没有 web 服务，装了也没面板可用。
- 容器里还有个 `$HOME/.dsh` = `/opt/data/home/.dsh`（HOME=/opt/data/home），是另一套旧的；装错会白忙。

## 安装（服务器）
```bash
export DSH_HOME=<本机凭据文件> PATH=<本机凭据文件>/bin:$PATH
export http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890
cd <本机凭据文件>/profiles/web
cp -a package.json package.json.bak-$(date +%Y%m%d-%H%M%S)
dsh plugin --profile web add github:TianzeLuo/dsh-super-agent
```
- **必须显式 `export DSH_HOME=<本机凭据文件>`**：不设时 `dsh plugin` 落到 `/opt/data/home/.dsh/profiles/...`（另一套），并因那套的 node_modules 是老 pnpm 装的而报 store v10/v11 冲突，看着像环境坏了，其实是装错 profile。
- 成功判据：输出 `+ <包名> <版本>`，profile `package.json` 的 `dependencies` 和 `dsh.profile.bundles` 都有它，`node_modules/<包>` 在；`cordis.patch.yml` 会自动登记包名。
- git-hosted 插件由 prepare 脚本现场构建，pnpm 的 supply-chain 策略会拒并提示 allowBuilds——把打印的键写进该 profile 的 `pnpm-workspace.yaml` 再重跑。
- 装完**不重启不生效**。用户说「等我的命令重启」就在装完停下，报装了哪几个、等指令（服务器重启见 `dsh-mobile-app-connect`：`bash /opt/data/cache/start_dsh.sh`，别在重启前撞 EADDRINUSE，已写在那边）。

## 安装（Mac）
```bash
cp -a ~/.dsh/profiles/desktop/package.json ~/.dsh/profiles/desktop/package.json.bak-$(date +%Y%m%d-%H%M%S)
cd ~/.dsh/profiles/desktop && "/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" plugin --profile desktop add github:TianzeLuo/dsh-super-agent
```
- 需要 GitHub 可达；Mac 无全局 dsh。`dsh plugin` 内部用 App 自带的 pnpm（versions.json 里写的版本），能从 `~/Library/pnpm/store` 复用。
- 同一个 CLI 对 `web`、`desktop` 两个 profile 各跑一次即覆盖 Mac 侧。

## 卸载 / 升级
`dsh plugin --profile <p> remove <包名>`；升级 `add <包名>@latest`（桌面端会用「旧插件不兼容」整体拒装，见 `dsh-mobile-app-connect` 里 dsh-mobile 那节）。

## 插件市场「系统诊断」通道全红 / 市场 0 收录（dsh-plugin 社区市场）

用户发来「插件市场-系统诊断」三条通道（npm 源、github.com、目录站点）全红的截图时，先分清红是**谁**测出来的，别一上来修网络。

- 这是社区市场插件 `dsh-plugin`（v2.x，dsh-plugin.org，23000+ 收录），不是 `dshmarket`（dshmarket.com）；两个插件装着各有一个市场入口，别混。
- 它的诊断是**宿主机 DSH 服务端**跑的：`POST /dsh-plugin-hub/diagnostics`（NDJSON 流），服务端 spawn `curl`/`git` 探测；每次跑完 `appendLog` 在 `~/.dsh/profiles/<profile>/hub.log` 写一条 `category:"diagnostics", event:"diagnostics.done"`。**hub.log 一条诊断记录都没有 = 诊断请求没走到这台 profile 的 DSH 服务**（App 侧没发出/没到、或连的是别的 host/profile）；先把这一点钉死再查网络。有记录且 3/3 不可达才是本机网络/代理。
- **别用裸 curl 打诊断端点**：`requireTrustedPost` 只认同源 + 登录 cookie，返 `unauthorized` 或 403 `untrusted origin` —— 这是鉴权，不是通道不可达。
- 本机复测用 App 自带 node 直接 import `node_modules/dsh-plugin/lib/services/probe.js` 跑 `probeUrl`/`gitLsRemote`/`systemProxy`（`env -i HOME=... PATH=/usr/bin:/bin:/usr/sbin:/sbin`），三条全 `ok:true` 就证明宿主机通道没问题，问题在请求到达服务之前。
- 探的三条 URL、代理解析顺序（settings.proxy → macOS `scutil --proxy` → env → 直连）、`hub-settings.json` 字段和 6 秒超时阈值见 `references/plugin-market-diagnostics.md`。

## 常见插件
- `github:TianzeLuo/dsh-super-agent`（Super-agent 超级智能体，0.19.0）：Router/Worker 两层代理 + 任务看板，要求 DSH >= 0.2.1、Node >= 22.5，web profile 类可用；重启后左栏出现 **Super-agent**。

## 把任务交给 Super-agent（脚本派活，不用点 Web 面板）

用户说「把这条任务交给 DSH 上的 super agent 去做」时，走 DSH web 的 HTTP API 最快，全部在容器内完成（DSH web 监听 `127.0.0.1:3080`）。查进度见文末「查 Super-agent 进度」。

1. 拿 cookie：token 在 `/opt/data/cache/dsh-web.log` 的 `dsh web: http://172.17.0.2:3080/?token=...` 那行（每次重启换新值）。
   ```bash
   TOK=$(grep -o 'token=[A-Za-z0-9_-]*' /opt/data/cache/dsh-web.log | tail -1 | cut -d= -f2)
   curl -s -c cj.txt -o /dev/null "http://127.0.0.1:3080/?token=$TOK"   # 303 + Set-Cookie
   curl -s -b cj.txt http://127.0.0.1:3080/api/super-agent/ui/state     # 200；active:false, router:null = 还没建 Router 会话
   ```
2. 建/取 Router 会话：`POST /api/super-agent/ui/ensure`，body `{"instance_id":"default"}`（实例 id 见 `/opt/data/home/.local/share/dsh-super-agent/workspace/.dsh/instances.json`）。回包里的 `sessionId` 就是 Router 会话，`dataDir` 在 `<workspace>/.dsh/super-agent`。幂等，重复调返回同一个会话。
3. 发任务：走 mobile-remote 桥的 `POST /m/api/send`，头 `x-mobile-token: $(cat <本机凭据文件>/mobile-remote/auth-token)`，body `{"sessionId":"session-...","text":"<整段任务>"}` → 200 `{"ok":true,"mode":"followup"}`。上万字直接塞 JSON，别截断。
4. 确认在跑：`GET /api/super-agent/status`（带 cookie）看 `snapshot.router.status`（running/idle）与 `snapshot.counts.tasks`（`working>0` 即已派 Worker）；`GET /api/super-agent/ui/activity?limit=10` 看任务列表。

坑：
- `/api/super-agent/*` 要 cookie（`?token=` 登录后拿），`/m/api/*` 要 `x-mobile-token` 头；两者不能混。
- **别用 `dsh_bridge.sh` / `dsh headless --session-id` 去催或续 Super-agent 的 router 会话**：它会报 `runs under agent preset "standard", which the one-shot runner does not compose`，退出码 0、输出空，像派出去了其实没送。续 Super-agent 会话一律走上面的 `POST /m/api/send`。
- 想看 Router/Worker 此刻真在干什么：`GET /api/super-agent/status` 找 `snapshot.tasks[]` 中 `status=="working"` 的 `workerSessionId`，解 `<本机凭据文件>/sessions/--opt-data-home-.local-share-dsh-super-agent-workspace--/<workerSessionId>/session.v4.jsonl.zstd`（node `zlib.zstdDecompressSync` 一行）看末尾 `assistant/message`；session 文件 mtime 在走 = 真在跑。`router.status=="idle"` 不代表活停了，看 `counts.tasks.working`。
- `/m/api/send` 用 GET 会 405，必须 POST JSON。
- Router 收到消息后自己分批派 Worker（第一轮可能几个 working 加一个 failed，failed 是它的重试，不用干预）；任务看板在 DSH web 的 Super-agent 面板里，用户能直接看到。
- 别用 `/api/super-agent/ingest`（那是外部 im/github 事件入站）来派活；人直接下任务用上面的 session 消息。
- 派单成功判据不是 `/m/api/send` 的 200，而是 ~60–90 秒后 `snapshot.counts.tasks.working > 0`；Router 读完任务会先派 2 条左右的侦察 Worker。用户催进度时先查这个，再解 working worker 的会话末尾看它做到哪一步，别只转述 `lastReport`（那字段常常是空的）。
- 带 cookie 的 curl 突然返回空（JSON 解析报 `Expecting value`）= cookie 失效/DSH 重启过，重跑步骤 1 的 `?token=` 登录再查；别当 DSH 挂了。

## 分阶段派活：上一阶段收尾后自动发下一阶段（用户说「做完直接进 X」）

用户要求「合并完直接进审计」这类接续指令时，不要现在就把第二阶段塞进 router 会话（会和工作中的 Worker 抢/打乱计划），也不要靠人再喊一次：写一个盯梢脚本后台跑，条件满足才 `POST /m/api/send`。
1. 第二阶段任务正文单独落文件（每行一段、可直接当 text）；盯梢脚本**发送时才读该文件**，所以等待期间你还能改任务书、补技能路径，不用重启脚本。
2. 完成判据：`snapshot.tasks[]` 里第一阶段任务（按 title 关键字识别，注意排除同名侦察类任务）已有 `lastReport`，**且** `router.status == 'idle'` 且 counts 的 working/queued/starting/blocked-approval/blocked 全为 0，连续 2 次（每分钟一次）成立才发——单次空闲可能是批次间隙，`blocked-approval` 不等于做完。
3. 盯梢循环带上限（8h）与 flag 文件防重发；用 `terminal(background=True, persist_on_release=True, notify_on_complete=True)` 起，不要 nohup。
4. 任务书里给 Worker 的外部资料一律写**绝对路径**（服务器共享盘），并写明「开工先读、照清单打勾、缺证据退回」；Worker cwd 都是 /opt/data 不代表它会自己找文件。

## 查 Super-agent 进度（服务器端 / Mac 端）

用户问「两端超级智能体进度」时，两端查法不同，别只查服务器。

- **用户说「服务器上装的多智能体调度工具」没点名时，默认指 DSH 的 Super-agent**（Router 派活 + 多个 Worker，一个工作单元对应任务看板里的 task）；同一 web profile 还装过 `@nanmicoder/dsh-agent-teams`（captain/members/tasks 团队式多智能体，数据在 `<本机凭据文件>-teams`）。两者都是容器内 DSH web（3080）的插件，不是 systemd 服务也不是 docker 容器：先看 `<本机凭据文件>/profiles/web/package.json` 的 `dependencies` 确认装了什么，别先去翻宿主机 systemd/docker/端口，那里没东西。
- **服务器端**（容器内，带 cookie）：`GET /api/super-agent/status` 读 `snapshot.router.status`（running/idle）、`snapshot.counts.tasks`（queued/starting/working/failed/idle）、失败任务看 status=failed 的 title；`snapshot.tasks[].lastReport` **只有 reason/at、没有正文**，要结论预览得打 `GET /api/super-agent/ui/activity?limit=N` 的 `lastReport.preview`。顶层 `lastError` 常是历史残留（如 `the Worker is already running task tsk_…`），不能当现行卡点。
- **任务状态 `idle` ≈ 已完成待命**，不是没开始；还有没有活只看 counts（working/queued/starting > 0）。
- **状态回包很大**（带全部 `snapshot.tasks`，一百多条就过万字符）：capture 进变量再 `json.loads` 会因输出被截断报 `JSONDecodeError: Expecting ',' delimiter`。先 `curl -s -b cj.txt -o /tmp/sa_status.json http://127.0.0.1:3080/api/super-agent/status` 落盘，再 `json.load(open(...))` 过滤，只打印 counts、按时间倒排的几条和失败条。
- **`counts.tasks.failed` 不等于有活没做完**：Router 重派的任务标题带「（重派）」「换模型重试」，按 title 找对应的成功条（idle + completed）再判；要报的是没有对应重派条的 failed，或 working/queued 长期 > 0。
- **Mac 端**（桌面版 DSH，容器够不到它的 HTTP API）：直接读它的数据文件 `~/Library/Application Support/dsh-super-agent/workspace/.dsh/super-agent/journal.jsonl`（同行目录 `router.json` 有 sessionId；`workspace/.dsh/instances.json` 是实例表，`workspace/.dsh/super-agent.topics.json` 存 topic 目标）。一行一事件，事件类型键是 **`t`** 不是 `type`：`task.created`（`task.title`）、`task.updated`（`patch.status` + ms 时间戳 `at`）、`task.reported`（`report.reason` completed/error + `report.text` 完整结论）、`trigger.*`/`batch.*` 是 Router 批次。
- Mac 端任务状态会长期停在 `working`（报告回来了 Router 也没改），**判断停没停看最后事件时间**：journal 最后事件和 mtime 跟现在差几小时就是已停手等指令；「最近在干什么」= 按 task.updated/reported 时间倒排最近 5 条 title。

## 查「DSH 现在有没有在跑的任务、要不要帮它」（无 cookie 的只读查法）

用户问「看看 DSH 现在进行中的任务」时，先证明有没有活，再报最近一条的结果和下一次定时。DSH web 的 `/api/*` 不带 cookie 一律 `unauthorized`（token 在 `/opt/data/cache/dsh-web.log` 的 `?token=` 行），没 cookie 时直接读落盘文件更快：

- **在跑的进程**：`ps aux | grep -E 'dsh (headless|web)'`。`dsh web` 是常驻面板，不算任务；没有 `dsh headless` 子进程且没有新写的 session 文件，就是空闲。
- **最近有活动的会话**：`<本机凭据文件>/mobile-remote/session-activity.json`（sessionId → 最后活动 ms 时间戳），按值倒排取最近几条；标题在 `session-titles.json`。会话正文在 `<本机凭据文件>/sessions/--<cwd 路径 slug>--/<sid>/session.v4.jsonl.zstd`，解压用 node（python 没装 zstandard、也没有 zstd 命令）：`node -e "const z=require('zlib'),fs=require('fs');console.log(z.zstdDecompressSync(fs.readFileSync(p)).toString())"`。末尾有 `turn/end` 且 `reason.kind=="completed"` = 那一轮跑完了。
- **Super-agent 两个实例**：`.../dsh-super-agent/workspace/.dsh/super-agent/journal.jsonl`（default）和 `.../workspace/instances/<inst>/.dsh/super-agent/journal.jsonl`（如「调研」）；`workspace/.dsh/instances.json` 有实例表与 unread 计数。看最后一条事件的 `at` 离现在多久就能判空闲。
- **定时任务**：`<本机凭据文件>/storages/schedule.json` 的 `tables.tasks`，每条 `record.title` + `record.rrule` + `record.scheduledAt`（UTC ISO，报给用户换成北京时间）+ `status`（active/ended），`involvedSessionIds` 指回跑它的会话。
- **插件自身报错**：`<本机凭据文件>/dsh-help-me-to-ask.log` 里出现 `QUOTA`/`Insufficient Balance` = 「帮我问清楚」插件的 brain 默认走 deepseek 官方余额不足、已降级手动确认（`analyze-fallback`）；DSH 主模型走 `cordis.patch.yml` 里的 ark，两者互不影响，别把它当成 DSH 挂了。

坑：
- **journal 里的 `task.updated` 状态不回落**：任务 `task.reported`（completed）之后 status 可能仍是 `working`。判「有没有在跑」看最后事件时间与有没有新事件，不要逐条看 status 字段下结论。
- **别把 journal.jsonl 整段打出来**：单文件 1.6 MB、上百条报告，一 grep/tail 就吃掉几万字符并触发截断。用 python 逐行 `json.loads`，只聚合「最后事件时间 + 最近几条 title/status」再打印。
- **会话目录有两套 cwd slug**（`--root--`、`--opt-data--` 等），按 `<本机凭据文件>/sessions/` 下 `ls -lat` 找最近改动的那个，别只翻 `--opt-data--`。
