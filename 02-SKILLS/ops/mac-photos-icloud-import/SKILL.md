---
name: mac-photos-icloud-import
description: Use when 要把相机卡照片自动增量导入 Mac 照片并进 iCloud 相册。
version: 1.1.0
author: 大骚鱼
license: 自用
metadata:
  hermes:
    tags: [mac, photos, icloud, launchagent, applescript, photo-import]
    related_skills: [mac-remote-file-curation]
---

# Mac 照片自动导入与 iCloud 相册

## When to Use（何时用）
用户想把相机卡插进 Mac 后自动、增量地把新照片导进「照片」并进入 iCloud 相册，不想占手机、不想手动点导入。也用于判断一台 Mac 的 iCloud 照片到底开没开、评估开了会不会撑爆磁盘。用户说「我手机相册里多了一大堆 X / 你去我 iCloud 看看 / 你能看见吗」时，也走本技能的「远端翻看 iCloud 相册」一节。这台 Mac 是经 ssh 反向隧道操作的执行端，系统 macOS 12、Photos 7；iCloud 空间清理转 `mac-remote-file-curation`。

## 先分清两个组件，别混成一件事
- 组件 A「iCloud 照片同步」：双向、全量、不可逆，开了会把云端所有照片和视频拉到 Mac。高风险，需 Apple ID 密码（用户已授权代填）。开前必须核对登录账号是不是目标 iCloud（见下）。
- 组件 B「本地自动导入管道」：纯本地、可逆、可控，卡插进去自动导进照片库。先搭这个。

用户说“打开吧、开始弄”时，先搭组件 B 并验证，再动组件 A。本用户已明确把整台电脑和全部密码交出来，不要求“本人在场”“给你点击路径自己点”——别拿这个当理由拖着不做。真正该停的是事实性障碍（见组件 A 的账号核对、磁盘余量），不是“人不在场”。

## 判明 iCloud 照片状态（只读，动手前必做）
库路径先 glob 确认再查，别硬编码：`ls -d ~/Pictures/*.photoslibrary`。实测活动库是 `~/Pictures/Photos Library 2026.photoslibrary`（带年份后缀），旧的 `~/Pictures/Photos Library.photoslibrary` 已缩到 0B 空壳——照旧路径查会得到空库的错误结论。下面所有 SQL 都针对确认后的活动库 `database/Photos.sqlite`：
- `select count(*) from ZASSET;` 本地资产数。
- `select count(*) from ZCLOUDMASTER;` 云端主纪录数；为 0 且本地资产数远小于云端总张数，说明 iCloud 照片没开。
- **判断"照片到底上没上云、上了多少"用 `ZASSET.ZCLOUDASSETGUID is not null` 计数**（实测 24573 张里 24572 张带 GUID＝已上传，只剩 1 张没传），比只看 `ZCLOUDMASTER` 精确；这个数字决定本地原件能不能安全移除。
- 另一端在 iPhone「设置 → Apple ID → iCloud → 照片」看云端总张数，两边一比就知道差多少没下来。
- `df -g / | tail -1` 看可用空间。

把“本地少、云端多、磁盘紧”的结论明确告诉用户，再谈开不开。

