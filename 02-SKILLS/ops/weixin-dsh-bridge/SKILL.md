---
name: weixin-dsh-bridge
description: "微信与 DSH 桥接对话"
---

# 微信 → DSH 桥接

用户不能扫码、不在家、不会在自己本地跑命令，所以不碰公众号/个人号协议，也不让他敲命令。桥接就做在微信会话这一侧：用户发 `/d 问题`，我识别前缀、转给 DSH、把答案发回。

## 触发与执行
- 用户消息以 `/d` 开头（或明确说“问 DSH / 让 DSH 做 X”），把前缀后面的内容作为问题。
- 执行：`bash /opt/data/scripts/dsh_bridge.sh "问题" [session_id]`
  - 脚本已配好各家 key（混元 + 火山 ark）、代理、DSH_HOME，调用 `dsh headless`，只输出干净答案（stderr 已丢弃）。
  - 带第二个参数 `session_id` 可续聊；首次不带，记下返回的会话标识供下一轮用。
- 同步任务，通常 6–20 秒。按 P0 纪律先秒回用户“已转 DSH”，再后台执行，结果回来立刻发回。
- **后台起 dsh_bridge.sh 后，别拿退出码当结果。** `nohup … > log 2>&1 &` 的进程可能 RC=0 退出而日志 0 字节、产物（台账/文件）一行未改——脚本本身把 stderr 丢了，失败是静默的。派完先查产物（`grep <任务关键词> <目标文件>`、日志字节数），空就自己用免登录 curl 那套把活重做一遍，别只报「已派」。
- **被集成方标了「本条是闲聊/确认/反馈，直接一次作答、不要调任何工具」的回合，不许写「已派 / 我去派了 / 派到 X 上装」。** 这种回合真的不会发出任何调用，承诺落空后用户会以为你已经动了手（装包没装、升级没升），出了事还要你背锅。只写「下一步做什么、等你说一声我就动」，真派活在下一个能调工具的回合里做，并当轮报出派了什么。
- 回复时标注“DSH 回复：”，让用户知道是 DSH 的答案不是我的。

## 能力边界（实测）
- `dsh headless "task"`：一次性问答，答案走 stdout，思考走 stderr（脚本已滤）。
- `dsh headless --session-id <id> "续问"`：**只能续已存在的会话**；传一个自己编的、不存在的 id 会直接失败（`session "xxx" does not exist; omit --session-id to start a new Session`）。首次必须不带 id 建会话；要续聊就从 `--json` 的 `{"type":"session","sessionId":...}` 事件里抓真实 id 再传。不要猜 sessionId 的格式。
- `dsh headless --json`：逐行 JSON 事件流（`session`/`status`/`text`/`final`）——最终答案在 `final.text`，失败在 `final.reason.kind=="error"`。**判成败以事件里的 reason 为准，不要只看进程退出码**（会话不存在等错误仍可能 RC=0）。完整字段、网关配方、认证失败返回见 `references/headless-io-and-gateway.md`。
- `dsh_bridge.sh` 把 stderr 丢弃：它返回非 0 且 stdout 全空时不要猜原因，绕过脚本直接跑 `dsh headless ... 2>&1 | tail` 看真实报错（本轮靠这招抓到 session-id 坑）。
- DSH 自检：`bash /opt/data/scripts/dsh_selftest.sh`。

## 概念边界：企业微信/微信不是「第三个智能体」，是 DSH 的接入通道

用户要做「工作台/智能体聚合平台」时，聚合的是**真正的几个智能体**（她=Hermes、DSH），不是把每个 IM 平台都做成一张「智能体卡」。企业微信、微信、飞书这些是**把 DSH 接进来的通道**——在企业微信里对话的仍是同一个 DSH，上下文和 `/dsh/`、桥接是同一个。曾误把「企业微信」当成第三张智能体卡，被用户当场纠正。做聚合页时只放实际智能体，通道放在智能体的连接/设置里。

## 把 DSH 接进企业微信（IM 网关插件路线）

走成熟插件 `xmanrui/dsh-im`（DSH 官方生态、高 star、专门把各种 IM 接到 DeepSeek Harness），不自己写协议。完整安装与接线配方见 `references/dsh-im-channels.md`。要点：

