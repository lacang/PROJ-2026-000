---
name: hermes-runtime-diagnostics
description: "Use when Hermes itself misbehaves — config, model, 429/400."
version: 1.4.0
license: MIT
metadata:
  hermes:
    tags: [hermes, diagnostics, rate-limit, config, model-routing]
    related_skills: [audit-report-evidence-discipline]
---

# Hermes 运行时诊断（诊断自己这个实例）

## When to Use（何时用）

- 用户报告 429 / TPM limit reached / 400 模型名错误 / 回答与预期模型不符
- 要盘清“现在到底用什么 provider、什么模型、哪份配置在生效”
- 要审计能力边界、配置残留、备份与日志现状
- 磁盘占用过高（>85%）或用户要求腾出若干 GB 可用空间

## 始终生效的规则

- **全程简体中文**汇报（结论、报告、错误解释）。代码、命令、配置键、模型 ID、路径、协议名保留原文，不翻译。
- **只读优先**。诊断阶段不改配置、不重启。先拿到证据链，再谈改什么。
- **判定某个配置“生效了没有”，必须去运行时找消费点。** 写入（文件或 DB 里真有值）、展示（CLI 或看板把它显示出来）、注释（源码注释声称会传这个参数）三者都不算证据。唯一判据：grep 到运行时读取该字段并据此设值的代码。对模型路由、委派、任何 per-task 覆盖一律适用；步骤 7 的「写入配置 ≠ 配置生效」是这条的 narrower case。
- 凭据永远不出现在回答、报告、日志里；只引用 `key_env` 名字，不打印值。写检查命令时主动在管道里加 `sed -E 's/(KEY|TOKEN|SECRET)=.*/\1=***/'`。

## 步骤 1：定位真实数据目录，不要假设 `~`

```bash
env | grep -E 'HERMES_HOME|HERMES_REAL_HOME'
```

`HERMES_HOME`（常见 `/opt/data`）才是数据根。配置是 `$HERMES_HOME/config.yaml`。

**坑**：容器里 `HOME` 可能被设成 `$HERMES_HOME/home`，此时写 `~/config.yaml` 会落进一个没有任何进程读取的路人文件——你会以为改生效了，实际什么都没发生。任何配置读写前先 `echo $HERMES_HOME`。

**坑（凭据/配置“查不到”时先查挂载范围）**：用户说“我明明在这台服务器上配过/授权过”，而容器内确实空空如也时，不要先下“他没配”的结论——容器只挂载了指定目录，宿主机 `~/.config/gh`、`~/.ssh`、`~/.git-credentials` 全在挂载点之外，**在容器里就是不存在**。先确认范围再下结论：

```bash
findmnt -T $HERMES_HOME -o TARGET,SOURCE    # 容器内 /opt/data ↔ 宿主机哪个目录
ls -d $HOME/.config/gh $HOME/.ssh $HOME/.netrc 2>/dev/null || echo "容器内确实没有"
```

处方是“在容器内单独授权”或“由用户在宿主机把凭据写到挂载点内”，而不是去找一个不存在的文件。

## 步骤 2：读“生效配置”，不要读全文

`config.yaml` 通常是两千行以上的注释模板，有效行只有一两百行：

```bash
sed -E 's/[[:space:]]*#.*$//' $HERMES_HOME/config.yaml | grep -vE '^[[:space:]]*$' | nl -ba
grep -n '^[a-zA-Z_][a-zA-Z0-9_]*:' $HERMES_HOME/config.yaml   # 顶层键索引
```

**坑**：venv 里未必有 PyYAML，`import yaml` 可能直接 ModuleNotFoundError。别在诊断链路上依赖 `yaml.safe_load`；注释剥离法零依赖，而且保留行号便于写进报告。

## 步骤 3：核对 provider/model 的四条链路

四条会不一致，必须分开看：

1. 进程环境：`env | grep -iE 'HERMES_PROVIDER|runtime_provider|default_model'`
2. 配置文件：`model.provider` / `model.default` / `model.base_url` / `providers.<name>` / `runtime_provider` / `default_model`
3. 会话运行时（`$HERMES_HOME/state.db`）：`sessions.model`、`sessions.model_config`、`sessions.billing_provider`、`session_model_usage`
4. 会话级 `/model` 钉住（`gateway_routing` 表）：`entry_json.model_override` —— `/model` 的唯一落盘处；为 `null` 即“没有钉住”

**坑（最常见的 400 根因：`model.default` 与 `model.provider` 互相矛盾）**：provider / base_url 已指向新服务商，`model.default` 还留着旧模型名。请求带着旧模型名打到新端点，返回 `400 The supported API model names are X, Y, but you passed Z`。

判定顺序，缺一步就会误判成“会话钉住”：

1. 剥注释看 `model.default` 与 `model.provider` 是否同源。`gateway/run.py:2876 _resolve_gateway_model()` 只读 `model.default`（docstring 明写 *config.yaml (single source of truth)*）。
2. 顶层 `runtime_provider` / `default_model` 是**写入方，不是读取方**。它们显示新值而 `model.default` 还是旧值时，以 `model.default` 为准——那两个顶层键有值也不代表生效。
3. 怀疑会话钉住时，查 `gateway_routing.entry_json.model_override`（`gateway/session.py:1178`）。全为 `null` 就说明没有钉住，**不能拿 `sessions.model` 当证据**——它只是历史记录，不驱动请求。
4. 用备份做时间序列 diff，定位“哪一刻开始矛盾”：

```bash
for f in $HERMES_HOME/config.yaml $HERMES_HOME/config.yaml.bak* $HERMES_HOME/config.yaml.pre-fix*; do
  printf '%-52s %s\n' "$f" "$(stat -c %y "$f" | cut -d. -f1)"
  sed -E 's/[[:space:]]*#.*$//' "$f" | grep -vE '^[[:space:]]*$' | grep -E '^  (default|provider|base_url):'
done
```

处置：改 `model.default`。**`/new` 对此无效**——`/new` 只换 session_id，模型仍从 `config.model.default` 读。

**坑**：`/model` 是聊天里的斜杠命令，不是 shell 命令。在 terminal 里执行 `/model xxx` 只会得到 `/model: No such file or directory`，别因此判定“Hermes 不支持切换模型”。

### 切换 provider/model 后：用一次性探针验实际路由

配置能 `hermes config get` 回显，不等于请求真走了新模型。改完用新进程跑一次探针，读回实际路由：

```bash
hermes -z "只回复两个字：收到" --usage-file <usage路径>
python3 -c "import json;d=json.load(open('<usage路径>'));print(d.get('provider'),d.get('model'),d.get('status'))"
```

- 只想临时覆盖某次调用用 `--provider <名字>`；验证通过前别改默认配置。
- **usage 的 provider/model 标签和 `model.default` 对不上，先别判切换失败**：内部路由会把它标成另一个名字（如配置写 `deepseek-chat`，usage 显示 `provider=ark` / `model=deepseek-flash`）。去 `auth.json` 看该 provider 凭据的 `base_url`——指向目标服务商官方端点就是切对了，标签只是内部路由名。凭据值一律不回显。
- 探针是独立新进程、重新读配置，拿它的 usage 作判据；不要拿当前正在跑的会话的反应当验证结果。

## 步骤 4：日志取证，别从字段名推测参数

```bash
grep -aiE '429|400|RateLimit|BadRequest' $HERMES_HOME/logs/errors.log | tail -30
grep -aoE 'model=[^ ]+' $HERMES_HOME/logs/agent.log | sort | uniq -c | sort -rn | head
```

日志行本身带齐了证据：`provider=`、`base_url=`、`model=`、`attempt N/M`、`Retrying API call in Xs`、`msgs=`、`tokens=~N`。

**把 `attempt N/M` 和实际等待秒数当作重试上限与退避算法的证据**。凭字段名猜“基础时间 × 指数”这类公式，写进报告就是假证据——用户会拿它去改生产。

## 步骤 5：429 的处置顺序

1. **先问“是不是这个档位的额度本身不够”**，再谈自己的用法。429 是提供方在说“你超了我的线”，而那条线是它自己的产品规格。判定方法：把**每次请求的平均 token**（账单 tokens ÷ 请求次数）和该档位的 TPM 放在一起看；再做一个换 provider 的对照——同量负载换一家同类服务立刻不再复现，就说明约束在供给方。
   **把这类 429 归因成“我们的上下文膨胀”是错的归因。** 上下文体积影响的是成本和延迟，不代表它是这个 429 的根因；先查额度，再谈压缩。
