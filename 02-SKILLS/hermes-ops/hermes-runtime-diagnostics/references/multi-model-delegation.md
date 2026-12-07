# 多模型 / 子代理模型路由的能力核验

用户问「能不能按岗位／按任务换模型」时，不要看配置模板里有没有那个键，也不要看 CLI 接不接受那个参数。三样东西各查一遍，缺一条就是断链。

## 三链路判定法

| 链路 | 怎么查 | 查到也不代表的事 |
|---|---|---|
| 写入 | 配置键 / DB 列 / CLI 参数是否存在 | 不代表运行时读它 |
| 传递 | 派发代码是否把值拼进子进程 argv 或消息体 | 不代表对端解析 |
| 消费 | `grep -rn '\.<字段名>' --include='*.py'` 是否命中「读它并据此设值」的代码 | 这一条才是证据 |

第四种最容易上当的是**展示态**：`hermes kanban show` 或 dashboard 把 `model = xxx` 打出来，那是 `if task.model_override:` 分支在打印，与执行无关。

## `delegate_task`：没有 per-call 模型

- 入参只有 `goal` / `context` / `output_schema` / `images`。没有 `model`、没有 `provider`。这不是文档没写，是 schema 里就不存在。
- 想换子代理模型只有两条：`config.yaml` 的 `delegation.model` + `delegation.provider`（全局生效），或换 profile。
- **全局 pin 是核弹级开关**：所有子代理一起切，包括那些在新模型上已经翻过车的活。只在委派入口整体降本时才用，不要为了「研究员换个便宜模型」去动它。
- 子代理的**身份证据**在返回体里：`"model": "..."`、`cost_usd`、`live_transcript`（`/opt/data/cache/delegation/live/<deleg_id>/task-N.log`）。要证明「真的换成了另一个模型」，认这个字段，不认卡上写的声明。

## `kanban` 卡级 `--model` / `--provider`：**已实测生效，且不走命令行**

`kanban create --model/--provider` 有 CLI 定义、有工具入参（`provider` 必须配 `model` 否则报错）、有 DB 列（`tasks.model_override` / `provider_override` / `reasoning_effort`）。

**结论：卡级覆盖真实生效，可跨 Provider。** 实测两张同内容卡分别落 `api.deepseek.com` 与 `tokenhub.tencentmaas.com`，模型名与卡面一致。

但为什么看源码和 `ps` 都像断链——这条路径**不经命令行**：

- `_worker_argv()` 确实不用 `task`，argv 里没有 `-m` / `--provider`；
- worker 的 `_submit()` 只上报 `{board, task_id, run_id, claim_lock}`；
- **真正的生效点是 gateway**：`gateway/session_kanban.py` 用只读 SQLite（`?mode=ro`）按 `task_id` 回库 `get_task()` 读出整行，再把 `model_override` / `provider_override` / `reasoning_effort` 写进 `params_policy`，随后 `build_policy(...)` → `create_local_session(trusted_policy=...)`。

两条硬教训（都栽过）：

1. **`ps` 里看不到模型参数 ≠ 没传。** 参数可以经数据库而非 argv 传递。判死之前先找「谁读了这个字段并据此设值」，找不到路径不等于没有路径。
2. **表注释与实现不一致时，注释是错的。** 建表处写「dispatcher passes `-m <model>`」是假的，照着改会改到无效位置。

反过来说：源码看起来通，也不算数。三链路法（写入 / 传递 / 消费）只见其形，最终判据是**实测后读 per-provider 用量**，见下节。

### 裁决它要跑的对照测试

两张内容完全相同的卡，一张不带 `--model`，一张带；建卡后立刻 `ps -ef | grep kanban_worker` 抓实际 argv，跑完读 per-task 日志。

- 通过（三选一，并写清命中哪条）：argv 出现目标模型名；日志出现模型名或 provider 名；返回体 model 字段是它。
- **不算通过**：只在 `kanban show` / dashboard 里看到模型名。

## 取 `actual_model`：只有 `session_model_usage` 可信，`sessions` 表会骗人

要回答「这个任务到底用了什么模型」，**去 `session_model_usage` 按 model+provider 逐行取，不要读 `sessions.model`**。

