---
name: agent-runtime-observability
description: "agent 运行状态看板"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [observability, dashboard, metrics, sqlite, evidence]
    related_skills: [audit-report-evidence-discipline, hermes-runtime-diagnostics]
---

# 给 agent 自己做运行状态看板

给自己（Hermes）做「科技感、一目了然、实时任务可视化」这类看板时用。核心不是画得炫，是**先证明每个数字有信息量，再决定用什么图形**；否则做出来的是一块天天全绿的装饰屏。

## When to Use（何时用）

- 用户要一个「能看清 agent 现在在干什么」的看板、状态屏、实时任务可视化
- 要把定时任务执行、对话花费、机器负载汇总成一屏给非技术读者看
- 已有设计稿或原型，需要判定「这个指标到底值不值得上墙」

先分清用户要的是哪一种，数据源完全不同：**「机器在不在值班」**（cron 执行、失败、耗时，看 `executions.db`）还是**「你现在在哪一步」**（当前轮次、调了什么工具、还有几条在排队，看 `state.db` 的 leases / admissions / messages）。用户说「我想看到你实时在处理的任务」时指的是后者；拿定时任务图去交差会被当成答非所问。两个都要时做成一页两块，别混在一个「实时」标题下。

## 铁律

1. **字段先于图形，图形先于代码。** 顺序固定：先问「打开这一屏要知道什么」（异常 / 花了多少 / 在跑什么 / 下次几点 / 机器够不够）→ 出字段表（字段名 · 口径 · 数据源 · 现在能不能算）→ 用户认字段 → 才画图。跳过字段表直接出设计稿，返工两次起步。
2. **每个指标先证可分辨，再谈好不好看。** 判据：正常与异常时取值必须明显不同。执行次数每天 300+ 恒绿 → 不是指标；0.4% 失败率塞进满环 → 看不出差异；中位耗时 0.2 秒的任务做「正在运行」面板 → 采样永远 0。三个条件（正常波动区间 / 异常时表现 / 数据回溯深度）任一不满足，就换指标或换图形，不加免责声明充数。
3. **口径写在页面上，不写在心里。** 估算值不能写「已扣费」；只算定时任务的成本要标「不含聊天」；美元折人民币的汇率是假设，要标；用的哪个时区的日界要固定成一个（建议北京时间）。
4. **多本账不合成黑箱。** 对话账、定时任务账、执行账各自口径不同，展示时标明来源，不要相加成一个「今天总花费」。
5. **运行时 0 模型调用。** 采集与渲染全部走脚本（python 读 sqlite / jsonl），页面只读一份静态 json，按 meta refresh 或定时 fetch 刷新。看板本身不许烧 token。
6. **文案人话。** 页面上不出现 token、PID、cron、SSE、executions 这类词。写「今天跑了 352 次」「正在跑 0 件」「要你看 1 件」「今天花了 ¥2.6」。看不懂的数字一个都别上。消耗量按用户的单位习惯用 t 表述：「本场 8.6 Mt」「今天 25.9 Mt」，不写裸数字也不写「万 token」。
7. **绝不编数字。** 任何「连续运行 N 天」「比昨天少 40%」「命中率 96%」都必须当场算出来并说得清算法；数据里没有的量，删掉这一项，不要用「大概/约」补。设计稿里的假数字会被当成事实去施工。
8. **采样脚本跑完要打印实测值**，不是打印「已生成」。没有实测输出的采集脚本等于没写。

## 步骤

### 1 摸数据源与回溯深度

先量「这本账能回溯多久」，再决定能画什么。环形裁剪的库只留 N 行就等于只留 N 天：`executions.db` 满 1000 行时只有约 38 小时，任何周趋势都不成立。表结构、体积、增长率、精确 SQL 见 `references/hermes-data-sources.md`。

```bash
ls -lh /opt/data/state.db /opt/data/cron/executions.db /opt/data/cron/usage_audit.jsonl
python3 -c "import sqlite3;c=sqlite3.connect('/opt/data/cron/executions.db');print(c.execute('select count(*),min(started_at),max(started_at) from executions').fetchone())"
```

### 2 出字段表让用户认

每组字段给四列：字段（人话名）· 口径（怎么算、算到哪天、哪个时区）· 来源（哪张表哪个字段）· 现在能不能算（现成 / 要写脚本 / 没有数据）。**「没有数据」的项如实写出来，比用估值填满强。**

按用途分五到七组，异常组排第一：它是用户唯一会主动打开看板的原因。产出组用「今天跑过几个任务（distinct job_id）」替代「执行次数」；成本组永久标注估算与范围；机器组现成；最后加一条「数据是几秒前的」。

