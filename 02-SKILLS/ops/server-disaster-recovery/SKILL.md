---
name: server-disaster-recovery
category: ops
description: "服务器路径地图与重建"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [backup, disaster-recovery, inventory, runbook, systemd, docker, nginx]
    related_skills: [personal-knowledge-workspace, nginx-service-gateway, project-runtime-verification]
---

# 整机备份、总册与灾后重建手册

## When to Use

- 「这些东西都在哪」「备份在哪」「哪个端口用什么账号进去」——用户对机器现状已经说不清了
- 「给我一份灾后重建的东西，换台服务器、换个 agent 也能重建」
- 「这份东西要定时更新」（总册一旦手写必然过期，这是判断它不是静态文档的信号）

## 三件套，缺一件都不算交付

| 件 | 产物 | 出口 |
|---|---|---|
| 总册 | 脚本现查生成的单页（入口 / 端口 / 口令位置 / 备份 / 重建步骤） | 受口令的反代入口（如 `/keys/`）+ workspace 里一份 MD |
| 整机包 | 配置 + 核心资产 + 小应用的加密 tar | 本地 + 网盘，留 4 份 |
| 重建手册 | A→J 分阶段步骤 + 验收表 + 注意事项 | PDF 发聊天，MD 进 workspace 并 commit |

交付顺序固定：先手册（他要能立刻带走），再谈其它。三件都要先说位置，再说内容。

## 1 总册：脚本现查，绝不手写

手写文档第二天就开始过期，而它恰恰是「我不知道东西在哪」的唯一答案。生成器现查四类真相：

```bash
ss -ltnp                          # 谁在监听哪个端口
nginx -T                          # 合并后的生效配置（含来源文件注释）
systemctl list-units --type=service --state=running
du -sh /opt/data/backups/* ; ls -lt /opt/data/backups/*/ | head
```

- 输入是命令输出，输出是 HTML + 同名 MD 两份（一个给人手机看，一个进 git 当台账）。
- 挂 `no_agent` cron 每天刷一次（如 `45 4 * * *`）；脚本自己追加写日志，因为 cron 会吞掉 stdout。
- 时间戳用 `ZoneInfo("Asia/Shanghai")` 渲染，别用 `datetime.now()`：容器是 UTC，页面上的“今天”会差 8 小时，而这页的全部价值就是“准”。
- 手机布局：入口用卡片不用表格，宽表套 `overflow-x:auto` 的容器（`table{min-width:460px}`）。验证要按 390×844 截图，不是桌面预览。
- 总册里能放口令值**仅当**页面本身挂了 basic auth（等于钥匙页）；进 git 的 MD、PDF 一律只放账号与口令文件路径。
- 往受保护页里加 API key 区：把值只收进一个 HTML 专用变量、渲染进受 auth 的区块；MD 构建器只放标签和来源路径，绝不插入值变量。生成后按项断言「值在 HTML、不在 MD」——key 落进进 git 的 MD 是最常见的一次性泄漏。
- 生成器在容器里跑、页面却在宿主机 `/srv/www/keys/` 时，容器内直接 `open(OUT_HTML)` 会失败。写本地临时文件再经 stdin 推给宿主机原子替换：`ssh root@HOST 'cat > $OUT.tmp && chown root:webdev $OUT.tmp && mv $OUT.tmp $OUT'`，`finally` 里删临时文件。理由：既绕开路径不存在，又不让 key 值留在宿主机临时区或 shell 历史里。
- 页面内容冻结、但文件还在 = 生成 cron 已经连失败若干次。先看 cron 的 `last_status` / `failure_streak` 和页面「最后生成」时间戳，别只看文件存在；修好生成器重跑，再断言时间戳真的更新。静默失败的总册比没有更危险——它一直在给过期答案。

总册属于入口页的一种，样式与反代细节见 `nginx-service-gateway` 的「钥匙页」与「状态页」两节。

## 2 整机包：只打配置与自研小应用

