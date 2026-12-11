---
name: mac-remote-file-curation
description: Use when cleaning or archiving a Mac's files over SSH.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [mac, ssh, cleanup, icloud, archive]
    related_skills: [mac-startup-recovery, server-disaster-recovery]
---

# Mac 远程文件整理与空间回收

## When to Use

用户要求“整理/清理我的电脑”“把文件归档到云端”“腾出磁盘空间”，且目标机器是通过 ssh（含反向隧道）操作的 Mac。也用于排查“明明有文件但读不到”（ TCC ）与“删不掉、Permission denied”（ root 所有）。

也用于判断这台 Mac 能不能装某个原生 App/桌面端（硬件与系统支持矩阵）。不适用于：机器开不了机（转 `mac-startup-recovery`）、只清缓存不归档（只需本文的“分类判据”一节）。

通过 ssh 反向隧道操作对方 Mac，把家目录清干净、有价值的归档到 iCloud、腾出磁盘。

## 开工前：确认能读到哪里

普通用户 + 未授权 TCC 时，`~/Desktop`、`~/Documents`、`~/Downloads` 一律返回 `Operation not permitted`。这不是文件不存在。

授权方式（macOS 12 起）：系统偏好设置 → 安全性与隐私 → 隐私 → 完全磁盘访问权限 → `+` → `Shift+Cmd+G` 粘贴

```
/usr/libexec/sshd-keygen-wrapper
```

加完勾选。**新会话不一定立刻生效，旧 ssh 连接会继续继承旧权限**——先跑一次 `ls ~/Desktop` 验证再动手，别在没权限时就开始 `du` 统计（会得出空的错误结论）。

## 盘点顺序

1. `du -sh ~/* | sort -rh | head -15` 找大户，再看每个大户内部：`du -sh ~/Desktop/* | sort -rh`。
2. `find ~/Desktop ~/Documents ~/Downloads -type f -size +50M` 抓大文件。
3. 名字看不懂的目录用 `ls` 看一眼内容再判，不要按目录名猜。

## 磁盘账对不上：先排挂载点假象，再认系统数据

用户质疑「照片才占 12G，盘怎么满了」时，`du` 逐目录加总会和 `df`/APFS 报表差几十 G，两个原因，别混：

- **外接卷挂载点造成假的巨型目录**：`du -sh /System/Volumes/Data/*` 会把挂进来的外接卡（`exfat`、`/Volumes/Untitled`）整个算进宿主目录，冒出一个「84G 的黑洞」。排查一律加 `-x` 不跨文件系统：`du -shx /System/Volumes/Data/* | sort -rh | head`，这样挂载卷被跳过、只剩真实占用。看到某个目录大得离谱，先 `mount | grep /Volumes` 确认不是挂进来的盘再下结论，别把外接卡当系统垃圾去清。
- **剩下的差额是 macOS「系统数据」(Purgeable)**：APFS 容器占用（diskutil info 的 Capacity Consumed）减掉各卷可见目录之和，常差几十 G，这是系统缓存/日志/备份/未回收碎片，macOS 单列为「系统数据」、不让人直接删。它是「为什么剩几 G」的真实答案，但手动清不干净——告知用户靠重启让系统回收，或系统设置→储存空间的优化建议，别为凑账去手删系统目录，也别把它算成照片。向用户报账时明确分开「可见文件约 X G」和「系统数据约 Y G」，不要含糊成一句「系统占了」。

## 腾空间实操三坑

- **移到废纸篓不等于释放空间**：`mv ... ~/.Trash/` 后 `df` 纹丝不动，必须 `osascript -e 'tell application "Finder" to empty trash'` 清空才回血。清前 `du -sh ~/.Trash` 看量、清后 `df` 复核，别把「移走了」报成「腾出了」。
- **zsh 通配符无匹配会中断整条命令**：ssh 默认 zsh，`for d in .../Caches/*` 一个都没匹配上时报 `no matches found` 直接退出，后面的清理和统计全不执行。脚本开头加 `setopt NULL_GLOB`，或改用 `find ... -exec rm -rf {} +`。
- **`df -g` 取整数看不出小额变化**：1.6G→1.8G 都显示 `1G`，验证清缓存效果用 `df -h "$HOME" | tail -1` 读精确值。

