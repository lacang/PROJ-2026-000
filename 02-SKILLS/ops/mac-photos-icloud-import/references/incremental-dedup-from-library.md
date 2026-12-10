# 按照片库真实内容做增量去重

seen 文件去重只在「脚本从头到尾管过所有导入」时成立。一旦照片经别的途径进过库、脚本换过版本、或 seen 被清，seen 就会与库脱节（实测 seen 为 0 字节而库里已有近两千张），照 seen 导会重复导入、占双倍空间。判真增量一律读照片库。

## 用哪个库文件

照片库目录 `~/Pictures/Photos Library.photoslibrary/database/` 下有两个容易混的库：

- `photos.db` 是旧格式，查 `RKMaster` 会报 `no such table`。别在这里浪费轮次。
- `Photos.sqlite` 才是真库。只读打开，不锁库、不干扰正在运行的 Photos：

```python
con = sqlite3.connect("file:" + p + "?mode=ro&immutable=1", uri=True)
```

## 文件名分散在两张表，必须取并集

- `select ZFILENAME from ZASSET where ZFILENAME is not null` —— 库内文件名，导入后常被改成 UUID 名（如 `2B3E90D8-....jpeg`），单用它对不上卡上的原文件名。
- `select ZORIGINALFILENAME from ZADDITIONALASSETATTRIBUTES where ZORIGINALFILENAME is not null` —— 相机原始文件名（如 `R0022521.JPG`），这才是和卡上 `basename` 对应的字段。

**取两者并集再去重**：只用 `ZFILENAME` 会把已导入的误判成缺失（实测 therefore 4307 张全判缺失，实际只缺 2363 张）。比对用卡上文件的 `os.path.basename(f)`。

```python
allname = set(ZFILENAME 列) | set(ZORIGINALFILENAME 列)
missing = [f for f in card_files if os.path.basename(f) not in allname]
```

## 导入前先分层算账

对 missing 按扩展名分组统计张数和总字节：

- JPG/JPEG：`f.lower().endswith(('.jpg','.jpeg'))`
- RAW：`('.dng','.raf','.nef','.cr2','.cr3','.arw','.orf','.rw2','.pef','.srw','.3fr','.x3f')`

与 `df` 可用空间对比。先导装得下的 JPG；RAW 按单文件大小从小到大排序分批导，每批前用 `df -g` 查剩余空间，扣掉安全线（默认 8G）后按可容纳量动态缩小批次，触及安全线就停并汇总已导张数。**不要中途爆盘，也不要把空间不够的选择题甩给用户**：卡上原始 RAW 一律不删，导不满时如实报差额并说明唯一出路（外接盘／大容量 iCloud 优化存储）。

## 批量导入：分批 + 后台 + 日志

完整可直接复制的脚本见 `scripts/gr_autosync_library.py`——按库真增量、JPG/RAW 分层、磁盘守卫、完成弹窗都接好了，复制改几行参数即可，别手搓解析逻辑再踩列位坑。

一批 40 张拼成 `POSIX file "路径"` 列表，一条 osascript 导入并直接 add 进相册：

```python
script = 'tell application "Photos"\n set al to album "RICOH GR3"\n import {%s} into al\nend tell' % posix_list
subprocess.run(["osascript", "-e", script], timeout=300)
```

- 相册名用库里查到的真实名字，别用口头名（见 SKILL.md 组件 B）。
- 批量导入耗时数分钟，写成 python 脚本放 Mac 上后台跑（`nohup python3 ~/.gr_import_xxx.py >日志 2>&1 &`），主会话不要空等。传脚本优先用 base64 管道（`echo <b64> | base64 -D > ~/.script.py`）——反向隧道下 `scp` 常在 Photos 繁忙时 connection reset，base64 管道更稳（见 `mac-remote-file-curation`）。
- **JPG 与 RAW 不能并发导**：Photos 的 AppleScript import 并发会卡死。RAW 脚本开头先轮询 `pgrep -f gr_import_jpg`，等 JPG 批次全部结束再启动。
- 每批成功追加日志，失败记录 stderr 继续下一批，最后汇总成功数。
