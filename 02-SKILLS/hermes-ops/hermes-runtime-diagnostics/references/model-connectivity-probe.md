# 单次低 Token 的模型连通性探针

用途：确认某个 provider/model **真的能答**，只发**一次**请求、只花最少 token。
不适用于压测、限额探测、并发验证。

## 脚本（已验证的形状）

```python
import os, json, time, requests

endpoint = "https://<host>/v1/chat/completions"
key = os.environ.get("<PROVIDER>_API_KEY")
if not key:
    raise SystemExit("API Key 未设置")

payload = {
    "model": "<model-id>",
    "messages": [
        {"role": "system", "content": "You are a helpful AI assistant."},
        {"role": "user", "content": "What is the capital of France?"},
    ],
    "stream": True,
    "stream_options": {"include_usage": True},
}

t0 = time.time()
resp = requests.post(endpoint, json=payload,
                     headers={"Authorization": f"Bearer {key}",
                              "Content-Type": "application/json"},
                     timeout=(5, 10))       # connect / read，不是总时限

# ① 先判状态码，再碰流
if resp.status_code != 200:
    try:
        msg = resp.json()
    except json.JSONDecodeError:
        msg = resp.text[:1000]
    resp.close()
    raise SystemExit(f"HTTP {resp.status_code}: {msg}")

first = None      # ② 未收到就是 None，不是 0
content, usage = "", None

try:
    for line in resp.iter_lines():                       # ③ 只遍历一次
        if not line:
            continue
        s = line.decode("utf-8", "replace").strip()
        if not s.startswith("data:"):
            continue
        s = s[5:].strip()                                # ④ 先剥前缀
        if s == "[DONE]":
            break                                        # ⑤ 再判结束标记
        try:
            d = json.loads(s)
        except json.JSONDecodeError:
            continue
        for ch in d.get("choices") or []:
            piece = (ch.get("delta") or {}).get("content") or ""
            if first is None and piece.strip():          # ⑥ 只认第一个非空文本
                first = time.time() - t0
            content += piece
        if d.get("usage"):
            usage = d["usage"]
finally:
    resp.close()                                         # ⑦ 一定会关

print(f"首 token: {first:.2f}s" if first is not None else "首 token: unavailable")
print(f"总耗时  : {time.time() - t0:.2f}s")
print(f"状态码  : {resp.status_code}")
print(f"usage   : {usage if usage is not None else 'unavailable'}")
print(f"内容    : {content[:200]}")
```

## 十条硬规则（逐条都有代价）

1. **一次请求，不循环、不并发、不自动重试。** 重试会把“验证”变成“消耗额度”。
2. **发出后立刻判状态码**，再进入流读取。否则 429/400 会被当成正常流解析，报出一堆 JSON 错误，把真实原因埋掉。
3. **`iter_lines()` 只能遍历一次。** 第一次读完流就空了，第二次 for 循环什么都不会发生——表现为“内容为空但状态 200”，最难查。
4. **`data:` 前缀要先剥再判 `[DONE]`。** `[DONE]` 实际是 `data: [DONE]`，直接 `json.loads` 会炸。
5. **只有第一个非空文本 delta 才算首 token。** 首个 SSE 包常常只有 `role` 或空 content，把它计时会得到虚高的“首 token 很快”。
6. **`usage` 初始化为 `None`，没收到就打印 `unavailable`。** 初始化为 `0` 等于把“拿不到数据”伪装成“用量为零”，后续成本估算全错。
7. **流式默认不返回 usage，要显式要。** `stream_options: {"include_usage": True}`；仍拿不到就是该 provider 不支持，标 unavailable，不要补造。
8. **`timeout=(5, 10)` 是连接超时 / 读取超时，不是整个请求的总时限。** 报告里写成“总超时 10 秒”是假证据。
9. **不要把空的 `assistant` 消息塞进 messages。** 部分 OpenAI 兼容端点直接 400。
10. **用 `try/finally` 关连接**，异常路径也不要漏。
11. **推理模型的 `max_tokens` 预算要给足，否则 200 + 空正文。** 带思维链的模型（deepseek-reasoner / deepseek-flash / o 系等）把 `reasoning_tokens` 算进 `max_tokens`：预算 16 时返回体里 `content=""`、`completion_tokens=16`、`completion_tokens_details.reasoning_tokens=16`——它在思考就被截断了，一个字都没输出。**看到空正文先打 `usage`，不要先怀疑网络、鉴权或流被读两次。** 短请求预算按“空回答也要 1000+”给；要完整答案给 4000–6000。
12. **模型一致性要读响应体里的 `model` 字段，不只比 HTTP 200。** 请求里写 `model: A`、网关实际路由到 B 时，200 一样返回；把 `resp.model`（非流式 `d["model"]`）打出来与配置里的 `model.default` 对齐，才能回答“到底哪个模型在答”。模型自述不可信——它看不见自己的路由。

## 不要做的三件事

- ❌ **不要先打一个 `/v1/usage` 或 `/v1/limits` 去“确认额度恢复了”。** 未经验证的端点会多消耗一次请求，而且大多数 OpenAI 兼容实现根本没有这个接口。
- ❌ **不要为了验证限流能力去构造大 prompt 或并发。** 那不是验证，是给自己制造限流。
- ❌ **不要在脚本里打印 API Key、请求头、完整响应体。** 报错时只截 `resp.text[:1000]`。

## 结果怎么读

| 现象 | 含义 |
|---|---|
| 200 + 内容非空 + usage 有值 | 链路通，可据此算单价 |
| 200 + 内容非空 + usage 缺失 | 通，但该端点流式不返回用量；成本要靠日志侧统计 |
| 200 + 内容为空 | 先看 `usage.completion_tokens_details.reasoning_tokens`：它占满 `max_tokens` 就是预算不够（推理模型），不是链路坏。其余可能：iter_lines 被读了两次；delta 字段名不同（有的返回 `text` 而非 `content`） |
| 400 + `supported API model names are ...` | 模型名不对，或配置里 `model.default` 与 `model.provider` 不同源（见主 SKILL.md 步骤 3） |
| 429 | 额度真到了。记下响应体后**立即停止**，不要重试 |
| 连接超时 | 网络层问题，与模型无关；先确认容器能否出网，再谈别的 |

## 与“只读纪律”的关系

这类探针会真实消耗额度，**不属于只读操作**。执行前要说清“这会发一次真实请求”，并等用户点头；用户审脚本时逐条对照上面十条规则改，不要一次交出带三处瑕疵的版本——用户会连着审六轮，每轮都在纠同一类错。
