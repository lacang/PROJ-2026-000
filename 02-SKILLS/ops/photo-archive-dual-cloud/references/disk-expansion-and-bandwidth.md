# 扩容盘接进容器 + 上行带宽上限判定（PhotoVault 实操）

## A. 云控制台加了数据盘，容器里看不到

症状：用户说「我又买了 200G」，但容器 `df -h /` 一点没变。宿主机 `lsblk` 里新盘（如 `/dev/vdb`，ext4）早就挂好了（如 `/root/data/disk`），容器里既没设备节点也没挂载点。

- 宿主机通道：`ssh -i <SSH私钥路径> root@<服务器IP>`。`ag` 用户 + `.ag_server_pass` 的密码路走不通（SSH_ASKPASS 也救不了），别在那上面耗。宿主机跑 Docker，本容器是 `dc18d86276bd`，`/opt/data` 是宿主机 `/opt/hermes-agent/data` 的 bind mount。
- **宿主机上新加的 mount 不会传播进运行中的容器**（Docker bind 是 private propagation）。在宿主机 `/opt/hermes-agent/data/xxx` 下 `mount --bind` 一个盘，容器里看这个目录还是同一块旧盘上的空目录。
- 容器内也挂不了：没有 CAP_SYS_ADMIN，`mknod`/`mount` 直接被拒。
- 解法：**从宿主机 nsenter 进容器的 mount namespace 里挂**（宿主机 root 有掉这个 namespace 的 CAP_SYS_ADMIN）：
  ```bash
  PID=$(docker inspect -f '{{.State.Pid}}' dc18d86276bd)
  # 设备号：lsblk -o NAME,MAJ:MIN 看 vdb 的 major/minor（如 253:16）
  nsenter -t $PID -m sh -c 'mknod /dev/vdb b 253 16 2>/dev/null; mount /dev/vdb /opt/data/pv-extra && echo MOUNTED'
  ```
  挂完容器里 `df -h /opt/data/pv-extra` 应显示新盘容量。
- **挂载持久化**（容器重启就没了）：宿主机装一个 60 秒周期 timer，检查容器内 `/proc/mounts` 没有就重挂：
  ```bash
  # /usr/local/bin/pv-extra-mount.sh：docker inspect 拿 PID → nsenter -t $PID -m sh -c 'grep -q " /opt/data/pv-extra " /proc/mounts || { [ -e /dev/vdb ] || mknod /dev/vdb b 253 16; mount /dev/vdb /opt/data/pv-extra; }'
  # pv-extra-mount.service (Type=oneshot) + pv-extra-mount.timer (OnBootSec=30s, OnUnitActiveSec=60s)
  systemctl daemon-reload && systemctl enable --now pv-extra-mount.timer
  ```
- 新盘根目录属 root，容器进程是 `hermes`（uid 999 / gid 987）：宿主机先 `chown -R 999:987 <挂载点>/<子目录>`，否则容器里 `cp` 静默失败、`du` 只有 4.0K。

## B. 把 staging 迁到新盘（正在跑的流水线要停机半步）

1. 停：`kill` 掉 `pv_resume.sh` 与 `pipeline.cli sync`。**同时临时 `mv etc/icloud.env etc/icloud.env.hold`**，让 30 分钟续跑 cron 的守护脚本早退（否则拷贝期间它又被拉起、在旧目录继续下）；迁完 `mv` 回来，`grep -q '^APPLE_ID=.' etc/icloud.env || exit 0` 是脚本自带的闸。
2. 拷：容器里没有 rsync，用 `cp -a --sparse=always <旧>/ . <新>/`。注意 `du -sh` 看实占（63G）、`du -sh --apparent-size` 看逻辑大小（100G，含稀疏占位），别拿逻辑大小估时间。本机盘到盘 ~150MB/s。
3. 改 `etc/config.json` 的 `icloud.staging_dir` 为新路径（先 `cp config.json config.json.bak-<时间>`）。代码里 `STAGING = CFG["icloud"]["staging_dir"]`，没有硬编码路径，改配置即可。
4. 校验：两边 `find -type f` 的相对路径排序后 `diff` 为空再 `rm -rf` 旧 staging（释放旧盘空间），恢复 `icloud.env`，后台重启 `pv_resume.sh`；日志出现「下载等待：staging 待传 xxGB」且路径正确即生效。

