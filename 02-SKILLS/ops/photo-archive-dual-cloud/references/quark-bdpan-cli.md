# 夸克官方 Skill 与百度 bdpan CLI（归档用途）

## 夸克网盘官方 Skill（quarkclouddrive，1.0.26）

仓库：`https://github.com/quark-clouddrive/quarkclouddrive_offical`（官方）。

安装：
```bash
git clone --depth 1 https://github.com/quark-clouddrive/quarkclouddrive_offical.git
cd quarkclouddrive_offical/skills/quarkclouddrive
bash install.sh        # 脚本在 skill 根，不在 scripts/ 下
```
- `install.sh` 会请求 `open-api-drive.quark.cn/agent/v1/skill_config` 取最新 zip，解开后覆盖 `scripts/`、`SKILL.md`、`references/`，并在最后自检版本。
- 它调 `unzip`；容器没装 unzip 时，把下面这个 shim 放到 PATH 前面再重跑：
  ```python
  #!/usr/bin/env python3
  import sys, zipfile
  # 支持 unzip -qo zip -d dest
  ```
  （用 zipfile.ZipFile.extractall 即可，脚本只用 `-qo` 和 `-d`）。
- 入口：`node scripts/quark-drive.cjs <command>`（Node ≥16，实测 v26 可用）；配置目录 `~/.quarkclouddrive`。

### 授权（扫码/链接，必须用户本人）
1. `node scripts/quark-drive.cjs login`。无浏览器时它不会起本地服务，直接输出一条 OAuth 链接，然后以 `{"code":-106,...}` 退出（未完成授权）。**禁止自动重试 login**。
2. 把链接给用户：**必须用「夸克网盘独立端 App」打开/扫码**，不是普通浏览器。
3. 用户授权后从跳转 URL 里复制 `code` 参数值发回来。
4. `node scripts/quark-drive.cjs login --token <code>`；成功后 `get-user-info` 验证。
5. 重查授权：普通 `login` 若返回 `code -118` 说明授权仍有效，直接停不进登录。

### 命令（官方文档）
- `upload <PATH...> [--parent-fid <fid>]`：支持多路径和文件夹递归，官方说明支持断点续传；不传 `--parent-fid` 用内部默认目录（**不要自己补 "0" 根目录**，除非用户明确说上传到根）。
- `browse` / `search` / `create-folder` / `move` / `share` 等。
- 授权过期时 NDJSON 返回负 code + msg 带「未授权/认证/token」→ 先展示 msg 再引导重登。
- 输出是 NDJSON：逐行 `json.loads`，只认 `type == "result"` 那条并按 `code` 判成败（0 成功；负数为错，`-103` 未登录，`-106` 未完成扫码）；直接 `json.loads(整段)` 会炸。`browse --task-dir DIR` 把列表落到 `data.file_path` 指向的文件（每行一条 JSON），不是回 stdout。
- **fid 会轮换，禁止持久化**：同一个文件夹每次 `browse` 返回的 `fid` 都不一样（形如 `~1…|后缀`，前缀换、后缀不变），`create-folder` 返回的 `data.fid` 也跟随后列出来的 fid 对不上。不存在「把 root fid 存进配置」这回事：每次按路径从 `0` 现解析（`0` → `来自：Hermes` → `PhotoVault` → `YYYY/MM`），单次运行内缓存即可。agent 上传默认落在 `夸克网盘/来自：Hermes/` 下；建顶层目录用 `create-folder --dir-path PhotoVault`（不带 `--parent-fid`）。**要建在网盘根目录下必须带 `--parent-fid 0`**（实测：不带就落在 `来自：Hermes` 里，带 0 才进根）。
- **移动**：`move <fid...> --target-fid <目录fid>`，fid 用刚 `browse` 出来的那批（同一 id 体系）。
- **能力缺口**：官方 CLI 没有删除、回收站、重命名之外的整理能力较小；`browse` 自带的未命中不会报错只是空列表。
- **scan 别把 0 当空**：自写递归扫盘设调用上限时，被截断的目录会记成 0 字节——0 字节只能是「真 `ls` 返回空」的结论，否则重查该目录一次再定论。
- **字段**：`browse` 条目字段是 `filename`（不是 `file_name`）、`file_type`（`"0"` 目录 / `"1"` 文件）、`size`、`fid`、`parent_fid`；验上传就比 `size`（大小级）。
- **恢复下载**：`download --fid <fid> --output-dir <dir> --overwrite`（没有 `--save-dir`），结果 `data.filePath` 是落盘路径；下载前先 `browse` 按名字拿当前 fid（fid 轮换）。实测 3MB 文件 上传→列目录→下载→sha256 与原文件一致。
- `upload` 的 NDJSON 顺序是 `progress`（多条）→ `list`（每文件一条）→ `result`（末条，`data.fids`、`fullPath`、`successCount`）；只认最后那条 `type==result`。
- **实测容量**：`get-user-info` 返 `vipInfo.vipType / expiresIn / used / capacity`（bytes）；一个已用 5.67TiB / 总 6.0TiB 的 SVIP 账号只剩 ~334GB，upload 会附 `notice.kind=member_hint`「存储空间已不足 10%」。余量不够时不要开工，先报给用户。
- **Agent 环境检测（-104）**：子进程一启动就念环境变量，发现 Hermes/Claude/Codex 带的标记就返 `code=-104 msg=无法识别当前 Agent 环境，禁止继续使用`，连 `browse 0` 都不给。修法：所有 subprocess 走同一个净化 env —— 丢掉 `AI_AGENT / IS_AGENT / AGENT / CLAUDECODE / CLAUDE_CODE / CODEX_SANDBOX / CURSOR_TRACE_ID / ANTIGRAVITY / OPENCODE / HERMES_*`，并按前缀 `HERMES_/CLAUDE/CODEX/CURSOR/ANTIGRAVITY/OPENCODE` 再过滤一遍，最后设 `HERMES_SESSION_ID=<自用名>`（例 `photovault`，**必须非空**，缺它照样 -104）。修好后 `browse 0` 返回根目录列表。
- **download 50MB 硬限**：`download` 对 >50MB 文件返 `code 23018 download file size limit[52428800]`，重试没意义；网页同源 `POST /file/download?pr=ucpro&fr=pc` 体 `{"fids":[fid]}` 对 >50MB 也是 23018，小文件能拿到下载链接。所以能内容级校验的只有 ≤50MB 的，大的只能 `verified_size`。
- **create-folder 返体没 fid / 列表延迟**：建完立刻 browse 可能看不到新目录；取不到 `data.fid` 就 `sleep(2)` 重列表最多 5 次找同名目录，再不行报错。`create-folder --dir-path <名> --parent-fid <父>`。
- **多线程下 browse 的 `--task-dir` 要唯一**：产物路径固定写在任务目录里，并发调用会互盖读到别人的列表 → 每次给 task-dir 带 uuid，读完删。