## 分类判据（这是判断的核心，不是可选建议）

| 类别 | 处置 |
|---|---|
| 可再下载：`.dmg`/安装包、`cmake`/`ffmpeg` 源码与二进制、旧 Homebrew 备份、已装过的 app 包 | 删 |
| 可再生成：`~/Movies/JianyingPro/User Data/Cache`、`Log`、浏览器与 app 的 `Cache`、Tor `UpdateInfo`（更新包残留） | 删 |
| 不可再生：照片 `DCIM`、录音、视频素材、后期工程、简历、工资条/授权书/诉求证据、会议录屏 | 归档，删前必须确认云端已同步 |
| 个人库：`Obsidian Vault`、正在用的工程目录 | 原地不动 |

剪映只清 `User Data/Cache` 与 `User Data/Log`，**`User Data/Projects` 是草稿，绝对不能碰**。动之前先 `pgrep -x JianyingPro`，在跑就不清。

删文件删可重下的，不可再生的先归档再删——顺序反了就是事故。

## 隐藏目录当缓存删之前，先认里面是什么（曾造成事故）

按目录名或“看起来像缓存”删隐藏 dot-dir 会出事。腾空间到目标值附近时，宁可停下来问用户，也不要往没分类过的隐藏目录里扩删。

- `~/.local-node20` 之类是 **Node 运行时 + 全局 npm 包**（Codex CLI 就装在这里），不是缓存。删掉后 `node/npm/npx` 全失效，指向它的 launchd 项也断。判据：`which node npm npx`、`ls ~/.local-node20/bin`、`launchctl list | grep` 看有没有 plist 指进去。
- `~/.codex` 是 **Codex 配置 + `auth.json` 登录态**，不是缓存。删掉等于退出登录；运行中的旧进程内存里拿不回 token，只能用户本人重新授权。判据：`ls ~/.codex/auth.json ~/.codex/token.json`。
- 真正可再生的只有 `~/.npm/_cacache`、`~/Library/Caches/*`、pip/cache 这类；别把它们和同级的 dot-dir 一起 `rm -rf`。
- 通用规则沿用“盘点顺序”第 3 条：**按内容判，不按目录名判**。`ls` 一眼 + 查有没有 auth/token 文件 + 查有没有进程/PATH/plist 指进去，三步都过才删。

删完必须验证工具链仍可用再收工（配置存在≠能用）：`which node npm npx && node -v && <cli> --version`；动过 Codex 就查 `codex --version` 和登录态。验证不过立刻停手，别继续扩删。

照片库这类不可再生素材若要删本地原片，走用户明确选择（删本地、留数据库记录+iCloud）的路径，退出 Photos 后只删 `originals/` 下那一个文件，删完重开 Photos 验记录仍在。

## iCloud 占位符必须下载成实体才能移动

`*.icloud` 占位符是以 `.` 开头的隐藏文件，直接 `mv` 会被系统撤销——`iCloud Drive/Desktop` 是桌面的双向镜像，移几次都被拉回。正确顺序：`brctl download "逻辑文件名"`（不带前导点和 `.icloud`）→ 等 `ls -lh` 出现真实字节数 → 再 `mv`。全部下完的判据是 `ls -a | grep -c icloud` 为 0。

关「桌面与文稿」同步：`defaults write com.apple.finder FXICloudDriveDesktop -bool false` 必须**先 `killall Finder`**、写完再 `killall cfprefsd`，否则 Finder 退出时把旧值写回。iCloud 服务层的 `CloudDesktop status` 命令行改不动，必须系统偏好设置里点。

