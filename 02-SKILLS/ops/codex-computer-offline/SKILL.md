---
name: codex-computer-offline
description: Use when Codex 远程链路离线/配对或 device auth 卡住. 查代理与桥接并重连.
version: 1.0.0
author: 大骚鱼
license: internal
metadata:
  hermes:
    tags: [codex, mac, proxy, remote-control, offline]
    related_skills: [remote-browser-cdp-ops, mac-remote-file-curation]
---

# Codex 绑定电脑显示离线/关机的排查与恢复

## When to Use
Codex remote-control 链路问题：界面显示绑定电脑"离线/关机"、任务无法下发、无桌面服务器上做 device auth 登录或 iPhone 配对卡住。先验证是真断电还是进程僵住/代理没生效——本环境下多次是后者。
无桌面 Linux 端的登录与代理细节见 `references/server-device-auth-and-proxy.md`。

## 背景
用户的 Codex 链路不是 GitHub 直连，而是绑定一台本地电脑作操作端，再由它连服务器。云端显示该电脑"离线/关机"时，通常是操作端桥接进程僵住，不一定是真关机——先验证再下结论。

## 先分清是哪一端断了（必做第一步）
iPhone Codex App 的连接列表里有多条独立连接，各带绿点/红点：
- `sunxuanbodeMBP`（Mac）＝操作端/桥接端，进程是 Mac 上的 `codex remote-control --json`。绿点说明这条正常。
- `VM-0-16-ubuntu`＝腾讯云服务器 <服务器IP>（其 `hostname` 就是 VM-0-16-ubuntu）。红点说明断在**服务端**，进程是服务器上的 `codex app-server daemon`，和 Mac 桥接无关。
- 先按 App 里的红/绿点定位到端，再查对应进程。不要看到"离线"就默认去重启 Mac 的 remote-control；服务端红点时应该查服务端 daemon。两端排查命令完全不同。

## 关键事实（2026-12-03 实测）
- 操作端是那台 Mac：SSH host `mac`（HostName 127.0.0.1 Port 2222，经 vault 代理反代；用户 xuanbo，主机名 sunxuanbodeMBP）。
- Mac 上 ClashX 监听 127.0.0.1:7890；直连 chatgpt.com 返回 000（不通），走 7890 返回 200。
- 桥接进程 `codex remote-control --json` 若没带代理环境，会直连被墙，连接卡在 SYN_SENT，云端据此判离线。同机其他程序（Notion/Thunder）走代理则正常。

## 排查（ssh mac 后）
- `ps aux | grep -iE "[C]hatGPT|[C]odex|[c]odex"` 看 remote-control 进程是否存在、跑了多久。
- `lsof -nP -a -p <pid> -iTCP` 看连接是 ESTABLISHED 还是 SYN_SENT。
- 对比 `curl --noproxy "*" -o /dev/null -w "%{http_code}" --max-time 8 https://chatgpt.com` 与加 `-x http://127.0.0.1:7890` 的结果。
- 查 `~/.codex/log/` 下日志是否出现 `"status":"connected"`。

## 恢复
kill 僵住的 remote-control 进程，带完整 PATH + 代理重新拉起：
```
cd /Users/xuanbo
PATH=/Users/xuanbo/.local-node20/bin:/usr/local/bin:/usr/bin:/bin \
HTTPS_PROXY=http://127.0.0.1:7890 HTTP_PROXY=http://127.0.0.1:7890 ALL_PROXY=http://127.0.0.1:7890 \
nohup /Users/xuanbo/.local-node20/bin/codex remote-control --json >> ~/.codex/log/remote-control-guard.log 2>&1 &
```
坑：不带 PATH 会报 `env: node: No such file or directory`（node 在 /Users/xuanbo/.local-node20/bin）。
验证：日志出现 `"status":"connected"`、`"serverName":"sunxuanbodeMBP"` 即恢复；连接走 127.0.0.1:7890 ESTABLISHED。