### 3 写采集脚本

`scripts/collect_status.py` 是可直接用的起点：只读打开各库、七组字段、输出一份 `status.json` + 追加一行日汇总。改 `OUT` 路径和字段后先手动跑一次，看它打印的实测值对不对。

- sqlite 用 `sqlite3.connect('file:/path?mode=ro', uri=True)` 打开活库，避免和 gateway 抢锁。
- 每节独立 try/except，一节失败不能拖垮整份快照。
- 时区统一到北京时间：`datetime.fromisoformat(s).replace(tzinfo=None)` 处理 `+08:00`，epoch 用 `datetime.fromtimestamp(x, tz=+08)`。

### 4 按可分辨性选图形

| 数据形态 | 用这个 | 别用这个 | 为什么 |
|---|---|---|---|
| 每 10 分钟一次、0.2 秒跑完的常驻任务 | **分钟心跳格**（每任务一行、60 格、亮=这分钟跑过） | 甘特条 | 0.2 秒在小时轴上是一根看不见的线 |
| 几分钟到几十分钟的长任务 | 横向条形（长度=耗时）或甘特 | 数字列表 | 一长一短在同一张图上就能看出量级差 |
| 按小时的执行量 | 24 根柱 | 折线 | 柱能读出「哪几小时是空的」 |
| 每场对话的资源量 | 每场一根柱 + 顶部汇总 | 饼图 | 场次间比高度，比比面积准 |
| 单点健康状态 | 状态灯 + 一句人话 | 满环进度条 | 满环在 99.6% 与 100% 之间没有分辨率 |

心跳格还能顺手抓「静默失效」：算每个任务的中位间隔，出现超过 2 倍中位间隔的空档就打一个标（漏跑）。这是纯进程/端口监控抓不到的一类故障。

### 5 渲染与验证

原型用单文件 HTML + 内联 SVG 自己拼（不引图表库，离线可开、体积几 KB）：一个 `gen.py` 读真库 → 写 HTML → 截图看排版。

```python
# 每个页面单独存一份图：capture_screenshot() 每次覆盖同一路径
p = capture_screenshot().strip().splitlines()[-1]
shutil.copy(p, f"/tmp/mockup/{name}.png")
```

用 `cdp("Emulation.setDeviceMetricsOverride", width=390, height=900, deviceScaleFactor=2, mobile=True)` 以手机视口截图；交付前自己看一眼：格子有没有溢出、长标签有没有被截、空状态有没有字。

### 6 实时这一轮（用户说「我想看到你实时在处理的任务」时）

定时任务图回答的是「机器在不在值班」，用户真正想看的往往是「你现在在哪一步」。这一屏只读 `state.db` 的四张表，不需要 cron 数据：

- `session_turn_leases`：有行且 `expires_at > now` = 这一轮正在跑；`acquired_at` 就是这一轮开始的时间。
- `session_admissions`：每条进来的消息一行，`status='started'` 就是**还在排队没处理**——用户最反感排队，这项必须上墙，且要单独一句「有 N 条你的消息还在排队」。
- `messages`：`timestamp`（epoch）+ `tool_name`，拼秒级动作流「12:58:21 跑完命令行 / 12:58:36 跑完写文件」，每行带「29 秒前」。
- `async_delegations`：`state` 不在 `completed`/`failed`/`cancelled` 就是在跑的子代理。

**每一行必须写出「用了什么工具、跑了哪条命令或哪个文件、花了多久、返回几行」，不许出现「我接着处理」「跑完 命令行」这种说了等于没说的行。** 用户第一次看到按 `tool_name` 拼出来的流会直接问「能不能再详细点」，那时返工比一开始就写细更贵。做法：

1. 读 `messages` 时把 `tool_calls`（JSON）和 `tool_call_id` 一起选出来，取 `function.name` + `function.arguments`。
2. 用 `summarize(name, args)` 把参数说成人话：`terminal` 取命令里第一个 `.py/.sh` 文件名（`python3 - <<` 的 heredoc 写成「跑一段 python 脚本」）；`write_file`/`patch`/`read_file` 取 basename（写文件附带 `len(content)//1024 KB`）；`vision_analyze` 取图片名；`web_search` 取查询词；`browser_exec`/`execute_code` 取代码首行 `# 注释`。
3. 按 `call_id` 把「叫工具」与「tool 结果」配对，**合并成一行**：`命令 · 跑脚本 gen_live.py → 回来 1 行 · 0.1 秒`。两行分开写会刷屏，合成一行信息多一倍、行数少一半。
4. 用户的原话也要进流（裁到 60 字）；以 `Gateway message origin` 开头的是平台注入的元数据，跳过。

