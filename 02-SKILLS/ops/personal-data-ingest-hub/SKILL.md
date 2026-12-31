---
name: personal-data-ingest-hub
category: ops
description: "手机设备数据定时收进服务器"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [health-data, apple-health, webhook, github-archive, self-hosted, systemd]
    related_skills: [nginx-service-gateway, server-disaster-recovery, personal-knowledge-workspace]
---

# 个人信息数据接收端点（App → 自建服务器 → GitHub 私有仓）

## When to Use

- 「把完整的健康数据实时传到 GitHub」「账单/消费明细定期收进来」——要把手机端数据持续喂给 agent，而不是手动导一次 CSV
- 需要一个带密钥的 HTTP 接收端点：手机 App / 自动化只能填一个 URL 往里 POST
- 数据要进 GitHub 私有仓长期存档，后续分析从仓里读

## 架构（默认选这条）

手机 App 自动化 POST 到 `http://<宿主机IP>/<前缀>/<token>` → 宿主机 nginx 反代到 `127.0.0.1:<port>` 的 stdlib python 服务 → 原始 payload 落到本地 git clone 的 `<dataset>/raw/YYYY-MM-DD/` → commit → **响应 200 之后**在后台线程 push 到 GitHub 私有仓。

- token 用随机 hex 放**URL 路径段**，接口 location **不挂 `auth_basic`**：多数手机 App 只能填一个 URL，自定义 header 麻烦；token 自身就是凭据。
- 不自建 Cloudflare Worker、不经第三方中转：宿主机 + 已有 nginx 就是公网入口，少一个账户少一层故障。
- 服务代码放 `/root/<name>-ingest/`，**不要放进 nginx `alias` 出来的静态目录**（会被静态吐出去）。

## 步骤

### 1 建私有仓

在容器里用 `<本机凭据文件>`（走容器的 127.0.0.1:7890 代理）：

```bash
TOK=$(cat <本机凭据文件>)
curl -sS -x http://127.0.0.1:7890 -X POST -H "Authorization: Bearer $TOK" \
  -H 'Accept: application/vnd.github+json' https://api.github.com/user/repos \
  -d '{"name":"health-data","private":true,"description":"Apple 健康数据自动同步私有仓","auto_init":true}'
```

### 2 端点上机（模板 `templates/ingest-server.py`）

拷模板到 `/root/<name>-ingest/server.py`，只改落盘子目录（如 `health/raw`）。要点：

- 权限：`/<token>` 路径不匹配返回 403；`/healthz` 给探活；`Content-Length` 上限（默认 60MB，防灌爆）。
- 落盘路径 `health/raw/YYYY-MM-DD/HHMMSS_<6位随机>.json`，一条 POST 一个文件。
- `git add` + `git commit` 在 `LOCK` 里做；**push 放 daemon 线程、用独立 `PUSH_LOCK` 串行**，请求先回 200。
- 每个 `git` 调用带 `timeout=120`。
- 环境文件 `/root/<name>-ingest/env`（`chmod 600`）：`HEALTH_TOKEN=<openssl rand -hex 16>`、`HEALTH_REPO=...`、`HEALTH_PORT=8130`。

```bash
ssh root@<host> 'mkdir -p /root/<name>-ingest'
scp server.py health-ingest.service root@<host>:/root/<name>-ingest/
```

### 3 宿主机 systemd

单元用 `EnvironmentFile=/root/<name>-ingest/env`、`ExecStart=/usr/bin/python3 /root/<name>-ingest/server.py`、`Restart=always`、`RestartSec=3`：

```bash
cp health-ingest.service /etc/systemd/system/
systemctl daemon-reload && systemctl enable --now health-ingest
systemctl is-active health-ingest && curl -sS -m 5 http://127.0.0.1:8130/healthz
```

### 4 nginx 反代（插进 listen 80 的 server 块）

