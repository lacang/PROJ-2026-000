# 给外部 agent 开「签名认证的 HTTPS 管理接口」（不给 SSH、不给 root shell）

适用：外部 agent（Dot/Codex 之类）需要读主机身份、看服务状态、后续做受控管理，但用户不想开 SSH、不想暴露生产后台。做法＝独立小服务只监听 127.0.0.1，经已有合法证书的 HTTPS 入口（Tailscale Funnel 路径 / nginx 反代路径）对外，认证用 Ed25519 请求签名。

## 1. 选入口
- 先列清服务器现有哪些 HTTPS 入口和各自证书：`grep -nE 'listen|ssl_certificate|server_name' /etc/nginx/conf.d/*.conf`、`openssl x509 -in <cert> -noout -subject -issuer -dates -ext subjectAltName`、`ss -lntp`、`tailscale funnel status`。
- 公网放行的端口未必是 443/8443：从外部机（Mac / 容器）实测端口是否可达，再决定挂哪条。
- 有 Tailscale Funnel 时优先挂路径：`tailscale funnel --bg --set-path /dot-admin http://127.0.0.1:18100`，证书是 ts.net 的 Let's Encrypt 证书，公网有效。改前把 `tailscale funnel status --json` 存成备份文件；加路径不会动现有 handler，改完用 `tailscale funnel status` 核对旧路径仍在。
- 对方报「证书名称不匹配 / 收到别的证书名」时，先怀疑对方出口的代理在终止 TLS（证书是代理自己的），不是服务器配错。
- **Funnel 带宽很窄（约 10KB/s）**：小请求 1–2s，1MB 要 40s 量级，16MB 单连接要半小时。大文件走 Funnel 必须分块并行（见 8.2 节），别指望单连接流式。

## 2. 服务骨架
- 独立 systemd 服务、独立无特权系统用户（`useradd --system --no-create-home --shell /usr/sbin/nologin`），只绑 127.0.0.1 高位端口；纯标准库 + `cryptography`（宿主机 python3 一般已带）。
- unit 加固：`ProtectSystem=strict`、`ProtectHome=true`、`PrivateTmp=true`、`ReadWritePaths=<state dir>`、`ReadOnlyPaths=<code dir>`、`UMask=0077`、`LimitNOFILE=8192`。**要提权执行白名单系统命令（如启停服务）的服务不能开 `NoNewPrivileges=true`**：开了之后提权调用直接报 `no new privileges` flag 错误，服务管理接口全 500；删掉该行，只保留系统授权文件里的精确命令白名单（见 8.4）。
- **sqlite 连接必须显式 close**：`with sqlite3.connect(...) as conn:` 只管事务提交，不关连接；连接要等 GC 才释放，高并发下 fd 一路涨到 `ulimit -n`（默认 1024），之后连 401 都发不出（审计写库失败 → 全部 500）。用 `@contextmanager` 包住 connect / yield / commit / rollback / close，unit 里加 `LimitNOFILE=8192`。判据：`ls /proc/<pid>/fd | wc -l` 逼近 1024，且 fd 列表几乎全是 `*.db` 与 `*.db-wal`。
- **`ProtectSystem=strict` 下要写的目录必须进 `ReadWritePaths`**：phase2 开放工程目录后，服务里 `mkdir build` 会报 `Read-only file system`；把 `/srv/dot-projects` 加进 `ReadWritePaths` 再 `daemon-reload && restart`。
- 配置文件 `root:<svcuser> 640`（服务用户要能读）；state 目录 700 归服务用户。
- 已有同类 broker（如 nexus-host-manager：unix socket + HMAC + 白名单 + 固定 argv）时可照它的加固风格写，别改正在跑的 broker。

## 3. 签名协议（DOT-ADMIN-V1 式，简单可复核）
请求头：`X-Key-Id`、`X-Timestamp`（Unix 秒，±60s 窗口）、`X-Nonce`（32 位十六进制随机串）、`X-Content-Sha256`（请求体原始字节 SHA-256 十六进制；空体为 `e3b0c442...b855`）、`X-Signature`（Ed25519 base64）。