## 组件 A：开 iCloud 照片
0. **先核对登录的 Apple ID 是不是目标账号——开同步前的硬门槛，但判据要准。** 以头像下的邮箱为权威标识跟用户描述比对；iCloud 页的储存总量（如“5 GB 中的 4.4 GB 已使用”或“2 TB（267.52 GB 可用）”）只作参考，它是会缓存的显示值——实测同一账号先显示 5 GB、重进面板后变成 2 TB。看到储存量对不上先别急着判“登错号”：重新进面板或截图复核一次，邮箱一致就按同一账号继续，用户比面板更清楚自己是哪个号。只有邮箱确实不是目标账号才是硬停、请用户切换——在错误的号上开同步会把照片塞进错地方、白占空间，还把本地库牵到错的云端。
1. 确认磁盘余量；紧张就先清视频/截屏（见 `mac-remote-file-curation` 的“iCloud 照片与储存”一节）。
2. 一定选「优化 Mac 储存空间」，绝不选「下载并保留原图」——后者把全尺寸原图全拉下来，十几 G 瞬间见底。注意区分：iCloud 页底部那个「优化 Mac 储存空间」是管 iCloud 云盘的，照片的优化选项在勾选“照片”后单独出现。
3. 打开面板用 `osascript -e 'tell application "System Preferences" to reveal pane "com.apple.preferences.AppleIDPrefPane"'`——macOS 12 上实测能正确落在 Apple ID 页；`open "x-apple.systempreferences:com.apple.AppleID-Settings.extension"` 会跳错到「通知与专注模式」。
4. 切侧栏子页：`set selected of row 6 of table 1 of scroll area 1 of window 1 to true`（iCloud 通常是第 6 行）有效；`click UI element "iCloud" of row 6 ...` 返回 missing value 且不切页。行号先 `get name of every UI element of table 1 of scroll area 1 of window 1` 确认。
5. 读页面状态：`get value of every static text of window 1` 常返回空（文字嵌在深层 group）；用 `get entire contents of window 1` 找元素，或直接 `screencapture -x /tmp/s.png` 拉回本地用 vision_analyze 读——后者最稳，账号、储存量、各开关勾选状态一眼全有。
6. 本用户已授权自己输密码、自己点：账号核对没问题就直接点，不必给点击路径让用户自己来。点完截图读回确认落在哪页、勾没勾上。
7. 别碰「关闭并删除照片」那个红字按钮——那会关掉所有设备的 iCloud 照片并启动 30 天倒计时。

### 点开关后的密码授权框：唯一真正该停的硬边界
点“照片”复选框会弹 macOS 系统授权框（“iCloud 偏好设置想要更改您的帐户。键入密码以允许。”）。结构：`sheet 1 of window "Apple ID"` 里 UI element 4=“好”、5=“取消”、9=密码安全框。

这个框的 SecureTextField 不接受脚本可靠输入——实测 AX `set value` 读回长度与屏幕圆点数对不上、`set focused` 返回 false、`keystroke` 会丢字符甚至屏幕显示 0 圆点、`click` 密码框返回 missing value。**别把 `value of` 安全框的读回当成输入成功的证据**，一律截图 + vision_analyze 数圆点核对。

因此输入尝试要有上限（两三轮，以截图核对为准）：输不对就停手、点“取消”收拾现场（确认 sheet 数=0、照片值仍为 0），把“点一次开关+输一次密码”交给用户本人。这不是“等人到场”式拖延——本用户已授权代输，但系统安全框是真绕不过去的事实障碍；继续盲试只会浪费轮次、还可能累积输错触发 Apple ID 锁定。交回时说清其他都就绪、只差这一下。

## 组件 B：本地自动导入管道
三个零件：扫描脚本 + LaunchAgent 定时守候 + 去重记录。模板见 `scripts/gr_autosync.sh` 和 `scripts/com.dashao.grautosync.plist`（路径里的用户名按实际改）。

步骤：
1. 脚本放 `~/.gr_autosync.sh`（chmod +x），plist 放 `~/Library/LaunchAgents/com.dashao.grautosync.plist`。
2. `launchctl load ~/Library/LaunchAgents/com.dashao.grautosync.plist` 加载。
   - **脚本语言必须与 plist 的 `ProgramArguments` 解释器一致**：把 `.sh` 换成 python3 脚本后，plist 里若还写 `/bin/bash`，会用 shell 去解释 python，每轮静默报语法错、一张不导。换脚本语言时同步把 plist 的 `/bin/bash` 改成 `/usr/bin/python3`。
   - **`launchctl list | grep <label>` 有条目 ≠ 脚本真跑过**：脚本每轮崩掉时它照样列出（PID 位显示 `-`）。判活看日志尾部有没有本轮新时间戳的业务行（「本轮开始」「卡未挂载」「真缺 N 张」），别只凭 label 就说守护在干活。
   - **改 plist 用 python3 的 `plistlib` 读写，别用 `sed` 替换**：XML 里的 `<string>` 尖括号经 shell 会被当重定向吃掉，sed 静默不生效；plistlib load→改 `ProgramArguments`→dump 才可靠。
