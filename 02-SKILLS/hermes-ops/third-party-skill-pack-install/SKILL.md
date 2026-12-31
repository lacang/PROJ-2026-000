---
name: third-party-skill-pack-install
description: "第三方技能包安装与流派冲突"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [skills, install, evaluation, conflict-routing]
    related_skills: [social-content-opportunity-research, account-signup-automation, writing-skills]
---

# 第三方技能包：评估与装库

## When to Use
- 用户发来一个技能包/合集（rar/7z/zip/仓库/站点下载）说「评估一下」「装进来」「处理好」。
- 一批 SKILL.md 来自同一作者，互相重叠、流派冲突，需要决定谁主用、谁备用。
- 需要把带脚本/数据的技能包和纯提示词技能包一起装进 `/opt/data/skills/`。

目标：装完能在 `skills_list` 里看到、能按路由选对流派、frontmatter 全部合法、来源与局限有记录。

## 一、先评估，再装

1. **清点**：逐包统计 files 数、总 KB、SKILL.md 数、总字数、md/py/js/data 各多少；打印各包 README/清单/状态/测试题首 180 字。结论按「带代码数据 / 纯规则文本 / 工具 / 玩法」分档。
2. **数据质量（有数据文件的包）**：
   - 条文/条目编号是否连续无缺（`min`/`max`/`unique`/缺号数），重复文本占比，过短条目数，平均长度，字段分布（如年龄标注数）。
   - 实跑主脚本确认能出结果、只依赖标准库；逐个 `--help` 看其他脚本能不能起。
   - 重复条目**只记录不删**，写进评估与 SKILL.md 补记。
3. **安全与引流扫描**：全包 grep URL、`sk-`/`api_key`/`Bearer`、微信号/公众号字样。发现引流尾巴照实写（如玩法技能结尾推作者微信），不改内容。
4. **规范检查**：frontmatter `name` 与文件夹名不一致的列出来；统计 BOM、CRLF 的 md 数；看目录结构有没有嵌套（如 `技能包/_/<name>/SKILL.md`）；看命名笔误（如 `yaunhai`）；看有没有 license 声明（没有就标「仅自用，不商用不分发」）。
5. **冲突判定**：同一核心概念（如正官格/七杀格/财格）出现在多个包、且方法路线不同（子平格局派 vs 盲派不论旺衰 vs 年命纳音派），就属于必须路由的冲突；把每个包的角色定成「主用 / 备用对照 / 独立路线 / 工具 / 玩法」。

## 二、装库规范

目标目录 `/opt/data/skills/<category>/<skill-name>/`，`<skill-name>` 必须等于 frontmatter 的 `name`。

1. 每个技能文件夹整体拷过去（带 scripts/data/references 的一起拷，不能只拷 SKILL.md）。仓库型合集只拷含 `SKILL.md` 的目录，`docs/`、`plugins/`、`scripts/`、`evals/` 这些仓库自用目录不是技能，别整仓倒进 skills/；`LICENSE` 复制一份到 category 目录。
2. 统一命名：改掉笔误时文件夹名、`name` 字段、正文引用一起改；嵌套目录扁平化到 `技能包/<name>/`。
3. 文本归一：md 去 UTF-8 BOM、CRLF 改 LF。
4. **冲突消解靠描述前缀 + 路由技能，不靠删包**：
   - 主用包描述前加 `【格局主用】`（或对应主用标记）。
   - 重叠的备用包描述前加 `【备用对照，仅用户点名本书或要求对照时用】`。
   - 独立路线包加路线标签：`【年命纳音路线】`、`【盲派独立路线】`。
   - 在同 category 下写一个 `<主题>-router` 技能：路由表（用户诉求 → 走哪套 → 入口）、冲突处理规则（默认只走主用；点名才并行；不同派结论不许拼成一份）、质量与边界说明。
   - 加前缀时改的是 YAML 里的 `description:` 值，注意引号包裹和整行完整性，改完必须用 YAML 解析验证。
