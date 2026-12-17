# 从应用商店 registry 批量装应用

用户甩一批应用名要“都装上”、明确不走商店 UI 时，从掌机本地的 appstore registry 直接取 .deb 装。registry 缓存了全部应用的下载元数据，可脚本化、比点商店快。

## 定位 registry
- 先 `find /home/admin/.cache -iname 'registry*.json'` 找当前文件，**不要写死路径**：registry 目录名带版本/备份后缀（如 `.appstore.bak2/`），会随商店版本变动，旧路径随时失效。
- 目标应用列表在 `json.load(f)["full"]["apps"]`，一个列表，每条即一个应用。

## 定位目标应用：用 share_code，不用标题
- 按 `share_code`（4 字母稳定码）匹配，别按展示名或 `title`——两者经常不一致（“日历”的内部 `title` 是 `Calendar`，“仙剑 1”是 `仙剑1· Zero`），按用户给的中文名匹配必漏。
- share_code 也要在 registry 里查证存在，**不要凭名字猜**（猜的一批里大半是错的）。先把用户清单逐个映射到 share_code，映射不上的当场报“没找到”，别硬塞近似的。
- 数量按用户清单逐项数，别凭“大约 N 个”下结论；同一系列的不同名字（如 Z-Pet 与 Zerogotchi）要分开计。

## 下载元数据字段
- 正确字段是 `download.url` + `download.package`（.deb 文件名）+ `sha256`（包哈希），**不是**想当然的 `pkg`/`dl`/顶层 `sha256`。先 `json.dumps(app, indent=2)` 打一个样本看清结构再写解析。
- 版本字段用于比对：已装同版本跳过，旧版本走升级。

## 大 registry 不要拉回本地
- registry 文件很大，经两跳 SSH（容器→Mac→掌机）拉回本地会传输超时。**在掌机本地用 Python 解析，只把目标应用的 share_code/title/version/download/sha256 打印回传**，数据大头留在设备上。

## 传输脚本与清单
- 脚本和大清单写成文件传输，别在多层 ssh 命令里内联大段脚本或嵌套引号——外层 heredoc 接管道时只回显脚本文本、不执行（见主 SKILL「远程命令与装包」）。固定模式：本地写脚本 → scp 到 Mac → `ssh mac 'bash /tmp/x.sh'`。

## 批量安装脚本（状态文件驱动，后台跑）
一个脚本跑完整批，不要每个包新建一次 SSH 握手（掌机握手按分钟计）。每个应用依次：
1. 下 .deb 到 `/home/admin/.cache/<缓存目录>`（放 `/home/admin/`，**别放掌机 `/tmp`**——tmpfs 只有约 177M，会 `No space left on device`），失败重试。
2. `sha256sum -c` 校验，不符就重下、别装坏包。
3. 比对已装版本：同版本跳过、旧版本升级。
4. 非交互装依赖（`DEBIAN_FRONTEND=noninteractive`）+ `dpkg -i`／升级。
5. 每条结果（OK/SKIP/FAIL）追加写状态文件 + 日志，末尾写 `DONE` 标记。

依赖解法的坑（实测）：
- 本地 .deb 直接交给 apt 解依赖：`sudo -n apt-get install -y --no-install-recommends /path/x.deb`，失败再 `dpkg -i` + `apt-get install -f -y --no-install-recommends` 兜底。**别用正则从 Depends 字段抽包名拼 `apt-get install`**——会把版本号（`2.38`、`3.9`）当包名、apt 找不到包整条命令失败，还会连带拉一堆无关大包。
- 脚本首项装完就卡住（如第一项 qigua OK，其余全无）时先看日志最后几行：apt 拉依赖时倒在某源上（典型是 198.18.0.x fake-ip 残留，见主 SKILL「远程命令与装包」），修源后只需补装剩余项。
- 中途被打断的批次：读状态文件（可能只有 `TOTAL=N` + 前几行）+ 逐包 `dpkg-query -W -f='${Version}' <pkg>` 核实际已装，只补没装的；用户后来明确让删除的包（如 zerotube）跳过不重装。别整批从头重跑，也别把 `TOTAL=N` 当成装完。

启动：`setsid nohup bash <脚本> >run.out 2>&1 < /dev/null &`（在 Mac 侧 SSH 命令里），脚本自包含、断连不影响。另开 `terminal(background=true, notify=true)` 盯状态文件出现 `DONE` 再读汇总，别前台 sleep 轮询（见主 SKILL「交付纪律」）。

## 启动后先验身份和进程，别信 STARTED
- 多级跳板（容器→Mac→掌机）里 `setsid nohup ... &` 回的 `STARTED pid=...` 只证明**某台机器**起了进程，不证明是掌机：嵌套引号或变量展开失败时命令会在 Mac/容器本地执行，照样回 STARTED 和 pid。
- 远程脚本第一行先把身份落进日志：`hostname; uname -m; whoami; . /etc/os-release; echo $PRETTY_NAME`。**核对身份符合掌机再信任何输出**：aarch64 + Debian trixie + admin 才是真掌机；冒出 x86_64/amd64、容器 hostname 或别的用户名就是跑错机器，立刻停手，别报"在装"。
- 启动后隔一小会儿在**目标掌机上** `pgrep -af <脚本名>` 确认进程真在。查不到 + 状态文件空 + `dpkg -l` 里目标包一个都没有，就是根本没装上，别守着 DONE 标记空等。
- 跟用户报"后台在装"之前，身份和进程两项都要核实；否则报的是幻影进度，等用户追问才发现整批没落地，比慢一步更伤。

## 收尾核对
- 读状态文件逐项报“装了/跳过/失败”，失败的单独列原因。
- `dpkg -l | grep '^iU'` 应为空；`systemctl --user restart APPLaunch.service` 让新图标出现；清掉缓存的大 .deb。
- 别把“脚本启动成功”当成“装完了”——必须读到结束标记 + 逐项状态才算完成。
