# CoreP4X / IDF 6.1 编译踩坑（2026-12-10 实测）

## 1. missing-field-initializers 被当错误
IDF 6.1 把旧结构体初始化警告当 error。工程根 `add_compile_options(-Wno-error=missing-field-initializers)` 无效，组件级选项会覆盖目录级选项。
有效做法：改源码，给结构体每个字段显式初始化。
例：`usb_host_client_config_t` 必须按声明顺序写 `.flags = { .notify_dev_removed = 0, .reserved31 = 0 }`。放错顺序报 `designator order for field flags does not match declaration order`；只写 `{0}` 仍报 bitfield 成员 missing initializer。

## 2. 中文字体 lv_font_simsun_16_cjk 的 undefined reference
官方 UI 组件 `corep4_lvgl_ui_out` 的 CMakeLists `SRCS` 是显式列表，不含字体文件，字库没进库。
做法：在歌词组件 CMakeLists 把字体 `.c` 加进 `SRCS`。
字体文件开头走 `#ifdef LV_LVGL_H_INCLUDE_SIMPLE` 分支；不定义该宏会 include vendored LVGL 头，与 managed lvgl 宏重定义冲突（`CONFIG_LV_USE_STDLIB_*` / `empty filename in #include`）。
解决：`target_compile_definitions(${COMPONENT_LIB} PRIVATE LV_LVGL_H_INCLUDE_SIMPLE=1)`。
注意：`set_source_files_properties(... PROPERTIES COMPILE_DEFINITIONS ...)` 在 IDF 依赖扫描阶段报 `not scriptable`，不能用；组件级宏才行。

## 3. 烧录前提
`idf.py flash` 需要 Mac 上有 `/dev/cu.usbmodem*` 或 `/dev/cu.SLAB*`。没有设备时先让用户插 USB-C，别盲烧。

## 4. 伴生机状态判断
`/now` 的 `play_state=err:BlockedStateError` 且 position 不动，多为 pyatv 连接过期。用 `atvscript --id <device-id> playing` 直连确认 HomePod 是否 idle。旧缓存歌曲不能当实时播放验证；歌词跟随必须等用户实际起播。

## 5. 改了 lyrics_config.h 后重编：export.sh 的 python 版本坑（2026-12-10 实测）
Mac 系统 `python3` 是 3.9.6，IDF 6.1 要 3.10+。直接 `source ~/cp4x_build/esp-idf/export.sh` 会报 `Python 3.10+ is not installed` 并中断，环境没设起来 → `idf.py: command not found`。
两个错误尝试（都别用）：
- 只用 IDF venv 的 python 直调 `~/.espressif/python_env/idf6.1_py3.11_env/bin/python ~/cp4x_build/esp-idf/tools/idf.py build`：报 `TypeError: expected string or bytes-like object, got 'NoneType'`（`ESP_IDF_VERSION` 环境变量没设，跳过了 export.sh 就缺一堆 env）。
- 不 source 直接编：rich_click / env 缺失。
正确做法（源出环境后再编）：
```bash
export PATH=~/python311/bin:$PATH   # 现成的 python3.11，让 export.sh 满足版本检查
source ~/cp4x_build/esp-idf/export.sh
cd ~/cp4x_build/M5CoreP4X-UserDemo && idf.py build
```
关键：必须让 export.sh 完整跑完（它设 ESP_IDF_VERSION 和 PATH），idf.py 才有正确环境。IDF 目录 `~/cp4x_build/esp-idf`，工程 `~/cp4x_build/M5CoreP4X-UserDemo`。验证重编是否真生效看 `build/m5corep4x_user_demo.bin` 的 mtime 是否更新，别只看 `Project build complete`（增量编译可能没动配置）。
密码字段在 `components/lyrics_app/lyrics_config.h`：`LYRICS_WIFI_PASS` / `LYRICS_WIFI_SSID` / `LYRICS_HOST` / `LYRICS_PORT`。改完必须重编才会进 bin。
