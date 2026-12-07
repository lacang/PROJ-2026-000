# Cardputer ADV：Bruce 中文候选与 ElicoftZ Flipper 移植的资源路径

只写这在当前工程上真读过的路径与事实；换工程/换版本先用流程第 3、4 步重新核，不照抄。

## 两套固件的身份（别混）

- **Bruce 中文候选**：`Dolphin-U219-CardputerADV-ZH-v1.0.0-full-8MB.bin`，是 ElicoftZ 工程的衍生（顶层结构与官方 `sdcard.zip` 几乎一致）。中文词典/字体编进固件，不在 SD 卡。
- **Flipper 移植**：`ElicoftZ/Flipper-Zero-meets-M5Stack-Cardputer`，Flipper Zero 的 Cardputer 移植，主程序 + FAT32 SD 卡资源包。`default_branch` 是大写 `Main`。
- **BruceIRF**：仅作红外/RF 数据库参考，与当前 Dolphin 工程不同源（UniversalIR/RF + LZ4 内嵌数据库），未做兼容性验证前不合并。

## Bruce 中文候选的资源落点

- 分区表：NVS / PHY_INIT / 单 factory，**没有 LittleFS 分区**——禁止编造 `littlefs/` 目录往里写。`.ir`/字典这类要么编进固件、要么在 SD 卡。
- VFS：`/ext/` → `/sdcard/`（源码 `components/storage/storage.c`）。外部资源按 `/ext/...` 写，安装时落到 SD 卡对应路径。
- 编入固件的：中文字典 `components/gui/zh_dict.c`（`zh_lookup`）、字体 `components/u8g2/u8g2_fonts.c`（`u8g2_font_wqy12_t_gb2312`）。`strings` 查不到中文就用原始字节查。
- 本地同源 `sdcard.zip`：约 1929 文件、解压约 19.8MB，807 个 `.ir`、889 个 `.bm`，顶层含 infrared/subghz/nfc/lfrfid/badusb/dolphin/system。`.ir` 抽查是 Flipper IR library v1 格式。
- FatFS：`volume_count=2`；按适配层 `fatfs_compat.c` 查 SD 资源，grep 不到 `sd_card` 不等于没有 SD 功能。

## Flipper 移植的资源落点

- README 要求 FAT32 SD 卡，`sdcard.zip` 解压到卡根目录（按其 README，不擅自改目录结构）。
- BadUSB：键盘布局 `.kl` + 演示脚本属合法公开样本；只保留这些，剔除任何凭证窃取/恶意 HID 载荷。

## 下载坑（省时间）

- raw GitHub 直链与官方 zip 常超时/截断：先查 `https://api.github.com/repos/<owner>/<repo>` 的 `default_branch` 原文（注意大小写），再拼 `https://raw.githubusercontent.com/<owner>/<repo>/<branch>/...` 或 `https://cdn.jsdelivr.net/gh/<owner>/<repo>@<branch>/...`。
- 拿到文件立刻 `sha256sum` + 看字节数，与官方标注对齐；只有 14 字节或不等于官方大小就是失败，删掉重来。
- 官方通道确实拿不到、而本地有同源工程副本时可归档副本，但报告状态写 PARTIAL，manifest 注明「官方 SHA 未核对」，不冒充 COMPLETE。

## 报告与产物

- 资源根建议 `09_Projects/ADV-MSP/06_Resources/`，两套 `Bruce-ZH/`、`Flipper-ADV/` 分开，各带 `firmware/ sdcard/ manifests/`，全局 `checksums_ALL.txt`。
- 报告落 `05_Agent/ADV_双固件配套资源完整性与安装方案报告.md`，15 项内容齐全，状态 COMPLETE/PARTIAL/BLOCKED 三选一。
- 全程只读源码/固件、下载归档/算哈希/建新目录/生成清单；不烧录、不擦 Flash、不写设备 SD 卡、不改候选固件/分区/Bootloader。
