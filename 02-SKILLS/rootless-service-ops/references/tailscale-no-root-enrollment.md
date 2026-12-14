# 无 root 主机加入 Tailscale（用户态模式）

适用：受限主机想进 tailnet 供远程 SSH，但没有 sudo/sudoers、su 密码也没有，官方 `install.sh` 一跑就报 "needs to run commands as root"。

## 装：别用 install.sh，用静态 tarball + 用户态网络

从 `https://pkgs.tailscale.com/stable/` 取 `tailscale_<ver>_amd64.tgz`（走代理也能下），解压到独立目录如 `/opt/data/apps/tailscale/`：`tailscaled`、`tailscale` 两个二进制都在包里，无需 root。

启动时必须加 `--tun=userspace-networking`——没有 root 建不了 TUN 设备，这是用户态模式的关键开关：

```sh
DIR=/opt/data/apps/tailscale
export TAILSCALE_SOCKET="$DIR/tailscaled.sock"
nohup "$DIR/tailscaled" \
  --tun=userspace-networking \
  --statedir="$DIR/state" --state="$DIR/state/tailscaled.state" \
  --socket="$DIR/tailscaled.sock" >> "$DIR/tailscaled.log" 2>&1 &
```

启动脚本用 `nohup ... &`，**不要用 `exec`**：`exec` 会把 shell 替换成前台进程，直接跑会占住终端、会话结束就没了。

## 坑：客户端默认找错 socket，必须显式 --socket

tailscaled 用自定义 `--socket=` 起来后，`tailscale` 客户端仍默认去连 `/var/run/tailscale/tailscaled.sock`，报 `Failed to connect to local Tailscale daemon ... no such file or directory`。`export TAILSCALE_SOCKET` 在有些版本/调用路径下不生效，**最稳是每次显式带 flag**：

```sh
$DIR/tailscale --socket=$DIR/tailscaled.sock status
```

做一个 `ts.sh` 包装（`exec .../tailscale --socket=... "$@"`），之后所有查询都走它，别在每条命令里重复。部署后**立刻用显式 --socket 查一次 status** 验证，别只看进程在不在。

## 授权：网页 auth URL 被挡回登录页时，走控制台生成一次性 key

`tailscale up` 打印的网页授权链接常会跳到 `login.tailscale.com` 要求另登一次，等于要重新登录。正路：在用户**已登录的浏览器控制台**（Settings → Auth keys）用 CDP 生成一次性、短期、single-use 的 auth key，再 `tailscale up --authkey=<key>`。key 用完即删，两端临时文件都清掉，绝不回显、不写报告。见 `remote-browser-cdp-ops`。

## 验收：认状态字段和真实连接，不认"配置写进去了"

```sh
ts.sh status --json   # BackendState=Running、Self.Online=true、Self.Addresses 有 100.x
```

- 用户态模式的出口是 UDP/DERP，中继可能在境外、延迟上百 ms，属正常。
- tailnet 里只有一台时没有 peer 可 ping；self-ping 返回自己地址也正常。**没有对端可 ping 不是失败**，别编一个"ping 通其他节点"。
- 子代理/后台报告说"已开 SSH / 已连接"必须自己实盘复核：`tailscale status --json` 里 `Self.RunSSH`、`ss -tln | grep :22`、从 100.x 地址真连一次端口。曾出现报告写 `RunSSH=true`、实盘 `RunSSH=None` 且 22 端口 refused 的假成功——配置里 `ssh=true` 不等于 server 真起来。

## 坑：用户态模式没有 sshd，SSH 入站默认起不来

无 root + userspace-networking 下：本机没有 sshd、22 端口无人监听，Tailscale SSH server 也起不来（`RunSSH=None`，即使 prefs 里 `ssh=true`）。所以"加入 tailnet"能成，但 "Mac SSH 进来" 默认不通。

要在这种节点上开 SSH 入站，别指望绑定特权端口 22：起一个**用户态 sshd 监听高端口**（如 2222），只认公钥（禁密码认证），防火墙/配置限制只接受 tailnet 网段 `100.64.0.0/10`。Mac 端仍需装 Tailscale 客户端并登录同账号才能路由进 tailnet，否则连 100.x 都到不了。

## 保活与收尾

本机若无 systemd/cron，进程掉了执行启动脚本恢复；脚本路径与配置文件都放 `/opt/data/apps/tailscale/`。防火墙/端口检查时确认没碰其他生产服务的端口。报告里只写 tailnet 名、设备名、100.x 地址、真实握手结果；密钥与 key 值一律不出现。
