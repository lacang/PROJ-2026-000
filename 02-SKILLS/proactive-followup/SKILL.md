---
name: proactive-followup
description: Use when 用户交代未决事项要盯、要主动追问、或说「先不推/给个时间线」。
version: 1.0.0
---

# 主动跟进（proactive-followup）

用户核心痛点：聊着 A 就忘了 B，助手也不主动推。本机制对每个未决事项持续追问，直到用户明确叫停或给时间线。只用 Hermes 原生能力（Cron + Skill + 持久化文件），不装任何第三方插件。

## When to Use
- 用户提到未决、待拍板、待办事项，或说「回头弄/提醒我/帮我盯着」。
- 用户说「先不推/这周不推/下周再推/以后不用管了」——需要改事项状态。
- 会话开始时扫台账，有到期 active 事项要带一句追问。

## 三个部件（已建好，不要重建）
- 台账：`/opt/data/workspace/06_Operations/主动追问台账.md`（登记所有事项与状态，文末有完整规则）
- 检测脚本：`/opt/data/scripts/nag_watch.py`（只有 active 事项到追问点或台账被改才输出变化信号）
- cron：`主动追问台账-到点追问未决事项`（job 183c795ebffe，every 30m，monitor=nag_watch.py，只到期唤醒，其余零打扰）
- 项目停摆生产端：`项目停摆扫描-登记到追问台账`（job 98ba4c6e5e29，every 30m，no-agent）读 `06_Operations/项目状态.json`，把停摆超阈值（P0=4h/P1=24h/P2=48h）且非等用户/非方向拍板的活跃项目按 `STALL-<id>` 去重登记进追问台账；它不推消息，只喂给上面那个唯一追问出口。
- 旧雷达 `06_Operations/活跃项目雷达.md` 人读参考，主动权以台账为准；机器事实源是 `06_Operations/项目状态.json`（last_progress 必须是真有产出的时间）。

## 主会话职责（每次会话必做）
1. 会话开始先扫台账；有 active 且过「下次追问」的事项，聊天时主动带一句追问。
2. 登记：按格式加一条——`- id:` / `状态: active` / `下次追问: 当前+2h` / `追问间隔: 2h` / `暂停至:` / `主线问题:`（带一句我的建议）/ `已问次数: 0`，各占一行，值在冒号后（脚本按此解析）。
3. 用户叫停「先不推」→ 状态 paused，暂停至=当前+4h（没给时间默认4h）。
4. 用户给时间线→「下周」=下周一09:00，「明天」=明天09:00，「这周不推下周推」=下周一09:00；暂停至填该时间。
5. 拍板/完成→done，彻底放弃→dropped，都不再问。

## cron 职责（独立会话）
只处理 nag_watch diff 里 due= 列出的到期事项：按「主线问题」在微信追问，一句话说清哪个事项/现在什么情况/我的建议，给三个选择（推 / 先不推默认4h后再问 / 给个时间线）。问完把该事项「下次追问」推后一个间隔、「已问次数」+1 写回台账。不擅自暂停（叫停/时间线由主会话改）。due 为空回 [SILENT]。

## 追问措辞
一句话，低于扰；paused 期间绝不问；两次追问间隔不低于设定值；done/dropped 不再问。

## 坑
- 台账空时 nag_watch 输出稳定、cron 不空跑，属正常。
- **追问 cron 的 deliver 必须真推微信**：183c795ebffe 曾在 11-26 前被设成 `deliver=local`，结果追问只写进本地、用户手机一条收不到——「台账在动、手机没声」是最隐蔽的假象。已改 `deliver=weixin:<主人微信ID>@im.wechat`（`origin` 解析结果）。每次改完必须端到端确认：cron 投递的成功记录在 `/opt/data/logs/agent.log` 的 `cron.scheduler: Job '<id>': delivered to weixin:... via live adapter message_id=...`（cron 走独立适配器，gateway.log 不一定有 `[Weixin] Sending`）；只看 runs=completed 或 deliveries.db 的 delivered 都不够。
- 微信投递曾出过 `iLink sendmessage session not ready: user must send the bot a message first` 故障（11-16，夜间）；白天用户活跃时 origin 投递正常。夜间发不出去是 D13 已知坑，别误判成守护任务死了。
- `hermes cron run <agent_job>` 会阻塞等 LLM 跑完；在前台 180s 超时会把执行记录留成 `running` 孤儿（cancel 对它也说 nothing to cancel）。别用它做端到端验证，等自然调度点 + 看 gateway.log 才是干净做法。
- 停摆提醒解除要两步：更新 `项目状态.json` 的 last_progress **并且**把台账对应 `STALL-` 条目改 done，否则下次仍会判停摆（若 id 已存在则扫描不会重复登记，但 old 条目会每 2h 一直问）。
- 到点追问是 cron 独立会话做的，只改台账的「下次追问/已问次数」；叫停/时间线由主会话改，别让 cron 擅自暂停。
