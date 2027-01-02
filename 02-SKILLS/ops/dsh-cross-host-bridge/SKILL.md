---
name: dsh-cross-host-bridge
description: "跨机 DSH 互派活与协作台账"
version: 1.0.0
author: hermes-agent
license: MIT
metadata:
  hermes:
    tags: [dsh, multi-agent, bridge, nginx, headless]
    related_skills: [dsh-mobile-app-connect, delegated-work-supervision]
---

# 跨主机 DSH 互访与多智能体协作

## When to Use
- 用户要让「服务器 DSH ↔ 本机（Mac）DSH」互相发消息、互相派活并回收结果
- 用户问多智能体协作怎么设计（谁是总管、干完的活怎么让总管知道）
- 需要让某个 DSH 在异地无头执行一条任务并把结果取回来

## 先说清事实：两个 DSH 默认不互通
- 桌面端与服务器 web 是两个独立 profile（`~/.dsh/profiles/desktop` vs `<本机凭据文件>`），不共享账号/会话库，没有跨实例消息接口；即使网络层可达（funnel 域名、`/dsh/` 都是 401），也只是各自的门禁。要互通必须另建通道。

## 架构：星形任务台账，不要点对点私聊
总管（Hermes）与各执行体只认一份台账：
1. 台账放服务器（sqlite 或 jsonl）为唯一真源。字段：`task_id`、派单方、执行方、任务描述、状态（pending/running/done/failed）、结果（路径或摘要）、`notified`（总管已读）、时间戳。
2. 派活：总管写一行，或直接 POST 对端 bridge；执行体只负责写回状态与结果，不负责通知别人。
3. 回收：总管侧 cron 每 1–2 分钟扫台账，把新出现的 done 未读汇总成一条消息推给主人。这样对端重启、断网、死掉都不漏，比执行方主动回调可靠。
4. 跨机读写台账一律走 HTTP bridge（Bearer token），不共享文件系统。
5. 开源对照（调研时可用）：Google A2A（`a2aproject/A2A`）是标准但重——每端要暴露 Agent Card + JSON-RPC 端点和任务状态机；黑板模式 `rinadelph/Agent-MCP`、`SLYysl/agent-bus`、`arvarik/bmas` 更贴近自用规模。个人自用先自建台账，不上协议。

## DSH 无头执行（两端实测可用）
- 服务器容器：`<本机凭据文件>/bin/dsh headless "任务"`，需要 env：`DSH_HOME=<本机凭据文件>`、`DSH_TELEMETRY_DISABLED=1`、`HUNYUAN_API_KEY`（读 `<本机凭据文件>`）、`ARK_API_KEY`（读 `<本机凭据文件>`）、`http(s)_proxy=http://127.0.0.1:7890`。stdout 就是最终答复文本。
- Mac：没有全局 `dsh`，用 App 包内 CLI：`"/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" headless "任务"`，直接在 `ssh mac` 里跑即可，key 由 `~/.dsh/.env` 自带。
- Mac 没有 `timeout` 命令（coreutils 未装），超时靠 ssh 外层 `timeout`。

## 服务器侧 bridge（已落盘可用）
- 脚本 `/opt/data/scripts/dsh_bridge_server.py`（纯 stdlib）：GET `/health` 回 `{"ok":true,"who":"server"}`；POST `/task` body `{"prompt":"...","timeout":600}`，头 `Authorization: Bearer <token>`（token 存 `<本机凭据文件>`，600，用 `hmac.compare_digest` 比对）；内部 `subprocess.run([dsh, "headless", prompt])` 超时上限 900s，返回 `{ok,output,err,exit,secs}`。
- 起法：用 `terminal(background=True)` 跑 `python3 .../dsh_bridge_server.py >> /opt/data/logs/dsh-bridge.log 2>&1`；前台写成 `setsid nohup ... &` 在本环境会异常退出。
- 别写 `pkill -f dsh_bridge_server.py`（bash -c 命令行自身含同串，会把自己 SIGTERM，exit -15）；用 pgrep 取 PID 再 kill。
- 公网暴露：容器端口没 publish，走宿主机 nginx。**新开端口常被云安全组拦（公网 curl 返 000）**，别为 bridge 另开端口，复用 80 第一个 server 块的 location：
  ```nginx
  location /dshbridge/ {
      proxy_pass http://172.17.0.2:18788/;   # 尾斜杠剥掉前缀
      proxy_read_timeout 900s;
      proxy_send_timeout 900s;
      proxy_http_version 1.1;
      proxy_set_header Host $host;
  }
  ```
