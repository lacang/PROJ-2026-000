---
name: server-disk-reclamation
category: ops
description: "Use when 服务器磁盘快满、要腾空间。轮换旧备份、删可重建缓存、如实报 root 文件删不动。"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [disk, cleanup, backup-rotation, no-root, cache]
    related_skills: [rootless-service-ops, server-disaster-recovery]
---

# 服务器腾空间（未达可用空间线时）

## When to Use

- 「磁盘只剩 X G，没到 Y G 线」「把空间腾到 Y G」
- 磁盘告警、备份/构建因无空间失败
- 用户立了常驻可用空间线，要核对并补上

## 顺序固定

1. **量**：`df -h /opt/data | tail -1` 取 Available（这是唯一要盯的数，不是 total/使用率）。记下腾空前值。
2. **定位大头**：`du -sh /opt/data/* 2>/dev/null | sort -rh | head -15`;对大目录再下钻一层。别凭印象猜哪个大。
3. **分类，每类不同处置**：
   - 可重建缓存（安装包 `.dmg`/`.deb`、构建包 `*.tgz`、下载分片、音频/转写缓存、`code-cache` 项目产物、pip/npm 缓存）→ 直接删。
   - 备份族（workspace / server 加密包 / ciw 数据库等）→ **轮换**：每类只留最近 N 份可恢复点（workspace 留 2、server 留 3 这类按用户口径定），`ls -1 ... | sort | head -n -N | while read f; do rm -f "$f"; done`。**绝不删最新那份**——那是唯一能恢复的点。
   - 用户数据 / venv / node_modules / 在跑的媒体素材 → 不动。判据同整机包：能 `git clone` + 一条命令重建的才删。
   - root 属主的备份（常见 `state.db` 备份 `root:root 600`）→ 看权限，删不动就如实报，别冒充达到线。
4. **验证**：再 `df -h` 取 Available，报「从 X → Y，线是 Z，差多少」。每步删之前用 `echo DEL <路径>` 列清单，误删的根源是不看清单。

## pitfall

- **删前先 `stat -c '%U:%G %a' <路径>` 看属主**：hermes 是 uid 999、无 sudo，`root:root 600` 的备份 `rm` 必报 Permission denied。这类只能如实报「需要你用 root 清」或申请提权，不要把它算进已腾空间，也不要为凑线去动用户数据。
- **腾空达标要靠轮换，不靠一次性删到见底**：备份留几份是可恢复性的底线，删光最新份省下的空间远不值一次无法恢复。到不了线就明确差多少、卡在哪，交给用户拍板。
- **备份轮换策略要写进备份脚本，别每次手动盘**：手动记「每类留 N 份」每次都要重新翻目录，迟早漏。在生成备份的脚本里直接加保留 N 份的清理，让它自剪。
- **终端工具拦 `nohup`/`setsid`/后台包装**：要在后台跑清理或守望脚本，用 `terminal(background=true)` 或把后台写进 `.sh` 再调，别在前台 shell 里套包装（会被工具拒）。
- **「首日每日消耗为空」是机制不是缺项**：如果是给账单/消耗台账腾地方，别把首日空的差分列当 bug 去修——两天快照才有差分，这条归 `api-credit-monitoring` 的日消耗台账处理。

## 相关

- 无 root 下的操作、进程脱终端、缓存清道夫：`rootless-service-ops`
- 备份该打什么、留几份、如何验可恢复：`server-disaster-recovery`