5. 带脚本/数据的包在 SKILL.md 末尾加「来源与局限」补记：数据完整性统计、作者自述的来源链（如某供数出自某书而非原书）、流派差异、仅自用声明。保留作者署名与「仅作学习与娱乐参考」原话。
6. **几十个技能的合集先压 description 再装。** 上游技能的 description 动辄 250–290 字符（67 个合计约 1.9 万字符），Hermes 会把每条 description 注入每轮系统提示，装完等于每轮白烧一大段上下文。装库时只把 YAML 的 `description:` 改写成 ≤30 字的中文短句（截 use-this-when 的主干），正文与 references 原样保留；原描述在来源仓库里可回查，需要的话在 category 目录留一份 `原始描述.md`。改完照样用 PyYAML 解析验证。

## 三、校验（缺一不算装好）

1. 用 PyYAML 逐个解析已装 SKILL.md 的 frontmatter，断言 `name` 等于目录名、`description` 非空；顺带查全库重名。
   - 容器里 `/opt/hermes/.venv/bin/python3` 常没 pip 也没 yaml：`pip install -q --target /opt/data/cache/scratch/pyyaml pyyaml`，再用 `PYTHONPATH=/opt/data/cache/scratch/pyyaml python3` 跑校验。
2. 从**安装路径**实跑带脚本包的入口命令，确认拷全了。
3. 调 `skills_list(category='<category>')` 确认加载器真的看到全部技能（含 router），数量对得上。
4. **拿一组真实输入跑完整条主流程，逐项核对输出自洽**：不只跑 `--help` 或 demo，要用真实样例走一遍到成品，看有没有哪段输出与输入事实相反或退成占位（表格/网格只覆盖部分取值时，边界值会静默回退到默认偏移，产出看似正常但错的句子）。查到的空洞写进 `评估.md` 的「实测发现」节，并回写技能 SKILL.md 的用法约束。

## 五、市场型技能仓库（一个仓库几十到几百个 SKILL.md）

上游是插件市场而不是单个技能包时（如 `cursor/plugins`：插件根有 `.cursor-plugin/plugin.json`，技能在 `<plugin>/skills/<name>/SKILL.md`，另有 `.claude-plugin/marketplace.json` 当市场清单；细节见 `references/cursor-plugin-marketplace.md`），按这个顺序：

1. **浅克隆到常驻目录** `/opt/data/agent-skills/<repo>`（`git clone --depth 1`，几十 MB 量级），不要放 scratch；以后同步就 `git pull --ff-only`。
2. **先数清楚再决定装什么**：`find . -name SKILL.md | wc -l`，再按插件统计。市场仓库里第三方目录多是 MCP 连接器、根本没有 SKILL.md（几百个目录里只有十几个带技能），只抽含 `SKILL.md` 的目录。
3. **全量抽成统一目录 + 索引**：脚本 `/opt/data/scripts/cursor_skills_extract.py` 把每个 SKILL.md 所在目录整目录拷到 `/opt/data/agent-skills/cursor-skills/<slug>/`，解析 frontmatter（`name` / `description`，注意 `>-` 连续多行折叠写法），重名 slug 加序号，同时写 `INDEX.md`（slug/插件/名称/描述表）和 `INDEX.json`。抽到临时目录、写完再整体替换，别先删旧目录。
4. **不要全量进 Hermes 索引**：每条 description 都会注入每轮系统提示（`skills.index_desc_limit` 已压到 60 字符），一次加 180 条等于每轮多上万字符。做法是 全量库落盘 + 一个路由技能（按关键词搜 `INDEX.md`，再读对应 `SKILL.md` 正文）+ 只把少数核心技能拷进 `/opt/data/skills/<category>/`。`config.yaml` 的 `skills.external_dirs` 能做只读共享，但同样进索引，不是省体积的手段。
5. **市场仓库的 hooks / agents 不通用**：`plugin.json` 里的 `hooks`、`agents` 是 Cursor 的加载约定，Hermes 只认 `SKILL.md` 加 `name`/`description` frontmatter；正文里依赖 MCP 工具或 Cursor 专有命令的技能装进去只能当参考，别承诺能用。
6. **多端共享**：Hermes 原生目录是 `/opt/data/skills/`；DSH 侧不是 SKILL.md 目录制（`.dsh` 下没有 skills 目录），要让 DSH / Mac 的 Codex 用上，走 AGENTS.md 指针 + 把索引和路由技能拷过去，别假设同一个目录会被所有 agent 扫描。已验证的接法：Hermes 装 `/opt/data/skills/<category>/` 后用 `/opt/hermes/bin/hermes skills list` 看 Source 列等于 category 名、grep 条数对得上即确认加载；DSH 在 `$DSH_HOME/AGENTS.md`（服务端 `<本机凭据文件>/AGENTS.md`，Mac `~/.dsh/AGENTS.md`，没有就新建）加指路条目；Mac Codex 把精选技能拷到 `~/.codex/skills/<category>/`、全量库拷到 `~/.agent-skills/<库名>/`，并在 `~/.codex/AGENTS.md` 加指路。容器里没有 rsync，跨机拷贝用 `tar -C 源目录 -czf - . | ssh mac 'mkdir -p 目标 && tar -C 目标 -xzf -'`。
7. **定时同步**：同步脚本放 `/opt/data/scripts/`，用 cronjob_manage 建 `no_agent=true` 的脚本任务；`script` 参数只填文件名（相对 `/opt/data/scripts/`），填绝对路径会被拒。