2. 重试次数与间隔——用日志确认几次、是否指数，而不是读配置猜。实测日志形如 `attempt 1/3`→`3/3`、`Retrying API call in 2.58s`→`5.94s`；生效配置里**没有** `api_max_retries` / `retry_backoff_base` / `retry_backoff_exponent` 这些键，把它们的建议值写进报告就是编造
3. 是否同一个 run 在反复撞——区分“一个会话反复失败”与“多用户并发”

降本只做三件事：压缩/裁剪上下文、减少无效重试、同 provider 内换模型或加 `fallback_providers`。**不用更激进的重试对抗限流**。

**但若对照实验显示“同负载换 provider 就不再 429”，首选处置是换 provider，不是压缩上下文。** 这时压缩只是在给一份不够格的套餐让路，代价是砍掉自己真正需要的工作上下文。

## 步骤 6：一次跑完的快照

`scripts/hermes_self_snapshot.sh` 把步骤 1–4 打包成只读探针（含配置备份时间序列 diff、`gateway_routing` 钉住状态），直接跑：

```bash
bash scripts/hermes_self_snapshot.sh 30
```

输出：版本、数据目录、生效配置、provider/model 环境、近期 429/400、按模型聚合的用量与成本。

## 步骤 7：重启与“配置生效”判据

**配置写进文件 ≠ 运行中的进程用了它。** 一部分配置每轮重读，另一部分是进程内缓存（`lru_cache`），改了必须重启才生效——典型是界面语言 `display.language`（`agent/i18n.py` 的 `_config_language_cached` 按 profile home 缓存）。

判断某个配置需不需要重启，查它是不是被缓存了：

```bash
rg -n 'lru_cache' -A3 <负责读该配置的模块>   # 命中就是进程内缓存，需重启
```

**hooks 是这套规则里最容易误判的一类。** `hooks.pre_tool_call` 是数组，可以挂多个 `{matcher, command, timeout}` 按工具分流（如 `terminal` 走危险命令拦截、`write_file|patch` 走覆盖前快照），改完必须重载进程才对**新增**的钩子生效；更坑的是**已经卸掉的旧钩子仍会在内存里继续拦**——`hermes config set hooks.pre_tool_call '[]'` 后旧钩子还是生效，你不能据此判断“钩子已关”。

由此推出一条硬规矩：**写归档/拦截类钩子脚本时，正文不要出现它要拦的字面量。** 脚本里写 `rm -rf /` 当正则会把钩子自己拦下来（同一份正文既是被拦截对象又是规则），改写成 `grep -E 'rm[[:space:]]+-[a-z]*[rf]'` 这类模式匹配，让触发词不出现在可执行正文里。同类问题也适用于受管的 shell 脚本。

### 重启（docker + s6 布局）

```bash
# 错：gateway.pid 是 JSON，不是数字
kill -TERM $(cat $HERMES_HOME/gateway.pid)      # → arguments must be process or job IDs

# 对：解析出 pid
P=$(python3 -c "import json;print(json.load(open('$HERMES_HOME/gateway.pid'))['pid'])")
kill -TERM "$P"
```

**坑（会咬人）**：上面那条错误写法里，`kill` 失败了但后面的 `&& echo "已发送"` 照样执行——日志写着“已发送 SIGTERM”，网关一动没动。**发信号前后都要打印 `PID=$P` 并确认它是纯数字**，别信 `&&` 的返回值。

**坑（会杀掉自己）**：`for p in $(ps -eo pid,cmd | grep -E "[c]hrom|harness"); do kill $p; done` 这类写法会把**当前 shell 自己**也匹配进去——命令行里那串 pattern 本身就出现在自己的 cmdline 里，于是 `kill` 打到自己头上，回合直接以 SIGTERM 结束，用户看到的是"AI 突然没声了"。安全姿势：

```bash
pgrep -f '<精确特征>' | grep -vx "$$" | while read p; do [ "$p" = "$PPID" ] || kill "$p"; done
```

先把候选 PID 打出来人工看一眼，再单独发 kill；宁可多一个回合，也不要一发把自己带走。同理，清理旧进程前确认它不是 `gateway run` 的父级或祖先。

s6 监督下 `SIGTERM` 即足够：进程退出后 supervisor 自动拉起，实测从发信号到新进程就绪约 **2 秒**，会话与上下文全在 `state.db`，不丢。

### 你就在这个进程里：重启会揭掉当前回合

agent 跑在网关进程内部，**当场 `kill` 会把自己的回合一起杀掉，用户收不到任何回复**（包括你准备用来解释重启的那句话）。所以：

1. 用 `terminal(background=true)` 起一个 `sleep 15–25; kill -TERM <pid>`，让本轮回复先送达、落盘，再重启。
2. 不要在命令里包 `nohup` / `setsid` / `&` 自己做后台——工具会拒这条命令并要求改用 `background=true` 托管。
3. pid 必须**当场从 `gateway.pid` 解析**（见上），不要从一个旧会话里拄来的数字。
4. 重启后主动核对 PID/启动时间/`gateway-starts.log`，并把证据贴给用户；**不要反过来问用户“现在正常了吗”**——他看不到进程。

### “到底重启成功没有”的判据

**不是“有没有感觉到卡顿”**——2 秒的无感切换是设计目标，不是没执行。只看三个硬指标：

```bash
ps -eo pid,lstart,cmd | grep '[g]ateway run'                     # PID 与启动时间必须变
python3 -c "import json;print(json.load(open('$HERMES_HOME/gateway.pid'))['pid'])"
tail -2 $HERMES_HOME/gateway-starts.log                          # 应多一行时间戳
```

**坑：`hermes gateway restart --yes --detach` 可能不换 PID**（这个 s6 部署上实测加了 `--detach` 网关纹丝不动，PID/generation/epoch 全没变）。要真正重启用不带 `--detach` 的 `hermes gateway restart --yes`，再用上面三连判据确认 PID 变了、epoch 递增、微信重新握手（`gateway status` 里平台 `updated_at` 更新）。别因为命令返回 0 就以为重启成功——**永远以 PID/启动时间为准，不以退出码为准**。

### 改语言（需要重启的那类配置）

```bash
backup=$HERMES_HOME/config.yaml.bak.lang-$(date +%Y%m%d-%H%M%S); cp -p $HERMES_HOME/config.yaml "$backup"
hermes config set display.language zh        # 合法值：en/zh/zh-hant/ja/ko/... ，见 locales/
```

验证要**在运行中的进程里**验，不能只看配置文件：拿网关自己的文案 key 解析一遍（`gateway.errors.rate_limited` → 中文即生效）。改完不重启的话，agent 的回复已经是中文，但网关自己生成的报错/后台任务通知仍是旧语言——用户会以为“没改成”。

## 步骤 8：让浏览器工具走本机代理

本机有代理（如 mihomo 监听 `127.0.0.1:7890`）时，`terminal` 里 `curl`/`requests` 走代理能通，但 `browser_exec` 启动的 Chromium 默认不带代理，就会表现为“终端能开、浏览器打不开”。

修法是在 `config.yaml` 的 `browser:` 段加启动参数（该键已被 `browser_launcher.py` 读取并追加到每次启动）：

```yaml
browser:
  inactivity_timeout: 120
  chromium_args: ["--proxy-server=http://127.0.0.1:7890",
                  "--proxy-bypass-list=127.0.0.1;localhost;内网IP"]
```

- **bypass list 必须带内网与本机地址**，否则访问自己的看板/网关也会绕出国再回来（慢，且可能被代理节点拒绝）。
- 改完校验：`hermes config get browser.chromium_args` 能回显数组即为合法（venv 未必有 PyYAML，别指望 `yaml.safe_load`）。
- **需重启网关才生效**（配置在进程启动时读入，见步骤 7 的缓存判定）。重启用步骤 7 的 `background=true` + `sleep` 写法，别把当前回合一起杀掉。
- 生效判据（浏览器里跑，不是猜）：打开 `https://api.ipify.org` 看出口 IP 是否变成代理节点；再开一个平常打不开的境外站看能否渲染出正文。两项都对才算成。
- 重启前先备份：`cp -p $HERMES_HOME/config.yaml $HERMES_HOME/config.yaml.bak.browser-proxy-$(date +%Y%m%d-%H%M%S)`。

## 步骤 9：Web 控制台登不上 / 手机端没有入口

Hermes 自带一个 Web 控制台（容器内常见 `9119`，`dashboard --host 0.0.0.0 --port 9119`），是手机/浏览器上唯一能看会话、跑对话的入口。它有两个典型死法：

**死法一：basic auth 只配了用户名、没配密码。** 环境里只有 `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`（如 `admin`），没有对应 password。认证插件判定"没有密码 = 不需要认证"而跳过校验，但页面本身仍然要求登录 → **所有人一律 401，包括用户自己**，输什么都没用。

