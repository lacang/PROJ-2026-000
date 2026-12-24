---
name: server-disk-reclamation
category: ops
description: "服务器磁盘清理与空间回收"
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
   - 备份族（workspace / server 加密包 / ciw 数据库等）→ **先过云端闸门再轮换**：逐类确认云端有对应且完整才删（见 `references/cloud-backup-verification.md`），没上云的类整类跳过。轮换时每类只留最近 N 份可恢复点（workspace 留 2、server 留 3 这类按用户口径定），`ls -1 ... | sort | head -n -N | while read f; do rm -f "$f"; done`。**绝不删最新那份**——那是唯一能恢复的点。
   - 用户数据 / venv / node_modules / 在跑的媒体素材 → 不动。判据同整机包：能 `git clone` + 一条命令重建的才删。
   - root 属主的备份（常见 `state.db` 备份 `root:root 600`）→ hermes 直接 `rm` 会 Permission denied，走 vault SSH root 删（路径见 `references/cloud-backup-verification.md`），删完验 `df`。确实无 root 路径才如实报。
4. **验证**：再 `df -h` 取 Available，报「从 X → Y，线是 Z，差多少」。每步删之前用 `echo DEL <路径>` 列清单，误删的根源是不看清单。

## 空间「突然少了一截」时：先按时间找新增，再按大目录下钻

`du` 只给存量；用户吼「怎么只剩 30G」时，十有八九是最近某天一次性下了一堆东西，先按 mtime 找出来：

```bash
find /opt/data -xdev -type f -size +100M -newermt '2026-12-18' -printf '%TY-%Tm-%Td %TH:%TM %s %p\n' 2>/dev/null | sort -k3 -rn | head -25
```

- 结果里若是**模型权重目录 + 试验 venv**（一次下载 6–10G 很常见）：先 `pgrep -af <名字>` 与 grep 配置/技能里有没有引用，确认没在跑；不管确认结果如何都**列出来问用户删不删**，不自己删——重新下载代价远大于缓存，且可能是他刚定的音色/方案。
- **宿主机也要看**：`ssh root@<host> 'du -xh --max-depth=1 /home /var /root | sort -rh | head -15; docker system df'`。Docker 未用镜像一轮 `docker image prune -af` 常能回收 4–5G，删完核对宿主 `df -h /`（容器里 `df /opt/data` 也会跟着涨，因为是同一块盘）。
- **同机其他用户的目录不是我的**（如 `/home/<别人>/*-build`，一人就 12G）：只列出来报给用户，不删也不劝，让他找那边的人。
- **数据库快照会顶掉大块**：`state.db` 已 ~1.9G，`watchdog_backups` 按 `MAX_BACKUPS=3` 常留 3 份(5.5G)＋`state_backups` 在线一份(1.9G)＝7G 量级。腾空间时先删旧的两三份（root 属主走宿主 SSH），别去改 `MAX_BACKUPS` 或删最新那份。
- **报数分两段**：先把自己清掉的安全项（缓存/旧备份/未用镜像）清完并报「X → Y G」；再把要拍板的大件每条一行（大小＋是什么＋删了会怎样）挑 2–3 条问，别把清单甩一屏。

## pitfall

- **自动巡检没响不代表盘不紧**：`/opt/data/scripts/hre_disk_guard.py` 的阈值是 85% WARN（只告警）、90% CRIT（只把 watchdog 快照剪到留 1 份）、95% PANIC。盘在 80%~84% 时它一直静默，用户却可能已经觉得只到 30G 了；回话时同时给 Available 和占用率两个数，别拿「巡检没报」当证据。
- **删前先 `stat -c '%U:%G %a' <路径>` 看属主**：hermes 是 uid 999、无 sudo，`root:root 600` 的备份直接 `rm` 必报 Permission denied。先查有没有 vault SSH root（`ssh -i <SSH私钥路径> root@<host> 'rm -f ...'`，容器内 `/opt/data` 对应宿主机 `/opt/hermes-agent/data`），有就删掉并用 `df` 验证生效；只有确实无任何 root 路径时才如实报，不要把它算进已腾空间，也不要为凑线去动用户数据。
- **腾空达标要靠轮换，不靠一次性删到见底**：备份留几份是可恢复性的底线，删光最新份省下的空间远不值一次无法恢复。到不了线就明确差多少、卡在哪，交给用户拍板。
- **备份轮换策略要写进备份脚本，别每次手动盘**：手动记「每类留 N 份」每次都要重新翻目录，迟早漏。在生成备份的脚本里直接加保留 N 份的清理，让它自剪。
- **终端工具拦 `nohup`/`setsid`/后台包装**：要在后台跑清理或守望脚本，用 `terminal(background=true)` 或把后台写进 `.sh` 再调，别在前台 shell 里套包装（会被工具拒）。
- **「首日每日消耗为空」是机制不是缺项**：如果是给账单/消耗台账腾地方，别把首日空的差分列当 bug 去修——两天快照才有差分，这条归 `api-credit-monitoring` 的日消耗台账处理。

## pitfall（续）

