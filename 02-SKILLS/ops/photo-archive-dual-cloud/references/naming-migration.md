# 实况视频命名迁移（去 _HEVC：两云 + 台账 + 本地三处同步）

背景：老配置（`live_photo_mov_filename_policy=suffix`）给 HEIC 原件配的实况视频落 `<stem>_<id7>_HEVC.MOV`；改 `original` 后新下载是 `<stem>_<id7>.MOV`。历史文件用原地改名统一，不重下重传。改名命令本身见 `quark-bdpan-cli.md`「原地改名」，本文件是整条迁移的顺序与复核口径。

## 前置

- 停续跑流水线（`pkill -f "[p]v_resume.sh"`，防迁移中并发写台账），SQLite 在线备份（`sqlite3 backup API`，`data/photovault.db.bak-<用途>-<日期>`）。
- 目标集：`role='live_mov' AND rel_path LIKE '%_HEVC.MOV'` 且两云 `state LIKE 'verified%'`——只动双云已验证的行，未验证的等流水线消化。
- 新名规则：远端/rel_path 用 `<stem>_<id7>.MOV`（去 `_HEVC`、保 7 位 id）；台账 `files.filename` 写苹果原名（剥 `_HEVC` 后再剥 `_id7` 后缀：仅当 `stem[-8]=='_'` 时 `stem[:-8]`）。

## 1 dry-run 出计划（只读）

- 按目录列两云清单：新名已存在 = 冲突、旧名不在 = 缺失，均跳过并记清单。
- **列目录可能假空**：`bdpan ls` 偶发返回空列表（限流/瞬时错误），空结果重试 2–3 次（间隔几秒）再判 missing，否则计划里凭空多出假缺失。
- 计划落 JSON（每行含 file_id、旧/新远端名、orig 推导），dry-run 不写任何东西。

## 2 两云改名

- 顺序：先夸克（一个 batch 提交全部 items，看 `result_status`/`fail_count`/`unknown_count`），复核后再逐条百度（每条间隔几秒防限流）。
- `bdpan rename` **rc=0 不等于成功**：解析 stdout JSON 的 `error` 字段（`file does not exist` / `TLS handshake timeout` 都见过藏在 rc=0 里），并按目录重列确认新名在、旧名不在。
- 失败行隔几秒重试 2–3 次；仍失败的记清单，人工补。

## 3 台账同步（逐文件、逐云）

- 逐文件「该云新名存在」复核通过才更新该云 `cloud_copies.remote_path`；**一家失败时另一家往往已改成功**（如夸克 batch 全 SUCCESS、百度单条失败），复核后补写该云，不要因单云失败整行跳过、留下 stale `remote_path`。
- `files.rel_path` 换新名、`filename` 写苹果原名。收尾 SQL 复核：`files` 与 `cloud_copies` 里 `%_HEVC.MOV` 计数都 = 0（保留 `unknown-*` 无主行的除外）。

## 4 本地 staging 同步改名（最易漏）

- staging 里的同名文件（稀疏占位 `st_blocks==0` 或真实文件）从旧名 `mv` 到新 rel_path；漏这步占位树缺文件，icloudpd 会把已归档资产当未下载重下。
- 迁移后 staging 残留的 `_HEVC` 文件分两类：台账行 `rel_path IS NULL`（重置待重下的资产）留给流水线消化后再清；完全无主的对不上台账的先报用户，不删。

## 5 `unknown-*` 孤儿行并回

- 来历：老匹配按文件名猜错时 `guess_asset_id` 造的 `unknown-<名>:<role>` 行，拿着真实的 rel_path/sha256/双云副本，而真资产行还停在 `discovered`。
- 定位：从 file_id 剥出原名取 id7+主干（**文件名可能已被统一命名剥掉 id7 后缀，要从 file_id 取原名**），在 files 里按 `id7` 列 + role 同类（live_mov↔.mov；其余行扩展名归一 jpeg/jpe→jpg 后相等）+ 主干相等找唯一真行；候选 ≠1 或目标行已有 rel_path 的跳过，防覆盖。
- 并回（每行一个事务）：真行 UPDATE 搬 rel_path/size_bytes/sha256/local_state/时间戳 → 删真行的 pending 云副本 → unknown 行的 cloud_copies 换 file_id 插入 → 删 unknown 行与其副本 → 记 `merge_unknown` event。
- iCloud 资产表里已无对应资产（候选=0）的行保留原样，数量报给用户，等 iCloud 侧重新出现或用户拍板。
- 收尾复核：`PRAGMA quick_check` ok、重复 rel_path=0、全部有 rel_path 的行按 basename 反查命中自身（用改造后的 match 函数跑一遍）。
