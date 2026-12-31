---
name: cursor-plugin-library
description: "Cursor插件库187技能总目录，技能不够时先查这里再动手"
---

# Cursor 插件技能库（全局）

上游 https://github.com/cursor/plugins 的 187 个技能已镜像到本机，所有智能体共用。

## 在哪
- 全库：/opt/data/agent-skills/cursor-skills/<slug>/SKILL.md（187 个）
- 索引表：/opt/data/agent-skills/cursor-skills/INDEX.md（按插件分组，含一句话描述）
- 机器可读：/opt/data/agent-skills/cursor-skills/INDEX.json
- 已直接进本机技能索引的：/opt/data/skills/cursor-pack/（47 个官方技能：advisor、cursor-team-kit 18 个、dyl-stack 5 个、thermos、ralph-loop、teaching、grok-voice、cli-for-agents、continual-learning 等）
- 没进索引的大块：pstack（63 个代码质量/工程规矩）、harness（60 个）、third_party（17 个第三方集成）

## 怎么找技能
1. 先想能力关键词（中文或英文都行），比如「评审」「测试」「CLI」「PPT」
2. grep -i "关键词" /opt/data/agent-skills/cursor-skills/INDEX.md
3. 按 slug 读 /opt/data/agent-skills/cursor-skills/<slug>/SKILL.md，有 scripts/ references/ 一起读

## 怎么用
- SKILL.md 就是操作手册，照着步骤干，别只当背景资料看
- 第三方插件（third_party）技能多依赖 MCP 连接或外部账号，没连就只借方法不执行
- 与本地已有技能重名时以本地技能为准

## 更新
bash /opt/data/scripts/cursor_skills_sync.sh
（拉上游 → 重新提取 → 刷新索引 → 刷新本目录 → 同步 Mac Codex）