- **删本地备份前必须逐类过云端闸门**：用户让「先备到网盘再删本地」时，先用网盘 CLI `ls` 对应目录，核对最新一份的日期+大小与本地一致才删；云端缺的类整类跳过。删掉未上云的类＝永久丢恢复点。
- **报「能清 N G」之前逐目录核实属性**：先分清是缓存/旧备份（可清）还是工具链本体/依赖（不能算），再报数字。踩点：2026-12-17 13:15 把 12.5G 工具链当可清缓存报给用户，被当场纠正；又说「34G 被删文件占着」，其实那是宿主其他目录的账。容器里看不到的账（docker 层、宿主 `/opt`）去宿主查，不许拿容器内 `du` 拼宿主的账。
- **删除后留回收站，先报数量再问他清不清**：删网盘/云端内容一律走回收站路径，汇报时写清「共 N 项，可恢复」。踩点：2026-12-18 01:37 夸克删 81 个影视目录，靠回收站兜着。
- **删除范围只按原话，超范围的类别单独问**：他说删「电视剧」，删到电影、动漫就是越界。动手前先只读清点并列出类别数量，让他点头。踩点：2026-12-18 01:22 只说电视剧，我删了 81 个影视目录（含电影、动漫）。
- **删完别信直觉算账，以 `df -h` Available 为准**：文件删除对 Available 的生效有延迟、还受在写进程影响，删 X 未必立刻涨 X。报数只报删除前后的真实读数，够不到用户给的线就明确报差多少、卡在哪个大头，交回用户拍板，别为凑线去删 venv / 应用本体。

## 新挂上的云盘：挂载点、容量对账与保留块

用户说「买了块 N G 的云硬盘」时，先只读核对 `lsblk` / `df -hT` / `blkid`，再动 fstab。

- **云平台自动写入 `/etc/fstab` 的挂载点常是相对路径**（如 `data/disk`），重启后 cwd 不对就挂不上。改前 `cp /etc/fstab /etc/fstab.bak-$(date +%Y%m%d%H%M%S)`；改成绝对路径并加 `nofail`：`UUID=<uuid> /root/data/disk ext4 defaults,nofail 0 2`。UUID 用 `blkid <设备>` 取，别写设备名（`/dev/vdb` 重启可能漂）。原文件里可能同时留着云平台那条，改完用 Python 把重复条目删干净，再 `umount <挂载点> && mount -a` 验证挂回来了（`df -h` 复核），别只 `mount -a`。
- **`nofail` 的代价是静默回落**：若挂载点是业务写盘目标（照片暂存、数据目录），盘没挂上时 `nofail` 会让进程默默写进系统盘的同名空目录。要 fail-closed：空目录权限置 `000`（或 `chattr +i`），由挂载成功后的 systemd unit 恢复可写，并加 `RequiresMountsFor=`；判定挂没挂用 `findmnt -T <路径> -o SOURCE,UUID` 看是不是那块盘，不信「目录存在」，也不信 `ls` 有内容。
- **标称容量对不了账时按三层拆**：`blockdev --getsize64 <设备>`（厂商标称字节，200G = 214,748,364,800）→ `dumpe2fs -h <设备>`（Block count × Block size 与 inode 数算出元数据，常见 3~4G）→ `df -h`（总量已扣元数据）。差额里最大的一项往往是 ext4 默认 5% 保留块（看 `Reserved block count`）。
- **保留块按用途调，不是越大越好**：单用户、只给 root 用的数据盘直接 `tune2fs -m 1 <设备>`，在线生效、不动数据，`df -h` 立刻能多出约 8G（200G 盘）；`dumpe2fs -h` 复核 `Reserved block count` 变了算数。降到 0 不留 fsck/碎片缓冲，最低 1%。
- **新盘挂在宿主机，Docker 容器里看不见**：docker 的 bind 是 private 传播，宿主机上后加的 `mount --bind`（甚至往 `/opt/hermes-agent/data` 下建的挂载）不会传进正在跑的容器——宿主机 `df`/`findmnt` 一切正常，容器里 `df -h /opt/data/<新目录>` 还是老盘。判据只有一条：**在容器里 `df` 看到新容量才算通**。
- **不重建容器把新盘接进去**（宿主机 root 执行，容器 init pid 和主次设备号现查）：
  ```bash
  PID=$(docker inspect -f '{{.State.Pid}}' <容器>)
  MAJMIN=$(lsblk -no MAJ:MIN /dev/vdb)   # 容器 /dev 下通常没有这个设备节点
  nsenter -t $PID -m sh -c "mknod /dev/vdb b ${MAJMIN%%:*} ${MAJMIN##*:} 2>/dev/null; mount /dev/vdb /opt/data/pv-extra && echo MOUNTED"
  ```
  宿主机已经挂过的同一块 ext4 在容器 mntns 里再挂一次可行（别两侧同写）；`nsenter -m` 里路径按容器根解析，宿主路径（如 `/root/...`）当 source 会报 does not exist，要用 `/dev/<盘>`。
- **这种 mount 不持久**：宿主机 `fstab` 只管宿主机开机挂载；容器重启后 mntns 里的 mount 消失，`/opt/data/<目录>` 退回成空目录（数据还在盘上但看不见）。长期用要在宿主机加开机/定时复挂（如 systemd 或定时 `nsenter` 检测），或以后重建容器时把它写成 `-v`。

## 相关

- 云端备份验证命令、BaiduPCS-Go 路径、容器/宿主机映射：`references/cloud-backup-verification.md`
- 无 root 下的操作、进程脱终端、缓存清道夫：`rootless-service-ops`
- 备份该打什么、留几份、如何验可恢复：`server-disaster-recovery`
