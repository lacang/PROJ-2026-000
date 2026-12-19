---
name: server-traffic-attribution
category: ops
description: "Use when 只读核查服务器公网流量来源与监控统计误差。"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [traffic, bandwidth, read-only, audit, sysstat, docker, monitor]
    related_skills: [remote-browser-cdp-ops, server-disk-reclamation, audit-report-evidence-discipline]
---

# 服务器公网流量归因（只读核查）

## When to Use

- 「服务器流量都花在哪」「按服务/容器/进程分一下」「有没有重复传输」「监控数字准不准」。
- 典型的约束包：不限制流量、不停止服务、不改网络/代理/权限/任何配置、不新增监控系统、只用现有数据、历史查不到就标未知、只为了解结构不做治理。

这是**只读归因**，不是治理工程：只回答「量多大、归谁、准不准」，不顺手装工具、不清日志、不动代理。

## 铁律

- 只用现有数据：云监控既有指标 + 主机 sysstat + `/proc/net/dev` + `docker stats` + `ss` + nginx access log + 代理自带 API。没有 vnstat/nethogs/iftop 就照实说没有，别装。
- 三种口径分开报、互相对账：云监控（可能偏高）、主机网卡计数器（最准，作基准）、容器/进程（只有开机后窗口）。对不上就写对不上。
- 查不到的部分单列「未知」：被轮转的 sysstat 区间、无审计的逐进程历史、失效的指标端点。
- 用户问「有没有重复传输」时，找到就举证，找不到就直说没找到，不为了迎合问题编出结论。

## 步骤

1. **主机网卡计数器（基准）**
   - `sar -n DEV -f /var/log/sysstat/saNN | awk '$2=="eth0"'`：`$5`=rx kB/s、`$6`=tx kB/s，采样周期 600s（10 分钟）→ 日 GB = `sum(kB/s × 600) / 1024 / 1024`。先 `sar -n DEV` 头部确认网卡名和采样间隔，别假设 eth0/600。
   - 先 `ls /var/log/sysstat/` 看保留到哪天：一般只留约 10 天（sa08–sa17），更早的已轮转 → 那段时间主机侧明确标「未知」，不能拿云监控冒充实测。
   - 开机以来的口径用 `/proc/net/dev`（rx 第 2 列、tx 第 10 列，累计字节）。
2. **云监控（有偏差，只作辅助）**
   - 腾讯云走 `remote-browser-cdp-ops` 技能的腾讯云控制台参考页（tencent-cloud-console），两条要点：`Period=60` 才是均值，`Period=300/3600` 是周期内最大值；60s 均值积分仍比主机计数器高 2.0–2.4 倍。
3. **容器分布**
   - `docker stats --no-stream --format "{{.Name}}|{{.NetIO}}"` 是**启动以来累计**，不是速率；配 `uptime` / `docker ps` 的启动时间换算窗口。
   - `docker stats` 把容器间桥接流量各算一遍（如 redis ↔ redis-rest 每小时几百 MB–1 GB 双向），**不出公网**。
4. **内外对账（归因闭合的关键一步）**
   - 各容器 rx 之和 − 容器间内部流量 ≈ 主机 eth0 rx（实测 2.3 GB vs 2.22 GB 吻合）；出向同理。对得上才敢说「按容器分类已闭合」，否则别把 docker stats 直接相加当公网流量报。
5. **进程/连接（只有瞬时）**
   - `ss -tinp` 带 `bytes_sent/bytes_received`，只有当前连接的累计，没有历史；只能佐证当前大头。
   - 容器在独立 netns 时宿主 `ss` 看不到容器内连接：`P=$(docker inspect -f '{{.State.Pid}}' <name>); nsenter -t $P -n ss -tinp`。
   - 容器内以非 root（uid 999）跑 `ss -tinp` 可能一字不出，改在宿主机走 docker exec / nsenter。
6. **各服务自有数据**
   - nginx：`/var/log/nginx/*.access.log` 第 10 列 `body_bytes_sent` 求和 + 按 `$7` top path；自建站点多是几 MB–几十 MB 级，可直接判「可忽略」。
   - mihomo/clash：`GET http://127.0.0.1:<external-controller>/connections` 必须带 `Authorization: Bearer <config 里的 secret>`（不带返回空 connections）；看 `downloadTotal/uploadTotal`（进程启动以来）和逐连接 `metadata.host`/`chains`。
   - cloudflared：`curl localhost:20241/metrics`；quick tunnel（`tunnel --url`）下 `cloudflared_tunnel_total_requests` 全 0，指标不可用，直接说不可用。
7. **大流量事件回溯**
   - 按日、按小时排云监控找峰值小时，再对当时 `gateway.log*` / 业务日志的时间线（单日几十上百 GB 多半是批量下载、模型或依赖安装、镜像生成 / 外传）。
   - 主机侧盖章过的峰值日才写「证实」，只有云监控能看到的写「按云监控、主机无数据、归因推测」。
