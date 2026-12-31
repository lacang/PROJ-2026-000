---
name: nexus-server-rollout
description: "天枢 Nexus 服务端发版部署与生产验收"
version: 1.0.0
author: 大骚鱼
license: 自用
metadata:
  hermes:
    tags: [ops, nexus, deployment, acceptance, rollback, sideload]
    related_skills: [isolated-parallel-deployment, nginx-service-gateway, ios-sideload-app-ops, deployment-push-safety]
---

# 天枢 Nexus 服务端发版部署与生产验收

用户甩来「天枢 Nexus Build N 全量部署与生产验收」，给私库 lacang/nexus 的冻结提交、docs/HERMES-BUILD33.md 式文档和 scripts/nexus_build*.sh 脚本时走这套。目标：真上线 + 真验收 + 可回滚 + 逐项清单，不是审计报告。

## When to Use

- 用户发来「天枢 Nexus Build N 全量部署与生产验收」或 Nexus 服务端升级/发布/回滚任务，点名私库 lacang/nexus 的冻结提交与 scripts/nexus_build*.sh。
- 用户说「在手机 APP 里把模型给我配好」（语音转写常成「天书」＝ 天枢）→ 走「给手机 App 加模型供应商（providers API）」节，别去动 Hermes config.yaml。
- 要改 Nexus 的运行时配置、语音、SideStore 源或排查它上线后的问题。
- 用户说「我在手机 APP 上给你发了那事，你同步去接一下」或提到 Dot 会话发来的 Nexus 接线/验收任务。

## 现场（先核再动）

- 容器内生产代码 /opt/data/nexus/prototype，状态 /opt/data/nexus/prototype/.state（600，chat.db/events.db/providers.json/tts.env/mobile-sites.env/nexus.pid），发布目录 /opt/data/nexus/releases（source.json + version.json + IPA），Python /opt/hermes/.venv/bin/python。
- 服务：uvicorn 监听 0.0.0.0:3095，由 /opt/data/scripts/nexus_guard.sh 每 20 秒查 healthz 并用 prototype/run.sh 拉起。
- 对外：https://<服务器IP>:8082/nexus/（宿主 nginx stream ssl_preread 分流 8082 → 127.0.0.1:10443，LE IP 证书 nexus-ip，nexus-cert-maintain.timer 续期）；/dsh/ → 容器 3080，/hermes/ → 宿主 9119；SideStore 源 = releases/source.json。宿主 root@<服务器IP> 用 <SSH私钥路径>。
- 生产仓库 /opt/data/nexus 有自己的 git 历史和未提交改动，先看 git status/diff，别覆盖或清理。

## 生产分支快进升级（保留 .state，不跑 build 脚本）

用户给「把 /opt/data/nexus 无损更新到 origin/<branch> 最新提交 <sha>」时，直接在生产检出快进，不克隆新目录也不走 build 脚本：

1. 前置：`cd /opt/data/nexus && git status --porcelain` 必须为空；`git fetch origin <branch>`；`git checkout <branch> && git pull --ff-only origin <branch>`；`git rev-parse --short HEAD` 等于点名提交。
2. 备份留证：kill 前先记 `.state/chat.db` 与 `.state/companion-media` 全量 sha256，再 `cp -a .state /opt/data/nexus-pre-runtime.<rand>/state`。
3. 停：`pgrep -f '^(/usr/bin/|/bin/)?bash /opt/data/scripts/nexus_guard.sh$'` 必须只有 1 个，`kill -STOP` 挂起看护（不挂它会抢着拉起），`kill -TERM $(cat prototype/.state/nexus.pid)`，等进程真消失。
4. 起：`cd prototype && ./run.sh`；run.sh 的 9 秒等待窗可能报 failed，随后 `curl /healthz` 200 即算起，别急回滚；`kill -CONT <guard>` 恢复看护。
5. 验收：healthz 200、HEAD 相符、`sha256sum -c`（chat.db）与 companion-media diff 无变化；语音等业务接口逐项实测（三条音色 sample 都要 200 + audio/mpeg，ffprobe 认 MP3）。

## 分支上的后端功能开发（不是发版）

用户甩来「在 lacang/nexus 的某分支把后端几根线接通」这类任务时，交付是带验收测试的 PR，别直接改生产：

- 在 /opt/data/nexus 下 `git fetch origin <branch>:refs/remotes/origin/<branch>`，再 `git worktree add -B work/<名字> /opt/data/cache/scratch/<dir> origin/<branch>` 建独立工作树。生产检出 /opt/data/nexus 和它的 .state 一律不动；测试只在工作树里跑 `PYTHONPATH=prototype /opt/hermes/.venv/bin/python -m unittest ...`。
- 容器里 git 访问 github.com 可能因 DNS 被污染报 `GnuTLS handshake failed`（github.com 解析到 57.x 假 IP，api.github.com/codeload 正常）：起本地 CONNECT 代理把 github.com 指到 140.82.121.4:443，git 加 `-c http.proxy=http://127.0.0.1:8443` 即可 fetch/push；`gh api` 不受影响，PR 走 gh。
- Hermes 运行时接法（工具注册表动态发现、MCP、记忆文件、宿主机 Docker 受控服务、持久后台任务、审批门禁与测试隔离）见 `references/hermes-runtime-bridge.md`。
- 长开发在主会话里要边做边报：开工先回一句方案和预计时间，之后每隔几分钟给一行进度；主人说「停下来」立刻 kill 测试/后台进程，再报当前状态（分支、改了什么、测试到哪、有没有动线上）。别闷头连调二十多分钟工具才抬头。

