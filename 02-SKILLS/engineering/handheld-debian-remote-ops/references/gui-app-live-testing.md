# 掌机 GUI 应用真机实测（看画面 + 测交互）

适用：用户要“上手测一下这几个软件”，验收标准是真实画面 + 按键有响应，不只是进程活着（后者见 SKILL.md「实际跑应用验证」的 rc=124 判据）。

## 先判应用画在哪里（决定用哪条抓图通道，别在错通道上耗）
- 看测试进程打开的设备：`ls -l /proc/<pid>/fd | grep -E 'fb0|drm|wayland'`。
- 画到 `/dev/fb0` 的（嵌入式小 LCD，如 320×170 RGB565 MIPI 屏）：不走 labwc compositor，`wlrctl toplevel list` 列不到，`grim` 抓到的是桌面、不含该应用画面。别在 wayland 抓图上耗。
- 画到 compositor 的：从 labwc 进程 environ 取 `WAYLAND_DISPLAY` 再 `grim`。注意 `wayland-0` 才是真 compositor，`wayland-1` 常连不上；抓到的是整块输出（如 1920×1080），应用窗口要在其中定位或裁剪。

## 通道一：应用自带 debug/lab 通道（最省事，优先）
- 有些新版应用带 lab 模式 + debug 工具（如 `qintian --lab` + `qintian-debug status|screen|key`）。启 lab 进程后用 debug 工具读状态、抓屏、发键，全程不碰实体键盘、不用注入。
- `screen` 输出常是直接可用的 PNG（先 `file` 或看魔数确认是 `89 50 4e 47`，别当裸帧解析）；scp 回本地用 vision_analyze 看。
- 用 `key` 发键值测页面切换，每步后 `status`/`screen` 核对页面是否真的变了。

## 通道二：直读 framebuffer 抓图（画在 fb0 的应用）
- `fbset` 确认 `/dev/fb0` 尺寸和 bpp（如 320×170、16bpp = RGB565，帧大小 = `w*h*2` 字节）。
- Python 直读转 PNG：读满帧字节，按 RGB565 拆 5/6/5 位再左移补到 8 位，PIL `Image.frombytes('RGB',(w,h),out)` 存盘。别用 `screendump`，其参数常与本机不匹配。
- 拉回本地放大（如 NEAREST 4×）再 vision_analyze——小屏原图中文看不清。

## 通道三：uinput 虚拟键盘注入按键（必须测实体按键响应时）
- 前提探查：`ls /dev/uinput`、`python3 -c 'import evdev'`，确认应用读的输入设备（`/dev/input/by-path/...`；实体键盘常是 tca8418c/eventN）。
- 手法：`evdev.UInput` 造虚拟键盘 → 把应用读的那个 by-path symlink 临时改指向虚拟设备 → 启动应用 → `ui.write(...)` 注入目标键 → 抓前后两帧用 `PIL.ImageChops.difference` 对比确认画面变化 → **在 finally 里把 symlink 还原成原值**。
- symlink 必须还原，否则后续实体键盘失效；还原写进 finally，异常也执行。

## 收尾与验收
- 每个应用至少三样：能启动（进程/status 正常）、画面正常（PNG 非空、vision_analyze 见真实界面非黑白屏、中文无乱码）、按键有响应（发键后页面/状态变化）。
- 测完 kill 所有测试进程、核对 by-path 已还原到实体键盘、确认无关常驻服务（如充电常亮）仍 active。
- 截图拉回本地存档，汇报时给路径，别只说“测过了”。
