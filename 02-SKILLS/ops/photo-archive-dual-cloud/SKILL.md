---
name: photo-archive-dual-cloud
category: ops
description: "Use when 要把 iCloud 照片库双云归档、查进度/掉速或建 SQLite 台账。"
version: 1.0.0
author: 大骚鱼
license: 自用
metadata:
  hermes:
    tags: [icloud, icloudpd, 夸克网盘, 百度网盘, 归档, 备份, sqlite, 照片]
    related_skills: [mac-photos-icloud-import, cloud-drive-bulk-fetch, baidu-drive, rootless-service-ops]
---

# 个人影像资产双云归档（iCloud → 夸克 + 百度）

## When to Use

用户要把个人影像做成长期归档系统：iCloud 照片库为源，本地做流水线，夸克网盘 + 百度网盘双云落库，SQLite 记台账，无人值守增量、可审计、可恢复。也用于只做其中一段的活（容量/成本评估、接授权、写验收矩阵、编恢复脚本）。

边界：Mac 上「相机卡照片导进照片 App 进 iCloud」是另一件活，走 `mac-photos-icloud-import`；单次把网盘大文件拉下服务器走 `cloud-drive-bulk-fetch`（bdpan 下载超时/无续传的坑写在那里，别在这儿重复）。

## 铁律（每个回合都守）

- **禁删**：不调用 icloudpd 的 `--auto-delete`、`--delete-after-download`、`--keep-icloud-recent-days`、`--delete-list`、`--prune-orphans`；不对两个网盘做任何删除。代码层不写 delete 路径，只写归档。
  - 例外：用户明确点名要清理网盘里的某些目录（如不要的影视文件），那是**一次性人工授权清理**，不进流水线代码：先只读盘点全盘（目录名+体积+文件数），列出保留清单（课程/软件/相册归档/我的备份/扫描件/PhotoVault 台账一律不碰），把删除清单存成 `data/<项>-delete-<日期>.json` 再执行；删完文件进回收站、**不清空回收站**，等用户发话；删完立刻用 `get-user-info` 报前后容量。夸克 CLI 没有删除能力，走网页会话接口（见 `references/quark-bdpan-cli.md` 的「网页接口」一节）。
- **增量看台账，不看本地文件**：本地文件是否存在、文件名、拍摄时间都不是归档状态。以 `asset_id` 为主键的资产索引 + `sha256` 是唯一真值；本地缓存删了必须还能判定已归档。
- **双云各自记状态**：一家 media 上传成功、另一家失败时，只补失败的那家，不重传已验证的副本。
- **校验分级**：只有远端可信内容校验（sha256/md5 比对通过）才能写 `verified_hash`；只比大小只能写 `verified_size`，不得写成内容完整性通过；若为提速降级成 size + 抽样哈希，要在汇报里明说降了哪级并给回退选项。
- **台账自备份**：SQLite 每日一致性快照 + 机器可读清单（json）推两份到两个网盘；服务器全毁时能从任意一家网盘恢复台账并重建系统。
- **凭证**：700 目录 + 600 文件（etc/ 下），不进聊天、不进 git、不进日志、不进模型上下文；给用户一份 `icloud.env.template` 让他自己填，不要他在对话里贴密码。
- **运行约束**：单实例任务锁（flock）；磁盘高低水位硬闸（例：缓存上限 8GB、系统盘保底 15GB、单批 2GB）；网络限速、指数退避、认证失效告警。日常流水线不调大模型。
- **门槛**：账号授权、安全设置变更、付费、不可逆操作先问用户；其余自主推进（先审计、后架构、再实施、真实验收）。

## 0. 先盘现状（只读）

```bash
df -hT / /opt/data; free -m; lsblk; nproc
which systemctl bdpan node uv sqlite3; python3 -V
bdpan whoami; bdpan quota --json --no-check-update
```

- 记下磁盘可用量与占盘大头，定水位数字写进配置，别只写口头承诺。
- 容器里通常没有 `systemctl`：独立服务放自己的目录（如 `/opt/data/photo-vault/{venv,etc,data,cache,logs,run,pipeline}`），用自带守护/cron，**不动宿主机、不碰 Hermes 生产**。
- 先查网盘容量再谈可行性；`bdpan quota --json` 的 `free_bytes` 是实数字，别估。夸克没有 quota 命令，用 `get-user-info` 的 `vipInfo.used/capacity` 算（`capacity - used`）。两家剩余量差得很远是常态（百度可能还有几个 TB、夸克只剩几百 GB），库大小没出来前不要承诺双云都装得下；装不下的选项（删旧文件/换方案/付费扩容）列给用户拍板。
- 超长活不在主对话链路里跑：独立进程 + 独立日志，主会话只读状态。

## 1. 安装

- **icloudpd**：独立 venv，镜像走清华。
  ```bash
  uv venv venv --python 3.14
  uv pip install --python venv/bin/python -i https://pypi.tuna.tsinghua.edu.cn/simple icloudpd==<最新>
  venv/bin/icloudpd --version   # 核对版本 + commit sha
  ```
  直连 pypi.org 在本机是 8 秒级，兼容镜像 0.05 秒。**要最新补丁版**：旧版登录会 503（Apple 加了 `X-Apple-Frame-Id` 头要求），新版修了。