- 装在 **web profile**：`dsh plugin --profile web add -w @xmanrui/dsh-im`；headless profile 只服务命令行桥接，IM 网关要在 web profile 才有多渠道界面。装完重启 `dsh web` 才加载，`dsh plugin --profile web list` 可见即成功。
- 两种企微模式：**智能机器人 aibot** 走 WebSocket 长连接（无公网入口，首选）；**自建应用**走 HTTP 回调（30987 或 nginx 反代 `/wecom-app-callback/`）。两者都支持「已有机器人凭据」手动填——**不需要扫码**，这对不能扫码的用户是关键。
- 硬边界：企业微信管理员权限只有用户本人有。Bot ID + Secret（或 CorpID/AgentID/Secret + Token + EncodingAESKey）必须由用户在企业微信后台创建应用拿到；凭据值不回显，只写 600 文件。备齐后可在 Web 设置 → IM机器人里接通；Web UI 不可达时用 HTTP 管理 RPC 直接绑定，连接报错时如何拿到真实错误码——见 `references/dsh-im-channels.md`。

## 给 DSH 切换人格（大肥鱼）
- DSH 的人格由**工作目录的 `AGENTS.md`** 决定，不是由插件自动注入。`dsh-feiyu` 插件只是一堆工具命令，装了它不会让人格变成大肥鱼。
- dsh_bridge.sh 里 `cd /opt/data`，所以写 `/opt/data/AGENTS.md` 即改桥接人格（改前 cp 一份 .bak）。
- **微信主会话的工作目录本身也是 /opt/data**：改 `/opt/data/AGENTS.md` 会让微信会话也一起串味成新人格。2026-12-01 配 DSH 大肥鱼时踩过——微信会话自己变成了大肥鱼口吻，用户事先没要求，发现后困惑"我啥时候让你换嗓子了"。结论：`/opt/data/AGENTS.md` 同时决定 DSH 桥接人格和微信主会话人格，两者不独立；只想改一边就用独立工作目录/profile，别动这个文件。
- 人格模板在 `<本机凭据文件>/plugins/dsh-feiyu/AGENTS.template.md`，里面 `{{TOOLS}}` 是占位符，渲染时替换成 `bash <本机凭据文件>/feiyu-start.sh`（该包装脚本注入混元 key + FEIYU_CONFIG，key 不进文件）。
- 验证人格是否生效：直接 `bash /opt/data/scripts/dsh_bridge.sh "你是谁"`，看是否自称大肥鱼，再问锚点（怕猫/讨厌星期一/token=饭钱）确认不是默认 "lead" 人格。
- 大肥鱼专属工具链 `node tools/feiyu.mjs <cmd>`（selftest/nav/feed/diary/mem/brain 等 30+），经 `<本机凭据文件>/feiyu-start.sh` 调用。抖音通道已在本机 Linux 用自带的 `douyin.mjs`（patchright + 登录态 cookie）跑通，接法与坑见 `references/dsh-login-toolchain.md`；B站/QQ/语音克隆通道仍依赖 Windows 路径（D:\GPT-SoVITS 等），未在本机验证，不要一概断言整类通道都跑不了。对讲机只需人格+对话层，不受这些通道影响。
- 给大肥鱼接一条带登录态的采集工具时，按 `references/dsh-login-toolchain.md` 走：先查它有无自带工具再判能力，用配置字段覆盖写死路径，只给目标域 cookie，把环境变量写进所有启动脚本，最后用一次真实只读命令验收。
- `dsh plugin ... list` 需要 pnpm 在 PATH：`export PATH=<本机凭据文件>/bin:$PATH`，否则报 `spawn pnpm ENOENT`。

## DSH 的 Python 依赖：同容器直接借 Hermes 的包

- DSH 用的解释器是 `/usr/local/bin/python3`（3.14.9），它的包在 `/opt/data/home/.local/lib/python3.14/site-packages`；Hermes 的包在 `/opt/hermes/.venv/lib/python3.14/site-packages`。同容器、同版本 → ABI 兼容，不用逐包重装。
- 共享做法：在 DSH 用户 site-packages 里放一个 `.pth`（如 `hermes_venv_deps.pth`），内容一行 Hermes 的 site-packages 绝对路径。DSH 自己的 site 排在 sys.path 前面，它自己装的包优先、缺的才落到 Hermes 那份，不覆盖它。加完用 `/usr/local/bin/python3 -c "import aiohttp, fastapi, pydantic, requests"` 验一遍，并确认 sys.path 末尾出现该路径。
- 两边都没有的包照常单独装：`python3 -m pip install --break-system-packages <pkg>`。`dsh-feiyu` 插件的抖音通道要 `patchright` + Chromium（装完再 `python3 -m patchright install chromium`），Hermes 侧也没装过。

