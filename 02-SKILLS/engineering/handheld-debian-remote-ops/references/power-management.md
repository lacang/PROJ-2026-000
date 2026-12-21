# 掌机熄屏 / 休眠 / 充电保持唤醒

## 谁在管
- `cz-battery-saver` 服务（`sudo systemctl status cz-battery-saver`，脚本 `/usr/lib/cz-battery-saver/cz-battery-saver.py`，默认配置 `/etc/default/cz-battery-saver`，用户覆盖在 `/var/lib/cz-battery-saver/settings`，改任一个几秒内生效）。
- 它管两类动作，别混为一谈：
  - **低电量关机**：`LOW_BATTERY_PERCENT`，代码 `battery_low()` 已判断 `status != 'Discharging'` 就不关机——充电时本来绝不会因此关机。
  - **熄屏 idle**：背光灭满 `IDLE_DELAY` 秒后 `idle.enter()` 停音频和 launcher，按键/亮屏恢复。用户说的"自动锁屏/锁屏"通常是这个，不是真关机。
- **自动锁屏/黑屏有两层，各管各的，别只改 gsettings**：
  - **launcher 的锁屏（真正弹出锁屏图那层）**：`~/.config/cardputerzero/config.json` 里的 `dark_time`。launcher 通过 cp0 config api `GetInt dark_time 30` 读（缺省 30 秒），合法预设 0/10/30/60/120/180/300，`0` = 永不自动锁屏（源码 `screensaver_model.cpp` 的 `should_activate` 要求 `timeout_ms > 0`，0 是彻底不触发）。
  - **桌面会话空闲超时**：`gsettings get org.gnome.desktop.session idle-delay`（默认 300 秒；`cz-charge-awake.sh` 每 10 秒按充/放电在 0/300 之间改它）。只改 idle-delay 关不掉上面那层。
  - **手动锁屏不受两者影响**：按住 TAB 3 秒 / 双击（launcher 手势，`Hold TAB for 3s to lock`）。
  - 开关名别猜：`strings -a /usr/share/APPLaunch/bin/M5CardputerZero-APPLaunch | grep -iE 'dark|timeout|screensaver'`，或 `git clone --depth 1 https://github.com/CardputerZero/launcher` 后 `grep -rn dark_time projects/APPLaunch/main`（预设表在 `main/ui/model/setup_value_policy.hpp`）。
  - **要“永不自动熄屏、随时手动能锁”**：备份 `config.json` → 加 `"dark_time": 0`、`"panel_sleep_time": 0`（保留原 appstore/ssh 等键）→ 必须 `systemctl --user restart APPLaunch.service` 才生效：launcher 启动时把 config.json 读进内存（cp0 ConfigService 缓存），只改文件不重启不生效；restart APPLaunch 只杀当前前台应用，PPID=1 的 tianshu-next 进程不受影响；再把 `cz-charge-awake` 这类把 idle-delay 改回 300 的循环停掉或改成恒 0（`systemctl --user restart cz-charge-awake` 应用新脚本）。验收：静置超过 30 秒不锁屏（`cat /sys/class/backlight/backlight/brightness` 仍 100）、按住 TAB 3 秒仍能手动锁。
  - **改前先看有没有别人在动掌机**：设备上 `ps -eo pid,etime,args | grep -E 'sshd:|tianshu-next'`、`ls -lt /home/admin/*.bin` 看最近在不在连发版本/重启 app（另一个会话可能在部署）；先在服务器侧解当天会话日志搜有没有刚 ssh 到设备 IP 的命令。有人在发版就先等，别和它抢着 restart APPLaunch。
- 电池状态源：`/sys/class/power_supply/bq27220-0/status`（Charging / Discharging / Full）。

