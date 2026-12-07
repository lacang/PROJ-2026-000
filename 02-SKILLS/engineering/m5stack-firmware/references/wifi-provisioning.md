# WiFi 配网、自动连网与“连不上”排查

## 一、先判是不是频段问题（这一步能解决大半）

ESP32-S3 只有 2.4 GHz 射频。以下两种情况的用户输入永远连不上，而且固件不会报错，只是安静地超时：

- SSID 名字带 `_5G` / `-5G` / `5G` 后缀——那本身就是 5 GHz 的 AP
- 路由器开了双频合一，2.4G 与 5G 同名——设备看到的那个 AP 可能是 5G 那份

判断成本最低的一步：让用户把手机 WiFi 的**详情页**截图标头发过来。页面标题就是 SSID 原文，后缀一眼可见；同一屏还能读到安全类型（WPA2/WPA3/TKIP）。不要靠用户口述名字。

定性实验（3 分钟，能一次分清是固件还是环境）：手机开个人热点，SSID 用纯英文、频段强制 2.4 GHz（iPhone 打开「最大兼容性」，安卓在热点设置里选 2.4GHz）。

- 能连上 → 板子与固件没问题，问题在路由器或那个名字
- 还是连不上 → 固件的问题，去改代码

## 二、其余常见阻断

| 现象 | 原因 | 处置 |
|---|---|---|
| 扫描列表里没有这个 SSID | 5G / 隐藏 SSID / 名字带不可见字符 | 按字节比对，不按字符串比 |
| 找得到、连不上，码 1 | SSID 不存在（名字错、5G、隐藏） | 重新确认名字 |
| 找得到、连不上，码 6 | 密码错 | 重输 |
| 握手超时、反复重连 | WPA/WPA2 用了 TKIP、WPA3-only、802.1X 企业级 | 路由改 WPA2 (AES) |
| 中文 SSID | 网页表单粘贴时编码坏掉 | 用扫描结果里的字节去匹配，不比字符串 |

不可见字符：不间断空格 U+00A0、全角空格、零宽空格，从聊天记录、网页复制时常被带进来。屏上逐字节打出名字就能看出来。

`WiFi.status()` 取值：0 IDLE、1 NO_SSID_AVAIL、3 CONNECTED、4 CONNECT_FAILED、5 CONNECTION_LOST、6 WRONG_PASSWORD、7 DISCONNECTED。

## 三、固件必须报原因

连接函数超时不能只 `return false`：

```cpp
int g_wifiErr = 0;                  // 0 = 没试过
bool connectSTA(uint32_t timeoutMs = 15000) {
  g_wifiErr = 0;
  WiFi.mode(WIFI_STA);
  WiFi.begin(g_ssid.c_str(), g_pass.c_str());
  uint32_t t0 = millis();
  while (WiFi.status() != WL_CONNECTED) {
    if (millis() - t0 > timeoutMs) { g_wifiErr = (int)WiFi.status(); return false; }
    delay(200);
  }
  g_ip = WiFi.localIP().toString();
  return true;
}
```

进 AP 模式那一屏把它打出来：`canvas.printf("连不上 %s (码 %d)", g_ssid.c_str(), g_wifiErr);`。没有这一行，用户只能提供“连不上”，排障就退化成一次验一个假设。

## 四、自动配网三档，按用户耐心选

1. **编译期写死凭据**：开机即连，配置成本为零，但密码明文进 bin。用户说“直接就能连上网，这个是最靠谱的”时选这一档。
2. **扫描 + 屏幕列 AP + 方向键选 + 网页填密码**：不用打字也能选对网络，密码仍走网页。
3. **SoftAP 配网**：默认档，无凭据时开热点、手机填表。

## 五、写死凭据的实现坑

- **只写“NVS 空值回落”是不够的。** `if (!g_ssid.length()) g_ssid = DEFAULT_SSID;` 在配网失败过的设备上永远不触发——NVS 里已经存了错的名字。刷进去照样连不上，用户会认为固件没改。
- **用编译期开关强制覆盖**：

```cpp
#define DEFAULT_SSID      "YourSSID"
#define DEFAULT_PASS      "xxxxxxxx"
#define FORCE_WIFI_CREDS  1
...
#if FORCE_WIFI_CREDS
  g_ssid = DEFAULT_SSID; g_pass = DEFAULT_PASS;
#else
  g_ssid = prefs.getString("ssid", ""); g_pass = prefs.getString("pass", "");
  if (!g_ssid.length()) g_ssid = DEFAULT_SSID;
  if (!g_pass.length()) g_pass = DEFAULT_PASS;
#endif
```

- `merge-bin` 整包只含 bootloader / 分区表 / boot_app0 / app 四段，**不含 NVS 分区**，旧凭据必然留在芯片里——这正是必须 force 的原因。
- 强制之后网页里改 WiFi 无效，交付说明要写一句“换 WiFi 得重编”。
- **验证凭据真进了 bin**：`raw = open('firmware.bin','rb').read()`，SSID 与密码各出现 1 次；再核整包 `d[0]==0xE9`、`d[0x10000]==0xE9`。只看源码改过不算数。

## 六、带密码的包怎么发

- 密码是明文，`strings` 一条命令就读出来。发之前把这条代价当面讲清，由用户决定。
- 只放**有口令**的下载页（`/fw/` 那种）；**绝不进 `/ota/`**——那是免口令、给设备自己 GET 的分区，等于把家里密码挂公网。
- zip 里的 read-me 写一句“别转发、别传公开地方”。

## 七、OTA 的战略判断

用户口径：大版本迭代期谈 OTA 没意义——刷进任何不带 OTA 的第三方包，OTA 能力就丢了，下一个包还得插线。所以：

- **插线是主路径**，固件设计不许堵死它：不碰 eFuse（安全启动、Flash 加密）、不动分区表、不写保护位。ROM 下载模式在芯片里，任何情况按 G0 插线都能回来。
- OTA 只当“同一版固件自己迭代”的便利，不承诺“以后不用插线”。
- 等固件定型、系统固定下来，再谈免口令的无线小修小补。
