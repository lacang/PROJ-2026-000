---
title: 内耗基线审计：先量再改（cron 真 job 数 / 压缩重复 / 复盘增量 / 重复调用 / 上下文构成）
type: reference
topic: 接到「消除无效消耗 / 生产力治理」类执行令时，第一轮只读审计的测法、口径与交付形状
---

# 内耗基线审计（只读，第一批）

## 何时用

用户下「治理内部损耗 / 最大化智力→成果转化 / 以后别这么烧」这类执行令时，第一轮不先改配置，**先出一份可复算的只读基线**（数据源：`/opt/data/state.db`、`/opt/data/cron/jobs.json`、`/opt/data/logs/agent.log*`），并落一份 JSON 供后续监督任务对照（例 `/opt/data/cache/scratch/governance_baseline.json`）。改完再拿同一组指标做前后对照，没有基线的「已优化」没法验收。

**硬口径（用户定过）**：
- 内耗判定要有实际执行证据；会话标题、调用次数、分摊金额只是线索，不是证据。
- 不设「Token 总消耗下降」目标；压缩/复盘/记忆/调度属必要系统开销，优化但保留，不一刀切。
- 每个数字带出处（表名/文件/口径）；读不到写「读不到」，不编。
- 审计段只读（`file:/opt/data/state.db?mode=ro`），不改配置不改代码不删数据，不动生产路由。

## 1. Cron：按独立 job 数，不按执行记录数

- 来源 `/opt/data/cron/jobs.json`，统计 `enabled` 条目；**`sessions.source='cron'` 的会话数（几千上万）是历史执行记录，不是 job 数**——拿它当「有 N 个定时任务」会被当场打回。
- 每个 job 判三档：① 确定性巡检（`no_agent=true` / 只跑 script，零模型成本）② 异常处理（`monitor=`，输出变化才唤醒）③ 生产性自动任务（prompt 直接调模型产内容）。判「调不调模型」读 prompt/script 字段，不看名字。
- 只有第 ③ 类里「无条件周期调模型」的值得列为待改项；前两类别去动。

## 2. 上下文压缩（compression）

- `session_model_usage where task='compression'`：行数（会话×路由）、`sum(api_call_count)`、输入/输出 token。
- `messages` 里压缩摘要消息按标记数（`_compressed_summary` 之类，先 `PRAGMA table_info(messages)` 看列名），**单会话摘要条数峰值**直接暴露「同一会话被反复压缩」（几十上百条即异常）。
- `logs/agent.log*` 里压缩遥测行（grep `compression attempt`）：数短间隔（如 ≤10 分钟）连续压缩对、数中止次数与中止原因（如摘要会变长）。
- 报法：次数 / 覆盖会话数 / 峰值摘要条数 / 短间隔对数 / 中止数，五个数一起给。

## 3. 后台复盘（background_review）

- 次数与调用量：`session_model_usage where task='background_review'`。
- 触发频率别拍脑袋：用近期日志里复盘次数 ÷ 同期 turn 数，别写「每轮都触发」。
- 信息增量下限：记忆条目批次 ÷ 复盘次数，给下限并注明口径。

## 4. 重复工具调用与无进展

- `messages` 的 `tool_calls` JSON 解析出 (tool_name, args) 序列，数**连续完全相同**的段：重复次数、最长连击、哪种工具（轮询型 `process_manage` 最常见）。
- 再数「角色/工具序列连续 ≥5 条无新信息」的会话数，作为无进展循环的粗指标。

## 5. 简单任务委派

- `sessions.parent_session_id is not null` 的子会话，按 `input_tokens` 低（如 <200k）且 `api_call_count` 高的 Top20 列表，带 title。
- 「一句话活开了子会话」就是证据：title + 调用数 + token。

## 6. 上下文构成抽测（一次请求）

- 取最近一个主对话会话**首个请求**的 token 分解：系统提示词 / 工具定义 / 用户消息；系统提示词内再拆 AGENTS、记忆、技能目录。能从日志或 state.db 拿到原始请求就算，估不出写「读不到」。
- 典型发现：系统提示词约六成、工具定义约四成，技能目录单占近三成 —— 这是「按需加载技能、描述写短」的量化依据。

## 7. 本地 vs 账单差额定位

- 按 provider 分别比 local token 与账单用量（分层：输入/输出/缓存）。
- 若只有一家少记 3~6 倍、另一家只差 0~28% → 不是全局记账 bug，指向该 provider 的用量口径/计费分类差异，别笼统写「系统算错了」。
- 先排除法再下结论：辅助调用是否已含在 task 行内、跨月归属、流式 usage 是否缺失（日志窗口）。定位不到单条就写「根因待查 + 已排除项」，不编。

## 8. 交付形状

- 报告落 `05_Reports/YYYY-MM-DD_整改批N_基线与审计.md`，开头列快照时间、数据源、纪律；正文 `## 0 结论摘要`（编号短句 + 粗体数字），再按上面 7 节展开，每节表格化。
- 关键计数写成 JSON 落 `cache/scratch/governance_baseline.json`（字段与报告一一对应），监督任务以后每 3 天读它对照。
- 报告提交 git 只 add 这一份文件。
- 下一批是实施：先查原生配置开关（压缩阈值/最小间隔、技能目录注入、循环上限），优先配置、改前备份、逐项实测前后数字，写 `整改批N_实施与验证.md`。
