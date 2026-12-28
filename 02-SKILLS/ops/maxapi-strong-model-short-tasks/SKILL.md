---
name: maxapi-strong-model-short-tasks
description: 用 MaxAPI 强模型跑诊断/审查/架构短任务（不动手）
---

# MaxAPI 强模型短任务通道

## 什么时候用
- 需要强推理但不需要动手的**短任务**：故障诊断、代码/方案审查、架构设计、难题判断。
- 不做终端执行、不接工具、不当聊天默认模型（聊天继续走 flash，成本差一截）。

## 怎么用
脚本 `/opt/data/scripts/ask_gpt.py`（OpenAI 兼容，key 读 `<本机凭据文件>`，账本在 `06_Operations/API消耗与省钱.md`）。

```bash
# 审查
python3 /opt/data/scripts/ask_gpt.py --mode review --file a.py --file b.py "审这段代码"
# 诊断（材料可多份，或 stdin 管道）
cat log.txt | python3 /opt/data/scripts/ask_gpt.py --mode diag "为什么失败"
# 架构设计
python3 /opt/data/scripts/ask_gpt.py --mode design --file 设计.md "给方案"
```

- `--mode diag|review|design|ask` 决定系统提示词（各自要求给证据、分组列问题、列选项与权衡）。
- `--model` 默认 `gpt-6.3-astra`；备选 `gpt-6.2-sol`、`claude-opus-5-6`、`claude-sonnet-5-6`、`grok-4.7`（可用模型看 https://maxapi.vip/v1/models）。
- `--out` 存回答到文件；`--max-chars` 默认 30 万；stdout 只有回答，用量/耗时在 stderr（看 `in=`/`out=`）。

## 规矩
- 一次把材料+问题给全，别多轮来回（每轮都重发全量）。
- 材料里**不许**带凭据、密码、私聊原文、客户隐私——内容是发到第三方中转站的。
- 回答是建议，落地前自己核证据；别把它的结论当实测。
- 没把 MaxAPI 写进 Hermes config.yaml 的 providers，也没改默认模型（入口故意做窄）；要改得先说清代价。
