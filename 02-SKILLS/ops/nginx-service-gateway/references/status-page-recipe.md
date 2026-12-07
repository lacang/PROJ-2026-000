# 智能体状态页：数据源、生成器、人话词表

配合 SKILL.md「状态页 / 看板」一节。目标形态：一屏看懂、脚本生成、0 次模型调用。

## 一、Hermes 本地能拿到的实时状态

| 想显示什么 | 从哪读 | 关键字段 |
|---|---|---|
| 今天跑了多少次、成功/失败 | `/opt/data/cron/executions.db` 表 `executions` | `job_id` `status` `started_at` `finished_at` `progress_at` `pid` `error` `delivery_outcome` |
| 哪条任务反复出错 | 同库 `cron_incidents` | `job_id` `state`(detected/resolved) `error_sig` `first_seen_at` `last_seen_at` |
| 今天花了多少 | `/opt/data/cron/usage_audit.jsonl`（逐条 JSONL） | `ts` `job_id` `total_tokens` `model` `duration_ms` `error` |
| 任务 id → 人话名称 | `/opt/data/cron/jobs.json` 的 `jobs[].id / name / enabled` | 不映射名称，页面上就全是 16 位哈希 |
| 某次执行的详细输出 | `/opt/data/cron/output/<job_id>/<时间>.md` | 仅点开时读，不要进首屏 |
| 机器负载 | `free -m`、`df -h`、`/proc/loadavg` | — |

注意时区：`executions.started_at` 是 `+08:00`，`usage_audit.ts` 是 UTC `Z`。用 `date(started_at)=当天` 筛执行、用 UTC 日期筛用量，否则「今天 0 次调用」会假阳性。

```sql
-- 今天执行与状态分布
select status, count(*) from executions where date(started_at)=date('now','localtime') group by status;
-- 在跑 / 卡住
select job_id, started_at, progress_at from executions
 where status in ('pending','claimed','running','started') order by started_at desc;
-- 最近动作
select job_id, status, substr(started_at,12,5), error from executions order by started_at desc limit 8;
```

## 二、生成器骨架（零模型）

```
读 sqlite/json → python 拼字符串 → 写 static/index.html（或 status.json）
页面侧：<meta http-equiv="refresh" content="10"> 或 fetch('/status.json') 定时拉
调度：systemd timer / no_agent cron 每分钟跑一次脚本；脚本异常才通知 agent
```

- 模板与数据分开：一份 `_template.html` 带 `{{DATE}} {{CARDS}} {{HITS}}` 占位，生成器只替换占位。改版式不动逻辑。
- 生成器写成可重跑脚本（`scripts/` 下），不要每次会话手写一遍页面。
- 页面不引 CDN/图表库，纯 CSS + 内联 SVG 就够：圆环用 `stroke-dasharray`，时间轴用 CSS grid 点阵，柱子用 flex 高度。省带宽也省一类故障。

## 三、人话词表

| 库里/日志里的词 | 屏幕上写 |
|---|---|
| executions / job run | 今天执行 N 次 |
| status=completed | 全部成功 / 正常 |
| status=running | 正在跑的 N 件 |
| error / incident | N 件要你看（红） |
| progress_at 很久没更新 | 卡了 N 分钟（黄） |
| total_tokens / cost | 今天模型花费 ¥N |
| cron job enabled | 定时任务在值 N 个 |
| 无数据源接入 | 未接（不填 0，不填占位） |

## 四、静态稿验收（手机竖屏）

```python
# 浏览器里按 iPhone 尺寸出图，逐版对比
cdp("Emulation.setDeviceMetricsOverride", width=390, height=844, deviceScaleFactor=2, mobile=True)
```

- `capture_screenshot()` 每次都落到同一个路径，连拍多张会被覆盖：每张立刻 `shutil.copy` 到 `<方案名>.png` 再送用户。
- 稿子上必须放**真数据**（今天真实执行次数、真实报错条数），否则用户挑的是排版，不是产品。
- 两张稿足够：一张「卡」感强（数字大、格子化），一张「流程」感强（环形 + 时间轴）。不要画第三张。

## 五、要不要用现成项目

先看这四项再决定装不装：stars、`pushed_at`、open issues 里的安全问题、手机适配。

- 专为同一 agent 写的控制台也可能比你在跑的版本旧：本地 `hermes --version` 与仓库最后推送时间差 3 个月以上，就得先算接口不兼容的账。
- 「页面多」≠「好用」：十几个标签 + 桌面三栏，手机上等于不能用；用户要的是「一目了然」。
- 有未修的命令注入类 issue 的项目，只能内网只读访问，不能挂公网域名。