**关掉同步后先别喊丢文件。** 原桌面内容会迁到 `~/Library/Mobile Documents/com~apple~CloudDocs/Desktop/`，仍是隐藏占位符，`ls -1` 照样看不见，只有 `ls -a` 或 `mdfind -name 关键词` 能定位。搬之前必须逐个 `brctl download` 成实体，直接 `mv` 占位符会让目标目录变成 0 字节空壳，看起来像把文件删了。判定全下完：`ls -a | grep -c icloud` 为 0，且 `ls -lh` 有真实字节数。

## root 拥有的目录

`rm -rf` 报满屏 `Permission denied`、`chflags nouchg` 和 `chmod u+w` 都无效时，直接查所有者——输出 `root staff` 就是这个情况：

```
ls -ld ~/Desktop/Old_Homebrew
```

数据恢复软件（R-Studio 等）和早期 Homebrew 安装脚本常以 root 写入，留下 root 拥有的目录。**普通用户即使能写父目录也删不掉子项。**

处理：写一个 `.command` 文件**放在桌面**，让用户双击输一次密码。这是唯一可靠路径。不要放在家目录——Finder 默认不展示家目录内容，用户会问“文件在哪”。

```
cat > ~/清理大文件.command << 'EOF'
#!/bin/bash
echo "即将删除（需一次管理员密码）："
sudo rm -rf ~/Desktop/Old_Homebrew
df -h / | tail -1
echo "按回车关闭"
read
EOF
chmod 755 ~/清理大文件.command
```

不要通过 ssh 跑 `osascript -e 'do shell script ... with administrator privileges'` 去替他点授权框——远程会话拿不到 GUI 授权上下文，返回的是“用户名或密码不正确”，浪费一轮。也不要索取开机密码。

## 归档到 iCloud 云盘

iCloud Drive 的本地路径：`~/Library/Mobile Documents/com~apple~CloudDocs/`。先探配额与可写：

```
brctl quota          # 剩余空间
```

在云盘里按主题建目录再 `mv`（同一卷内是秒级 rename，不走网络）：照片 / 后期 / 电子书 / 音频 / 数字人 / 视频素材 / 讲座录音 / 证据与工作 / 文稿 / 截屏。**分类按用户的实际用途命名，不要用“archive1/2/3”。**

分类超过十个就压成四层，用户说的“不要让文件散落在各个角落”指的就是这个：`工作 / 素材 / 阅读 / 暂存`。验收标准三条——家目录只剩系统标准目录（Desktop、Documents、Downloads、Movies、Music、Pictures、Public、Library、Applications）加软件自建的工作目录（如剪映的 `EffectMacaron`，删前先 `ls` 看清是否软件要的）；云盘顶层只留一个 `归档/` 和系统目录，用户原有的散落目录（讲稿、电子书库、录音备份）全部并进 `归档/`；桌面与下载保持空。

批量并目录时 `mv "$SRC/某目录"/* "$DST/"` 会漏掉隐藏文件和重名冲突，导致 `rmdir` 失败、目标残缺。搬完必须验残留再删空壳：

```
find "$SRC/某目录" -type f ! -name ".DS_Store" | wc -l    # 必须为 0
find "$SRC/某目录" -type f ! -name ".DS_Store" -exec mv {} "$DST/" \;
rm -rf "$SRC/某目录"
```

上传进度：

```
brctl status | grep -c needs-upload     # 0 = 传完
find "$IC" -name "*.icloud" | wc -l     # 本地尚未落盘/已驱逐的占位符数
```

`needs-upload` 归零才算真传完，再考虑删本地。

**iCloud 云盘是同步不是搬走**：`mv` 进去本地照样占空间，`df` 不会涨。要真释放必须开「系统偏好设置 → Apple ID → iCloud → 优化 Mac 存储空间」。这个开关会让文件变成“需下载”状态，属于用户决策，讲清代价再让他定，不要自己开。

## iCloud「桌面与文稿」同步：先断开，再搬