状态句按「最后一条消息是谁」推断，别只写「正在处理/空闲」：最后一条是 tool → 「我在看刚跑完的结果，接着往下做」；是带 `tool_calls` 的 assistant → 「我正在跑工具」；是 user → 「你的消息到了，我开始处理」；否则 「我在写回复给你」；没有 lease → 「空闲，等你说话」。用户要能看出我是在跑东西、在想、还是在写回复。

工具名先名词化再用：`terminal→命令`、`execute_code→算数`、`browser_exec→浏览器`、`read_file→文件`。用动宾（「跑命令」）会拼成「跑完 跑命令」。

实时要证明，不要声明：静态 HTML + `<meta http-equiv="refresh" content="2">`，另起一个 `--watch` 循环每 2 秒重生成同一份 html。验收办法是隔 6 秒读两次页面上的时间串，两次不同才算真刷新：

```python
js("document.querySelector('.hd span').textContent")   # 12:59:05 → 12:59:11 = 真的在走
```

循环进程用 `terminal(background=true)` 起；带 `nohup`/`&` 的命令会被拒。现成生成器见 `scripts/live_turn.py`。

### 7 部署与刷新

页面自己刷新：`<meta http-equiv="refresh" content="2">`，配一个长期运行的生成器每 2 秒重写同一份 HTML。不做 WebSocket，不做前端 fetch 拼装——生成器一挂，页面就是一份静态快照，不会白屏。

长期跑要靠 systemd，不要 `nohup` 循环（容器重启即丢）：

```ini
[Service]
Type=simple
Environment=LIVE_DB=file:/opt/hermes-agent/data/state.db?mode=ro
Environment=LIVE_OUT=/srv/www/live/index.html
ExecStart=/usr/bin/python3 /opt/hermes-agent/data/deploy/live/gen_live.py --watch
Restart=always
RestartSec=3
StandardOutput=null        # 每 2 秒打一行日志，不关会把 journal 写满
```

生成器必须用环境变量取库路径与输出路径（`LIVE_DB` / `LIVE_OUT`），同一份脚本才能在容器（`/opt/data/state.db`）和宿主机（bind mount 后的 `/opt/hermes-agent/data/state.db`）两处跑。容器内开发、宿主机上跑，是这台机器的默认形态。

**自己新建的库（记账库、缓存库）同样要自适应路径，写死 `/opt/data` 在宿主机上会直接挂。** 宿主上没有 `/opt/data` 这个目录时，`sqlite3.connect` 建库失败，而失败表现出来不是服务挂掉，而是账单块那一格写“账单取数失败”、其余部分全部正常——很容易被当成聚合逻辑错。用 `os.environ.get("BILL_DB") or ("/opt/data/x.db" if os.path.isdir("/opt/data") else "/opt/hermes-agent/data/x.db")` 这类分支，把库落在程序真能写的位置。

部署验收三条，缺一条不算上线：

1. `ls -l --time-style=+%H:%M:%S` 连看两次，mtime 在走；
2. 页面里的「现在 HH:MM:SS」与 `date +%H:%M:%S` 相差 ≤ 3 秒；
3. 带口令 `curl -u <user>:<pass>` 取 200 且正文含关键字段；不带的必须 401。

nginx 侧用 `location = /live { return 301 /live/; }` + `location /live/ { alias /srv/www/live/; index index.html; add_header Cache-Control "no-store"; }`，鉴权挂**独立**的 htpasswd 文件，不动既有站点的账号；`Cache-Control: no-store` 不能省，否则手机浏览器缓存住旧快照。

### 8 回答「今天花了多少钱、花在哪」

用户问这个是在查账，不是在要一个总量。四层，顺序固定：

1. **先一个数**：「本地估算 ¥X（$ × 7.2 的假设汇率，与后台真实账单可能差几毛）」。
2. **按会话拆**，金额最大的排第一并标占比；同一场再按 `task` 拆四行——正常对话（空值）、`compression`、`background_review`、`approval`。用户真正想知道的是「哪件活把钱烧掉了」，不是模型名。
3. **说清 token 结构**：今天 N Mt 里 `cache_read_tokens` 占百分之九十几，真正付钱的是「每轮把整段上下文重发一遍」；命中率一掉，同样多的 Mt 单价能翻几倍。
4. **一条可执行结论**：一件事开一个短会话、干完就关；长会话反复压缩就是成本红灯。

取数用只读打开的 `state.db`，`last_seen >= 今天 0 点`：