3. 脚本每轮扫 `/Volumes/*/DCIM/*` 和 `/Volumes/*/DCIM`。白名单按用户明确要求来：本用户要「JPG 和 RAW 都导」，收 JPG/JPEG + RAW（DNG/RAF/NEF/CR2/CR3/ARW/ORF/RW2/PEF/SRW/3FR/X3F，大小写都匹配），按「文件名|大小」去重到 `~/.gr_autosync_seen`，只把新文件用 `osascript` 批量 import 进照片库。
- **用户质疑「RAW 是不是就是 DNG」时用卡上文件清单回答，别空口断言、也别把他的常识当错误纠正**：跑 `find /Volumes/*/DCIM -type f | sed 's/.*\.//' | tr '[:upper:]' '[:lower:]' | sort | uniq -c | sort -rn`，实测 GR3 卡上只有 jpg 和 dng，没有 RAF。RAW 是拍摄格式类别、DNG 是理光存盘的容器格式，一回事两种说法；用户说「理光能拍 RAW」是对的，要解释成「它的 RAW 存成 .dng 文件」，不要说「理光不能拍 RAW」。
   - **相册名以照片库里的真实名字为准，绝不用用户口头说的名字，也绝不凭口头名新建相册。** 用户说「理光 GR3」，库里真实相册名是 `RICOH GR3`（英文＋空格，已上万张）；按口头名 `make new album` 会新建一个错相册，照片散到两处，直接违反「只进一个固定相册」。动手前先 `osascript -e 'tell application "Photos" to get name of every album'` 列全，取与口头名对应的真实名字（大小写、中英文不一致时一律以库里为准；拿不准就把列出来的名字给用户选）。只有库里确实没有对应相册时才新建，且用确定的真实名字。
   - 用一条多句 osascript：import 的返回值直接 add 进相册，别导完库再回头找照片 add：
     ```
     osascript \
       -e 'tell application "Photos"' \
       -e 'set al to album "RICOH GR3"' \
       -e 'set imgs to import {POSIX file "...", POSIX file "..."}' \
       -e 'add imgs to al' \
       -e 'end tell'
     ```
   - **「真增量」必须按照片库现有内容去重，不能只信 seen 文件。** seen 可能为空或与库脱节（别的途径导过、脚本换过、seen 被清）——照 seen 导会把库里已有的照片重复导入、占双倍空间。去重算法与分批导入见 `references/incremental-dedup-from-library.md`。
4. 内置磁盘守卫：可用空间低于阈值（默认 8G）就跳过本轮并发通知，绝不在磁盘紧张时继续导入。**卡总量可能远大于可用空间（实测 83.5G 卡 vs 37G 可用）**：导入前按扩展名分别统计 JPG 与 RAW 的张数和字节数。先导装得下的 JPG，再把 RAW 按文件大小从小到大分批导，每批前查剩余空间、低于安全线就停，绝不中途爆盘失败。卡总量远超可用空间、原始 RAW 物理上装不全时的腾空间清单、`df -g` 取列坑，见 `references/disk-constrained-import.md`。**别把「腾空间／只导部分／这次不导」的选择题甩给用户**——用户明确要「RAW 肯定要导进去，怎么导自己想办法」：自己定分批与安全线，卡上原始 RAW 一张不删（那是原始备份），能导多少导多少，最后如实报出物理上装不全的差额和出路（外接盘／大容量 iCloud 优化存储），而不是先让他拍板。
   - **绝不拿转换件冒充 RAW 原件**：用户要「RAW 导进去」= 要 DNG 原件本身。试过把剩余 RAW 转 HEIC 塞进相册（转换只是绕空间、不增原件），被明确否决：原话「不是你把它转成 HEIC 了，那我不是让你给我存这个 RAW 格式的原件吗？」——这是糊弄。原件事先分批导、按安全线停；真装不下就停在那儿如实报差额，**别再把「接移动硬盘」「删库里旧照片」当出路抛给用户**——用户已明确不外接硬盘、旧照片可上云但不能删，再列这两条等于没听、会招火。本用户有 2T iCloud，出路走云；把差额和现状讲清楚，别自己换格式、别自己删用户照片、别甩选择题。见 `references/disk-constrained-import.md`。
