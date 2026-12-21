# Zero 上跑原版 Flipper Zero 固件（cz-unleashed）—— 不动系统、不双系统

爸爸要的是「原装海豚、能看见能交互、就在 zero 上」。zero 是 arm64 Debian + wf-panel-pi/Wayland，模拟器直接当应用跑，**绝不提双系统 / 换系统 / 缩分区**。

## 来源与安装

- 拆 `on-my-machine-works/kali-on-cardputerzero` release `v0.12.0` 的 `kali-cz-ota-v0.12.0-arm64.tar.xz`（约 31M）。里面有用的只有两个：
  - `./usr/lib/cz-unleashed/panel`（自绘 Wayland wl_shm 客户端，只依赖 libgcc_s、libc）
  - `./usr/lib/cz-unleashed/qemu-system-arm`（aarch64 host 自编，依赖 libglib-2.0-0t64 / libpixman-1-0 / zlib1g，zero 上 dpkg 已有）
  - 其余：`usr/bin/cz-unleashed` 只是 `exec /usr/lib/cz-unleashed/panel "$@"`；`usr/share/czctl/apps/System/flipper-unleashed.fap.sh` 是菜单项声明（name="Flipper Zero Unleashed"、size="320x170"）；`usr/share/doc/cz-unleashed/` 有 README 和 FlipperZeroEmu 的许可证（QEMU 机型来源 `KaraZajac/FlipperZeroEmu`）。
- 装：scp 两个文件到 `/tmp/czu/`，`sudo -n install -d /usr/lib/cz-unleashed` + `sudo -n install -m 755`。运行数据自动落在 `/home/admin/.local/share/cz-unleashed/`（`profile/` 下有 `uart.log`、`engine.log`、`sd.img` 虚拟 SD、`.int/*.settings`）。
- 固件：`DarkFlippers/unleashed-firmware` latest（如 `unlshd-098`），下 `flipper-z-f7-update-<tag>e.tgz`（22M）；tgz 传给掌机用 `ssh zero 'cat > /tmp/fw.tgz' < 本地` 或 scp。

## 启动 / 升固件

```
# 起界面（必须 wayland-0，wayland-1 报 Could not find wayland compositor）
sudo -n -u admin env HOME=/home/admin XDG_RUNTIME_DIR=/run/user/1000 WAYLAND_DISPLAY=wayland-0 nohup /usr/lib/cz-unleashed/panel > /tmp/czu.log 2>&1 &
# 装 / 换固件：先停掉正在跑的，再 --update
sudo -n pkill -u admin -x panel; sleep 1
sudo -n -u admin env HOME=/home/admin XDG_RUNTIME_DIR=/run/user/1000 timeout 180 /usr/lib/cz-unleashed/panel --update /tmp/fw.tgz
```

- 没先停跑着的实例，`--update` 只回 `Flipper Zero Unleashed is already running (close it first or manage from Key 8 Info).` 固件没换。
- 起成功的标志（/tmp/czu.log）：`cz-unleashed: IR nodes tx=/dev/lirc0 rx=/dev/lirc1`、`Wayland wl_shm ready, pid=`、`compositor acknowledged guest frame pid=`。

## 看屏与判定真的在跑

- 桌面输出报 1920x1080（物理屏 320x170）：`grim /tmp/g.png` 后 PIL `ImageChops.difference(im, 黑).getbbox()` 得到非黑框就是 panel 窗口，320x170 居中在 (800,455)-(1120,625)；裁出来再放大。
- **判状态读 guest 日志，别只靠截图**：`~/.local/share/cz-unleashed/profile/uart.log`。boot 成功会依次有 `[I][Core2] Radio stack started`、`[I][AnimationManager] Select 'L1_..._128x64' animation`（海豚动画，如 L1_New_year_128x64）、`SavedStruct Loading "/int/.desktop.settings"`、`[I][FuriHalUsb] USB Mode change done`。
- 320x170 像素画 vision 描述不可靠（会把海豚动画读成电路板/城市）：要细节就把中间 LCD 按 128x64 还原后印 ASCII，或对照 uart.log / 固件资源判断。
- 虚拟 SD 可查可读：`sudo -n mount -o loop,ro ~/.local/share/cz-unleashed/profile/sd.img /mnt`；桌面动画集在 `/mnt/dolphin/L1_*/L2_*/L3_*`，海豚等级/状态 `/mnt/.int/.dolphin.state`，桌面设置 `/mnt/.int/.desktop.settings`（SavedStruct 二进制，手改有风险）。

## 交互（键盘 → Flipper 按键）

- panel 是 Wayland 客户端，labwc 会把虚拟键盘事件转给聚焦的它：python3-evdev 起 `UInput({EV_KEY:[LEFT,RIGHT,UP,DOWN,ENTER,ESC]}, name="vkd")`，写 key 1/0 各带 EV_SYN，注入后截图 md5/bbox 变即被消费。
- `--cli help` 列 Flipper CLI（loader / storage / power / subghz / nfc / ir / input / log / date / ...），`--cli "<cmd>"` 对在跑实例下命令；`--hmp sendkey` 这机型无效果（没有 PS/2 键盘路径）。

## 实屏 vs 隐藏显示口（2026-12-22 踩过）

- 实屏是 `/dev/fb0` 320×170（DRM `card1-SPI-1`），原厂界面是用户级 systemd 服务 `APPLaunch`（`M5CardputerZero-APPLaunch`，直写 fb0）。而 LightDM 拉起的 labwc 会话只有 headless 输出 `NOOP-1` 1920×1080（`wlr-randr` 只列这一个）——panel 起得来、uart.log 显示固件已到桌面、grim 也能截到，但**实屏上看不到**（实屏只有原厂顶栏 `scripts/zero_fb_capture.py` 可证）。别把 headless 上跑通当成爸爸能看见；发他的图要说明是 grim 截的隐藏口。
- 要让海豚上实屏的路子（未验证）：`WLR_BACKENDS=drm WLR_DRM_DEVICES=/dev/dri/card1 WLR_RENDERER=pixman` 起一个真输出到 SPI 屏的 labwc 再 autostart panel；或另做 fb0 镜像层。
- **别停 APPLaunch，也别 `pkill labwc`**：实测 `systemctl --user stop APPLaunch` + `pkill -u admin -x labwc` 之后 SSH 无响应（「Connection timed out during banner exchange」），几分钟后回来主机钥匙变了、登录带 Raspberry Pi 首次开机提示（rptl.io/newuser），状态像被重置重建；原因没查清。要动先确认人能在设备旁恢复。常规 `systemctl --user restart APPLaunch` 没事。
- grim 要在 admin 会话环境下跑：`sudo -n -u admin env HOME=/home/admin XDG_RUNTIME_DIR=/run/user/1000 WAYLAND_DISPLAY=wayland-0 grim /tmp/x.png`（wayland-1 不存在）。uinput 注入按键经 labwc 转给 panel 已验证有效。

## 还没做的（下次接）

- 做成应用菜单图标（flipctl/fap.sh 菜单项、.desktop 进 APPLaunch）让他点开、设好退出键，并写清 `~/.local/share/cz-unleashed` 与 `/usr/lib/cz-unleashed` 可整体删回原状。