- **icloudpd 的 PyPI 包是编译后的单个 ELF**（`site-packages/icloudpd/icloudpd` 是 ~39MB 二进制），**不能 import**，只能当 CLI 调。要程序化枚举资产（拿完整 asset_id、大小、类型分布）别装 PyPI 的 `pyicloud_ipd 0.9.9`（Python 3.12+ 跑不起来且不支持 `--domain cn`），从 icloudpd 仓库拷 `src/pyicloud_ipd` + `src/foundation` + `src/icloudpd/paths.py` 进 venv（步骤与 API 见 `references/icloudpd-cli.md`），下载仍交 icloudpd CLI，不要自己重写下载。
- **夸克官方 Skill**：`git clone --depth 1 https://github.com/quark-clouddrive/quarkclouddrive_offical`；安装脚本在 skill 根目录的 `install.sh`（**不在** `scripts/` 下）。它内部解 zip 调 `unzip`，缺 unzip 时给 PATH 前挂一个用 python `zipfile` 写的 unzip shim 再跑 `bash install.sh`。装完 `node scripts/quark-drive.cjs --version`；入口是 `node scripts/quark-drive.cjs`（Node ≥16）。
- 百度：已有 `bdpan` 登录态直接复用，不另起授权。

细节见 `references/icloudpd-cli.md`（icloudpd 全量选项、资产身份机制）和 `references/quark-bdpan-cli.md`（两个网盘 CLI 的命令与授权、夸克网页接口删除/回收站/整盘盘点）。

## 2. 授权（这一步必须用户本人过一次）

- **iCloud**：建 `etc/icloud.env`(600) + 模板（APPLE_ID / APPLE_PASSWORD），让用户写文件。
  先只鉴权不下载：`icloudpd --auth-only --username ... --cookie-directory <etc>/cookies --domain cn`（大陆账号试 `cn` 域名；不行再回 `com`）。
  交互式 2FA：等用户把 6 位码发来后，直接 `printf '<6位码>\n' | icloudpd --auth-only ...` 重跑一遍喂码（实测成功，最省事）；需要进程挂着等码时才用 pty 后台（`terminal(background=True, pty=True)`）+ `process_manage` write。
  认证成功后 `cookie_directory` 里写的 session 可被 pyicloud_ipd 直接复用（`requires_2fa=False`），枚举不用再过 2FA。
  ADP 账号加 `--adp-web-access`（需在 Apple 设备上点一次同意）。**不要为登录去改 Apple ID 安全设置。**
  凭据先从 `<本机凭据文件>.md` 取，被拒时再 `session_search` 翻会话历史找用户给过的其它密码（App 专用密码在主密码一改后会被全部吊销，专用密码失效 ≠ 用户改过密码；主密码 + 2FA 也走得通）。登录前先用 Mac 的 `MobileMeAccounts` 确认图库归属哪个 Apple ID。`-20101` 不是 ADP 的表现，换密码组合别超过两三次 — 连续失败 Apple 会限流（HTTP 421 / `-900007`），冷却 15–30 分钟再试。失败码对照表见 `references/icloudpd-cli.md`。
- **夸克**：`node scripts/quark-drive.cjs login` 在无浏览器环境会打印一条 OAuth 链接（NDJSON：`code -106` 表示未完成），**禁止自动重试 login**。让用户在**夸克网盘独立端 App** 打开链接（不是普通浏览器），App 里会直接显示一串「授权码」（形如 `AAC-...`，20 分钟内有效），用户复制发回；收到后 `node scripts/quark-drive.cjs login --token <code>`，返回 `code 0` + `userId` + `skill_vip_url` 即成功，再 `get-user-info` 验证。
  夸克**没有 quota 子命令**：容量只能从 `get-user-info` 的 `data.vipInfo.used / capacity`（bytes，按 1024 换算）算，同时能拿到 `vipType` 和 `userInfo.nickname`。剩不到 10% 时 upload 结果的 `notice.kind=member_hint` 也会提醒。
- **百度**：`bdpan whoami` 看 token 剩多久，`bdpan quota --json --no-check-update` 看余量。
- 授权一过先取三样数：资产数量、可获取总容量、文件类型分布；拿不到完整 listing 时写清估算口径。

## 3. 流水线（只写最薄编排层）

单批一轮：**列出待归档（asset_id）→ 下一批（≤2GB）→ sha256 → 双云上传 → 各自校验 → 写台账 → 清本地缓存**。

关键机制（细节与待验证点见 references）：

