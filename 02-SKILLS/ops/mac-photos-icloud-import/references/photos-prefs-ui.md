# 照片 App 内偏好设置的 UI 自动化（读/切 iCloud 优化开关）

在较新的 macOS + Photos 上，iCloud 照片开关与「优化Mac储存空间 / 将原片下载到此Mac」已经移进**照片 App 自己的偏好设置**，不在「系统设置 → Apple ID」里。需要在 ssh 反向隧道下用 osascript 读状态或切换时走这套。

## 打开偏好设置窗口

只有这条可靠；`keystroke "," using command down` 实测打不开（窗口 title/控件读出来全是 missing value）：

```applescript
tell application "Photos" to activate
delay 1
tell application "System Events" to tell process "Photos"
  click menu item "偏好设置…" of menu 1 of menu bar item 2 of menu bar 1
  delay 2
end tell
```

`menu bar item 2` 是「照片」菜单；先 `get name of every menu bar item of menu bar 1` 确认位置。菜单项里叫「偏好设置…」，不是「设置」。

`open "x-apple.systempreferences:com.apple.AppleID-Settings-Sync.extension"` 实测不会把系统设置拉到前台（Edge 仍 frontmost），别用。

## 读 / 切 iCloud 页开关

偏好设置窗口工具栏有两个按钮：「通用」「iCloud」。控件不在 window 直接层，嵌在嵌套 group 里：

```applescript
tell application "System Events" to tell process "Photos"
  set w to window 1
  click button "iCloud" of toolbar 1 of w
  delay 2
  set g to group 1 of w          -- iCloud 页内容在 group 1
  repeat with g2 in groups of g  -- 再下一层
    -- checkboxes: "iCloud照片"、"共享相簿"
    -- radio buttons: "将原片下载到此Mac"、"优化Mac储存空间"
    repeat with rb in radio buttons of g2
      -- (name of rb as text) 与 (value of rb as text) 读状态
    end repeat
  end repeat
end tell
```

- 状态读法：`value` 为 "1"/"0"。实测「优化Mac储存空间」=1、「将原片下载到此Mac」=0。
- 切换就是 `click rb`；切完回读一次 `value` 确认。
- 一次性读全用脚本文件（base64 写到 `/tmp/x.scpt` 再 `osascript`），别内联长 AppleScript——内联多重 `-e` 极易 `-2740` 语法错。

### 精确路径、tab 切换、与定位控件（实测，别用遍历+中文名）

- 偏好设置窗口标题随 tab 变：在「通用」页叫 `window "通用"`，在 iCloud 页叫 `window "iCloud"`；从菜单打开时落在「通用」页。
- 切到 iCloud 页：`click button 2 of toolbar 1 of w`（button 1=通用、button 2=iCloud）；`keystroke "2" using command down` 实测不切 tab。
- iCloud照片开关的精确路径：`checkbox 1 of group 1 of group 1 of window "iCloud"`（checkbox 1=「iCloud照片」，checkbox 2=「共享相簿」）。用这个位置路径，别写 `click checkbox "iCloud照片" of window "iCloud"`——checkbox 不在窗口直接层，报 `-1728`。
- **关「iCloud照片」不需要 Apple ID 密码、也不弹确认框**（实测点完值 1→0，找不到任何 sheet/button）；只有重新打开才需要密码授权框（见主 SKILL.md）。为排查临时关一下安全可逆，但做完务必点回去恢复原状。
- 「照片」菜单（`menu bar item 2`）里「偏好设置…」是 `menu item 3`；`click menu item 4` 点不到（那是分隔线）、会静默不开窗。按名字 `menu item "偏好设置…"` 最稳。
- 偏好设置窗口是 toggle：菜单项在已打开时会把它关掉，先 `get name of every window` 看在不在再决定点不点。
- **用 base64 经 ssh 喂给 osascript 的脚本，中文字符串相等比较不可靠**：`(name of e as text) is "iCloud照片"` 匹配不上（打印出来明明是这几个字），`(class of e as text) is "checkbox"` 也出现过匹配失败，而直接 `return`/打印该名字正常。定位控件一律用位置/序号，别用中文名或 `class ... is` 做条件。`entire contents` 遍历慢（实测 34 秒）且偶发返回 0 元素，逐层位置访问又快又稳。
- AppleScript 变量名别用 `before`——保留字，`set before to ...` 报 `-2741` 语法错。

## osascript / AppleScript 坑

- 变量名别用 `st`——AppleScript 保留字，`repeat with st in ...` 报 `-2741`。用 `tx` 之类。
- window 的 `name` 可能是 missing value，`set r to r & (name of w as text)` 会报 `-1700` 无法转 text——读状态别拼窗口标题。
- 从 AppleScript 返回一组媒体项 ID 让 Python 处理时，**别 `return` 列表再用逗号 split**：media item 的描述本身含逗号（如 `media item id "X" of album id "Y"`），split(",") 会炸出上千万个假 ID。让 AppleScript 用 `& (id of m) & linefeed` 拼成换行分隔字符串，Python 用 `splitlines()` 解析。
- 从相册批量删媒体项：`delete {item1, item2, ...}` 报 `261:271` 执行错误；逐个 `delete (media item id mid)` 在本机也失败（Photos 的 delete 一贯不可靠，见主 SKILL.md）。别指望靠 AppleScript 批量撤掉误导入项。
