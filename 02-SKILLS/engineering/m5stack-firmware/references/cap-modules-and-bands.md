# Cap 扩展件与频段：买前对照表

## Cap-Bus 兼容性（14 针）

| 主机 | 能否接 Cap | 备注 |
|---|---|---|
| Cardputer-Adv | 能 | 机身侧面 14 针，官方螺丝孔位对齐 |
| CardputerZero | 能 | 同 14 针；**不支持热插拔** |
| 老 Cardputer | 不能 | 没有扩展总线 |
| StickS3 / Atom / Stamp | 不能 | 只有 Grove，走 Unit 系列 |

## 三块 Cap 的真实配置

| 型号 | 射频 | 定位 | 接口 | 参考价 |
|---|---|---|---|---|
| Cap CC1101 (U219) | CC1101，315/433/868/915 四段经双 SP3T 复用到单 RP-SMA | 无 | Cap-Bus + Grove 转出 | $18.95，国内常缺货 |
| Cap LoRa-1262 | SX1262，868–923，+22 dBm，单 RP-SMA | **AT6668（ATGM336H-6N）内置陶瓷天线** | Cap-Bus + HY2.0-4P Grove 转出 | ¥200+ |
| Cap LoRa868 (U201) | SX1262，同上 | 同上 | Cap-Bus，**无 Grove 转出**、无屏蔽罩 | 停产边缘 |

要点：

- **LoRa cap 自带 GPS**，"GPS + LoRa" 是一块板，不是两件货。用户问这套组合时先说明这点，别让他重复下单。
- Cap LoRa 系列没有 WiFi 射频；照片里第三根"WiFi"天线来自另配单元或改装，不要当成 cap 的能力。
- Cap CC1101 的 NFC 是 ST25R3916：读写 NFC-A/B、NFC-F(FeliCa)、NFC-V(ISO15693)，卡模拟 NFC-A/NFC-F。这是它唯一比便宜模块值钱的地方。
- **官方 U219 包装自带 3 根 RP-SMA 胶棒天线（315/433/868MHz，108mm）**，单 RP-SMA 口复用三段——别重复买天线。固定用 **M2×4mm 螺丝**，螺丝过长会顶坏内部 PCB。
- **Cardputer ADV 只有 1 个 Grove 口**：Unit IR 与 Unit DoF10 都是 Grove 设备，不能同时插，要同时用得加 Grove 一转二（如 Grove Converter）。Cap 口与 Grove 口独立，插 Cap 不占这个 Grove 口。

## 第三方二合一怎么认

淘宝标题写 `CC1101+NRF24 二合一`、约 ¥115–170 的一律是第三方板：CC1101 管 433/868/915，NRF24L01 管 2.4G，**没有 NFC 芯片**。识别只看标题有无 `NFC` / `ST25R3916` / `U219`，看图和价格都靠不住。另有 ¥199 的整机打包（StampS3A + 模块）和 ¥10 的引流散件、¥15 的 Grove 线——Cap 是直插，不需要 Grove 线。

### 第三方双射频 Cap 的铺货情况

| 卖家 | 型号/SKU | 射频 | 价 | 备注 |
|---|---|---|---|---|
| MTools Tec（shop.mtoolstec.com） | `C1101 nRF24 RF CAP`，MTC11N24CAP | CC1101 + nRF24L01 | $29.99（原价 $39.99） | **自家品牌**，不是 M5Stack 原厂；Bruce 兼容、免焊 |
| MTools Tec | `Cap CC1101 & NFC`，U219 | CC1101 + ST25R3916 | $24.99 现货 | 原厂货加价转卖，官方 $18.95 常年缺货 |
| PINGEQUA | `Hydra RF 424 Cap` | CC1101(433) + nRF24L01 | $40 | 开源 `pingequalab/cardputer-adv-hydra-rf` |
| Hacker Warehouse Asia | 同上 | 同上 | $40 | 国际仓，不含国内件 |

**别两块都买**：U219 与 MTC11N24CAP 共用同一颗 CC1101，重叠的那部分恰是最贵的部分。要 nRF24 就上裸模块，接 18 针：`CSN=GPIO6`、`CE=GPIO4`、IRQ 不接；两块同时用时 CS 必须分开，Bruce 的自动切换靠这个区别。

## 国内频段合法性

| 频段 | 国内地位 | 对应硬件 |
|---|---|---|
| 433.05–434.79 MHz | ISM，微功率 ≤10 mW ERP | CC1101 +10 dBm 正好卡在限值内，合规 |
| 470–510 MHz | 微功率短距离（国标 LoRa 频段） | 需 CN470 版 LoRa 模块；Cap LoRa-1262 不是 |
| 868–923 MHz | 未开放 | Cap LoRa-1262 / Cap LoRa868 全在此段，+22 dBm 远超家用额度 |
| 13.56 MHz NFC | 被动近距离，无发射许可问题 | 各 NFC 单元 |
| 2.4 GHz | ISM | NRF24、WiFi、BLE |

判购买时把这条摆出来：**要合规又能干活就走 CC1101（433）**；LoRa 那套好看、距离远，但国内开机发射属于违规，只能自己场所内玩，不能因为"远距离"就当卖点推荐。

## GPS 的边界

- **只收不发。** AT6668 收 BDS B1I/B1C、GPS/QZSS/SBAS L1、Galileo E1、GLONASS R1，50 通道，<1.5 m CEP50，冷启动 23 s、热启动 1 s，室内基本定不上。
- 坐标要送出去必须靠主控：有网走 WiFi/4G，无网走 LoRa（几公里）。
- **卫星通讯是另一类硬件**：北斗短报文（RDSS）、铱星，价格千元到万元级、要实名入网。GPS 模块一个字都发不出去，别混为一谈。

## 只想 NFC：StickS3 + NFC Unit 这条路

- M5 NFC Unit / Grove NFC 直插 StickS3 的 Grove 口，社区固件已实现在 StickS3 / StickCPlus 上即插即用（M5Paper 触摸版那套的移植）。
- 能力：ISO14443 + ISO15693，读得出卡型（MFC1K / NTAG213 / MFUL21 等），掌机自开热点导 dump、hex 预览、加载到外设做模拟。
- 与 Cap CC1101 的差：便宜一半、不用等补货、能用在两块 S3 上；但弱在 FeliCa、专有协议和模拟稳定性，模组芯片不同则模拟能力也不同，先查该 Unit 的芯片再承诺。
- 绕不开的限制：国内门禁多为全加密 Mifare Classic，读得到 UID，扇区数据要密钥。这是卡的限制，不是硬件的，换贵设备也一样。
