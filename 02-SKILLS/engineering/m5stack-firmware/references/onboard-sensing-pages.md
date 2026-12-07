# 板载「透视」功能：把接收链与传感器用起来

用户问过“这板能接到什么信号、能看见什么我看不到的东西、传感器不用不是浪费吗”。答案不是列硬件，是把**板载射频与传感器做成能玩的页面**——全部零外设、不发射或只被动收，符合“不伤害”边界，同时视觉冲击最强。五页实现要点如下（`adv_ui` 工程里分别是 `app_probe / app_csi / app_btdev / app_sound / app_motion.cpp`）。

## 探测嗅探：手机在后台喊“XX 网络在不在”

混杂模式抓管理帧 subtype 4（probe request），解析源 MAC + SSID 信息元素。手机连过的每个 WiFi 名都会周期性漏出来，屏幕冲着人流站几十秒就有一堆。

- `esp_wifi_set_promiscuous_rx_cb` 里只把帧拷进环形缓冲（16 槽 × 96 字节），解析放主循环，回调里不解析不画屏。
- 只收不发，一个帧都不发；退出必须 `esp_wifi_set_promiscuous(false)`，否则主程序 STA 连不上路由器。
- 厂商靠 OUI 前缀本地判定，内置约 35 条（苹果 `F0:18:98`/`A4:C3:61`/`8C:85:90`…），不联网。

## 人体感知：靠 CSI 看有没有人在动

```c
wifi_csi_config_t cfg = {};
cfg.lltf_en = cfg.htltf_en = cfg.stbc_htltf2_en = cfg.ltf_merge_en = true;
cfg.channel_filter_en = false;      // 保留子载波独立性，变化更明显
esp_wifi_set_csi_config(&cfg);
esp_wifi_set_csi_rx_cb(cb, nullptr);
esp_wifi_set_csi(true);
```

- `wifi_csi_info_t.buf` 是 **int8 交错 I/Q**，子载波数 = `len / 2`（别拿 `len` 当子载波数）。
- 回调里只算 `Σ(|I|+|Q|)` 成一个标量存下来；主循环每 50 ms 取一次，长期低通算基线、相对偏差当运动强度。
- **只能感知“动”，静止的人测不到**，这是物理限制不是 bug，界面和话术都要写清；另外没 WiFi 流量就没数据。
- 头文件在 `packages/framework-arduinoespressif32-esp32s3-libs/include/esp_wifi/include/local/esp_wifi_types_native.h`。

## 蓝牙真身：从广播读出“这是什么东西”

- 工程用的是 **framework 自带的 `BLEDevice.h` 那套 BLE，不是 NimBLE**。`NimBLEDevice` 写出来的代码链接不到。
- `setAdvertisedDeviceCallbacks` 的回调是**值传递**（`void onResult(BLEAdvertisedDevice dev)`），`getManufacturerData()` / `getServiceData()` 返 `String`，长度用 `length()` 不是 `size()`；`getAddress().getNative()` 返回指针，先判空再 `memcpy`。
- 苹果厂商数据 `0x004C`：`0x10` 是 Nearby Info（按类别位判手机/电脑/手表/平板）、`0x07` 耳机、`0x12` 查找器（AirTag 一类，可反跟踪）、`0x09` 配件。
- 服务 `0x180D` = 心率（有的手环/胸带把心率明文放服务数据里，直接读得出来）、`0x180F` = 电量。
- 进页前 `WiFi.mode(WIFI_OFF)` 让出射频，退出 `BLEDevice::deinit`。

## 听声：频谱 + 超声波

- 512 点 @48 kHz、Hann 窗、**手写 radix-2 FFT**（不引外部库，省 Flash 也省依赖），谱线 93.75 Hz。
- 两个视图：0–24 kHz 全谱、16–24 kHz 专看超声（驱蚊器、商场客流统计、防盗感应器都在这一段，人耳听不到）。
- 诚实的限制：ES8311 高频频响衰减，能看出来但灵敏度不如专用超声探头；界面里写明。

## 微震仪：六轴当振动传感器

- `M5.Imu.getAccelData(&ax,&ay,&az)` + 一阶低通（k≈0.88）估重力基线，取残差模长当振动强度，另给横滚/俯仰与摇一摇计数。
- **数据必须真实**，不能拿随机数糊——用户会拿它放桌上踩脚试验。阈值按环境标定，别写死一个数就当能分辨脚步/关门/卡车。

## 中文拼音输入法（自己造数据，不引运行时库）

链路：Unihan `kMandarin` 去声调（去数字 + NFD 去掉 `Mn` 组合符）→ 取 GB2312 前 4000 常用字按音节聚合 → `tools/pinyin_map.json` → `tools/genpinyin.py` 生成 `include/pinyin.h`（`struct PySyll { char py[8]; uint16_t first, n; }` + `PY_CHARS[]` + `PY_SYLL[]`）。实测 396 音节 / 4000 字。

- 字库侧：`tools/genfont.py` 的 `collect_chars()` 要并入这 4000 常用字，否则点阵只有源码里出现的几百字，打出来的字是豆腐块。
- 输入法做成**模态阻塞界面**（`imeGetText()` 自己跑 `kbdTick` + 重绘，退出后调用方继续），接入成本最低；候选区 8×2 格、左右选字、确认取字、上键删字母。
- 容器里 `python3 -m pip install pypinyin` 会失败，用 `/usr/bin/python3 -m pip install --user pypinyin`；解压 Unihan 用 Python `zipfile`（容器常无 `unzip`）。

## 踩过的坑

- **`genfont.py` 补丁成死代码**：加常用字时 `chars |= set(_common_chars())` 被插到 `return sorted(chars)` 之后，字库仍是原来那几百字且毫无报错。改完必须 `grep -c 'CN_COUNT' include/font_cn.h` 确认是 4000，不是 401。
- **字库 mtime 要在编译之前**：后台跑字库生成时，先 `stat` 比较 `font_cn.h` 与 `firmware.bin` 的修改时间，早于编译才算进包里；否则要重编重合并。
- **上真机前一切都是未验证**：CSI 灵敏度、超声频响、OUI 命中率、输入法上屏，交付话术必须说“编译通过、真机零验证”。
