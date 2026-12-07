# 把订阅地址变成可用代理（Linux 无 root）

## 步骤

1. **拿到可运行的配置。** 带客户端 UA 请求订阅：

```python
req = urllib.request.Request(url, headers={"User-Agent": "ClashforWindows/0.20.39"})
```

看 `Content-Type`：`application/x-yaml` = 直接就是配置；`text/plain` 且是长串 = 多半是 base64 的 URI 列表，需要另找客户端。

2. **装内核**（单文件二进制）：mihomo / sing-box 之类，放 `~/.local/bin` 或独立目录。下载慢就并行分段（见 SKILL.md）。

3. **写配置前先硬化**（订阅原值几乎总是不安全的）：

```python
cfg = setkey(cfg, "allow-lan", "false")                     # 原 true = 公开代理
cfg = setkey(cfg, "external-controller", "127.0.0.1:9090")   # 原 ':9090' = 0.0.0.0 且无鉴权
cfg = setkey(cfg, "secret", "'" + secrets.token_hex(16) + "'") # 补上鉴权
cfg = setkey(cfg, "log-level", "warning")
# 加 geo-auto-update: false，避免运行时再去外面拉库
```

`setkey` 用正则按行替换，不要整体重写——配置里还有大量不能碰的段。

4. **缺本地数据文件会启动失败。** 典型报错 `can't initial GeoIP: can't download MMDB`（容器出不去，或 CDN 被限）。把 `country.mmdb` / `geoip.metadb` 放到工作目录即可；`jsdelivr` 的 `MetaCubeX/meta-rules-dat@release` 是可用的镜像源。

5. **先用 `-t` 验配置，再起进程**：

```bash
./mihomo -t -d . -f config.yaml     # configuration file ... test is successful
```

6. **节点数从 API 数，不从 YAML 数**：

```python
proxies = json.loads(urlopen("/proxies"))["proxies"]
SKIP = {"Selector", "URLTest", "Fallback", "LoadBalance", "Direct", "Reject", "Compatible"}
n = sum(1 for v in proxies.values() if v.get("type") not in SKIP)
```

实测差异：正则数 YAML 得 9，API 得 12——`proxies` 用 flow 映射、键序不固定。

7. **验证要用真实出口，不要只看端口**：

```bash
curl -s -x http://127.0.0.1:7890 https://api.ipify.org
curl -s -x http://127.0.0.1:7890 https://ipinfo.io/json   # 看城市/ASN，确认落地国家
```

再对一个**国内**端点做对比（如 `api.deepseek.com`），确认规则没把它绕出去。

## 自动选节点会让出口 IP 漂移

`url-test` 组会自己换节点，出口 IP 一天内可能从香港变成越南。**只要“能上外网”就够的场景不用管；需要稳定落地的场景（有登录态、风控敏感）必须固定节点**，否则同一账号短时间内跨国家跳 IP 会触发验证。

固定方式是给 `select` 组指定节点，但要提醒用户：**这个选择在进程重启后会回到订阅默认值**，要永久固定得改配置里那个组的默认项。

## 不要设全局 proxy 环境变量

全局 `http_proxy` 会把国内 API 也绕出去（变慢），而且一旦代理挂了，所有依赖网络的定时任务一起失败。**按命令带参数**：

```bash
curl -x http://127.0.0.1:7890 https://...
https_proxy=http://127.0.0.1:7890 gh repo list
```

## 订阅保鲜与热重载

每日重拉一次，但**任一步失败都保留旧配置**（新配置解析不到节点／缺 `proxies` 段／体积异常 → 直接退出，不覆盖）。

热重载走控制 API；失败则退化为重启进程，由看门狗下一轮补。

```python
req = urllib.request.Request("http://127.0.0.1:9090/configs?force=true", method="PUT",
        data=json.dumps({"path": "", "payload": ""}).encode(),
        headers={"Authorization": f"Bearer {secret}", "Content-Type": "application/json"})
```

## 汇报口径

要给的：订阅写入状态、节点数、当前所选节点、出口 IP 与归属、对一个墙外站与一个国内站的连通性对比、持久化（脱高终端 + 看门狗 + 自愈实测）。

不要给的：订阅地址字面值、节点凭据、任何包含 token 的 URL。