进包：nginx 全部 conf 与 htpasswd、`/etc/systemd/system/*.service`、`docker-compose.yml`、`dashboard.env`、`config.yaml`、`.env`、`memories`、`skills`、`cron`、`scripts`、自研小应用源码（工作台、上传服务、情报层、直播生成器）、最新数据库快照。

不进包：静态站源码（在 GitHub）、媒体与素材大目录、`venv` / `node_modules` / `__pycache__` / `*.bak-*`。判据是「能否用 `git clone` + 一条发布命令重建」——能就别让它把包撑大（实测差距：56 MiB/1029 条 → 92 MiB/4677 条，只有后者才是“解压就能起服务”的量级）。

打包在宿主机做（nginx / systemd 配置只有它读得到），容器内没有这些路径——**但动手前先确认「宿主机打包目录」和「容器内留档目录」是不是同一份 bind mount**：`ls -lai` 比 inode，同号就是同一份文件。本机 `/opt/data` 就是宿主 `/opt/hermes-agent/data`，tar 落盘时产物已经在本机，此时再 `scp` 等于把文件拷给自己——root 属主的文件 hermes 用户无权覆盖，脚本当场崩溃，上传那步根本不会执行。确认是同一份就跳过 scp，顺序改为：宿主机 `tar` + `openssl enc` → 断言本地产物已就位 → 上传网盘 → **从网盘下载回来解密校验**。只有确认两者不在同一文件系统时才保留 scp。

```bash
tar czf out.tar.gz -C / --exclude='*/venv' --exclude='*.bak-*' etc/nginx opt/hermes-agent/data/...
openssl enc -aes-256-cbc -pbkdf2 -in out.tar.gz -out out.tar.gz.enc -pass file:<密钥>
```

- `--exclude` 是位置选项，**必须写在路径之前**，写后面等于没写（tar 退出码 2 但包已经打出来了）。
- 退出码 1 是正常的（打了正在写的文件），判据用 `rc > 1` 才算失败。
- 校验不能只看「上传完成」：下载、解密、数条目、看顶层目录、抽三个关键文件命中（如 `etc/nginx/conf.d/deploy.conf`、某个 `.htpasswd`、某个 unit）。

## 3 容器与宿主机的 UID 必须对齐

`HERMES_UID=999` 的容器写 `/opt/hermes-agent/data`，要求宿主目录属主 `999:987`。**打包脚本若由宿主机 root 创建备份目录，容器那边会在写文件时失败**，而日志只有一句“打包失败”、退出码还是 0。修法两处都做：

```bash
chown 999:987 /opt/hermes-agent/data/backups/<子目录> && chmod 755 <同上>
# 脚本里 mkdir -p 之后补一行
chown 999:987 /opt/hermes-agent/data/backups/<子目录> 2>/dev/null || true
```

同类坑：任何「容器里跑、目录在宿主」的备份/导出脚本，都先 `id` 看容器用户、`stat -c '%u:%g'` 看目标目录，再决定要不要 chown。

## 4 重建手册：写给另一个 agent 看

结构：**0 执行约定 → 1 现状快照 → 2 材料清单 → A…J 分阶段 → J 总验收表 → 注意事项 → 附录（端口全表 / 目录地图 / 备份分层 / 定时任务）**。

- 每阶段都要有**可复制的命令**和**验证命令 + 期望值**（状态码、`systemctl is-active`、容器数）；写「验证不过就停下，不要往下走」。
- 开头必须有一段给执行者的约定：每步真跑验证、失败先看 `journalctl -n 50` / `nginx -t` / `docker logs`、不知道口令去文件里找而不是重置、注意硬编码网段。
- 现状快照写进表格（OS/内核、CPU/内存/磁盘、公网 IP、nginx 版本、docker 版本、用户与组、防火墙端口段）——新机器要能对比差多少。
- **注意事项只写会咬人的真相**，实测清单：加密钥匙是单点（丢了全部备份作废，必须抄到手机）；全站明文 HTTP 时口令在公网裸奔；配置里注释写着 “Basic Auth” 而实际没配 `auth_basic` 的路径；某端口只是 `/tmp` 里临时起的 `http.server`，重启即消失；改仪表盘口令必须重建容器；反代里写死了 Docker 网段 IP + Bearer 令牌；静态站发版 `?v=` 与 `sw.js` 版本必须同步；容器 UID 999:987；某目录几 GB 不在包内。
- 手册本体**不含任何口令值**，只写口令文件路径。