`ls -1 ~/Desktop` 是空的、Finder 里却有一堆文件——先别当成“已清空”，查是不是桌面被 iCloud 托管了：

```
ls -a ~/Desktop | grep -c icloud                        # 有 .某名.icloud 就是
ls -a ~/Desktop | grep "\.icloud$" | sed "s/^\.//; s/\.icloud$//"   # 列真实文件名给用户看
defaults read com.apple.finder FXICloudDriveDesktop     # 1 = 开着
```

占位符每个只有 142–214 字节，裸 `ls` 不显示以点开头的条目，所以看着像空目录。**同步还 active 时不要搬**：移走后云端会重新下发占位符，搬一次回来一次，看起来像命令没生效。先让用户在系统偏好设置关掉「桌面与文稿文件夹」，再搬。为什么命令行关不掉、四条试过都不行的细节见 `references/icloud-desktop-sync.md`。

搬占位符得用 bash 显式循环，`*.mp3` 这类通配符在 zsh 下匹配不到点开头的隐藏文件，直接报 `no matches found: *.mp3`：

```
ssh mac 'bash -s' <<'SH'
cd ~/Desktop || exit 1
for f in .*.icloud; do
  real="${f#.}"; real="${real%.icloud}"
  mv "$f" "$目的地/$real" 2>/dev/null
done
ls -a ~/Desktop | grep -c icloud     # 20 秒后再数一次，看有没有被拉回
SH
```

## 乱码文件名

`ls` 里出现 `ÀÏÅ£ÆÆ³µ.txt`、`.鍗у簳.pages.icloud` 这类，是 GBK 字节被当成 Latin-1/UTF-8 存进 HFS+/APFS 的产物，**文件内容是好的，只是名字坏了**。还原公式见 `references/mojibake-filenames.md`。

关键：先 `unicodedata.normalize('NFC', name)` 再逐字符取码点转字节，最后 `.decode('gbk')`。不做 NFC 归一化会漏掉绝大多数（macOS 把 À 存成 `A`+U+0300）。

改名前先 dry-run 打印 `旧 => 新` 并肉眼确认，确认是通顺中文再 `os.rename`。同一文件系统、不改内容、可逆。

## 顺手收拾 Finder 边栏

用户说“侧边栏不要看到无关的东西”时，不要去解析 `sfl2`（二进制格式，代价高）。备份后直接删，Finder 重启会重建为系统默认边栏，已删目录的失效项（例如早就不存在的「同步空间」）自动消失：

```
F="$HOME/Library/Application Support/com.apple.sharedfilelist/com.apple.LSSharedFileList.FavoriteItems.sfl2"
cp "$F" /tmp/fav_backup.sfl2
rm -f "$F"
killall Finder
```

默认边栏保留隔空投送、最近使用、应用程序、桌面、下载、iCloud 云盘这些标准项，它们算“相干”，不用再删。

## 远程排查卡顿

`uptime` 负载持续高于核数（双核机 > 2 即过载）时，先 `pmset -g` 看阻止睡眠的进程名单。出现 `AvatarPickerMemojiEditor` 就是系统偏好设置的窗口还开着——远程 `open x-apple.systempreferences:...` 唤起的面板在屏幕关掉后仍在，其中的头像选择器空转吃 8% CPU 并阻止睡眠。`pkill` 子进程会被 launchd 立刻拉起，**根治是退出「系统偏好设置」本身**。

`VTDecoderXPCService` 占 30%+ 且父进程是 1（launchd）时是解码器空转，`pkill -f VTDecoderXPCService` 即可释放。

## 无头机器上的图形界面：截图看，不要瞎点

屏幕关着、人不在旁边时，`ssh mac 'screencapture -x /tmp/s.png'` 仍然能截到真实屏幕（前提是 `sshd-keygen-wrapper` 已获「屏幕录制」权限），拉回来用视觉看一眼就知道现在哪个窗口在前、面板停在哪个分类、终端有没有留着一个「按回车关闭」。这比让用户描述屏幕快得多，也是判断“他到底点没点”的唯一可靠办法（比 `defaults read` 更直接：改没生效和没改过，返回值一样）。

