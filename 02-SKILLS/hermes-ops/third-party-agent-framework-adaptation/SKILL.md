---
name: third-party-agent-framework-adaptation
description: Use when adopting third-party agent tools onto Hermes.
version: 1.0
author: hermes-agent
license: MIT
metadata:
  hermes:
    tags: [hermes-ops, agent-framework, adaptation, local-api]
    related_skills: [delegated-work-supervision, hermes-runtime-diagnostics]
---

# 把第三方 Agent 工具搬到 Hermes 上

## When to Use
- 用户甩来一个第三方多 Agent / 编排工具要「装到现有系统上」，且明确拒绝它原生依赖的框架。
- 目标是把工具的能力接到当前 Hermes 栈，而不是另起一套运行时。

用户明确拒绝再装新框架（OpenClaw 等）时，第三方多 Agent 工具要「装到现有系统上」的默认路线：
保留它的前端/看板当门面，把「大脑」换成本地 Hermes API，不引入新运行时。直接走适配路线，不反复请示。

## 硬规则
- 先读 `install.sh` / `requirements.txt` 分清哪部分是真依赖、哪部分只是看板/配置。
  这类项目的看板多为纯 Python 标准库，能独立跑，不必装它原生框架。
- 看板起来后必须 curl 探活确认进程真的绑定了端口，别信后台启动命令的返回码。
- 大脑统一用本地 Hermes API：`http://127.0.0.1:8642/v1/chat/completions`，
  model `hermes-agent`，Bearer 取 `.env` 的 `API_SERVER_KEY`。
- 只固化已验证部件；端到端流水线若后台仍在跑、未拿到结果，不写成「已跑通」。

## 步骤
1. clone 到 scratch，读 README / install.sh / requirements.txt，定位原生依赖与可拆分点。
2. 判断看板能否独立跑：纯标准库 + 自带 demo 数据（常见 `docker/demo_data/*.json`）时，
   拷进 `data/` 起 `dashboard/server.py`，用真实浏览器打开确认界面。
3. grep `server.py` 的 `do_POST` 段摸清写入接口：建任务、推进状态、流转动作。
4. 写桥接器：轮询任务存储，对停在各中间态的任务用角色专属 system prompt 调本地 API，
   把产出写回任务字段 + flow_log，驱动状态机前进。接管任务前先中和看板自带的后台调度器（见「坑」）。
   先把 `--dry` 跑通确认环节识别正确，再真跑。
5. 端到端验证：重置 demo 任务到起点，连推多轮，确认状态走到终态、产出文件可读。

## 坑
- 后台 HTTP 服务报 `Address already in use` 后会立刻退出，但启动命令仍返回成功；
  启动前 `ps` / `ss` 查残留进程，换干净端口重起，并在等待后用 curl 验证。
- 带 reasoning 的模型 `max_tokens` 给太大（如 1200）会卡几分钟不还；控制在 ~500，
  每次调用设超时（45s）+ 失败重试一次。旧参数进程残留会占住 API，改参数后先清干净再测。
- 桥接器调用本地 API 前先 `--dry`，避免环节识别错误时空烧 API。
- 第三方看板自带后台调度器（定时扫「停滞」任务并重试/升级/回滚）时，接管任务前必须先中和它：
  否则调度器和桥接器抢写同一个状态文件，任务推到一半被回滚，永远到不了终态。
  对移交任务设 `_scheduler.enabled=False`、`autoRollback=False`，刷新 `lastProgressAt`、
  清空 `stallSince`——停滞判定基准是 `lastProgressAt`，不是 `updatedAt`。
- 状态文件只允许一个写者：重跑前用 `pgrep -af` 逐个确认并杀干净旧桥接进程，两个进程并发写会互相冲掉进度。
  杀进程时 `pkill -f <脚本名>` 会匹配到执行它的 shell 命令行本身导致自杀（SIGTERM）；
  改用 `pgrep -f ... | grep -v $$` 取 PID 再 kill。

## 参考
- edict（三省六部）端口、数据文件、状态机、角色提示词：references/edict-imperial-court.md
- 可复用桥接器实现：scripts/edict_hermes_bridge.py