在 `/etc/nginx/conf.d/deploy.conf` 端口 80 的 server 块收尾 `}` 之前插（备份 → python 幂等插入 → `nginx -t` → `reload`；细节照 `nginx-service-gateway`）：

```nginx
    location /health-ingest/ {
        client_max_body_size 60m;
        proxy_pass http://127.0.0.1:8130/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 120s;
    }
```

- `proxy_pass` 末尾带 `/` 才会剥掉前缀，上游收到的就是 `/<token>`。
- `auth_basic` 是 per-location 的，本块不写就不需要口令，不受同 server 其他 location 影响。
- 锚点用「目标 server 块末尾 + 下一个 server 注释行」这种唯一串，并加 `if '/health-ingest/' in s` 守卫。
- reload 后第一次请求可能拿到 nginx 的 `405 Not Allowed` HTML（旧 worker 未退，按旧配置落到静态 handler），隔 1–2 秒重发一次即可，不要据此改配置。

### 5 宿主机出网给 git 用

大陆宿主机直连 github.com 常超时；宿主机上有 `mihomo-host` systemd 服务，HTTP 代理在 `127.0.0.1:7893`（7894 实测不是可用 HTTP 代理）：

```bash
git -C /root/<name>-ingest/repo config http.proxy http://127.0.0.1:7893
curl -sS -m 8 -x http://127.0.0.1:7893 -o /dev/null -w '%{http_code}\n' https://github.com   # 期望 200
```

克隆时把 token 写进 remote：`git clone https://x-access-token:<token>@github.com/<user>/<repo>.git repo`，再设 `user.email` / `user.name`。容器里查 GitHub API 用 127.0.0.1:7890，别混。

### 6 端到端验收（必须真推一条）

1. 公网 POST 一条 `{"test":true}`：`curl -sS -m 20 -X POST "http://<IP>/health-ingest/<token>" -H 'Content-Type: application/json' -d '{"test":true}'` → `{"ok": true, "file": ...}` 且几秒内返回。
2. 等 5 秒看 `git -C repo status -sb` 不领先、`ingest.log` 里 `push rc=0`。
3. 容器里用 GitHub API 查 `commits` 出现 `health sync ...`。
4. 删掉测试 payload 再 commit 一次（仓里不留假数据），写 `README.md` 说明链路、日志 `/root/<name>-ingest/ingest.log`、各 App 自动化说明。
5. 凭据（含 token 的 URL）登记 `<本机凭据文件>.md`；不写进 git 里的 README，不写进公开页。

### 7 手机侧接入

- 能生成深链就生成（Apple 健康见 `references/health-auto-export.md` 的 `scripts/hae-deeplink.py`）；微信里 custom scheme 不一定可点，提示「复制整行到 Safari 地址栏打开」，并给手动步骤兜底。
- 交付口径：服务器这头已经验过，只差手机端一步。

## 坑

- **push 绝不能放在请求处理里同步跑**：宿主机到 GitHub 慢/卡，curl 30 秒收不到响应；更糟的是同步 push 挂住时还占着 LOCK，后续请求全堵死（只能 restart 服务）。先 commit、先回 200、后台线程 push。
- **历史全量 ≠ 自动化增量**：手机自动化只给增量（since last sync 或前一天+今天）；多年历史要用户手动导 `export.xml`。方案里一开始就说清，别等用户问「为什么只有今天的」。
- **token 不进 git、不进 README**：README 只写路径与日志位置。
- **测试 payload 要清掉再交付**，否则以后分析被脏数据污染。

## 参考

- `templates/ingest-server.py` — stdlib 接收端模板（改落盘子目录即可）
- `references/health-auto-export.md` — Health Auto Export 配置、深链参数、周期/类型限制
- `scripts/hae-deeplink.py` — 生成 HAE 自动化深链
- 手动导出的 `export.xml` / `导出.zip` 的流式解析与年度速览见技能 `apple-health-export-review`