`osascript` 走 `System Events` 点界面会报辅助访问错误（-1728 / -25200），需要「辅助功能」权限且得用户点一次授权；**但这不代表 ssh 点不了界面**——CoreGraphics 的 `CGEventPost(.cghidEventTap)` 在 HID 层发事件，实测在这台 Mac 上从 ssh 免辅助权限就能点击和打字，完整做法见 `mac-gui-remote-control`。不过 GUI 独占的系统开关（iCloud「桌面与文稿」、隐私授权弹窗）有系统级确认门槛，正确姿势仍是三步：

1. `open "x-apple.systempreferences:com.apple.preferences.AppleID"` 把面板送到正确的分类（`com.apple.preference.icloud` 在 macOS 12 上常被忽略，会停在上次那页）
2. `screencapture` + 读图确认落在哪一页
3. 给用户一条**有序号的四步路径**，每一步都是他能看到的字（“点左上角 Apple ID，那个带红点的”），不要给分类名缩写

同一条路径要同时写进他正在看的文档（FW 页等）——他说“教程贴 fw”时指的就是这个：把要动手的事写进他已经在看的那个页面，而不是另起一份。

## 改屏幕亮度等硬件设置：用 IOKit Swift，别走 osascript

用户说“把屏幕调到最低/调亮一点”时，这台 Mac 是执行端、屏幕常关，直接 ssh 改。

- **`osascript` 走 System Events 改亮度是语法错误**（`预期是类名称，却找到标识符`），System Events 没有 brightness 属性。别在这条路上试。
- 这台 Mac **没有 `brightness` 命令，也没有 `brew`**。不要先试着装工具。
- **`swift -e '...'` 不支持多行**（报 `unknown argument: '-e'`）。必须写 `.swift` 文件再 `swift file.swift`。
- 可靠做法：写文件 scp 上去跑，用 IOKit 的 `IODisplayConnect` 服务。注意用 `kIOMainPortDefault`（不是已弃用的 `kIOMasterPortDefault`）：

```swift
import Foundation
import IOKit
import IOKit.graphics
var it: io_iterator_t = 0
IOServiceGetMatchingServices(kIOMainPortDefault, IOServiceMatching("IODisplayConnect"), &it)
var s = IOIteratorNext(it)
while s != 0 {
    IODisplaySetFloatParameter(s, 0, kIODisplayBrightnessKey as CFString, 0.0)  // 0.0=最暗 1.0=最亮
    IOObjectRelease(s); s = IOIteratorNext(it)
}
```

- **设完必须读回验证**，不能只凭 `result=0`（那是 API 返回成功，不是屏幕真的变了）：`IODisplayGetFloatParameter(s, 0, kIODisplayBrightnessKey as CFString, &val)`，确认 `val` 等于目标值（实测最暗读回 `0.0`）。
- 跑完删掉 Mac 上的临时 `.swift` 文件，不留垃圾。

## 装原生桌面 App：先查硬件与系统支持矩阵

用户要在自己 Mac 上装原生桌面 App（如 Hermes 桌面端）时，先看芯片和系统版本：这台 Mac 是 **Intel x86_64 + macOS 12.7.6**，官方 Hermes 桌面端只支持 Apple Silicon + macOS 13+。源码安装在 Node 验证那步也会卡死（`dyld: Symbol not found: __ZNSt3__122__libcpp_verbose_abortEPKcz`，符号来自 macOS 13 才有的 libc++）。两条路都不通，别重复尝试，失败后清掉半装目录和临时 git 代理配置。

要桌面界面就用网页工作台 `http://<服务器IP>/hermes/`（浏览器打开输密码；界面在本地，记忆、技能、会话都来自服务器）。除非用户换了 Apple Silicon 机器或升级到 macOS 13+，不要重新尝试原生安装。

