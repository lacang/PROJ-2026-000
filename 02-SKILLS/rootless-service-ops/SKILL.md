---
name: rootless-service-ops
category: engineering
description: "无 root 服务安装与守护"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [ops, install, daemon, cron, hardening, no-root, container]
    related_skills: [project-runtime-verification, hermes-runtime-diagnostics]
---

# 无 root 环境下的服务安装与常驻

## When to Use

- 要在容器/受限主机上装一个长期跑的东西（代理、采集器、看板、守护进程）
- 用户甩来一段「某客户端怎么配」的命令，但那个客户端未必存在于这台机器
- 要让一个服务在会话结束后继续活着，还要在挂掉后自己爬起来
- 要保存一份别人（服务商/机场/厂商）下发的配置，得先把它的默认值改安全

## 第一步：先确认用户命令里的那个工具真的存在

用户（或某篇教程）给的命令常常来自 Windows/macOS 的图形客户端。**照抄会在 Linux 上报“命令不存在”，本质是这套 CLI 根本没有 Linux 版。**

```bash
command -v <tool> || echo 未安装
find / -maxdepth 4 -type f -name '<tool>*' 2>/dev/null | head
```

不存在时**不要**照搬执行、也不要停下来说做不了。做法是：

1. 先用这一句话说明它不是 Linux 软件（不是版本问题）
2. **看懂那个工具实际要达成什么**（拉订阅？建配置？测连通？）
3. 换一个在 Linux 上真实存在、能做同一件事的标准工具
4. 汇报时把“换成了什么、为什么能等价”写清楚，不掩盖替换

判断能不能等价的依据是**产物格式**，不是名字。例：用户要求用客户端 A 导入订阅，而订阅返回的是标准 Clash YAML（`Content-Type: application/x-yaml`），那么任何能读 Clash 配置的内核都能等价承接。

获取订阅时要注意：**服务端常按 User-Agent 返回不同格式**（浏览器 UA 得到网页、客户端 UA 得到配置）。想要可运行配置就带客户端 UA 请求一次。

## 安装：不碰系统目录

| 东西 | 放哪 |
|---|---|
| 单个二进制 | `~/.local/bin/`（`install -m 755`） |
| Python 依赖 | **项目自己的 venv**，绝不往运行宿主进程的那个 venv 里装 |
| 数据与配置 | `<app>/` 目录（600 权限），**不在任何 Git 仓库里** |

往宿主 venv 装包的后果是升级依赖时把主程序一起搞坏。

**npm 全局安装同理，而且会连撞两堵墙。** 容器里 npm 的全局前缀常指向运行本体的只读目录，`npm i -g <pkg>` 直接 `EACCES ... mkdir /opt/hermes/tools/node-*/lib/node_modules/<pkg>`。不要改那个目录的权限，改前缀：

```bash
export NPM_CONFIG_PREFIX=<本机凭据文件>-global     # 之后把它加进 PATH
npm i -g --allow-scripts=<pkg> <pkg>
<本机凭据文件>-global/bin/<cmd> --version          # 用绝对路径验，别只信 "added N packages"
```

npm 12 起**默认拦截第三方 postinstall**，而很多 CLI（opencode-ai 这类）正是靠 postinstall 去下真二进制的：装完 `added 3 packages` 看着成功，运行时却报 `postinstall script was not run`（文件只有几十 KB 的空壳）。发现这个报错就是缺 `--allow-scripts=<包名>`，重装一次即可。

两个前缀都是“装完要自己 export PATH”——非交互 shell 与 cron 不读 `.bashrc`，这一点和下面 PATH 那段是同一个坑。

要装的是 agent harness（OpenCode / dsh 这类能自己读改跑代码的 CLI）时，选型口径、免费通道的四项必查、真实任务验证法与内存实测，见 `agent-harness-operations`，不在这里重复。

```bash
python3 -m venv .venv && ./.venv/bin/pip install -q <只装必需的>
```

**PATH 的坑**：`~/.bashrc` 里加 `export PATH` 只对交互 shell 生效，**cron 与非交互 shell 不读它**。定时任务脚本里一律用绝对路径，或自己 `export`。

## 带宽被限时的下载