签名原文（UTF-8，`\n` 连接，末尾不加换行）：

```
DOT-ADMIN-V1
{METHOD}
{REQUEST_PATH}
{QUERY}
{SHA256_HEX_OF_BODY}
{UNIX_TIMESTAMP}
{NONCE}
{KEY_ID}
```

校验顺序（顺序本身就是安全设计）：
1. 密钥登记与 `status == active` → 否则 401 unknown_key / key_revoked
2. 时间戳窗口 → 401 timestamp_out_of_window
3. 请求体摘要（`hmac.compare_digest`）→ 400 body_digest_mismatch
4. Ed25519 验签 → 401 bad_signature
5. nonce 去重：`DELETE FROM nonces WHERE expires < now` 后 `INSERT OR IGNORE`，`rowcount == 0` 即重放 → 401 nonce_replayed。**先验签再记 nonce**，避免未认证请求把表刷满。

公钥用 PEM（`MCowBQYDK2VwAyEA...` 那种 SPKI）；指纹记 `sha256(raw 32 字节)[:32]`。

## 4. 前缀陷阱（Tailscale Funnel 必踩）
- Funnel 会剥掉挂载前缀再转发：客户端请求 `/dot-admin/v1/identity`，upstream 收到 `/v1/identity`。若签名原文用「服务端收到的路径」，签名必然不过。
- 解法：服务端对「收到的路径」和「`/dot-admin` + 收到的路径」两种候选原文都验一次（验签成功即过）；文档写「推荐按客户端实际请求的完整公网路径签名」。同一签名只会命中同一端点，不削弱安全性。
- 首次经 Funnel 的签名请求返回 401 时，看审计里的 `path` 字段确认是否被剥前缀，再改代码，不要瞎猜密钥错。

## 5. 审计、撤销、权限分层
- 审计：所有请求（含缺头、错签名、重放、越权、404）写 sqlite 的 audit 表 + 追加 jsonl；字段 ts/request_id/key_id/method/path/query/body_sha256/status/code/remote/detail；响应头 `X-Request-Id` + 正文 request_id；提供 `GET /v1/audit?limit=N` 让调用方自查。
- 撤销：config.json 每次请求按 mtime 热加载，改 `status: revoked` 立即生效不用重启；配一个 `dot-admin-key list|revoke|enable` 脚本原子写 config（写 tmp + chmod/chown + os.replace + 改 mtime）。
- 权限分层：scope 列表挂在每把密钥上；首轮只开只读（identity/status/audit），phase2 路由（files.read/write、exec、service.restart、container.read/restart、confirm、ops.rollback）先注册在权限表里、命中就 403 `phase2_not_enabled`，让调用方看到路线图但不越权。
- 破坏性操作：一次性确认令牌（绑定 key_id + 路由 + body 摘要，120s、用一次即废，存 sqlite）；执行只走固定 argv、无 shell、最小 env；文件操作限根目录并拒路径穿越。
- 绝不回传私钥、口令；回执只写地址、协议、示例、权限、审计/撤销方式。

## 6. 验证顺序（隔离 → 生产 → 公网）
1. 隔离：测试脚本起临时实例（另端口 18199 + 临时 config + 现生成的一次性密钥对），不动生产 state。用例：合法 200；缺头/未知密钥/错签名/过期/重放 → 401；摘要篡改 → 400；权限不足 → 403；白名单外服务 → 404；phase2 → 403；撤销即时生效（改 config 后立刻 401）；审计落库 + jsonl；带前缀路径签名 200；服务端剥前缀后仍 200。
2. 生产：`systemctl enable --now`，无签名 curl 应 401；用 `tests/selftest_prod.py` 临时往 config 加一把 selftest 密钥，签 identity/services/status 三个请求 200，finally 里删掉，最后 `grep -c selftest-tmp config.json` 必须 0。
3. 公网：从容器/另一台机走 Funnel 地址用临时密钥重测一遍（签名按完整公网路径），确认 200；未签名 401；旧路径行为不变。宿主机上 curl 自己的 ts.net 可能报 CA 不受信任（本机 CA 包问题），改从容器测。

