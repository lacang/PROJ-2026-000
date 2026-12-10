---
name: m5-emulator-lvgl-capture
description: Use when 要在 M5 官方 lv_m5_emulator 跑 LVGL 界面并截图取证（无串口/无真机时）。
version: 1.0
author: 大骚鱼
license: 自用
metadata:
  hermes:
    tags: [m5, lvgl, emulator, screenshot, firmware]
---

## When to Use

Mac 没串口、真机烧不了，或需要在 M5 官方 lv_m5_emulator 上验证 LVGL 界面布局并留下截图证据时。

# M5 官方模拟器跑 LVGL 界面并截图取证

真机烧不了（Mac 没串口）时，用官方 lv_m5_emulator + native + SDL2 在 Mac 上跑 LVGL 界面，按窗口 id 截图取证。

## 环境准备

- 所有 Mac 操作走 `ssh mac "zsh -lic '命令'"`，必须带 -lic，否则 brew/pio 找不到。
- PlatformIO：`/usr/bin/pip3 install --user platformio`，用 `~/Library/Python/3.9/bin/pio`。
- clone 走代理：`ALL_PROXY/HTTPS_PROXY/HTTP_PROXY=http://127.0.0.1:7890`，git 加 `-c http.proxy=... -c https.proxy=...`。直接 clone 会 HTTP2 framing 错或超时。
- SDL2 不要走 brew（cmake 无 bottle、源码 bootstrap 极慢）。下官方 `SDL2-<ver>.dmg`，`hdiutil attach -nobrowse` 后把 framework 转成传统布局：`sdl2_local/include/SDL2/`（头文件）+ `sdl2_local/lib/libSDL2.dylib`，`install_name_tool -id @rpath/libSDL2.dylib`，编译参数用 `-I/-L/-lSDL2 -Wl,-rpath`。

## 新增板型 env

platformio.ini 加 `[env:emulator_XXX]`，extends emulator_common，platform=native，`build_flags` 加 `-D M5GFX_BOARD=board_XXX`，`build_src_filter` 排除 `src/utility/lvgl_port_m5stack.cpp`。依赖用 `pio pkg install -e emulator_Tab5` 之类先下好。

## 关键坑

- native 窗口尺寸由 M5GFX.cpp 的 `switch(board)` 里 w/h 决定，新板型若无 case 会落到默认 320×240，按大分辨率布局的内容会画到窗口外。补 `case board_XXX: w=480; h=480; break;` 后窗口才对。改的是模拟器工程依赖副本，不动真机工程。
- 真机 CJK 字体（lv_font_simsun_16_cjk.c）多是繁体/日文覆盖，简体常用字常缺，LVGL label 显示成方框。可靠解法：用 Pillow + 系统字体把每行中文渲染成 RGB565 数组，包成 `lv_img_dsc_t`（`LV_IMG_CF_TRUE_COLOR`，低字节在前），用 `lv_img_create` 显示，背景色填成和 UI 背景同色即可无缝。
- PingFang.ttc 的 index 很关键：index 0/1/3/4 缺“远”等字（getbbox 高为 0），index=2 覆盖全。用 `font.getbbox(c)` 逐字探活再选 index。英文用 LVGL 自带 montserrat，但 `·`（U+00B7）会是方框，换 ASCII 连字符。
- 字体链接：LVGL 配置 `LV_FONT_SIMSUN_16_CJK=0`，本地字体源里 `#undef` 后 `#define 1`，避免与 LVGL 自带字体重复符号；否则链接报 duplicate symbol。
- pio 编译可能超过工具时限，用 `nohup pio run ... > ~/build.log 2>&1 &` 后台跑再轮询。增量编译约 10-25s。

## 截图

- `screencapture -x 全屏` 可能抓到 Mac 锁屏画面（屏保覆盖），`killall ScreenSaverEngine` 未必解决。用 Swift `CGWindowListCopyWindowInfo([.optionAll, .excludeDesktopElements], kCGNullWindowID)` 按 owner/name 找窗口 id，再 `screencapture -x -l <id> ~/shot.png` 离屏抓窗口。
- `scp mac:~/shot.png <容器路径>` 拉回，用 vision_analyze 逐项核对文字/封面/高亮/进度条。

## 验证纪律

编译 SUCCESS 只证明能跑，必须视觉验证画面真的画出来；逐字确认中文（尤其易缺字），不要只看“有东西”。