| 数据源 | 实际记录什么 | 能不能当证据 |
|---|---|---|
| `session_model_usage` | 按 `(model, billing_provider)` 分行聚合：调用数、输入/输出/cache token、成本、`cost_status` | **唯一可信** |
| `sessions.model` / `billing_provider` | **primary 标签**，failover 后不更新 | 否，只能当「本意用什么」 |
| `gateway_routing.entry_json` | 会话级 `/model` 钉住 | 只反映钉住意图 |
| 卡面 / CLI / 配置字段 | 请求值 | 否 |
| 模型自述 | 复述 system prompt，只反映「当下」那一段路由 | 否（但见下：它可能是对的） |

```python
# 先拿 session_id（kanban 的 owner_admitted 事件里带 local-xxx），再展开全部分支
for r in s.execute("select model,billing_provider,api_call_count,input_tokens,output_tokens,"
                   "estimated_cost_usd,cost_status,task from session_model_usage where session_id like ?", (sid+'%',)):
    print(r)
```

### 陷阱：failover 会静默换掉模型，把「独立性」偷偷抹平

调用被 Provider 拒（额度/计费/鉴权）时，Hermes 会按 `fallback_providers` 顺序自动切，**然后在 system prompt 里如实改写 `Model:` / `Provider:` 两行**（`agent/chat_completion_helpers.py` 的 `rewrite_prompt_model_identity`）。它的 docstring 明写 *not persisted: the stored row keeps the primary's labels*，——为的是切回 primary 时 prompt 字节不变、前缀缓存命中。

后果三连：

1. **system prompt 里的身份是真的**（当时的真实路由），模型自述「我是 X」并不是胡说；
2. **`sessions` 表里的身份是残的**（永远是 primary），拿它下结论会得出「全程都是 A」的错误结论；
3. 如果制度依赖「A 岗与 B 岗不同模型家族」，这个前提会在无人知情时失效——降级后的模型可能正好就是下游那个家族的。

**查有没有切过（唯一直接证据在日志）：**

```bash
grep -iE 'refused for|using fallback|fallback ' $HERMES_HOME/logs/agent.log | tail -20
```

典型行形如 `Profile default: <model> via <provider> refused for billing/credits — using fallback <model> via <provider>`。有这行就说明 `session_model_usage` 会出现两行以上。

**判据：`session_model_usage` 里出现 ≥2 个 provider 的任务，不得当作「单模型执行」，其模型独立性前提必须重新判定。** 若下游要靠「不同家族」保证审查独立性，这种任务只能判 CONDITIONAL / 退回，不能直接通过。

### 顺带：成本 0 不等于免费

Provider 不返价格时 `cost_status` 是 `unknown`，`estimated_cost_usd` 写 0。也可能是**在烧免费试用额度**（额度耗尽后同样的调用会直接报错）。看到 0 一律记 `UNKNOWN` 并注明物理含义，不要写成「免费」。

## 摸清模型身份的正路

```bash
# provider 到底有哪些模型在线（不凭印象、不抄文档）
curl -s -m 25 <base_url>/v1/models -H "Authorization: Bearer $(cat <key文件>)" \
  | python3 -c "import sys,json;[print(m['id'], m.get('context_length'), m.get('input_modalities')) for m in json.load(sys.stdin)['data']]"
```

`input_modalities` 里有 `image` 才是能读图；同家族不同档位常常不一样，别按名字推。

## 按岗位分模型的三条路线

| 路线 | 可行性 | 代价 / 风险 |
|---|---|---|
| **卡级覆盖（首选）** | **已验证**，可跨 Provider | 唯一风险是 failover 静默降级（见上节）；验收必须看 `session_model_usage` 全部行 |
| 全局 pin（`delegation.model/provider`） | 配置项在，解析能否吃自定义 provider 待实测 | 一刀切；把已翻车模型塞给研发岗 |
| 多 profile（`$HERMES_HOME/profiles/<name>/`） | 机制在，当前通常只有一个 default profile | 真隔离、可分别指定模型；但记忆/技能不同步，交接必须走文件 |

选型：**直接用卡级覆盖**，不要先去动全局 pin；多 profile 只在需要真权限隔离时才上；全局 pin 只用于整体降本，不用于分岗。

## 附带必查：默认模型残留

`model.default` 与顶层 `default_model` 可能不同值，且旧值可能已从 provider 的 `/v1/models` 里消失。实际生效看 `model.default`（`gateway/run.py` 的 `_resolve_gateway_model()` 只读它），顶层键是写入方。这种残留会让之后每一次「模型改了没效果」的排查都指向错误方向——动模型配置前先统一掉。