8. **重复传输三条核查**
   - 容器桥内流量被 `docker stats` 重复呈现 → 不是真实公网重复。
   - 链式代理双跳（`越南A01 > 自动选择 > 节点选择 > xxx`）同一份数据走两遍 → 真实但只算命中链的量。
   - 无公网侧系统性重复的证据 → 直说没找到。

## 吞吐塌陷排查（上传/下载突然变慢，怀疑限流）

量突然掉下去时顺序固定，先排除链路再怪对端：

1. **分桶看拐点**：按 10 分钟/小时把成功数、成功字节、失败数按云（或按目的地）拆开，再拆失败原因。别拿累计数或单个总数下判断——拐点时间对得上最近改了什么（重启、并发调整、磁盘迁移）才是线索。
2. **算重传率**：5 秒内读两次 `/proc/net/snmp`，`Tcp: RetransSegs` 增量 ÷ `OutSegs` 增量。>10% 就是链路在丢包。
3. **看本机网卡有没有丢**：`/sys/class/net/<if>/statistics` 的 `tx_dropped/tx_errors/rx_dropped/rx_errors` 全 0 → 丢在网外（云出口或对端）；有数才查本机驱动/队列。
4. **宿主 vs 容器同窗口比 tx 速率**：两边 `eth0` tx 速率接近 → 没有别的进程/容器抢带宽；宿主明显更高才去查别的服务。容器 `/proc/net/dev` 与宿主 `/sys/class/net/eth0/statistics` 各取两次快照。
5. **上下行分开测**：同机下载正常、上行不行 → 限在上行。单流上传 1–6MB 实测耗时（`curl -w '%{speed_upload}'`，或业务自己的 CLI），再换一个中性目的地（如 `https://speed.cloudflare.com/__up`）区分「对端限速」与「本机出口限速」。
6. **暂停业务再测**：对写进程 `kill -STOP` 后单流测、`kill -CONT` 还原。注意两点：被 STOP 的进程，其内核 socket 的未确认包还会重传，总流量不会掉到 0；并行跑着的诊断子任务也可能在测速占带宽，会污染结果。确认停住要用 `ps -o stat` 看 T 状态，别只看命令跑过。
7. **对端报错的因果别倒置**：上行被限时，对端读不到请求体会返回 `read request body timeout` / `HTTP 500` / TLS 超时——这些是「我们传得太慢」的结果，不能拿来当「对端限流」的证据。
8. **结论落到可验证的层**：说「本机出口被限到约 X Mbps」时，要能给出算它的两个数（有效吞吐 + 重传率）。比带宽更往里的原因（云带宽/流量包/账单）机器里查不到就直说要用户去控制台看。

一条命令跑完第 2–5 项可用 `scripts/uplink_probe.py`（只读）。

## 报数口径

- 先给结论与量级，再给表；表按「日：主机入/出 GB、云监控入/出 GB、比值」列，8 天左右对齐样本、比值稳定才下「系统性偏高」。
- 月度总量必须带「区间 + 样本天数 + 口径」，缺失天如实写。
- 明确写「未改任何配置、未装新工具、全程只读」。

## pitfall

- ssh 登录用 vault root 私钥（`ssh -i <SSH私钥路径> root@<host>`），普通用户密码路线可能早失效；远程命令一律套 `timeout 60`。
- 常驻 headless Chromium 被 OOM / 崩溃带走后，云监控取数直接报连接失败：用同一 `--user-data-dir` 拉起 Chromium、新开控制台 tab、覆写 ws 文件即可，cookie 还在，不用重新扫码。
- 容器里 `/opt/data` 是宿主 `/opt/hermes-agent/data` 的 bind mount：同一份文件两边都可见，但宿主别处的账（docker 层、宿主 /opt）要到宿主查。
- 「上一次报的 GB」如果来自小时点积分，先当错值复核，修正时明确告诉用户旧数字作废。
- 带 `+08:00` 偏移的 ISO 时间戳在 SQL 里做字符串比较时，不能拿 `utcnow()` 的字符串当 `>=` 阈值：比较按数字排序等于把窗口多看了 8 小时，所有「最近 15 分钟」统计会悄悄变大。用同偏移的 tz-aware datetime 生成阈值。
- bash 里 `pgrep -f 'xxx upload'` 会把执行这条命令的 shell 自己也算进去（命令行里含同样字样），改用 `[x]xx upload` 字符类写法，或先去掉 `$$`/`$PPID`。

## 相关

- 云监控 / 账单接口与登录态复用：`remote-browser-cdp-ops` 技能（内置腾讯云控制台参考页 tencent-cloud-console）
- 服务器腾空间与宿主/容器路径：`server-disk-reclamation`
- 审计报告写法：`audit-report-evidence-discipline`
