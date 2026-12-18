# 诊断 App 反复重连 / SSE 长连接被掐

## 1. 分层探测，先定位断在哪一层

SSE 端点：`/m/api/events`（mobile-remote），鉴权头 `x-mobile-token`（值读 `<本机凭据文件>/mobile-remote/auth-token`，不回显）。依次打：

1. 公网隐蔽路径 `http://<服务器IP>/UkkchWUvsBMb/api/events`（经 nginx）
2. `http://172.17.0.2:3082/m/api/events`（mobile-remote 直连）
3. `http://127.0.0.1:3080/m/api/events` 与 `http://172.17.0.2:3080/m/api/events`（DSH web）

```
T=$(cat <本机凭据文件>/mobile-remote/auth-token)
curl -s -N -m 20 -w 'closed after %{time_total}s exit=%{exitcode}\n' \
  -H "x-mobile-token: $T" -H 'Accept: text/event-stream' \
  http://127.0.0.1:3080/m/api/events -o /tmp/ev.body
```

判据：记录「最后一次收到字节 → EOF」的间隔。
- 固定秒数 EOF（如 5.005s、11.4s）且与心跳 25s 无关 → 某跳有空闲读超时。
- 固定秒数正好等于某个 timeout 参数（create_connection timeout=5 之类）→ 找到源头。
- 服务端心跳是 `: ping` / 25s 级，任何小于心跳的空闲超时都会周期性切流。

更精细的探针：Python raw socket 打印每个 chunk 的时间和 `idle_since_last`，EOF 时给出 idle 秒数，最能看出「固定空转多少秒就死」。

## 2. 常见根因：自写 loopback 转发带短超时

`/opt/data/cache/loopback3080_forward.py`：把 `127.0.0.1:3080 → 172.17.0.2:3080` 转给 mobile-remote 桥（桥上游写死 127.0.0.1）。

```python
up = socket.create_connection(TARGET, timeout=5)   # timeout 留在 socket 上！
# ... 之后 up.recv() 5 秒没数据就抛 timeout，pipe 退出，连接被切断
```

修法：建连后 `up.settimeout(None)`。规则：所有自写 TCP/HTTP 隧道、SSE/WS 代理，connect 超时只用建连，连上后 `settimeout(None)` 或设远大于心跳的长超时。

重启转发：脚本自己 double-fork daemon 化，kill 旧 PID 后 `python3 /opt/data/cache/loopback3080_forward.py` 立刻返回；`pgrep -af loopback3080_forward` 和 `tail /opt/data/cache/loopback3080.log` 核实。

## 3. 同一端口多个 listener：确认连接进了哪个进程

`ss -lntp` 无输出时读 `/proc/net/tcp`：hex IP:port（`0100007F:0C08`=127.0.0.1:3080，`020011AC:0C08`=172.17.0.2:3080，`020011AC` 即 172.17.0.2）。拿 inode 找属主：

```
for p in /proc/[0-9]*; do ls -l $p/fd 2>/dev/null | grep -q 'socket:\[<inode>\]' && echo $p && tr '\0' ' ' < $p/cmdline && echo; done
```

在容器里发现 127.0.0.1:3080 是 python 转发、172.17.0.2:3080 才是 node DSH web——别默认你连的端口就是这个进程。

## 4. Node 进程内取证（免改代码、免重启）

用户在跑会话时别重启 dsh web、别盲改插件加日志（模块已加载，改了也不生效）。用 inspector：

- `kill -USR1 <node pid>` → inspector 监听 127.0.0.1:9229（`/proc/net/tcp` 里 `0100007F:240D`）。
- 写小脚本取 `http://127.0.0.1:9229/json/list` 的 `webSocketDebuggerUrl`，用 Node 内置 `WebSocket` 发 `Runtime.evaluate`（`returnByValue:true`）。表达式里别用单引号包 shell，传 base64 更稳。

有用查询：
```js
process._getActiveHandles().filter(h=>h.constructor.name==='Server')
  .map(h=>({p:h.address().port,t:h.timeout,k:h.keepAliveTimeout,h:h.headersTimeout,r:h.requestTimeout}))
```
- `process.binding('natives')['_http_server']` 取 Node 内建 http server 源码行号对照调用栈。
- 动态钩子（挂到 `globalThis.__log`，进程重启自然清）：
  - `net.Socket.prototype.destroy/end`、`http.ServerResponse.prototype.destroy`、`stream.Writable.prototype.end` → 记 `new Error().stack`。栈里出现 `socketOnEnd (node:_http_server)` 说明是对端发 FIN；`finish (node:internal/streams/writable)` 说明响应流被 end 了。
  - `net.Socket.prototype.setTimeout`、`globalThis.setTimeout/setInterval`（按 ms 区间过滤）→ 看 5s 定时器是谁设的。若 `setTimeout` 无命中、server.keepAliveTimeout 改了也不管用，说明掐连接的不在这个 node 进程里，去上游代理/转发行找。
- 完事 `process.getBuiltinModule('node:inspector').close()` 关端口（确认 `:240D` 变 06 TIME_WAIT）。

## 5. 验证

修完再跑探针：空闲 15s 以上不收 EOF（修前 5.005s 必断）；3082 直连也测一遍；公网路径需宿主机 nginx 侧确认 `proxy_buffering off` + 长 `proxy_read_timeout`。