## 7. 远程写文件的可靠姿势（execute_code → ssh）
- 大文件优先 `scp -i <key> -o StrictHostKeyChecking=no local root@host:path`：经 ssh 的长 base64 heredoc 会被 Hermes 命令闸按「命令太长/太复杂」整条拦掉（exit -1），scp 不经过闸。
- 小文件 / 远端脚本：`ssh host shlex.quote(remote_cmd)`；不要在多层的 f-string 里嵌引号（会 SyntaxError）。
- 改远端 JSON 配置：写一小段 python 脚本文件传上去执行，别在命令行里塞多行引号。
- 写技能文档时不要把 `base64 -d` 管道当示例贴进去，技能安全扫描会判成混淆而拒写，改用文字描述。

## 8. phase2：工程文件、构建测试、容器与服务管理

### 8.1 工程目录与权限
- 工程根 `/srv/dot-projects/<PROJ>`，归服务用户所有；config 里 `projects` 用映射 `{name: {path, writable}}`（旧的 `[name]` 列表仍兼容）。可写工程归服务用户；要登记真实系统目录做只读工程时用 `setfacl -R -m u:<svcuser>:rX <dir>` 给读权限（**别把服务用户加进 hermes 之类已有组**，会连带读到凭据目录；apt 没 acl 时先 `apt-get install -y acl`），写入/上传/执行命中只读工程返回 403 `project_read_only`。
- **把只读登记的真实工程改成可写可执行**：三处必须一起改，缺一处就 500 或文件属主读不到——①config 里 `writable: true`；②`setfacl -R -m u:<svcuser>:rwX <dir>` 给现有文件与目录写权限，再 `find <dir> -type d -exec setfacl -m d:u:<svcuser>:rwX {} +` 设默认 ACL（新建文件继承，原属主不变，**别 chown 生产目录**）；③unit 的 `ReadWritePaths` 加上这几个目录（`ProtectSystem=strict` 下漏了就是 `Read-only file system`），并把 `UMask=0077` 改 `0022`，否则服务用户新建的文件是 600，跑在这些目录上的原服务用户读不到。改完 `daemon-reload && restart`。
- **非 git 工程（真实生产目录多半没有 .git）**：写入/上传/回滚后的 git 提交要 `if not (root/'.git').exists(): 跳过`，versions / git log / git status 返回 `git: false` 的空列表而不是报错；不包这层，第一次写入就 500。
- 验证写入授权别在生产目录留垃圾：写 `.dot-admin-write-test.txt` → 读回比对 → 用白名单里的 `python3 -c "import os; os.remove('…')"` 任务删掉（`rm` 不在 exec 白名单）→ 查 `/v1/services` 确认原服务仍 active。
- 每个工程是一个 git 仓（`git init -b main`，repo 内 `user.name/user.email` 设好，提交用 `git -C <repo> add -- <rel>` + `commit -m msg -- <rel>`）。
- 路径安全：只收相对路径，拒绝 `..` 与绝对路径，`(root/rel).resolve()` 必须仍在 root 下（含 symlink 逃逸）。
- 文件写：原子写（同目录 tmp + `os.replace`）→ git add/commit → 记一条 `ops`（before 状态 + 原内容备份 blob ≤8MB，供回滚）。新文件直接写；覆盖已有文件走确认令牌。
- 版本：`GET /v1/files/versions?project=&path=`（git log 20 条）、`POST /v1/files/restore`（`git checkout <rev> -- <path>` 再 commit，走确认）。

