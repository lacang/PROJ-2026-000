# 工作区记忆索引（Basic Memory / bm）运维与排障

工作区（以及 vault 项目）的全文 + 向量索引由 Basic Memory（`bm`，MCP 服务）承担。它出问题时的现象通常是「检索无命中却很慢」「配了模型但换错了」「不知道谁在同步」。这份参考只放查得到、验得过的事实与做法。

## 组件事实（动之前先核对）

- 库：`<本机凭据文件>-memory/memory.db`（`app_database_path` 与 `database_path` 都是它）。关键表：`entity` / `note_content` / `search_vector_chunks` / `search_vector_embeddings` / `search_index` / `project`。
  - **表名是 `search_vector_chunks`，不是 `chunks`**；`chunks` 会报 `no such table: chunks`。
  - 查 embeddings 用普通表统计，别设想 `vec0` 虚拟表（会报 `no such module: vec0`）。
- 配置：`<本机凭据文件>-memory/config.json`；`/opt/data/home/.basic-memory/` 可能是旧 HOME 残留的 stale 库（entity 数、mtime 都比活跃库旧）——先比对再决定，别把它当现役。
- Embedding：fastembed 本地 ONNX，`BAAI/bge-small-zh-v1.5` 512 维；无外呼、零费用。
- MCP 服务：`/opt/data/apps/bm-venv/bin/bm mcp`，由 Hermes `config.yaml` 的 `mcp_servers` 起（stdio 单进程）。
- 索引状态字段：`project.last_indexed_at`、`entity` 行数、`search_vector_chunks` 行数。

```python
import sqlite3
c = sqlite3.connect('file:<本机凭据文件>-memory/memory.db?mode=ro', uri=True)
print(c.execute("select embedding_model, count(*) from search_vector_chunks group by 1").fetchall())
print(c.execute("select external_id, last_indexed_at from project").fetchall())
```

## 模型配置不一致

**判据是库里的实际值，不是 config 里写的那行。** 上面那条 SQL 的 `embedding_model`（形如 `BAAI/bge-small-zh-v1.5:512`）才是索引用的模型；`config.json` 的 `semantic_embedding_model` 必须跟它同款。写成了 `bge-small-en-v1.5` 或另一种语言模型时，重启/增量/重建会换模型，向量空间不一致 → 召回漂移或整库重算。改完回读 config，并确认 cache 目录只有一个 zh 模型在用。

## 端到端延迟怎么测（别动生产进程）

生产 `bm mcp` 是 Hermes 起的 stdio 进程，**别为了测延迟去重启它**。另起一个只读 HTTP 实例：

```bash
HOME=/opt/data /opt/data/apps/bm-venv/bin/bm mcp --transport streamable-http --port 8767 > /tmp/bm_http.log 2>&1 &
```

客户端用 `mcp.client.streamable_http.streamable_http_client`（新版返回 2 元组，不是 `streamablehttp_client`）；直接用系统 python 跑 mcp SDK 时要补 `PYTHONPATH=$(python3 -c "import mcp,os;print(os.path.dirname(os.path.dirname(mcp.__file__)))")`。

探针必须覆盖四种：hybrid 正常查询、hybrid **无命中**查询（拿生僻词组合，如两个不存在的四字词）、`semantic`、`text`。**无命中那一档最容易藏固定开销**——正常查询 700–1000ms 而无命中 14 秒，才是问题。

## 无命中固定 14–15 秒：根因与修法

链路（源码可查）：

1. `mcp/tools/ranked_search.py` 空结果分支 → `project_index_required()`（`mcp/index_readiness.py`）。
2. 它调 `ProjectClient.get_status()` → `GET /api/v2/{project_id}/status`。
3. `/status` 端点会 **observe 整个项目目录**（约 2 万文件遍历），每次 ≈14.5s。

先排除 FTS：直接把 `repository/sqlite_search_query.py` 里 `prepare_search_term` 的 strict / relaxed 表达式扔给 sqlite 跑，0 行、0.0 秒，说明慢的不是检索本身。

修法（要备份，且补丁在 site-packages，bm 升级会覆盖）：

- `cp index_readiness.py index_readiness.py.orig`（备份留出 site-packages 之外）。
- 加 `_locally_indexed(external_id)`：只读 sqlite 查 `project.last_indexed_at`，非空即视为已索引直接返回（可加 300s TTL 缓存），不再打 `/status`；未索引才回退原分支。
- 验证：重启测试实例（**不是**生产进程）后复测无命中 hybrid，14.5s → 0.8s 量级；确认重启 Hermes 网关后生产 stdio 才加载到新代码。

**不要用缩短超时来掩盖**：超时改短只是把「慢但能给答案」变成报错，根因还在。

## 凭据分块清理

用户要求把含真实凭据的文档从向量/全文索引里摘出去时，三个面都扫，别只看 chunk：

- `search_vector_chunks.chunk_text`（join `entity` 拿 `file_path`）
- `note_content.markdown_content`（没切到块的文档也要扫）
- 工作区里的 `.env` / `*.env`（它们会自动出现在文件树里）

正则抓 `sk-`、`ghp_`、`github_pat_`、`AKIA`、`PRIVATE KEY`、`ark-`、`密码|口令|password|token` 后跟值。**逐条看上下文区分真值与占位符**（`YOUR_`、`example`、`[REDACTED]`、`***`、`见 .env` 不算）。

处置顺序：