## 取浏览器登录态（cookie）

只有用户明确指名站点和用途时才做。**不做全量导出**——全量 cookie 等于所有账号的钥匙，落盘即成靶子。规则三条：按域名取、只留内存用完即弃、不写文件不上服务器。

先探清楚再答：Safari 的 cookie 库是明文但常常很小（说明用户日常不用它登录）；Chromium 系的 cookie 是加密的，密钥在钥匙串，`security` 读取会弹 GUI 授权框——屏幕关着时这条路等于卡死。所以先问用户能不能看见屏幕，再定路径。

## 「晚安」＝让设备睡眠：先做完远程活，最后一步才睡

用户说「晚安」不是道别、不是「我要睡了」、更不是停手撤销命令，而是明确指令：**把他的设备调到睡眠状态**。误解成收工会把正在跑的活全撤掉，用户会直接炸。

- **这台 Mac 的远程通道和睡眠是死冲突。** `ssh mac` 走的是 `caffeinate -dimsu` 包着的反向 `ssh -R` 隧道（服务器 2222 → Mac 22）。同一个 caffeinate 既撑着隧道、又按住睡眠不让睡。要真睡必须 `pkill caffeinate` 并退出 Amphetamine；一旦睡着隧道就断，`ssh mac` 连不上，只能等人物理唤醒。所以**凡是要 deep sleep，所有需要 Mac 的远程活（照片同步、刷机、清理、截图）必须在睡眠之前做完，deep 永远是最后一步**；soft 睡眠不打断活，可以在活跑着时用。

- **反向隧道可能整个死掉，且只能 Mac 侧重建。** 判据：容器 `ss -tlnp | grep 2222` 和跳板机 `ss -tlnp | grep 2222` 都没有监听、也没有 `ssh.*2222`/`autossh` 进程 → 隧道已断，不是容器配置问题。此时 `ssh mac` 报 `channel 0: open failed: connect failed: Connection refused` / `stdio forwarding failed` / `Connection closed by UNKNOWN port 65535`。隧道由 Mac 发起 `ssh -R`，从服务器或跳板机侧拉不起来；别在跳板机上反复试，直接告诉用户需要在 Mac 侧重连（或等 Mac 侧守护拉起），并说明这期间所有需要 Mac 的活都做不了。
- **手动 `while true` 循环维持的隧道重启后不会自己回来，第一天就配 launchd 开机自启。** 常见形态是 `caffeinate -i bash -c 'while true; do ssh -R 2222:localhost:22 -N tunnel@<跳板机>; sleep 3; done' </dev/null >/tmp/tunnel.log 2>&1 & disown`——网络抖动它会重连，但 Mac 一重启进程就没了，不自愈。用户默认以为隧道会开机自启；设隧道时就把 launchd plist 一起装好，别等他重启后问「为啥不自启」。通道没通之前，所有需要 Mac 的活（截图、GUI、CLI、照片、刷机）都做不了。
- **区分两种死法：会话在但端口没转发 = key 不匹配。** 跳板机上看得到 `tunnel@` 会话、`ps` 里有 `ssh -R`，但跳板机 `ss -tlnp | grep 2222` 无监听 → 登录成功了、`-R` 转发被拒，根因常是 Mac 侧循环实际用的私钥与跳板机 `/home/tunnel/.ssh/authorized_keys` 里授权的不是同一把（注释 `hermes-mac` vs `hermes-tunnel` 这类身份不一致就是信号）。做法：先比对 Mac 侧 `~/.ssh/*.pub` 与跳板机 `authorized_keys` 的指纹/注释，再定换哪把 key 重连；先 kill 跳板机上的僵死 tunnel 会话，否则旧会话占着、新循环进不来。只有「会话和 2222 监听都没有」才是整条隧道断了（上一条）；会话在、端口不在，别按整条断了处理。
- `osascript -e 'tell application "System Events" to sleep'` 会发睡眠指令，但有活跃 ssh 连接时机器可能暂时不睡，连接一断才真睡。别因为发完指令 ssh 还通就以为没生效、反复发。判据是 `pmset -g assertions` 里 `PreventSystemSleep` 归零、`pmset -g powerstate` 的 IOPMrootDomain 状态。
- **「所有设备睡眠」实际能操作的只有 Mac 及相连屏幕/相机**：服务器不能睡（睡了 bot 没法回消息），HomePod 本就待机，开发板没有睡眠概念只能断电（别乱断）。把这个边界讲给用户，别假装全睡了。
- 做成可复用脚本 `~/.goodnight.sh`，**默认 soft：`pmset displaysleepnow` 只睡屏幕、保持系统和 ssh 反向隧道醒着**。用户说「睡眠／晚安／把设备调到睡眠状态」通常指这个——屏幕熄、机器仍可远程调用。`deep`（退 Amphetamine、`pkill caffeinate` 清断言 + System Events sleep）只在明确要「彻底睡眠／断电式睡眠」时才用。把 deep 当默认会掐断 caffeinate 包着的反向隧道、把正在跑的导入/刷机半路打断，用户会炸。参数化 `~/.goodnight.sh soft|deep|status`，默认 soft，每步写 `~/Library/Logs/goodnight.log`。
- **说完「晚安」但还有远程活在跑/排队时用 soft，并在报告里说明活还在继续**；不要因为「睡眠是最后一步」就把未完成的活掐掉。判断标准是用户意图（熄屏省电 vs 真的断电），拿不准按 soft 走并说明。

