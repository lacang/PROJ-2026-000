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

## 查「向量索引做到哪一步了」：按层核实，不凭旧报告

用户问部署进度时，按「模型 / 索引 / 隔离 / 同步 / 未做」五层各给一个实测值：

1. **配置**：`config.json` 的 `semantic_embedding_model`、`dimensions`、`batch_size`、`default_search_type`（期望 `hybrid`）。
2. **落盘模型**：`du -sh <本机凭据文件>-memory/fastembed_cache`（本地 ONNX 权重，确认没走外呼）。
3. **库内实数**：`entity` / `search_vector_chunks` / `note_content` / `search_index` 行数，以及 `select embedding_model, count(*) from search_vector_chunks group by 1`；**行数每次都在变**（watcher 增量同步），报当次查到的数，不要抄结果文件里的快照。
4. **活进程**：`ps aux | grep 'bm mcp'` 至少一个；没有 watcher 行数就不会涨。
5. **端到端**：跑一条语义查询确认返回正常且没命中已摘除的凭据文件。
6. **未做**：单独列（如历史对话向量有没有接进默认检索入口、reranker 仍是英文 tiny 模型），别混进成绩里。

历史结果文件 `/opt/data/cache/scratch/p0p1_result.json` 与 `p0p1_run.log` 只用来对照，不能当现状。

### bm CLI 的 HOME 坑：不设 HOME 会去读 stale 配置

`bm` 的 CLI 按 `$HOME/.basic-memory/config.json` 找配置；本机 shell 里 `HOME=/opt/data/home`（旧残留目录，config 里是 `bge-small-en-v1.5`），于是 `bm grep --semantic` 会先卡几十秒再报 `Could not load model BAAI/bge-small-en-v1.5 from any source`。**调用 bm CLI 一律显式 `HOME=/opt/data`**（与 MCP 服务同一套配置）；`bm status` 不带参数只显示 `main` 项目（0 文件），别拿它判断 vault 索引状态。

```bash
HOME=/opt/data /opt/data/apps/bm-venv/bin/bm grep "关键词" --semantic   # 实测可用，首次含模型加载约十余秒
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

## 给 state.db 建向量的实测基准（口径：按「有正文的对话」算，不按 messages 总行数）

`messages` 总行数会骗人。先按 role 拆一遍再排期：

```python
c.execute("select role,count(*),avg(length(content)) from messages group by 1").fetchall()
# 实测结构（18.2 万行）：assistant 8.6 万（多数字段为空、只剩 tool_calls）、
# tool 8.5 万（平均 1847 字，全是命令输出/JSON）、user 1.1 万（平均 3465 字）、session_meta 几百
c.execute("select count(*) from messages where role in ('user','assistant') and content is not null and length(trim(content))>0")
# → 4.6 万条，才是真正要向量化的对话
```

- **tool 消息不进向量库**：平均近两千字的命令回显进语义索引只会稀释排序，还把量翻四倍。
- **吞吐必须用真实长度测**：同一模型同一机器，十几个字的短句 600+ 条/秒，平均 417 字的真实消息只有 **约 10 条/秒**（threads=4、batch=64）。拿短句基准排期会乐观几十倍。4.6 万条实测 ETA 约 75 分钟、增量磁盘 <100MB（不是按 17.9 万条推的 2.4 小时/1GB）。
- 耗时与磁盘估算都用当次实测速率反推，并在回话里写「量级」；先跑 64 条真实样本再报数。
- 时间列是 `timestamp`（REAL，Unix 秒），**没有 `created_at`**；按 `id` 递增做水位最稳。

## 历史对话向量化的落地形态（已跑通的骨架）

- 独立库 `<本机凭据文件>-memory/conv_vectors.db`（WAL），**不写进 memory.db**，所以正在跑的 `bm mcp` / watcher 不受影响；重建随时可丢。
- 表：`conv_vec(msg_id INTEGER PRIMARY KEY, session_id, role, ts REAL, text, dim, vec BLOB)`，`vec` 是 512 维 float32 的 `np.asarray(v).tobytes()`，加 `session_id` 索引。
- 脚本 `/opt/data/scripts/p2_conv_vectorize.py`：只读连接开 `state.db`，`where id>? order by id limit 64` 取批，`insert or replace`，每批 commit；断点续跑靠 `select coalesce(max(msg_id),0)`，日志 `p2_run.log`、状态 `p2_state.json`（含 rate/eta_min）。
- 每条截 1000 字；`TextEmbedding('BAAI/bge-small-zh-v1.5', cache_dir='<本机凭据文件>-memory/fastembed_cache', threads=4)`，模型 0.3s 加载、零外呼。
- 查询 `/opt/data/scripts/conv_search.py "词" [topk]`：把全表向量 `np.frombuffer` 拼成矩阵做一次余弦点积；4.6 万×512 只占 ~92MB 内存，秒级出结果，不需要向量索引库。
- **重 CPU 批处理要主动让路**：4 核机、4 线程吃 266% CPU、load 冲到 6。起手就 `renice -n 15 -p <pid>` 加 `ionice -c 3`，聊天与检索才不被拖慢（实测降优先级后仍约 10 条/秒）。
- 起后台用 `terminal(background=True)`，别在命令里写 `nohup ... &`（会被 shell 包装器拦下重发）；这个通道也不支持 notify，进程存活要靠 `pgrep` + 日志行 + 库行数三处回读确认。
- 写完一个批次就验一次搜索（前 1000 条也能出结果），别等全量跑完才第一次调查询脚本。

## 历史对话（state.db）语义检索现状

- `/opt/data/state.db` 约 1.9GB，`messages` 18.2 万行，已有 `messages_fts` + `messages_fts_trigram`，无向量表；能进向量的对话是 4.6 万条（user+assistant 且正文非空）。
- 向量是**独立派生数据**：别改 `messages` 结构、别动已有 FTS；只用只读连接读。
- 已完成的是「能查到」：`conv_vec` 表 + `conv_search.py` 手查；**还没接进默认检索入口**，`bm` 的 hybrid 检索目前只覆盖 vault，不查对话向量。对外说进度时分清这两件事。
- 用户口中的「英文 tiny 模型」指 reranker（`reranker_model: jinaai/jina-reranker-v1-tiny-en`，当前 `reranker_enabled=false` 未启用），跟 P2 对话向量化无关；中文重排没调过属于另一件事，别把它算进 P2 的账。

## 重复索引：可忽略的整棵子树

工作区里挂着 git worktree 快照（如某个项目的旧日期副本）时，同一个文件名会有两份不同内容，检索结果参数打架。先用 `git worktree list` / `cat <dir>/.git`（是 `gitdir:` 就是 worktree）确定权威版（主工作区），把副本目录进 `.bmignore`，**不删原始项目文件**。确认后 SQL 里按 `file_path like '<dir>/%'` 数行数看是否清零。

## 同步链路排查清单

问「谁在同步」时三处都要看，只看一处会误判：

1. `cron/jobs.json`：bm 索引/同步任务是否 `enabled`，`last_status` 是否 failed；disabled 就不是它在干。
2. watch 进程：容器内常无 `ss`，扫 `/proc/*/cmdline` 找 `bm` 进程（同时排除自己 shell）。
3. 状态文件：`watch-status.json` 里的 pid 可能早就不存在，`.last_index_ts` 要对当前时间；日志 grep `reconcile` / `purge_stale_search_index_rows` 看最后一次实际动作的时间。

结论必须说清「独一负责的机制、频率、怎么监控它已死」，并删掉失效状态文件。别把「没 watch 进程但文件 mtime 在动」当成机制在跑。
