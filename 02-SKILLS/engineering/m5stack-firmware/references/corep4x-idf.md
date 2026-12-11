# CoreP4X（ESP32-P4）歌词屏固件：ESP-IDF v6.1 路线

M5Stack CoreP4X = ESP32-P4 + 2.64寸 480×480 触摸屏 + 双麦 + 喇叭；本体无 Wi-Fi，靠插入的 Stamp-AddOn C6 模块走 SDIO（ESP-Hosted / `esp_wifi_remote + hosted`）。用户说「我插了模块了有无线」时按 C6/SDIO 处理，别再讲「没有 Wi-Fi」。

## 工具链：官方例程是 ESP-IDF v6.1，不是 PlatformIO
官方 `M5CoreP4X-UserDemo` 是 ESP-IDF v6.1 工程（LVGL + C6 hosted Wi-Fi + 中文 simsun CJK 字体全在组件里）。**先摸清官方例程用什么框架再定工具链**，别默认套 PlatformIO——ESP32-P4 的 PIO 支持与这块板不匹配。锁定 v6.1，不要漂移 tag。

## IDF v6.1 在老 Mac 上的安装坑（无 brew / 无 sudo / 系统 Python 3.9）
- IDF v6.1 要 Python 3.10+，系统 `/usr/bin/python3` 常是 3.9。无 brew/pyenv 时装 python-build-standalone 的 `cpython-3.11.x ... x86_64-apple-darwin-install_only.tar.gz`，解压即用，别改系统 Python。
- 主库走 gitee 镜像 `https://gitee.com/EspressifSystems/esp-idf.git`（`--depth 1 -b v6.1`）比 GitHub 快很多。但 **`.gitmodules` 用相对路径 `../../xxx/yyy.git`，子模块 URL 按 origin 解析**：origin 是 gitee 时子模块会被拼成不存在的 `gitee.com/ThrowTheSwitch/Unity.git`。修法：主库 clone 完后 `git remote set-url origin https://github.com/espressif/esp-idf.git`，再 `git submodule sync --recursive`、`git submodule update --init --depth 1`，子模块走代理拉。
- **别用 global `git config url.<prefix>.insteadOf` 重写来救子模块**：重写会污染仓库 local 的 `submodule.*.url`，越改越乱。若已污染：`git config --local --get-regexp '^submodule\..*\.url$'` 列出后逐个 unset，再 sync。代理用 Mac 本机 `http://127.0.0.1:7890`（容器内那个 172.x 代理实测不通）。
- 装包走国内源（清华源）不挂代理；拉 GitHub 源码/子模块挂本机代理。先判断走哪条路，别一条慢路反复重试。
- 编译/烧录/长时间安装一律 `terminal(background=true)` 丢后台，别在主会话轮询——用户明确反感主会话「一条道串行傻等」。等待窗口并行做静态代码复核。

## 固件结构：独立组件，不动原厂 UI
在官方工程里新建 `components/lyrics_app/`（自带 CMakeLists，注册 SRCS/INCLUDE_DIRS/REQUIRES），只在 `main.cpp` 加两处：include 新头、在 `corep4.start_lvgl_custom_demo();` 之后调一次 `lyrics_app_start(...)`。**改前备份 `main.cpp.bak_lyrics`**，出问题一键回滚。不重写原厂 LVGL UI，减少黑屏风险。
- CMake `REQUIRES`  essentials：`m5_corep4_component corep4_lvgl_ui_out esp_http_client esp_wifi_remote esp_wifi esp_netif esp_timer json nvs_flash`，`PRIV_REQUIRES esp_event`。
- 连接 Wi-Fi 复用官方封装 `corep4.esp32c6_wifi_connect(ssid, pass)`，不从零写无线栈。
- 中文字体符号 `lv_font_simsun_16_cjk` 官方组件里有，直接 `LV_FONT_DECLARE` 用。

## LVGL 与网络任务：用 lv_timer，别依赖 esp_lvgl_port_lock
`esp_lvgl_port_lock` 的签名随 esp_lvgl_port 版本变（`^2.7.2` 是 `lock(disp, timeout)`），版本没锁死时别把它写进代码。**正解：UI 全部在 `lv_timer_create` 回调里建和刷新（本来就在 LVGL 上下文，线程安全）；网络任务只写全局状态并用 mutex 保护**。这样彻底绕开锁 API 的版本风险。
- 网络任务每 250ms 拉伴生机 `/now`，本地推算进度，`cover_ver` 变化才拉 `/cover.bin`。
- 封面是伴生机预转的 RGB565 原始像素（4 字节宽高头 + 流），板端直接建 lv_image descriptor，不需要 JPEG 解码——见 `synced-lyrics-display` 的 `references/mac-companion-bridge.md`。
- 模拟器/设备上的两页 UI（tileview 封面/歌词左右滑、页码圆点、深色背景 bg_opa、headless 截图验证）见 `synced-lyrics-display` 的 `references/lvgl-device-ui.md`。

## WiFi 凭据
钥匙串里的 Wi-Fi 密码在 SSH 非交互环境读不出（`security find-generic-password ... -w` 返回空）。先在配置头里留空密码占位把代码和编译跑通，联网验证前再让用户提供或板端配网。别为了等密码卡住整个编译链路。

## 验证分级（套用 m5stack-firmware 主技能的五级纪律）
编译通过（build_verified）≠ 能连上网 ≠ 歌词/封面真显示（functional_verified）。没上机就只说「可烧录候选」，不说「能用」。真机前先把伴生机接口全部验通（见 bridge 参考的验证顺序），别带着未验证的服务去调固件。
