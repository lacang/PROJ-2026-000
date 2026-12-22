# Mac 反向隧道（服务器 127.0.0.1:2222 → Mac 22）

Mac 上以 xuanbo 身份跑；key 是 `~/.ssh/tunnel_key`（tunnel@<服务器IP> 只认这把，不认容器的 mac_ed25519）。

```bash
pkill -f "R 2222:127.0.0.1:22" 2>/dev/null; sleep 1
nohup caffeinate -dimsu bash -c 'while true; do ssh -i ~/.ssh/tunnel_key -R 2222:127.0.0.1:22 -N -o ServerAliveInterval=15 -o ServerAliveCountMax=3 -o ExitOnForwardFailure=yes -o StrictHostKeyChecking=no tunnel@<服务器IP>; sleep 3; done' >/tmp/hermes.log 2>&1 &
disown 2>/dev/null; sleep 2; cat /tmp/hermes.log
```

- 脚本可放到服务器 `/srv/www/sleep-radio/t.sh`（0644，无认证）；Mac 端只跑一行取脚本执行即可，避开在聊天里粘长命令。
- 服务器端核验：`ss -ltnp | grep 2222` 应见 sshd 监听 `127.0.0.1:2222`；随后容器里 `ssh mac uptime` 能回。
- 服务器 `/etc/ssh/sshd_config.d/00-gatewayports.conf` 里 `GatewayPorts no`，隧道只绑 loopback，避开 tailscaled 占着的 `tailscale0:2222`。
- Mac 没有 `timeout` 命令；需要限时就用 python subprocess。
