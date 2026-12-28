# dsh-plugin 社区市场：系统诊断三通道全红排查

插件：`dsh-plugin`（包名就是 dsh-plugin，v2.x，repo github.com/dshplugin/dsh-plugin-hub，主页 dsh-plugin.org），和 `dshmarket`（dshmarket.com）是两套市场，别混。

## 诊断怎么跑的

- 路由：`lib/http/diagnostics.js` → `POST /dsh-plugin-hub/diagnostics`，NDJSON 流（`probe` 命令行 → `ok`/`fail` → `end`）。
- 每条探测在宿主机 spawn 子进程（`lib/services/probe.js`），6000ms 超时：
  - npm：`${registry}/dsh-plugin`，`registry = settings.npmRegistry || configuredNpmRegistry(profile)`；没配时读 env `npm_config_registry` 或在该 profile 目录执行 `npm config get registry`，读不到回退 `https://registry.npmjs.org`。
  - github：`git ls-remote --exit-code https://github.com/dshplugin/hello-dsh HEAD`（真握手，不是打网页）。
  - catalog：`curl -r 0-1023 https://api.dsh-plugin.org/plugins.zh.json`（只取 1KB，验证市场目录下载通道）。市场显示「收录 0 款」= 目录拉取（`lib/http/catalog.js` 的 `fetchViaCurl`，超时 60s，全量约 6MB）失败或没缓存。
  - `settings.proxy` 非空时多一行代理诊断（用该代理打 github.com）。
- 代理取值顺序：`hub-settings.json` 的 `proxy` → `systemProxy()`（macOS 读 `scutil --proxy`，Windows 读注册表）→ 环境变量 `HTTPS_PROXY` → 直连。Mac 上 `scutil --proxy` 常开着（HTTPEnable/HTTPSEnable=1 → 127.0.0.1:7890），所以诊断走 ClashX；要测代理本身得显式 `curl -x http://127.0.0.1:7890 ...`。
- 设置文件：`<profile 目录>/hub-settings.json`（不存在 = 全默认）。字段：checkUpdatesOnStart、enableNpmInstall、npmRegistry、registryFallback、proxy、logPath。
- 日志：`<profile>/hub.log`（`lib/services/log.js` 的 appendLog）。一次诊断写一条：
  `{"category":"diagnostics","event":"diagnostics.done","message":"连通性检测通过（3 个通道）"}` 或 `"连通性检测：x/y 个通道不可达"`。
  hub.log 还可能被别的 hub 插件写（有 `system.start` 的启动行），按 `category:"diagnostics"` 筛。
- 判定红在哪端：hub.log 无 `diagnostics.done` ⇒ 诊断请求没到这个 profile 的 DSH 服务（App 侧没发出/没到、或连的是别的 host/profile）。有记录且 3/3 不可达 ⇒ 宿主机网络/代理问题。

## 免 cookie 复测（绕开鉴权，直接调 probe 模块）

`POST /dsh-plugin-hub/diagnostics` 有 `requireTrustedPost`（同源 + 登录 cookie），裸 curl 返 `unauthorized` 或 403 `untrusted origin`，不等于通道不通。

用 App 自带 node（`.../runtime/primary-runtime/dependencies/node/bin/node`；`.../runtime/bin/node` 是 sh 包装，缺 `DSH_DESKTOP_NODE_EXECUTABLE` 时报 `exec: : not found`），在 Mac 上：

```bash
D="$HOME/.dsh/profiles/desktop/node_modules/dsh-plugin/lib/services/probe.js"
N="/Applications/DeepSeek Harness.app/Contents/Resources/runtime/primary-runtime/dependencies/node/bin/node"
env -i HOME="$HOME" PATH="/usr/bin:/bin:/usr/sbin:/sbin" "$N" --input-type=module -e "
const m = await import(\"$D\");
console.log(await m.probeUrl('https://api.dsh-plugin.org/plugins.zh.json','',6000,'0-1023'));
console.log(await m.probeUrl('https://registry.npmjs.org/dsh-plugin','',6000));
console.log(await m.gitLsRemote('https://github.com/dshplugin/hello-dsh','',6000));
console.log(m.systemProxy());"
```

输出都 `ok: true`（github 是 `status: 0`）⇒ 宿主机三条通道本身通，问题在请求到达 DSH 服务之前。

## 数字上留意

- 每条探测 6000ms 超时。catalog 的 range 探测实测约 5 秒（离阈值不远），网络抖动就可能偶发红；`curl` 直测一遍拿真实耗时对比。
- npm 这一行在没有 npm 的 PATH 下也能绿：回退 `https://registry.npmjs.org` 再探。

## 别踩的小坑

- 通过 `ssh mac` 跑命令时别写孤立的 `===`（zsh 会报 `== not found`），用 `echo "--- ..."`。

## 手机端是 webview 套壳时怎么分界

- 手机 App 里嵌的 DSH 网页（自家 App 的 webview 套壳）调的也是同一份服务端路由。判「请求到底有没有到 Mac」仍看 `~/.dsh/profiles/desktop/hub.log` 有没有新 `diagnostics.done`：没有就是没到服务端（webview 拦了/来源不符/登录态不一致），别在 Mac 网络配置上改。
- 顺手验入口链路：`curl -sk -o /dev/null -w '%{http_code}' https://<tailnet IP>:3443/` 返 401（未登录）= TLS 网关通；`-X POST .../dsh-plugin-hub/diagnostics` 返 403 untrusted = 同样是鉴权，不是断网。
- 对照法：让用户用 Safari 打开同一个 Mac DSH 地址、进插件市场点「立即诊断」。Safari 绿 = 套壳 WebView 那头的锅；Safari 也红且 hub.log 仍无记录 = 请求链路本身（登录态/token）的问题。webview 端同源 fetch 失败不会写 hub.log，不能拿日志空否掉「服务端跑过」。
