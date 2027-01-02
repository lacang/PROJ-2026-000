# 本机 SenseVoice 包成 OpenAI 兼容转写 API（手机 App 直接填）

## 适用

用户在手机 App（iOS/Android 的语音输入设置）里选了 OpenAI 兼容的「其他云端服务 / 自定义接口」，要填：

- 接口地址（base URL，常写作 `https://api.siliconflow.cn/v1`）
- API Key
- 模型（如 `FunAudioLLM/SenseVoiceSmall`）

而这台服务器上已经有本地 SenseVoiceSmall 服务；不要为了填这个空去外购或翻过期 key。

## 现成组件（本机路径）

| 角色 | 路径 | 端口 |
|---|---|---|
| 模型服务（SenseVoiceSmall） | `/opt/data/scripts/stt_server.py`，解释器 `/opt/data/tools/funasr-venv/bin/python` | `127.0.0.1:8098` |
| OpenAI 兼容网关 | `/opt/data/scripts/asr_openai_gateway.py`（系统 python3） | `0.0.0.0:8099` |
| 网关 Bearer token | `<本机凭据文件>`（600，`asr-` + 48 hex） | — |
| 看守 | `/opt/data/scripts/asr_guard.sh` | 8098 + 8099 |
| 日志 | `/opt/data/logs/asr_gateway.log`、`/opt/data/logs/stt_server.log` | — |
| 宿主机 nginx 入口 | `/etc/nginx/conf.d/deploy.conf` 80 default server 的 `location /asr/` | 公网 80 `/asr/` |

## 网关要点

- 监听 `0.0.0.0:8099`：宿主机 nginx 通过 docker bridge IP（常见 `172.17.0.2`）访问，`127.0.0.1` 只有容器自己能用。
- 路由：`POST /v1/audio/transcriptions`（也兼容 `/audio/transcriptions`）、`GET /health`、`GET /v1/models`。
- 鉴权：`Authorization: Bearer <key>`（或 `X-Api-Key`）；无 key/错 key 回 401 JSON，不要把模型调用暴露给扫站脚本。
- multipart 解析（py3.14 无 cgi）：

```python
m = re.search(r'boundary="?([^";]+)"?', content_type)
for part in body.split(b"--" + m.group(1).encode())[1:]:
    if part.startswith(b"--"): break
    head, _, data = part.lstrip(b"\r\n").partition(b"\r\n\r\n")
    name = re.search(rb'name="([^"]+)"', head).group(1).decode()
    fields[name] = data[:-2] if data.endswith(b"\r\n") else data
```

- 音频处理：任意格式字节写临时文件 → `ffmpeg -y -loglevel error -i in -ac 1 -ar 16000 out.wav` → JSON `{"path": wav}` POST 到 `http://127.0.0.1:8098/transcribe` → 取 `text`。
- 响应格式：`response_format=json`（默认）回 `{"text": "..."}`；`text` 回纯文本；`verbose_json` 回带 `segments: []` 的 JSON（有些 App 会要）。
- 模型参数不校验、直接忽略，返回的 `/v1/models` 同时列 `FunAudioLLM/SenseVoiceSmall` 与 `whisper-1`，免得 App 做下拉校验被拒。
- 请求体上限 60MB，ffmpeg 超时 60s，上游 180s。

## 宿主机 nginx 块（80 default server 内）

```nginx
# OpenAI-compatible ASR gateway (SenseVoice) -> container 172.17.0.2:8099
location /asr/ {
    proxy_pass http://172.17.0.2:8099/;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_connect_timeout 10s;
    proxy_read_timeout 300s;
    proxy_send_timeout 300s;
    client_max_body_size 30m;
}
```

补丁脚本守卫 `if "location /asr/" not in s` + `assert s.count(anchor) == 1`（锚点用 80 块里的 `root /srv/www/sleep-radio;`），改前 `cp deploy.conf deploy.conf.bak-asr-$(date +%Y%m%d%H%M%S)`，改后 `nginx -t && systemctl reload nginx`。

## 看守与宿主机 cron

`asr_guard.sh`（`/dev/tcp` 探 8098/8099，不在就 `setsid nohup ... &`，正常静默）：

```bash
if ! (echo > /dev/tcp/127.0.0.1/8098) 2>/dev/null; then
  cd /opt/data && setsid nohup /opt/data/tools/funasr-venv/bin/python /opt/data/scripts/stt_server.py >> /opt/data/logs/stt_server.log 2>&1 &
fi
if ! (echo > /dev/tcp/127.0.0.1/8099) 2>/dev/null; then
  cd /opt/data && setsid nohup /usr/bin/python3 /opt/data/scripts/asr_openai_gateway.py >> /opt/data/logs/asr_gateway.log 2>&1 &
fi
```

宿主机 root crontab（容器内无 cron，s6 只认镜像自带服务）：

```cron
*/5 * * * * /usr/bin/docker exec hermes-gateway bash /opt/data/scripts/asr_guard.sh >/dev/null 2>&1
```

注意：`pkill -f asr_openai_gateway.py` 会把执行它的那个 shell 一起杀（cmdline 含该串），要重启就先 `pgrep -af "python3 /opt/data/scripts/asr_openai"` 找 PID 或直接跑 guard。

