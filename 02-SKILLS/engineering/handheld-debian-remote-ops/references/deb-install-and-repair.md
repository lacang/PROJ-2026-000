# 远程装 deb 与修依赖配方

给跑 Debian 的掌机批量装 deb 包的可复制流程。核心约束见 SKILL.md：走 Mac 跳板、大文件放 `/home/admin/`、传完校验、长超时后台、一次 SSH 跑完整链。

## 1. 打包（本机侧）
把要装的 deb 收进一个目录再 tar，减少传输握手次数：
```bash
STAGE=/path/to/stage; rm -rf "$STAGE"; mkdir -p "$STAGE/all"
cp <deb源目录>/*.deb "$STAGE/all/"
cd "$STAGE" && tar czf zero-fun.tar.gz all
sha256sum zero-fun.tar.gz
```

## 2. 传到 Mac 再中转掌机
```bash
scp -q zero-fun.tar.gz mac:/tmp/zero-fun.tar.gz
# 续传（支持断点），目标放 /home/admin 不是 /tmp
rsync -P --partial -e "ssh $OPTS" /tmp/zero-fun.tar.gz \
  admin@192.168.31.235:/home/admin/zero-fun.tar.gz
```
`$OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ConnectTimeout=180 -o ServerAliveInterval=30 -o ServerAliveCountMax=20 -i ~/.ssh/cardputer_zero_ed25519"`

## 3. 掌机侧一体化脚本（写成文件再执行，避免引号地狱）
```bash
# remote.sh — scp 到 /home/admin/remote.sh 后 ssh 'bash /home/admin/remote.sh'
echo "-- 校验 --"
md5sum /home/admin/zero-fun.tar.gz   # 对比 Mac 侧 md5 -q
ls -l /home/admin/zero-fun.tar.gz     # 对比字节数
echo "-- 解压 --"
cd /home/admin && rm -rf zero-fun-x && mkdir zero-fun-x && \
  tar xzf zero-fun.tar.gz -C zero-fun-x
echo "-- 安装 --"
cd /home/admin/zero-fun-x && sudo -n dpkg -i all/*.deb 2>&1 | tail -70
echo "-- 修依赖 --"
sudo -n DEBIAN_FRONTEND=noninteractive apt-get -f install -y 2>&1 | tail -30
sudo -n dpkg --configure -a 2>&1 | tail -30
```
Mac 侧包装器（`probe.sh`）：两跳 scp+ssh，后台跑，输出写日志。

## 4. 依赖装不上时的修复
- 根因常是 apt 源慢导致下载假死，不是包本身坏。先换国内镜像：
  ```bash
  sudo -n cp /etc/apt/sources.list.d/debian.sources{,.bak}
  sudo -n sed -i 's|deb.debian.org|mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list.d/debian.sources
  sudo -n apt-get update
  ```
- 若旧 apt 还占锁假死：杀 PID + `sudo -n fuser -k /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock`，再 `dpkg --configure -a`。
- 换源后重跑第 3 步的修依赖段，`apt-cache depends <pkg>` 可列出具体缺哪些。

## 5. 收尾核验
```bash
dpkg -l | grep -c '^ii'                 # 已装总数
dpkg -l | grep '^iU'                    # 半配置，应为空
dpkg -l | grep "^ii  <pkg> "            # 逐包确认
ls /usr/share/APPLaunch/applications/*.desktop | wc -l   # 桌面入口数
systemctl --user restart APPLaunch.service               # 刷新桌面图标
rm -f /home/admin/zero-fun.tar.gz && rm -rf /home/admin/zero-fun-x
```

## 坑
- WiFi 传大文件会静默断流：只比 scp 退出码会漏，必须比两端字节数+MD5。
- 掌机 load 10+ 时 SSH 卡在 banner exchange：给足 `ConnectTimeout`/心跳，长命令后台化，不要前台干等。
- `grep -E '^ii  <pkg> '` 里包名后要有两个空格，`dpkg -l` 状态列与包名列固定宽度；用 `awk '{print $2,$3}'` 更稳。