```sql
select session_id, task, api_call_count, input_tokens, output_tokens,
       cache_read_tokens, estimated_cost_usd
from session_model_usage where last_seen >= ? order by estimated_cost_usd desc
```

`sum(estimated_cost_usd) * 7.2` 就是本地估算，这一步零模型调用。要再归因到「干了什么」，另查 `messages`：按 `session_id` 数 `role='assistant'` 条数当请求数、按 `tool_name` 统计次数与返回字符量——字符量就是会被反复重发的上下文来源。

### 9 回答「之前交代的治理/整改现在怎么样了」

这类问句要的是现状，不是报告复述。一份整改报告写「已生效」只证明第一层，三层都要实查，每层给一句人话：

1. **改动在不在**：读当前配置值/文件 mtime，不看报告里的 diff 表。
2. **在不在跑**：当场跑一遍取数（`python3 /opt/data/scripts/latency_ledger.py --days 1` 看 P50/P95 与 api_calls），拿同口径的改前数对照；报告里「重启后仅 3 轮」的基线不算证据，必须用当前 1 天窗口。数字没变好就直说没变好，并指出主因（延迟高常是单轮工具调用多，不是那几项配置）。
3. **有没有接进主链路**：`grep -rn '<新脚本名>' /opt/data/config.yaml /opt/data/scripts` —— 派生库/检索脚本自己存在、没人引用，就是「建好没接上」，要单独点名；同时报它的体积、入库条数、有没有增量更新。

**承诺的监督任务查 `/opt/data/cron/jobs.json` 里 `enabled` 的名字列表**，别信报告或总纲里「已建」。指令点名的 cron 名在启用列表里搜不到，就是没建，作为缺口写进答复。

**缺的部分直接列成可接的三件**（例：接进检索、补监督任务、复测一轮），不要铺过程。一项一行，说「做了/没做/建好没接上」。

## 坑

- **`session_model_usage` 是累计计数器，不能按 `last_seen` 分日**：一行 = 会话×模型×用途的累计值，一场从早开到凌晨的会话会让整单（实测 ¥13.2）算到“今天”，把 5.3 元报成 18.5 元。要日均就每 60 秒取快照做差、差量归观察到的当天（落到独立可写库，如 `live_billing.db` 的 `snap`/`daily` 两张表）；首次运行把已有累计按会话起始日补成历史账并标“跨天场次整单算在开始那天”。
- **花费 ∝ 未命中输入 + 输出，不 ∝ Mt**：实测同日单价能从 ¥0.04/Mt 跳到 ¥0.23/Mt，因为缓存命中率从 99% 掉到 91%；压缩上下文只 4.5 Mt 却花 ¥10——它要把整段上下文按原价重读。报“今天花多了”先看 cache 比例和 output/input 结构，别拿总量当依据。
- **`messages.token_count` 是空的**：整表两万多行全 NULL，不能按消息算钱、也算不出单轮成本；唯一能用的账是 `session_model_usage`（累计）与自建日差库。
- **日差账可能低估一个量级**：同一天日差库给出 ¥1.76，而把「今天有活动的会话」的 `session_model_usage` 累计相加是 ¥14.0，后者才与用户自己的感知对得上（累计口径把跨天场次的整单算在开始那天，偏大但量级对）。回答钱的问题两本都算，报能对上的那本并写明口径，别只信一本。
- **压缩一次约 ¥0.1**：长会话压了二十几次就是一两块，而且它不产出内容。查账时把压缩次数单列，用户才知道为什么要拆会话。

- **账单块别跟着 2 秒刷新一起扫全表**：总账/今日/七日/分模型这类聚合放进独立函数做 60 秒缓存（模块级 `_BILL = (取数时间, 数据)`），否则每 2 秒一次全表 sum。
- **「七日消耗」经常不是七天**：`session_model_usage` 的起点随库重建，实测只有 3.4 天时七日＝总计。页面必须写出「账本自 MM-DD HH:MM 起，实际 N 天」，否则两个相同数字会被当成重复渲染或算错。
- **模型名带机构前缀会顶满一行**：`Qwen/Qwen2.5-72B-Instruct-128K` 按最后一个 `/` 切开只留模型名，再按 26 字符截断。

- **手机页“不好看”多是字号与密度问题，不是配色**：全部指标挤在 8.5–10px 的 4 列小格里，就算配色高级也像监控器。改成「一个主角 + 其余降级」：主数字 44–46px、卡片圆角 16–22px、正文 12.5–13px、区块间距 24px；单列最大宽 460px 居中。
- **每个指标只给一种图形**：模型花费用一根横条加百分比就够，不要再叠饼图/图例/平均值。