5. `StartInterval` 设 120 秒、`RunAtLoad` 为 true。不用 WatchPaths 监听卷挂载——定时轮询足够且更稳。

导入语法：`osascript -e 'tell application "Photos" to import {POSIX file "...", POSIX file "..."}'`，返回 media item id 即成功。

## 验证（关键：别污染真实照片库）
- 验证 import 能力：`screencapture -x /tmp/gr_test.png` 造一张，导进去前后查 `ZASSET` 计数 +1 即通。但 Photos 的 AppleScript `delete` 报 -10000 删不掉，测试图会永久留在库里——这步最多做一次，别反复造。
- 验证发现+去重逻辑：测试卡造在用户目录（如 `~/Pictures/TESTCARD/DCIM/100RICOH/`），复制一份脚本把 import 换成 echo，连续跑两轮。第一轮应发现新 JPG、跳过 DNG；第二轮应全判为“已导入过”、导 0 张。验证完删掉测试目录和脚本副本。
- **改扩展名白名单后要连 RAW 一起测**：用户可能要求 JPG 和 RAW 都导，白名单要覆盖 DNG/RAF/NEF/CR2/CR3/ARW/ORF/RW2/PEF/SRW/3FR/X3F 的大小写。测试卡里放 JPG+DNG+RAF+TXT，验证前三种被发现、TXT 被跳过。

## 导入完成后的收尾（报完成前必做，别凭日志就宣称搞定）
分批导完、准备报「完成」前，**重跑一次按库对账**（算法见 `references/incremental-dedup-from-library.md`）：用 `ZFILENAME ∪ ZORIGINALFILENAME` 与卡上文件名比对，确认「真缺（卡有库无）=0」；再分开报三个数——相册 RICOH GR3 总数、卡上 DNG 原件仍在（一张没删）、云端已带 GUID 的张数与待上传数（`cloudphotod` 在跑就会自动补传）。日志里「N/N 成功」只是脚本自报，只有对账「真缺=0」才是导入真的完成。别把「导入完成」和「云端传完」混为一谈，前者对账确认，后者看 GUID 计数。

**每个终态都要弹窗，这是用户的硬性要求**：用户明确要「传完了给我一个弹窗」。脚本在成功、部分成功、卡未挂载跳过、磁盘不足跳过、异常这几个出口都发 `osascript -e 'display notification "文案" with title "大骚鱼守卫" sound name "Glass"'`，文案带已导张数或跳过原因。只写日志不算交付——用户不会去翻日志。装好后先手动发一条测试通知让用户确认看得见，再交活。

## JPEG + RAW 双格式判断（诊断口径）
判断某张是不是真双格式，只看 iPhone「照片」浏览页有没有「JPEG + RAW」角标；信息/详情页只显示当前选中的那一份的格式，显示 JPEG 或 RAW 单种都正常，不能据此判断。相机拍 RAW+JPEG 时卡上同一编号有两个文件（如 `Rxxxxxxxx.JPG` + `Rxxxxxxxx.DNG`），同一次导入一起进库才会配成一个 asset，分开导入就变成两张各自单格式——数据没丢，只是没配对。完整诊断命令、库表字段、iCloud 库删/导被挡的硬约束见 `references/raw-jpeg-pairing-diagnosis.md`。
- 用户说自己先看过角标才截的图、或断言那些就是单格式，这是他已核实的事实，直接接受并给结论；被纠正时清晰认一次就停，别再拿"信息页看不出来"那套给已被否定的判断翻案，反复横跳会招火。

