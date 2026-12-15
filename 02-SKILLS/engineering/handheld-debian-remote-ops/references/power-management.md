# 掌机熄屏 / 休眠 / 充电保持唤醒

## 谁在管
- `cz-battery-saver` 服务（`sudo systemctl status cz-battery-saver`，脚本 `/usr/lib/cz-battery-saver/cz-battery-saver.py`，默认配置 `/etc/default/cz-battery-saver`，用户覆盖在 `/var/lib/cz-battery-saver/settings`，改任一个几秒内生效）。
- 它管两类动作，别混为一谈：
  - **低电量关机**：`LOW_BATTERY_PERCENT`，代码 `battery_low()` 已判断 `status != 'Discharging'` 就不关机——充电时本来绝不会因此关机。
  - **熄屏 idle**：背光灭满 `IDLE_DELAY` 秒后 `idle.enter()` 停音频和 launcher，按键/亮屏恢复。用户说的"自动锁屏/锁屏"通常是这个，不是真关机。
- 自动黑屏另有开关：`gsettings get org.gnome.desktop.session idle-delay`（默认 300 秒）。
- 电池状态源：`/sys/class/power_supply/bq27220-0/status`（Charging / Discharging / Full）。

## 充电时不锁屏、不休眠（两处都改，都可回滚）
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