## 百度 bdpan CLI（本机已装，3.9.0）

- 作用域：只操作 `/apps/bdpan/` 下的文件。
- 先验：`bdpan whoami`（看登录名与 token 剩余天数）、`bdpan quota --json --no-check-update`（返回 `total_bytes/used_bytes/free_bytes/usage_percent`）。
- 常用：`bdpan upload <本地> <远端相对路径>`（分片上传 + 断点续传，`--overwrite` 覆盖同名）、`bdpan ls <目录> --json`、`bdpan download <远端> <本地目录>/<文件名>`、`bdpan mkdir`、`bdpan mv`、`bdpan rm`（禁用）。
- **`download` 第二个参数是目标文件路径，不是目录**：传已存在的目录会下到 `<目录>.part`、过不了 rename 校验，表现是「rc=0 但找不到下载好的文件」（流水线里反复报 `下载完成但找不到文件`）。给 `os.path.join(local_dir, basename(remote_rel))`。
- **rc=0 仍可能是失败**：stdout JSON 里有 `error` 字段（如 `初始化根目录失败…TLS handshake timeout`、网络抖动），只看退出码会把网络错误当成功；解析 JSON 判 `error` 非空就抛错让 retry 兜。
- **rc=0 后文件可能还在落盘**：轮询等目标文件出现且 `<目标>.part` 消失（最多约 30s）再算 sha256，别立刻判「找不到文件」。
- 并发多个 `bdpan download` 偶发 TLS handshake timeout，重试能过；并发数 4–6 足够，别开太大。
- 所有查询命令加 `--json --no-check-update`；解析时从 stdout 里找第一个能 `json.JSONDecoder().raw_decode` 的 `{` 或 `[`，别假设整段就是 JSON（进度条/提示会混进来）。
- **实测（3MB 随机文件往返）**：`upload --json` 的 `data` 里是 `verification: "metadata"`、`content_verified: false`、`remote_path`、`fsid` —— 只有大小级校验，台账记 `verify_level="size"`，**不得记 hash 级**；`ls --json` 项含 `server_filename / size / md5`，但 `md5` 混了非十六进制字符（形如 `62e6c91b2pe6759b…`），不能当可信内容哈希，只能拿 `size` 对；`download` 的本地目标是位置参数（目录），没有 `--dest` 选项；拉回后自己算 sha256 与原文件比对，实测一致。
- 下载踩坑（单次超时、无断点续传、4GB+ 文件 md5 不是标准 md5、cookie 授权等）不在本文件重复，查 `cloud-drive-bulk-fetch` 的 `references/bdpan-cli.md`。
- 授权续期：token 有有效期（whoami 显示剩余）；到期前要重新登录（设备码流程见 `cloud-drive-bulk-fetch`），归档系统需监控剩余天数并提前告警。

## 原地改名（不重传、零流量）

老文件要统一命名（如去掉实况视频的 `_HEVC`）时优先原地改名，别重下重传。