## 边界
- **Mac 端**：只重启 remote-control 进程，不动 Mac 上的 app-server daemon（如 PID 55839），避免扩大影响。
- **服务端（VM-0-16-ubuntu）**：相反，要动的是服务器上的 `codex app-server daemon`；服务端没有那个 Mac 桥接进程。服务端 daemon 排查与代理细节见 `references/server-device-auth-and-proxy.md`。
- Codex 侧设置与账号在用户自己那边，服务器/Mac 操作够不到；云端注册状态需用户在界面确认。

## 复发风险（重要，2026-12-03 实测后补）
- 手工 `nohup` 拉起只是救活，不等于根治：启动时携带的代理环境变量随进程消失，Mac 重启或进程再挂后，官方机制重新拉起的 remote-control 又不带代理，直连被墙会再次离线。
- 根治方向二选一：
  1. ClashX 开「系统代理」或 TUN 模式，让所有进程默认走代理，remote-control 不必单独带环境变量（改动最小、最推荐）。
  2. 写一个 LaunchAgent plist 带代理环境变量拉起并 KeepAlive，实现自启与守护。
- **已落地方案2（2026-12-07）**：`~/Library/LaunchAgents/com.hermes.codex-remote-control.plist`，ProgramArguments 直接调 `/Users/xuanbo/.local-node20/bin/codex remote-control --json`，EnvironmentVariables 带 HOME/PATH/三个 PROXY(7890)，RunAtLoad+KeepAlive=true，日志写 `~/.codex/log/remote-control-launchd.*`。`launchctl load` 即可。验证：新进程 ESTABLISHED 到 127.0.0.1:7890、PID 稳定、日志无新 errored。
- **切换坑**：旧的 nohup 手动进程还在时，launchd 新进程会因抢同一身份报 `Remote control is enabled on sunxuanbodeMBP but the connection is errored.`。必须先 `kill` 旧进程（PPID=1 那组），再 `launchctl kickstart -k gui/$(id -u)/com.hermes.codex-remote-control`，只留 launchd 这一组。冲突期间的 errored 是历史记录，看日志 mtime 是否继续增长判断是否已恢复，别被旧报错误导。
- 下次排查先核对 remote-control 进程 PID 是否变化；变了说明又走过重启或重连，需重新确认它携带的代理环境变量是否还在。既然已有 plist，优先查 launchd 项是否还在、`launchctl list | grep codex-remote-control` 有无该项。

## remote-control pair 的 MFA 拦截（实测）
- `codex login --device-auth` 成功只完成账号登录；`codex remote-control pair --json` 可能另报 403 `Multi-factor authentication required`（报错带 request-id、cf-ray）。
- 这是账号侧 MFA 要求，不是地区或代理：实测 6 个出口节点同样报错，chatgpt.com 经代理 curl 返回 200、CONNECT 与 TLS 均通。别再反复换节点排查代理。
- 处理方向：让用户在 ChatGPT 网页端绑定身份验证器（TOTP），再重跑登录与配对；能否解除待实测。
- 用户发来的 TOTP 密钥、二维码是敏感凭据，不回显、不落盘，让用户自己用验证器 App 扫。

## Mac 侧任务报「无权限 / 目标受阻」的排查（2026-12-05 实测）
- iPhone Codex 给 Mac 上 Codex（会话名 `sunxuanbodeMBP`）下的任务，可能卡在「SSH 账号无 systemd journal 读取及部署/重启权限，目标受阻」——**先验证再当真**。本环境 `ssh c152server` = `ag@<服务器IP>`，该账号在 sudo 组且 `/etc/sudoers.d/ag` 是 `NOPASSWD: ALL`，本来就免密 root，权限从未缺过。
- 实测：`sudo -n whoami` → root；`sudo -n journalctl -u c152-bridge.service --no-pager -n 3` 能读到日志。所谓「无权限」是 Codex 没加 sudo 的误判，不是系统卡它；再提权是白加。
- 解法：在 Mac 侧 `~/.codex/AGENTS.md` 写明该账号有免密 sudo、遇 Permission denied 先 `sudo -n` 重试，附读 journal / 重启服务 / 改部署的具体命令；Mac 侧边界也放这个文件（`chmod 600`）。
- 非交互 SSH 下裸 `sudo` 可能因无 TTY 挂住，统一用 `sudo -n`。