**手册是当时线上状态的快照，之后新增的服务/配置必须写「增量附录」。** 重建时若只按老手册还原，新加的反代、新 provider、审批设置变更全都不会被还原，等于新机器跑的是过期状态。增量附录开头写清「重建后必须补做，否则上册还原的是旧状态」，逐项给出重装/启动/验证方式。交付时更新手册的 MD + PDF，别只改一处。

**交接给另一个 agent（如常驻智能体）时另出一份平权交接总册，与面向人的重建手册分开。** 内容与重建手册互补（角色分工、会话纪律、入口清单、凭据路径表、API/权限、在推项目、需用户本人处理项、协作纪律）。硬规矩：只写路径和用途，**不写任何口令/token/key 的值**。给路径前先从对方的 SSH 身份实测能否读：容器内 `hermes:600` 的凭据（`<本机凭据文件>` 等，= 宿主 `/opt/hermes-agent/data`）对方用别的用户 ssh 过来读不到，光给路径不算交接完成；确需在本地用某个 key，就从容器取值经环境变量注入，不复制文件。要扫码授权、仅限本人操作的事项单独列一节留给他，不代做。

**用户问「交接做好了吗」时，文件存在不等于做好——先核对总册里「在推项目」那节是不是当前状态。** 这类总册的状态节会随项目推进过期（实测还停在「触摸/IMU 待适配」「CST9217/QMI8658」的旧结论，而真机早已全部点亮并换芯片）。回答前 grep 总册里的旧状态词和最新事实词：两者并存就说明内容没同步，先整段替换成实测结论、重生成 PDF、再核验新词确实进了 PDF，才算交接跟上。只核「md/pdf/脚本都在、cron 挂着、服务活着」就答「做好了」，是把存在当完成。

## 5 交付

- **定时投递 PDF 附件走 cron no_agent 脚本**：脚本里用 `MEDIA:/绝对路径/xxx.pdf` 输出附件，deliver 设回原会话；脚本路径必须相对 `/opt/data/scripts/`（如 `deliver_xxx.sh`），写绝对路径 or home 相对路径会被 cron 创建接口拒绝。交付前确认任务 schedule 与 timezone（如 `Asia/Shanghai`）写对，并在脚本里把敏感值只给路径不写值。

PDF 走 Markdown → HTML → Chrome `Page.printToPDF` 这条路（`/opt/data/scripts/md2pdf.py` + `cdp(...)`），验收与坑见 `personal-knowledge-workspace` 技能里的「长文档 → PDF」那篇参考。发之前用 `pypdf` **逐页**抽文本，确认最后一页里能找到文档最后一节的标题——页数对、末尾缺两节是最常见的静默截断。

回复第一句给文件，第二句给「覆盖了什么、验证过什么」，第三句把未做的说清楚（如整目录覆盖恢复没演练、网盘 token 不自愈）。不重述过程。用户对「为核验久等」零容忍：把多项断言合进一次调用、只输出布尔/计数，先报结论再按需展开；别让他看着一长串调查工具调用干等。

## 5.4 凭据主存：服务器唯一一张表

凭据的唯一主存是服务器 `<本机凭据文件>.md`（600）；其他机器（尤其老 Mac 这种测试机）只放运行依赖的副本，不是仓库。用户原话式的要求：「别拿我的电脑存密钥，坏了就访问不到了」「全都放在这一张表里，要完整」。落地规则：