先测一次单连接速度再决定策略——**同一个域名可能一条连接 10 KB/s、跑到 0 字节，却在取直链后变成 60 KB/s**：

```bash
curl -sL --max-time 5 -r 0-999999 -o probe.bin "$URL"; ls -l probe.bin
curl -sI -r 0-99 -o /dev/null -w '%{http_code}\n' "$URL"   # 206 = 支持分段
```

慢就并行分段，拼回后**必须核对总字节数**：

```bash
N=8; CH=$(( (SIZE + N - 1) / N ))
for i in $(seq 0 $((N-1))); do
  a=$((i*CH)); b=$((a+CH-1)); [ $b -ge $SIZE ] && b=$((SIZE-1))
  curl -sL -r $a-$b -o "p$i" "$URL" &
done; wait
for i in $(seq 0 $((N-1))); do cat "p$i"; done > out.bin
[ "$(stat -c%s out.bin)" = "$SIZE" ] || echo SIZE_MISMATCH
```

拿直链的办法：用 API 资产端点 + `Accept: application/octet-stream`，**关掉自动跟随重定向**从 302 里取 `Location`（`browser_download_url` 经常直接卡死）。

**装完必须校验**：从发布方的 `checksums` 文件取官方 hash 比对（该文件同样要走 API 的 asset 列表拿，不要用 `dirname` 拼 URL 猜）。对不上就是没装完。

## 常驻：用外部定时器，不要用后台 loop

**反模式**：`nohup ./daemon &` 起一个自己带 `while True` 的循环。它会随会话/父进程结束被清掉，留下几小时空窗且没人知道。

**做法**：把“一轮工作”写成独立入口，由外部定时器每 N 分钟调一次。启动器保持极薄：

```bash
# 每轮：语法预检 → 跑单轮 → 失败才留痕
if ! ./.venv/bin/python -m py_compile app/*.py 2>/tmp/e; then
  echo "$(date -Is) skip:code_incomplete $(head -2 /tmp/e)" >> log; exit 0
fi
timeout 240 ./.venv/bin/python app/once.py >> log 2>&1 || echo "$(date -Is) exit=$?" >> log
```

- **语法预检**：代码改到一半被定时器撞上会写脏数据，宁可少一轮
- **单轮入口要自己吞掉单点失败**（一个数据源挂了不能连带跳过收尾步骤）
- **每轮在文件里留一行“我很健康”**（轮次/时间/关键计数）——出问题时这是唯一能还原现场的东要

### 看门狗模式

只做一件事：探活 → 不活就拉起 → 拉不起来才告警。

```bash
(echo > /dev/tcp/127.0.0.1/$PORT) 2>/dev/null && exit 0     # 活着，不啃声
setsid nohup ./bin >> log 2>&1 &
sleep 8
(echo > /dev/tcp/127.0.0.1/$PORT) 2>/dev/null && exit 0     # 已恢复，不啃声
echo "拉起失败，详见 $LOG"; exit 1                          # 只有这句会被当成通知
```

三条要害：**空输出 = 不打扰**；**看端口不看进程名**（进程在但未监听等于死）；**只有真拉不起来才返回非 0**。

**探测带鉴权的服务时，401/403 算活。** 只把连接失败、超时、5xx 当死——否则一个"正常要求登录"的服务会被看门狗判成挂了而反复重启，越重启越乱。用 Python 探活要显式捕获 `urllib.error.HTTPError` 并判断 `code in (401, 403)`，别拿"抛异常"当"死了"。

**探活地址必须与被探服务在同一网络命名空间。** 看门狗脚本跑在容器里、服务在宿主机上时，容器里的 `127.0.0.1:$PORT` 指向容器自己，永远连不上 → 每分钟误判死亡、反复重启、把正在进行的通话/会话掐断，且服务本身完全正常。排查"服务每隔几分钟被无故重启""通话反复断"时，**先核对 cron 看门狗脚本的探活地址与被探服务实际在哪一侧**（容器 / 宿主机 / 另一容器）；跨命名空间要探宿主机可路由 IP 或走 ssh，绝不能用回环。

进程要脱高终端（`setsid`，起完后 `ps -o ppid=` 应为 1），否则会话结束就没了。

