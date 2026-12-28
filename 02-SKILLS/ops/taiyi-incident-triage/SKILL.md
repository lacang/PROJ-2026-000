---
name: taiyi-incident-triage
category: ops
description: "太医 AIOps 待审批工单与漏执行告警的核查处置"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [太医, AIOps, 审批, 告警, systemd]
    related_skills: [nexus-flow, hermes-runtime-diagnostics, delegated-work-supervision]
---

# 太医 AIOps 工单处置（pending_approval / 漏执行）

太医是跑在宿主机上的自建 AIOps（定时巡检 + 规则 + 自动修复），告警和待审批工单会被盯办 cron 推到微信。

## When to Use

- 盯办 cron 报太医有 pending_approval 工单，主人问「这什么审批 / 批不批 / 你看一下」。
- 主人问太医某个巡检为什么漏跑、某个 timer 为什么 failed、要不要重载。
- 需要读太医库里的 incidents / actions / job_runs 或跑 `taiyi incident resolve` 时。

## 在哪里查

- 宿主机 `ssh -i <SSH私钥路径> root@<服务器IP>`；代码 `/opt/taiyi`，数据 `/opt/taiyi-data`，库 `/opt/taiyi-data/db/taiyi.db`。
- 宿主机没有 `sqlite3` 命令，用 `python3 - <<'EOF'` + `sqlite3` 模块查；时间戳都是 unix 秒，先 `datetime.fromtimestamp` 转成 HH:MM:SS 再看。
- CLI：`/usr/bin/python3 /opt/taiyi/bin/taiyi`，常用 `incident list|show|resolve <ID> --note`、`job <vitals|quick|deep|daily|audit|weekly|tvwatch|efficiency>`、`status`、`rules list`。
- 调度是 systemd：`taiyi-*.timer` 拉起对应的 oneshot `taiyi-*.service`；`taiyi-deep` 这类重活有 `TimeoutStartSec=180`，超时会被 systemd TERM 掉。

## 先分清是哪一种 pending_approval

表 `incidents` 的字段：`id / status / action_id / first_seen / resolved_at / attempts / max_attempts / recurrence / resolution / last_error`。

1. `last_error` 是「重复故障，已停止自动重启，需根因分析」＝同一 fingerprint 24 小时内第 3 次触发，系统主动停手等根因。不是权限没放行。
2. `action_id` 有值但规则校验没过（`action_not_allowed`）才是配置/权限问题。
3. `action_id` 为空的老 pending 是诊断类记录，不是可执行动作，别当审批单去批。

## 批之前必看三处（SQL，只读）

- `incidents`：这单的 action_id、first_seen、last_error、recurrence。
- `actions`：同 `incident_id`（或同 `fingerprint`）的历史执行结果。`status=success` 出现多次、`cooldown` 只是冷却跳过 —— 动作已经自动跑过并成功了。
- `job_runs`：该 job 最近几条 `started_at / finished_at / status / duration_ms`，找漏执行的真实卡点（`status=running` 且 `finished_at` 为空＝被超时杀掉留下的僵尸行）。

**规则：同一个动作已经自动成功执行过多次而告警照旧复发 → 批它只是再空转一遍，不要批。** 去查 job 本身为什么失败/漏跑；把判断和根因说给主人，不要为了清掉一条 pending 就点通过。

## 处置顺序

1. **手动重跑该 job 并计时**：`time timeout 170 /usr/bin/python3 /opt/taiyi/bin/taiyi job deep`。deep 正常 7–14 秒；几十秒以上就是卡住。跑成功会写一条 job_runs success，漏执行检查随后转 ok。
2. **判根因看 CPU 时间和超时**：被 systemd 180s 杀掉但 CPU 只用两三秒＝卡在等 I/O 或网络（宿主机 load 高、swap 占满时常见），不是定时器停摆。`restart_taiyi_timers` 这类「重载定时器」的动作对这种情况无效，而且每次都会 verify active 报成功。
3. **结案用 CLI，别手改 status**：`/usr/bin/python3 /opt/taiyi/bin/taiyi incident resolve <ID> --note "根因 + 证据 + 已做处置 + 下次定时点"`，note 写清手动重跑的结果（如「手动重跑 13 秒成功」）和为什么不走自动动作。
4. **清掉僵尸 run 行**（超时被杀留下的 `status=running`）：`update job_runs set status='failed', finished_at=?, error='...' where id=? and status='running'`，不然看板一直显示在跑。
5. **回复主人**（短、人话）：这条审批的动作是什么、是否已被自动执行过、真正卡点是什么、改了什么、下一次定时几点（deep 是每小时整点过 2 分）。

## 坑

- 动不动就「批」不行：允许的动作是 L1/L2 系统操作，批之前先拿出「它能解决当前症状」的证据。
- `taiyi-deep.service failed` 不等于「定时器死了」：timer 仍是 waiting，是 job 自己超时；`systemctl restart *.timer` 治不了。
- swap 100% 占用但 `free -m` 可用内存还有几 GB 时，不要直接归因内存不足；结合 job 的 CPU 时间与 `journalctl -u taiyi-<job>.service` 时间线定卡点。
- 一次处置只动这单相关的东西：其它 staler pending 不顺手清、不改 allowlist/rules。
- DB 写入前先读一遍再写（SELECT 确认行存在、值符合预期），不留错状态的记录。