## 清空「最近删除」（永久删除）
误删或整理后照片进「最近删除」、用户要永久清空时用。这是系统智能相簿，`get name of every album` 列不出来，脚本操作不到，只能走 GUI。
- **清空前先核源头、留底**：用户硬要求「源头都在卡里，卡里没少就行了」。先导出 trash 文件名留底、按编号与卡上文件比对，确认源头齐了再清；`img_` 开头非相机编号的单列说明。
- **清空走菜单，别点自绘按钮**：Photos 的「全部删除」「恢复」是自绘按钮，System Events `click` 返回成功但不触发；合成键盘输入也不落到窗口。可靠路径是点菜单 `照片 → 清除已删除项目`，弹确认框后点其中的标准「删除」按钮。
- **异步分批，等跑完再复核**：第一次查常只删一部分，看到进度条就等，别重复点。验证 `SELECT ZTRASHEDSTATE,COUNT(*) FROM ZASSET GROUP BY 1` 只剩 `[(0, N)]`。
完整命令和 GUI 按钮坑见 `references/clearing-recently-deleted.md`。

## 远端翻看 iCloud 相册（只读，用户问「相册里多了什么 / 你能看见吗」）

1. **别去翻 `originals/` 找文件**：开了「优化 Mac 储存空间」的库本地原件只有零星几个，`Photos.sqlite` 里 `ZASSET.ZFILENAME` 是 UUID 名（`65ACA4ED-….png`），磁盘上根本没有这个文件；硬找会得出「看不到」的错误结论。
2. **看新不新查数据库**：`sqlite3 -readonly "$L/database/Photos.sqlite" "select date(ZADDEDDATE+978307200,'unixepoch','localtime') d, count(*) from ZASSET group by d order by d desc limit 6;"`（Cocoa 纪元 +978307200）。ALTER 表名/相册表结构各版本会变，`ZTITLE like '%关键词%'` 之类扩展查询报错就别纠缠，改走下面直接导出。
3. **拿真图用 Photos.app 的 AppleScript export**（走 iCloud 按需下载，能出图）：
   ```
   ssh mac 'mkdir -p /tmp/peek; osascript -e "tell application \"Photos\" to export {last media item, media item -2, media item -3} to POSIX file \"/tmp/peek\""'
   ```
   `export {media item 1, media item 2, last media item}` 一次可以给多张，文件名是库里原始名（`.jpeg`/`.mov`）；单批会跑十几秒到几十秒（要等 iCloud 拉），ssh 命令给 120–200 秒超时并 `sleep` 后 `ls` 确认，别以为卡死。想看「最新 N 张」用 `media item -1…-N` 倒序取更有意义。
4. **拉回容器再看，先缩图**：`scp 'mac:/tmp/peek/*.jpeg' $SCRATCH/peek/`。原图（1MB/3000px 级）直接丢 `vision_analyze` 会 `Request timed out`——先 PIL `thumbnail((900,900))` 另存再问；多张就拼一张 3 列缩略图 contact sheet（`paste` 进网格存 jpg）一次问完，省轮次也省 token。
5. 回答只说看到了什么（主体、是否同一系列、有无宝宝/宠物等用户问的点），没看清或用户指的「那堆」对不上就直说并问哪个相册；不要凭文件名/张数猜内容。

