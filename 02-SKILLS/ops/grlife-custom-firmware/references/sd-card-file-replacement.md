# 把固件/胶片库写进 SD 卡 + "胶片库要重新下载"排查

## 什么时候用
固件包下到工作台后，用户把卡插进 Mac 要我"把文件替换好"；或相机报"胶片库要重新下载"要排查。两种都要先搞清卡的挂载方式，别直接写。

## 先判断挂载方式（决定能不能写）
- 直接插 Mac 的 SD 卡槽：`/Volumes/Untitled`，exFAT，`mount` 里没有 `read-only`，可写。先 `touch /Volumes/Untitled/.wt` 验证再动手，完事删掉。ssh 别名是 `mac`。
- 通过相机 USB 线连：`mount` 显示 `read-only`，且有 `MassStorageCamera` 进程占着卡。这是相机的 USB 大容量存储模式，**不可写**。
  - `diskutil unmount` + `diskutil mount` 重挂仍是 read-only；`diskutil verifyVolume` 会因 MassStorageCamera 占用失败；`kill` 掉该进程也不清除只读位；`sudo mount -u -w` 要密码，我们没有 Mac sudo 密码，别猜也别索要。
  - **先请用户物理重插**：软件手段（kill/重挂）都清不掉只读位，但用户把卡拔下再插一次常会变回可写。重插后**重新 `mount | grep Untitled` 确认只读位消失**（曾遇到重插后变可写、直接写成的），可写就直接写，省掉桌面兜底。
  - 只读兜底：把要写的文件拷到 Mac 桌面一个中文文件夹（如 `~/Desktop/胶片库-替换用`），告诉用户打开卡的 `GRLIFE` 文件夹手动拖进去覆盖。别在只读卡上反复试写。

## 写前先备份
- 卡上旧 `fwdc239b.bin`（根目录）和旧 `GRLIFE/GRLPRO.GRP` 都用 `cp -p` 备份到 Mac 本地，不备份到卡上。备份目录如 `~/Downloads/GR3卡旧固件备份_<日期>`。
- exFAT 上先备份再覆盖；`cp -p` 保留时间戳便于回退。

## 覆盖哪些、保留哪些
- **覆盖**：`/Volumes/Untitled/fwdc239b.bin`（固件，根目录，不改名）；`/Volumes/Untitled/GRLIFE/GRLPRO.GRP`（App 本体）。
- **保留**：`GRLIFE/FL*.TXT`（用户每日数据）、`DCIM/`（照片）、其他用户文件。
- **胶片库 FILMS.GRF / FILMS.GRB**：不要想当然"保留卡上的旧 GRF"。卡上的 GRF 可能是几个月前的残缺旧库——正因如此才报"胶片库要重新下载"。判断方法：比卡上 GRF 的大小/日期/SHA256 与刚下载的完整胶片库 ZIP 里的 GRF 是否一致；不一致就用完整库的两个文件覆盖。
- 固件包 `SD/GRLIFE/FILMS.GRF` 只有几卷内置胶片，**绝不能**拿它当用户胶片库。

## 核对
每次写入后用 `shasum -a 256` 比卡上文件与源文件的 SHA256，一致才算写完。

## "胶片库要重新下载"根因与修法
- 症状：刷完新固件后相机提示胶片库要重新下载。
- 根因（实测）：卡上只有旧的 `FILMS.GRF`（约 92 卷、旧日期），**没有 `FILMS.GRB`**；新固件的 App 要读 GRF + GRB，读不到完整库就报这个错。诊断信号：卡上 `GRLIFE/GRLPRO.TXT` 日志里有 `catalogue films in the pack <数字>`，数字远小于用户实际卷数就是旧库。
- 修法：从 GRLife 账户下载的完整胶片库 ZIP（`GRLife-FilmLibrary-<ID>-<film数>films-<日期>.zip`）里取 `FILMS.GRF` 和 `FILMS.GRB` 两个文件，一起放进卡 `GRLIFE/` 覆盖。完整库 GRF 明显更大（101 卷约 1.77M vs 旧 92 卷约 1.65M）。
- 顺序：固件 → 刷机 → 读机身码 → 下完整胶片库 → 把 GRF + GRB 放进卡。别在刷机前把旧 GRF 当宝贝保留。

## 坑
- "保留旧胶片库"是错的默认动作——先比新旧，再决定。
- 完整胶片库必须 GRF + GRB 两个文件都在，只放 GRF 不够。
- 只读卡别硬写，兜底是桌面文件夹 + 用户手动拖。
