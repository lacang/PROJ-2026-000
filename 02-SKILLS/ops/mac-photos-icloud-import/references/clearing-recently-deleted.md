# 清空照片「最近删除」（永久删除）

用于误删或手动整理后「最近删除」堆积大量照片、需要永久清空。典型触发：照片"变少"其实是进了最近删除、用户要求清空、源头已在卡上。

## 为什么不能用脚本
「最近删除」是系统智能相簿（smart album），`tell application "Photos" to get name of every album` 列不出来，AppleScript 按 album 操作不到。只能走 GUI 菜单。

## 第一步：核源头 + 留底（用户硬要求）
用户口径「源头都在卡里，卡里没少就行了」——清空前先核对卡上源文件齐、并把要删的名字导出留底，再动手。
- 导出 trash 文件名留底：查库 `SELECT ZORIGINALFILENAME FROM ZADDITIONALASSETATTRIBUTES ...`（trash 资产）写到用户目录如 `~/trash_backup_names.txt`；trash 数用 `SELECT COUNT(*) FROM ZASSET WHERE ZTRASHEDSTATE=1;`。
- 按 basename 编号与卡上 `/Volumes/*/DCIM/*` 比对：
  ```python
  card = {os.path.basename(f).split('.')[0] for f in glob.glob('/Volumes/*/DCIM/*/*')}
  trash_ids = {n.split('.')[0] for n in open('~/trash_backup_names.txt').read().split()}
  missing = trash_ids - card
  ```
- 实测经验：trash 张数远多于独立编号（多张常是同编号的 JPG+DNG）；卡上找不到的多是 `img_` 开头、非 `R002xxxx` 相机编号的别的应用导出图，库里也无原片——单独列出来跟用户讲清，别混进"源头在卡上"的结论里。核对完用户认可即可清。

## 第二步：GUI 清空（走菜单，别点自绘按钮）
```bash
osascript -e 'tell application "Photos" to activate'
osascript -e 'tell application "System Events" to tell process "Photos" to click menu item "清除已删除项目" of menu 1 of menu bar item "照片" of menu bar 1'
```
- **别点「全部删除」/「恢复」**：Photos 这类自绘按钮 System Events `click` 返回 "clicked 全部删除" 却根本不触发（截图才看得出没弹确认框）；「编辑→全选」+ `key code 51` 这类合成键盘也不落到 Photos 窗口。
- 菜单命令弹确认框「您确定要永久删除 N 张照片吗？您不能撤销此操作。」，按钮「取消」「删除」。
- 点确认框里的「删除」——这是系统标准按钮，响应合成点击：
  ```python
  s='''tell application "System Events"
   tell process "Photos"
    repeat with e in (entire contents of window 1)
     try
      if (role of e) is "AXButton" and (name of e) is "删除" then
       click e
       return "clicked 删除"
      end if
     end try
    end repeat
   end tell
  end tell'''
  subprocess.run(["osascript", "-e", s], capture_output=True, text=True, timeout=40)
  ```

## 第三步：等异步删除跑完再复核
删除是异步分批的，点完第一次查往往只删一部分（实测 5061→3661→隔几十秒→0），别以为没生效就重复点。看到「正在清除已删除项目」进度条就等，隔几十秒查一次。
- 验证：`SELECT ZTRASHEDSTATE,COUNT(*) FROM ZASSET GROUP BY 1;` → 清空完成只剩 `[(0, N)]`（ZTRASHEDSTATE=1 归零）。
- 总资产相应减少、能对上删除数（实测 23716→18655，减 5061）。
- 磁盘：清的是已删记录，物理空间释放有限；原始 RAW 之前已进库，别指望靠清空 trash 大幅回血空间。