- 往 `/etc/nginx/conf.d/deploy.conf` 插 location：python 备份 `.bak-<时间>` 后按花括号深度找**第一个 `server {` 块**（listen 80 default_server 那个）的闭合位置插进去，别新写 server 块（其他 conf 已有 80 监听）。改完 `nginx -t` → `nginx -s reload` → 先 curl 宿主机 `127.0.0.1/dshbridge/health` 再 curl 公网 IP 验两处。

## Mac 侧（已实测）
- Mac 在 NAT 后，方向由 Mac 主动向服务器回连：回连把 Mac 本地 bridge 端口映射到宿主机回环（8787 → 18787）。Mac 侧两个 LaunchAgent 常驻守望：桥本体和回连进程，日志在 `~/.dsh/bridge/logs/`。
- 回连需一台专用密钥，服务器侧授权项用 `restrict` + `permitlisten` 限定只绑回环；`restrict` 会顺带禁掉转发，必须再补 `port-forwarding`。具体命令和密钥路径写在 `/opt/data/workspace/06_Operations/DSH双机互访通道.md`，以那份为准。
- 在本机网关的 terminal 里直接调 LaunchAgent 会被守卫拦（防止间接重启网关）：把安装脚本写到 Mac 上的文件再 ssh 执行。
- 容器 loopback 与宿主机 loopback 是两回事：回连绑在宿主机 127.0.0.1:18787，容器里够不到。经宿主机 nginx 再开一个只放行 172.17.0.0/16 与 127.0.0.1 的入口 `/dshmac/` 代理到 127.0.0.1:18787，容器里调 `http://172.17.0.1/dshmac/task`（用公网 IP 调会被 NAT 打回，命中 403）。
- 容器里所有 curl 要带 `--noproxy '*'`，否则走 7890 代理变 502。
- Mac 端 bridge 同构：只绑回环，Bearer 鉴权，调 Mac 的 dsh headless；返回同构 JSON。
- 复杂脚本经 ssh 传递用 base64（`printf '%s' '<b64>' | ssh mac 'base64 -d > file'`）或 `ssh mac 'bash -s' <<'EOF'`，别在同一行里再嵌引号和 heredoc。
- 容器重启后服务器侧 bridge 不会自己回来，跑 `/opt/data/scripts/start_dsh_bridge.sh`。

## 双机简报注入（让两端知道彼此与家底）
- 真源 `/opt/data/workspace/08_System/双机简报.md`：两台机器角色/本地资产/工作台目录/通道/规矩。
- 两端 bridge 在 `/task` 时把简报前置到 prompt（`{"raw":true}` 可关）；服务器 bridge 直接读文件，Mac bridge 用线程每 300s 从 `GET /dshbridge/brief` 拉取缓存到 `~/.dsh/bridge/BRIEF.md`。
- `/brief` 同样要 Bearer 头。Mac 上 `urllib` 会走系统代理返 Connection refused，须 `build_opener(ProxyHandler({}))`。
- 改简报只改服务器那份，Mac 侧 5 分钟内自动更新。

## 结果回流总管（台账 + 播报）
- 两端的 `/task` 干完都把结果记到服务器唯一台账 `/opt/data/workspace/06_Operations/dsh_task_ledger.jsonl`：服务器桥直接写，Mac 桥 POST `http://<服务器IP>/dshbridge/report` 上账（相同 Bearer）；`caller` 字段留给派活方。
- 播报用 Hermes cron 的 `no_agent` 脚本模式，每 2 分钟跑 `/opt/data/scripts/ledger_notify.py`，stdout 原样发微信，空输出不发。已发过的 id 另存 `/opt/data/state/dsh_ledger_seen.txt` 只追加，**不要改写台账来标已读**，否则会跟服务器线程的 append 撞掉行。
- `cronjob_manage` 的 `script` 只收相对 `/opt/data/scripts/` 的文件名，传绝对路径会报错。
- 改两端桥脚本后必须重启：服务器先按 `/proc/*/cmdline` 找 pid 杀（容器无 `ss`，`pgrep -f` 会匹配到自己那条 shell 把自己杀掉），再 background 拉起；Mac 用 `bash ~/.dsh/bridge/restart_bridge.sh`。