1. `cp -a memory.db backups/memory.db.<tag>-backup`，同时备份 `config.json` 与 `.bmignore`。
2. 真值文件写进 `<本机凭据文件>-memory/.bmignore`——**`.gitignore` 不挡索引**。路径按相对 vault 根的写法，忽略整棵子树（如重复快照）时省掉一条条列文件。
3. 触发同步/reconcile 或显式 purge，然后 **SQL 回读 `entity` 与 `search_vector_chunks` 行数确认已掉**；只凭命令退出码不算。
4. 原文件不删：受控读取（按路径读这个文件）继续可用；凭据不进检索结果就已经达到隔离目的。
5. 不可逆删除（purge 掉行）前先跟用户确认一句——他自己定了「不可逆数据删除须单独获得授权」。

### `.bmignore` 只管以后：存量行不会自己消失

把文件写进 `.bmignore` 后重跑 `bm project index <project> --force`，输出里常是 `0 entities embedded / 0 skipped / 0 errors` 加一句 `Skipping planned index deletes … still present in storage`——**只要文件还在盘上，计划删除就不执行**，`entity` / `search_vector_chunks` 的行一条不少。所以「加完 ignore 又索引了一遍」不能当已清。

验收与处置：

- 先用 SQL 数行数：`select count(*) from entity where file_path like '<路径>%'` 与 join `search_vector_chunks`；真值为 0 才算掉了。
- 要真掉，先用 `bm prune -p <项目> --dry-run` 看清单、再去掉 `--dry-run` 加 `-y` 执行（它按 .bmignore/.gitignore 删 entity、relations、search 行和向量，文件不动）；执行前 `cp -a memory.db backups/memory.db.<tag>-backup`。`bm prune` 不可用/要逐条控时再手写 SQL：按 `file_path` 找 `entity.id`，删 `search_vector_chunks`（连带 embeddings）与 `search_index` 行，再删 `entity` 与 `note_content`，单事务。删完一律 SQL 数行数验收。
- 重启目标别搞错：网关是 s6 服务 `/run/hermes-service/gateway-default`（`s6-svc -t /run/hermes-service/gateway-default`）；`/run/service/main-hermes` 重启的是别的东西（重启后进程树里 gateway PID 不变、bm mcp 启动时间不变就是没生效）。要延迟重启就后台 `sleep 20; s6-svc -t …`，先回话再让它重启。
- 验收命令里别用不存在的列：`search_index` 用 `content_snippet`/`content_stems`，`entity` 没有 `content` 列（正文在 `note_content.markdown_content` 与 `search_vector_chunks.chunk_text`）。
- `search_index` 是 FTS 表，**没有 `content` 列**（列名形如 `content_stems` / `script_ngrams`）——先 `pragma table_info(search_index)` 再写 LIKE，否则 `no such column: content`。查凭据残留扫 `note_content.markdown_content` 与 `search_vector_chunks.chunk_text`。
- 改了 site-packages 里 bm 的代码（如 index_readiness 补丁）后，生产 `bm mcp` 是 Hermes 起的 stdio 子进程，**得重启 Hermes 网关**才会加载新代码；测试实例重启不算数。

## 给 state.db 建向量的实测基准

动手前先把规模与耗时量出来，别凭感觉排期：

- 先用同一个 fastembed 模型对 50–100 条真实消息跑一次，报「文本数/秒」与平均字符数；缓存目录在 `<本机凭据文件>-memory/fastembed_cache`（别去下载新模型，省时间）。
- 实测量级参考：bge-small-zh-v1.5 512 维、CPU、`batch_size=8` 约 20 条/秒（平均 500 字），`batch_size=32` 反而只有 15 条/秒（大 batch 线性化后 CPU cache 壓不住）；据此 18 万条、1.9GB 的 `messages` 全量要 ~2.4 小时、产物 ~1GB。报告里写清是「量级」而非承诺，实际跑再收真实速率。
- 模型下载与投入不要趁热做：先拿小样把吞吐与磁盘写准，再定分块（按消息整条或 1000–1500 字切）与检查点。

## 重复索引：可忽略的整棵子树

工作区里挂着 git worktree 快照（如某个项目的旧日期副本）时，同一个文件名会有两份不同内容，检索结果参数打架。先用 `git worktree list` / `cat <dir>/.git`（是 `gitdir:` 就是 worktree）确定权威版（主工作区），把副本目录进 `.bmignore`，**不删原始项目文件**。确认后 SQL 里按 `file_path like '<dir>/%'` 数行数看是否清零。

## 同步链路排查清单

问「谁在同步」时三处都要看，只看一处会误判：

1. `cron/jobs.json`：bm 索引/同步任务是否 `enabled`，`last_status` 是否 failed；disabled 就不是它在干。
2. watch 进程：容器内常无 `ss`，扫 `/proc/*/cmdline` 找 `bm` 进程（同时排除自己 shell）。
3. 状态文件：`watch-status.json` 里的 pid 可能早就不存在，`.last_index_ts` 要对当前时间；日志 grep `reconcile` / `purge_stale_search_index_rows` 看最后一次实际动作的时间。

结论必须说清「独一负责的机制、频率、怎么监控它已死」，并删掉失效状态文件。别把「没 watch 进程但文件 mtime 在动」当成机制在跑。

## 历史对话（state.db）语义检索现状

- `/opt/data/state.db`：1.9GB，`sessions` 1.7 万 / `messages` 17.9 万，已有 `messages_fts` + `messages_fts_trigram`，无任何向量表。
- 向量一定是**独立派生数据**：别改 `messages` 结构、别动已有 FTS；只用只读连接读，重建可丢弃。
- 分块保留 `timestamp / session_id / message_id / role / 来源`；过滤工具输出、重复内容、凭据。
- 先小样本测吞吐（条/秒）与磁盘（估算 ≈ 块数 × 512 维 × 4 字节 + 索引开销）再决定全量；全量要分批 + 按 rowid 水位断点续传 + 低优先级。
- 以上是约束与做法口径，具体实现属于项目任务，不要在没有产出表之前对外宣称已支持。
