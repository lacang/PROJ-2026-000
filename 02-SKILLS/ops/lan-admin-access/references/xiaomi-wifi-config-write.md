# 小米路由器改 WiFi 信道（写操作）

只在用户明确要求改信道 / 频宽时用。默认只读体检见 `xiaomi-luci-login.md`。
密钥、密码、stok 运行时取，不写进本文件。

## 可写接口与 payload

`POST /cgi-bin/luci/;stok=<token>/api/xqnetwork/set_wifi`。表单字段从设置页内联 JS 的 `requestData` 拼装处提取——页面 HTML 里的 form 是空的，字段全靠 JS 渲染，别去 grep form 标签。

字段：`wifiIndex`、`on`、`ssid`、`pwd`、`encryption`、`channel`、`bandwidth`、`hidden`、`txpwr`。
除 `channel`/`bandwidth` 是要改的目标值外，其余全部从当前配置原样回填；`pwd` 发明文（从 600 权限凭据文件读）。

## wifiIndex 映射（最容易写错）

`wifiIndex = wifiinfo 数组下标 + 1`。`wifi_detail_all` 返回的 `info` 数组顺序固定：

- `info[0]` = `wl1` = 2.4G → **wifiIndex 1**
- `info[1]` = `wl0` = 5G → **wifiIndex 2**

不要按「5G=1 / 2.4G=2」的直觉猜。写错索引的表现：两个频段 SSID 撞成同一个名字、IoT 设备掉线。
一旦发生，用备份里 `info[0]`（2.4G）的原值 + wifiIndex 1 立刻写回，再重新做。

## 验证读哪个字段

`wifi_detail_all` 每个频段有两套字段：

- 顶层 `channel` / `bandwidth`：配置模式字段，`channel=0` 表示「自动」，可能滞后、不反映真实值。
- `channelInfo.channel` / `channelInfo.bandwidth`：**实际生效值**（如 161 / nil，或 36 / 40）。

验证必须读 `channelInfo.*`。只读顶层字段会把成功误判为失败，触发无谓回滚。

## 写操作安全序列

1. `wifi_detail_all` 全量结果写入备份文件。
2. dryrun 模式只打印待提交 payload，核对 ssid/pwd 以外的字段与原值一致。
3. 提交 `set_wifi`，确认响应 `code: 0`。
4. 等约 45 秒让 WiFi 重启；期间读接口返回空或瞬时报错是正常的，轮询重试（如 6 次、每次隔 10 秒）。
5. 读 `channelInfo.channel` 验证目标值；不通过则用备份参数自动回滚。

## 穿透优化的取舍

- 2.4G 波长长、穿透天然强于 5G；智能家居基本都挂在 2.4G，**不要动 2.4G**。
- 5G 高频段（149–165，如 161）+ 80MHz 是「速率快、穿透差」的组合。
- 想穿透强：换 5G 低频段 36–48（如 36）+ 带宽收窄到 40MHz，代价是峰值速率下降、换稳定。
- 改信道会重启 WiFi、全屋设备断网几十秒，动手前明确告知用户。

## 回滚

回滚就是再调一次 `set_wifi`，wifiIndex 用同一个值，`channel`/`bandwidth` 用备份里的 `channelInfo.*`，其余字段照备份原样回填。