- **环形裁剪**：`executions.db` 只留 1000 行；「上周趋势」「连续 N 天」都算不出来。要趋势就自己建按天汇总的表，从今天开始攒。
- **三套时区混用**：`executions.started_at` 是 `+08:00`，`usage_audit.jsonl` 的 `ts` 是 UTC `Z`，`sessions.started_at` 是 epoch。字符串切片比较日期会错一整天的量（同一天按 UTC 23 条、按北京 33 条）。
- **naive/aware 比较直接抛 TypeError**：`fromisoformat` 带出 tzinfo 的结果和 `datetime.now()` 比会崩，拿到就 `.replace(tzinfo=None)`。
- **`actual_cost_usd` 全是 0**：只有 `estimated_cost_usd`，价格来源是官方文档快照。页面写「估算」，不写「已扣费」。
- **`usage_audit` 的 token 字段口径可疑**：单条 `total_tokens` 出现百万级、条数又极少，直接拿来算钱会错；要算钱优先用 `sessions.estimated_cost_usd`。
- **`completed` ≠ 送达**：`delivery_outcome=failed` 是「跑完了没送出去」，最该报警的一类，别漏。
- **噪音告警会毁掉看板**：拿「文档漂移检查」这类自查任务的失败去当「要你看的事」，天天红就是狼来了。告警要分级，内部卫生单列或排除。
- **`state.db` 月增约 1 G**（全文索引是大头）：加一条巡检，超阈值再清理老会话，别等盘满。
- **`session_turn_leases.holder` 不是数字**：格式是 `pid=…:pidns=…:turn=<session_id>:<session_id>:<hash>:platform=weixin`，按 `turn=` 切出来是整串。要「第几轮」就数 `messages` 里 `role='user'` 的行数，或者说「这一轮从 13:01 开始，已 1 分 24 秒」。
- **`session_model_usage` 没有 `started_at`**：时间列是 `first_seen` / `last_seen`（epoch）。按 `started_at` 过滤会静默返回 0 行，得出「今天没花钱」的假结论。
- **两本账能差 27%**：同一场对话，`sessions.input+cache` 是 13.93 Mt，把 `session_model_usage` 逐条相加是 17.34 Mt（缓存按请求重复计）。定一个口径（推荐逐请求累加，能对上 `api_call_count`），全站统一并标注，不要两份混用。
- **别拿「正在跑 0 件」当实时**：cron 任务中位 0.2 秒，10 秒采样几乎永远读到 0。实时感只能来自对话轮次（leases / admissions / messages），不是 cron。
- **`pkill -f <脚本名>` 会杀掉自己**：`terminal` 每次把整条命令包进一个 bash，命令行里就含那个脚本名，`pkill -f` 连这个 shell 一起匹配上，返回 `exit -15 SIGTERM`，看起来像命令本身崩了。用 `pkill -f 'gen_live[2].py'` 也救不了——同一条命令行里还有 `python3 gen_live2.py` 的字面串。改成按已知 PID `kill <pid>`（`terminal(background=true)` 会回 PID），或者把杀掉动作和重启动作分成两次调用。
- **排队数字会自己变**：`session_admissions` 里你自己这一轮也是一个 `started` 行，页面显示「1 条排队」时要确认是用户的新消息还是当前轮，否则会误报。
- **`state.db` 两份拷贝的列名会不一致**：`session_turn_leases` 的时间/会话列是 `conversation_id`，写 `select session_id from session_turn_leases` 在容器里可能侥幸跑过、到宿主机副本直接 `no such column`。凡是猜列名的查询都写成 `select conversation_id as sid` 并包一层 try/except 回退到 `sessions`；上 systemd 之前先在**宿主机**手动跑一次生成器，容器里跑通不等于目标机跑通。
- **`reload` 后立刻 curl 可能还是旧结果**：改完 nginx 头一两秒内 GET 仍返回上一次的 401（HEAD 也可能是 200），别据此判断鉴权没生效——隔一两秒重测一次，稳定 401/200 才是结论。

## 支持文件

- `references/hermes-data-sources.md`：各库表结构、字段含义、实测体积与增长率、可直接抄的 SQL。
- `scripts/collect_status.py`：七组字段的只读采集脚本，输出 `status.json` + 日汇总行。
- `scripts/live_turn.py`：实时「我正在处理哪一轮」页生成器（leases / admissions / messages / delegations 四表，解析 `tool_calls` 出逐步事件流，`--watch` 每 2 秒重生成），零模型调用。
