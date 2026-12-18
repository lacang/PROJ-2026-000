# 调度、水位与故障恢复（容器内无 systemd 的实测做法）

## 目录与入口

```
/opt/data/photo-vault/{bin,etc,data,cache/{staging,tmp},logs,run,venv,pipeline}
```

- `etc/` 700，`icloud.env` 600；`data/photovault.db`（WAL, synchronous=NORMAL）；`run/pipeline.lock`；日志统一写 `logs/pipeline.log`（轮转按大小）。
- 入口 `bin/pv`：`export PYTHONPATH=/opt/data/photo-vault; PV_DB 默认 data/photovault.db; exec venv/bin/python -m pipeline.cli "$@"`。子命令 `init / stats / sync [--dry] / ledger-backup / snapshot / report / restore-test N / auth-check`。

## 表（最小集）

- `assets(asset_id PK, in_icloud, ...)` ；`files(file_id PK, asset_id, role, rel_path, size_bytes, sha256, local_state)` ；`cloud_copies(file_id, cloud, remote_path, state, verify_level, attempts, last_error)` PK(file_id, cloud) ；`runs` ；`events(level, event, file_id, detail_json, at)` 。
- `local_state`：`discovered → downloading → downloaded → hashed → uploading → uploaded_unverified → archived_verified → cached_cleared`；`cloud_copies.state`：`pending/uploading/uploaded/verified_size/verified_hash/failed`。

## 台账快照（每天一次，推两云）

```python
src = sqlite3.connect(DB); dst = sqlite3.connect(snap)
with dst: src.backup(dst)        # 在线一致性备份；不能 cp（WAL 下拷出来的库会坏）
```

- 同时写 `manifest-<stamp>.json`（各文件 sha256 + 两云状态/远端路径，机器可读清单），与快照一起推到两云 `PhotoVault/_ledger/`；本地 `data/snapshots/` 只留最近 14 份。
- 某云推失败只写 `ledger_backup_failed` 事件并返回 1，不抛异常、不阻塞另一云。
- 百度只能回 size 校验，证明「在」而已；内容一致性靠 manifest 里的 sha256 + 定期 `restore-test` 抽样回源比对。

## 三道闸

1. **开工前水位**：`os.statvfs` 可用 < 15GB 直接 abort，记 `disk_guard_abort`，退出非 0（cron 会报一行）。
2. **下载中绞杀**：每 5 秒扫 staging，对 `st_blocks * 512` 求和；超过单批 2GB / 缓存 8GB / 触水位 / 超时就 `SIGTERM` icloudpd，等 120 秒仍未退则 kill；已下的靠 `.part` 续传。
3. **超大文件**：开工前查台账 `size_bytes > (可用 - 15GB)` 的行，逐个 `--exclude-filename <名>` 排除 + 记 `size_deferred` 事件，不让单个大视频拖垮整轮。
4. **水位死锁（实测踩过）**：暂存区积到十几 GB 时可用自然跌破 15GB，下载闸每轮都 abort 返回空表 → 上传循环拿不到文件 → 空间永远不释放。两个修法一起上：磁盘 guard 命中时**返回 `staged_real()`（staging 里的真实文件列表）让本轮只做上传**；`verify_cloud` 的临时占用底线改成 `min(disk_min_free_bytes, 3GB)`（回验临时文件即用即删，和下载批次不是一回事），下载仍守 15GB。
5. **预算绞杀在轮询间隔里跑飞**：icloudpd 在 5 秒轮询间隔里能下好几百 MB，单批 2GB 实际会超；真正稳住上限靠“本轮先看 staging 现有实占字节，>= 预算就只上传不下载”。

## 锁与重入

- `flock(LOCK_EX | LOCK_NB)` 拿不到就 exit 3 走人（不排队，等下一个 tick）。
- 每轮开/闭 `runs` 行，关键分支写 `events`（`disk_guard_abort` / `size_deferred` / `ledger_backup_failed` / `upload_failed`…）；排查先看 `pv report` 最近 5 次运行 + 异常事件。
- 上传/列目录套指数退避（5/10/20/40 秒）3–4 次；磁盘侧不重试。

## Hermes cron 两个作业（no_agent，0 token）

| job | schedule | script | 作用 |
|---|---|---|---|
| photo-vault-daily | `30 4 * * *`，catch_up=true | `/opt/data/scripts/pv_daily.sh` | `sync` + `ledger-backup` |
| photo-vault-resume | `30m`，catch_up=true | `/opt/data/scripts/pv_resume.sh` | 只补中断的半截活 |