## 黑屏 / 回不到 APP 选择页（powerfail-suo 把根分区变只读）
- 现象：按电源键“关机重开”后黑屏、回不到 launcher 桌面，像把什么弄坏了。
- 真因：内核 out-of-tree 模块 `powerfail_suo` 被电源键触发，做紧急关机但不真正断电——`sudo dmesg -T | grep -i powerfail` 能看到 `SysRq U: emergency remount filesystems readonly`、`set backlight brightness to 0`、`assert disabled gpio low`。根文件系统变只读（`mount | grep ' / '` 的 `ro`），系统其实还活着、SSH 照通，但 launcher 什么都写不进去 → 黑屏。不是启动项或权限被改。
- 判断：`mount | grep ' / '` 看 ro/rw；`sudo -n dmesg -T | grep -iE 'powerfail|ext4|read-only'`；`uptime` 输出是 **时:分**（`up 19:02` 是 19 小时，不是 19 分钟，别误判刚重启过）。
- 恢复：`ssh zero 'sync; sudo -n systemctl reboot'`，约 40 秒后回来（cmdline 带 `fsck.repair=yes`，根分区自动 fsck 后 rw 挂载）。验收：`mount` 为 rw、`/sys/class/backlight/backlight/brightness` 恢复 100、`journalctl --user -u APPLaunch` 出现 `[HOME] loading launcher home screen`。M5 的 `dark_time`/`panel_sleep_time`/`idle-delay` 设置重启后保留。
- 查“是不是改坏了启动项”：`sudo -n find /etc /usr/lib/systemd /boot/firmware -xdev -mmin -180 -type f` 对比，另看 `/etc/systemd/system/getty@tty1.service.d/autologin.conf`、`/boot/firmware/cmdline.txt`；部署天枢通常只动 `/usr/bin/tianshu-next` 和它的 desktop/icon。
- 开机直接进 tianshu-next 是 launcher 自己 launch 的（journal 有 `Launching external app: /usr/bin/tianshu-next`），不是 autostart 服务。从 tianshu 回桌面：按 **F10**，或 Tab 菜单选「Q 回桌面」（tianshu 里 Esc 是应用内返回）。launcher 的“长按 ESC 3 秒回桌面”读硬件键状态 `cp0_esc_state`，uinput 虚拟键盘注入测不出效果，别把注入无效当成功能坏了。

## 充电时不锁屏、不休眠（两处都改，都可回滚）
**动手前先查设备是否已有现成服务**（`systemctl --user list-units | grep -iE 'charge|awake|wake'`）——设备可能已经自带 `cz-charge-awake.service` + `~/.local/bin/cz-charge-awake.sh` 在跑，逻辑就是充电 idle-delay=0、拔电 300、每 10s 轮询，已满足需求就别再写、别覆盖。验证这类服务活着的手法：手动 `gsettings set org.gnome.desktop.session idle-delay 0`，若约 10s 后被自动改回 300，说明监控循环在跑；测完让它自己恢复，别留下手动值。
改前先备份：`mkdir -p ~/power-backup-*`，把 py、default 配置、`gsettings get` 的原值各存一份。

1. **电源服务充电时跳过 idle**：在主循环 `elif now - dark_since >= cfg.idle_delay:` 之后、`idle.enter()` 之前加充电判断：
   ```python
   if read(BATTERY + '/status') != 'Discharging':
       dark_since = None  # charging: stay awake
   else:
       idle.enter()
   ```
   用 `sudo -n python3` 做字符串替换写回（免密），已替换过就跳过，别重复插。
2. **充电时不自动黑屏**：加一个 user systemd service 循环读 battery status，`Charging|Full` → `gsettings set org.gnome.desktop.session idle-delay 0`，其余 → `300`，`sleep 10`。service 设 `Restart=always`、`WantedBy=default.target`，`systemctl --user enable --now`。

## 关键坑
- ssh 会话里操作 `systemctl --user` / `gsettings` 必须先导出用户总线，否则连不上 user bus：`export XDG_RUNTIME_DIR=/run/user/$(id -u); export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus`。
- 改完 `sudo -n systemctl restart cz-battery-saver.service`，然后逐项验证：`grep` 改动行在、`systemctl --user is-active`、`gsettings get ... idle-delay` 充电时应为 `uint32 0`、battery status 为 Charging、`systemctl is-active cz-battery-saver`。
- 改的是已安装包内的脚本，apt 升级会覆盖；升级后要重新打补丁或重放备份。
