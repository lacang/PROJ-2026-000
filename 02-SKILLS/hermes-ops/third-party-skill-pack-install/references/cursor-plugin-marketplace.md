# cursor/plugins 仓库查证与落地

来源：https://github.com/cursor/plugins （Cursor 官方插件市场仓库，description 为 "Cursor plugin specification and official plugins"）。

## 结构

- 仓库根：16 个官方插件目录 + `third_party/`（601 个第三方插件目录）+ `schemas/` + `scripts/` + 根 `README.md`（一张很大的插件表）。
- 每个插件：`.cursor-plugin/plugin.json`（字段：name / displayName / version / description / author / homepage / license / keywords / category / tags / `skills: "./skills/"` / `agents: "./agents/"` / `hooks: "./hooks/hooks.json"`）；部分插件另有 `.claude-plugin/`。
- 技能正文：`<plugin>/skills/<skill-name>/SKILL.md`，frontmatter 通常只有 `name` 和 `description`（description 常是 `>-` 多行折叠）。
- 仓库根 `.claude-plugin/marketplace.json` 与 `.cursor-plugin/marketplace.json` 是市场清单（后者约 190KB）。
- `third_party/` 里绝大多数目录只有 MCP 连接器配置（gmail、google-drive、salesforce 之类），没有 SKILL.md；带 SKILL.md 的只有 17 个。

## 技能数量（clone 时统计）

全仓 187 个 SKILL.md = 官方 170 + 第三方 17。官方按插件：

| 插件 | 技能数 |
|---|---|
| advisor | 1 |
| agent-compatibility | 1 |
| cli-for-agent | 1 |
| continual-learning | 1 |
| create-plugin | 2 |
| cursor-sdk | 1 |
| cursor-team-kit | 18 |
| docs-canvas | 1 |
| dyl-stack | 5 |
| grok-voice | 4 |
| harness | 60 |
| orchestrate | 1 |
| origin-apps | 2 |
| pr-review-canvas | 1 |
| pstack | 63 |
| ralph-loop | 3 |
| teaching | 2 |
| thermos | 3 |

`harness`(60) 与 `pstack`(63) 占了官方技能的三分之二，是全量库里的大头，不要整批进 Hermes 索引。

## 本机落地路径

- 浅克隆仓库：`/opt/data/agent-skills/cursor-plugins/`（约 68MB）
- 抽取后的统一技能库：`/opt/data/agent-skills/cursor-skills/<slug>/`（约 14MB），含 `INDEX.md` 与 `INDEX.json`
- 脚本：
  - `/opt/data/scripts/cursor_skills_extract.py`：walk 找 SKILL.md → 解析 frontmatter → copytree（忽略 `.git`/node_modules/图片/视频/PDF）→ 写 INDEX.md/json；重名 slug 加序号
  - `/opt/data/scripts/cursor_skills_install.py`：把精选技能拷进 `/opt/data/skills/cursor-pack/`，保留手写的路由技能 `cursor-plugin-library`；`SKIP = {pstack, harness, third_party}` → 47 个精选 + 1 个入口
  - `/opt/data/scripts/cursor_skills_sync.sh`：git fetch --depth 1 + reset → extract → install → tar 同步 Mac；cron `every monday 5am`、`no_agent=true`、`deliver=local`

## 多端接线（已落地）

| 端点 | 位置 | 方式 |
|---|---|---|
| Hermes | `/opt/data/skills/cursor-pack/`（48 个：47 精选 + `cursor-plugin-library`） | 原生技能目录，自动进索引；`hermes skills list` Source 列显示 `cursor-pack` |
| DSH 服务端 | `<本机凭据文件>/AGENTS.md` | 「先翻技能库」条目下加指路行（INDEX.md + 路由技能名） |
| Mac Codex | `~/.codex/skills/cursor-pack/`（48 个）+ `~/.agent-skills/cursor-skills/`（全量 189 项） | 技能目录拷贝 + `~/.codex/AGENTS.md` 指路 |
| Mac DSH | `~/.dsh/AGENTS.md`（原本没有，新建） | 指路条目 |
| 根 AGENTS.md | `/opt/data/AGENTS.md` → `/opt/data/workspace/08_System/AGENTS.md`（软链） | 「接活先翻技能库」下加指路行 |

跨机拷贝：容器里没有 rsync，用 `tar -C /opt/data/skills/cursor-pack -czf - . | ssh mac 'mkdir -p ~/.codex/skills/cursor-pack && tar -C ~/.codex/skills/cursor-pack -xzf -'`。

## Hermes 侧相关配置

- 全局技能目录 `/opt/data/skills/`（原生技能），配置在 `/opt/data/config.yaml` 的 `skills:` 段：`index_desc_limit: 60`、`external_dirs`（默认注释，只读共享，本地同名优先）。
- 读取方式：`skills_list` / `skill_view`；按索引查库时先搜 `INDEX.md` 再读对应 `SKILL.md`。
- 验收：`/opt/hermes/bin/hermes skills list | grep -c cursor-pack` → 48；`skill_view('cursor-plugin-library')` 正常返回内容。
- DSH 侧 `.dsh` 下没有 SKILL.md 目录制，接 DSH 靠 AGENTS 指针或 dsh-market 插件。
- 第三方（third_party）技能多依赖 MCP 连接或外部账号，未连接时只能借方法、别承诺能跑。