- **一张表、写完整值。** 每行 `文件 | 用途 | 完整值`；覆盖 `/opt/data/.*key*`、`.*token*`、`.*pass*` 全部文件加 `<本机凭据文件>` 里的密钥类变量。**不写 sha256 前 10 位当值**（用户明确否掉过：要完整），也不要在别处再开一份索引/速查表。
- **新 key 两步：** 文件放 `/opt/data/` 下 chmod 600 → 表里添一行完整值。别只落文件不记表。
- 写表用脚本拼（读文件内容拼成行、按行前缀替换），输出只打印行数/长度断言，**值不进聊天**；确认用「列数≥3 且值长度合理」断言，不把值打出来核对。
- **容器读不到的 root 属主 600 文件（bind mount 里的 `/opt/hermes-agent/data/.xxx_key`）：走宿主机 `sudo -n cat` 读，别写「待补」就交。** 通道：`ssh -i <SSH私钥路径> ag@<服务器IP> 'sudo -n cat /opt/hermes-agent/data/<file>'`。
- 用户电脑上临时写的明文 askpass（`/tmp/sudo_ask.sh` 之类）和 `/tmp` 里带 key 的临时脚本用完立即 `rm -f`；清完用「服务器每个 Mac 上的 key 都有同源副本（对 sha256 前缀）」这句话给结论，别只说不存在。
- 接入卡上的登录密码可能已经轮换（password 认证直接 Permission denied）：先试 `<SSH私钥路径>` 公钥（`ag@` 与 `root@` 都行），通了就用密钥，并把密码失效记在表里。

## 5.5 宿主机通道与资产盘点表单

回答「服务器/agent 接入资料表」（服务器数量、系统、配置、Tailscale IP、SSH 端口与用户、sudo、Docker、面板；Hermes 与 DSH 的仓库/目录/启动/配置/渠道/API/数据库；火山引擎开通项）时，全部现查，不抄旧文档。现成清单与一次跑完的采集命令见 `references/stack-inventory.md`。

- **宿主机通道优先级：root 公钥 `ssh -i <SSH私钥路径> root@<服务器IP>` 先试。** 容器内 `hsh.sh`/`hx.sh` 与 `.ag_server_pass` 走 ag 密码 askpass，密码轮换后会直接 Permission denied；`id_vault` 的 root 通道仍在，用它查宿主机（Ubuntu 24.04、4C16G、178G 盘、Tailscale 100.85.55.62、Docker 与 tailscale 服务、sshd 22/2223 + Tailscale SSH 2222）。
- 容器里的 `nproc`/`free` 是 cgroup 视图，不等于宿主机；核数与内存要 `ssh root@... nproc / free -h` 复核。
- 端口与入口以 `ss -tlnp` 与 `nginx -T` 为准，不能只看 compose；Hermes 有 9119 dashboard、127.0.0.1:8642 API（relay 8643）；DSH 有 3080 web 与 headless。
- 火山引擎开通项只能从本机 key 文件与调用痕迹推断（方舟模型在用；豆包语音 key 在、具体 ASR/TTS 权限要控制台确认），没有痕迹的写「待核实」，不编。

## 6 一键复活包：钥匙与锁分开放

用户要「服务器炸了拉回来就复活」时，如实给边界：能做到的是「新机器装好系统后一条命令全恢复」；裸机自己装 OS 这步省不掉，除非买云厂商整机快照（持续收费，与省钱偏好冲突），不作为默认方案。别把半自动说成一键。

具体做法见 `references/one-click-restore-kit.md`。要点：密文留网盘、解密密钥与网盘登录态留**另一个**私有代码仓库，攻破一边拿不到能解密的数据；救援脚本串起「装软件→拉包→解密→铺数据→起服务→验收」。恢复脚本一律用网盘客户端的长期登录态，不写死会过期的 `access_token`。

用户把要求升级成「一个脚本、任何服务器、跑一下就重建」时，交付物从「多文件救援包 + 手工步骤」改成**单个自包含 .sh**：密钥、登录态、下载器 base64 内嵌，运行时从脚本自身解出——手机网盘下这一个文件就能在任何机器跑，不依赖新机器有代码托管平台凭据。投递走双渠道（私有仓库正本 + 网盘单文件便利副本），并如实说明便利副本把密文和钥匙放进了同一网盘账号、只是不同目录，牺牲了一部分「两个 provider 分开放」的属性。脚本内置 `--verify` 自检模式（下载 + 解密 + 列关键文件，不铺回不起服务），作为可重复的演练入口。单文件构造、分目录存放的坑、自检做法见 `references/one-click-restore-kit.md`。

