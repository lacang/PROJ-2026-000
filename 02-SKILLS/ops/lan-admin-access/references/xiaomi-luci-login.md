# 小米 / OpenWrt LuCI 管理页：登录算法与只读接口

只在用户明确要求进后台体检时用。公式描述算法结构，**任何密钥、密码、stok 的值都不写进来**，运行时从登录页 JS 和 600 权限凭据文件取。

## 登录算法（前端等价复现）

新版页面 API 直登返回 `Invalid token` / `Invalid nonce`——token 由前端 JS 算，必须复现那一段。

1. `GET /cgi-bin/luci/`（带正确的 Host）拿首页与 `init_info`；从响应里取设备 id 等参数。
2. nonce 形状：`0_<deviceId>_<时间戳>_<随机数>`。
3. 密码摘要：`SHA1(nonce + SHA1(pwd + <静态key>))`，静态 key 从登录页 JS 里正则提取，不写死。
4. `POST /cgi-bin/luci/api/xqsystem/login`，带用户、摘要后的密码、`logtype`、nonce。
5. 成功响应里取 stok；后续所有只读请求路径写成 `/cgi-bin/luci/;stok=<token>/api/...`。

## 只读接口探测结论

- 稳定可用：`/api/misystem/status`（系统状态）、`/api/misystem/devicelist`（在线设备列表）、`/api/xqnetwork/wifi_detail_all`（全部 WiFi 配置，含真实信道）。
- 大量路径返回 404（如 net_info / wan_info / dhcp / wifi_detail / qos_info / firewall / route / upnp）。**别假设接口存在**：列候选路径逐个试，通的就用，不通的不硬凑。
- 接口的真实当前信道/频宽在 `info[i].channelInfo.channel` / `.bandwidth`；顶层 `channel` 字段的 `0`/`nil` 表示「自动」，不是真实值。验证是否改生效必须读 `channelInfo`，否则会误判失败。

## 改 WiFi 设置（用户明确要求时，改动会断网）

- 可写接口：`POST /api/xqnetwork/set_wifi`，字段 `wifiIndex / on / ssid / pwd / encryption / channel / bandwidth / hidden / txpwr`，缺一容易被重置。提交逻辑无额外加密，`pwd` 发明文（从 600 凭据文件读）。
- **最坑的一条：`wifiIndex` 不是频段号**。它等于 `wifi_detail_all` 里 `info` 数组下标 + 1，而数组顺序随机型变。实测红米 AX1800：`info[0]=wl1=2.4G → wifiIndex=1`，`info[1]=wl0=5G → wifiIndex=2`。**提交前必须按 `ifname`/SSID 对着当前 `info` 现场确认映射**，绝不假设 5G=1；写反会把 5G 配置覆盖到 2.4G，两个 SSID 撞名、智能家居掉线。
- 改前先把 `wifi_detail_all` 全文备份到文件；脚本内置「改后读 `channelInfo` 验证，不符则用原值回滚」。
- 提交后 WiFi 会重启约 30–45 秒，此间读接口会短暂返回空/`Invalid token`，属正常，等待重试即可，别当失败乱改。
- 穿透优化方向：5G 从高频段（如 161/80MHz）改到低频段 36–48 + 40MHz，穿墙更好但速率降；2.4G 天然最穿透且智能家居都挂着，别动。代价是速率减半、重启断网，改前跟用户讲清。

## 体检能读出什么

- status：型号、固件版本、编译日期、运行时间、内外网统计。
- devicelist：每台设备的名字 / IP / MAC / 实时上下行速率。
- 外网质量单独用 ping 公网 IP 测丢包与延迟，比后台统计直观。
- 无线侧从客户端侧读 SSID / 信道 / 频宽 / RSSI（Mac 上用系统工具），后台接口未必给。

## 解读口径

- 随机 / 私有 MAC（locally administered）设备不要替用户认领是他家的，列出来让他自己核对。
- 「外网 0% 丢包 + 低延迟」就是健康，不该建议换路由器；固件旧、信道拥挤只作为可选项，且注明改信道会重启断网。
- 账号未绑定、设备数、峰值速率这类事实照报，不引申成「不安全 / 该换」。