**在这台机器上，看门狗由 Hermes cron 脚本模式承载，不是 systemd**（容器 pid 1 是 s6，没有 `systemctl`）。用 `cronjob_manage create` 配 `no_agent=true` + `deliver=local` + `schedule=every 5m`：脚本健康时静默（空输出不发消息），只有真拉不起来才输出一行告警。`script` 参数只收 `/opt/data/scripts/` 下的**裸文件名**，传绝对路径会被 `Script path must be relative to /opt/data/scripts/` 挡回——把脚本放进该目录、只填文件名。看门狗在 `jobs.json` 里是普通 job，备份/审计一并考虑。**确认是误判的看门狗，先 pause 不要 delete**（`cronjob_manage` 的 pause，job 仍留在 `jobs.json`）：要的是"关掉开关、随时能恢复"，删掉就丢了可恢复性，也不利于事后复盘。

**不依赖 Hermes 网关的容器内常驻服务（模型服务、转写口这类），看门狗还可以挂在宿主机 root crontab：**`*/5 * * * * /usr/bin/docker exec <容器名> bash /opt/data/scripts/<guard>.sh >/dev/null 2>&1`。容器里没有 crontab，s6 只认镜像自带的服务定义（`/etc/s6-overlay/s6-rc.d` 里那几个），自己在容器里起的进程网关一重启就没了；宿主机 `systemctl is-active cron` 为 active 即可，容器名用 `sudo docker ps --format '{{.Names}} {{.ID}}'` 查（这台是 `hermes-gateway`）。直接往 root crontab 加行前先 `crontab -l | grep -v <guard>` 去重再写回。

**不是看门狗而是周期业务作业**也走同一套 `no_agent=true` 直跑脚本：周期任务传 `catch_up=true`，容器/网关重启后补跑停机期间漏掉的轮次。作业还在等用户授权/填凭证时，脚本开头先 `[ -f credfile ] && grep -q '^KEY=.' credfile || exit 0` 静默退出，否则凭证没就位前每轮都把“失败”告警刷进对话。成功静默、失败由脚本自己 `echo` 一行摘要再 `exit 0`（引擎对非 0 退出会额外发 error alert，容易重复打扰）。

## 停掉一个项目（下线它的服务与定时器）

用户说「这个项目停掉」时，先枚举该项目在跑的所有东西，再关，不要只停看得见的那一个：

1. **枚举**：`systemctl list-unit-files --no-pager | grep -i <项目关键词>`、`systemctl list-timers --all --no-pager | grep -i <关键词>`、`ps aux | grep -i <关键词>`；Hermes 侧 `grep -i <关键词> /opt/data/cron/jobs.json`——项目常挂着一条「跑完回报 / 盯梢」的 cron，要单独删。
2. **关**：`systemctl disable --now <timer> <service> ...`，timer 与 service 两个名字都要写进去。只 disable service 会被仍启用的 timer 再拉起来（systemd 会回一句 `its triggering units are still active`）。
3. **分清独占与共用**：同一台机上给别的产品用的服务（如 mitv-api）不动，只停这个项目自己新增的 helper、状态采集与定时器。
4. **验证三条**：`systemctl is-active` / `is-enabled` 全为 inactive + disabled；`systemctl list-timers --all | grep <关键词>` 为空；`ps` 无残留进程。
5. **收尾**：Hermes cron 用 `cronjob_manage action=remove`；工作台里记一行「某项目已停 + 停了哪些单元」，免得下次有人当成故障去拉起。停服务不等于删配置：单元文件留在磁盘，随时能 `enable --now` 恢复。

坑：枚举时别 `grep -rln <关键词> /opt` 这种全盘扫，`/opt` 很大，经 ssh 跑会直接超时；限定到 `/etc/systemd/system`、`/etc/cron.d`、`/usr/local/bin`。

## 别人下发的配置：默认是不安全的

服务商/厂商的配置文件是按“桌面客户端、信任局域网”写的。搬到公网服务器上必须先改。固定清单：

