# Kanban 卡级模型路由：链路、命令与验证

任务要「不同活派给不同模型」时，Kanban 是当前唯一已验证的通道。本文件记录真实生效路径与验证方法，避免再从命令行或注释去猜。

## 一、真实消费路径

```
kanban create --model/--provider      → tasks 表 model_override / provider_override 两列
        ↓ dispatch
worker 进程：python -m hermes_cli.kanban_worker_client   ← 不含 -m / --provider
        ↓ 上报 {board, task_id, run_id, claim_lock}
gateway 侧回库读任务行（只读连接）
        ↓ 把 model_override / provider_override / reasoning_effort 塞进 params_policy
build_policy() → 生成会话策略 → 绑定 profile=task.assignee → 进请求体
        ↓
state.db sessions: model / billing_provider / billing_base_url
```

要点：参数**不走命令行**。`ps -eo args` 里永远看不到模型参数，这是设计如此，不是失效。

## 二、建卡与改卡

```bash
hermes kanban create '[岗位] 任务标题' --body-file /path/card.md \
  --assignee default --model deepseek-v4-pro --provider deepseek \
  --idempotency-key <唯一键>
hermes kanban dispatch

# 已存在的卡改模型（下次 dispatch 生效）
hermes kanban set-model <task_id> --model hy4-flash --provider tokenhub
```

- 长正文一律 `--body-file`，不要把中文多行正文塞进命令行参数。
- `--provider` 必须与 `--model` 成对给，单独给会被拒。
- 路径不要写 `--` 开头的额外参数，`--` 之后的内容会被当成位置参数。

## 三、验证（唯一可信口径）

```python
import sqlite3
conn = sqlite3.connect('/opt/data/state.db')
for r in conn.execute("""
    SELECT model, billing_provider, billing_base_url,
           api_call_count, input_tokens, output_tokens, estimated_cost_usd
    FROM sessions WHERE id = ?""", (session_id,)):
    print(r)
```

- `session_id` 从 `task_events` 的 `owner_admitted` 事件 payload 里取。
- 通过判据：`model` 等于卡面指定值，且 `billing_base_url` 指向对应 Provider 的端点。
- **反判据**：只有 `hermes kanban show` 或看板上显示模型名 —— 那是展示态，不构成生效证据。

### 执行模型的自述也不可信（会认错自己）

卡级 override 生效时，worker 的 system prompt 里那行 `Model: … / Provider: …` **可能仍取自全局配置而不是本次生效策略**（实测取自 `fallback_providers[0]`）。于是出现这样的场景：卡面写 `glm-5.3 / tokenhub`，`state.db` 也确认 `glm-5.3` + `tokenhub.tencentmaas.com`，但子代理在自己的报告里写「我的运行环境是 ark 的 deepseek-v4-flash」——它照着被污染的 system prompt 读了自己。

后果：任何要求模型「报一下你在跑什么模型」的验收方式都会得到错误答案，而且模型会据此给出错误的自评（例如误报「模型独立性未达成」）。

规矩：`actual_provider` / `actual_model` **由派发方从 `state.db` 回填**，不写进任务书让执行者自己填。回填后再写进卡评论或交接单。

## 四、抓证据的顺手命令

```bash
# 两卡的覆盖字段确实落库
hermes kanban show <task_id>

# 派发与状态
task_events: created → claimed → spawned → owner_admitted → worker_bound → completed

# 若要看 worker 进程（能看到 pid 与 argv，看不到模型，属正常）
ps -eo pid,ppid,etime,args | grep -F kanban_worker | grep -v grep
```

## 五、收尾：完成卡必须带证据

```bash
hermes kanban complete <task_id> --result '<做了什么 + 证据在哪>'   # 或 --summary
```

空完成会被拒（`completion blocked: has no result or summary evidence`）。这与「无证据的完成声明视为未完成」是同一条规矩，卡系统自己就在执行它。

## 六、边界

- 只对 **kanban dispatcher 派发**的会话生效。手工 `hermes chat` 起的会话不走这条路。
- 父会话与 `delegate_task` 子代理都不走这条路——两者机制不同，不能互相作证。
- 覆盖优先级：卡级 override > profile 默认 > gateway 默认。
- 想在 `delegate_task` 上换模型只有全局 pin 一条路（一刀切，所有子代理一起变），一般不建议；当前架构下岗位任务一律走 Kanban 即可。
