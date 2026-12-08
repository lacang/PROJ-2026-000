# 磁盘被堆满：安全腾空间

磁盘 >85% 或用户要求腾到某个可用量时走这里。目标：安全释放到目标值**再留一点缓冲**，不误伤在用的东西，不再制造新的膨胀。

## 步骤

### 1. 先量，按大头排序（不凭印象删）

```bash
df -h /opt/data | tail -1
du -sh /opt/data/* 2>/dev/null | sort -rh | head -15
```

对最大的一两个目录逐层深入（`du -sh <dir>/* | sort -rh`）。这台机器上的常年大头：`backups/workspace`（每日快照）、`backups/server`（加密全备）、`tools/<xxx>-venv`、`apps/<x>/models`。

### 2. 分类处理，不同类别不同安全级别

**备份类——按既有保留策略只留最近 N 份。** 先读生成脚本里的 KEEP 值，别自己拍脑袋定：

```bash
grep -n 'KEEP' /opt/data/scripts/server_backup.py     # 例：KEEP=10
ls -1t <dir> | tail -n +$((KEEP+1)) | while read f; do rm -f "$f"; done
```

workspace 每日快照留 1 份即可回滚；state / watchdog 备份留 1 份。删 tar.gz 后连对应的孤儿 `.sha256` 一起删。

**可重建缓存——直接清。** pip / uv / npm `_cacache` / pnpm store、scratch 里的上传残留与 `.tmp/.part`，需要时重新下载。

**依赖环境（venv）——先证无引用再删。**

```bash
grep -rl '<venv名>' /opt/data/scripts /opt/data/cron/jobs.json /opt/data/workspace 2>/dev/null | grep -v '\.bak'
```

`cron/jobs.json` 里 `enabled` 的活任务、以及手动可调用的脚本都算引用；两者皆无才删。

**git 历史——只删 `.git`，留可恢复记录。** 如 esp-idf 的 `.git`（3.6G），删掉后源码工作树与编译完好，只失去 `git log` / `checkout`。删前把 remote 与 HEAD 写进 workspace 文档并注明恢复方法，免得日后要查版本时无从下手。

### 3. root 属主的备份：容器内删不动，走宿主机

watchdog / server 的备份常是 root 600，容器内 `rm` 报权限错。用 vault key ssh 到宿主机对应目录删（`/opt/hermes-agent/data/...`）。这是挂载范围问题，不是文件坏了。

### 4. 删后核对（必须做，两件事一起）

- **在用的东西还在**：把刚动过类别的关键路径逐个 `[ -e "$p" ]`，确认模型、活 venv、code-cache（workspace 里 `.md` 指针指向它）、数据库都在。
- **没误伤服务/自愈**：脚本 `py_compile`、真实库卡单数、timer `systemctl is-active`。

### 5. 达标要留缓冲

用户说“腾到 40G”，39.9G 不算达标——`df` 是四舍五入的，一有新写入就又报警。继续清到明显超过（41G）再收工。

## 坑

- **绝不复制生产 state.db 做测试** —— 1.1GB × 多份加备份留存，几次就把盘推到 99%；查真实库用只读连接，可写测试用空 schema 小 fixture。
- **删 venv / 模型前必须 grep 引用** —— 看似没人用的 small 模型、直播转写专用 venv 都是手动可调的活能力，`cron/jobs.json` 里没有不等于没用。
- **code-cache 有指针引用不能删** —— workspace 里的 `.md` 指向它，删了指针全部悬空。
- **备份保留策略要读脚本不靠猜** —— 按脚本里的 KEEP 值删到该份数，既达标又不破坏策略。
- **备份目录的孤儿 .sha256 要一起删** —— 只删 tar.gz 会留下无主校验文件。
- **磁盘问题先量再删** —— 一次 `du | sort -rh` 找出真大头，比逐个目录试快得多，也避免动错地方。