| 类型 | 检查 | 安全值 |
|---|---|---|
| 监听地址 | 是否绑 `0.0.0.0` | 改 `127.0.0.1` |
| open relay | `allow-lan` 类开关 | `false` |
| 控制面 | 有无鉴权 | 必须有 secret，且只绑本机 |
| 自动下载 | 运行时会不会去外面拉数据 | 关掉，提前把数据文件放好 |
| 凭据文件 | 权限 | `600`，且不在 Git 仓库内 |

**改完要在汇报里明说改了哪几项、不改会怎样**——不改的后果通常是“成了一个对外公开的代理/接口”，用户根本想不到。

订阅/令牌类地址的处理：只在 600 文件里存一份，其余地方一律引用文件路径；文档、日志、提交信息、汇报正文都不出现字面值。收尾自检：`git grep -c '<域名>'` 应为 0。

### 订阅类配置会过期：刷新必须能回滚

服务商下发的配置有时效，要挂定时刷新。但刷新不是“覆盖文件”那么简单：

1. **每次刷新都要重做那套硬化。** 下发方不会记住你改过什么，`allow-lan` / 监听地址 / 控制面密钥每刷一次都会回到默认（不安全）值。
2. **校验通过才算成功**：用运行时 API 数节点数 / 看关键字段，**不要用正则数配置文件**。
3. **原子替换**：写临时文件 → 校验 → `os.replace`，不要边写边改正式文件。
4. **失败保留旧配置并告警**，不要“先覆盖再验证”——一份坏配置一旦成为唯一的一份，服务就再也起不来了。

刷新后热重载；热重载不可用时退化为重启，但**重启要由看门狗发起**，不要在刷新脚本里直接杀进程。

## 从容器操作宿主机（没有 sshpass / paramiko 也能连）

容器里通常没有 `sudo`、没有 `docker.sock`、没有 `systemctl`，宿主机上的 systemd / docker 命令一条都跑不了。但**到宿主机的 22 端口往往是通的**，用 OpenSSH 自带的 askpass 机制就能免交互登录：

```bash
# askpass 脚本：只做一件事，从 600 文件里把密码吐出来
cat > ~/.local/bin/_askpass.sh <<'EOS'
#!/bin/sh
cat /path/to/cred_file      # 权限 600，不打印、不进仓库
EOS
chmod 700 ~/.local/bin/_askpass.sh

export SSH_ASKPASS=$HOME/.local/bin/_askpass.sh
SSH_ASKPASS_REQUIRE=force DISPLAY=:0 \
  ssh -o StrictHostKeyChecking=accept-new -o NumberOfPasswordPrompts=1 \
      ag@HOST 'whoami; sudo -n whoami'
```

要点：

- **先找现成密钥通道，再考虑密码。** 容器里往往已经躺着一把能直连宿主机的 key：查 `~/.ssh/config` 和 `~/.ssh/id_vault` 这类文件，`ssh -i <SSH私钥路径> -o BatchMode=yes root@HOST hostname` 一行就能验。宿主机上 `PasswordAuthentication no` 是常态——这时就算装了 `sshpass` 也只会得到 `Permission denied (publickey)`，而且这个报错容易被误读成密码错。密钥能通就不要折腾密码，也不要自己假设密码文件还有效。
- **密码不进命令行**（否则会出现在 `ps` 和 shell 历史里），只经 askpass 从文件读。
- 不要为了一次连接先去 `pip install --user` paramiko/pexpect：常落到与运行时 `python3` **不同的解释器**上，装完仍 `ModuleNotFoundError`。真要 Python 就建项目 venv。
- **用户明确要求装某个 CLI 工具时，无 root 就源码编译到 `~/.local`。** 容器镜像普遍带 `gcc` 和 `curl`，`./configure --prefix=<本机凭据文件> && make && make install` 即可（`<本机凭据文件>/bin` 已在 PATH 里，无需改 profile）；下载的源码包放 `/opt/data/cache/scratch/` 下编完即可删。装完用 `<tool> -V` 验版本，再拿它做一次真实调用验功能，别只报“装好了”。sshpass 1.10 走的就是这条路，520 行 C，一分钟内编完。
- 登录后先验身份再动手：`whoami` / `sudo -n whoami` / `hostnamectl --static`。**root 与免密 sudo 是否成立，决定了后面能做什么。**
- 输出为空就去看 stderr：多半是权限或路径问题，不是“没装”。
- 宿主机上的 `docker ps` 常需要 sudo；不给 sudo 时它静默返回空列表，容易误判为“没有容器”。