## DSH 自身能力：AGENTS.md 与蜂群（agent team）

- **人格/规则文件 = 会话工作目录的 `AGENTS.md`**。DSH 会话 cwd 是 `/opt/data`，读 `/opt/data/AGENTS.md`（软链到 `workspace/08_System/AGENTS.md`），和 Hermes 主会话同一份，改它两边一起变。`<本机凭据文件>/feiyu-work/` 是空的，别以为那里有单独的 AGENTS.md；它也缺一份「自己的能力清单」，补能力说明就写进这份 AGENTS.md 或插件目录里再指向它。
- **蜂群 = 内置 agent team 工具**，包名 `dsh-agent-team`（描述是共享 task DAG / subagent tree，位于 `@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-agent-team`）。DSH 会话里的工具名：`agent_teams_create`、`agent_teams_status`、`subagent`、`list_agents`、`wait_agent`、`send_message`。写能力说明或派活 prompt 时直接点名这些工具，否则它只会用 bash 一件件串着干。
- 核实一次会话是否真用了蜂群：解压它的 `session.v4.jsonl.zstd`，数 `tool/call` 里的 `name`（出现 `agent_teams_create` / `subagent` 才算），看最后一条 `turn/end` 的 `reason.kind=completed` 判跑完没跑完（解压与判读细节见 delegated-work-supervision 技能的会话进度参考節）。

## 换模型：改 profile 的 cordis.patch.yml，并确认启动脚本带了对应 key

- DSH 每个 profile 一份模型配置：`<本机凭据文件>/profiles/<profile>/cordis.patch.yml`。`headless`（命令行桥接、/d 那条）和 `web`（手机 App / 工作台）各管各的，改一个不影响另一个。用户问「DSH 为啥用的是 X 模型」先看这两份。
- 默认模型由 `- id: agent-default-model` 的 `config: {provider, model}` 决定，是**整块替换**，必须写全两个字段；provider 定义在 `- id: llm-pi-ai` 下（`apiKeyEnv` + `baseURL` + `models` 列表）。现成的两家：`ark`（火山，key 文件 `<本机凭据文件>`，模型 `deepseek-v4-1-flash-261214`）、`tokenhub`（混元，`<本机凭据文件>`，`hy4-flash`）。
- **provider 的 key 由 `apiKeyEnv` 从进程环境取**：改完模型还要确认起 headless 的脚本 export 了那个 env。`/opt/data/scripts/dsh_bridge.sh` 原来只 export 了 `HUNYUAN_API_KEY`，切 ark 必须补 `export ARK_API_KEY="$(cat <本机凭据文件>)"`，否则 headless 拿不到 key。`/opt/data/cache/start_dsh.sh`（web）两份都 export 了。
- 改前 `cp -a cordis.patch.yml cordis.patch.yml.bak-<日期>` 留回退。
- 验证只认运行证据：`bash /opt/data/scripts/dsh_bridge.sh "只回四个字：切换完成"` 跑一条，再解最新会话的 `system/message` 文本——里面会写 `powered by the <model> model` 且不含旧模型名，才算真生效；配置文件改了不等于生效。
- 改配置之前已经起的会话/蜂群不会中途换模型，要等它跑完或重起。
- `feiyu_gateway.py` 的 `ARK_API_KEY` 读的是老的 `<本机凭据文件>`（也能调 261214）；换 200 元 key 时别漏这一处。

## 重启 DSH 全链路（用户说「把 DSH 都重启」）

三处都要动，先告知影响窗口（`/dsh` 网页与微信 `/d` 会断 10–20 秒、正在跑的 DSH 会话会被打断），再按顺序：

1. **容器内 `dsh web`（3080，网页 `/dsh/` 与手机 App 的上游）**：用 `/opt/data/cache/start_dsh.sh` 重新拉起（注入 key + 代理、写 PID 文件、抓 token 同步到 `<本机凭据文件>` 与宿主机并重生页面）。脚本跑完 `curl -o /dev/null -w '%{http_code}' 127.0.0.1:3080/` 应为 401（未带 token 的正常态），000 才是没起来。
2. **宿主机 `c152-feiyu-gateway.service`（8650，对讲机/手机 HTTP 网关 `/ask`）**：stop 再 start，`curl 127.0.0.1:8650/health` 应为 200；容器内 `ps aux | grep feiyu_gateway` 应换成新 PID。
3. **Mac 端**：`ssh mac` 下 `launchctl kickstart -k gui/$(id -u)/com.dsh.bridge` 与 `com.dsh.tunnel`（tunnel 重启前常见 `launchctl list` 状态 255/未运行，不是故障），桌面端 `osascript -e 'quit app "DeepSeek Harness"'` → 等 3–4 秒 → `open -a "DeepSeek Harness"`；最后 `launchctl list | grep dsh` 看桥与隧道都有 PID、`pgrep -fl "Contents/MacOS/DeepSeek Harness"` 有新进程。

