---
name: cheat-on-content
description: Use when 给内容打分、盲预测、T+3复盘、升级评分表。
---

# cheat-on-content（网红作弊器）本机版

完整仓库在 `/opt/data/work/cheat-on-content`（XBuilderLAB/cheat-on-content，MIT）。

- 总协议与路由表：`/opt/data/work/cheat-on-content/SKILL.md`
- 各阶段流程：`/opt/data/work/cheat-on-content/skills/cheat-<阶段>/SKILL.md`（init / learn-from / seed / score / score-blind / predict / shoot / publish / retro / persona / bump / recommend / trends / status / migrate）
- 起步评分表：`/opt/data/work/cheat-on-content/starter-rubrics/`
- 文件模板：`/opt/data/work/cheat-on-content/templates/`
- 共享协议：`/opt/data/work/cheat-on-content/shared-references/`

用法：先读总协议，再按用户说的话查路由表读对应子 skill 的 SKILL.md 执行。这是 Claude Code 版 skill，不依赖斜杠命令，触发词照旧（"初始化" / "打分这篇" / "启动预测" / "已发布" / "复盘" / "升级 rubric" / "状态"）。用户每个内容项目一个目录，首次用先 `cheat-init`，状态在项目目录的 `.cheat-state.json`。

没账号、没历史数据时按 cold-start：先用 `starter-rubrics/` 的 v0，不编数字。

## 没账号时的公开样本冷启动（本机已建）

- 题库：`/opt/data/work/coc-research/rubric-shortvideo-v0.md`（干货口播短视频 v0：2 秒钩子 / 受众点名 / 可带走性 / 可信度 / 可转发性 / 密度时长，六维等权）。明确标了未校准，不能对外说能预测流量。
- 样本：`/opt/data/work/coc-research/sample.jsonl`（35 条同赛道公开视频），采集脚本 `collect.py`（TikHub `search/fetch_video_search_v2`，解析层级和端点细节查 `social-content-opportunity-research` 技能里的 TikHub 抖音端点速查）。
- 无账号时只能拿到公开 赞/藏/享/评，**没有 2 秒跳出率**；任何「预测跳出率」说法在有自家导出数据前都只能叫待校准假设。
- 仓库是 Claude Code 版 skill，安装时用 `https://gh-proxy.com/https://github.com/XBuilderLAB/cheat-on-content/archive/refs/heads/main.tar.gz` 下 tarball 解压（git clone 走代理 TLS 握手会断）。