## C. 上行带宽天花板与掉速分因（PhotoVault 实操）

### C1. 先量出口

- 卡「怎么还这么慢」时先量本机出口，别继续调线程数：
  ```python
  # /sys/class/net/eth0/statistics/tx_bytes（或 /proc/net/dev eth0 tx）隔 5–15 秒做差 → MB/s
  ```
  实测跑满 16 线程时 tx 约 1.9 MB/s（≈15Mbps），线程再加也上不去。**但别把某个 MB/s 数字当封顶阈值**：判「封顶」要看 tx 是否长期顶住不动、成功字节 ≈ tx。
- 物理 ETA 这么算：剩 18,000 张、`sum(size_bytes)` 约 280GB，双云各传一份 = 560GB ÷ 6.8GB/小时 ≈ 82 小时。够不到「1000 张/小时」就直说瓶颈在带宽，给两条路：① 云控制台升级实例带宽（50Mbps≈1 天，100Mbps≈12 小时，费用要用户去调）；② 分机器：一台机管一个网盘，各吃自己的上行；或接受多天。别在软件上空转，也别把多天 ETA 报成正常。
- 验证降级要说清：百度返回的 md5 是扰乱值、夸克不给 md5 → 「轻量校验」实际只剩 size 比对，`verified_hash` 只在 ~2% 抽样回读通过时写。降级必须当面告诉用户，并给「改回整包回读（速度掉一半）」的回退选项。

### C2. 封顶 vs 链路丢包 vs 单家限流：三把尺子

1. **TCP 重传率**（本机最直接的丢包证据）：`/proc/net/snmp` 的 `Tcp:` 行里 `OutSegs` / `RetransSegs` 隔 5 秒做差，重传占比 >5% 就是路径在丢包（实测 35% 时吞吐只剩 ~0.35MB/s，同时百度、夸克一起慢）。
2. **大包 ping + 宿主机对照**：`ping -c 15 -i 0.2 -s 1400 -q 223.5.5.5` 与小包对比；同一命令在宿主机（`ssh -i <SSH私钥路径> root@<服务器IP>`）再跑一次。宿主机和容器都丢 → 丢在虚拟机之外；网卡 `tx_dropped`/`tx_errors` 都是 0 → 不在本机网卡。
3. **换目的地 / 换服务对照**：单流传 6MB 到百度（`bdpan upload`）与夸克（`node quark-drive.cjs upload`）各自计时，再测一次下载；要排除「单家服务端限速」再补两个无关第三方（如 qq.com、postman-echo）各传一个 1–8MiB。实测四家单流都落在 0.075–0.106MB/s、下行正常 → 是自家出口/链路，不是某家网盘限流；百度那串 HTTP 500 / errno 31233 read request body timeout / TLS 超时是我们传得太慢、对端读请求体超时的果。
4. **空载 vs 加载对照（分清「链路本身丢包」还是「我们把队列挤爆」）**：先停干净上传等 tx 归零，`ping -c 100 -s 1400 -q 223.5.5.5` 应 0% 丢包；再起单流、并发 12、并仿 16 三档各测一次重传率和大包丢包。实测梯级：空载 0% → 单流 4%、重传 31% → 12 并发 12.6%、重传 27.7%（6 分钟 0 完成、2 次上传失败）→ 16 并发 20–40%、重传 35%。丢包随在途条数单调上升、小包不丢大包丢 = 出口队列尾丢/上联拥塞，不是单条流本身坏。
5. **排除本地代理**：同一文件加/不加 `NO_PROXY=*` 测同一速度，且 `/proc/net/tcp` 里上传进程直连国内 IP:443（不经 127.0.0.1:7890）→ 代理不在路上，别再往 mihomo 上猜。
- Cloudflare `__up` 从大陆测上传极慢或超时，不能当出口带宽判据。
- 业务还在跑时做的单流测速只量到「一份份额」，不是总容量；要测容量得先停/暂停业务（见下）。