**终端工具会拒绝前台 `nohup` / `setsid` 包装**（它要能追踪进程）。两个出口：把 `setsid` 写进 `.sh` 里再由 cron/脚本调用；或者用 `terminal(background=true)`。

## 让 docker 里的服务走代理（容器自己没代理时）

宿主机上的容器抓不到境外源时，症状是**每轮抓取 100% 失败、但容器一直 healthy**。不要改业务代码，给它一个出口：

1. **代理必须绑到 docker 网桥网关，不能只绑 `127.0.0.1`。** 容器内的 loopback 是它自己，得要 `172.18.0.1:7893` 这类网关地址（`ss -ltn` 确认监听在网桥 IP 上）。
2. **用环境变量注入**（改 compose 的 `environment:`）：`HTTP_PROXY` / `HTTPS_PROXY` / `http_proxy` / `https_proxy`。
3. **`NO_PROXY` 必须包含内部服务名与私有网段**：`redis,redis-rest,ais-relay,localhost,127.0.0.1,::1,172.18.0.0/16`。漏了这一项，容器内部互相访问也会绕出国，延迟飙升甚至直接失败。
4. **Node 24+ 默认不认环境变量代理**，必须同时加 **`NODE_USE_ENV_PROXY=1`**。变量设了但没这一行，等于什么都没做——这是最容易卡住半天的一步。
5. **代理跑在另一个容器里时，宿主机上的服务直接够不着它。** 两条路：在宿主机另起一份（读同一份订阅配置、换端口），或把代理监听改到网桥网关。前者更稳。
6. **验收不看 healthy，数成功与失败。** 看日志里单轮抓取的 `by_outcome`（completed / failed / not-started），成功数从 0 跳到一百多才算真修好；healthy 只说明进程活着。

## 接第三方付费 API：先探三件事，再写一行业务代码

顺序固定，能把“接了三小时才发现没额度”这类浪费挡在门外：

1. **端点清单**——从 `openapi.json`（或 `/docs`）取，**不要凭记忆拼路径**。顺便看该服务有没有比你想的更合适的现成端点（往往有：榜单、批量、分析类）。
2. **凭据是否有效**——`401` = key 错；**`402` = key 有效但余额不足**。两者含义完全不同，别把 402 当鉴权失败去换 key。
3. **单价 / 限速 / 免费额度**——大多数这类服务有 `calculate_price`、`get_*_usage`、`get_endpoint_info` 之类端点，**能在花一分钱之前**拿到每次调用价格、每秒限速、是否允许免费 credit。

拿到这三项再报计划：**每次多少钱 × 每天多少次 = 每月成本**，并给出“先领免费额度跑通测试，再决定充值”的路径。用户对“一个月几十块”的接受度远高于一句“这是个付费 API”。

**若只是想要“内容条目”（新闻、榜单、文章），先试公开 RSS/Atom 再考虑买 key。** 很多看板类服务把内容接口锁在付费 key 后面，但同样的内容有免费 RSS；境外 feed 直连常超时，先探本机代理端口（`curl --proxy http://127.0.0.1:7890 <feed>`），用 `build_opener(ProxyHandler(...))` 注入即可，不要为一条内容源买 key。具体可用源与坏源清单，见 `social-content-opportunity-research` 技能里的「采集链路运维」参考。

**用户给账号密码时不要登录网页后台。** 用 API key 走接口能拿到同样甚至更准的信息（端点清单、单价、折扣阶梯、今日用量）。密码一旦出现在聊天里，提醒他改密码——但不要去用它。

**key 在聊天里明文漂过一次，就不要当它还是秘密。** 先落 600 文件、后续只引用路径；第一次汇报时顺带一句“这把已经在聊天里出现过，流程跑顺之后去控制台重置一次”。不在当时就逼他重置（会打断正在验证的事），但要留下这句话——否则这笔账永远没人结。