```bash
printenv | grep -i HERMES_DASHBOARD | sed 's/=.*/=<设置>/'    # 有 USERNAME 而无 PASSWORD 就是它
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' http://127.0.0.1:9119/   # 302 到 /login = 服务活着、被门挡住
```

修法：补一个随机强密码（config 的 dashboard basic_auth，或容器 env），然后**只重启 dashboard 进程**——它是 s6 下的独立服务，不必停网关，微信通道不受影响。改前备份 config，密码只落 600 文件、不进日志与报告。

**死法三：nginx 返 502、容器内 9119 也连不上 = dashboard 进程已经不在。** 不要先猜 nginx 或安全组，按序查：

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9119/          # 000 = 进程没了
s6-svstat /run/service/dashboard                                        # down (signal SIGTERM) … normally up
```

`normally up` + 长时间 down 说明它被杀过且 supervisor 没拉回来（早期会话里 `s6-svc -d`、手动重启、OOM 都会留这个现场）。修法有一条关键差别：

- `s6-svc -r /run/service/dashboard` 在这种“常年 down”的槽位上**可能完全无效**（返回 0，svstat 时间戳不变），别因为退出码是 0 就以为拉起了。
- `s6-svc -u /run/service/dashboard` 才是把它从 down 状态拉起来的那个；起来后还需 10–20 秒才 bind 端口，期间 curl 仍是 000，别急着判定失败。
- **`s6-svc` 没有 `-v`**，加 `-v` 直接 usage error（rc=100），看起来像“命令失败”。
- 容器内 `s6-svc` / `s6-svstat` 不在 PATH，`docker exec` 要用全路径 `/command/s6-svc`。

判据三连：`s6-svstat` 显示 `up (pid …)`、容器内 `curl 127.0.0.1:9119` 返 302、公网 `/hermes/` 返 302 到登录页。要证明“能聊”还要真登一次再取会话列表：

```bash
PW=$(cat <本机凭据文件>)
printf '{"provider":"basic","username":"admin","password":"%s","next":"/hermes/"}' "$PW" | \
  curl -s -c c.txt -X POST -H 'Content-Type: application/json' --data @- \
  http://<服务器IP>/hermes/auth/password-login       # {"ok":true,...}
curl -s -b c.txt -o /dev/null -w '%{http_code}\n' http://<服务器IP>/hermes/chat   # 200
```

**登录接口是 JSON 且必须带 `provider` 字段**（`{"provider":"basic","username",…,"password":…}`），urlencoded 提交一律 422 —— 这是“密码明明对却登不进去”的常见误判点。

**死法二：没人盯着。** 控制台挂了不产生任何日志噪音，用户不主动打开就永远不知道。给它挂探活（写法见 rootless-service-ops 的看门狗节），判据是 **200/302/401/403 都算活**（40x 说明服务在、只是要认证），只有连接失败与 5xx 才算死。

**外网可达**：控制台通常只绑 `127.0.0.1:9119`。要给手机用别急着新开端口——云安全组往往只放行 80/443 等少数端口。优先在已开放的 nginx 上加反代 location（记得支持 WebSocket 与子路径），改前备份 `/etc/nginx`、`nginx -t` 过了才 reload，失败立即回滚。

```nginx
location /hermes/ {
    proxy_pass http://127.0.0.1:9119/;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $http_connection;
    proxy_set_header X-Forwarded-Prefix /hermes;
    proxy_buffering off;          # 不关就是“整段生成完才一次性冒出来”
    proxy_read_timeout 3600s;
    client_max_body_size 64m;
}
```

**手机端产品选型：不要换体系。** 用户问“手机端用哪个更好 / 市场上有什么”时，先认清一件事——市面上的手机客户端（Claude 官方 App、Happy Coder、T3 Code、Paradev、amux、QuickTUI、DSH Mobile、dsh-pocket 等）**全部绑定 Claude Code / Codex / DeepSeek Harness 这类特定 harness**，没有为 Hermes 做的。

它们实际只干四件事：WebSocket 全透传（流式输出实时滚）、会话列表 + 断线重连、审批按钮、窄屏适配。**前三件自建反代已经等价**（上面那段配置），第四件取决于界面自带的响应式布局。

所以结论是固定的：**换客户端 = 连整个 agent 体系一起换，已有的能力全部重做。** 正确做法是把自家 dashboard 反代出去 + 手机“添加到主屏幕”。评判依据：反代层看四行头是否齐；端到端要真开一个会流式输出的会话，看字是不是边生成边出现。

**“免密登录”先查再改——它通常已经内置。** 控制台发的是两个 cookie：`hermes_session_at`（访问令牌，短）+ `hermes_session_rt`（刷新令牌，`_RT_MAX_AGE = 30 天`，每次使用自动轮换续期）。也就是说**登录一次就长期免密**，连续一个月不打开才会再问一次。

```bash
grep -n 'MAX_AGE' /opt/hermes/hermes_cli/dashboard_auth/cookies.py   # 确认 TTL 真值，别猜
```

所以正确交付是告诉他两件事：在哪一步登一次（Safari 打开 → 登录 → 分享 → 添加到主屏幕），以及**哪两个动作会破坏它**（无痕浏览、清除网站数据——两者都会清 cookie，表现为“每次都要密码”）。用户报“每次都要密码”时先问这两项，不要动代码。

### 另一条手机入口：直接打 `/v1` API（不经过 dashboard）

dashboard 要登录、要 cookie、要 WebSocket；只想要「一句话派活」时，Hermes 自带的 OpenAI 兼容 API 更轻，也更适合做成单页 PWA：

```bash
K=$(grep -E '^API_SERVER_KEY=' $HERMES_HOME/.env | cut -d= -f2)
curl -s -H "Authorization: Bearer $K" http://127.0.0.1:8642/v1/models          # id 是 hermes-agent
curl -s -H "Authorization: Bearer $K" -H 'Content-Type: application/json' \
  -d '{"model":"hermes-agent","messages":[{"role":"user","content":"在吗"}]}' \
  http://127.0.0.1:8642/v1/chat/completions
```

四条硬事实（都实测过，别临场再试）：

1. **模型名写 `hermes-agent`**，不是 `deepseek-flash` 之类底层模型——这里选的是「本 agent」，不是 provider。
2. **每次调用是一个完整 agent 回合**：`usage.prompt_tokens` 一万四级（带系统提示与记忆），能真的调工具、改配置、拉服务。要按「派活」对待，不要当廉价探针；探活一律用 `/v1/models`。
3. **它只绑 `127.0.0.1:8642`，宿主机够不着。** 想给手机用走 `nginx-service-gateway` 的 relay 方案 + nginx 注入 `Authorization`，页面里绝不出现 key。
4. **API 侧的回合和聊天侧共用同一套记忆与工具**，所以它会把「顺手发现的问题」也修掉；这不是串味，是同一个 agent。反过来说：要只读就明说只读。

## 步骤 10：多模态看模型，不看入口

"换成网页版就能发图/发语音"只对一半：

- **能传 ≠ 能读。** 附件能不能被理解取决于**当前模型有没有视觉能力**。纯文本模型收到图只是一个文件，读不出内容。别把"入口升级"当"能力升级"报给用户。
- **判据只有一个：`GET /v1/models` 里的 `input_modalities`。**

```bash
curl -s https://<base_url>/v1/models -H "Authorization: Bearer $KEY" \
  | python3 -c "import sys,json;[print(m['id'],m.get('input_modalities')) for m in json.load(sys.stdin)['data']]"
```

  `["text","image"]` 才是能读图。**不要凭模型名、凭印象、凭"它家没有视觉模型"这种外部记忆下结论**——同一个家族里常有某个档位支持、某个档位不支持，而且会随版本变。曾经因为凭印象断言"主模型是纯文本"，用户一句反问才去查文档，结果 `input_modalities` 明写着 `image`。**凡是断言模型能力（视觉、推理强度、上下文长度），先查这个接口，再开口。**
- **语音是另一条路**：本地转写（whisper 一类）把语音变文字再交给文本模型，对纯文本模型同样有效，且不依赖云端能力。用户已有的转写依赖可以顺带复用（复刻链路装的那套就是）。

### 图片分析（vision_analyze）超时 / 返回空正文——查 auxiliary.vision 路由

`vision_analyze` 超时把 turn 卡死，根因几乎不是工具坏了或图太大，而是 `auxiliary.vision` 走 auto-detect、回落到主对话 provider 的模型。带 thinking 的对话模型做视觉会空转：要么拖到 120s 超时，要么思考吃光 `max_tokens` 返回空正文。

判据：日志里 `Vision auto-detect: using main provider <名> (<模型>)` 紧跟着 `Auxiliary vision ... timeout` / `fallback exhausted` 就是它。

修法（配置层，不动源码）——写专用视觉 provider + 生效的 `auxiliary.vision` 块，把视觉锁到实测能读图的模型：

```yaml
providers:
  <视觉provider名>:
    base_url: <能读图的端点>/v1
    key_cmd: cat <本机凭据文件>   # key_cmd 读文件，不写明文
    model: <实测模型名>