### C3. 暂停业务测空载的坑

- **SIGSTOP 只停用户态**：内核 TCP 仍会给已发出未确认的段重传，tx 不会掉到 0（停完 tx 还有 0.4–0.5MB/s 很正常）。确认是否真空载看 `/proc/net/tcp` 的 `tx_queue` 合计 ≈ 0，别拿 tx 还高当成「还有别的程序在传」。
- **命令超时中断时 CONT 那半段不会执行**，被 STOP 的进程会一直挂着、流水线就此冻住。每次 STOP 后 `ps -eo pid,stat,cmd | awk '$2 ~ /^T/'` 确认无残留 T 状态，有就 `kill -CONT`。
- `pgrep -f` / `pkill -f` 会匹配到自己这条 bash（含关键字就中），统一用括号技巧：`pgrep -f '[p]ipeline.cli sync'`、`pkill -f '[s]pdtest'`。
- `timeout N bdpan upload ...` 可能挂到工具超时：timeout 只杀父进程，子进程仍占着 stdout 管道。输出重定向到文件并加 `</dev/null`，或更短 timeout 后清残留子进程。

### C4. 定论是链路丢包之后（本机修不了就交上游）

- **说准机制，别混称「限速」**：本机网卡 counters 全 0、无 tc/iptables 时叫「这台机器限速」会被用户当场驳回。说「路径丢包，单流重传 31%，有效上行 0.35MB/s，并发降级只是止血」，每条都给能区分候选的实测数字。
- **本机缓解**：并发 16→6（两云各 3）、派单节流 0.5s/条、失败冷却 300–420s、去掉整文件重试。实测 6 并发零失败但只有约 120 张/小时，说明本机修不回来，这条结论要写进汇报。
- **给机房/云厂商的交接手册**（放项目目录 `UPLINK-HANDOFF-<日期>.md`，汇报里给路径）：一句话结论带数字；证据表（场景/命令/结果/证据文件）；已排除项（tc/iptables、网卡 counters、本地代理、单一云商、空载不丢）；请对方查的事（实例上行限速/QoS 尾丢、端口 output drops 与 pause/CRC、PMTUD 黑洞、变更时刻前后链路事件、双向 MTR、1 分钟抓包）；空载复现命令；本机已做缓解。不含任何凭证。
- **实测别和 sync 绑死**：测量脚本被动采集台账 `uploaded_at` 增量 + `/proc/net/dev` + `/proc/net/snmp` + 大包 ping，不负责拉起 sync。sync 用 `venv/bin/python -m pipeline.cli sync --fast --seconds <N>` 自己到点退出，计时窗口对齐它的结束时间。
- **收到 SIGTERM 的 sync 不会马上退**：它「停止派单、收尾在途」，在途 bdpan 卡 TLS 超时里空转；按 pid 逐个 `kill -9`（连 `bdpan`/`bdpan.real` 子进程）再起新的，别以为日志写了停止就已经干净。
- **实测和 sync 挂持久后台**：用 `terminal(background=True, notify_on_complete=True)` 起并记 pid，别挂在子代理或一次性会话里；会话一结束整组子进程收 SIGTERM（日志现「收到停止信号」，实测跑到第 3 分钟断掉），汇报前 `ps -p <pid>` 复核进程真在跑，别假定还活着。
- **用户催「还没结果」**：先给已有定论、再给还在跑的实测和出数时刻，别等整段实测跑完才开口。
