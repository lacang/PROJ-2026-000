# DSH Go「赫尔墨斯」历史会话读不到：三层排查

链路：手机 App → SSH 隧道（dshgo）→ 宿主机 127.0.0.1:3101 回环代理 → 容器内 dsh-go host（`agents/host.json` 的 pid/token）→ ACP 后端 `acp:custom-hermes`（`/opt/hermes/bin/hermes acp`）→ `acp_adapter/catalog.py` 读 `state.db`。

## 1. 先量接口，别猜
读 `/opt/data/home/.dsh-go/agents/host.json` 的 token，带鉴权头 GET `http://127.0.0.1:3101/dsh-go/v1/agent-backends/sessions?backend=acp:custom-hermes`，记耗时和返回。
- 返回 `ACP session discovery timed out` = host 侧 10s 超时（`QUERY_TIMEOUT_MS`）。
- 瞬间返回 `{"v":1,"sessions":[]}` = backend 尚未探测（刚重启常见）。先 GET `/dsh-go/v1/agent-backends?only=%5B%22acp:custom-hermes%22%5D`，看到 `status: ready` 再查。
- 返回 12 条但耗时 12–30s = 没超时但 App 客户端（约 10s）先放弃，继续做第 3 步。

## 2. host 侧超时
`/opt/data/home/.dsh-go/host/versions/<hash>/lib/vendor/agent-backends/agent-backends.mjs`：`var QUERY_TIMEOUT_MS = 1e4;` → `6e4`。`node --check` 验语法，`kill -TERM <host 子进程 pid>`，父进程 `host/run.mjs` 约 1s 自动拉起（别杀 run.mjs）。
- `host.json` 在重启后有几秒不存在，等 3 秒再读。
- `build` 字段是版本目录内容哈希，改过文件就变，不是版本装错。

## 3. 让响应真正变快（两层都要改）
### Hermes 侧：`session/list` 慢
实测 `hermes acp` initialize 7.5s（插件发现 64 个约 5s，没法省）；`session/list` 冷 4–28s，热点是 `acp_adapter/catalog.py` 的 `read_local_owners` → `bindings.list_lineages()` 扫 `state_meta` 里 1.7 万条 `gateway.local_policy.v1:*` 收据（每条几十 KB，json.loads 1.7 万次）。
改法：新增 `_owners_for_sessions(home, session_ids)`，对每个 sid 调 `persistence.bindings.lineage_owner(sid)` 单键查；`catalog_sessions` 里 `rows = read_catalog_rows(home)`，为空直接 `return []`，`owners = _owners_for_sessions(home, list(rows))`，`sid = owners.get(str(sid), sid)`。
结果：冷 1.2s、热 0.01s。

写文件：`/opt/hermes` 属 root:root，容器内 hermes 用户写不进 → 拷到宿主机再 `docker cp`：
```bash
scp -i <SSH私钥路径> catalog.py root@<服务器IP>:/tmp/catalog_new.py
ssh -i <SSH私钥路径> root@<服务器IP> \
  'docker exec hermes-gateway cp -n /opt/hermes/acp_adapter/catalog.py /opt/hermes/acp_adapter/catalog.py.bak-20270101; \
   docker cp /tmp/catalog_new.py hermes-gateway:/opt/hermes/acp_adapter/catalog.py; \
   docker exec hermes-gateway md5sum /opt/hermes/acp_adapter/catalog.py'
```
`docker cp` 目标要写全文件路径（写目录路径可能落到别处）；用 md5 对一下。

### host 侧：缓存 + 本地过滤
`createAcpCatalog`：加 `acpCatalogCache {at, rows, refreshing}`，`fetchAll` 固定用 `{allProjects:true}` 拉全量并写缓存，`list(scope)` 命中缓存时按 `cwd` 本地过滤（去掉末尾 `/` 再比），TTL 12e4 ms，过期时返回旧数据并后台刷新（stale-while-revalidate）；再加启动预热（10s 后开始，失败每 15s 重试最多 6 次，`getContext()` 未就绪时失败是正常的）。
`lib/agents/routes.js` 的 `SESSIONS_PATH` 处理加 `cached: true`，让 HTTP 也走 hub 缓存。
实测：冷 8–9s，热 0.01s；host 重启后第一个带新 cwd 的查询可能仍要 ~8s（hub 首次同步），之后即时。

## 4. 验证
- 冷调一次记时间，热调两次（无 cwd / 带 cwd=/opt/data）应 <0.1s 且条数对得上（12 / 4 / 8）。
- 看 `host/last-run.log` 无新报错，`agent-host.log` 里 `Plugin discovery complete: 64 found` 正常出现。
- 改完让用户点「重试」或重进历史列表。

## 5. 会失效的地方
- host 升级换版本目录 → 两处 mjs/js 补丁丢失（`.bak-20270101` 在各自目录可对照）。
- Hermes 更新 → `catalog.py` 被覆盖（`.bak-20270101` 在 `/opt/hermes/acp_adapter/`）。
- 判据：grep `6e4`、`acpCatalogCache`、`_owners_for_sessions` 还在不在。