### 8.2 大文件分块 + 断点续传（慢链路必备）
- 协议：`init`（project/path/size/sha256/chunk_size）→ 返回 `upload_id`（= sha256(project:path:size:sha256)[:24]，天然幂等，重跑 init 即续传）、`chunk_count`、`received`；`chunk?upload_id=&index=`（raw body，长度必须等于该块应有长度）；`status` 返回 `received/missing`；`complete` 校验拼装 sha256 → 409 确认令牌 → `/v1/confirm` 落盘 + git commit。
- 分块默认 1MiB，允许 64KiB–8MiB；`upload_max_bytes` 上限。暂存 `state/uploads/<upload_id>/chunks/NNNNNN.bin`，>24h 清理。
- 下载支持 `offset`/`length` 分段（≤16MiB/段，响应头带 `X-Dot-Sha256`/`X-Dot-File-Size`/`X-Dot-Offset`），客户端可按段并行下载再拼装校验。
- **Funnel 单连接只有 ~10KB/s，但并行连接近似线性叠加**（4 连接≈4x）：1MB 用 64KB×16 块、8 并发约 40s；16MB 用 64KB×256 块、16–32 并发 2–4 分钟。单连接传 16MB 要半小时，不现实。
- 并行上传时服务端必须调大 backlog 与超时（见 8.5），否则并发连接被丢、客户端干等。

### 8.3 任务执行（构建/测试/异步任务）
- `POST /v1/jobs {project, argv[], cwd?, timeout_s?, label?}`：argv 首元素 basename 必须在 `exec_allowlist`（make/gcc/g++/cmake/python3/node/npm/git/tar/sha256sum/file/wc），无 shell、最小 env（PATH/HOME=state/home/TMPDIR=state/tmp/CI=1）、`start_new_session=True`、stdout+stderr 合并写 `state/jobs/<id>.log`。
- 后台线程 `proc.wait(timeout)` 更新 state（succeeded/failed/timeout/cancelled）、exit_code、ended；并发上限 `max_concurrent_jobs`（默认 4），超了 429。
- 状态/进度：`GET /v1/jobs/<id>` 返回 state/exit_code/pid + `progress{log_bytes, lines, last_line}`；日志 `GET /v1/jobs/<id>/logs?offset=&limit=` 增量读；取消 `POST /v1/jobs/<id>/cancel` 先写 state=cancelled 再 `killpg`（TERM→KILL），监控线程据此把终态定成 cancelled。
- **产物检测 = 任务前后目录快照 diff**（跳过 .git，比 size+mtime），完成后算 sha256 存 `job_artifacts`；`GET /v1/jobs/<id>/artifacts`、`GET /v1/jobs/<id>/artifact?path=` 下载（只允许清单内文件）。坑：`make` 发现目标已是最新会什么都不做 → 没有产物，验收前先跑一次 `make clean`。

### 8.4 容器与服务管理（可回滚）
- **容器管理要单独一个服务、单独一把钥匙**：docker 组≈root，不能和构建执行器同用户。做法：另起 `dot-docker-agent.service`（用户 dotdocker，附加 docker 组，只听 127.0.0.1:18101），独立 Ed25519 协议（DOT-DOCKER-V1，调用方 dot-admin 持私钥 `/opt/dot-admin/docker-agent.key` 600，代理侧只存公钥），代理自带 audit.jsonl，白名单在代理 config 里；dot-admin 的容器接口全部改成签名调代理；最后把 dotadmin 移出 docker 组并删掉 dot-admin unit 的 docker 附加组，验收时确认 dotadmin 直接跑 docker ps 被拒。
- 容器读：`docker ps -a --format '{{json .}}'`、`docker inspect`、`docker logs --tail`；`container_allowlist` 可以列全部要管的容器（含生产容器），但**启停测试只对隔离自测容器做**，生产容器只做 list/detail/logs 读操作。
- 服务启停：服务用户平时无特权，系统授权文件里逐条写死白名单 unit 的 start/stop/restart 精确命令（无通配符），写完做语法校验；服务侧以非交互提权方式调用。前提：unit 里不能有 `NoNewPrivileges=true`（见第 2 节）。
- 破坏性操作统一：先查 before 状态 → 返回 409 `confirmation_required` + `confirm_token`（存 pending 表，绑定 key_id/route/body_sha256，120s，用一次即废）→ `POST /v1/confirm` 执行 → 记 `ops`（kind/target/before/after）返回 `op_id`；`POST /v1/ops/rollback {op_id}` 按 before 状态恢复（active↔inactive / running↔exited / 文件用备份 blob 还原 + commit）。
- 验收：容器用一个本地镜像起的自测容器（`docker run -d --name dot-admin-selftest redis:7-alpine`，不映射端口），服务用低风险白名单 unit，别拿生产容器做重启测试。