## 手机 App 派来的活怎么接（Dot 会话）

- 界面里的 Dot 不是另一个 AI，就是这个 Hermes 在 api_server 会话里的回复（`api_nexus_dot_<ts>_<hash>`，标题 `数字伴侣` 或 `Dot · …`）。用户贴 Dot 聊天截图问「他怎么这么说 / 为什么接那个模型」时，直接查该会话 messages、`session_model_usage` 与 `/opt/data/logs/errors.log`，别当成第三方来评价或夸口自己不一样。
- 手机 App（天枢/Nexus，界面里叫 Dot）发来的任务不在微信会话里，而落在单独的 Hermes 会话 `api_nexus_dot_<ts>_<hash>`（source=api_server，标题 `Dot · …`）。用户说「我在手机 APP 上给你发了 X，你同步接一下」时去那里找：查 `/opt/data/state.db` 的 messages（`session_id LIKE 'api_nexus_dot%' ORDER BY id DESC`，或按时间窗筛 role='user'）或 session_search 该会话读最新消息。任务正文常被 App 截断，别指望结尾有完整参数，缺的部分从候选工作区 docs 里补。
- 那个会话此刻往往就在改同一套 /opt/data/nexus 文件：先只读看它写到哪（git status、日志、probe JSON、.state 的 mtime），不要和它并发写同一批文件；要「同步接」就另起后台只读核验，回报已完成/未完成/失败清单，写生产留给在跑的那一路。
- 用户的语音转写会把英文缩写换成别的字母（DS 变成 DSA 之类）：别照字面 grep 那个词。查 state.db 里最近几小时用户的对话，确认他刚改了什么（比如模型切线路），再按那个动作去对配置；自己的理解如果不是唯一可能，回话时写明「我按哪条来对」。可用 `python3 - <<'EOF'` 只读打开 `file:/opt/data/state.db?mode=ro`，按 id 区间连读 user/assistant 消息。

## 模型线路核对（用户说「换了新线」）

- 先看现役：`/opt/data/config.yaml` 的 `providers` / `runtime_provider` / `default_model`（ark → `key_cmd: cat <本机凭据文件>`）；DSH 看 `~/.dsh/profiles/<profile>/cordis.patch.yml` 里的 `llm-pi-ai` 与 `agent-default-model`（Mac 端 `ssh mac`）。
- Nexus 自己的模型目录在 `prototype/.state/providers.json`：`providers.deepseek` 预设仍是 DeepSeek 官方 `https://api.deepseek.com/v1`（旧线），`providers.doubao` 才是火山方舟 `https://ark.cn-beijing.volces.com/api/v3`，`providers.hunyuan` 是 TokenHub；预设与 key 文件表在 `prototype/providers_api.py` 的 `PRESETS` / `PRESET_KEY_FILES`。用户说把 DeepSeek 换线时，这几处逐一对齐，别只改 Hermes config 就交差。
- 只列差异和建议改法，不擅动生产配置：同一轮里另一路可能正在写 Nexus 状态文件。

## 给手机 App 加模型供应商（providers API）

用户说「把某家 API 配好，我手机上 App 就能用」（语音转写的「天书」＝ 天枢 Nexus App）＝ 往 Nexus 的供应商表里加一条 OpenAI 兼容 provider，手机 App 的模型选择器读的就是它。

- 落盘在 `/opt/data/nexus/prototype/.state/providers.json`，但运行中的服务把 store 缓存在内存，**直接改文件不生效**，必须走 HTTP API（写完即 `_persist()`）。
- 登录：`POST http://127.0.0.1:3095/api/login` body `{"password": <cat <本机凭据文件>>}` → `{"ok":true,"csrf":"<hex>"}` + cookie。写请求（POST/PATCH/DELETE）必须带 cookie 和 `x-nexus-csrf` 头，缺了返 403 `csrf_failed`；csrf 从登录响应取。用 Python `urllib` + `HTTPCookieProcessor` 或 curl `-c/-b` 一把跑完。
- 新建：`POST /api/providers`，body `{"id":"maxapi","name":"MaxAPI 中转","base_url":"https://maxapi.vip/v1","api_key":"sk-...","models":[...35 个...],"selected_model":"gpt-6.3-astra"}`。`id` 只能小写字母数字 `_` `-`、2–32 位，不能撞预设（`deepseek/hunyuan/doubao/openai/grok`）；不传会自动生成 `custom-<hex>`。`base_url` 写到 `/v1` 为止（服务自己拼 `/models`）。`models` 从上游 `/v1/models` 拷全列表。
- 验证：`POST /api/providers/<pid>/test` → `{"ok":true,"latency_ms":…,"models":[…]}`；`POST /api/providers/<pid>/sync-models` 刷新列表；`GET /api/providers` 核 `configured=true`、`test.ok=true`、模型数、`selected_model`。改已有 provider 用 `PATCH /api/providers/<pid>`（改 api_key/base_url 会清 test 缓存）。
- 手机 App 重开/刷新模型列表就能选，不用重启 Nexus 进程。配完回话写清：供应商名、模型数、默认选了什么、测试延迟，以及「刷新 App 就能选」。
- 密钥只从 `/opt/data/.<site>_key` 原样读到请求体里，不回显在工具输出或聊天里（Hermes 正文会把 `sk-` 长串打码，发用户走 txt 附件）。

## 标准流程