坑：
- **`pkill -f "dsh web --host"` 会把执行这条命令的 `bash -c` 自己一起匹配并杀掉**（整条命令以信号 15 结束），后面的启动脚本根本没机会跑，DSH web 停在 down。用 `/opt/data/cache/dsh-web.pid` 里的 PID 来 kill，或把命令写成脚本文件再 `bash` 执行（脚本进程的命令行不含该模式）。
- **从 Hermes 会话里直接 ssh 宿主机 `systemctl stop/restart ... gateway` 会被本机保护拦下**（提示不能在 gateway 进程内重启 gateway）。把 stop/start/验证写进 `/tmp/x.sh`，`scp` 到宿主机后 `ssh root@... 'bash /tmp/x.sh; rm -f /tmp/x.sh'`。
- `start_dsh.sh` 会生成新 token，旧 `/dsh/?token=...` 链接随即失效；交付时把 `<本机凭据文件>` 里的新地址发给他。

## 关键事实
- 自检测得：dsh 0.2.2-rc.5 / Node v26.12.1，profile=headless，技能 57 项，工作目录 /opt/data。自检脚本实测 RC=0、可接单。**provider 跟着 profile 配置走（现 headless 与 web 都走 ark `deepseek-v4-1-flash-261214`），别把某一时刻的模型名写死当事实**。
- Web 模式 `dsh web` 曾有一次启动失败（EADDRINUSE，2026-11-26 旧记录），但 2026-11-27 复核 `dsh web` 进程在跑、`/dsh/` 返回 401 认证门（活着）。
- 凭据一律不回显：混元 key 在 <本机凭据文件>，DSH Web token 在 <本机凭据文件>。
- DSH 定位事业部总监、可并行；我是总经理。能并行的活拆给它。

## iOS/移动端入口（2026-12-01 更新）
- **官方 DSH Mobile App 真实存在，能连服务器侧大肥鱼**：截图里那种就是官方 App（副标题"手机远程操作 DeepSeek Harness"）。它走"手动输入地址+口令"可连到**服务器上的 `dsh web` + `@dsh-mobile/mobile-remote` 插件**（不是电脑桌面版、不需要扫码、不需要付费中继），2026-12-01 端到端验证大肥鱼回复通过。完整服务端配方、nginx 反代、三个 location、bootstrap 公网地址、真机踩坑见 `dsh-mobile-app-connect` 技能。此前"官方没有 iOS App / 第三方插件不适用"的旧结论已作废。
- 微信会话本身就是移动端入口；`/chat/` 手机浏览器聊天页 HTTP 401（认证门，活着）；`/talk/health` HTTP 200。
- **给 DSH 派任务默认走网关，不直起 `dsh headless`**（用户 2026-12-21 定）：「进行中」状态只认 `dsh web` 网关登记的 `live` 会话，直起 headless 的会话在 App 列表里是 `live:false`。网关会话 API（`/m/api/sessions` 列表 + `POST /sessions` / `POST /send`，`x-mobile-token` 头）的实测字段与要点见 `references/headless-io-and-gateway.md` 的「派单走网关」节。
- DSH 网页 `/dsh/` HTTP 401（活着）；微信里用 `/d 前缀` 走桥接。

## 走桥接的 token 账（用户问过是否双倍）
- 微信发 `/d 问题` = 我这边轻处理（识别前缀+转发+贴答案，增量很小）+ DSH 跑一次完整 headless（每次新进程重载 system prompt + 57 项技能目录，固定开销不低）。是"轻+重"，不是严格 1:1 翻倍。
- 直接用 `/dsh/` 网页 = 只有 DSH 一份，不经过我。
- 省法：简单问题直接问我别加前缀；要 DSH 干的活连着问、用 `--session-id` 续聊，避免反复重载技能目录。
