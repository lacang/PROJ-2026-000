---
name: dsh
description: 把微信里以 /dsh 开头的问题转给 DSH headless，并回传答案。这是 weixin-dsh-bridge 的兼容命令，与 /d 相同。
---

# /dsh → DSH

你现在是被斜杠命令 `/dsh` 调用的。用户写下的参数就是要交给 DSH 的问题。本命令与 `/d` 相同，保留作兼容别名。

按 `weixin-dsh-bridge` 执行：
- 执行：`bash /opt/data/scripts/dsh_bridge.sh "问题" [session_id]`
- 脚本已配好混元 key、代理、DSH_HOME；只输出干净答案。
- 同步任务，通常 6–20 秒。先秒回用户“已转 DSH”，再执行，结果回来立刻发回。
- 回复前标注“DSH 回复：”。
- 带第二个参数 `session_id` 可续聊；首次不带，记下返回的会话标识供下一轮用。
- 完整规则、边界和坑见 `/opt/data/skills/ops/weixin-dsh-bridge/SKILL.md`。
- 若用户没有提供问题，提示用法：`/d 问题` 或 `/dsh 问题`。