1. **先读文档再克隆**：docs/HERMES-BUILD<N>.md 只有几 KB，直接走 contents API 拿原文比等克隆快得多：`curl -sS -H "Authorization: Bearer $(cat <本机凭据文件>)" -H "Accept: application/vnd.github.raw" "https://api.github.com/repos/lacang/nexus/contents/docs/HERMES-BUILD<N>.md?ref=<冻结提交>" -o <文件>`（`Accept: ...raw` 直接给正文，不用 base64 解码）。先读完交付证据、STAGE 参数、三站/语音/健康要求，再动手。
2. **取冻结提交到独立检出**（别动生产仓库，目录用 nexus-git<N>）：
   ```
   cd /opt/data/cache/scratch && mkdir nexus-git && cd nexus-git && git init -q
   git remote add origin https://github.com/lacang/nexus.git
   git config credential.helper '!f() { echo username=x-access-token; echo password=$GH_TOKEN; }; f'
   git config --global url."https://github.com/".insteadOf "git@github.com:"
   GH_TOKEN=$(cat <本机凭据文件>) git -c http.version=HTTP/1.1 fetch --filter=blob:none --depth=2 origin <sha>
   GH_TOKEN=$(cat <本机凭据文件>) git -c http.version=HTTP/1.1 fetch --filter=blob:none --deepen=40 origin <sha>
   git sparse-checkout init --cone && git sparse-checkout set scripts prototype docs tests tools macos ios
   git checkout -q FETCH_HEAD && git rev-parse HEAD HEAD^
   git merge-base --is-ancestor <文档里的候选源码sha> HEAD && git diff --quiet <候选sha> HEAD -- ios prototype
   ```
   稀疏检出必须带 `ios`：`tests/test_voice_revised_reply.py`、`test_voice_route_isolation.py`、`test_mobile_directory_reconnect.py` 直接读 `ios/NexusCore/Sources/.../*.swift`，漏掉 ios 会报 FileNotFoundError（只影响本地单测，不影响 stage）。`ios` 目录按需拉 blob，几十秒。
   HEAD 必须等于点名提交、HEAD^ 等于脚本写死的父提交，候选源码提交必须在本地历史里可追溯且 ios/prototype 逐字节未改（stage 脚本用 `git merge-base --is-ancestor` 和 `git diff --quiet <候选> HEAD -- ios prototype` 校验）。depth=2 浅克隆常缺祖先对象，`--deepen=10` 不够就 `--deepen=40`（几秒，只要树对象），再验；直接报 `Unexpected source ancestor` 就是这个。