## 坑
- 要在照片 App 内读/切 iCloud 优化开关（`优化Mac储存空间` / `将原片下载到此Mac`），或要在 ssh 下自动化偏好设置窗口、从 AppleScript 传媒体项 ID 给 Python：见 `references/photos-prefs-ui.md`。这些开关在照片 App 自己的偏好设置里，不在系统设置。
- 别在 `/Volumes` 下 mkdir 造测试卡：普通用户对 `/Volumes` 根目录没有写权限，直接 Permission denied。测试卡造在用户自己的目录。
- 别用 `sudo -S` 管道喂密码：会被工具层当成爆破向量直接拦。测试根本不需要 root，绕开 sudo。
- 脚本里别用 `log` 当函数名或变量名：macOS 有 `/usr/bin/log`，未定义的 `log "..."` 会被当成系统 log 命令报 `Unknown subcommand`。用 `echo` 追加日志或另起名字。
- `grep -qF "$key" "$SEEN"` 在 SEEN 不存在时报 `No such file`；脚本开头先 `touch "$SEEN"`，或 grep 加 `2>/dev/null`。
- 去重键用「文件名|文件大小」，别只用文件名——换卡后同名文件会漏判。
- 改完 `~/.gr_autosync.sh` 必须 `launchctl unload` 再 `launchctl load` plist 才生效，光改文件守护进程还在跑旧脚本；随后 `launchctl list | grep grautosync` 确认在跑。
- 改完先 `bash ~/.gr_autosync.sh` 试运行，卡没插时应输出「无新照片」，确认改动没把脚本写坏；别拿真实插卡当第一次验证。
- **长批次后台导入期间主动报进度数字**：用户会反复问「是不是又卡死/又把自己整死了」。每次报当前已导张数/总数、磁盘可用、预计剩余批次，别只说「在跑」；`execute_code` 单次 sleep 不超过 300 秒，查完就报。空等或只回「在处理」会被当成死机。
- **「物理上塞不下」先清第三方缓存复核，别过早下结论**：实测可用 5G、缺口 27G 时看似无解，清微信 MessageTemp/Stickers + 浏览器/会议缓存后涨到 40G，全部导完。详见 `references/disk-constrained-import.md`。
- **造测试副本时，务必先确认 import 已被替换成 echo 再运行**（`grep -n 'osascript\|DRYRUN' 测试脚本`）。实测用 sed 替换失败时脚本仍走真实 import，把假图导进了真实照片库；Photos 的 delete 报 -10000 删不掉，最后只能退出 Photos、备份库、手动改数据库才清掉，白折腾。
- **假图真进了库的清理法**：退出 Photos → 备份 `~/Pictures/Photos Library.photoslibrary/database` → 用 python3 打开 Photos.sqlite，`con.create_function("NSCoreDataTriggerUpdateAffectedObjectValue", -1, noop)` 注册空函数绕过 56 个 Core Data 触发器 → 删 `ZASSET` 主记录，并删所有「列名含 asset 的 INTEGER 关系列」里指向该 Z_PK 的行（实测有 ZADDITIONALASSETATTRIBUTES / ZEXTENDEDATTRIBUTES / ZINTERNALRESOURCE）→ commit → 删 `originals/` 下对应原文件 → 重开 Photos 验证计数。sqlite3 CLI 直接删会报 `no such function: NSCoreDataTriggerUpdateAffectedObjectValue`，必须用 Python 注册函数。
- Photos 的导入项删不掉，开了 iCloud 照片后更彻底：`delete` 媒体项报 `AppleEvent处理程序失败 (-10000)`，`import` 直接返回 0 项，而读取/count 正常。别把测试图导进真实库指望事后清理，也别指望用脚本"删两张单格式+一起重导"来重配 RAW+JPEG——这条路被 iCloud 库挡死，只能本机照片 App 手动做。
- 别拿“等人到场”“给你点击路径自己点”当拖延借口：本用户已把机器和所有密码交出来，明确要求直接弄；账号核对通过就自己点。只有邮箱确实不符、磁盘会爆、或系统授权框的密码输不进去（见上）才是该停的理由。
- `get entire contents of window 1` 有时返回 0 个元素（窗口状态切换后 AX 树没刷新），别据此判断“读不到元素”。逐层 `UI element N of ...` 访问仍正常：iCloud 服务表在 `UI element 1 of window 1`（group）→ `UI element 13`（滚动区）→ `UI element 1`（表“iCloud服务”）；“照片”复选框是第 1 行 cell 里的第 1 个元素，逐层取到后 `perform action "AXPress"` 可稳定弹出授权框。