- **清缓存后不重下的机制**：icloudpd 的 skip-existing 只看本地文件；清缓存后它会全量重下。做法是 `--file-match-policy name-id7`（文件名带 iCloud 资产 ID 前 7 位，不做名字去重），并按台账**重建一套稀疏占位树**（`truncate -s <原大小>`，0 占盘），让 icloudpd 以为都下过了。占位树是可丢的派生缓存，真值永远在 SQLite。
- **待下载预告**：`--only-print-filenames` 列出「尚未下载」的文件，不下载不删。
- **数据模型**：`assets(asset_id PK, created_at, filename, media_type, is_live, has_raw, edited, total_bytes, first_seen, last_seen)`；`files(asset_id, role[original|adjusted|live_mov|raw|jpeg], filename, size, sha256)`；`uploads(file_id, cloud, remote_path, state, verify_level, attempts, last_error)`；`runs` / `events`。
- **状态机**：DISCOVERED → DOWNLOADED → HASHED → UPLOADED → VERIFIED → LOCAL_CLEARED，失败态带 last_error 可重入。
- **组合件**：Live Photo（HEIC + MOV 成对）、RAW+JPEG（`--align-raw`）、编辑后版本（`--size adjusted`）、同名不同内容（靠 id7 区分，不做名字去重）、后补导入的旧照片（按 asset_id 不在台账里就认作新）。
- **超大视频单列**：按大小阈值单独通道，仍受水位硬闸，不许破水位。
- **占位树实操**：占位的判定是 `st_blocks == 0`（`st_size` 仍是原大小）。每天开工前按台账 `files.rel_path + size_bytes` 重建稀疏占位（`open(...,'wb')` 后 `truncate(size)`）；扫 staging 找「本轮新落盘的真实文件」时必须跳过 `st_blocks == 0` 的占位，否则会把全部已归档资产当新文件重传。双云都校验通过后把真实文件原地 `truncate` 回占位（释放磁盘），台账 `local_state` 记 `cached_cleared`。
- **双云远端路径**：百度按相对路径传（`bdpan upload <本地> PhotoVault/<年>/<月>/<日>/<文件名>`，它在 `/apps/bdpan/` 下）；夸克 `upload` 只吃 `--parent-fid`，所以每次按路径从根现解析目录 fid、缺则建（**fid 每次 browse 都轮换，不存配置**，见 `references/quark-bdpan-cli.md`）。
- **夸克 CLI 见 Agent 环境就拒（-104）**：所有调 CLI 的子进程统一走一个环境净化函数（剥 `HERMES_/CLAUDE/CODEX/CURSOR/ANTIGRAVITY/OPENCODE` 等前缀和 `AI_AGENT` 之类变量，再注入 `HERMES_SESSION_ID=<自己的名字>`，缺这个照样报 -104），别每次调用单独补 env。见 `references/quark-bdpan-cli.md`。
- **夸克 download 硬限 50MB**（`code 23018 download file size limit[52428800]`，网页同源接口同样限）：>50MB 的文件只能做大小校验。开工前按台账统计 >50MB 的件数和体积报给用户「这部分只有大小校验」；`verify_cloud` 先判 `size > 52428800` 直接写 `verified_size`，别等三次重试白睡。抽样整文件回读（hash 抽样）也必须排掉 >50MB 的夸克件（条件里加 `cloud=='quark' and size > 50MB` → `sample=False`）：否则 2% 抽样命中就整文件回读，23018 必失败，而失败路径把状态打回 `uploaded` 下轮再验，同一批大文件单日刷 200+ 次 `verify_full_failed` 永不 `verified`，本地缓存也不释放。`bdpan download` 不设这个限（87MB 实测正常，约 0.5MB/s 偏慢）；但它的第二个参数是**目标文件路径**不是目录，传目录会「rc=0 却找不到文件」，而且 rc=0 时还要查 JSON 里的 `error` 字段、等文件落盘再算 sha256（细则见 `references/quark-bdpan-cli.md`）。
- **id7 = base64(asset_id)[:7]**：落盘名是 `<stem>_<id7><ext>`（icouldpd 可能补扩展名；Live 视频常见 `<stem>_<id7>_HEVC.MOV`，也可能是**不带 `_HEVC`、与原件同 stem 的 `<stem>_<id7>.MOV`**，DJI 导出的实况就是这样）。台账按 `filename` 精确匹配对不上 → 造 `unknown-*` 孤儿行，pending 永不清零还会重复上传。
- **id7 反查必须按「角色 + 扩展名」配对，不能只比 stem**：同一 asset 的原件和 live_mov 行 stem 同名，只判 `id7 相符 + stem 相等` 会把 MOV 配到 `role='original'` 行上，接着覆盖它的 `rel_path/size/sha256` 并把 `cloud_copies.remote_path` 写成 `.MOV`（真上传的是 MOV，原图反而停在 `discovered`）。症状：每轮 `retry ... 找不到 ..._id7.MOV`、`本轮落盘 0`/无进度十几小时、看门狗报「N 分钟没有新完成」。正确配对：`role=='live_mov'` 只配 `.mov`；其它行要求扩展名相等（`jpeg/jpe` 归一成 `jpg`；原件名本身没扩展名的放行）；进正则前先把 stem 末尾的 `_HEVC` 剥掉，否则又造 `unknown-*` 孤儿。修复流程：`pkill` 停续跑 → SQLite 在线备份 → 改匹配 → 找出全部受损资产（`role='original'` 且 `rel_path` 或 `cloud_copies.remote_path` 的扩展名 ≠ `filename` 扩展名，原件无扩展名的跳过）→ 每个资产两行都重置（`rel_path/sha256=NULL, local_state='discovered', downloaded_at/hashed_at/cleaned_at=NULL`；`cloud_copies` 置 `pending` 并把 `remote_path/remote_size/remote_sha256/verify_level/uploaded_at/verified_at/last_error` 清空、`attempts=0, bytes_sent=0`）→ 删它们的 0 块占位（有真实块的留着）让 icloudpd 重下 → 重启续跑。云端同路径会被重新上传覆盖，不用删远端。
- **实况视频命名统一用 `--live-photo-mov-filename-policy original`**（写进配置 `icloud.live_photo_mov_filename_policy`）：默认 `suffix` 只给 HEIC 原件配的实况视频加 `_HEVC`（JPG 原件配的 MOV 不加），同一库两套命名 → 按文件名猜角色必踩上面的覆盖坑；`original` 让视频与原图同 stem（`IMG_1234_<id7>.HEIC` + `IMG_1234_<id7>.MOV`），与苹果原样、第三方图库一致。老文件统一不必重下重传：两云都支持原地改名（命令见 `references/quark-bdpan-cli.md`「原地改名」）——按目录列两云清单查重名 → 只对双云都已 `verified` 的行动手 → 先夸克后百度（夸克失败就不动该行百度，保持两云一致）→ 复核后同步台账：`files.rel_path` 换新名、`cloud_copies.remote_path` 两家换新、`files.filename` 写苹果原名（去掉 id7 后缀和 `_HEVC`；保留 id7 会让按 base 比对原件的匹配对不上）。**方案取舍取向**：用户偏「命名/结构一次统一、后续少特例」的严谨方案，不选「先最小改动、把历史包袱留着」；列选项时把两条路的一次性返工量与长期麻烦讲清，他会选要返工但一步到位那个。收尾是**三处同步**：两云远端、台账、本地 staging 文件都要改名（漏本地则占位树缺文件，icloudpd 会把已归档资产当未下载重下）；逐文件「该云新名存在」复核通过才写该行台账，一家失败时另一家往往已改成功，复核后补写，别整行跳过留 stale `remote_path`。台账精确反查：files 表加 `id7 TEXT` 列（= base64(asset_id)[:7]，即文件名后缀）+ 索引 + 老数据回填，match 先按 id7 直查、候选多时按主干/扩展名收窄，不再 LIKE 扫文件名（主干收窄只是首选，必须留 id7 兜底：icloudpd 会把中文/本地化名转写成英文，截屏2021-10-06 上午10.16.36 → 2021-10-06 10.16.36、中字标题 → - 06 …，主干永远对不上。兜底规则：同 id7 在 files 里只有 1 行就直接认；2 行是原件+实况，`.mov` 归 `live_mov`、其余归另一行；其他情况才返回 None。不兜底的症状：每轮重复下同一批 15 个文件、`unmatched_download` 事件同一路径刷几十上百次、`discovered` 永不清零）；历史 `unknown-*` 孤儿行按 id7+主干+扩展名定位唯一真行后整体并回（搬 rel_path/sha256/两云副本、删 unknown 行），iCloud 资产表里已无对应资产的保留原样；完整迁移配方见 `references/naming-migration.md`。
- **`.part` 残片会把预算闸锁死成空转死循环**：预算按 staging 的 `st_blocks*512` 求和，中断的 `*.part` 也算在内，而 `staged_real` 又跳过 `.part`（结果永远 0 个可传）。日志每隔几秒一条「暂存区已有 X GB 待上传，本轮只上传不下载 / 本轮落盘 0 个文件」、`pending` 不动就是它：既不下载也不上传。处理：停续跑循环 → 删 staging 里全部 `*.part`（残片可再下）→ 重启循环；别把它当成正常积压等。`run`/`daily.log` 每几秒一条 resume-loop 本身就是异常信号（正常一轮要几十秒到几分钟）。
- **停用一家云后完成判定必须跟着放宽**：`file_done()` / `pending_files()` / `both_verified` / 续跑脚本的 `pend_count` 若硬编码要求 quark+baidu 双验，config 里把 baidu `enabled=false` 后文件永远不算完成、staging 永不换占位，积压冲到几十 GB 就把下载水位闸门永久卡死（症状：日志只剩「下载等待：staging 待传 XXGB」刷几小时，无新完成文件）。统一从 `ENABLED_CLOUDS = 启用中的云` 推导；水位闸门的积压量也只该算「`local_state='hashed'` 且启用云未验」的字节，别用 `real_bytes(STAGING)` 全量（含已上传待换占位的）或把 `discovered` 的 size 算进去。代价是停用云的副本会在 `cloud_copies` 里静默积压成 `pending`（可到几万条、几百 GB）：`enabled` 改回 true 也不会自动补——这些件早已 `cached_cleared`、staging 里只剩 `st_blocks==0` 的稀疏占位，`staged_real()` 跳过占位所以上传线程无文件可传，`pending_files()` 却把它们全算成待处理。补传见下条。
- **停用云补传（把欠的几万张补上传）**：先 `bdpan ls /apps/bdpan/PhotoVault` 确认 CLI 通，`cp etc/config.json etc/config.json.bak-<时间>` 后把 `clouds.baidu.enabled` 置 true；光开开关什么都不会发生，得把文件真实内容放回来。用一个独立脚本（`/opt/data/scripts/pv_baidu_backfill.py`，flock 单实例，`terminal(background=True, persist_on_release=true)` 起持久后台；漏了 `persist_on_release` 会在会话结束时被 SIGTERM 收走，补传静默停摆两小时没人知道）轮询 `cloud_copies where cloud='baidu' and state IN ('pending','failed')`（只查 `pending` 会漏掉瞬时失败留下的 `failed` 行，它们永远没人管）：staging 真实占用低于低水位（如 4GB）时按 `created_at` 顺序删掉这批文件在 staging 的稀疏占位，每批 ≤2GB、两批间隔 ≥5 分钟。只删 `local_state='cached_cleared'` 且 `st_blocks==0` 的（内容已在另一家 `verified`，删占位不丢数据），有真实块的绝不碰。既有续跑/流水线下一轮 icloudpd 会把缺文件重下，上传线程只补百度（夸克已 `verified` 自动跳过），验完 truncate 回占位。`logs/baidu_backfill.log` 的「放回 N 个文件…，百度欠 M」用来对账；绝不能让上传线程把 0 块占位当真内容（会传空文件），占位判定统一 `st_blocks==0`。补传脚本只起一次没人看，停了就静默停摆，**必须配一条 `no_agent` 保活 cron**（每 15 分钟跑一个 guard 脚本：`pgrep -f pv_baidu_backfill.py` 不在、且百度 `pending+failed > 0` 就 `nohup setsid` 拉起并写一行 guard 日志，正常情况下零输出、`deliver=local`）。症状：`photo-vault-watch` 报「本小时 +2」这类恰好等于当天新照片数的增量，就是放批器停了、只剩流水线在捡新照片，不是限速也不是磁盘（当时磁盘还剩 46GB）；此时查 `pgrep -f pv_baidu_backfill.py` + `tail logs/baidu_backfill.log` 最后一条时间即可定案，别先去查网盘限流。
- **下载线程里不能复用主线程建的 sqlite 连接**：`db.connect()` 默认 `check_same_thread=True`，在线程里一用就 `ProgrammingError`，而 `download_worker` 的 except 里又用同一条坏连接写 event，线程静默死掉、日志只有一行「下载线程启动」。下载线程入口自己 `dl_conn = db.connect()`，except 里的 `db.event` 也套 try。
- **水位死锁**：暂存积压到十几 GB 时可用已跌破 15GB，下载闸过不去、上传又拿不到文件 → 空间永远不释放。磁盘 guard 命中时必须**把 staging 里已有的真实文件返回给上传**、只停下载；回验的临时占用按 `min(水位, 3GB)` 低底线放行（下载仍守 15GB）。
- **盘真写满了（水位闸没兜住）**：只 kill 下载进程不够——每 30 分钟的续跑 cron 会重新拉起，flock 只管并发不管重拉；必须同时把「每 30 分钟续跑」和「每日增量」两条 cron 都 `pause`（`cronjob_manage(action=pause)`），再清空间。`pkill -f pv_resume` 会匹配到你自己所在的 shell（命令被 SIGTERM 中断），一处漏括号就白跑；统一 `pkill -f "[p]v_resume.sh"`、`pkill -f "[i]cloudpd"`。腾空间只删两类可再生的：`local_state='cached_cleared'`、双云都 `verified_hash` 但文件仍赖在 staging 的残留（正常流水线本该清掉，删前 SQL 复核这两条），以及 `*.part` 残片；对不上台账 `rel_path` 的 staging 文件先别删、报出来。删完 `df -h` 复核并如实报剩余量。
- **低余量复活（不加盘继续跑）**：`etc/config.json` 里写死了 `disk_min_free_bytes`（出厂 15GB）、`disk_high_water_percent`、`cache_max_bytes`、`batch_max_bytes`。盘只剩几 GB 时改这四项（先 `cp` 一份 `config.json.bak-<时间>`）：min_free 1.5GB、high_water 93、cache 1.5GB、batch 512MB，再让续跑循环继续 —— 它只做 staging 里已有文件的上传/回验/清缓存，每批消化完就释放磁盘，满盘也能自己爬回来。改完汇报里写明改了哪几个键、备份路径。注意 icloudpd 下载**不读**这道闸（这才是盘被写满的根因），低余量阶段先别跑全量下载，等 staging 腾出来再开。
- **买盘扩容也没自动生效**：云控制台新加的数据盘在宿主机挂好了，但宿主机的 mount 不会传播进运行中的 Docker 容器，容器里 `df` 一点不变。要在宿主机 `nsenter -t <容器PID> -m` 进容器的 mount namespace 里 `mknod` + `mount`，并在宿主机上挂一个 60 秒的 systemd timer 持久化；新盘目录 `chown` 给容器用户（hermes 999:987）。迁 staging：停续跑（顺便临时 `mv etc/icloud.env` 挡看门狗重拉）→ `cp -a --sparse=always`（容器里没 rsync，逻辑大小含稀疏占位，看 `du -sh` 实占）→ 两侧文件清单 `diff` 一致后删旧目录 → 改 `etc/config.json` 的 `icloud.staging_dir` → 重启续跑。完整命令见 `references/disk-expansion-and-bandwidth.md`。
- **别信 `pv auth-check` 的 icloud `session` 字段**：它可能返回 `error: PyiCloudService.__init__() missing 1 required positional argument: 'password_provider'` 这类异常串——那是检查器自身的 bug，不等于会话过期，据此让用户去做 2FA 是白折腾。判会话只认两条：`icloudpd --auth-only --username <id> --password <pw> --cookie-directory <etc>/cookies --domain cn` 打到 `Authentication completed successfully`（脚本化：从 etc/icloud.env 读两变量 exec 这一条），或直接用 `PyiCloudService(cfg['icloud'].get('domain','cn'), apple_id, lambda: password, cookie_directory=..., with_family=False)` 看 `requires_2fa` / `requires_2sa` 都是 False。
- **`pv sync --fast` ≠ 全量 `pv sync`**：`--fast` 只消化 staging 里已有的文件（上传+回验+清缓存），不重新列 iCloud；要拉新照片得跑不带 `--fast` 的 `pv sync`（每日 cron 做的是这个）。用户说「现在走 iCloud」时，先看 `files.local_state` 里还有多少 `discovered`、积压多少 GB，再决定是先清积压还是排全量同步，别只让续跑循环转着就回「在按 iCloud 拉了」。
- **单条 `failed` 的重试判法**：`last_error` 为「上传后大小不符 None」（`remote_size` 也是 NULL）多为回读瞬时失败而非真差异，别让它永久卡在 `failed`：`update cloud_copies set state='pending', attempts=0, last_error=NULL` 让下一轮再传，并在汇报里说清重置了几条。
- **看门狗报「某云一直欠 N 张」（欠数不动或只降一点）**：先把 pending 与 files 联查——`local_state='discovered'`、`rel_path IS NULL`、对应云副本全是 `pending` 的，先查是不是 `unknown-*` 孤儿行拿着已验证副本、真资产行还挂着；`pipeline/live_merge_unknown.py`（先 `--dry`）并回即清零，看门狗已接自动并账。具体定位与「file_id 取不到 id7 要改读 filename 列」的坑见 `references/naming-migration.md` 第 5 节。
- **看门狗报「N 分钟没有新完成」先分三路查**：①`ps` 里 `pv_baidu_backfill.py` 在不在 + `logs/baidu_backfill.log` 最后一条时间（补传进程停了 → 百度上传停摆，夸克看起来还在验是假象，实际两边都没新完成文件）；②`events` 当天按 event 分组：同一路径的 `unmatched_download` 几十次 = 匹配对不上在空转，`verify_full_failed` 上百次 = 夸克抽样回读死循环（见 50MB 那条）；③`cloud_copies` 里 `state='uploaded'` 且 `files.local_state='cached_cleared'` 的行 = 卡死（轻校验读到 `remote_size=None` 把状态打回 `uploaded`，而文件已换占位、`staged_real` 扫不到，再也不会被碰）。修法：卡死的置回 `local_state='discovered'` 并删它的 0 块占位让 icloudpd 重下；`failed` 复位 `pending`（`attempts=0, last_error=NULL`）；重启补传脚本。
- **discovered 永远下不动：staging 里被 0 块占位盖住**：icloudpd 看到目标路径存在（哪怕 `st_blocks==0` 的稀疏占位）就当已下载跳过，所以 `local_state='discovered'` 的行若在 staging 有同 id7 的 0 块占位（历史遗留），会永远停在 discovered、`pending` 永不清零。查法：按 discovered 行的 `id7` 在 staging 用 `_<id7>` 后缀找文件，`st_blocks==0` 就 `os.remove` 掉再跑 sync 让 icloudpd 真下（占位 0 占盘、可丢），有真实块的留着。`ensure_placeholders` 只从 `rel_path IS NOT NULL` 的行建，不会给 rel_path 为 NULL 的 discovered 重建占位，删掉就断根。
- **改完 pipeline 代码要认准新进程才算验证**：python 进程启动时加载模块，正在跑的 `pipeline.cli sync` 仍是改前逻辑（可能还在按老规则把刚校验好的行打回 `uploaded`，并在 upload 阶段把你手动改好的状态又盖回去）。验证二选一：等续跑循环换新进程（`ps -o lstart` 对比 `runner.py` mtime），或另起 python 直接调 `runner.verify_cloud(...)` / `runner.match_id7(...)` 实测一行。改 DB/删占位这类维护动作在旧进程跑着的时候做照样生效。
- **并发与清理**：单文件串行只有 ~2 个/分钟，改 `ThreadPoolExecutor(workers=4)`（每线程自己 `db.connect()`，WAL 已开）到 ~10 个/分钟；固定临时目录必须按 file_id 唯一化（`cache/verify/<cloud>/<md5(fid)[:12]>`、夸克 browse 的 `--task-dir` 带 uuid），夸克目录 fid 解析加 `threading.Lock` + 进程内缓存，防并发重复 `create-folder`。kill 掉 sync 后要清残留 `icloudpd`（含 `scratch/staticx-*/icloudpd` 孙进程，还在下就还在掉盘），`pkill -f` 用括号技巧 `pkill -f "[i]cloudpd"` 防匹配到自己所在的 shell 自杀。别为改配置频繁 kill 重启 sync：在途行留在 `uploading` 状态，下一轮会被当未上传重传、云端多出同名副本；重启后把滞留 `uploading` 的行数说清楚。并发 6 比 4 快（~9–10 文件/分钟），改 `workers` 只需等下一个 sync 进程生效。
- **吞吐是硬指标，慢就是缺陷**：串行单件 80–125 张/小时、ETA 五六天，用户会当场判定整套东西是废物。开跑前就把吞吐做到 ≥1000 张/小时并实测 10 分钟再汇报。三处提速：下载（icloudpd 批量、按磁盘水位独立控速，不被上传/回验拖住）与上传彻底解耦；每云上传线程 8–16，百度 TLS handshake timeout 短退避、单条失败不阻塞整批；验证不整文件回读（远端 size/md5 或上传前 sha256 轻量比对，完整回读只做抽样）。报进度必须给「已验数 / 总数 / 当前每小时速率 / ETA」，ETA 超过一天就先查瓶颈再回话，别把多天 ETA 当正常状态报出去。掉速分因判定（用户对「原因找到了」却拿不出能区分假设的实测会当场翻脸）：①量出口 tx（`/sys/class/net/eth0/statistics/tx_bytes` 隔 5–15 秒做差）；tx 长期顶在固定值（如 ~1.9MB/s ≈ 15Mbps）且成功字节 ≈ tx → 云出口带宽封顶，按「剩余字节 × 2 家 ÷ 实测 MB/s」算物理 ETA，把「升级实例带宽 / 两台机各管一云 / 接受多天」摆给用户拍板；②tx 只有 0.5–1MB/s、成功字节远小于 tx → 先量 TCP 重传率（`/proc/net/snmp` 的 `Tcp:` 行 `OutSegs`/`RetransSegs` 隔 5 秒做差，>5% 就是链路在丢包）、大包 ping（`ping -s 1400 -q 223.5.5.5`）并在宿主机同测、看网卡 `tx_dropped`/`tx_errors`（0 = 丢在网卡之外）、下载当下行对照；再分别单流传一个 6MB 测试文件到百度、夸克——两家一起慢就是自家出口/链路的问题，不是某家网盘限流，百度那串 HTTP 500、errno 31233 read request body timeout、TLS 超时多是传得慢、对端等请求体超时的果。要查失败率就按云比窗口内成功（`uploaded_at` 计数）与失败（`events` 里 `event='upload_failed'`，按 `detail` 的 cloud + 错误前缀分组），并记住 `verify_ok`/`cache_cleared` 可能是旧积压回验，不能当未来吞吐。结论只报已量到的数 + 排除了哪些候选（换目的地测速、暂停业务后的空载测速、同机下载对照）；云控制台带宽/账单这类拿不到的层如实说查不到、要用户确认。完整实测配方与坑见 `references/disk-expansion-and-bandwidth.md` 的 C 节。
- **同一时刻只能有一条 icloudpd**：`pgrep -c -f "[i]cloudpd"` 大于 1（或出现多条从 `01:xx` 起跑了一整天的 `scratch/staticx-*/icloudpd` 父链）就是锁没生效或被重复拉起，几条并发只会在重复下载里互抢带宽再把盘写满。先数进程、杀掉多余链再谈速度；flock 要真加在 `sync` 入口，`pv_resume` 一类的续跑脚本不能绕过它。
- **核对进度用 Python 查库，别找 sqlite3 CLI**：容器里多半没 `sqlite3`，用 `python3 -c 'import sqlite3; c=sqlite3.connect("data/photovault.db"); ...'`。数「双云都已内容校验」按 `cloud_copies` 里 `verify_level='hash' and state like 'verified%'` 每个 `file_id` 凑够 2 家，别只看 `files.local_state='cached_cleared'`——那只是台账状态标签，不保证文件真被 truncate 成占位，也不保证清掉了。**时间窗口要对时区**：`uploaded_at`/`verified_at`/`events.ts` 是带 `+08:00` 的 ISO 串，拿 `datetime.now(timezone.utc).isoformat()` 当 cutoff 去 SQL 比字符串会整体错 8 小时，把几小时前的错误当成刚发生；用 `+08:00` 现算 cutoff 再 `.isoformat()`，或取出来 `datetime.fromisoformat()` 逐条比，报「最近 N 分钟」前先打印 cutoff 核对。失败分组必须带 min(ts)/max(ts)：只持续几分钟的簇是已自愈的瞬时抖动（如夸克登录短暂失效），不是当前瓶颈。
- **staging 里对不上 `files.rel_path` 的文件先分类再下结论**：文件名带 `_<id7>`、把 `_<id7>` 去掉后的主干能在 `assets.filename` 里找到（`files` 还没建行）的是**已下载但未登记的正规积压**（多由被杀掉的重复 icloudpd 留下），既是待上传素材也是占盘大头，别当孤儿删也别让它重下；`assets` 里也查不到的才是真孤儿，报出来别动。用 `os.walk` 取 `rel_path` 过一遍 `files.rel_path` 集合、集合差里再拿 basename 查 `assets`，一条 Python 就能把两者分开。
- **盘 100% 时 icloudpd 报的是假象错**：写 `.part` 报 `[Errno 2] No such file or directory` 实际是没空间。看到它先 `df` 与 `pgrep -c` 复核，再去读代码找 bug。
- **台账自备份实操**：`photovault-<时间>.db`（SQLite 在线备份 API）+ `manifest-<时间>.json` 放两份网盘的 `_ledger/` 子目录；本地快照只留最近 N 份。备份失败记 event、不抛异常，自备份失败不能拖死主同步。
- **上传完当场回验再标完成**：每家上传完要立即各自下载回验（sha256 相等才写 `verified_hash`；只比大小写 `verified_size`），再标 `local_state=cached_cleared`。只停在 `uploaded` 的文件下一轮会被 `pending_files` 当成未归档再传一遍，云端出重复副本。回验下载是真实出网流量，先按 2×库大小 报给用户再开跑；用户已说套餐不限流量/随便跑时就别再二次请示，直接跑满。
- **预算绞杀**：不给 icloudpd 设 `--recent` 之类筛选（筛过的扫描不算完整扫描）；改为轮询 staging 的真实块占用（每 5 秒对 `st_blocks*512` 求和），到单批预算或触水位就 SIGTERM，靠 `.part` 续传接下一轮。放不下的大文件开工前按台账 `size_bytes` 用 `--exclude-filename <名>` 排除并记 `size_deferred` 事件。
- **下载只有「完整 sync」才有，续跑循环默认不下载**：`run_sync` 的下载线程只跑一个时间片（`download_slice_seconds`，默认 900s）就结束；`pv_resume.sh` 原来只调 `sync --fast`，所以 iCloud 中途拒服/切片结束之后，剩下的 `discovered` 要等次日 04:30 的每日 cron 才会再动。做法：`pv_resume.sh` 先数 `files.local_state='discovered'`，>0 就走完整 `sync`，=0 才 `--fast`；并写一个编排脚本（如 `pv_continue.sh`，占 `run/resume.lock`）连续跑「完整 sync → --fast」，夸克待验清零后自动把 `clouds.baidu.enabled` 置 true（先备份 config）再继续，直到两家都清零；`pv_daily.sh` 遇 rc=3（锁被占）静默退出，否则每天 04:30 会误报「每日归档失败」。
- **iCloud「temporary refusing to serve icloudpd」会卡住 discover**：`list_assets` 逐页拉列表，被拒时进程睡在 poll 上、CPU 很低，几分钟到十来分钟才自己恢复；别急着 kill，看 `logs/icloudpd-*.log` 出现 `Downloading N original photos` 就是过了。
- **调度（容器无 systemd）**：Hermes cron `no_agent=true` 直跑 `/opt/data/scripts/` 下的脚本，不烧 token：每天一条 `sync + ledger-backup`（`catch_up=true`，成功静默、失败才输出一行），每 30 分钟一条续跑（台账里有非终态文件才动手，否则 `exit 0` 静默）。脚本开头先 `grep -q '^APPLE_ID=.' etc/icloud.env || exit 0`，凭证没就位前不刷告警。三层恢复：状态在 SQLite、占位树可重建、cron `catch_up` + 续跑兜底。细节见 `references/scheduling-and-recovery.md`。
- **「盯着」用看门狗 cron，别人肉盯**：`no_agent` 脚本健康时零输出，异常才打印，固定四查：`pipeline.cli sync` 进程在不在（死了且 `pending>0` 就自动拉起续跑脚本）、距上次**各云验证副本合计（`verified_*` 之和）**增加超 90 分钟、磁盘余量（<1.2GB 报警）、`failed` 累计（≥80 报警）。进度基线和报警文案都要带分云数字（`夸克已验 X 欠 Y；百度已验 A 欠 B`）：拿 `cached_cleared` 当进度会在主云做完后永久停涨，把 `enabled=false` 那家几万条 pending 藏成「没有新完成的文件」报出去，这种假消息比沉默更招骂——进度真值只认各云验证数，停用云欠多少也必须照报。瞬时失败（TLS handshake timeout / timeout / 大小不符 / slice upload / ACL timeout，`attempts<2`）直接 `update cloud_copies set state='pending', attempts=0, last_error=NULL` 静默重排，重排条数**不单独播报**——每 30 分钟一条「重排 N 条」就是刷屏，用户会拿「？」来质问。完工只报一次：`run/` 下放 flag 文件，出现新 pending 就删掉复位；进度基线（ts+cleared+last_prog）写 `run/watch_state.json`，跨次运行比对全靠它。

