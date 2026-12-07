# 无桌面 Linux 上的 Codex device auth 与代理入站

适用范围：在没有桌面的服务器上登录 Codex、走代理完成 device auth、验证 remote-control 命令族。与 Mac 端桥接进程排查是同一链路的不同端。

## device auth 要点
- `codex login --device-auth` 必须分配 TTY（`ssh -tt ...`）才会打印授权链接和一次性验证码；不带 TTY 时命令挂起、日志为空，容易误判为网络不通。
- device auth 实际请求 `auth.openai.com`，不是 `chatgpt.com` / `api.openai.com`。代理规则漏掉这个域名会报 `error sending request for url (https://auth.openai.com/api/accounts/deviceauth/usercode)`。验证通道时要单独测这个域名。
- 链接和验证码只发给用户本人，不落盘、不留存；授权完成后清掉日志。需要本人授权时，由我跑完命令拿到结果直接发用户，不让用户自己 SSH 去跑。

## 代理连通性分级验证（避免假阴性）
1. CONNECT 隧道 200：代理转发层通。
2. TLS 握手成功：证书链和目标端口通。
3. 真正拿到 HTTP 响应体：这一域名才算可用。

用 `curl -v` 看三段。CONNECT + TLS 都成功但请求读不到响应，优先怀疑 h2 协商，用 `--http1.1` 复测。短超时把响应体阶段掐断会给出假的 000，别据此判定不通。

## h2 卡死修复
在 `~/.codex/config.toml` 写入（改前备份）：
```
[http]
http2 = false
```
curl 侧先用 `--http1.1` 验证该域名可读，再让 codex 重试。

## mihomo / Clash 系代理入站排查
- 配置写了 `port:` 但 `ss -tlnp` 看不到监听：先用管理 API reload（`curl -X PUT -H "Authorization: Bearer $SECRET" http://127.0.0.1:<controller>/configs -H 'Content-Type: application/json' -d '{"path":"<config.yaml>"}'`），不行就重启进程让它完整读配置。reload 后核对节点数和监听端口是否都出来。
- 管理 API 的 secret 从 config.yaml 读，只在命令里用，不回显。
- `bind-address` 可能是 Docker 网桥地址（如 `172.18.0.1`）而非 `127.0.0.1`；测错地址会得到全 000 的假阴性，先 `ss -tlnp` 确认实际监听地址再测。
- 直连返回 `unsupported_country_region_territory` 403 是地区限制，属预期；是否走代理由用户拍板，用户授权后直接解决连通性。

## 服务端 app-server daemon 排查（iPhone 上 VM-0-16-ubuntu 红点时查这里）
服务器 <服务器IP>（hostname `VM-0-16-ubuntu`）上的 Codex 是 app-server daemon 形态，与 Mac 的 remote-control 桥接不是一回事，命令也不同。
- 用官方 daemon 管理命令，别手工拼启动参数：`codex app-server daemon version`（看 status）、`start`、`restart`、`stop`、`enable-remote-control`。`/usr/local/bin/codex` 是软链到 `/opt/node/bin/codex`。
- `daemon version` 报 `failed to connect to .../app-server-control.sock: No such file` 就是 daemon 没在跑；此时 `ps aux | grep -iE '[a]pp-server|[c]odex.*daemon'` 通常也查不到进程。
- 关键文件路径：`/root/.codex/app-server-daemon/daemon.pid`（内容是带 processIdentity 的 **JSON**，不是纯数字 pid！用 `python3 -c "import json;print(json.load(open(p))['pid'])"` 取，直接 `cat` 塞给 `kill`/`/proc/$PID` 会因字符串太长报 ambiguous redirect / 参数错）、`daemon.stderr.log`、`/root/.codex/app-server-control/app-server-control.sock`。
- 恢复成功的判据是 `daemon version` 返回 `"status":"running"` 且带上 `appServerVersion`；光看到 `process_spawn` / `pid_write` 的 JSON 日志不等于起来。
- 注意 CLI 版本与 managed daemon 版本可能不一致（实测 CLI 0.173.0、daemon 0.174.0），以 daemon 版本为准。
- **daemon 拉起后仍可能连不上云端**：日志 `failed to refresh available models: ...` 说明网络层不通。此时 daemon 用的代理环境是启动时继承的，重启时要显式带对端口，见下节。

