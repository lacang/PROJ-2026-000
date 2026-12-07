# 社区固件覆盖度调研：怎么算、怎么读

用户问“大家都在用哪些功能”“这板能干什么”时，先做一张覆盖度矩阵，再谈自研。

## 一、取数

1. 从 GitHub 搜 `cardputer` 按 star 排序，取前 10–12 个**真能跑在 ADV 上**的仓库，`codeload.github.com/<owner>/<repo>/zip/refs/heads/main` 下载（`git clone` 走 https 常 TLS 中断）。
2. 读每个仓库的 app 注册表/菜单定义/README 功能列表，抽功能项。
3. **先把同义项归一**，否则统计全是噪声：WiFi Scan / Network Scan / AP Scanner 算一项，IR / Infrared / Remote 算一项，Files / SD / Browser 算一项。
4. 覆盖度 = 含该功能的仓库数 / 总仓库数；再按 star 加权看“热门项目里有没有”。
5. 四类分组：管理类、攻击类、展示类、应用类。

## 二、典型结果（11 个仓库、51 项功能）

- 最高覆盖：文件管理 / 配网 / 设置，各 63.6%（7 个仓库）。**覆盖率最高的也没有过半壁江山——社区不存在事实标准**，这就是做整合固件的窗口。
- 第二档：红外 54.5%、BadUSB 45.5%、WiFi 扫描 45.5%。
- 攻击类全是 27.3%（3 个仓库）：NFC/RFID、Sub-GHz、BLE 扫描、WiFi 嗅探、钓鱼门户、端口扫描。
- 结论口径：**攻击/通讯/信息三条线在社区里没人做透**，大多只是“放个入口”，往这方向做是差异化而不是重复。

## 三、这张矩阵的局限（必须自己说清）

矩阵是从 app 注册表和 README 抽的，**不等于代码里真实现了**。所以第二步必须落到源码：对每个功能 grep 关键字（`deauth`、`handshake`、`pcap`、`badusb`、`HID`、`subghz`、`cc1101`、`nrf24`、`irremote`、`evil`、`portal`、`nible`、`ssh`…），看是真实现、还是占位、还是只有 UI。

每条结论带 `仓库/文件:行号`，并把功能分成两档：
- **基础版**：能扫、能读、能发。
- **特色版**：能抓握手包、能写扇区、能学码识别协议、能伪造广播。

同时标硬件依赖（纯软件 / CC1101 / NFC / NRF24 / 需插线），否则用户刷完发现“只有界面”。

## 四、用色与图

热力图用 matplotlib，必须先设中文字体（否则方块）：

```python
plt.rcParams['font.sans-serif'] = ['Noto Sans CJK SC', 'WenQuanYi Zen Hei', 'DejaVu Sans']
plt.rcParams['axes.unicode_minus'] = False
```

图里只放“功能 × 仓库”的 0/1 矩阵加覆盖度排序，不把 star 数叠上——两个星纲同图会让人分不清哪个是优先级。