auxiliary:
  vision:
    provider: <视觉provider名>
    model: <同一个模型名>
    timeout: 40
    reasoning_effort: none   # 关思考，否则正文被吃空
```

显式指定 provider/model/base_url 即绕过 auto-detect 回落链，不再碰主对话模型。

候选模型必须先实测：`input_modalities` 含 `image` 只是必要条件。发一张已知图 + 短问题（如"只回答歌名两个字"）+ 小 max_tokens，同时看**耗时**与**回答是否正确/非空**；返回快但正文空 = thinking 吃预算，淘汰。跨 provider 也测——别假设某家"更快"，实测有家的视觉模型 45s 超时，比原方案还慢。

验证用独立新进程 `hermes -z "用 vision_analyze 分析 <已知图片> 说出内容"`，grep `agent.log`：`vision_analyze completed (Ns)` 且秒级、`Vision auto-detect ... <对话模型>` 与 `120s timeout` 消失；连跑三次都秒级且读对才算稳。

坑：`load_config()` 按文件签名缓存，改 config.yaml 后下一轮自动热重载，不必重启网关（区别于步骤 7 的 lru_cache 键）。也别因此当场重启把当前回合掐掉。

### 微信语音转写（`.silk`）—— 别让用户重发文字

用户发来的语音会以 `[voice message could not be transcribed automatically]` + 一个 `.silk` 路径落到 `cache/documents/native-inputs/`。**正确反应是就地转写，不是让他打一遍字**。链路三条硬事实：

1. **`.silk` 不是普通音频容器，`ffmpeg -i` 直接 `Invalid data found when processing input`。** 先 `pilk.decode(src, pcm, 16000)` 解成 16k 单声道 s16le，再交给 ffmpeg 封 wav。`pilk` 不在常见依赖里，缺就 `pip install pilk`（装进跑 whisper 的那个 venv）。
2. **不要给 `faster_whisper.transcribe()` 传文件路径。** 它内部走 PyAV，版本不匹配时会抛 `TypeError: open() got an unexpected keyword argument 'metadata_errors'`，报错位置在 `faster_whisper/audio.py` 的 `decode_audio`，看着像库坏了，其实只是路径解码这条路不能用。用 `wave` 读出帧 → `np.frombuffer(..., int16).astype(np.float32)/32768` → 直接把数组传进去，完全绕开 PyAV。
3. 模型走 CPU int8（`WhisperModel(dir, device="cpu", compute_type="int8")`），6 秒语音十几秒出结果；`language="zh"` + `vad_filter=True` + `beam_size=5` 对短语音最稳。

整条链已封成 `scripts/silk_to_text.py`，直接跑：

```bash
/opt/data/apps/dycap/.venv/bin/python scripts/silk_to_text.py <silk路径>
```

**转完先复述一遍再执行。** 短语音识别常错一两个字（“语义检索”可能出来是“予以检索”），把听懂的那句写出来，让用户有机会纠正；关键指令（去哪个网站、改哪条规则）错一个字就白干。听不懂或转不出来就直说哪条没听全，不要猜着执行。

## 步骤 11：Hermes 占资源高？先拆到进程级，再谈升级

`docker stats` 显示网关 130%+ CPU、1.5 GB 内存时，**不要直接下“模型调用太多 / 上下文太大 / 该升级机器”的结论**。这个数字是容器总和，里面经常躺着**遗留的无头浏览器**：草稿箱上传、网页抓取、截图类自动化任务结束后 Chromium 没退，其中 GPU 进程在无头模式下会持续空转。

拆解姿势（容器内，进程级）：

```bash
ps -eo pid,pcpu,rss,etime,args --sort=-pcpu | head -6
```

典型现场：两三个 `chrome --type=gpu-process` 各占 20–90% CPU、运行时长与上次自动化任务吻合，而 python 主进程只有个位数——**总共 130% 里有 116% 是它**。

处置顺序：

1. **只杀父进程**（`--headless` 且不带 `--type=` 的那个），子进程随之退出。杀前后各测一次 `docker stats`，CPU 从 130% 掉到 25% 是常态，内存也跟着降几百 MB。
2. **不要用 `grep <关键词> | xargs kill`**——pattern 命中自己的 cmdline，会把当前 shell 一起杀掉（同步骤 7 的坑）。
3. **挂一个清理器**（`no_agent` cron，每 30 分钟）：无头浏览器运行超过 N 小时就收，顺带清 N 天未动的缓存目录；**无动作时保持空输出**。阈值取“3 小时”这种偏保守的值——它服务的是“任务结束后没人关”，不是“任务本身跑得久”。

回答用户的资源问题一律三段：**现在占多少（进程级拆分）→ 改完预计到多少 → 什么条件下才值得升级**。升级判据要可量化（内存长期 >6G、并发会话 ≥3、CPU 长期 >70%、批处理量翻十倍），没到就先修泄漏。租来的机器按整月付费时，算力是沉没成本，不要用“省机器时间”去换质量。

## 步骤 12：让系统自己报警——每日自检

前面的步骤都是被动的（用户抱怨了才查）。用户问“你怎么自我建设”时，正确的回答不是架构图，而是这句：**自己的日志必须变成指标，否则改进全靠人纠正，而人的注意力就是天花板。**

四类检查，不要贪多：

| 类别 | 判据 | 数据源 |
|---|---|---|
| 任务 | `enabled` 为真但 `last_status` 属 failed/delivery_failed，或 `failure_streak ≥ 2` | `$HERMES_HOME/cron/jobs.json` |
| 服务 | 连接失败或 5xx 才算死；200/302/401/403 都算活 | 各自 URL |
| 日志 | **上次检查以来的新增** ERROR / Traceback | 各 `logs/*.log` |
| 体积 | 数据库 > 阈值、磁盘 > 85% | `stat` / `statvfs` |

**坑（体积问题常常是自造的）**：诊断或故障注入时把生产 `state.db`（1.1GB 级）`cp` 到 scratch 当测试库，再叠加备份任务每份 1.1GB 的留存，几次就能把盘推到写不进去。查真实库用只读连接（`sqlite3.connect('file:/opt/data/state.db?mode=ro', uri=True)`），需要可写测试库就用空 schema 的小 fixture，绝不复制整份生产库。完整清理流程见 `references/disk-space-reclaim.md`。

四个实现要点（踩过才知道）：

1. **日志按字节偏移读增量**，不要按“今天几行”统计——没有统一时间戳格式的日志会重复计数或漏计。偏移存进 `work/selfcheck_*.json`；**文件变小说明轮转了，偏移归零**。
2. **服务探活不能只看状态码。** 根路径返 404 的服务照样活着；连接建立成功即算过，别报假死。
3. **健康时输出一行，异常时 ≤8 行**；异常同时追加进待办池并按内容去重（同一条不重复登记）。日报一旦变噪音，用户三天就屏蔽。
4. **脚本恒返回 0。** 业务失败靠文本告警；退出码非零会让 cron 再报一遍“任务崩了”，同一件事打扰两次。
5. **首次运行只记偏移，不报存量。** state 里没有该文件的记录时，把当前大小写进去然后 `continue`——否则第一次跑就把几万行历史日志当成“新增报错”，一条日报几十行，用户当天就屏蔽。
6. **探活地址要按网络命名空间选。** 容器内 `127.0.0.1` 只能探到容器自己的端口；宿主机上只听 loopback 的服务（常见于 systemd 单元），容器里 `127.0.0.1` 和 `172.18.0.1` 都探不到，一探一个假死。改用公网入口或宿主可达地址，并把 401/403/404 当活。

**上线前必须把它手动跑两遍**：第一遍建偏移，第二遍才是真实日报。只看第一遍的输出会以为脚本坏了。

**`cron/jobs.json` 的字段位置容易看错**：`kind` 在 `schedule` 里面（顶层没有 `kind`）；任务体是 `name / prompt / script / no_agent`；状态是 `last_status / last_error / last_delivery_error / failure_streak`。**先 dump 一条完整记录再写解析**，不要按猜的键名写遍历。

挂在早上（如 08:00）：夜间任务的投递失败在凌晨无人可报，早上一条汇总才有用。起步可直接拷 `scripts/self_check.py`。

### 空输出型巡检（`no_agent` + `script`）：静默是对的，静默地失败不是

「没事就别打扰我」这类巡检用 cron 的 `no_agent: true` + `script`：脚本无输出 → 调度器一条都不发 → 零 token。代价是**「查询失败」与「真的没变化」在外部看起来完全一样**，这是这个模式唯一的致命点，也是它唯一会骗人的地方。

三条必须同时做到：

1. **查不到数据必须出声。** 网络失败、接口变更、鉴权过期时输出一行告警，不要 `return {}` 后安静退出。判据是「这次巡检本身做成了没有」，与「有没有新情况」是两件不同的事，不能用同一个静默分支处理。取数函数失败时返回 `None` 而不是空字典/空列表——空容器会被下游当成「查成功、结果为零」。
2. **失败绝不写状态。** 状态文件存的是「上次确认过的事实」，查询失败时保留旧值。用空结果覆盖一次就把历史基线冲掉，此后新旧对比全部失真，而且看不出来。落盘写成 `keep = 新值 if 新值 else 旧值`。
3. **cron 的网络环境与你手跑时不同。** 代理变量、PATH 平时由交互 shell 带上，cron 里没有；国内直连境外 API 就是超时。在封装脚本里显式 `export HTTPS_PROXY=...`，别指望继承。**修好的判据不是「我手动跑通了」，而是「清空所有代理变量后跑通」**：`env -u HTTPS_PROXY -u HTTP_PROXY bash wrapper.sh`。

`cronjob_manage` 的 `script` 只接**文件路径，不接参数**（传 `x.py --quiet` 会报 `Script file not found: .../x.py --quiet`），而且路径**必须是相对 `/opt/data/scripts/` 的文件名**（如 `session_auto_retire.py`），传绝对路径会报 `Script path must be relative to /opt/data/scripts/`。开关写进一个 5 行 `.sh` 封装：`cd <dir> && export 代理 && exec /usr/bin/python3 scripts/x.py --quiet`。

验收一句话：**这个任务上次真的跑成了吗？** 如果答案只能靠「用户最近没抱怨」推断，说明告警没做对。空输出型任务的全部价值在于「该出声时一定出声」，测它的办法是**故意让它失败一次**（断网、清代理、改错 URL），看它有没有喊。

## 步骤 13：记忆写满了——外移，不是硬塞

`memory` 有硬字数上限。使用率到 90% 以上时系统不会报错，只会**默默挤掉旧条目**——看起来正常，实际在遗忘。这不是“快满了再处理”，而是已经在退化。

处理顺序，不能颠倒：

1. **先备份**：`cp memories/MEMORY.md memories/USER.md work/memory-backup/<name>-$(date +%Y%m%d-%H%M).md`。
2. **先落文档，再删记忆**：把“查一次就知道”的东西搬进工作台（端口与反代、密码文件路径、服务拓扑、单条链路参数、历史入口），文档里那句必须能让未来的自己找到全部细节。**文档里没写的内容，删掉就是真丢了。**
3. **只留三类**：跨任务每次都用的约定、一句话能说清的环境事实、会导致错误的坑。细节描述、多个服务清单、带参数的链路说明——全部外移，记忆里只留一行指针。
4. **一次调用批量完成**：同一批 `operations` 里先 remove 长条目再 add 指针；字数只在最终结果上校验，分开调用反而卡在中间态。
5. **核对返回的 usage**，确认降到 60% 以下再收工；只降几点说明挑错了条目。

反面样本：一条八行的常驻服务清单，会挤掉三条用户偏好或环境约束。**记忆是给“每次都要用”的东西的，不是给“可能用得着”的。**

## 步骤 14：回消息一轮比一轮慢——先量上下文，再动压缩

用户的说法是“你回我消息很慢”“我要一秒就回”。**不要归因到模型慢或网络差**，先量每轮请求的 prompt token 量：到十几万量级，就是上下文把延迟顶起来了。模型本身没问题——你等的那几秒大半花在“重读整晚的对话”上。

Hermes 自带自动压缩（`compression.*`），默认按模型窗口百分比触发。**但窗口小于 512K 的模型被地板锁在 75%**：128K 的模型要涨到约 96K token 才压一次，在那之前每一轮都在重读几乎全部历史。这就是“聊到后半程才突然变慢”的机制，不是玄学。

能动的手柄只有一个——绝对上限，它与比例阈值取更低者：

```bash
hermes config set compression.threshold_tokens 40000
hermes config get compression.threshold_tokens      # 必须回读，写进去不等于生效
```

**坑：`config.yaml` 是受保护文件，`patch` / `write_file` 一律被拒**（`Refusing to write to Hermes config file: ... Agent cannot modify security-sensitive configuration`）。改 Hermes 自己的任何配置只能走 `hermes config set`，改完回读。不要因为文件写不进去就判定“改不了”。

**坑：压缩阈值属进程内读取，改完要重启。** 但**不要在用户正等回复时重启**——那会把自己的回合一起杀掉（步骤 7）。两个正确选项，二选一并说清状态：① 让用户按一次 `/compress`，立即把前面几十轮压成摘要，本回合不用重启；② 明确告诉他“改动已落盘、但**现在还没生效**，下次网关重启后长期生效”。绝不能说成“已经改好了”。

治本不在压缩，在会话粒度：单轮十二万 token 意味着每回一句话都在重读一整晚。**一件事一个会话 + 接续卡接上**（见 personal-knowledge-workspace），压缩只是把天花板压低。长活派给子代理或 cron——它们自带干净上下文，跑多久都不占对话。

### 出现 “compression is currently blocked (ineffective)” = 这个会话已经废了

警告原文形如 `⚠ Context is over the compression threshold (~N tokens >= 阈值) but compression is currently blocked (ineffective). The model may stop responding.`

- **它是会话层以“用户消息”身份注入的，网关会把它发到聊天里**，于是用户的问题变成“你给我发的这个报错是什么”。别去 `cron/deliveries.db`、`sessions.json`、`logs/gateway.log` 里找——那几处都没有记录；去 `state.db` 的 `messages` 表取最近 `role='user'` 的行，原文就在里面（SQL 见 `references/state-db-notes.md`）。先答“这是什么”，再答“为什么”。
- 机制是**每轮都压、压完立刻再超**：一轮里连读几十 KB 工具输出，压到阈值以下后下一条工具结果又把它顶回去，连续几次被判“压了也没用”，退化为确定性兜底、摘要质量下降。此时继续追问只会越压越乱。
- 处置顺序：① 明确告诉用户这是提示不是故障；② 建议 `/new` 开新会话，**并先把接续卡写成“新会话开场就能接上”再让他发命令**；③ **不要抬用户定的阈值**——他定多少就是要切多少；④ 治本在单轮取证纪律：`execute_code` 里过滤后只 `print` 窄切片（几行、几个字段），查 300 字符的答案不需要 1 万字符的证据。

### 会话陷进压缩死循环、消息被丢弃（“conversation moved, so it was dropped”）

用户报“发消息过去不回话”，日志里出现 `unknown_execution: the conversation it was queued for moved, so it was dropped`。**这不是一种病，是三种，先分清再动手**：

| 现场 | 判据 | 处置 |
|---|---|---|
| 网关重启时正在跑的一轮被 fenced 成 `unknown`，卡住会话 FIFO | 日志 `paused: unknown_execution`；`session_admissions` 有 `status='unknown'`；后续真人消息全挡，主动 `hermes send` 不受影响 | 备份后 `hermes sessions discard <sid> --yes`（见常见误判） |
| 网关进程卡死 | `active_agents` 异常 / 进程无响应 | 重启（步骤 7） |
| **僵尸会话压缩死循环**（本小节） | admissions 全 `terminal`、`active_agents=1` 看着正常，但 `sessions.api_call_count` 到千级、`compression_ineffective_count>=2`、日志满屏 `Compacting context`；每次压缩迁移 conversation，排进来的消息被 dropped | 软归档该会话，让下一条消息进干净新会话 |

**不要靠“再重启一次”治第三种**——重启只会再制造一次 `conversation moved` 丢消息，僵尸会话还在。

**数据模型要点（查之前先知道）**：`compression_count`（真实压缩次数）只在内存的 `agent.context_compressor` 上，**不落库**；落库的是 `sessions.api_call_count` 和 `sessions.compression_ineffective_count`（后者正是“压了也没用”的次数，`>=2` 即会话报废）。判定超长会话只能靠落库这两个字段，别去库里找 `compression_count`。

**硬护栏（最重要的一条）**：归档/结束一个会话前，必须确认它**没有任何未结算 admission**（`status IN ('started','queued','unknown','pending')`）。在活跃 turn 上动会话，正是 `conversation moved` 丢消息的成因——用防护去修防护会再制造一次同样的故障。pinned、非 IM 来源（cron/subagent 的长会话是正常的）也不碰。

**处置**：软标记而非删除——写 `ended_at` + `end_reason` + `archived=1` + `auto_archived=1`，保留数据并留 `--rollback` 路径，用户下一条消息自然进新会话。完整脚本设计、阈值、护栏、六类测试用例见 `references/zombie-session-retirement.md`。

## 步骤 15：隔夜交接——用户问“昨晚发生了什么”

这是**交接单**，不是聊天：系统这一夜做了什么、坏了什么、哪些事只有他能拍板。答偏了不是不准确，是让他失去对系统的掌控感。

取证顺序（按可信度，不按方便）：

1. **`cron/executions.db` 才是“跑过没跑过”的事实。** `jobs.json` 的 `last_status` 只留最后一次，用它回答“昨晚”会漏掉中间几次失败。SQL 见 `references/state-db-notes.md`。
2. **任务名不在 executions 里，只有 `job_id`**——先从 `jobs.json` 建 `id → name` 映射再套上去，否则你报给用户的是一串 uuid。
3. **分清三种“没成”**：`failed`（脚本/模型挂）、`delivery_failed`（跑成了但没送到用户手上）、`enabled` 为真却**在库时间窗内没有任何记录**（cron 进程没起）。第三种最容易漏，且最严重——对你是绿的，用户手上是空白。
4. 服务与数据侧的变更从工作台 `git log` + 盘上 mtime 取，逐条对上时间窗；不要凭印象写“应该做了”。

汇报三段，不要第四节：

- **做了什么**：按时间顺序，每件一句，带可核对的数字（体积多少到多少、清了多少行、阈值改成多少）。没做完的直说没做完。
- **坏了什么**：故障、自愈与否、**先给回滚路径再谈原因**（用户第一反应是“能不能退回去”）。
- **要你定的**：只列真正需要拍板的，通常 ≤3 条，每条写“选项 + 我建议哪个 + 不回复我按哪个继续”。其余明说“我自己推进”，别让他从一屏里挑活。

**坑：不要把工具调用过程写进汇报。** “我先查了 A 又查了 B 才发现……”是过程日志，他要的是结论。能一句说完的不要三句。

**坑：改了 cron 就必须同步工作台文档。** 新增/改名的任务要在 `06_Operations/定时任务总览.md` 里占一行；漏了不会当场报错，而是每天早上的文档漂移检查以“任务文档漂移”失败——第二天才暴露。改完立刻跑 drift 脚本确认退出码再提交：

```bash
python scripts/cron_doc_drift.py; echo "exit=$?"    # 0 = 文档与 jobs.json 一致
```

**坑：`sqlite3` CLI 未必存在（exit 127），别据此判定库打不开。** 用 python 的 `sqlite3` 模块查；备份 WAL 库用 `Connection.backup()`，`cp` 可能拿到不一致快照。

**删除任务要三件齐收，只删 job 会留两处烂尾**：① `cronjob_manage remove`；② 删掉 `jobs.json` 里该任务指向的 `scripts/<x>.sh|py`（不删就是悬空脚本，下次有人照 `06_Operations/定时任务总览.md` 排查会找不到对应任务）；③ 删工作台里两处记录——`06_Operations/定时任务总览.md` 的行与 `PROJECT_INDEX.md` 的条目，然后 `git commit`。漏了第③步，第二天早上 drift 检查报“任务文档漂移”，你又得回头找是哪条。

**不要主动设计“打卡/陪读/每日推送”式任务**：这类任务只在用户明确要求、且推送内容每天真有信息增量时才建。按“帮他养成习惯”的思路造定时推送，会被当成噪音直接要求删掉（连脚本带文档一起清），白干还损信任。

## 步骤 16：用户说“消息在排队 / 你停不下来”

**先认清：抢占式打断是内置的，不需要改框架。** 配置键叫 `display.busy_input_mode`（默认 `interrupt`），不叫 `interrupt.*`——**按 `interrupt` 去 grep 源码会一无所获，然后错误地得出“框架不支持、只能靠用法”**。这是本类问题最容易踩的坑：能力一直存在，只是被具体条件降级了。

三档取值（`hermes_cli/config_defaults.py`）：

| 值 | 忙时新消息怎么处理 |
|---|---|
| `interrupt` | 若 agent 支持 `redirect()`（`_supports_active_turn_redirect = True`），**当前回合直接改向新消息**——这才是真正的“你一说话我就停”；不支持则降级 queue |
| `steer` | 注入当前回合的下一个工具边界，**不打断**正在跑的活（`_fold_into_running_turn`） |
| `queue` | 等本回合结束再处理 |

两条**硬性降级**（`gateway/run_busy.py` 的 `_apply_busy_steer_or_redirect`，715–770 行）：

1. **有活跃子代理 → 降为 queue。** `interrupt()` 会把子代理一起杀掉，所以不让它打断。
2. **正在压缩上下文 → 降为 queue。** agent 此刻不在跑，注入无处可去。

降级会留日志：`Demoting busy_input_mode 'interrupt' to 'queue' for session ... because ...`。用户截图里那句“正在压缩上下文——你的消息已排队”就是第 2 条（文案 key `gateway.busy.demoted_tail`，见 `locales/zh.yaml`）。

排障顺序（别一上来读源码）：

```bash
# 1. 先认用户看到的那句文案，它比代码好搜
grep -rn "已排队\|正在压缩" /opt/hermes/locales/zh.yaml
# 2. 由文案 key 反查生成处，拿到开关名与判断函数
grep -rn "demoted_tail" --include=*.py /opt/hermes | grep -v tools/python
# 3. 读那个函数里的降级分支（条件与原因字符串都在里面）
sed -n '715,770p' /opt/hermes/gateway/run_busy.py
```

**从用户看到的文案反查代码，是从“我猜”到“我知道”的最短路径。** 用户只会复述界面上的那句话（“已排队”“正在压缩”），而那句话的 i18n key 就是代码里的函数名种子。从它开始搜，命中率远高于搜英文概念词。

结论怎么给：**不要说“框架不支持所以只能靠用法”**。正确表述是“能力在，被 X 条件降级了”，再给该条件的治法——压缩期排队 → 让压缩别撞在对话高峰期（`compression.threshold_tokens` 抬高 + `idle_compact_after_seconds` 设空闲阈值）；子代理期排队 → 主会话别跑子代理，长活交 cron。

### 用户要的是“别再弹那个提示”——关掉 busy ack，不是关掉抢占打断

用户说“这个提示关掉”“别再让我看到这个提示”时，他要的是**去掉那条通知气泡**，不是去掉抢占打断能力。两者是独立的开关，别混。

- 那条 `↪ 已重定向当前运行。我会根据你的修正进行调整。` 是 `locales/zh.yaml` 的 `gateway.busy.redirected_head` / `redirected_tail`，由 `gateway/run_busy.py` 的 `_compose_busy_ack_message()` 拼出——它就是 busy ack（`⚡/⏩/↪/⏳` 那一族确认消息）。
- **kill switch 是 `HERMES_GATEWAY_BUSY_ACK_ENABLED=false`**：判断在 `run_busy.py`，`os.environ.get(..., "true").lower() != "true"` 就 `return`——**输入照常处理，只是不发 ack**。这正是用户要的效果（打断照样生效，只是不弹提示），别去改 `busy_input_mode`。等价配置键是 `display.busy_ack_enabled: false`，经 `run.py` 的 `_DISPLAY_ENV_BRIDGE` 桥接成环境变量。
- **生效路径的坑（决定要不要重启）**：`display:` 段只在网关启动时桥接一次；每回合热重载 `_reload_runtime_env_preserving_config_authority()` 只重读 `.env`、`agent.max_turns`、`sessions.*`，**不重读 display 段**。所以改 config.yaml 的 `display.busy_ack_enabled` 必须重启网关；而把 `HERMES_GATEWAY_BUSY_ACK_ENABLED=false` 直接写进 `$HERMES_HOME/.env` 下一回合就生效，**不用重启、不会切断当前对话**。用户正等着回复时走 `.env` 这条路。
- config.yaml 是受保护文件，`patch`/`write_file` 会被拒（见步骤 14）；走 `.env` 追加一行即可，追加前先 `grep -q '^HERMES_GATEWAY_BUSY_ACK_ENABLED='` 防重复，且只回显该键、不打印 .env 其他内容（里面全是凭据）。

排障顺序（从用户复述的那句话反查，别猜英文概念词）：
```bash
grep -n '已重定向当前运行' /opt/hermes/locales/zh.yaml         # → key: redirected_head/tail
rg -n 'redirected_head' /opt/hermes/gateway --glob '*.py'       # → _compose_busy_ack_message
rg -n 'BUSY_ACK_ENABLED' /opt/hermes/gateway --glob '*.py'      # → 开关判断处 + _DISPLAY_ENV_BRIDGE 桥接键
```

**这类跨文件溯源容易连跑十几轮 grep，用户只能干等。** 追代码超过 3 轮没有结论就派子代理去追，主会话先回一句“在查，几分钟”。

## 步骤 17：成本/资源失控——“停一条线”与“钱到底花在哪”

用户拿着账单来问时，两件事要分开做：**归因到单次执行**、**停到运行时**。完整方法与 SQL/字段见 `references/usage-accounting.md`，这里只留不出错的主干。

### 归因：三步，不能停在第二步

1. `$HERMES_HOME/cron/usage_audit.jsonl` 按 `prompt_tokens` 倒排，拿 `job_id`。
2. `JSON.load(jobs.json)['jobs']` 用 id 反查 `name` / `prompt` / `no_agent` / `script`。
3. **读 `cron/output/<job_id>/<时间>.md`——那次执行真正产出了什么。**

**坑（重复犯过）：拿 `executions.db` 的执行次数排行当成本排行。** 次数最多的往往是 `no_agent=True` 的纯脚本（每十分钟一次的维护、探活、同步），prompt 里明写“零模型调用”，跑几百次也不烧钱；真正烧钱的是 `no_agent=False` 且 `script=None` 的那几个——模型自己找活，单次能到千万 token、一小时以上。**用这两个字段筛，不要用次数。**

**坑：`jobs.json` 顶层是 `{'jobs': [...]}`，元素才是 dict。** `for j in d` 拿到字符串、`d[0]` 抛 KeyError，都是这个结构没看清。统一 `d.get('jobs')`。

**坑：夜里无人定方向的 agent 会挑“技术上修得动、但没人要”的活**（改一个用户早说不看的看板、给停用的东西加监控），因为它最容易交出漂亮报告。归因的终点不是一个数字，是一句判断：这次产出有没有用；没用就直说没用，并把它停掉。

### 停用：只停不删，范围说清

用户说“XX 都停了吧”时，**直接执行，不要回头问要不要停**——他已经给了授权。但范围要自己划清并在回复里逐条列：

- cron 侧：`enabled=False` + `paused_at` + `paused_reason`（写清依据用户哪句话），改前 `cp jobs.json jobs.json.bak-<时间戳>`，别删任务（删了历史与恢复路径一起没）。
- 服务侧：`s6-svc -d /run/service/<name>` 停，`s6-svstat` 回读确认；容器用 `stop` 不用 `rm`，**不删数据卷**。
- **先读保活脚本再停。** 一条线常常由一个“维护”任务顺手 `ensure_xxx()` 拉起服务；只停服务不摘保活段，十分钟后它自己回来，你会以为没停成。
- **区分“这条线”和“保护数据的任务”。** 备份任务不是看板，停它只是让数据变危险，成本近零——留着，并在汇报里说明为什么留。
- **容器里的 docker socket 未必可达。** 宿主机上的容器/nginx 在容器内 `docker ps` 可能无输出、grep 打到空 glob（exit 2），别据此判定“没有”。走 SSH 到宿主机处理，并把“未完成”明写出来，不要假装已停全。
- 收尾三件套：**停了什么 / 怎么回滚 / 还剩什么在跑**。少一样用户没法验收。

## 步骤 18：接入一个新聊天入口（Telegram / 其他 bot 平台）

用户要「在纸飞机里跟你聊」时，平台开关**不在 config.yaml 的 `platforms:` 段**——`.env` 里一旦出现 `<PLATFORM>_BOT_TOKEN`，网关就会加载那个适配器；`platforms:` 只放每平台的细节开关（`allowed_chats`、`extra.*`）。反过来，只在 `platforms:` 里写配置而 `.env` 没有 token，等于什么都没接。

顺序固定，别跳步：

1. **先在容器内验出网，再动配置。** `api.telegram.org` 国内直连必超时，`curl -s` 会静默返回空串（加 `-sS` 才看得到 `curl: (28) Connection timed out`）。两条对照各跑一次，用 `-w '%{http_code}'`：

```bash
curl -s -m 15 -w 'direct=%{http_code}\n' https://api.telegram.org/bot<token>/getMe
curl -s -m 15 -x http://127.0.0.1:7890 -w 'proxy=%{http_code}\n' https://api.telegram.org/bot<token>/getMe
```

   直连 000 / 代理 200，就**只给这个平台加代理**：`.env` 写 `TELEGRAM_PROXY=http://127.0.0.1:7890`（每个平台都有对应的 `<PLATFORM>_PROXY`）。不要改成全局 `HTTPS_PROXY`——会把本来直连正常的研究、抓取一起绕出去。

2. **token 只落 600 文件**（如 `$HERMES_HOME/.tg_token`），追加进 `.env` 前先 `cp .env .env.bak-<时间戳>`。token 一旦在聊天里贴过就算已暴露，告知用户可用 BotFather `/revoke` 换一把，不必惊慌但要说清。

3. **用户名规则先讲清再让他去点**：BotFather 要求以 `bot` 结尾（Premium 可 `agent`/`ai`/`app`/`game`），全局唯一；被占用就换词根（`<名>_hub_bot`、`<名>_home_bot`），不要原地试十次。用户名定了再让他建，别在建号页面上来回。

4. **适配器要重启网关才加载**：s6 布局下网关服务名是 `/run/service/main-hermes`，`s6-svc -r /run/service/main-hermes` 即可（dashboard 是另一个槽位 `/run/service/dashboard`，别搞混）。**仍按步骤 7 的延迟重启**——`background=true` 跑 `sleep 90–120` 再发信号，否则本轮回复连同“我配好了”这句话一起被掐掉。

5. **验证三段，缺一段不算接好**：① 代理下 `getMe` 返回 `{"ok":true,...,"username":"..."}`；② `hermes gateway status` 与网关日志里出现该平台在轮询；③ 用户真在客户端发一句、收到回复。

**坑：首次对话没回音，不等于适配器没起。** allowlist 为空时新用户会被要求配对（`hermes pairing` 那套），表现是「发了消息，机器人只回一个码」。让用户把码贴回来、批准即可；先看 `gateway status` 与日志确认平台在跑，再谈权限。

**坑：轮询出网也会占代理。** 平台 adapter 的代理是长连接轮询，代理挂了它就掉线重试——所以要么把代理做成常驻，要么在交付时明说「代理停了 TG 就断，微信不受影响」。

## 深度参考

- `references/mcp-server-integration.md` —— 把本地 Python/Node 项目接成 Hermes MCP server：config set 写法、三段验证、新会话才生效、stdio 握手按 id 读响应。
- `references/multi-model-delegation.md` —— 多模型与子代理模型路由：`delegate_task` 无 per-call 模型参数、kanban 卡级 `--model/--provider` **已实测生效（经 gateway 回库，不走 argv）**、`actual_model` 的唯一可信源（`session_model_usage`）与 **failover 静默降级陷阱**
- `references/state-db-notes.md` —— `state.db` 关键表与可直接用的 SQL（会话模型、用量成本、cron、FTS），含**隔夜复盘**用的 `cron/executions.db` 查询
- `references/usage-accounting.md` —— 回答“今天用了多少 token / 花了多少钱”：三个数据源各自的边界、能与不能做的对账、成本估算的偏差口径
- `references/disk-space-reclaim.md` —— 磁盘被堆满后安全腾空间：按目录 du 找大头、备份按保留策略只留 N 份、删前 grep 引用、删后核对在用产物、root 属主备份走宿主机、达标留缓冲
- `references/zombie-session-retirement.md` —— 僵尸会话（压缩死循环吞消息）的判据、落库字段、软归档防护脚本、硬护栏与六类测试用例
- 同门技能 `agent-runtime-observability` —— 要把这些数上墙成看板/状态屏时，字段设计与图形选型在那里（含可跑的采集脚本）
- `references/model-connectivity-probe.md` —— 单次低 Token 的模型连通性探针脚本 + 十条硬规则（要验证“这个 provider 到底能不能答”时看这个，别临场写）

## 常见误判

| 现象 | 别下这个结论 | 实际原因 |
|---|---|---|
| 网关 CPU 130%、整体变卡 | 模型调用太多 / 内存不够要升级 | 多半是自动化任务遗留的无头 Chromium GPU 进程空转；先 `ps --sort=-pcpu` 看进程级 |
| 400 模型名不支持 | 配置写错了 / 会话钉住了 | `model.default` 与 `model.provider` 互相矛盾（先查这个，再查 `gateway_routing`） |
| 探针 200 但正文是空字符串 / “模型不说话了” | 链路坏了、限流了、模型不行 | 推理模型的 `reasoning_tokens` 占满 `max_tokens`，思考完就没预算输出。看 `usage.completion_tokens_details.reasoning_tokens`，把预算提到 1500+（短任务）或 4000+（要完整答案） |
| 429 频繁 | 上下文膨胀是主因 | 先比“每次请求平均 token vs 该档位 TPM”；同负载换 provider 不复现 = 额度不够，换 provider 而不是砍上下文 |
| 回答说到一半停住 / 工具调用中途断掉 | 模型能力不行 | 查 `logs/errors.log` 有无 `Clean EOF, no finish_reason`——那是提供方把流提前掐了，与模型能力无关；偶发可忽略，频率升高才考虑备用 provider |
| “改了语言/配置但提示还是英文/旧值” | 配置没写进去 | 该键被进程内 `lru_cache` 缓存，运行中的进程还用旧值；需重启 |
| “重启了但没感觉” | 重启没执行 | 2 秒无感切换是设计目标；判据是 PID/启动时间变、`gateway-starts.log` 多一行 |
| 改了配置没生效 | 字段名不对 | 写进了 `$HERMES_HOME/home/` 而不是 `$HERMES_HOME/` |
| 看板/卡上显示了模型名，就认定模型切换生效 | 显示=生效 | 那只是 `if task.model_override:` 的展示分支；真正要查派发是否把它拼进 argv、对端是否读它（见 references/multi-model-delegation.md） |
| 用户说“我授权过/配过了”，容器里却找不到 | 用户记错 / 没配 | 宿主机的东西不在挂载点内；先 `findmnt -T $HERMES_HOME` |
| 回消息一轮比一轮慢 | 模型慢 / 网络差 / 该换模型 | 上下文太长；窗口 <512K 的模型压缩阈值被地板锁在 75%，几乎不触发。量 prompt token 后设 `compression.threshold_tokens` |
| 用户贴出一条英文警告问“你给我发的这个报错是什么” | 网关/投递出故障，去 deliveries/日志里查 | 上下文超阈警告以 `role='user'` 注入并被发到聊天；查 `state.db.messages`，处置是 `/new` + 收紧单轮工具输出 |
| 想直接改 `config.yaml` 被拒 | 工具坏了 / 没权限 | Hermes 配置文件受保护，只能 `hermes config set`，改完 `hermes config get` 回读 |
| 用户说“消息在排队 / 你停不下来” | 框架不支持抢占，只能改工作方式 | 能力内置在 `display.busy_input_mode: interrupt`；被“子代理活跃”或“正在压缩”两条硬规则降级成 queue。按步骤 16 查降级原因，别按 `interrupt` 关键词 grep 源码 |
| grep `interrupt` 无命中 | 这个能力没有 | 键名与函数名不叫 interrupt（叫 `busy_input_mode` / `redirect` / `steer`）；先搜 `locales/*.yaml` 里用户看到的那句文案再反查代码 |
| 用户要“把‘↪ 已重定向’那个提示关掉” | 关掉抢占/打断能力，或去改 `busy_input_mode` | 那是 busy ack 通知气泡，kill switch 是 `HERMES_GATEWAY_BUSY_ACK_ENABLED=false`（等价 `display.busy_ack_enabled`）；写进 `.env` 下一回合生效、改 config 要重启；打断照常处理，只是不弹提示 |
| `install out of sync` | 安装坏了 | 缺构建工具，属告警不属故障 |
| 微信“你发的能收到、我发的没回音” | 腾讯侧故障 / 重绑扫码 | 网关重启时正在跑的一轮被 fenced 成 `unknown`，卡住会话 FIFO：后续真人消息全被挡、不生成回复，而主动 `hermes send` 不受影响，所以表现为单向。判据：`gateway.log` 有 `paused: unknown_execution`，`state.db.session_admissions` 里该 session 有 1 条 `status='unknown'`。修复：备份 `state.db` 后 `hermes sessions discard <sid> --yes`（官方入口，结算卡单、不重放输入），队列随即流转。别去动腾讯侧或重绑扫码 |
| 报 `unknown_execution ... conversation it was queued for moved ... dropped` | 又是个 unknown 卡单，discard 就好 | 也可能是会话跑了两天、`api_call_count` 上千陷进压缩死循环：admissions 全 terminal、没有 unknown，discard 无处下手。看 `sessions.api_call_count` / `compression_ineffective_count` 和日志里 `Compacting context` 的频次；处置是软归档换新会话，且绝不能碰有未结算 admission 的会话。见步骤 14 与 `references/zombie-session-retirement.md` |
| 自愈脚本报“会话代次错位 gen!=rev”、要 reset 会话 | 真错位，收尾就好 | `generation` 与 `revision` 是两个独立的乐观锁计数器，不是必须相等的镜像；`gen=rev+1` 恰是 turn 执行中、revision 尚未结算的**正常活会话**（含正在回复用户的那个）。照此收尾等于每轮巡检都杀活跃会话。判卡单只认 `session_admissions.status='unknown'`，用官方 `hermes sessions discard <sid> --yes` 结算，别自己 UPDATE sessions。详见 references/state-db-notes.md |
| 自愈/告警脚本里 `docker exec hermes-gateway ... hermes <cmd>` 报 `unsafe_control_path (... is owned by uid 999)` | 网关坏了 / 要 chown 目录绕过 | `docker exec` 默认以 root(uid 0) 进容器，而 `$HERMES_HOME=/opt/data` 属主是 hermes(uid 999)，`gateway_runtime_discovery._private_node` 要求控制路径 uid == 当前 uid 才放行。给**每条** `docker exec` 加 `--user hermes`（告警 `hermes send` 与结算 `hermes sessions discard` 都要加）。别 chown 目录绕过——会破坏整个容器权限模型 |
| 手工注入假会话验证 `hermes sessions discard` / 自愈闭环，报 `session_read_only` | 假会话是坏数据、换个姿势再注入 | 真会话带 owner 与历史挂载字段，手写的假会话缺这些，`--user hermes` 也过不了挂载校验；它只能验到「检测层认不认 unknown」，验不了「结算成没成功」。要验真实闭环就在真会话里注入 `unknown`；否则明说只验到检测层，别宣称端到端通过 |
| 账单大，于是拿执行次数排行当成本排行 | 跑得最多的任务最烧钱 | 次数多的是 `no_agent=True` 的纯脚本（零模型调用）；钱在 `no_agent=False` + `script=None` 的自主 agent 任务里。看字段，不看次数 |
| 看板上“今天花费 ¥0”、据此认定没花钱 | 真没花钱 / 计费坏了 | `cron/usage_audit.jsonl` 只记 cron 且时间是 UTC，对话消耗在 `state.db` 的 `sessions.estimated_cost_usd`（另受 `session_model_usage.task` 分类）。两本账不同源，缺一本就会报 0 |
| 拿“执行次数”当忙闲与健康指标 | 跑得多 = 在干活 | 次数多的是 10 分钟一次的看门狗（中位耗时 0.2 秒）；真正要看的是“今天跑过几个不同任务”与“超 5 分钟的有几次” |
| Telegram/新平台接完没反应 | token 错 / 适配器没装 | 先分两件事：出网（直连 000、代理 200 → 加 `<PLATFORM>_PROXY`）与加载（`.env` 有无 token、网关是否重启）。都没问题就是等着配对码 |
| 空输出型巡检任务长期没发过消息 | 说明一直没事、机制健康 | 静默模式下“查询失败”与“无变化”同形，退出码都是 0。查它的状态文件里基线字段是不是空的——被空结果覆盖一次就等于瞎了。故意让它失败一次（断网/清代理）看它叫不叫 |
| “已经停用了” | 停用配置就完了 | 服务可能被另一个“维护”任务里的 `ensure_xxx()` 拉回来；也可能根本不在本容器（宿主机 docker/nginx）。停完读回状态并列出未完成项 |
| `sessions.model` 显示 X，所以这个任务全程用的是 X | 模型身份已确认 | failover 会静默换模型，`sessions` 只存 primary 标签。去 `session_model_usage` 按 model+provider 逐行看；日志 grep `refused for`/`using fallback` 找切换点 |
| 系统提示写着备用链的模型名，所以是显示错了 | 渲染取错了配置 | 它可能**真的切过去了**：failover 后 prompt 会被如实改写（`rewrite_prompt_model_identity`，故意不持久化）。先查日志有无 failover，再谈修显示 |
| 成本记录 0，所以是免费的 | 免费 | 可能是烧免费试用额度（额度耗尽后同样的调用直接报错）；或 Provider 没返价格。一律 `UNKNOWN`，写清物理含义 |
| `vision_analyze` 120s 超时 / 读图返回空正文 | 工具坏了 / 图太大 | `auxiliary.vision` auto-detect 回落到带 thinking 的对话模型；显式配专用视觉 provider + `reasoning_effort: none`，验到秒级读对才算好 |
