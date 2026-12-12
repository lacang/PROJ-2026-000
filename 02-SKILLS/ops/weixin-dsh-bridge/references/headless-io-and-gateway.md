# 把 DSH headless 当后端：I/O 协议 + HTTP 网关配方

用于让手机网页、对讲机桥接、手表等**非命令行端**消费大肥鱼。核心是把 `dsh headless` 包一层 HTTP，不新增公网端口、不改核心 Harness。

**别把「盘上会话格式」当成「有没有实时口」的判据**：会话落盘是 zstd 压缩的自定义格式（如 `session.v4.jsonl.zstd`），但 `dsh headless --json` 自带逐行实时事件流。判一个系统能不能实时接，先看它 `--help` 里有没有 `--json`/`--stream`/`--event`，再谈格式转换。两个系统接不上时，分清是「一方没有事件源」还是「消费方死绑了某一家的事件格式」（如看板只认 `codex exec --json` 的 JSONL）——后者要的是转换层，不是判「连不上」。

## `dsh headless --json` 事件流（实测字段）

逐行一个 JSON 对象，顺序大致如下：

```
{"type":"session","sessionId":"session-xxxx","cwd":"/opt/data"}
{"type":"status","phase":"turn_start","turn":1}
{"type":"status","phase":"step_start","turn":1,"step":1}
{"type":"status","phase":"turn_end","turn":1,"reason":{...}}
{"type":"text","text":"增量文本"}
{"type":"final","sessionId":"...","reason":{"kind":"completed"},"text":"完整最终答案"}
```

- 最终答案取 `type=="final"` 的 `text`；要流式就取 `type=="text"` 的增量。
- 失败：`final.reason.kind=="error"`，`error.message` 带原因，`text` 为空。**以 reason 判成败，别只看退出码**——会话不存在等错误 rc 仍可能是 0。
- 认证失败（HUNYUAN_API_KEY 空）：`error.code=="MISSING_CREDENTIAL"`，message 提示 provider tokenhub 缺凭据。
- 会话不存在：`omit --session-id to start a new Session`。

## 会话生命周期（多轮上下文）

1. 第一次调用**不带** `--session-id`，从返回的 `session` 事件抓 `sessionId`。
2. 后续调用带 `--session-id <抓到的真实id> query` 续聊。
3. 不要自己编 sessionId；`--session-id` 不接受新建，只接受已存在。

## 网关实现要点（subprocess 包装）

- 直接 `subprocess.run([DSH,"headless","--json",...])`，不要走 `dsh_bridge.sh`（它吞 stderr，出错时无从排查）。
- env 必须带：`DSH_HOME=<本机凭据文件>`、代理 `http_proxy/https_proxy=http://127.0.0.1:7890`、key 从 600 文件读入 `HUNYUAN_API_KEY`、`DSH_TELEMETRY_DISABLED=1`；`cwd=/opt/data`。
- key 只读进进程环境变量用于注入，**不打印、不写日志、不进响应**。
- 单次 timeout 给足（60–90s，headless 每轮重载 system prompt + 技能目录）。
- 单人自用单会话即可；网关进程重启则会话重置。
- 监听 `0.0.0.0` 只是让宿主机 nginx 经容器 IP 反代，不映射公网端口。

## 验证顺序

1. 先 `/health`（确认进程活着、sessionId 状态）。
2. 再单次 `/ask`（确认能调到大肥鱼、返回干净答案）。
3. 最后两轮：`记住数字7391` → 隔一轮 `刚才的数字是多少` 答对，证明 session 复用生效。

## 本地 curl 注意

环境有全局代理时，访问 `127.0.0.1:<port>` 要加 `curl --noproxy '*'`，否则请求可能被代理劫持或超时，误判成网关挂了。

## 公网入口现状（判断能否给 HTTPS/WSS 地址时的排查）

用户不买域名时通常**没有**现成公网 HTTPS 域名。排查命令（在宿主机）：`ps -eo args | grep '[c]loudflared'`（临时隧道）、`ls /etc/cloudflared/ /root/.cloudflared/`（命名隧道配置）、`grep -rhi 'server_name' /etc/nginx/conf.d/`（全 `_` 即无 TLS 站点）、`ss -tlnp | grep ':443 '`（常被 sshd 占）。结论：这种配置下只有明文 `http://<公网IP>:80`，不是 WSS；设备若强制要 WSS 需另议。