2. **备份**（切换前）：/opt/data/nexus-backup/pre-build<N>-<date>/ 下放代码 tar（不含 .git 和 .state）、.state 全量拷贝、ssh 拉一份宿主 nginx conf、nexus-runtime.env / tts.env / mobile-sites.env / source.json / version.json 各存 .bak。服务在线时打 .state 的 tar 会因文件被写而返回 exit 1（`file changed as we read it`），不是失败：加 `--warning=no-file-changed 2>/dev/null` 并忽略返回码，改看 tar 能否列出条目。代码 tar 别把 releases/ 打进去（几十 MB，IPA 已在发布目录有备份）。
3. **stage 预检**：`bash scripts/nexus_build<N>.sh stage` 会跑几十组单测 + 用 gh 下 CI 产物 + 验包，产出 STAGED 目录（release-receipt.json + 验过的 IPA）。放后台跑并 notify，别前台等。CI 产物约 10MB，容器到 GitHub 可能只有 10–20KB/s，下载要十几分钟；这段时间可以并行做步骤 4–6 的配置、切代码和 probe（probe 不依赖 STAGE），最后再 publish。STAGE 路径从日志 `STAGED (not published):` 行取，别猜。stage 一律后台起：`functions.terminal background=True notify=True`，日志重定向到 /opt/data/cache/scratch/build<N>-stage.log，起完立刻回主人一句「已接、在跑 stage」，别让他干等（主会话还没结束时可用 `curl -sS -X POST http://127.0.0.1:8652/send -H "X-Mirror-Token: $(cat <本机凭据文件>)" -H 'Content-Type: application/json' --data-binary '{"text":"…"}'` 直接推到微信）。
4. **运行时配置**：写 /opt/data/nexus/prototype/.state/nexus-runtime.env（600），键必须在 nexus_runtime.KEYS 白名单内；旧 tts.env/mobile-sites.env 的值搬进来，路径类变量（NEXUS_STATE_DIR/RELEASES_DIR/PASS_FILE）放启动环境。跑 `nexus_runtime.py --state <state> --check` 看 configured_sources。三站地址用手机可达的 HTTPS 首页：Hermes 填 `/hermes/` 不是 `/hermes/login`；云端 DSH 填 `/dsh/`；Mac DSH 从 Mac 上 `tailscale funnel status` 找已开的公网 HTTPS 入口（Funnel 指向本地 3444，302 到 /mobile-access/login 即正确）。语音只填本账号已验证可用的 ID：`NEXUS_TTS_ALLOWED_SPEAKERS` 至少含实测合成过的默认音色；没有已开通 Seeduplex 授权就保持 `NEXUS_DUPLEX_ENABLED` 关闭、`NEXUS_DUPLEX_ALLOWED_VOICES` 留空，不拿 TTS key 冒充。
5. **切代码**：冻结检出 prototype/ 与 scripts/ 覆盖进生产（保留 .state，删掉检出里已不存在的旧文件如过时的 compat shim）；容器没有 rsync，用 Python shutil 按名单同步并 `diff -rq --exclude=.state --exclude=__pycache__` 确认逐字节一致。新 build 的 run.sh 已走 nexus_runtime.py --exec；kill $(cat .state/nexus.pid)，等看守用新 run.sh 拉起，确认新 pid 的 /proc/<pid>/environ 里有 NEXUS_RUNTIME_LOADER_PROTOCOL 和新的 runtime 配置键。
6. **probe**：`export NEXUS_PYTHON NEXUS_PASS_FILE NEXUS_RELEASES_DIR NEXUS_PUBLIC_BASE=https://<服务器IP>:8082/nexus; bash scripts/nexus_build<N>.sh probe`（脚本自己带 --expected-commit 和 --require-* 开关），必须全绿，不为变绿删检查。发布前 version 检查允许旧版号，发布后 verify 才要求新版本。
7. **publish + verify**：`... publish <STAGE>` 然后 `... verify`（verify 会带 --expected-version/--expected-build 并跑 check_source 线上 SHA 校验，要 errors=0 warnings=0）。发布后再 kill 一次 nexus pid 让看守拉起，然后重跑 verify，证明新版本重启持久（发布事务号在 .state/release_transactions/<id>/，回执写它）。
8. **补真实验证**：登录态逐个 GET 关键读接口；未登录同一批关键接口要 401，附件路径穿越 404。精确路径、返回结构与无付费调用的快聊回执/语音纯聊实测脚本见 references/live-acceptance-probes.md（mobile-sites.json 在根路径不在 /api/nexus/ 下；dot 走 /api/dot/*；通知策略是 /api/nexus/notification-policy；DSH history-page 必须用真实 session id，假 id 会回 502）。语音要真合成一次拿到 audio/mpeg 才算过。通知策略核对 6 字段 + compare_and_swap：expected_policy 必须是完整策略对象（与当前不同的合法策略），不是哈希字符串；GET 响应带 error/compare_and_swap 多键直接 PUT 会被 validate 判 400，要只取 6 个字段再拼 expected_policy；不匹配应 409、非法类型 400（不落盘）。分类授权看 categories/member_count 与 tool_policy=read_only_fixed_arguments、configured_connectors=0，不扩大授权。
8b. **跑相关单测**：venv 没装 pytest，用 `/opt/hermes/.venv/bin/python -m unittest tests/test_x.py`（在冻结检出 prototype/ 下、先 unset NEXUS_STATE_DIR）。每个文件输出 `OK` 与条数，按文件记进回执，别写「全部通过」不列条数。
9. **写回执**到 /opt/data/workspace/09_Projects/Nexus-<version> 部署回执.md 并 git 提交。
10. **答复固定五项**：手机填的地址、能否直接装（版本/构建/IPA sha/字节/最低 iOS）、是否要重登（重启后 app-sessions 清空，密码没改）、还缺哪些功能、生产版本 + 校验结果 + 回滚位置；真机项（签名/麦克风/语音打断/原站登录）单列。

## 并行工作合流（另一路 agent 改过生产 server.py 时）

生产目录可能带着另一条线的成果（如 Portfolio/Paperclip 观测模块：prototype/portfolio_*.py + server.py 里两处注册 hunk）。先 `diff -rq /opt/data/nexus/prototype <上一版冻结检出>/prototype --exclude=.state --exclude=__pycache__` 列出 only-in-production 文件与差异 hunk，再决定合流，别拿冻结版 server.py 直接覆盖。

1. 先问/查对方的合流分支（lacang/nexus 上的 `codex/<模块>-build<N>-compat-...`）。`git fetch origin <branch>:refs/remotes/origin/compat`，确认它的父提交就是本 build 冻结提交，diff 只有：server.py 的 INTEGRATED_MODULES 多几个模块 + include 对方 router + 对方模块与探针文件。
2. 用 `git archive origin/compat prototype scripts | tar -x -C /tmp/c<N>` 导出，和当前生产逐文件比对（对方三件模块应与生产逐字节一致），再整目录覆盖生产 prototype/ 与 scripts/，`diff -rq` 为空后 kill nexus.pid 让看守拉起。备份目录里另存一份对方文件。
3. 合流后 server.py 哈希必然不等于冻结版：原脚本 `verify` 的 `running_revision` 会且只会这一项 false，其余 24 项应全过。这是预期，不是故障；原版发布校验（stage/publish、source.json/version.json/IPA 摘要、check_source --online --verify-sha errors=0 warnings=0）照常保留并全跑。
4. 组合后端用独立源码探针验收：`git worktree add ../nexus-git<N>c origin/compat` 检出 compat 提交，从该检出跑 `python scripts/nexus_backend_probe.py --base https://<服务器IP>:8082/nexus/ --repo <compat检出> --expected-commit <compat sha> --require-runtime-loader --require-integrated --check-schedules --check-duplex --require-tts --require-shared [--expected-version X --expected-build Y]`，发布前、发布后、重启后各一次必须全绿。对方自带的 `prototype/portfolio_probe.py` 用真实登录 cookie + `hashes(compat sha)` 跑（匿名 401、快照 no-store、SSE 两帧、吊销），`verify_portfolio.py` 离线集成应 PASS。
5. 回执里把「原版发布校验」与「组合后端源码探针」分开写，注明 server.py 与冻结版的差异 hunk 和对方模块来源。

## 新 build 常带的增量项（逐项核对，别漏报）

- **快聊停止回执**：确认数据库安全自动迁移了两个回执字段（chat.db 的 provider_requests 加 state/dispatched，PRAGMA table_info 可查），临时会话删除与精确请求停止不竞争；未知请求不重发；网关终态不能冒充供应商停止计费。看 `turn-receipts.sqlite3` 的 status/stop_ack。真接口实测不花钱：用真实 provider id 建临时会话 → GET `/api/chat/sessions/{sid}/turn-status?request_id=<随机uuid>` 应 unknown/terminal=false → POST `/api/chat/sessions/{sid}/stop` 同 uuid 应 not_dispatched/terminal=true/provider_billing_confirmed=false → 非法 id 400 → 删除临时会话 200；voice_chat_only 带 shared_scope/system/max_tokens>480/非布尔都应 400。不触发真实模型调用（真实通话需机主授权），细节见 references/live-acceptance-probes.md。
- **语音纯聊（voice_chat_only）**：必须在共享数据解析或上游发出前就拒绝共享数据、附件、自定义系统提示和越界输出；纯聊直连本轮已授权模型，SSE 回原文字会话；明确授权的后台任务有独立请求 ID，语音挂断不取消后台任务。普通 ASR→文本→TTS 与独立 PCM 语音分开验，不要混写。
- **三站登记**：通过已有 Nexus 认证在手机可达 HTTPS 基址读 mobile-sites.json，核对进程里真实生效的三个 URL 是原站首页（不是 API、带 token 路径或占位值）；保留 Hermes 原站会话，Nexus 登录 ≠ 原站登录；Mac 离线只阻塞该站。逐站实测要带浏览器 Accept 头，否则 Mac 的 dsh-mobile 会回 401 JSON 被误判为坏：`curl -sk -H "Accept: text/html,application/xhtml+xml" https://xuanbo-mbp.tail914eaa.ts.net/` 应 302 到 `/mobile-access/login`，登录页 200 HTML；不带 Accept 拿到 `{"error":"authentication_failed"}` 是原站正常鉴权，不是故障。Mac 上 tailscale 不在 PATH，用 `/Applications/Tailscale.app/Contents/MacOS/Tailscale funnel status`；移动访问监听与上游看 `~/.dsh/mobile-access/setup.json`（listenPort/upstreamOrigin）。三站登录各自独立：云端 DSH 用统一口令登录桥（`<本机凭据文件>`），Hermes 是 admin + 同一口令，Mac DSH 现也走统一口令（Mac 上的 unified-login 桥，经 nginx `/mac/` 转发，不再是设备配对）；详细端点、Cookie、设备库和 Hermes 登录实测口径见 references/dsh-web-login-bridge.md。
- **健康只在本机**：服务器侧没有健康上传服务、Key 或配置，不要为它建接口；IPA 需 `com.apple.developer.healthkit` entitlement，SideStore 重签必须用能保留该 entitlement 的证书，否则就写「不可用」。不索取/上传真实健康数据，没样本不造数值，不作诊断。
- **不碰新收费资源**：不新增 Key、不试音计费、不回落新模型；没有已开通授权就保持 duplex 关闭。原路由、音色目录、权限、历史、通知策略保持不变。

## 新版接线（文件绑定语音 + 接线探针 + 工程映射）

- **语音密钥文件绑定**：nexus-runtime.env 只写 `NEXUS_DOUBAO_SPEECH_KEY_FILE=<本机凭据文件>`（不复制 key，不改权限）；loader 的 `bind_verified_speech` 用它覆盖 NEXUS_TTS_KEY/NEXUS_DUPLEX_KEY、写死 `NEXUS_TTS_RESOURCE=doubao-seed-tts-3.0`、三款授权音色白名单、默认音色（旧 speaker 不在名单里时回落知性女声）、`NEXUS_DUPLEX_ENABLED=1`。`nexus_runtime.py --state .state --check` 的 configured_sources 里 `NEXUS_TTS_KEY: owner_only_speech_file` 即绑定成功。文件不是 owner-only 时语音整条 fail closed（文字保留），别放宽权限；旧 tts.env 的 NEXUS_TTS_KEY/SPEAKER 可留着，会被覆盖。
- **三款试听**：`python scripts/doubao-voice-audition.py --key-file <本机凭据文件> --output-dir /opt/data/nexus-voice-auditions --confirm-three-samples`。候选自带脚本的 payload 带 `language_code` 会被接口拒（见 `chinese-tts-voice-selection`），本地去掉该字段与 voice_settings 才出 mp3；产物 + receipt.json 在 `/opt/data/nexus-voice-auditions/<run>/`，用 `hermes send --to weixin:<id> "说明\nMEDIA:<abs>.mp3"` 发给机主选。
- **共享连接器 + 自动共享协议 v3**：授权文件 `prototype/.state/shared_capability_grants.json`（0600）放 `github_repos`、`mcp_tools`（stdio：server/tool/read_only/transport/command/argv/arguments/env_keys）、`trusted_skills`（name 为 `分类/技能名` + SKILL.md sha256）、`auto_context_ids`；只放精确只读条目。GitHub 连接器还要求 `nexus-runtime.env` 里有 `GITHUB_TOKEN`（值复用 `<本机凭据文件>`，600）。`auto_context_ids` 必须从 `GET api/nexus/shared-capabilities` 原样拷完整 64 位 hex，别用打印时截断过的副本。`bm_man` 可授权，`bm_list`（必填 project）与 `bm_search` 在最小 env 下契约不匹配，别放进去。体检 `GH_TOKEN=… python prototype/connector_readiness.py --state-dir <state>` 与跨模型实测口径见 `references/live-acceptance-probes.md`「共享连接器与自动共享协议 v3」节；接口回 `automatic_scope_version:3` 只算前置条件，要有两个不同模型真调同一只读工具、`shared-connectors` 的 `model_success_count` 增长才算接通。
- **接线探针** `scripts/nexus_build44_wiring_probe.py --base https://<服务器IP>:8082/nexus/ --password-file <本机凭据文件>`：查 remote_config / 共享库 / knowledge_directory / project_inventory / premium_voices / global_search / tasks / diagnostics。`remaining_live_gates: ok=false` 是预期（真机/设备项），其余要全绿。
  - `knowledge_directory` 503：设 `NEXUS_BASIC_MEMORY_ROOT` 为真实 Basic Memory 项目目录——从 `<本机凭据文件>-memory/config.json` 的 `projects` 取（`vault` = `/opt/data/workspace` 有内容；`main` 的 `/opt/data/basic-memory` 是空目录，别用它冒充接通）。只读，别设 `NEXUS_BASIC_MEMORY_WRITE=1`。
  - `project_inventory` mapped=0：`python scripts/nexus_import_github_inventory.py --state-dir <state>` 先 dry-run（应见 35 仓/12 映射/6 新项目/8 待确认），核对后 `NEXUS_GITHUB_TOKEN_FILE=<本机凭据文件> ... --apply`；再把 `NEXUS_GITHUB_PROJECT_MAP` / `NEXUS_GITHUB_REPO_INVENTORY` / `NEXUS_GITHUB_TOKEN_FILE` 写进 nexus-runtime.env（前两个指向 `.state/github-project-map.json`、`.state/github-repo-inventory.json`，均 600）。改完 env 要重启 Nexus 进程才加载。
- **生产工作树脏且 HEAD 落后候选时的部署顺序**：
  1. 备份：`tar czf prototype-code.tar.gz --exclude=.state --exclude=__pycache__ prototype`、scripts+releases tar、`git diff > uncommitted.patch`、`.state` 的 env/json 副本。
  2. python shutil 把候选 `prototype/` 与 `scripts/` 同步进生产（排除 `.state`/`__pycache__`，删掉候选里没有的旧文件）——容器没 rsync。
  3. `git clean -fd prototype && git checkout -f <候选 sha>`：probe 的 `checkout_revision` 要求 git HEAD == expected-commit 且工作树干净；不先 clean 会被同步进来的未跟踪新文件挡住 checkout。只 clean prototype，别动 `results/` 等其它未跟踪目录。
  4. **checkout 会把 `releases/version.json`、`source.json` 退回候选仓库里的旧版本**（候选分支常不带当前发布元数据）——有本 build 的新 IPA 时必须重跑 coordinate_release + publish_ipa；本次没出新包（CI 还在排队）就直接从备份把 `releases/source.json`、`version.json` 拷回（发布源保持当前 build），probe 的 `checkout_revision` 只查 prototype 模块干净。有包时的顺序：`bash scripts/nexus_coordinate_release.sh <repo> <state> <branch> <sha> lacang/nexus-ci <ci_sha> <run_id> <artifact_id> <artifact_name> <zip_sha> <ipa_sha> <ver> <build> com.tianshu.nexus`（14 个位置参数照抄 build 脚本 stage 分支字面值，直跑可绕开 NEXUS_STATE_DIR 污染单测）→ `NEXUS_PUBLIC_BASE=https://<服务器IP>:8082/nexus bash scripts/publish_ipa.sh <stage>/Nexus-<ver>-<build>.ipa <ver> '<notes>' --build <build>` → `bash scripts/nexus_build44.sh probe` 全绿（带 --expected-version/build）。
- **git 授权走 env，不写 .git/config**：`TOK=$(cat <本机凭据文件>); GH_TOKEN="$TOK" GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0="url.https://x-access-token:$TOK@github.com/.insteadOf" GIT_CONFIG_VALUE_0="https://github.com/" <git/脚本>`。两个都要：`credential.helper` 只读 `GH_TOKEN`，没设时报 `Invalid username or token`；只有 insteadOf 也会被空 helper 顶掉。`gh` 命令同样 `GH_TOKEN=$(cat <本机凭据文件>)` 即可用（仓库 origin 是 SSH、容器无 key）。容器没 unzip，CI artifact zip 用 python zipfile 解。

## Build48 起 `--require-ready-defaults` 三项（技能/搜索/图像）

`nexus_backend_probe.py --require-ready-defaults` 多查 7 项默认就绪，最常见卡这三项，先修配置再重跑：

- **default_skills**：`skills-catalog/v2` 里 `global_enabled=true` 的技能数要 >0。`shared_capability_grants.json` 的 `trusted_skills` name 是相对 skills 目录的路径（如 `hermes-ops/nexus-flow`），sha256 是该 SKILL.md 现行摘要；技能文件一改摘要就失配变 `not_approved`，按当前摘要更新即可（同技能同范围，先 cp 备份 600 文件），不需要重启。
- **default_web_search**：`NEXUS_SEARCH_URL` 必须指向一个返回 `{"results":[{url,title,snippet}]}` 的 GET 适配器（https，或仅 127.0.0.1/localhost 的 http，URL 不能带 query/fragment）。容器里 ddgs 直连超时，Hermes 靠 keyless 兜底：`POST https://api.keenable.ai/v1/search/public`，头 `X-Keenable-Title: hermes-agent`，body `{"query":...,"max_results":N}`，约 1 秒、无 key 无额度。落地写法：`/opt/data/scripts/nexus_search_adapter.py` 听 127.0.0.1:3097，`GET /search?q=&limit=`，guard 里像 3096 桥一样看护，`NEXUS_SEARCH_URL=http://127.0.0.1:3097/search` 写进 nexus-runtime.env（该键在白名单）。模型侧工具名显示「联网搜索」，答案会带来源链接。
- **default_image_service**：`NEXUS_MANAGED_IMAGE_*` 不在 `nexus_runtime.KEYS` 白名单，写进 nexus-runtime.env 会整份被拒，要进进程环境：把 5 个键写进 `.state/managed-image.env`（600），guard 开头 `set -a; . 该文件; set +a`，重启 guard（`pkill -f '[n]exus_guard\.sh'`，新 guard 用 background 起）再 kill nexus.pid。键：`NEXUS_MANAGED_IMAGE_GENERATIONS=https://maxapi.vip/v1/images/generations`、`MODEL=gpt-image-2`（maxapi 现有 gpt-image-2*）、`KEY_FILE=<本机凭据文件>`（read_key 要求 600、owner、≤8192 纯打印字符，原文件可直接用不必复制）、`LEDGER=<state>/managed_image_ledger.db`（父目录不能 group/world 可写）、`ROUTE_REVISION=1`。不填 EDITS 则 `can_edit=false`（改图 409 明确拒），别拿没实测的 edits 端点上。探针只查 configured+model，付费生成未验要写明。

其它：staged 图片上传 `origin_ok` 要求 `Origin` 与 Host 完全一致，nginx 反代改了 Host，所以 HTTP 探针别带 Origin 头（缺 Origin 直接放行），写了 Origin 回 403「无效来源」；写请求要带 `x-nexus-csrf`。`/api/chat/sessions` 创建返回 `{"session":{...}}`，sid 在 `session.id`，取错会 POST messages 404。`api/diagnostics/events` 回 403 `elevation_required` 是提权门（不是故障）。deepseek(`deepseek-flash`)/hunyuan(`glm-5.3`) 2026-12-29 实测上游 402 `payment_required`，验工具调用改走 maxapi(`gpt-6.3-astra`) 与 doubao(`deepseek-v4-1-flash-economy-261214`)；真图片转发用豆包经济线临时会话 + 暂存 PNG，模型能答出颜色。build48 起 `nexus_guard.sh` 里 TTS/图像/搜索三路都是 guard 载环境+看护，改 guard 后要重启 guard 进程才能生效。

## 坑（绑步骤）

- **重启后看 healthz，别只看 run.sh 的退出话**：桥接导入 Hermes 注册表后首次启动可能超过 run.sh 的 30×0.3s 等待窗口，输出 `nexus failed to start` 但进程随后会起来；先 `curl /healthz`、看 `.state/nexus.log` 的 `Application startup complete` 再判断，别急着回滚。
- **改 `.state/hermes-bridge.json` 会让此前所有 tested 回执作废**（策略 digest 变了）：先把策略定稿，再发起只读取证调用，最后读 `/api/nexus/hermes-capability` 汇报；宿主代理部署与取证细节见 `references/hermes-runtime-bridge.md`。
- **github.com DNS 被污染 vs 慢网**：`git fetch` 报 `GnuTLS recv error`/`handshake failed`，但 `curl https://api.github.com` 正常、`getent hosts github.com` 给出 57.155.x 这类非 GitHub IP 时，不是限速也不是 token 问题；用本地 CONNECT 代理把 github.com 映射到 140.82.121.4:443 再 `git -c http.proxy=http://127.0.0.1:8443`。`-c http.version=HTTP/1.1` 治不了 DNS 污染。
- **探针脚本走 Hermes venv 时 stdout 会被日志污染**：导入 `tools.schemas`/`tools.mcp` 会往 stdout/stderr 打 banner 和警告，JSON 解析会失败；脚本里先 `real_stdout=sys.stdout` 再 `sys.stdout=sys.stderr`，最终 JSON 只写回 real_stdout。
- **模块在 import 时读 NEXUS_STATE_DIR/HERMES_HOME**：单测要在 import 之前设好 env（指向 temp 目录），否则 STATE 指向生产 `.state`；测提权门禁时用 `sys.modules["device_ops_api"]` 注入 `_elevation_guard` 桩，别真去解锁。
- **步骤 1 GitHub 到容器约 16KB/s，整包 clone/fetch 会 early EOF**：走 `--filter=blob:none --depth=2` + 稀疏检出，只要几十到几百 KB 的树对象；还要整包就走 codeload tarball 后台下。逐文件下载时 raw.githubusercontent.com 的路径必须用 commit SHA，用 blob SHA 会返回 14 字节的 `404: Not Found` 占位文件，别把它当内容。
- **步骤 3 包装脚本导出 NEXUS_STATE_DIR 会污染单测**（device_ops_api.STATE_DIR 读 env，旧 build 的 test_paths_relative_to_module 断言等于模块目录）。别改源码，也别指望包装脚本：直接跑 `bash scripts/nexus_coordinate_release.sh /opt/data/nexus /opt/data/nexus/prototype/.state <branch> <sha> lacang/nexus-ci <public_sha> <run_id> <artifact_id> <artifact_name> <zip_sha> <ipa_sha> <version> <build> com.tianshu.nexus`（14 个参数照抄 build 脚本 stage 分支里的字面值），它用 --state 参数、不读 env；先 `unset NEXUS_STATE_DIR` 并 `export NEXUS_RELEASE_STAGE_DIR=/opt/data/nexus-release-candidates`、`export GH_TOKEN=$(cat <本机凭据文件>)`。新 build 可能已删掉那个测试，但直跑 coordinate 永远安全。
- **步骤 5 生产仓库 remote 是 SSH，容器没 key**：靠上面的 insteadOf + credential.helper 让脚本里的 `git fetch origin` 走 https；别把 token 写进 remote URL 或 .git/config。
- **probe 的 running_revision 拿运行进程回报的 loaded_sha256 对比冻结检出里 RECEIPT_MODULES（server.py/turn_registry.py/session_store.py/persona_contract.py/image_quote_api.py/inflight_get.py）的文件哈希**：生产 prototype 必须与冻结检出逐字节一致，这 6 个文件一个都不能改。必须做的兼容修正放在它们之外——新增模块 + 改 run.sh 走新入口（如 nexus_entry.py 先 import server 再 apply 补丁，run.sh 写 `uvicorn nexus_entry:app`），nexus_runtime.py、run.sh 不在哈希清单里。例外：生产已带另一路 agent 的 server.py 合流时不要拆它，按「并行工作合流」节走 compat 分支 + 独立源码探针。
- **nexus-runtime.env 是白名单，多一个键整份失效**：legacy tts.env 只允许 NEXUS_TTS_KEY/APP_ID/ACCESS/SPEAKER 四项，带 NEXUS_TTS_RESOURCE 就整份被跳过（静默）→ 把 KEY/SPEAKER 搬进 nexus-runtime.env；token 形状的未知键会被忽略，其它未知键直接报错。
- **豆包语音 3.0 与 1.0 不通用**：现网 key 对 seed-tts-1.0 返回 403，3.0 走 voice.cn-beijing.volces.com/api/v3/text-to-speech/{speaker}/streaming + X-Api-Key（音色 multi_female_tuanzi_v3_uranus_bigtts）返回 200。先 grep 新 build 的 prototype/server.py 是否已原生支持 `_TTS_V3_RESOURCES`/seed-tts-3.0：原生支持就直接用 server:app、删掉旧 compat shim（nexus_entry.py/tts3_compat.py）；只有资源被写死 1.0 时才在 RECEIPT_MODULES 外做 compat 层，并用真合成验证。全双工走独立 Seeduplex 资源，不能复用 TTS key；没有授权/额度就不开。
- **浅克隆 fetch 别的分支会重写 .git/shallow 边界，把之前 --deepen 拿到的祖先对象丢掉**，之后 `git merge-base --is-ancestor <候选> HEAD` 突然变 false、脚本报 `Unexpected source ancestor`；再 `fetch --filter=blob:none --deepen=60 origin <冻结sha>` 就恢复。另外 fetch 失败/别的分支会覆盖 FETCH_HEAD，stage 前别在冻结检出里夹带别的 fetch 或 `git checkout FETCH_HEAD -- <file>`。
- **重启方式**：不要碰 443/其他业务/网关，只 kill nexus pid 让看守拉起；切换前确认没有在途任务（task_journal 最近时间戳）。
- **云端 DSH `/dsh/` 只有一次性 token 换 Cookie、没有登录页**：Nexus App WebView 不能带 query，手机打开就是 401 英文提示。补 `/opt/data/scripts/dsh_login_bridge.py`（3096，nexus_guard 看护）+ nginx `/dsh/` 的 `proxy_intercept_errors on; error_page 401 = @dsh_login;` + `/dsh-login/` 反代，校验统一口令后向 dsh web 官方 token 入口换 Cookie；详见 references/dsh-web-login-bridge.md。改完 nginx 要重跑 probe。
- **查手机语音/聊天对话日志**：会话消息用 `GET /api/agents/hermes/sessions/{sid}/messages?limit=1000`（默认 100 只返回最旧一批，看不到刚发生的）；`/api/nexus/tools` 与 `turn-receipts.sqlite3`（status/stop_ack）看取消与终态；`nexus.log` 无时间戳，从最后一次 `Uvicorn running` 行往后切段再筛 4xx/5xx。普通通话被 `POST /stop` 立刻取消时，Hermes 会写英文占位 `Your request was not processed...`。
- **报告里未接通要写具体缺项**：知识库状态（basic-memory status 端点）、联网搜索（NEXUS_SEARCH_URL 适配器）、Hermes 插件盘点（NEXUS_HERMES_PLUGIN_STATUS_URL）、共享连接器（shared_capability_grants.json 0 个）、openai/grok 未配 key。别把「接口返回 200」写成「功能可用」，配置存在 ≠ 合成/调用通过。
- **三站入口类交付：probe 全绿不等于手机能用，必须按手机口径在浏览器实测（2026-12-27 连续两次）。** ① 云端 DSH 接口全 403/404：`dsh web` 的 /api 只接受配置里登记过的 Host，nginx 转发的 `<服务器IP>:8082` 不在信任名单 → 启动命令加 `--trusted-host <服务器IP>:8082 --trusted-host <服务器IP>`；② 修好后页面「重新连接中」：nginx 把 Host 里的端口丢了，dsh 的 Origin 校验拦成 403。两次 probe 25 项都全绿，都是主人发截图才发现。规则：交付前在浏览器用与手机一致的 Host、Origin、登录态把三个站各走到可用页面（输口令 → 进工作区/工作台，不是只看到登录页），并核对响应头 no-store；交付话术一次写全每个标签填什么（云端/Mac 只填口令，Hermes 要用户名 admin + 同一口令），别等他问两遍。登录桥 5 分钟 12 次按来源 IP 限流（nginx 后全是 172.17.0.1），自己 curl 试登录会吃机主额度：他报「尝试太频繁」就重启桥进程清零，别让他等。