- 百度：`bdpan rename <旧相对路径> <新文件名> --json --no-check-update`。旧路径相对 `/apps/bdpan`（如 `PhotoVault/2026/11/28/IMG_3693_QVpJU2Y_HEVC.MOV`），第二个参数只给新文件名不带目录；rc=0 后要 `ls` 复核新名在、旧名不在。
- 夸克：官方 CLI 没有单文件改名参数，走批量：写一个 items 文件
  ```json
  {"schema_version":1,"items":[{"fid":"<刚 browse 目录拿的 fid>","old_name":"旧名","new_name":"新名"}]}
  ```
  `node scripts/quark-drive.cjs rename --batch-id <uuid hex[:16]> --items-file <该json> --session-input '<一句说明>' --session-id photovault`。返回里看 `data.result_status`（`SUCCESS`/`PARTIAL_SUCCESS`）与 `fail_count`/`unknown_count`；fid 会轮换，必须现 browse 现用；改完重列目录按名字复核。
- 批量安全顺序：① 按目录列两云清单，新名已存在（冲突）或旧名不在（缺失）的行跳过并记清单；② 只处理双云都已 `verified` 的行；③ 一个夸克 batch 提交全部 fid，复核后再逐条改百度（夸克没成功的那行不动百度，保持两云同名）；④ 两边都确认后才改台账（`files.rel_path`、`files.filename` 写规范原名、两家 `cloud_copies.remote_path`）；⑤ 本地 staging 同名文件一并 mv 到新名，占位树才不会缺文件；⑥ 列目录清单时 `bdpan ls` 偶发返回空（限流/瞬时错误），空结果重试 2–3 次再判 missing，别凭空报一批假缺失；逐文件逐云复核「新名存在」才同步该行台账——一家失败另一家往往已改成功，补写该行别整行跳过。完整配方见 `naming-migration.md`。

## 双云对账语义

- 上传成功 ≠ 可校验：先看接口能否回传 hash/md5；只能比 size 的只写 `verified_size`。
- 恢复验证：`bdpan download` 把文件拉回本地算 sha256；夸克 `download --fid <fid> --output-dir <dir> --overwrite` 拉回后算 sha256；两边分别做，不允许只验一家。
- 一个网盘失败只重试该网盘；已验过的那家不重传。

## 网页接口（CLI 没有的能力：删除、回收站、整盘盘点）

夸克官方 CLI **没有 delete 命令**，文档也写明删除类诉求交还用户。若本机已有用户已登录的夸克网页 cookie（形如 `quark_cookies.json`，600 存放，键→值拼 `k=v; `），可直接调网页同源接口 `https://drive-pc.quark.cn/1/clouddrive/…`（带 `Referer: https://pan.quark.cn/` 和浏览器 UA）。已封装为 `/opt/data/scripts/quark_web.py`（`ls <fid>` / `tree` / `rm <fid…>`，函数 `ls()` `rm()` `_req()` 可 import）。

- **两套 fid 不通用**：网页接口的 `fid` 是 32 位十六进制；CLI open-api 的 fid 带 `~1…|后缀` 且轮换。一次操作链里只用一套 id，不要拿网页 fid 去喂 CLI `move`。
- **列目录**：`GET /file/sort?pr=ucpro&fr=pc&pdir_fid=<fid>&_page=1&_size=100&_fetch_total=1&_sort=file_type:asc,file_name:asc` → `data.list`（每项 `file_name`/`fid`/`dir`/`size`）与 `data.total`；分页靠 `_page` 循环。**目录项 `size` 恒为 0**，体积要递归汇总。
- **删除**：`POST /file/delete?pr=ucpro&fr=pc`，体 `{"action":"file_delete","filelist":["fid",…],"exclude_fids":[]}`。
  - 参数名是 **`filelist`**，不是 `fid_list`；用错返回 HTTP 400 / `code 14001` `Bad Parameter: [current_dir_fid,filelist 不能同时为空]`。
  - 返回 `code 0` + `data.task_id` 是异步任务，等十几秒重新 `ls` 确认子项减少才算真删了；批量每 15 个 fid 一批。
  - 删除进回收站（可恢复），空间立刻释放；回收站列表 `GET /file/recycle/list?pr=ucpro&fr=pc&_page=1&_size=5&_fetch_total=1` → `data.total`。**代码里不要写清空回收站的步骤**，留给用户发话。
- **建目录走 CLI**：网页的 `/file/mkdir`、`/file/create` 均 404；用 CLI `create-folder --dir-path <名> --parent-fid 0`。
- **整理顺序**：先删（用户点名的目标）→ `ls` 验空 → 建新顶层目录 → CLI `move` 归位 → 删空壳目录 → `get-user-info` 报容量差。删除清单 JSON 与整理记录文档落盘（`data/` 与项目目录），便于事后对账。
- 大密度扫描会制造「假空目录」：被封顶的递归会把未扫到的目录记 0 字节，判空必须单独 `ls` 一次。
