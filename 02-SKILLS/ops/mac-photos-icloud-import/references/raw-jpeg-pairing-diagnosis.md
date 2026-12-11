# RAW（DNG）+ JPEG 双格式：判断与配对诊断

## 判断"是不是双格式"只看浏览页角标
- iPhone「照片」浏览页某张右上显示「JPEG + RAW」角标 = 这一张同时含 JPEG 和 RAW 两份，是真双格式，编辑里能在两者间切换。
- 「信息/详情」页（ISO、快门、文件编号那一页）只显示当前选中的那一份的格式，显示 JPEG 或 RAW 单种都正常，**不能**用它判断是不是双格式。
- 用户说"我先看过浏览页、没有角标才截的图"或断言某些就是单格式，视为已核实事实，直接接受；别用"信息页只显示当前一份"去给已否定的判断翻案。

## 根因：分开导入 = 两张单格式，一起导入 = 一张双格式
- 相机（GR III 等）拍 RAW+JPEG 时，卡上同编号存两个文件：`Rxxxxxxxx.JPG` + `Rxxxxxxxx.DNG`。
- 两个文件在**同一次导入操作里一起进库**，Photos 按相同 basename 配成一个 asset（主图 + RAW master），显示「JPEG + RAW」。
- 分两批导入（先导一批 DNG、JPG 早先就在库里）→ 两个独立 asset，各自显示单格式。数据没丢，只是没配对。
- `ZMEDIAGROUPUUID` 不是 JPG+DNG 的配对键（实测含 JPG+DNG 的同组数为 0），别往这个字段找配对关系。

## 只读诊断命令（在目标 photoslibrary 上验证可用）
库路径 `~/Pictures/<库名>.photoslibrary/database/Photos.sqlite`，统一加 `?mode=ro&immutable=1` 打开：
- 扩展名分布：`SELECT lower(substr(ZFILENAME, instr(ZFILENAME, char(46))+1)), COUNT(*) FROM ZASSET GROUP BY 1 ORDER BY 2 DESC;`
- 原始文件名在 `ZADDITIONALASSETATTRIBUTES.ZORIGINALFILENAME`，不在 `ZASSET.ZFILENAME`（后者是 Photos 重新生成的文件名）。JOIN 键：`ZASSET.ZADDITIONALATTRIBUTES = ZADDITIONALASSETATTRIBUTES.Z_PK`。
- 找某编号的两份：`... WHERE at.ZORIGINALFILENAME LIKE 'R0022766%' COLLATE NOCASE`（JPG 和 DNG 各一条即分开导入）。
- 同步状态：`ZCLOUDLOCALSTATE` 1=已同步、0=待传；`SELECT COUNT(*) FROM ZASSET WHERE ZCLOUDLOCALSTATE=0;` 为 0 即全部上云。
- AppleScript 用 `filename` 查得到（`every media item whose filename contains "..."`），用 `name` 查不到——一律用 filename。
- `media item` 可读属性含 `filename`、`id`、`width`、`height`、`date`、`favorite` 等，够定位。

## 硬约束：iCloud 照片库里 AppleScript 删/导都被挡
- 开了 iCloud 照片后：AppleScript `delete` 媒体项报 `AppleEvent处理程序失败 (-10000)`，`import` 返回 0 项；而 `count`/`get` 读取正常。
- 所以"删掉两张单格式 + 同名 JPG/DNG 一起重导配对"这条修复路子**无法用脚本自动化**。真要重配只能在本机照片 App 里手动（选中删除 → 从卡上把 JPG+DNG 一起拖入），量大且触发重新上传一轮；不要当成已验证的可行修复向用户承诺，先讲清数据都在、只是显示问题，再问用户要不要为角标折腾。
- 任何改库前先备份：`sqlite3 "file:$DB?mode=ro" ".backup $BK"`（新库约 166M，秒级完成）。
- GUI 通道可用：`osascript` 能读到 Photos 菜单栏（Apple/照片/文件/编辑/图像/显示/窗口/帮助），必要时走 System Events 点菜单；但批量重配不现实。

## 现场只读核对上传完成度（报"传完了"前必做）
别只看 DSH/会话自报。交叉核对三类证据：库里 `ZCLOUDLOCALSTATE=0` 计数为 0；DSH 会话末轮有 `turn/end` 且汇报"主目标已达成"；卡上原始 DNG 原件仍在（一张没删）。磁盘空间由 macOS「优化存储」后台缓慢回收，属正常收尾，不用手动干预。
