# iCloud「桌面与文稿」同步：判定与处置

## 判定

三个信号同时出现，就是桌面被 iCloud 托管了：

```
ls -1 ~/Desktop                      # 返回空，或者只有零星几项
du -sh ~/Desktop                     # 只有几百 K
ls -a ~/Desktop | grep -c icloud     # 却有 20 个 .某文件名.icloud
defaults read com.apple.finder FXICloudDriveDesktop   # 1
```

`.<完整原名>.icloud` 是未下载占位符，每个 142–214 字节。**裸 `ls` 不显示以点开头的条目**，所以看着像“桌面已经清空了”，实际上文件全在云端。用户截图里 Finder 显示一堆 mp3 并标着「在 iCloud 中」，也是这个状态。

判定口诀：**本地小、条目多、名字带点带 icloud**，就是占位符，不是空目录。

## 同步 active 时不要搬

把 `.x.icloud` 移到归档目录，20 秒后桌面又出现同样 20 个占位符——不是 `mv` 失败，是 iCloud 从云端把托管关系重新下发。搬到哪都会被拉回，形成“搬一次回来一次”的循环。

**正确顺序：先断开托pipe（用户点 GUI），再搬文件。** 顺序反了就白干。

## 为什么命令行关不掉（别再花时间试）

四条路都走过，都不行，原因是这个开关在 iCloud 账号服务层（ACAccountStore），不在用户可写的 plist 里：

| 尝试 | 结果 |
|---|---|
| `defaults write com.apple.finder FXICloudDriveDesktop -bool false` | 值能写成 0，但 `MobileMeAccounts.plist` 里 `com.apple.Dataclass.CloudDesktop` 仍是 `status = active`，占位符照旧下发 |
| 用 plistlib 把 `MobileMeAccounts` 的 `Enabled` 改成 False | 被系统立刻覆盖回原值 |
| `killall bird` / `killall cfprefsd` 重启守护重读配置 | 状态不变 |
| `osascript` 让 System Events 点开关 | `-1728 不允许辅助访问`——sshd 派生的会话没有「辅助功能」权限 |

注意写入顺序的细节：`defaults write` 之后 `killall Finder` 会让旧值回写，必须**先 `killall Finder` 再 write 再 `killall cfprefsd`**，值才立得住（`FXICloudDriveDesktop` 能读到 0）。但即使读数是 0，占位符仍然会下发——所以这个读数不能当作“已关闭”的证据。

## 唯一的关闭路径（让用户点一次）

系统偏好设置 → Apple ID → iCloud → 云盘右边「选项…」→ 取消勾选「桌面与文稿文件夹」→ 储存

说完就停手，不要替他点，也不要在没关的情况下继续搬。

## 顺带：能截图，但点不了

`ssh mac 'screencapture -x /tmp/s.png'` 在 sshd 会话里是**可用**的（能拿到 4–5MB 的整屏 PNG），适合核对“窗口到底开没开、用户说的是哪个界面”。但 `System Events` 的 UI 点击需要辅助功能授权，拿不到。

屏幕上的设置窗口可能不在当前 Space，`open "x-apple.systempreferences:com.apple.preference.icloud"` 之后截图若还是纯壁纸，说明窗口在另一个桌面空间，只能让用户自己切过去。

## 关闭之后：文件迁到哪

用户在 GUI 取消勾选后，本地 `~/Desktop` 变成真空目录（只剩 `.localized`、`.DS_Store`），桌面上的占位符同时消失——**这不代表文件没了**。原内容迁到 `~/Library/Mobile Documents/com~apple~CloudDocs/Desktop/`，仍是隐藏占位符。

排查顺序（`ls -1` 全程看不到它们，不能拿它下结论）：

```
ls -a "$HOME/Library/Mobile Documents/com~apple~CloudDocs/Desktop"
mdfind -name "某个关键词"      # Spotlight 能直接吐出 .某名.icloud 的完整路径
```

搬走前必须逐个 `brctl download "<逻辑名>"`（不带前导点和 `.icloud`），等 `ls -lh` 出现真实字节数再 `mv`。直接搬占位符会让目标目录变成 0 字节空壳，看起来像把文件删了。