## 反向隧道下传脚本：base64 管道，别死磕 scp 和引号

Mac 在 `ssh -R` 反向隧道后面，Photos/导入忙时 `scp` 常 connection reset，重试未必稳。可靠做法是把脚本在本地 base64 编码后经 ssh 管道写过去：

```python
import base64
b64 = base64.b64encode(open("local.py", "rb").read()).decode()
terminal("ssh mac 'echo %s | base64 -D > ~/.remote.py && chmod +x ~/.remote.py' 2>&1" % b64)
```

shell 引号坑（都曾浪费轮次）：`echo "==="` 经 ssh 到 zsh 会把 `===` 当命令报 `== not found`；execute_code 里 Python 双引号包 ssh 命令、命令里又有双引号会 SyntaxError（外层用单引号或三引号）；heredoc `<<'PY'` 经 ssh 会丢引号导致脚本语法错。复杂脚本一律走 base64 管道。探测加 `-o ConnectTimeout=8`，通道不稳时重试 3～4 次、间隔 2～3 秒。

## 收尾

给结论不给过程：磁盘从多少到多少、各目录清了多少、归档多少 G 且已上传、还剩哪一件必须用户动手。用户反感表格堆砌和过程叙述，一两屏内说清。

## 用户偏好

- 「你自己跑呗，别麻烦我」——能自动做的全部自动做；只有 sudo 一步无法替代，做成双击文件而不是让他粘命令。
- 不要为了整齐而删用户不认识的东西；不确定就归档，不删。
- 别把“已归档”说成“已释放空间”，两者差一个 iCloud 上传周期。
- 这台机器是**执行端不是服务器**：用户把它当“服务器的实体延伸”，插电挂着、屏幕灯全关、只为随时被调用。不要在上面装常驻服务、定时任务、监控代理——除非他点名要。它的价值是“能碰硬件、能跑 GUI、能落地文件”，不是“再起一套服务”。
- 被问到“你有完全访问权打算怎么用”时，先纠正能力边界再谈打算：TCC 给的是**读全盘 + 写家目录**，`sudo` 不认识我，图形界面点不了。然后明确说出不做的事——不翻聊天记录/照片/邮件“为了更了解你”、不读钥匙串、不改系统层。任何一次操作如果能原样复述给他还显得理所当然，才做。
