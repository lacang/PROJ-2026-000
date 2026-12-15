# 掌机 GUI 应用「打不开」排障

## 四层排查顺序（别一层查到黑）

现象是「点图标没反应 / 闪退 / 转圈 / 打开就退」时，按 硬件 → 二进制 → 启动器 → 图形环境 逐层排除。每层有确定判据，上一层没排除完不要跳。

### 1. 硬件/设备层
绕开官方 GUI 程序，直接用系统工具测设备本身。
- 摄像头：`rpicam-still -o /tmp/x.jpg -t 2000`，再 `file /tmp/x.jpg` 看到真实 JPEG 即硬件正常。冷启动 + 采集可能 >5s，给足超时，别用 3 秒就判失败。
- 判据：硬件好 → 问题在软件；硬件坏 → 别在 app 上耗。

### 2. 程序二进制层
- `ldd <exe> | grep -i 'not found'` 列缺失动态库。
- 从本机留存的版本库（如 `/home/admin/camdeb/`、`camroot*`）解包 deb 或设 `LD_LIBRARY_PATH`，补库后重跑。
- 若从「缺 .so」变成 `undefined symbol: <某符号>`，说明库找到了但 API 对不上。
- **逐个库版本都缺不同符号 → 二进制编译时的内部库 ABI 与系统任何现存版本都不兼容 → 判定不可修**。此时停止试版本（每试一次都换一个缺失符号，是 ABI 错配的特征，不是差一个库），改用能实现同样功能的替代程序。

### 3. 启动器 / .desktop 图标层
- 继承 labwc 环境后直接跑 `.desktop` 的 `Exec` 命令（环境继承写法见 SKILL.md「实际跑应用验证」）。
- rc=124（timeout 杀）= 窗口持续显示、程序没坏 → 问题在图标配置或残留进程。
- 查图标：`cat /usr/share/APPLaunch/applications/<app>.desktop` 看 `Exec` / `Icon`；图标文件用 `ls -l` 确认存在。
- 查残留：「手动能开、点图标打不开」多是上次的浏览器壳或本地服务占着端口/会话。用 `ss -ltnp | grep <端口>`、`pgrep -af <程序>` 查，清理后重试。

### 4. 图形环境层
- 掌机是 Wayland（labwc 合成器），`DISPLAY=:1` / `WAYLAND_DISPLAY=wayland-1` / `XDG_RUNTIME_DIR=/run/user/1000` 都只在 labwc 主进程的 environ 里。SSH 非登录 shell 没有这些变量，直接跑 GUI 会因缺显示环境失败。必须从 labwc 进程 eval 出来（写法见 SKILL.md）。
- systemd user service（如 APPLaunch.service）的 override 可能注入 `LD_PRELOAD`（如拼音输入 bridge）。排查「点图标才坏」时把它一并继承进去复现，别只在干净环境测。

## 两个修复手段

### A. 坏二进制换替代程序（重定向桌面图标）
适用：官方 app ABI 错配修不好，但有别的程序能实现同样功能（如相机改用 `rpicam-vid ... | ffplay -f mjpeg -i pipe:0`）。
1. 先做出可用的替代脚本并实测：先单独验证采集端能出流（`rpicam-vid --codec mjpeg --inline --output -`），再验证播放端能开窗（`ffplay -f mjpeg -framerate N -i pipe:0`，去掉 ffplay 不认识的参数如 `windowtitle`），最后串成管道。
2. 备份：`sudo -n cp <desktop> <desktop>.bak`
3. 重定向：`sudo -n sed -i 's|^Exec=.*|Exec=/usr/bin/bash /home/admin/<viewer>.sh|' <desktop>`
4. 回读核对：`grep -E '^Name|^Exec' <desktop>`，确认改的是目标图标。
5. 回滚：`sudo -n cp <desktop>.bak <desktop>`。

### B. 启动器加「启动前清残留」
适用：程序本身能跑，但点图标打不开，原因是上次残留的浏览器壳/本地服务占端口。
- 在启动脚本靠前位置注入（python 读改写、`sudo -n` 落盘，改前备份 `.bak`）：
  ```
  pkill -f "http.server <PORT>" 2>/dev/null || true
  pkill -f "<browser> --app=http://127.0.0.1:<PORT>" 2>/dev/null || true
  sleep 0.5
  ```
- `pkill` 模式要精确到端口和 `--app` URL，别用宽泛的 `pkill chromium` 误杀无关实例。
- 注入后从图标的完整路径重启一次验证：端口有 `ss -ltnp` 监听、`curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:<PORT>/` 回 200、浏览器进程 >0、页面标题对得上（`grep -oiE '<title>[^<]*</title>'`）。

## 验收判据（与 SKILL.md 一致）
- rc=124（timeout 杀）= 持续运行 = 真起来了；rc=0 多为秒退或秒出错。
- 报结果前实测具体目标（端口 + HTTP 码 + 标题），别先报喜再改口。
- 给用户报修复时说明改了哪个文件、备份在哪、怎么回滚。