## 实测命令（三层都要过）

```bash
# 容器内
curl -s http://127.0.0.1:8099/health
KEY=$(cat <本机凭据文件>)
curl -s -X POST http://127.0.0.1:8099/v1/audio/transcriptions \
  -H "Authorization: Bearer $KEY" -F "file=@/opt/data/voice_samples/piper-cn-huayan-20261125.mp3" \
  -F "model=FunAudioLLM/SenseVoiceSmall" -w '\nHTTP %{http_code}\n'
# 宿主机（走容器 IP）
ssh -i <SSH私钥路径> ag@<服务器IP> 'curl -s -m 5 http://172.17.0.2:8099/health'
# 公网（走 nginx）
curl -s http://<服务器IP>/asr/health
curl -s -X POST http://<服务器IP>/asr/v1/audio/transcriptions \
  -H "Authorization: Bearer $KEY" -F "file=@/opt/data/voice_samples/piper-cn-huayan-20261125.mp3" -F "model=FunAudioLLM/SenseVoiceSmall"
# 无 key 必须 401
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://<服务器IP>/asr/v1/audio/transcriptions -F "file=@/opt/data/voice_samples/piper-cn-huayan-20261125.mp3"
```

## 交给用户的填法

- 接口地址（App 拦明文，用这条）：`https://<node>.<tailnet>.ts.net/asr/v1`（本机 = `https://vm-0-16-ubuntu.tail914eaa.ts.net/asr/v1`）
- 明文备用：`http://<服务器IP>/asr/v1`（仅供 curl/不拦明文的客户端）
- API Key：`<本机凭据文件>` 的值（文件 600，明文只在聊天里给本人）
- 模型：`FunAudioLLM/SenseVoiceSmall`（填 `whisper-1` 也认）
- 顺带一句：App 那个「松手发送语音转写」开关要打开才会用到它。

## HTTPS 入口：Tailscale Funnel 挂路径（App 拦明文时）

App 提示「服务地址非HTTPS，为防泄露不会发送Key」就是明文被拦，必须换 https。按这个顺序，不要动 443 上已有块：

1. 宿主机加一个只监听回环的 nginx 块：

```nginx
server {
    listen 127.0.0.1:18099;
    server_name _;
    location / {
        proxy_pass http://172.17.0.2:8099/;
        proxy_read_timeout 300s;
        client_max_body_size 30m;
    }
}
```

2. 挂到 Funnel：`sudo tailscale funnel --bg --set-path=/asr http://127.0.0.1:18099`
3. **Funnel 开关是整端口级**（`tailscale serve status --json` 里 `AllowFunnel` 只到 `<host>:443`）：一开 funnel，443 上所有 handler 全部公网可达。开完立刻 `sudo tailscale serve --https=443 --set-path=/ off` 摘掉原来只给 tailnet 的 `/`，只留 `/asr`。
4. funnel 会剥掉挂载前缀再转发（`/asr/v1/...` → 上游 `/v1/...`），所以 upstream 块写 `location / { proxy_pass .../; }` 即可。
5. 验证：容器里 DNS 解析不了 ts.net；可用 `--resolve <host>:443:<funnel入口IP>`（IP 从外部探针的 DNS 结果拿）或从已入 tailnet 的 Mac `curl --noproxy '*'`；外网可达性用 check-host.net API：

```bash
curl -s -H 'Accept: application/json' 'https://check-host.net/check-http?host=https%3A%2F%2F<host>%2Fasr%2Fhealth&max_nodes=3'
# 拿 request_id 后 sleep 8 再查 /check-result/<id>
```

6. 也可以顺带用 check-host 的 check-tcp 确认某端口公不开放（实测这台只有 80/443/8081 通，9443/8443/8080 全 timeout）。

## 第三方 key 先验活（别把死 key 发给用户）

- SiliconFlow：`curl -H "Authorization: Bearer sk-..." https://api.siliconflow.cn/v1/models`，401 `Token is invalid` 就是废的，别发。
- 火山方舟（`https://ark.cn-beijing.volces.com/api/v3`）没有 `/audio/transcriptions`（404）。
- 火山豆包语音不是 OpenAI 协议：鉴权头 `X-Api-Key` + `X-Api-Resource-Id`，录音文件识别极速版是 `POST https://openspeech.bytedance.com/api/v3/auc/bigmodel/recognize/flash`，填不进 OpenAI 兼容设置页。

## 已知边界

- 443 仍归 c152-wss（自签证书）；给 App 的 https 走 Funnel 路径，别的服务别往 Funnel 上乱挂。
- `stt_server.py` 模型加载约十几秒（`warming up...` → `/health` 返 `loaded: true` 才算好），App 首次请求可能慢。
- 本机还有 `stt_cmd.py`（Hermes STT 命令提供方，调 8098，失败回退 faster-whisper）在共用同一个 8098，重启/改端口前先看 `stt_cmd.py` 里的 SERVER 常量。
- 宿主机 root cron 每 5 分钟 `docker exec hermes-gateway bash /opt/data/scripts/asr_guard.sh` 看门；funnel 配置用 `--bg` 持久，重建容器不受影响。
