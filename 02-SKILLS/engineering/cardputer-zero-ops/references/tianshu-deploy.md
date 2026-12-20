# 天枢部署拓扑与真机通道

## 拓扑（2026-12-20 查实）

- 设备：Cardputer Zero，tailnet 名 `cardputer-zero`，IP `100.92.67.38`，设备端程序 `/usr/bin/tianshu`（deb 包名 `tianshu-zero`）。
- 服务端：宿主机 `<服务器IP>`（VM-0-16-ubuntu，tailnet `100.85.55.62`），`/opt/tianshu/` 放 `gateway.py`、`agent.py`、`speech.py`；系统用户 `tianshu`，`/var/lib/tianshu/.ssh/authorized_keys` 里设备公钥带 `from="100.92.67.38",restrict,command="/usr/bin/sudo -n /usr/bin/python3 -I /opt/tianshu/gateway.py"`；sudoers 在 `/etc/sudoers.d/tianshu-zero`。设备用 `tianshu@100.85.55.62` 走这条受限 SSH。
- 容器内到宿主机 root：`ssh -i <SSH私钥路径> -o BatchMode=yes root@<服务器IP>`（免密可用）。宿主机上 `tailscale status` 能看到设备在线。
- 容器内没有 sshpass/paramiko，ag@ 密码 SSH 走不通；宿主机 root 通道是正路。

## 真机安装通道（2026-12-20 走通）

- 登录：容器直连 `admin@100.92.67.38`，密码 `admin01`（凭据册 88/89 行）。用 `SSH_ASKPASS=<脚本> SSH_ASKPASS_REQUIRE=force DISPLAY=:0 setsid -w ssh ...` 喂密码（脚本 600 放 scratch，不留明文在命令行）。`pi/pi` 不行，横幅「Please note that SSH may not work until a valid user has been set up」是设备常态，不是没配对。
- 设备 admin 有 `NOPASSWD: ALL`，直接 `sudo -n dpkg -i`。别用 `sudo -S` 管道喂密码，工具护栏会拦；失败太多 sshd 会短时重置连接，等几分钟再试。
- 并存安装：`bash build-next.sh` 出 `tianshu-next.deb`（包名 `tianshu-zero-next`，入口 `/usr/bin/tianshu-next`，桌面名「天枢·新版」）；`zero.py` 按 argv[0] 选配置目录 `~/.config/tianshu-next`，首次运行自动拷贝旧目录的 `device`/`known_hosts`。
- **现状**：设备只装 `tianshu-zero-next` 0.3.0-1，老的 `tianshu-zero` 0.2.0 已 purge；仓库 `main` 已 `--no-ff` 合入 `fix/chatgpt-ux`（旧分支保留可回退，未打 tag），默认页就是新版。`.deb` 被 `.gitignore` 排除，仓库里只有源码，装包靠 `build-next.sh` 现场打。交接给 Codex 的接续卡在 `08_System/工程交接/13_天枢0.3.0_接续卡.md`（中转仓 main）。
- 设备侧 `python3 check_chat.py <目录> zero.py`、`python3 test.py zero.py` 是自带离线验证入口；容器里要用 `/usr/local/bin/python3`（有 numpy），`/opt/hermes/.venv/bin/python3` 没有。
- 安装后核对：`dpkg -l | grep tianshu` 两条都在、`/usr/share/APPLaunch/applications/tianshu-next.desktop` 存在、`compile(open(...).read(),...'exec')` 过语法（`/usr/bin` 不可写 py_compile 会报 `__pycache__` 权限错，不是代码错）。
- 截屏取证：设备上 `export XDG_RUNTIME_DIR=/run/user/1000; grim /tmp/shot.png` 再 scp 回来；`/dev/fb0` 是 320×170 16bpp。
- 新版有没有被打开过看 `~/.config/tianshu-next` 是否生成（首次运行才创建），没有＝从没启动过。
