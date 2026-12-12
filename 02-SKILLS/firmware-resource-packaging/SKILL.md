---
name: firmware-resource-packaging
description: "Use when 要为一套或多套固件准备配套资源包、清单与来源追溯。"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [firmware, resources, manifest, provenance, sdcard, sha256]
    related_skills: [m5stack-firmware, audit-report-evidence-discipline]
---

# 多固件配套资源包：准备、分类与清单

## When to Use

- 用户要「给某固件配齐资源」「两个/多个固件各自一套资源，别混」
- 要判断资源是编进固件、首次启动生成、放 SD、写 LittleFS，还是当前固件根本不支持
- 要生成资源 manifest（sha256 / 来源 / 许可证 / 兼容性），为将来切换固件能恢复对应资源
- 用户甩来一份第三方固件交付（分支 / PR / 压缩包），要审「接线对不对、全不全、适不适合我现在的硬件、能不能直接刷」，并备一个可直接刷的压缩包

固件本身的验证等级（build/static/flash_layout/flash/functional 五级）见 `m5stack-firmware` 第 7 节；**资源包状态与固体验证状态是两回事**，别拿固件已编译当资源已验证。

## 核心原则（硬性）

1. **程序读什么路径就是什么路径**，不为目录整齐改程序预期路径。资源目录结构只在确认源码读取路径后定。
2. **两套固件资源分开存放，不混**。同名但格式不同的资源尤其不能互换；需要时各用一张卡或按 manifest 恢复。
3. **每个资源写清三样**：目标存储介质、目标路径、安装方式与验证方式。介质分内部 Flash / LittleFS(SPIFFS) / 外置 SD 三类。
4. **官方源是唯一主源**；第三方 fork 只作参考，未做兼容性验证不合并。禁止用来源不明的整合包替代官方资源。
5. **逐项记录出处**：原始 URL、仓库及分支/Release、版本或 commit、文件名、大小、SHA256、许可证、适配固件、兼容性验证结果。
6. **安全边界**：只取合法公开、非凭证窃取用途的样本与数据；不下载/部署恶意 HID 载荷、凭证窃取模板、未授权攻击数据集。BadUSB 只保留键盘布局与无害演示脚本。
7. **没拿到官方包 SHA 核对成功就写 PARTIAL**，不把本地同源副本冒充「官方已验证」。
8. **审第三方固件交付，「接线/代码正确」「硬件前提满足、可直接刷」「生产可用」是三件事，分开判。** 说接线对、全，必须跨三处一手来源交叉核（接线手册 + `sdkconfig*` 配置 + 源码里的编译期静态断言），单一来源不足以定论。交付方自报的验证等级（可试用 / 真机验收未做完）如实转述，不升级成「生产可用」。
9. **不替用户猜硬件前提。** 工作区文档写「按需买」「可选」不是「已装」的证据；把必须确认的板型 / 屏幕 / Flash 容量 / 无线模块 / 安全启动与 Flash 加密状态列成刷前必确认项，拿不到就标「待用户确认」，不编。
10. **刷机包只含本次要刷那颗芯片的固件。** 从机 / 扩展模块的固件若不是本次刷的对象就不放进去——它是硬前提，不是包内容。保留源码相对目录结构，让 README 里的命令能直接照跑。
11. **边界：只审、只备包、只校验，接线与刷机由用户本人做。** 速查卡第一步必须是整片备份 + 回滚路径，再给分段写入命令。

## 流程（按顺序）