## 服务端代理端口：端口和配置、版本都可能不一致
- 服务器上的 mihomo（`/opt/mihomo/mihomo -d /opt/mihomo`）配置里写 `port: 7893`，但管理 API `/configs` 可能回报 `port=0, socks=0`——**配置写了不等于生效**。先用 `ss -tlnp | grep mihomo` 看真实监听端口，只看到 9093（管理端口）说明 HTTP/SOCKS 入站都没开。
- 端口数字两端不同，别照抄 Mac 的 7890：Mac ClashX 用 7890，服务器 mihomo 配置写 7893、管理端口 9093、socks 7894。给 daemon 设 `HTTPS_PROXY` 前一定先 `ss -tlnp` 确认那个端口真在监听，设成没监听的端口（如 7890/7893）会 connection refused。
- 管理 API reload（`curl -X PUT .../configs -d '{"path":"..."}'`）返回 204 也可能端口仍不出；以 `ss -tlnp` 和 `/configs` 实际回报为准，别信 reload 的返回码。
- mihomo 日志（`/opt/mihomo/run.log`）里若看到容器 IP（如 172.18.x / 10.2.x）的转发记录，说明**透明代理**只接管了容器流量；宿主机上起的 Codex daemon 发不出请求时，得靠显式 HTTP 代理入站，不能假设透明代理也罩得住宿主进程。
- 给 daemon 换代理环境要 `daemon restart` 才生效；用 `env -u HTTPS_PROXY -u HTTP_PROXY -u ALL_PROXY ... codex app-server daemon restart` 清掉旧代理重启。改完 `tr '\0' '\n' < /proc/<pid>/environ | grep -i proxy` 核对是否带对。

## 多个 mihomo 进程并存与稳定绑定（2026-12-05 实测）
- **可能有不止一个 mihomo 进程在跑**：`ps aux | grep -iE '[m]ihomo'` 会把全部列出来。实测旧进程（22:37 启动）和新进程并存，旧进程仍占着规则/端口，导致配置改了、新进程也重启了，`127.0.0.1:7893` 却一直超时。清掉旧进程、`ss -tlnp` 只剩一个 mihomo 后，同一地址连测 3 次 chatgpt.com 全 200。改完配置代理还不对，先数进程个数，别只盯配置。
- **稳定绑定选 `0.0.0.0`，daemon 代理指 `127.0.0.1:<port>`**：宿主 mihomo 的 `bind-address` 从 Docker 网桥地址改成 `0.0.0.0`（同时监听 127.0.0.1 和网桥），daemon 的 `HTTPS_PROXY/HTTP_PROXY/ALL_PROXY` 统一指 `127.0.0.1:7893`。理由：127.0.0.1 永不随 Docker 网络变化，而 `172.18.0.1` 这类网桥地址会随 Docker 重建而变；又不能只绑 127，因为已有容器通过 7893 走代理，绑死 127 会断掉它们。
- 代理层全绿后服务器端日志仍未必出现明确 `connected`，这是常态，别因此反复重启 daemon；最终以用户在 iPhone Codex 上刷新红点是否变绿为准。

## 命令族实测（codex-cli 0.173.0）
- `codex remote-control` 标 `[experimental]`，子命令 `start` / `stop` / `pair`，选项 `--json`、`--no-daemon`。
- `codex login --device-auth` 的 `--device-auth` flag 在 `codex login --help` 里确认存在。
- 升级：`npm install -g @openai/codex@latest`。

## 可行性验证类任务的证据纪律
报告严格分「官方文档支持 / 实测通过 / 未验证推测」三类。无桌面 Linux 当 remote host、Mac 关机后独立运行这类问题，官方文档自相矛盾且功能请求仍 Open 时，不凭文档断言可行，标为需实测；逐项实测前不宣称完成。