## 服务端 daemon 长期不重启导致「连接不稳定」（2026-12-07 实测）
- 症状：iPhone 上 VM-0-16-ubuntu 时红时绿/任务不稳，`daemon version` 却是 `status:running`，进程也在。
- 根因：daemon 从 Dec04 启动后再没重启过，进程内缓存的远端连接早被墙污染；环境变量虽指向对的代理，旧连接不会自动换。日志特征：`failed to refresh available models: request timed out` 长期反复出现（本次从 12-06 一直报 12-07 11:56）。
- 先分级验证代理（别急着重启）：`curl -x http://127.0.0.1:7893` 测 chatgpt.com 与 auth.openai.com 都该 200/302；直连 `curl` 应 000（预期，走代理才通）。代理通而 daemon 仍 timeout = 进程僵住，才重启。
- 恢复：备份 `daemon.stderr.log`，然后 `env HTTPS_PROXY=http://127.0.0.1:7893 HTTP_PROXY=http://127.0.0.1:7893 ALL_PROXY=http://127.0.0.1:7893 /usr/local/bin/codex app-server daemon restart`（官方命令，别手拼参数）。验证：`daemon version` running + 新 PID 的 `/proc/<pid>/environ` 带 7893 + 日志 mtime 更新且不再新增 timeout。
- 重启后日志可能剩两条无害警告：`config.toml 的 http 被忽略`（h2 设置没生效，但代理通就无所谓）、`找不到 bubblewrap`（用内置替代）。别为这俩再折腾。
- 一个 mihomo 空跑（占 0 端口、PPID=1）不影响，别乱杀；只有占着 7893/7894 的那个在干活。
- 根治：给 daemon 加定期重启（如每天一次）或守护，避免连接长期腐化。用户做的是直播+个人 IP，日重启放在半夜低峰即可。

## 「请求超时」排障的正确验证法（2026-12-07 实测，避免被误导）
- **别用 curl 测 WebSocket 判断是否通**：`curl -x http://127.0.0.1:7893 -H 'Connection: Upgrade' -H 'Upgrade: websocket' ...` 会因 `--max-time` 到点也返回 `200`，看起来像超时、误导你以为代理坏了。实测 curl 报 7893 ws 超时，但 codex 自己走 7893 完全正常。
- **权威验证是 `codex doctor`，且必须带代理 env 跑**（裸跑会报 `no proxy env vars` 测的是直连，必然失败）：`env HTTPS_PROXY=http://127.0.0.1:7893 HTTP_PROXY=... ALL_PROXY=... codex doctor`。绿标志：`✓ websocket connected (HTTP 101 Switching Protocols)` + `✓ reachability ... reachable (HTTP 405)`。带 http 7893 全绿；带 socks5 7894 反而 `✗ reachability unreachable`——**本机正确端口是 http 7893（服务端）/ http 7890（Mac），别换 socks5**。
- **config.toml 的代理段无效**：新版 codex（0.174）忽略 `[http] http2=false` 和 `[network] proxy_url`（doctor 明确报 `http/network is ignored`），managed config 锁死，代理只能靠环境变量。别浪费时间改 config.toml。
- **端到端验证（最关键，几 token 成本）**：`cd /root && env HTTPS_PROXY=http://127.0.0.1:7893 ... codex exec --skip-git-repo-check "Reply with exactly: LINK_OK"`，输出 `LINK_OK` 即服务端到 LLM 全链路通（实测 3,131 tokens）。Mac 端同理改用 7890 + managed codex 路径 + PATH，输出 `MAC_OK`。这不算付费语音调用，成本可忽略，是判断「修没修好」的黄金标准。
- 端到端通 + 两端 daemon 用对代理重启后，让用户在 iPhone 重新发一次消息验证；daemon 重启会清掉旧腐化连接，旧会话超时记录是历史，别被残留报错误导。

## 本机 Codex CLI / 登录态被误删后的恢复

清理磁盘把 `~/.local-node20`、`.codex` 当缓存删掉后，症状：`codex: command not found`、`codex login status` 不可用、`~/.codex/auth.json` 不存在、旧 remote-control/app-server 进程还在内存但 CLI 派不了新任务。**登录态无法从旧进程环境变量恢复**，必须用户本人重新授权；别在挖 token 上耗时间。