- `script` 只填 `/opt/data/scripts/` 下裸文件名。
- **空 stdout = 不发消息**；非 0 退出引擎会当 error alert。所以脚本自己收口：成功不吭声，失败 `echo` 一行摘要再 `exit 0`（避免引擎二次告警）。
- **凭证守卫**：脚本开头 `[ -f etc/icloud.env ] && grep -q '^APPLE_ID=.' etc/icloud.env || exit 0`，未授权阶段安静待着不刷告警。
- `pv_resume.sh` 先 `pgrep -f "pipeline.cli sync"` 有进程就退；再 SQLite 查非终态 `cloud_copies` 数 == 0 就退；只有真有待办才 `sync`（不联网、不烧 IO）。

```bash
# pv_daily.sh 骨架
set -u
[ -f /opt/data/photo-vault/etc/icloud.env ] && grep -q '^APPLE_ID=.' /opt/data/photo-vault/etc/icloud.env || exit 0
out=$(nice -n 10 ionice -c2 -n7 /opt/data/photo-vault/bin/pv sync 2>&1); rc=$?
printf '[%s] rc=%s\n%s\n' "$(date '+%F %T')" "$rc" "$out" >> /opt/data/photo-vault/logs/daily.log
lam=$(nice -n 10 /opt/data/photo-vault/bin/pv ledger-backup 2>&1); lrc=$?
if [ $rc -ne 0 ]; then echo "PhotoVault 每日归档失败 rc=$rc：$(echo "$out" | tail -2 | tr '\n' ' ')"; fi
exit 0
```

## 容器重启后恢复（验收四条）

1. 真值全在 SQLite + `etc/`（`/opt/data` bind mount，重启不丢）；`run/`、`cache/` 可全丢。
2. 占位树每天开工由 `ensure_placeholders(conn, staging)` 按 `rel_path + size_bytes` 重建——不在盘上也不重下。
3. Hermes 网关随容器起，cron `catch_up` 补跑停机期间漏的轮次；30 分钟 ticker 兑底被中途杀掉的 sync。
4. 验证看数据不看日志：重启后 `runs` 有新行，`cloud_copies` 里已 `verified_*` 的行没退回 `uploading`（=没重传）。

## 并发上传与收尾清理

- 单文件串行（上传两云 + 各自回验）只有 ~2 个/分钟，2 万文件要跑一周。改成 `ThreadPoolExecutor(max_workers=4)`，每文件一个 `_upload_one(rel)`，**每个线程自己 `db.connect()`**（库已是 WAL、`timeout=60`），阶段计数回主线程汇总；实测拉到 ~10 个/分钟。太慢先查并发度和固定临时目录冲突，别去加批次大小。
- 线程间共享的固定路径必须先唯一化：回验目录 `cache/verify/<cloud>/<md5(fid)[:12]>`（原来用 `cache/verify/<cloud>` 会互删）、夸克 browse 的 `--task-dir` 带 uuid；夸克目录 fid 解析加 `threading.Lock` + 进程内 `{tuple: fid}` 缓存，否则两线程同时给同一路径 `create-folder` 会建出两个同名目录。
- 中止一轮后要杀干净：`pkill -f "pv_resume[.]sh"`、`pkill -f "[p]ipeline.cli sync"`，还要 `pkill -f "[i]cloudpd"` —— 被 kill 的 sync 会留下 `icloudpd` 子孙进程（含 staticx 解包的 `/opt/data/cache/scratch/staticx-*/icloudpd`）继续下载，磁盘会接着掉；两个五金符号别省：`pkill -f "icloudpd"` 会匹配到自己所在的 shell 命令行而自杀（exit -15）。杀完 `pgrep` 验空再重启循环。

## 只读查 swap / 内存大头（不动生产）

```python
for pid in os.listdir('/proc'):
    st = open(f'/proc/{pid}/status').read()
    d = dict(l.split(':', 1) for l in st.splitlines() if ':' in l)
    int(d.get('VmSwap', '0 kB').split()[0])   # 排降序就是 swap 大头
```

- 同时读 `/proc/meminfo` 的 `MemTotal / MemAvailable / SwapTotal / SwapFree`。
- 汇报把进程名（VmSwap / RSS / pid）列出来即可；整改让用户拍板，不自己 kill。
