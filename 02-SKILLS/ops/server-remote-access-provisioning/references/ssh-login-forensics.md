---
title: 查「谁从哪条路登进来的」——SSH 登录审计与密码重置
---

# SSH 登录审计：哪个用户、哪把 key、哪个来源、走的是公网还是内网

## 何时用
用户问「昨天某工具/某 agent 访问服务器，它走的是哪条路」「它是从哪登进来的」，或接入卡密码认证不过、需要判定是密码错还是被锁。

## 步骤（顺序固定）

1. **取 Accepted 行并结构化**。日志会按天轮转，昨天的记录通常在 `/var/log/auth.log.1`（`ls -la /var/log/auth.log*` 先看范围）；纯 systemd 机器改查 `journalctl -u ssh --since … --until …`。
   ```bash
   sudo grep '^2026-12-19' /var/log/auth.log.1 | grep Accepted \
     | sed -E 's/.*Accepted ([a-z-]+) for ([a-z0-9_-]+) from ([0-9.]+).*SHA256:([A-Za-z0-9+/=]+).*/\1 \2 \3 \4/' \
     | sort | uniq -c | sort -rn | head -20
   ```
   输出即「次数 + 认证方式 + 用户 + 来源 IP + 公钥指纹」，一行就能回答是谁、从哪来、几次。
2. **指纹对名字**。日志只给 SHA256，名字在 `authorized_keys` 的 comment 里：把每个用户的 `authorized_keys` 逐行过 `ssh-keygen -lf -`（root 看 `/root/.ssh/authorized_keys`，普通用户看 `/home/<u>/.ssh/authorized_keys`），得到「指纹 + comment」表再与上一步比对。
3. **来源 IP 对机器**。`sudo tailscale status` 列出 tailnet 全部 peer（名字/IP/OS/在线状态）；`100.x` 的 IP 是 tailnet 节点，能直接对上 `codex-environment-N` 这类临时环境名。peer 离线后仍在列表里（标 offline, last seen），别因为连不上就以为查不到。
4. **看时间窗**：同一批登录的起止时间一起报（例如 5 分钟内 31 次），能说明是一次性批处理而不是长期挂着。

## 判定口径（别说过头）

- **内网 vs 公网**：日志里的来源 IP 是 `100.x`（tailnet）就写「走 Tailscale」，是公网 IP 就写「走公网」。这一步日志能定。
- **直连 vs DERP 中转**：日志定不了。`journalctl -u tailscaled | grep magicsock` 里同时有好几个 peer 的 DERP 连接，把某条 derp-N 归到某个 peer 是猜。只能写「走 tailnet，直连还是中转需在对方在线时 `tailscale ping <ip>` 才能确认」。`tailscale netcheck` 可给出本机最近 DERP 和延迟作背景（境外机器常见落到 ord/sfo，150ms+）。
- **主机自己的公网 IP 出现在来源列**：容器经 NAT 出网时源 IP 就是宿主机公网 IP，别当成「外部机器登进来」。
- **同一时段还有别的 key 在登**（例如另一个 bot 从几家云厂商 IP 用另一把 key 登）——分开列，不要混成一条。

## 密码认证失败时的排查顺序

1. `sudo faillock --user <u>`：被锁会明说，没锁就继续。
2. `sudo grep 'Failed password for <u>' /var/log/auth.log | tail`：次数多说明确实在被拒，不是网络问题。
3. 先确认密钥登录可用（`ssh -i <key> <u>@host 'whoami; sudo -n whoami'`），再决定是否重置密码；重置前告知会覆盖现密码、把正在用密码的 agent 踢掉。
4. 重置并当场端到端验证：
   ```bash
   ssh -i <key> <u>@host "sudo -n chpasswd <<< '<u>:<NEW>' && echo SETOK"
   ```
   然后用 pty 脚本喂新密码登一次，确认 `whoami` / `sudo -n whoami` / `hostnamectl --static` 三条都对，再写进凭据表和接入卡。**没验证过的新密码不要写进卡。**
5. 环境没有 sshpass/expect 时用 Python `pty.fork` + `select` 读输出、见到 `assword` 就往 fd 写 `密码+\n`，结束取全部输出（脚本形态见会话 scratch 里的 ssh_pw.py 思路，二十行搞定）。
