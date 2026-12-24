# 给 DSH 装社区插件（服务器 + Mac 双端）

适用：评估/安装 npm 上的 DSH 插件（`dsh-ops`、`dsh-thinking-levels`、`dsh-vision-router`、`dsh-help-me-to-ask` 这类包）。插件本身是 npm 包，装法是把包加进某个 profile；两端 DSH 版本常不一致，这是最先踩的坑。

## 0. 先拿两端版本，再对 engines.dsh

```bash
# 服务器
PATH=<本机凭据文件>/bin:$PATH DSH_HOME=<本机凭据文件> dsh --version
# Mac：app 内 CLI，app 可能已自动升级；别信 ~/.dsh/dsh-runtimes/*/runtime.json 里的 desktopVersion（会是旧值）
ssh mac '"/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" --version'
```

然后看插件声明能挂哪个 DSH：

```bash
npm view <pkg> versions --json | tail
npm view <pkg>@<ver> engines.dsh peerDependencies --json
```

最新版不兼容就退到兼容区间里最高的那版，用 `--save-exact` 钉死。例：DSH 0.2.2-rc.5 上 `dsh-ops@0.5.11` 要求 `>=0.2.3-0` 装不了，退到 `0.5.7`（`>=0.2.2-rc.1 <0.2.3-0`）；DSH 0.3.0-rc.4 用最新。许可也在这步看：npm 的 `license` 可能是 NOASSERTION 或 MIT+附加条款（署名/非商用），别只看 README 的徽章。

## 1. 服务器：装进实际在跑的 profile

```bash
export PATH=<本机凭据文件>/bin:$PATH DSH_HOME=<本机凭据文件>
cd <本机凭据文件>/profiles/headless && dsh plugin --profile headless add --save-exact <pkg>@<ver>
cd <本机凭据文件>/profiles/web      && dsh plugin --profile web      add --save-exact <pkg>@<ver>
```

- 哪些 profile 要装：`headless`（`dsh_bridge.sh` 派单用）、`web`（3080 工作台用）。先 `ps -eo pid,args | grep 'dsh web'` 确认哪个在跑。
- `dsh plugin` 底下是 pnpm（store 在 `/opt/data/home/.local/share/pnpm/store`），peer 警告大多可忽略；装完看 `plugin --profile X list`。
- 备份：`<本机凭据文件>/backups` 属 root 写不进，写到 `/opt/data/cache/backups/dsh-plugins-<日期>/<profile>/`（package.json、pnpm-lock.yaml、cordis.patch.yml）。

## 2. Mac 桌面端

```bash
D="/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh"   # POSIX sh 启动器，别用 node 去解释它
export DSH_HOME="$HOME/.dsh"
export PATH="$HOME/.dsh/dsh-runtimes/dsh-primary-runtime/dependencies/node/bin:$HOME/.dsh/dsh-runtimes/dsh-primary-runtime/dependencies/pnpm/bin:$PATH"
cd ~/.dsh/profiles/desktop && "$D" plugin --profile desktop add --save-exact <pkg>@<ver>
```

- Mac 上 `dsh` 不在 PATH，node/pnpm 也不在 PATH（都在 app 的 runtime 目录里）；`timeout` 命令 Mac 没有，别包一层。
- `desktop` profile 由 Electron 应用独占：`dsh --profile desktop --dump-config` 会报 `profile "desktop" is managed exclusively by the Electron application`，验证只能看 `package.json` 的 `dsh.profile.bundles` 有没有新插件、以及 `plugin --profile desktop list`。
- 生效要重启桌面 app。重启前先看是否有人在用：`~/.dsh/sessions/*/*/session.v4.jsonl.zstd` 的 mtime、`~/.dsh/bridge/logs/out.log` 的 mtime；最近几分钟还在写就別重启，告诉用户「重启桌面端生效」。

## 3. 验证（装完立刻做）

1. `dsh plugin --profile <X> list` 看包在。
2. `dsh --profile <X> --dump-config | grep -E '^# == <pkg>'`（headless/web 可用；desktop 不行）。
3. 端到端：`bash /opt/data/scripts/dsh_bridge.sh "只回答：现在你能调用的工具名有哪些，一行逗号分隔，不解释"`，插件的新工具（如 `ops_glob`/`ops_grep`/`ops_status`）出现在答案里才算真加载。
4. web：重启后 `curl -s -o /dev/null -w '%{http_code}' http://172.17.0.2:3080/` 返回 401 正常。

## 4. 重启服务器 dsh web（有中断窗口，先跟用户说一句）

```bash
kill $(cat /opt/data/cache/dsh-web.pid); sleep 3
/bin/bash /opt/data/cache/start_dsh.sh        # 注入 key、写 pid、同步 token URL
sleep 12; curl -s -o /dev/null -w '%{http_code}\n' http://172.17.0.2:3080/   # 期望 401
ps -eo pid,args | grep 'dsh web' | grep -v grep   # 只能剩一个
```

用 `start_dsh.sh` 起，别手敲 `dsh web`（key 环境和 token 同步都在脚本里）。

## 5. 坑

- **插件启动日志混进桥接答案。** 有的插件（如 dsh-thinking-levels）启动时往 stdout 打 `[dsh-thinking-levels] settings service face: ...`，而 `dsh_bridge.sh` 是把 stdout 当答案转发。在该脚本的 dsh 调用后加 `| sed -E '/^\[dsh-(thinking-levels|ops|vision-router)\]/d'` 过滤插件前缀行。
- **评估插件按三件说：用处、代价、风险。** 代价看：额外系统提示词（dsh-ops 约 1000 token、会隐藏官方工具）、包体积（dsh-ops 约 71 MB）、许可附加条款（署名/非商用）。风险看：是否把内容发第三方（视觉类插件默认视觉链会把图片发给远程免费服务，私密图不能走）、是否要额外代理层（跨 agent 的上下文压缩插件常要另起 proxy/CLI，改动面大）、热评里的 bug 抱怨。功能主张以 npm description / README 为准，不看视频里的字幕卡。
- **不该因为一条插件就顺手升主机 DSH。** 服务器和 Mac 版本不同步时，按各自兼容区间钉版本；主机升级另开一件事，要对齐已装的全部插件。
- **协议前缀**：服务器上有些进程读不到 `v.douyin.com` 之类，走代理时不带 `-x` 也行；npm 装插件直接能连，不用代理。