## 5.6 自建服务路径速查（太医 / 天枢 Nexus）

- **太医 AIOps**：容器工作副本 `/opt/data/projects/taiyi`（DSH 可写，git 仓），`scripts/deploy.sh` 同步到宿主机 `/opt/taiyi`（root 只读运行），数据 `/opt/taiyi-data`，systemd 单元/timer 在宿主机（不是容器）。timer 惯例是「每天定点门控 + 内部按周期判断」（如每天 09:45 门控、每 3 天跑一次，`TAIYI_FORCE_*` 环境变量手动强制）。v1.3.0 起含 `taiyi-efficiency` 内耗健康检查，报告落 `/opt/taiyi-data/reports/efficiency/latest.md`。新增模块要进 jobs/CLI/config/deploy/rollback 与 tests 五处，再 `deploy.sh` 部署。
- **天枢 Nexus**：仓库 `/opt/data/nexus`（`prototype/server.py` 起服务，监听 3095），私有源在 `releases/source.json`、经 `https://<服务器IP>:8082/nexus/releases/` 提供；发布用 `scripts/publish_ipa.sh`，回滚用 `--rollback`。TTS 凭据放 `prototype/.state/tts.env`（600，`.state/` 已 gitignore），由 `run.sh` 启动时载入；豆包 TTS 走 `seed-tts-3.0`（`doubao-seed-tts-3.0`，音色 `multi_female_tuanzi_v3_uranus_bigtts`），`seed-tts-1.0/2.0` 在该账号未开通，探到 403 `45000030` 别误判为 key 错。

## 坑

- **打包/上传逻辑不要内联进 shell 命令。** 多行 python 塞在 `python3 -c` 或 ssh 双引号里，一处转义就 exit 1，而且报错看不出是哪一层。落成 `/opt/data/scripts/*.py` 再调用，可重跑、可单测、出错有栈。
- **首次跑「打包失败」先查权限，不要查 tar 参数。** 见第 3 节；root 建的目录是这类失败的头号原因。
- **别把静态站源码打进去。** 它们在 GitHub，且宿主部署目录常年有脏文件；打进去只是让包大一倍，还原时反而不知道该信哪份。
- **钥匙是单点。** 整机包、vault 包、core 包共用同一把 `.backup_key`；钥匙丢了，网盘里所有包都是废数据。交付时必须单独说一遍，并让用户存到手机或纸上。
- **备份包含全部凭据**（`.env`、htpasswd、ssh key、token），包泄露等于全泄露——网盘账号要单独保护，这句要写进手册。
- **「已上传」不是「可恢复」。** 每次改完打包范围都要重跑一遍下载 + 解密 + 计数；条目数对不上（如从 1029 掉到 300）说明某个路径的通配符写错了。
- **定时备份的「成功」默认不可信，先证伪。** no_agent 包裹脚本里 `if 备份; then 记OK; else tail日志; fi` 两个分支都返回 0，cron 就一直标 ok——备份可能已经连失败很多天。失败分支必须 `exit 1`；并定期把本地 enc 份数与云端列表份数对比，云端长期只有一份而本地有多份，就是上云链路断了若干天的铁证（本地多出来的那几份从没传上去）。
- **打包脚本别写「拷给自己」的步骤。** 容器 bind mount 让宿主机路径在本地可见时，`scp host:同一路径 本地同一路径` 不是冗余而是致命：源和目标同 inode，覆盖自己触发权限错误。加任何跨主机复制前先比 inode。
- **总册别把临时服务写进去当部署项。** `ss` 里看到的端口不等于部署的一部分，先看它挂在哪个 unit 下；不在任何 unit 里的一律归到「注意事项」并注明重启即消失。

## 相关

- 工作区与核心资产两层备份、恢复演练口径：`personal-knowledge-workspace`
- 入口页 / 反代 / 口令轮换 / 钥匙页：`nginx-service-gateway`
- 部署后「真的在跑吗」的验证口径：`project-runtime-verification`
