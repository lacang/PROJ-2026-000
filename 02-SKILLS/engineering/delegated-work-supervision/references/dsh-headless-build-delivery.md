# dsh headless 一次性大批交付：派单配方与验收清单

## 何时用

要把一整块工程活（调研+实测、整项目「终极版」开发、批量审计）交给 DSH，要求一次交齐、不要分段。用户明说「交给 dsh 去写」「不要分段交付」「不要心疼算力」「要快、标准不降」时走这套。

## 起跑

1. 任务卡写成仓库里的文件：`<repo>/docs/plan/NN_<主题>_任务卡.md`，先 commit（卡进版本历史，后面能对照裁）。
2. 启动器脚本落到 `/opt/data/scripts/dsh_<topic>_run.sh`（写进文件比命令行引号安全）：

```bash
#!/bin/bash
set -u
export DSH_TELEMETRY_DISABLED=1
export DSH_HOME=<本机凭据文件>
export http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890
export HUNYUAN_API_KEY="$(cat <本机凭据文件>)"
cd /opt/data   # cwd 决定它能读写哪里；要它写仓库就 cd 到仓库父目录，并在卡里写绝对路径
<本机凭据文件>/bin/dsh headless "$(cat /opt/data/work/<repo>/docs/plan/NN_<主题>_任务卡.md)"
```

3. 用 `terminal(background=true, notify_on_complete=true)` 起跑，**不要外面再套 nohup/&**（会被杀），输出重定向 `/opt/data/cache/scratch/dsh_<topic>.out/err`。stdout 只有最后一段总结，思考过程在 stderr。
4. 起跑后 `wc -c stderr` 确证它在动（几 KB 起），然后立刻一句话回执。长活几小时属正常。

## 任务卡模板（一次性终极版）

必须有：

- **读原文**：列出必读文档绝对路径（立项书、裁定、上一轮复评、架构、验收方案、计划）。
- **定位一句**：自建核心 / 外围复用现成（写明用哪些组件，写清不拿谁当底座）。
- **态度四句**：不要分段交付、不要 MVP 半成品、不要原型页；不限算力轮次时长，写完自测通过再停；真实数据 + 真实模型，不许模拟数据/静态演示冒充；每条验收标准对应实跑证据 + 截图。
- **交付物清单**：数据模型、采集器（每个源写清路径、规模、只读/增量/幂等）、生成与编纂、PWA 页面清单、守护/调度（容器无 systemd 就用前台 `daemon --foreground` 自证 + 提供 unit 文件）、导出恢复、pytest、CLI 验收脚本、证据文档路径、Hermes 检索接口。
- **逐条验收**：把立项书验收标准原文一条条列出，写「12 条一条不许少、指标不许降」。
- **硬边界**：源库 `sqlite file:...?mode=ro` + `PRAGMA query_only`；不改生产配置不重启服务；密钥只从环境变量读；个人原文/照片/密钥/口令不进 Git（证据脱敏）；盘小（写清剩多少 GB）禁止复制原件，只存引用与派生缩略图；构建缓存放 `/tmp` 用完清。
- **完工口径**：本机真跑起来（给端口与启动命令）、验收全有实跑证据、测试全绿、代码在 repo 内、最后一段话说清启动方式/端口/验收结果/剩余未验证项。

## 收回后的验收（自己跑，不信总结）

1. `git log --oneline -3`、`git status -s`、`git show --stat HEAD`：看它是否自己 commit、有没有越出范围；检查作者是不是它（它可能以 Codex/其他 name 提交）。
2. 个人数据入库检查：`git ls-files | grep -E '\.db$|\.sqlite$|\.zip$'` 必须为空；看 `.gitignore` 是否排除了 `data/`、`*.db`、`*.png` 并只例外放行 `docs/plan/evidence/*.png`。
3. 数据真伪：直连它的 db 看表计数（source_record/event/assertion/asset/publication 等），`PRAGMA integrity_check`；抽一条真实生成的日记得看是不是模型写的（有 model、版本号、来源引用），不是模板拼的。
4. 起服务：`python3 -m app.cli serve ...`（后台起，`curl -s /api/v1/selftest`），解析 JSON 数 12 条 pass/fail；再打一条两字中文 `search?q=决定` 和一条 `/api/v1/hermes/query`（后者常因没带 LLM key 回 `NoLLMConfigured`，属于预期，回执里说明）。
5. 测试：容器 python 常无 pytest → `pip install -q --target /tmp/la-pylibs pytest`，`PYTHONPATH=/tmp/la-pylibs:$PYTHONPATH python3 -m pytest app/tests -q`；集成测试按 README 带环境变量重跑（如 `LA_RUN_INTEGRATION=1`，可能跑 1–2 分钟）。
6. 截图：vision_analyze 看至少一张 mobile 宽度截图，确认导航、卡片、脱敏提示正常，没破版没空白。
7. 章后清理：`/tmp` 里它留下的工具链（Go、node_modules、repo clone）可能有 1 GB+，`chmod -R u+w` 再删（Go mod cache 是只读文件）；`lsof +L1` 查有没有删了还占着的句柄。
8. 回执：做什么、证据数字、未验证项（它常如实标：跨月守护、原件不本机、语义向量检索未开）、一句实话（如日记偏台账体）。

## 坑

- **别在派单前再写一版方案给用户点头**。用户「点头即派」，他要的是时间。
- **不要在外面套 nohup/&**，也别用吞 stderr 的 bridge 脚本；直调二进制自己收 err 日志。
- **别把「它说已完成」当完成**；`selftest` 返回 `ok:true` 也要自己解析每一条 status 再报。
- **别把 `git status` 干净当没改**——它可能已经 commit 了；先看 `git log`。
- **别把它在 `/tmp` 装的依赖当长存**：那个 pytest/playwright 目录它完事会删，你复跑测试要自己装。
- 单据交叉：同样给 DSH 的交接包，行文里写「不用现成的开源」。用户可能反驳「为什么不用成熟东西」——答案不是站队，而是把研读过程和实测证据拿来，叫它真的跑一遍（见 delegated-work-supervision 正文「接手外部交接包」）。
