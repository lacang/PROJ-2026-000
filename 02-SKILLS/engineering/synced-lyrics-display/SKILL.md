---
name: synced-lyrics-display
description: Use when 要给外部音源做实时同步歌词屏。先测直连，直连可用走伴生桥接查LRC推屏。
version: 1.0.0
author: 大骚鱼
license: internal
metadata:
  hermes:
    tags: [lyrics, audio-recognition, offset, m5stack, homepod]
    related_skills: [m5stack-firmware, c152-firmware-ops, codex-computer-offline]
---

# 给外部音源做实时同步歌词屏

## When to Use
用户要在小屏/设备上显示“正在播放的歌的同步歌词”，但音源是封闭设备（HomePod、车载、普通音箱），读不到播放状态或私有 API。典型诉求：Apple Music 风格 UI（封面 + 滚动歌词 + 进度条）。

## 路线决策门：先测直连，直连可用就走伴生桥接
封闭音源不一定真读不到状态。上任何替代方案前，先用 pyatv 实测音源能否局域网直连读出播放状态。**判定枢纽是 position（已播秒数）**：歌词同步靠它对齐，只有歌名没有可靠进度等于没用。直连测试的完整流程、pyatv 安装踩坑、API 版本差异、切歌事件打点、停采样进程与报告格式见 `references/homepod-pyatv-direct-probe.md`；采样脚本在 `scripts/atv_probe.py`。测试要在音源所在的家庭局域网机器上跑（mDNS 不跨网段），别在容器/云服务器上跑。

**本用户的硬约束（先问清再定路线，别自作主张）**：音源（HomePod）自己起播、手机不投放、不用麦克风识曲。这三条砍掉了 AirPlay 接收端（要手机投放）和所有识曲方案。曾按旧默认直接推识曲架构、又推手机投放，都被否。真能读 HomePod 自己播的只有 pyatv 协议。用户一度质疑「小红书都实现了、要从零移植是能力问题吗」——小红书/拆解文章里的「独立」多指屏不接电脑，歌词来自手机蓝牙或电脑桥接脚本，并不满足这三条硬约束，不要照搬。

## 核心架构（本用户已选定：伴生机桥接）
音源自播，伴生机（家庭局域网内一台常开的 Mac）用 pyatv 读播放元数据，同时按歌名查带时间轴的歌词和封面，开一个 HTTP 服务；小屏只连 HTTP、显示歌词/封面/进度，不跑识别、不连音源。这是「电脑配合」路线，用户明确接受 Mac 常开。

1. 伴生机 pyatv 锁定目标音源，读 title/artist/album/total_time/position/play_state。
2. 按歌名/歌手查网易云带时间轴 LRC（中文覆盖优于 LRCLIB，LRCLIB 仅备选），解析成 `{t, text}`。
3. 封面优先音源、缺失时网易云补；伴生机把 JPEG 预转成小屏能直接吃的格式。
4. 小屏定时拉 `/now`，用服务器时间戳本地推算进度，行高亮跟随；封面版本号变化才重新拉封面。

**同步枢纽仍是 position**：歌词逐行对齐靠 HomePod 返回的真实秒数，不是歌名出现的瞬间（设备先报歌名、约 2 秒后才出声）。伴生机服务、网易云歌词/封面、RGB565 封面桥、进度本地推算、切歌/纯音乐/Live 模糊匹配，见 `references/mac-companion-bridge.md`。小屏侧 ESP32-P4 固件的组件结构与 LVGL 注意点见 m5stack-firmware 技能里的 CoreP4X IDF 参考页。

**识曲路线只作兜底**：仅在直连和伴生机都不可行、且用户松口允许识曲时才启用。若启用，**offset（片段在原曲中的位置）是音画同步枢纽**：只拿歌名不拿 offset，歌词无法对齐。选识别服务时必须确认它返回 offset/时间码。

## 现成方案（文档已核实，未端到端实测）

| 方案 | offset 字段 | 鉴权/计费 | 备注 |
|---|---|---|---|
| ACRCloud | `play_offset_ms` | 商用按量，需注册 | 识曲+定位最直接 |
| 腾讯云听歌识曲（首选） | 返回片段在原曲位置 | SecretId/Key，可能要 COS bucket/region | 文档 `https://multimedia.tencent.com/zh/docs/smart-music/api/7-music-recognition/`；MPS 音乐识别 `Definition=21`，`https://www.tencentcloud.com/zh/document/product/1041/74318` |
| ShazamKit | `timecode` | Apple 官方 | 只能 iPhone/Mac 用，ESP32 需苹果设备中转 |
| LX Music 开放 API | `/status` 带进度与 `lyricLineText`、支持 SSE | 免费 | 要改用 LX Music 当播放器，不适合 HomePod |

歌词源优先 **LRCLIB** `https://lrclib.net`，免费无需 key，按歌名/歌手取 LRC。
UI/架构参考开源项目 `https://github.com/salmanri/SpotifyDesk`（ESP32 + 电子纸 + 同步歌词 + 封面 + 进度条），屏幕/硬件不同需适配。

## 硬件实例：CoreP4X
M5Stack CoreP4X = ESP32-P4 + 2.64寸 480×480 触摸屏 + 双麦 + 喇叭；Wi-Fi 需 Stamp-AddOn C6 模块。资料见 workspace `03_Research/M5Stack-CoreP4X-*.md`。

**设备两页 UI（封面页 / 歌词页左右滑切）的实现与验证**：见 `references/lvgl-device-ui.md`——tileview 两页、页码圆点、深色背景、headless 下程序化切页代替模拟滑动。

## 开工前要先确认的凭据与待验证项
- 腾讯云 MPS/智能音乐 SecretId/Key：`<本机凭据文件>` 里通常只有 LLM 类 key，不含腾讯 MPS 凭据；要用户确认账号开通与凭据，别假设已有。
- 待实测（不要当已成立）：麦克风贴近 HomePod 的识别准确率与录音切片长度、腾讯云 offset 实时性与上传延迟造成的逐行误差、腾讯云返回字段是否含专辑封面。
- 验证类报告严格分「官方文档支持 / 实测通过 / 未验证推测」三类，配置存在≠生效、计划≠完成。

## 派活方式
用户要走 Codex 额度时，先用 `codex exec ... "Reply with exactly: LINK_OK"` 冒烟确认链路（见 `codex-computer-offline`），再把任务书派给 Codex；任务书要写明方案、API 文档、offset、歌词源、参考项目、分阶段交付。
