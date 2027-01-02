# 西麦官方旗舰店 · 直播绩效看板

## 身份与入口
- 仓库：`lacang/PROJ-2026-121`（原名 `ximai-dashboard`，已改名；旧 API 路径返回 301）
- Pages：`https://lacang.github.io/PROJ-2026-121/`（旧 `.../ximai-dashboard/` 404）
- 数据文件：`data/YYYY-MM.xlsx`；CI 用 `ls -1 data/*.xlsx | sort | tail -1` 取字典序最后一个
- 重算：`python3 scripts/compute.py --xlsx data/YYYY-MM.xlsx`，结果写回 `index.html` 内嵌的 `var DATA` / `var STATS` / `var DAILY`
- CI：`.github/workflows/update.yml`，触发仅 `push` + `workflow_dispatch`，**无 schedule** —— 不会自动跟新，每周期要手动换数据文件并 push
- 评分规则全文：`scripts/rules.md`（重算前读它，规则会变，别凭记忆）

## 数据文件形状
- 只有 5 列：`日期 / 主播 / 直播时长/h / 总成交额 / 广告消耗金额`，sheet 名用 `YYYY-MM`
- 字符串是 inlineStr，日期文本 `YYYY年M月D日`；一个主播场次一行（不是按人合并）
- 写入后 CI 的 `ls -1 data/*.xlsx | sort | tail -1` 会挑字典序最后一个月（如 `2026-12` 盖过 `2026-10`）

## 推送与验证
- 推送用 `<本机凭据文件>` 拼 https 地址 clone 即可（不进 git remote 明文）；commit 前设本地 user.name/user.email
- 本地 hermes venv 没 pandas：建好数据文件后用 openpyxl 读回，手写四维聚合复算，跟线上 DATA 逐人比对总分

## 明细表数据契约
- 必需列：日期、主播（值形如 `主/副`）、`直播时长/h`、`总成交额`、`广告消耗金额`
- 日期必须是 `YYYY年M月D日` 文本；源统计表里的日期是 Excel 序列号，基准 `1899-12-30`，须转换
- 金额字段为空的行是未录入占位行，过滤掉，否则按天 ROI 除零把重算 job 搞挂

## 评级名单
- 名单在 `scripts/compute.py` 的 `TARGETS` 常量，注释写明「增删人只改这一行」
- 用主主播（`/` 前）匹配；以表内名字为准（例：口述「郭世博」对应表内「郭士博」）
- 2026-12 起名单：陈山松、孙选博、郭士博、任元丰（用户要求任元丰替换此前在列的韩广昊）；具体以仓库 `TARGETS` 当前值为准

## 评分口径（摘要，以 scripts/rules.md 为准）
- 四维：GMV 排名、付费 ROI vs 全员均值、单小时产出排名、时长 vs 均值
- 基准 `avgRoi` / `avgDur` 由全员汇总算出；头部给满分、尾部给低分、中间中档
