---
name: static-dashboard-data-update
description: "Excel 周期数据更新静态看板"
version: 1.0.0
author: 大骚鱼
license: 自用
metadata:
  hermes:
    tags: [dashboard, spreadsheet, xlsx, github-pages, ci, data-refresh]
---

# 静态看板数据更新

用户给一份明细表，要「弄到看板里」/更新某周期数据。看板是静态站（GitHub Pages + 内嵌 JS 数据块），靠 push 触发 CI 重算。本技能规定从读表到验证上线的完整顺序。

**核心信条：配置落盘 ≠ 生效，CI 变绿 ≠ 线上更新。唯一证据是拉线上页面把数据块逐项对账。**

## When to Use
- 用户甩来 xlsx/明细表，说要更新看板、换数据、按名单评级
- 目标是静态站的数据文件 + CI 自动重算（不是改前端样式）
- 每月/每周期重复的数据刷新

## 执行顺序

### 1. 先摸清看板机制，再动数据
- 定位仓库、数据文件、重算脚本、评分规则文件、CI 触发条件，读脚本和规则，别凭 README 推断。
- 从脚本读出：名单常量在哪、日期文本格式、必需字段、除法风险点。
- API 查仓库若返回 301 / `Moved Permanently`，是仓库改名了：`curl -L` 跟随；Pages 地址里的仓库名同步失效，旧 URL 必 404 —— 以 Pages API 的 `html_url` 为准。

### 2. 读明细表（openpyxl 崩就走 XML）
- 先试 openpyxl；报 `Fill() takes no arguments` 是样式表不兼容，**别在版本上纠缠**，直接用 `zipfile` + `xml.etree.ElementTree` 读原始 XML：
  - `xl/workbook.xml` 取 sheet 名 → `xl/_rels/workbook.xml.rels` 取 rId→`sheetN.xml` 映射；
  - `xl/sharedStrings.xml` 建字符串表（`t="s"` 的单元格 v 是索引）；单元格还要认 `t="inlineStr"`（值在 `<is><t>` 里），源表和仓库里的数据文件都可能用其中任一种；
  - `xl/worksheets/sheetN.xml` 逐行取单元格，列字母转下标。
- **按目标月份名精确选 sheet**：这类源工作簿常含几十个月份 sheet 外加「排班表」和汇总表，不要用第一个 sheet，也别把排班表当明细；用 `workbook.xml` 里的 sheet 名匹配目标月份（如 `2026-12`）再解析。源表常同时带下个月（未过完）的 sheet —— 用户说哪个月就只取哪个月，别顺手把下月未完成数据带进去，交付时说明另一位没动的 sheet。
- 源明细有 20 多列，看板数据文件只要契约里的 5 列（日期/主副播/时长/GMV/消耗）；先打开仓库里现有的同周期数据文件（openpyxl 读不了就用 XML）看一眼它的真实列序、日期文本样式、字符串写法，新文件照这个形状生成。仓库里同月文件可能已有半月旧数据，整月新表直接整个覆盖同名文件即可。
- 日期若是 Excel 序列号：`date(1899,12,30)+timedelta(days=n)`，再按看板要求格式化成文本。

### 3. 核对完整性与名单
- 金额字段为空的「已填时长、未录金额」占位行会让按天 groupby 后 cost=0、ROI 除零 —— 过滤掉，并给重算脚本的除法加 `if cost else 0` 保护，两层都做。
- 用主主播字段（`主/副` 取 `/` 前）匹配评级名单；用户口述与表内同音不同字时按表内实际名字匹配，并在交付时说明。
- 名单变更只改脚本指定的常量（西麦看板注释写明「增删人只改这一行」）。

### 4. 本地先复算再 push
- 本地没 pandas 也能用纯 Python 复现评分逻辑（各组 sum、基准值、四维打分、排序），确认排名合理再 push —— push 后才发现异常要多走一轮 CI。
- 写回数据文件用**全新 Workbook**（openpyxl 读源表会崩但新建写出没问题）；写完后用自己写的 xlsx 跑纯 Python 复算，拿到和 CI 同口径的排名表，顺便确认日期/主播列在写入后没丢。

### 5. push 触发 CI
- clone 后首次 commit 先设本地身份 `git config user.name/user.email`，否则报 `unable to auto-detect email address`，commit 静默失败、push 显示 up-to-date。
- 只 add 本次改动的文件；push 后盯 Actions：重算 job + Pages 发布 job 都要 success。重算 job 自动 commit 回写后的页面，那次 commit 又触发一轮 Pages 发布 —— 等最后一版成功再验。
- 查 Actions 用 runs API 单次查询（`?per_page=5` 看 status/conclusion/head_sha），别写长循环 pipe 到 tail 死等（输出被缓冲、超时啥也看不到）；push 后先等约 1 分钟再查一次，没完再查。同一个 sha 出现两条 Pages 发布、前一条 `cancelled` 是正常的（被 bot 回写后的那次发布顶掉），以最后 success 的为准。

### 6. 验证线上（不可省）
- 拉线上页面加 cache-buster（`?t=$(date +%s)`）；用新地址，不是旧的。
- 正则抽内嵌数据块（`DATA`/`STATS`/`DAILY`）+ 头部元信息（数据周期/更新日期/参与评级人数），逐项对账。
- 交付第一句必须是**可点 URL** + 里面有什么，后面才是评级结果和处理的坑。

## 坑
- 别拿旧仓库名猜 Pages 地址 —— 仓库改名会把项目页 URL 里的仓库名一起换掉，旧地址 404，用 Pages API 的 `html_url` 取真地址。
- 别把 Excel 序列号日期直接写进数据文件 —— 看板脚本只认文本日期，序列号会被当普通数字，周期标注和分组全错。
- 别只报 CI success —— 看板「更新完成」的证据是线上数据块对账通过；Pages 构建被 cancel 时尤其要确认最终那版发布成功。
- 别默认看板有定时更新 —— 这类静态站常靠人工换数据文件 + push，没有 schedule；交付时点明下次怎么更新，或主动提议加自动拉取/提醒。

## 具体看板档案
西麦直播绩效看板的仓库、URL、数据契约、名单与评分口径见 `references/ximai-dashboard.md`。换看板时按执行顺序第 1 步重新摸机制，别套用旧档案。