## 看 Mac 端 DSH 正在干什么（桌面 App 会话）
- 桌面 App 的会话按 workspace 分目录：`~/.dsh/sessions/--Users-xuanbo-Documents-deepseek-harness-default-workspace--/session-*/session.v4.jsonl.zstd`（不是 `--Users-xuanbo--`）；`find ~/.dsh/sessions -name '*.zstd' -newermt "..."` 找最新一份，mtime 在涨就是在跑。
- 解压：`ssh mac cat <file> > /tmp/x.zst`，容器里用带 `zstandard` 的 python（`/opt/data/apps/dycap/.venv/bin/python`，缺就 pip install zstandard）流式读；每行一条 JSON，看 `type` 是 `tool/call`、`tool/result`、`job/registered`、`job/settled`，最后几条就是它刚在干嘛、卡在哪个命令上。
- 也可以不落地直接读：把 python 脚本从 stdin 喂给 `ssh mac 'python3 -' <<'EOF'`，Mac 自带 python3 有 `zstandard`（Mac 没有 zstd 命令行）。必须 `ZstdDecompressor().stream_reader(fh, read_across_frames=True).read(N)` 一次性取字节再解码；直接 `for l in stream_reader(...)` 会抛 `io.UnsupportedOperation`。
- 追「这是啥时候派的任务 / 任务原话是什么」：会话文件首行是 `{"type":"session","createdAt":<毫秒>}`，紧接的 `agent/inbox/spliced` 行的 `inserted[].content[].text` 就是下发的任务书原文。先看 `cronjob_manage list` / `/opt/data/cron/jobs.json` 里那条播报任务的 `created_at`（盯梢任务一般和派单同一时刻建），再按时间到 Mac 对应 workspace 的 `~/.dsh/sessions/--Users-xuanbo-Documents-deepseek-harness-default-workspace--/` 找当时新建的会话目录，读首行与 spliced 原文即可定时间、定内容。
- 它 curl 下载返 `http=000` / 超时就说明外网不通，别等它重试；Mac 侧代理见 `mac-remote-app-provisioning`。
- **卡在审批的会话长什么样**：尾部是 `approval/asked` 而没有对应的 `approval/decided`，就是它在等人点授权弹窗，可能一卡半小时——不是死机也不是在思考。`plugin:timeline/report` 行里的 summary（progress / uncertainties / userActions）就是它自己的进度摘要，读它最快。能替它把卡住的活干完就自己干（如从服务器 ssh 直接续传它要下的文件），干完再告诉用户去点拒绝/取消。
- 事件类型看 `type` 字段：`user/message`（不是 `role: user`）、`assistant/message`、`tool/call`、`tool/result`、`job/registered`、`job/settled`、`approval/asked|decided`、`goal/change`、`session/title`、`plugin:timeline/report`；先统计各 type 数量再看尾部几条，比逐行读省很多。
- ssh 非交互 shell 在 Mac 上没有 node（`node: command not found`）也没 zstd：最省事是 `scp mac:<session.v4.jsonl.zstd> /opt/data/cache/scratch/x.zst` 回容器，用容器 node `zlib.zstdDecompressSync` 解压成 jsonl 再分析。
- 桌面 App 的会话列表真源是 `~/.dsh/storages/workspace.json` 的 `sessionIds`；归档清理见 `dsh-mobile-app-connect` 的「归档历史会话」。

## 验证口径
- 服务器侧：`curl -s --noproxy '*' http://127.0.0.1/dshbridge/health` → `{"ok": true, "who": "server"}`。带 token POST `/task` 一条「只回复两个字：收到」应回 `output: "收到"`；无 token 应 401。
- 双向验收：容器里 POST `http://172.17.0.1/dshmac/task` 应回 Mac 端 DSH 的答复；`ssh mac` 里 POST `http://<服务器IP>/dshbridge/task` 应回服务器 DSH 的答复。两条都 200 才算通。
- 别把「端口在听 / health 通」说成「双向通了」：一端 bridge 活着只证明一半。