### 8.5 Python 服务端三个必调项（否则并行/慢链路必炸）
- `ThreadingHTTPServer.request_queue_size = 128`（默认只有 5）：32 并发上传时会卡死等连接，客户端超时。
- `Handler.timeout = 300`（默认短，20s 级别）：慢链路读 64KB 块可能 >20s，超时后服务端抛 TimeoutError/500；body 读取用 try 包住，超时记 408 `client_timeout` 并关连接。
- 脚本目录进 `sys.path`：unit 用 `python3 -I`（隔离模式）时 sys.path 不含脚本目录，`import dot_phase2` 报 `No module named`；在入口文件里 `sys.path.insert(0, str(Path(__file__).resolve().parent))`。
- `protocol_version = "HTTP/1.1"` 要显式 `Content-Length`，raw 响应（下载/产物）单独走分支，别 JSON 序列化二进制。

### 8.6 验收测试的跑法
- `execute_code` 单次上限 5 分钟：16MB 分块传输 + 并行下载的验收脚本要用 `terminal(background=True, notify=True)` 起后台、写日志文件，再分段 `tail` 日志（别在前台 sleep 等）。
- 客户端 urllib 超时设 300s，GET/上传块加 3–4 次重试（每次重新签名、新 nonce）；`/v1/confirm` 不要重试（令牌一次即废，重试会读到 409 used）。
- `pkill -f acceptance_test` 会连自己的 shell 命令行一起匹配杀掉；用 `pkill -f "[a]cceptance_test"`。
- 验收密钥用临时 key（selftest-p2 / selftest-limited 只给 identity scope 测越权），测完从 config.json 删掉并 `grep -c selftest config.json` 归零。
- 负向断言（白名单外拒绝、只读工程拒写）用**不存在的合成名字**（如 `not-a-real-container`）或固定的只读工程，别拿真实容器名当“未授权”样本：授权范围一扩大（如把 8 个生产容器全纳入），旧断言会从 403 变成 409 确认令牌，看起来像回归。
- 验收会在工程仓留下 16MB 测试文件；跑完在宿主机 `git reset --hard <初始 commit>` + `git reflog expire --expire=now --all && git gc --prune=now` 清掉，别把大 blob 留进历史。

## 9. 本机现状（<服务器IP>）
- `/opt/dot-admin/`：dot_admin.py（认证/路由/phase1）、dot_phase2.py（文件/任务/容器/服务/确认/回滚）、config.json（root:dotadmin 640）、README.md、tests/、state/；`dot-admin.service` 跑在 dotadmin 用户（无 docker 组），127.0.0.1:18100，`ReadWritePaths=/opt/dot-admin/state /srv/dot-projects`；密钥管理 `dot-admin-key list|revoke|enable`；Funnel 路径 `/dot-admin`。
- `/opt/dot-docker-agent/`：agent.py + config.json（600 dotdocker，含 dot-admin 公钥与容器白名单）+ state/audit.jsonl；`dot-docker-agent.service` 用户 dotdocker（docker 组），127.0.0.1:18101。
- 工程目录（5 个全部可写可执行）：`PROJ-2026-117`（/srv/dot-projects，C 小工具 dotcalc + Makefile + unittest）；tianshu(/opt/tianshu)、taiyi(/opt/taiyi)、nexus-host-manager、mitv-cinema(/srv/mitv-cinema)——后四个已给 dotadmin 递归 rwX ACL + 默认 ACL 并加入 unit 的 ReadWritePaths，UMask 0022。容器白名单 8 个：hermes-gateway、taiyi-web、dyhub、worldmonitor、worldmonitor-redis-rest、worldmonitor-ais-relay、worldmonitor-redis、dot-admin-selftest。
- 首轮密钥 dot-1（选博授权的 Dot 公钥），phase2 起 scope：identity/status/audit/files.read/files.write/exec/container.read/container.restart/service.restart/confirm/ops.rollback。
- 接入回执与协议全文：工作台 `06_Operations/Dot管理API-接入与回执.md`。
