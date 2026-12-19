# 服务器与双 agent 栈资产清单（现查口径）

回答接入资料表 / 交接 / 新终端项目调研时用。先跑命令，再按本表填；任何一项与表里不同，以命令输出为准并回写本文件。

## 一次跑完的采集

```bash
# 宿主机（容器内执行）
ssh -i <SSH私钥路径> -o BatchMode=yes root@<服务器IP> \
  "hostname; grep PRETTY_NAME /etc/os-release; grep -m1 'model name' /proc/cpuinfo; nproc; free -h | sed -n 2,3p; df -h / | tail -1; hostname -I; \
   tailscale ip -4; tailscale status --self=true | head -2; systemctl is-active docker tailscaled; \
   docker ps --format '{{.Names}}|{{.Image}}|{{.Status}}'; ss -tlnp | awk 'NR>1{print \$4}' | sort -u; \
   id ag; ls /www/server/panel 2>/dev/null; which bt 1panel; grep -rn proxy_pass /etc/nginx/conf.d/*.conf | head -30"
```

容器内看自身：`ps aux | grep hermes`、`cat /opt/data/config.yaml`（grep 掉 key）、`<本机凭据文件>` 只看键名、`ls /opt/data/*.db`、`ss -tlnp` 或 `/proc/net/tcp`。

## 服务器（腾讯云宿主机 Ubuntu-Fbfd）

- 数量：1 台云服务器；其上 Docker 容器 6 个（hermes-gateway、dyhub、worldmonitor 全家）
- 系统：Ubuntu 24.04.5 LTS；CPU：4 核 AMD EPYC 7K62；内存 16G + Swap 2G；盘 200G（可用约 81G）
- 公网 <服务器IP>；内网 10.2.0.16；Tailscale 100.85.55.62（节点名 vm-0-16-ubuntu），掌机 100.92.67.38 同 tailnet
- SSH：22（公网/Tailscale 均通）、2223；Tailscale SSH 监听 2222；root 用 `<SSH私钥路径>` 密钥直登；ag 在 sudo 组、免密 sudo
- Docker：已装且 active；宝塔 / 1Panel：都没有，纯 nginx 手写反代 `/etc/nginx/conf.d/`
- 宿主机与容器是 bind mount：宿主 `/opt/hermes-agent/{data,config,logs,memory,sessions,skills}` ↔ 容器 `/opt/{data,hermes/*}`；`/opt/data` 属主 999:987

## Hermes

- 仓库：NousResearch/hermes-agent（官方）；本机镜像 `hermes-agent:hre12-core-pinned`
- 安装：宿主机 `/opt/hermes-agent/docker-compose.yml`，容器名 hermes-gateway，命令 `gateway run`，restart unless-stopped；程序在容器 `/opt/hermes`
- 配置：`/opt/data/config.yaml`；密钥 `<本机凭据文件>` 与宿主 `/opt/hermes-agent/dashboard.env`（HERMES_DASHBOARD_*）
- 渠道：weixin、wecom、telegram、api_server（四路在线）
- Web：dashboard 127.0.0.1:9119，nginx `/hermes/`（basic auth，口令 `<本机凭据文件>`）
- API：容器内 127.0.0.1:8642（Bearer `API_SERVER_KEY`），`api_relay.py` 转 8643 给 nginx
- 数据库：SQLite，`/opt/data/state.db`、`projects.db`、`kanban.db`、`live_billing.db`、`response_store.db`、`runs_idempotency.db`、`shared-state.db`

## DSH（DeepSeek Harness）

- 仓库：deepseek-ai/deepseek-harness（apps/cli），npm 包 `@deepseek-ai/dsh`，本机 0.2.2-rc.5
- 安装：`<本机凭据文件>`；业务工作目录 `<本机凭据文件>/plugins/dsh-feiyu`；数据 `<本机凭据文件>-ai`
- 启动：`/opt/data/scripts/dsh_bridge.sh`（`dsh headless`）、`<本机凭据文件>/feiyu-start.sh`（node tools/feiyu.mjs）、看门狗 `dsh_web_guard.sh`（`dsh web --port 3080`）
- 配置：`DSH_HOME=<本机凭据文件>`；`<本机凭据文件>/feiyu.config.json`；key 从 `.ark_ds4vf_key` 等注入
- 对话：微信 `/dsh`、`/d` 指令；DSH Web `http://<服务器IP>/dsh/?token=…`（token 在 `<本机凭据文件>`）；命令行 headless
- API：DSH Web 3080 有 HTTP 接口（无 token 返回 401）
- 任务管理：无独立系统，靠会话 + `08_System/工程交接/` 任务卡；工作台 `/ds/` 只是展示页

## 火山引擎

- 在用：火山方舟模型（`.ark_key` 免费额度、`.ark_ds4vf_key` 200 元节省计划，跑 deepseek-v4-1-flash 系）
- 有 key 未见调用：豆包语音（`.doubao_speech_key`、`.doubao_voice_key`）；ASR/TTS/实时语音/声音复刻是否开通，只能看控制台，写待核实