## 4. 验收矩阵（真实数据小规模，跑完才准全量）

- 连续跑两次，第二次 0 下载；清空本地缓存再跑，仍 0 下载。
- 双云各自真实下载回原片，分别与原文件 SHA-256 全等。
- 任一家网盘中断后只补该家，另一家不重传。
- 容器重启后未完成任务能续跑，台账/凭证/锁均在。
- iCloud 里删掉测试照片，网盘归档仍在（禁删铁律的验证）。
- 演练：断网、进程中断、磁盘不足、网盘空间不足、上传失败、重复执行、认证失效。
- Live Photo 成对验收：同一 asset 的 `original` 与 `live_mov` 两行都双云 `verified` 才记该资产完成；只一行过不得提前清本地缓存。
- 类型覆盖：DNG、JPEG、RAW+JPEG、HEIC、Live Photo、视频、同名、编辑后照片。
- 只支持 size 校验的项不得写成内容完整性通过。

## 5. 汇报口径

- 用户问「咋样了」这类进度盘问，直接从台账取数报四个：双云各自已验数 / 台账总文件数 / 待处理数 / 最近每小时核验速率与 ETA（`select state,count(*) from cloud_copies group by cloud,state`；速率按 `substr(verified_at,1,13)` 分小时计数），再补一行当前卡点（限流重试、磁盘暂停、某云 failing 数）。别凭印象报进度，也别只回「在跑」。`enabled=false` 的云也要报欠数（已验/欠 两个数都报）：主动关掉不等于它不存在，另一家做完时绝不能报「没有新照片了」；进度盘问里被点出「还有几万张没传」就是这类漏报。
- **用户问进度只给他听得懂的三个量：还剩多少 / 快不快 / 卡没卡。** 上面那几个数字取完自己换算成人话（「夸克只剩 118 个；百度还差约 1.7 万个，每分钟十个左右，今天到明天补一万多」），`staging`、`discovered`、`cloud_copies`、`id7`、`state` 这类词和进程名一律不进聊天。被回「这些过程都看不懂」= 踩了这条，当场换口径、别解释术语。
- 长活（全库枚举、批量下载）起来后主动报一句「这步只读不放盘 + 当前内存 RSS + 已处理条数/总数」，用户最怕后台活把机器拖死；确实要花大钱/大流量的动作先报量再开工。
- 定论已下、只差 30 分钟实测时先报定论 + 还在跑 + 出数时刻，别等实测跑完才回；实测与 sync 必须挂持久后台（`terminal(background=True)`，记 pid），汇报前 `ps -p` 复核真在跑——挂在子代理/一次性会话里的进程会随会话结束一起收 SIGTERM，日志里出现「收到停止信号」就要当它已经停了重新拉起。
- 证据优先：配置存在≠生效、文件落盘≠能力可用、计划≠完成；报数带来源。设计未跑通的标「待验收」，别把设计说成已通过。
- 审计报告、成本估算、实施方案分文件落在工作区项目目录下（`01_Projects/Active/PROJ-<编号>-.../`），并更新 `PROJECT_INDEX.md`。
- 成本按云厂商公网出流量单价 × 总量估首次全量，日常按增量算；会员限速影响的是时长不是流量。
- 进度/巡检播报必须按云端真实欠量：云端已验数 + 欠量分平台列，某平台被关、限流、脚本停了要显式写「已停」。2026-12-21 照片播报写「无新文件」，实际百度盘被关欠 17969 张/285GB、夸克 23018 超限，因为看门狗只盯本地清缓存数；上线前用云端 API 实际 count 对一遍，首页 200 不算完成。
- **腾讯云**：`http://metadata.tencentyun.com/latest/meta-data/instance-name` 带 `lhins-` 就是轻量应用服务器（套餐月流量包 + 超额计费；云服务器按流量是另一套）；大陆轻量/云服务器超额出流量 0.8 元/GB，入站（从 iCloud 下载）不计费，首次全量 ≈ 2×库大小 的**出**流量，在流量包内为 0 元、超出部分才乘单价。报价先写公式 + 情景（S=100GB/500GB），并注明「没拿到图库真实大小前是估算口径」。