1. **定身份**：每套固件的主程序文件名、版本、芯片/容量、来源仓库与分支/Release/commit。 Bruce 中文候选与 Flipper 移植是两套不同固件，先分开记清。
2. **定位本地源码/构建目录/资源目录**：确认当前候选固件对应哪一份源码树——不能拿别版的资源包来套当前候选。
3. **从源码读资源读取路径**：grep `/ext/`、`EXT_PATH`、`/sdcard`、`INFRARED_*_PATH`、`SUBGHZ_*_PATH`、`BADUSB_*_PATH`；查 VFS 映射（例：`/ext/` → `/sdcard/`）。字段名必须来自源码，不猜。
4. **核分区表与文件系统**：从构建产物 `partitions*.bin` / csv 确认有没有 LittleFS/SPIFFS 分区（magic `aa50`/`50aa` 都认，按 32 字节条目顺序读，别按 magic 过滤）。没有该分区就不往里写数据。编入固件的字典/字体/语言从源码与 ELF 符号确认，别当 SD 资源。
5. **资源分六类**：编入固件 / 首次启动自动生成 / 需放 SD / 需写 LittleFS / 用户自行采集 / 当前固件不支持。逐项归类，别只给目录树。
6. **官方源获取**：先查 GitHub API `default_branch`（大小写敏感），再拼 codeload/raw/jsDelivr URL；下载后按官方标注的大小与 SHA256 校验。
7. **解压分析**：容器里常没有 `unzip`，用 Python `zipfile` 解压与统计；报文件数、解压总体积、按扩展名/顶层目录分类（infrared/subghz/nfc/lfrfid/badusb/dolphin/system）。
8. **兼容性审计**：逐项查格式（抽查样本是否符合对应解析格式，**不只看扩展名**）、数量、体积、重复、损坏、文件名/路径、源码引用路径、存储需求、编码（中文资源的 UTF-8/GB2312）、大小写敏感、同名不同格式。
9. **建两套独立资源树**：每套 `manifests/` + 全局 `checksums.txt`；新下载文件独立归档，不覆盖已有文件。
10. **写报告**：固件身份、官方来源、完整目录树、词典/数据库/红外/SubGHz/NFC/RFID/字体语言清单、数量体积 SHA、Flash/LittleFS/SD 分配表、兼容性分析、缺失与未解决项、两套安装方案、多固件切换的资源管理方案。状态三选一：COMPLETE / PARTIAL / BLOCKED。

##  Manifest 最少字段

`firmware_id` `firmware_version` `hardware_model` `resource_package_version` `resource_file_count` `resource_total_size` `storage_type` `install_path` `sha256` `source` `license` `compatibility_status`。

## 坑

- **中文串用 `strings` 查必然落空**（它只打可打印 ASCII），会误判「中文字典没进包」。用 Python `open(bin,'rb').read()` 直接查 UTF-8 字节，或按汉字字节序列正则计数。
- **GitHub `default_branch` 大小写敏感**；拼 `refs/heads/main` 拿到 14 字节空文件，多半是分支名错（实际是 `Main`）。先调 API 取 `default_branch` 原文再拼 raw/codeload URL，拿到后按官方大小与 SHA 校验——大小对不上就是截断，删掉重下，别拿半截包分析。
- **把「其他 Bruce 版本用 LittleFS」当成当前候选也有 LittleFS**：分区结构以当前候选自己的构建产物为准；没有该分区时明确写「禁止写入 LittleFS」，别为目录整齐造一个 `littlefs/` 然后往里放东西。
- **把官方 Bruce/BruceIRF 的资源包直接当当前中文版的配套包**：BruceIRF 这类 fork 与当前工程不同源（内嵌数据库格式都不同），只能作 IR/RF 参考，不能直接合并。
- **只按扩展名判 `.ir`/`.sub`/NFC/RFID 资源兼容**：抽样本看真实格式（如 Flipper IR library v1），格式抽查通过也只能说「样本层一致」，真机解析未验就标未验证。
- **把两套固件资源合到一个目录**：切换固件时同名不同格式就会串用。分开目录 + 各自 manifest，恢复时按 manifest 走。
- **官方资源下载受限就静默用本地副本交差**：本地同源副本可归档，但必须在 manifest 与报告里标清官方 SHA 未核对、状态降为 PARTIAL；等能核对 official SHA 再升 COMPLETE。
- **资源包状态与固体验证状态混写**：资源已下载分类 ≠ 真机 SD 卡路径可用 ≠ 固件功能已验证；manifest 里这些字段各自独立，无证据一律 false。

## 参考

Cardputer ADV 上 Bruce 中文候选与 ElicoftZ Flipper 移植的具体路径、目录、格式、来源与可以不重复踩的下载坑，见 `references/bruce-flipper-cardputer-adv.md`。

审查第三方固件交付（接线三源交叉核、硬件前提不猜、验证等级如实转述）与组装刷机包（保留相对路径、刷机速查卡、三层 SHA 校验 + 两端 zip 核对）见 `references/firmware-delivery-review-and-flash-package.md`。
