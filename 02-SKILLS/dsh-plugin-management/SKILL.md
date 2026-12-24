---
name: dsh-plugin-management
description: "DSH 插件安装、卸载、多端同步与 Super-agent 派活"
version: 1.1.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [dsh, 插件, plugin, super-agent, 多端]
    related_skills: [dsh-mobile-app-connect, dsh-cross-host-bridge]
---

# DSH 插件管理（多端安装 / 卸载 / 升级）

## When to Use
用户要把某个 DSH 插件装到「每一个 DSH」/ 指定某台 DSH 上、卸载、升级，排查「装了没反应」，或要把一条任务交给 DSH 的 Super-agent（脚本派活，见下文）。

## 实例盘点（这台环境）
- 服务器容器（DSH 0.2.2-rc.5）：`DSH_HOME=<本机凭据文件>`，profiles：`web`（`dsh web` 3080 在跑，主目标）、`headless`（微信 `/dsh`）、`acp`、`sdk`、`sdk-minimal`、`c152-feiyu-lab`（dsh-feiyu 网关，无 web UI）。
- Mac 桌面端（0.3.0-rc.4）：`~/.dsh/profiles/{desktop,web,headless}`；App 在 `/Applications/DeepSeek Harness.app`，**Mac 的 PATH 里没有 node/pnpm/dsh**，一律用 App 自带 CLI：`/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh`。
- **带 Web 面板的插件（super-agent、mobile-remote 等）只装带 web app 的 profile**（服务器 `web`、Mac `desktop`/`web`）；`headless`、`c152-feiyu-lab` 没有 web 服务，装了也没面板可用。
- 容器里还有个 `$HOME/.dsh` = `/opt/data/home/.dsh`（HOME=/opt/data/home），是另一套旧的；装错会白忙。

## 安装（服务器）
```bash
export DSH_HOME=<本机凭据文件> PATH=<本机凭据文件>/bin:$PATH
export http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890
cd <本机凭据文件>/profiles/web
cp -a package.json package.json.bak-$(date +%Y%m%d-%H%M%S)
dsh plugin --profile web add github:TianzeLuo/dsh-super-agent
```
- **必须显式 `export DSH_HOME=<本机凭据文件>`**：不设时 `dsh plugin` 落到 `/opt/data/home/.dsh/profiles/...`（另一套），并因那套的 node_modules 是老 pnpm 装的而报 store v10/v11 冲突，看着像环境坏了，其实是装错 profile。
- 成功判据：输出 `+ <包名> <版本>`，profile `package.json` 的 `dependencies` 和 `dsh.profile.bundles` 都有它，`node_modules/<包>` 在；`cordis.patch.yml` 会自动登记包名。
- git-hosted 插件由 prepare 脚本现场构建，pnpm 的 supply-chain 策略会拒并提示 allowBuilds——把打印的键写进该 profile 的 `pnpm-workspace.yaml` 再重跑。
- 装完**不重启不生效**。用户说「等我的命令重启」就在装完停下，报装了哪几个、等指令（服务器重启见 `dsh-mobile-app-connect`：`bash /opt/data/cache/start_dsh.sh`，别在重启前撞 EADDRINUSE，已写在那边）。

## 安装（Mac）
```bash
cp -a ~/.dsh/profiles/desktop/package.json ~/.dsh/profiles/desktop/package.json.bak-$(date +%Y%m%d-%H%M%S)
cd ~/.dsh/profiles/desktop && "/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" plugin --profile desktop add github:TianzeLuo/dsh-super-agent
```
- 需要 GitHub 可达；Mac 无全局 dsh。`dsh plugin` 内部用 App 自带的 pnpm（versions.json 里写的版本），能从 `~/Library/pnpm/store` 复用。
- 同一个 CLI 对 `web`、`desktop` 两个 profile 各跑一次即覆盖 Mac 侧。

## 卸载 / 升级
`dsh plugin --profile <p> remove <包名>`；升级 `add <包名>@latest`（桌面端会用「旧插件不兼容」整体拒装，见 `dsh-mobile-app-connect` 里 dsh-mobile 那节）。

## 常见插件
- `github:TianzeLuo/dsh-super-agent`（Super-agent 超级智能体，0.19.0）：Router/Worker 两层代理 + 任务看板，要求 DSH >= 0.2.1、Node >= 22.5，web profile 类可用；重启后左栏出现 **Super-agent**。

## 把任务交给 Super-agent（脚本派活，不用点 Web 面板）

用户说「把这条任务交给 DSH 上的 super agent 去做」时，走 DSH web 的 HTTP API 最快，全部在容器内完成（DSH web 监听 `127.0.0.1:3080`）。

1. 拿 cookie：token 在 `/opt/data/cache/dsh-web.log` 的 `dsh web: http://172.17.0.2:3080/?token=...` 那行（每次重启换新值）。
   ```bash
   TOK=$(grep -o 'token=[A-Za-z0-9_-]*' /opt/data/cache/dsh-web.log | tail -1 | cut -d= -f2)
   curl -s -c cj.txt -o /dev/null "http://127.0.0.1:3080/?token=$TOK"   # 303 + Set-Cookie
   curl -s -b cj.txt http://127.0.0.1:3080/api/super-agent/ui/state     # 200；active:false, router:null = 还没建 Router 会话
   ```
2. 建/取 Router 会话：`POST /api/super-agent/ui/ensure`，body `{"instance_id":"default"}`（实例 id 见 `/opt/data/home/.local/share/dsh-super-agent/workspace/.dsh/instances.json`）。回包里的 `sessionId` 就是 Router 会话，`dataDir` 在 `<workspace>/.dsh/super-agent`。幂等，重复调返回同一个会话。
3. 发任务：走 mobile-remote 桥的 `POST /m/api/send`，头 `x-mobile-token: $(cat <本机凭据文件>/mobile-remote/auth-token)`，body `{"sessionId":"session-...","text":"<整段任务>"}` → 200 `{"ok":true,"mode":"followup"}`。上万字直接塞 JSON，别截断。
4. 确认在跑：`GET /api/super-agent/status`（带 cookie）看 `snapshot.router.status`（running/idle）与 `snapshot.counts.tasks`（`working>0` 即已派 Worker）；`GET /api/super-agent/ui/activity?limit=10` 看任务列表。

坑：
- `/api/super-agent/*` 要 cookie（`?token=` 登录后拿），`/m/api/*` 要 `x-mobile-token` 头；两者不能混。
- `/m/api/send` 用 GET 会 405，必须 POST JSON。
- Router 收到消息后自己分批派 Worker（第一轮可能几个 working 加一个 failed，failed 是它的重试，不用干预）；任务看板在 DSH web 的 Super-agent 面板里，用户能直接看到。
- 别用 `/api/super-agent/ingest`（那是外部 im/github 事件入站）来派活；人直接下任务用上面的 session 消息。
