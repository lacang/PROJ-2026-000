# 用量与成本：数据源、边界、以及从总额追到单次执行

回答“今天用了多少 token”“花了多少钱”“这个模型够不够用”时，先确认你手上是哪一个源。**各源的主体、时间窗、聚合层级都不一样，混着算就会得出假结论。**

## 四个源

| 源 | 在哪 | 主体 | 时间窗 | 分项 |
|---|---|---|---|---|
| **provider 账单** | 服务商控制台 | 单 provider | 平台记账的时段（未必等于你的自然日） | 只有请求数 + token 总量 + 金额 |
| **`state.db` 会话** | `$HERMES_HOME/state.db` 的 `sessions` | **整个会话**（跨 provider 也只有一个总数） | 会话生命周期 | 入/出/缓存读/缓存写/推理 token、估算成本 |
| **`cron/usage_audit.jsonl`** | `$HERMES_HOME/cron/` | **单次定时任务执行** | 每行一个时间戳，需自己切窗 | `prompt_tokens / completion_tokens / duration_ms / model / job_id / fire_id / deliver_target / error` |
| **日志** | `logs/errors.log` 等 | 单次请求 | 日志轮转窗口内 | 有 `tokens=~N`、`msgs=N`，但样本极少 |

## 硬规则：不能做的事

- **不要拿会话汇总减 provider 账单。** 一个会话中途换过 provider，会话里的 token 就混了两家；账单只有其中一家的一段时间。两者相减得到的差值不是“漏记”，是**两个不同东西的差**——这是个假结论，写进报告会误导后续所有成本判断。
- **不要假设账单窗口等于自然日。** 换 provider、充值、开新账号都可能让账单从中途开始。先问清（或从首个请求时间反推）窗口，再算“每小时/每天”。
- **不要把 `estimated_cost_usd` 当发票。** 它是按公开单价本地估算的，实测会偏低（曾出现约 20% 的偏差）。汇报时写明“本地估算，以控制台账单为准”。
- **不要凭日志样本推断全天用量。** 日志会轮转，能查到的常常只有几条（甚至全是测试残留）。样本不足就说样本不足。
- **不要把 `usage_audit.jsonl` 的合计说成“全部消耗”。** 它只记 agent 定时任务；主会话请求、纯脚本任务都不在内。与账单总量必然存在差口，**差口要明说，不要抹平**（典型：表内 39 次 / 2.0 亿 token，账单 6,929 次 / 7.0 亿）。

## 能做的：三条可靠的换算

```python
per_request   = bill_tokens / bill_requests        # 每次请求平均 token（≈ 上下文体积的量级）
blended_price = bill_cny / bill_tokens * 1e6       # 每百万 token 混合单价
cache_share   = cache_read_tokens / bill_tokens    # 缓存占比（用 state.db 的分项，账单不给分项时）
```

三者的用途：

- `per_request` 是判断“这个模型/套餐够不够”的硬指标。**它与 provider 无关**，可以直接拿去和各家的 TPM 档位比较。
- `blended_price` 低到不合常理（例如 ¥0.04/百万）通常意味着**绝大多数是缓存命中**；这解释“为什么总量吓人但钱很少”。
- `cache_share` 高（实测可达 80%）说明成本的大头是**每轮重读上下文**，不是新内容。
- **总额要换算成“每天 / 每月”再报价。** 用户给的账单窗口常常不是一天。两天 ¥62 要说“一天 31、一个月 940”，不能顺着用户的语气说“没花多少钱”——那是替他把数量级说小了。

## 从总额追到单次执行（用户问“钱到底花在哪”时必走）

聚合数字（总额、次数、平均值）**不能回答“花在哪”**。必须落到“某一次执行 + 它产出的文件”。三步，缺一步就停在中途：

```python
# 1. 找最大的一次（不是最多的那类）
rows = [json.loads(l) for l in open(f"{H}/cron/usage_audit.jsonl") if l.strip()]
top = sorted(rows, key=lambda r: r.get("prompt_tokens") or 0, reverse=True)[:5]
# 2. job_id 反查任务名与它当时的 prompt
jobs = json.load(open(f"{H}/cron/jobs.json"))["jobs"]   # 顶层是 {'jobs': [...], 'updated_at': ...}
by_id = {j["id"]: j for j in jobs if isinstance(j, dict)}
# 3. 读那次执行真正产出的正文
#    $HERMES_HOME/cron/output/<job_id>/<时间>.md
```

第 3 步才是答案。**没有读 output 文件就汇报，等于只知道“它烧了 2,169 万 token”，不知道“它把某个抓取超时从 10 秒放宽到 22 秒，而那个东西用户早就说不看”。** 后者才是用户要的判断；前者只是数字。

判据与坑：