恢复 CLI（Mac）：
```
cd /tmp
curl -fsSL -x http://127.0.0.1:7890 https://nodejs.org/dist/v20.18.1/node-v20.18.1-darwin-x64.tar.xz -o node20.tar.xz
mkdir -p ~/.local-node20
tar -xJf node20.tar.xz -C ~/.local-node20 --strip-components=1
export PATH=$HOME/.local-node20/bin:$PATH
npm install -g @openai/codex@0.175.0 --registry=https://registry.npmmirror.com
~/.local-node20/bin/codex --version
```
- 默认 npm registry 会卡十几分钟；**直接用 npmmirror** 秒装。别单独装平台包（`@openai/codex-darwin-x64` 会 `removed 1 package`），主包带 registry 一次装好。
- 下载/安装走 Mac 代理 7890，服务端是 7893（见上）。
- 装完先 `codex --version`，再带代理做一次 `codex exec ... "Reply with exactly: LINK_OK"` 冒烟（见「请求超时」一节），确认链路通。
- 最后按「报告与交互纪律」跑 device auth、把授权链接发用户本人重新登录。没登录之前不要声称“可以派活了”。

## Codex 桌面 App 卡在毛玻璃加载界面（代理没起 / OpenAI 节点死）

症状：`/Applications/ChatGPT.app`（bundle id `com.openai.codex`，界面显示 ChatGPT Work）打开后一直停在 OpenAI logo 加载页，不报错。用户说的「Codex」就是它（另有 `~/.local/bin/codex` 是 CLI，别拿来顶）。

1. 先看 ClashX 在不在：`pgrep -fl ClashX`；不在就 `open -a ClashX` 等十来秒。关全部应用时退掉它、桌面版就一直卡毛玻璃。
2. 用 curl 判代理与节点（直连必 000）：`curl -s -o /dev/null -w '%{http_code}' --max-time 12 -x http://127.0.0.1:7890 https://chatgpt.com/`。顺手测 `https://www.youtube.com`——若 youtube 200 而 chatgpt/openai 全 000或连接后 TLS 握手超时，是节点对 OpenAI 不通，不是网络整体坏了，别去改系统代理。
3. 换节点走 ClashX 的 REST API（`127.0.0.1:9090`）。secret 在 `defaults read com.west2online.ClashX | grep api-secret`（字段带连字符，不是 config.yaml 里的）。`GET /proxies` 带 `Authorization: Bearer <secret>`，找 Selector 组 `🤖 OpenAI + Claude`，`PUT /proxies/<urlencode(组名)>` body `{"name":"<节点>"}`。实测 `Z 越南A01` 走 200；`Z 马来西亚A01 (香港中转)` CONNECT 隧道建了但 TLS 超时。换完 sleep 1 再 curl 验证，再试下一只。
4. 节点换通（200）后重启 App 才生效：`pkill -f "/Applications/ChatGPT.app/Contents/MacOS/ChatGPT"`（或 `kill $(pgrep -f ... | head -1)`）、sleep 2、`open -a ChatGPT`，等十几秒 `screencapture -x` 拉回来看是否出了主界面。
5. 别在用户机上开 Terminal 跑命令行版充数，用户要的是桌面 App。

## 报告与交互纪律（用户明确偏好）
- 需要本人做 ChatGPT 账号授权时，由我跑完 device auth 命令、把授权链接和验证码直接发给用户，不要让用户自己 SSH 去跑命令（原话"你别让我发，你给我连接"）。验证码和配对码只发用户本人，不落盘、不留存，用完清日志。
- 地区/连通性：用户定"不绕过服务地区限制"时，先把通道可行性查清并给结论，不要反复拿合规问题打断。用户说"地区方案不考虑、连通性你去解决"即授权直接解决，不再追问地区细节。
- 验证类报告严格分「官方文档支持 / 实测通过 / 未验证推测」三类；官方两份文档互相矛盾、相关功能请求仍 Open 时，不凭文档断言可行，标为需实测。配置存在≠生效，计划≠完成。
