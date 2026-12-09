# 直播录屏 → 按情绪剪本人说话的短片段

用户（主播）甩来一段直播录屏，说「按情绪剪三段 30 秒、必须是我说话的情绪」时走这条。这是情绪切片作业：每段约 30 秒，情绪明显、表现好，主角必须是用户本人，不是同框的总监/领导。

## 总原则

- 「情绪你自己调明显的、表现好的」是授权自挑：按情绪强度 + 台词完整度挑，不挑冷场、不挑含糊段。
- 同框两人时 ASR 转录把两人的话混在一段里，文字不等于说话人，见 §4。
- 交付就是成品 mp4 + 每段一行说明（情绪 + 时间码 + 一句台词）。不写稿、不做台账。

## 1. 找到并取出源视频

用户说「发过去了」但 `/opt/data/cache/documents` 没有视频落盘时，视频多半在手机 iCloud 照片库：

- 截图若是 iPhone「照片」的录屏详情页，文件名/时长/编码/拍摄日期就是检索键。
- 云盘先搜（BaiduPCS-Go 已登录，`search <关键词>` 递归可用），没有就从 Mac 照片库找。
- Mac 照片库：`~/Pictures/Photos Library.photoslibrary/database/Photos.sqlite`，按 `ZDURATION`、`ZORIGINALFILENAME`、`ZDATECREATED` 定位目标资产，取 `ZUUID`。
- 导出必须走 AppleScript，且**必须加 `with timeout of 900 seconds`**（默认 120 秒，1.6 GB 导出必超时）：

```applescript
set m to media item id "<ZUUID>/L0/001"
with timeout of 900 seconds
    export {m} to (POSIX file "/Users/<user>/Pictures/export_xxx.mp4")
end timeout
```

- `export {m} to (POSIX file "...")` 是能跑通的语法，`using originals` 那套写法报语法错。
- 输出是一个**目录**，真正的 .mov 在里面，用 `ls` 找。
- 大文件后台跑：`nohup osascript ~/.export_video.scpt > ~/.export_video.log 2>&1 &`，看日志里文件大小增长判断进度。

## 2. 别把大视频整段传过 SSH 隧道

1.6 GB 录屏走反向隧道 `scp` 会在几分钟后超时、只收到一小截。正确做法：

- **转写只要音频**：Mac 上 `afconvert "$SRC" "$HOME/audio.m4a" -f m4af -d aac -b 64000`，1.6 GB 视频压成几 MB 音频（十几分钟时长），加 `--mix -c 1` 会失败，别加；`afinfo` 看时长。
- 音频传服务器，`ffmpeg -v error -i audio.m4a -f null -` 零报错 + `ffprobe` 时长对齐后再转写。
- **剪辑留在 Mac 本地**：Mac 没有 ffmpeg，用 Swift + AVFoundation 裁（见 §5）；只把裁好的小片段传回来。

## 3. 转写定位

- 后台跑 `nice -n 10 /opt/data/tools/funasr-venv/bin/python /opt/data/cache/asr_probe/asr_generic.py audio.m4a transcript.jsonl "<带货热词>"`（首次会下约 881 MB 模型）。
- 热词按直播品类写（食品：燕麦/麦片/小黄车/下单/福利/秒杀/拼手速…）。
- 转录只给话题不给说话人，每段记 `start/end/text`。

## 4. 定人（关键，别跳）

- **单帧看嘴不可靠**：同一片段两次视觉判定会从「女主播」翻成「孙总」。用转录里的专属话术判：喊「姐妹们」「大伙拼手速」「我就是个小主播」「上链接」＝主播；「今天我来了」「派我过来做活动」「我请客」「我来解决」＝总监/领导。
- **不要信朴素基频分男女**：自相关会锁二次谐波，实测把明确男声读成 217 Hz（女声区间），锚点段一错全盘皆错。要用也得先拿已知性别的锚点段验证（见 SKILL.md §6.2）。
- 稳妥做法：转录语气主判 + 多点抽帧（8/15/22 秒）辅证，拼成联系表看多数帧是谁在讲。
- 交付时写明「角色按话术判、非声纹测得」，请用户回听确认，错了就换。

## 5. Mac 本地裁剪

脚本 `scripts/clip_mov.swift`，用法 `swift clip_mov.swift <input> <start秒> <时长秒> <output.mov>`。

- `AVAssetExportSession` + `AVAssetExportPresetPassthrough` + `.mov` + `timeRange`，不重编码，30 秒竖屏 HEVC 约 55 MB。
- 远程命令里别嵌 `"$HOME/..."` 这种引号（在 SSH 单引号命令里会静默失效、文件根本没生成）；先 `cd` 到目标目录再用相对路径。
- 时间码直接取转录段的 `start`，时长给 30.0。

## 6. 压缩、验证、交付

- 传回服务器后压成便于发送的 mp4：`ffmpeg -i in.mov -vf scale=720:-2 -c:v libx264 -crf 26 -preset veryfast -c:a aac -b:a 96k -movflags +faststart out.mp4`（55 MB → 6~7 MB）。
- `ffprobe` 每段时长必须是 30.000；抽帧确认画面正常、是本人。
- 中文文件名在 MEDIA: 发送时可能出问题，复制成英文文件名再发。
- 三段各一行：情绪 + 时间码 + 一句台词；末尾留一句「要换哪段跟我说」。

## 坑

- ffmpeg 三路 `hstack` 必须写 `hstack=inputs=3`，默认只收两路，否则报 `More input link labels specified for filter 'hstack' than it has inputs`。
- 视频导出忘了 `with timeout of 900 seconds` → 120 秒超时，导出目录里只有半截文件。
- 别把传输中断的半成品（如只收到 173 MB 的 source.mov）当完整源去抽帧，会报 `moov atom not found`；先验证时长或删掉重传。