- **`jobs.json` 顶层是 `{'jobs': [...], 'updated_at': ...}`，元素才是 dict。** 直接 `for j in d` 会拿到 `'jobs'` 字符串（`AttributeError`），`d[0]` 会 `KeyError`。统一 `d.get('jobs')`。
- **分辨“烧钱的任务”看 `no_agent` / `script`，不看执行次数。** `no_agent=True` + 有 `script` 的是纯脚本，prompt 里常明写“零模型调用”，48 小时跑几百次也几乎不花钱；真正烧钱的是 `no_agent=False` 且 `script=None` 的——模型自己找活干，单次可达千万 token、一小时以上。**拿 `executions.db` 的执行次数排行当成本排行是错的，必须改用这两个字段筛。**
- **夜里无人定方向的 agent 会挑“技术上修得动、但没人要”的活**，因为它最容易交出漂亮报告。所以成本归因的终点不是数字，而是一个判断：这次产出对用户有没有用。没用就直说没用，并停掉该任务。
- `cron/executions.db` 回答的是“跑过没跑过”，不是“花了多少”；两者要配合用（表结构见 `state-db-notes.md`）。

## 会话内部再拆：钱花在哪种活上

`state.db` 的 `session_model_usage` 按 **会话 × 模型 × `task`** 聚合，`task` 区分 `compression`（压上下文）、`background_review`（后台复盘）、`approval`（审批）等用途。回答“这个会话为什么贵”时，先按 `task` 分组再看总额——后台复盘、压缩这类隐形成本平时看不见，往往占到可观比例，而它们与用户要的产出无关。

列名别凭记忆拄：`PRAGMA table_info(session_model_usage)` 先拿一遍（已知至少含 `task` 与 `model`），再写聚合。`sessions` 侧配套的字段是 `api_call_count`（算限流风险的量，比 `message_count` 准）、`cache_read_tokens`（缓存命中）、`compression_*`（压过几次）。

## 读 `state.db` 的两个坑

1. **时间列是 epoch 浮点，不是 ISO 字符串。** `started_at` / `last_activity_at` 存的是 `time.time()` 值；直接 `date(col)=date('now')` 会全部落进 `NULL` 分组，看着像“今天没有会话”。要按本地时区还原：

```python
import datetime
TZ = datetime.timezone(datetime.timedelta(hours=8))
datetime.datetime.fromtimestamp(row["last_activity_at"], TZ)
```

2. **主键列名是 `id`，不是 `session_id`。** 先 `PRAGMA table_info(sessions)` 拿列名再写 SQL，别照记忆抄。

## 换供应商值不值：先用账本反推单价，再按自己的 token 结构比价

用户问“换 X 家的模型能省钱吗”时，**不要拿厂商宣传的“单任务成本只有 Y 的 1/N”做决策**——那是自评集 + 更短输出，测的是任务，不是单价；拿它推自己的账单必然错。

三步，用自己账本里的真实数据：

1. **反推三档单价。** 取 `session_model_usage` 里 `estimated_cost_usd > 0` 的行，按 `cost = a*未命中输入 + b*缓存读 + c*输出`（单位元/百万 token）建超定方程，最小二乘解三个未知数。numpy 不保证在跑脚本的 venv 里，直接用纯 Python 高斯消元解 3×3 正规方程即可。解出来的 a/b/c 还能反过来核对官方报价对不对得上——对不上说明你的 token 归类口径和厂商不同，先对齐再比价。
2. **按真实 token 结构重算候选价**：把（未命中输入、缓存、输出）三段各自乘新单价再相加，别用混合单价乘总量。**缓存价各家常常一样低（如 0.02 元/M），而自己 90% 以上流量是缓存命中**——所以换家省下的只有未命中输入和输出这两段，省不到宣传的倍数，报价时要把这个结构讲出来。
3. **促销价必须带截止日**：算出“省 33%”“半价期省 66%”的同时写清哪一天恢复原价，否则下次账单对不上就成了你算错账。

判据提醒：

- **换家后缓存要重新预热**，头几天的单价会明显偏高。不能拿第一周的账单否掉方案，也不能拿促销期账单证明长期便宜。
- 只有“单价更低”不足以切主链路：工具调用（多轮 function calling）的稳定性在文档里查不到，只能压测。稳妥做法是**先接成第二 provider，把标题生成、上下文压缩、子代理、定时任务这类非主对话流量导过去跑一周**，看账单比例与工具调用成功率，再决定要不要动主对话。
- 接入前先确认对方文档里有没有针对本框架的接入页（base_url / model 名 / 是否 Chat Completions 兼容），有就照抄，不要自己拼协议。

## 成本结构怎么解读（给用户的说法）

- **一个会话从早跑到晚是成本放大器**：上下文单调增长，后面每一轮都在重读前面全部内容。同样的活儿，晚上干的单价远高于上午。**结论不是“少干活”，而是“大任务开新会话”**——交付完一件就换新的，比压缩上下文有效得多。
- 用量高不高，要和“干了什么”一起说：一次性搭建/排障日与日常问答日的请求量能差一个数量级。给出“每请求单价”比给总额更有解释力。
- 判断“模型够不够用”时，把稳定性证据摆出来（同期该 provider 的 429/失败行数），再与上一家的对照。**空口说“够用”没有价值。**
- **降本动作要能给出“停了什么、怎么回滚、还剩什么在跑”。** 只报“已停用”而不给这三样，用户没法验收。