## 四、留档

- `manifest.json`：generated、来源、作者、installed_dir、total_skills、每包 role/prefix/skills/files/bytes、router、license。
- `评估.md`：逐包表格 + 结构性问题 + 建议 + 「处理结果」节。
- `安装说明.md`：装在哪、装了多少、前缀规则、命名与格式修了什么、校验结果、没动什么（原始数据）。
- 回写台账对应条目的备注与 `工具线索速查册.md` 状态。

## 坑

- **只装 SKILL.md 会丢脚本和数据**：带代码的包必须整目录拷，装完从安装路径跑一次才算。
- **不加前缀直接全装 = 触发打架**：几十个技能都写「帮我看八字正官格」，模型只能随机挑；主用/备用前缀加 router 是成本最低的解法。
- **改 description 后不解析 YAML = 静默坏掉**：引号没闭合或跨行，加载器会整条丢掉。
- **别删重复数据、别改作者原文结论**：重复条与来源疑点在补记和评估里写明，数据保持原样。
- **GitHub 搜索 total None 不等于没有公开源**：限流/鉴权时返回空，别据此写「无公开源」；以站点自取为主要路径。
- **评估结论要带数字**：编号连续性、重复率、字数、脚本是否跑通、测试通过数，没有数字的「质量不错」不算评估。
- **装完不实跑 = 空洞没发现**：查表类技能包的网格往往缺 0/无/边界档位，退回默认偏移后仍输出正常格式的条文，只有拿真实输入逐项对事实才看得出；发现后把「哪些值不采用、以哪段结论为准」写成 SKILL.md 的硬规则。
- **只要数量不看 description 体积 = 长期拖慢每轮上下文**：几十个英文长描述技能原样装进去，系统提示每轮多出上万字符；验收除了 `skills_list` 数量对得上，还要看 description 总长度（短中文一句），不是只看装了几条。
- **只跑 `--kaoke`/`--kaoke-circuit` 不等于出了成品**：带子模式开关的脚本，子模式常只打印该段；完整成品要走主入口加命例卡/参数文件。
- **根 AGENTS.md 是指向 vault 的软链**：`/opt/data/AGENTS.md` → `/opt/data/workspace/08_System/AGENTS.md`，改一处两处都变；同一条 patch 别连调两次，改完 grep 关键词计数确认只有一份。
- **定时脚本路径写绝对路径会被拒**：cronjob_manage 的 `script` 只认相对 `/opt/data/scripts/` 的文件名。