**用户开口要某平台 key 时，先验活再发。** 按这个顺序找：`<本机凭据文件>.md`（含全量密钥索引表）→ `<本机凭据文件>` → `/opt/data/.*key` 文件；`.env.bak*` 里常存着早就不用的老 key（实测翻出来的 `SILICONFLOW_API_KEY` 调 `/v1/models` 返 401 `Token is invalid`），不能直接当可用发。发之前用 `Authorization: Bearer <key>` 打一次该平台的 `/v1/models` 或 `/user/info`，200 才发；401/失效就直说失效，并当场给出能用的替代（自建兼容入口，或另一把验过的 key）。同一家平台可能有多把 key（如方舟有新老两把、语音与方舟是两回事），先分清他要的是哪类/哪个用途，交付时写明这把是什么、另一个是什么。

## 坑

- **坑：容器 CPU 超过 100%、内存莫名涨，先找泄漏的无头浏览器。** 一个跑了几小时没人收的 headless Chrome，它的 GPU 子进程会空转在 ~90% CPU；docker healthcheck 完全不看这个，所以服务一直 healthy、用户只觉得“卡”。现象与处置：

  ```bash
  ps -eo pid,pcpu,etime,args --sort=-pcpu | grep '[c]hrome-linux64/chrome' | head
  # --headless 且不带 --type= 的是父进程；杀掉父进程，子进程树一起走
  kill <父pid>
  ```

  实测收益量级：132% → 24% CPU、1.7G → 1.0G 内存。**修完不要就收工**：打一个清道夫定时任务（每 30 分钟）收掉运行超过 3 小时的无头浏览器父进程，顺手清一周前的缓存目录，**干活才输出、干净时静默**。另一个典型泄漏源是同一个子代理自造的多份 chrome profile（每份几百 MB），一并靠 mtime 清。

  **根因短期改不掉时，给容器加硬帽 + 带迟滞的守卫**：`docker update --memory=3g --memory-swap=4g --cpus=2 <容器>` 先把泄漏锁在单容器内、打不穿宿主；再配一个守卫脚本——**连续 N 次（不是一次）读到超阈值才重启**（单次抖动和业务高峰不算），并留一个 **disable flag**（flag 存在就跳过），避免误杀。内存从 cgroup `memory.current` / `memory.usage_in_bytes` 读，别解析 `docker stats` 的输出。实测一次 chromium 泄漏把 7.5G 宿主内存吃到只剩几百 Mi、swap 打满、load 40+，硬帽把损失限定在单容器。

- **坑：容器内自建服务某天突然消失、日志末尾仍是正常健康检查、没有 traceback。** 先看 `free -m`：swap 打满、可用内存只剩几百 MB 就是容器 OOM，内核静默杀了进程；`pidfile` 还会残留着旧 PID，`kill -0` 才看得出真死了。拉起后**必须补看守**（cron 探活，见上「看门狗模式」），不然换个内存高峰又挂一次，而且用户只会看到客户端「服务暂时不可用」。
- **坑：按模式杀进程时把自己杀了（`pkill -f <pattern>` 会）。** `pkill -f` 匹配整条命令行，而你执行这条命令的 shell 命令行里就含那个 pattern，于是连自己一起杀——表现是命令突然被 SIGTERM 中断、退出码 -15，看着像服务崩了。**方括号写法对 `pkill -f` 是有效的**（实测）：`pkill -f fetch_commons.py` 自杀（-15），`pkill -f "[f]etch_commons"` 干净返回，因为正则 `[f]etch_commons` 匹配别处进程里的 `fetch_commons`，而自己的 cmdline 里是带括号的字面 `[f]etch`、不含 `fetch_commons`。更好的选择是 `pkill -x <comm>`（精确进程名，`-f` 都不给）。不要用 `ps | grep <pattern> | awk | xargs kill`（pipeline 的 grep cmdline 也含 pattern，同样自杀）；必须过滤时先打印候选 PID 人工看一眼，再排除 `$$`/`$PPID` 后逐个杀；能交给监督进程的就 `s6-svc -r <服务目录>`。
- **坑：拿“端口能连”当“服务可用”。** 控制 API 活着不代表业务在跑；反过来业务进程活着也可能没监听。判活要同时看**端口 + 一个真实业务指标在动**。
- **坑：单连接测一次就断定下不了。** 限速往往按连接算，先测再换直链再并行；反过来也别在拿到直链后还继续用慢路径。
- **坑：常驻采集器的库会以「行数看着正常、文件体积失控」的方式膨胀。** 别一上来就 DELETE：先按页归因（`dbstat`）问是哪张表、再按小时数轮次抓频率回归、最后才动保留策略；只删行不 VACUUM 不会让文件变小。完整配方（归因 SQL、两层保留、备份/VACUUM/验数、境外源 RSS 兜底）见 `social-content-opportunity-research` 的 `references/collection-pipeline-ops.md`，不要在这里再写一份。
- **坑：把 token/订阅地址打进日志或汇报。** 包含它做过的 curl 输出、错误信息、`ps` 输出都可能带出来。要留证据就抽元数据（状态码、字节数、节点数），不要贴正文。
- **坑：Python 服务的事件日志既写文件又刷 journald，是 logger 的 `propagate` 没关。** 子 logger 加了 FileHandler 后默认仍把记录传给 root logger，systemd journal 跟着灌满心跳类高频事件（实测设备看门狗心跳 5 分钟 63 条）。给该 logger 设 `propagate = False`，事件照写文件、不进 journal。改前备份源文件，改后 `py_compile` + 重启服务，再用 `journalctl -u <svc> --since <t> | grep -c '<事件>'` 验归零、`tail` 文件日志确认功能没坏——只压日志、不动业务。

- **坑：复用第三方镜像自带的 HEALTHCHECK，容器会永久 unhealthy，服务其实好好的。** 基础镜像的 healthcheck 往往探它自己的业务路径（如 `/api/sidecar-health`），你只用它的 nginx 跑自己的静态面板时那条路径根本不存在，于是 failing streak 一路涨、`docker ps` 显示 unhealthy，容易被当成真故障去反复重建。重建容器时用 `--health-cmd "wget -qO- http://127.0.0.1:8080/healthz >/dev/null 2>&1 || exit 1" --health-interval 30s --health-retries 3` 覆盖成自己的探活路径，并把这两行写回 deploy 脚本，别只手工跑一遍。
- **坑：`--read-only` + 非 root 用户（`user=appuser`）的镜像，nginx 一启动就报 Read-only file system 或 Permission denied 并退出。** 除了 `/tmp`，还要给 nginx 的日志目录挂可写 tmpfs，且必须放开权限位——tmpfs 默认 root:root 0755，非 root 进程照样写不进：`--tmpfs /var/lib/nginx/logs:rw,size=1m,mode=1777`（只写 `size=1m` 不够，会从 30 变成 13）。修完看 `docker logs` 确认没有 alert 行、`curl 127.0.0.1:<port>/healthz` 返回 ok、容器显示 healthy，三样齐了才算好。

## 参考

**装桌面 GUI 程序（PyQt/PySide/tkinter，用户说「解压双击就能用」那种）**：容器没 sudo、没有 libGL，`apt-get download` 也报 locate 失败。做法是 uv 换 Python 版本绕开没 wheel 的新解释器、直接从 deb.debian.org 池子抓 libglvnd 的 deb 解到程序目录 `syslibs/` 并 `LD_LIBRARY_PATH` 指过去，用 `QT_QPA_PLATFORM=offscreen` + `timeout` 验（rc=124 才算起得来）。装完必须提醒用户：服务器无屏，GUI 点不了，要就给网页入口或由我跑 CLI。完整配方见 `references/headless-gui-app-no-root.md`。

把无 root 的 Linux 主机加入 Tailscale 供远程 SSH（静态 tarball + userspace-networking、自定义 socket 坑、控制台一次性 key 授权、SSH 入站限制）见 `references/tailscale-no-root-enrollment.md`。

把一个订阅地址变成可用代理的完整步骤（UA 选择、硬化、节点计数、出口 IP 验证、热重载）见 `references/proxy-subscription-to-client.md`。

在这台机器上把多个自建服务收进一个 80 入口（门户页、路径前缀反代、绝对路径资源白屏、容器侧探测被代理污染）见 `nginx-service-gateway` 技能。
