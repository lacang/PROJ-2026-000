# 桌面客户端安装：受限网络下载 + Mac dmg 落地

## 一、GitHub release 大文件下载（几十 MB 以上）

卡住这类下载的根因通常是代理和并发，不是带宽。按此顺序，别一个个试完整下载。

### 1. 并行探源，一次探全

对每个候选发 range 请求，只要状态码和文件头，不拉完整文件：

```bash
URL="https://github.com/<owner>/<repo>/releases/download/<tag>/<file>"
probe(){ code=$(curl -sS -o /dev/null -w "%{http_code}" -r 0-100 --max-time 10 -L "$1" 2>/dev/null); len=$(curl -sSI --max-time 10 -L "$1" 2>/dev/null | grep -i content-length | tail -1 | tr -d '\r'); echo "$code | $len"; }
# 依次传入：官方直连、https://gh-proxy.org/$URL、https://ghfast.top/$URL、https://gh-proxy.com/$URL …
```

判据：返回 206/200 **且** content-length 等于 release API 报的官方文件大小，才算可用源。实测可用镜像：`gh-proxy.org`、`ghfast.top`、`gh-proxy.com`；常不通的：官方直连、`github.moeyy.xyz`、`gh.llkk.cc`、`hub.gitmirror.com`。

### 2. 清代理，单源裸拉

大文件挂在全局代理上容易中途断流（TLS unexpected eof / HTTP/2 stream error / 几小时才几 MB）。清掉环境变量走镜像：

```bash
env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY -u all_proxy -u ALL_PROXY \
  curl -sS -L --max-time 300 --retry 3 -o <out> "https://gh-proxy.org/$URL"
```

- 与「git clone 小仓库用 git 级代理」不冲突：大文件裸连镜像，git clone 小仓库用代理，按场景分。
- **不要并发分块**：多块并发实测只有少数块在动。单源裸连 10 秒可下几十 MB，足够快。
- 下载前先测速：`curl --max-time 10 -o /tmp/spd <url>`，看 10 秒字节数估总时长再定策略。
- 下完 `stat -c %s` 校验字节数等于官方大小，不等就换备用源重下。

## 二、Mac dmg 装成原生 app

```bash
scp <dmg> "mac:$HOME/<dmg>"
ssh mac 'bash -s' <<'EOS'
cd "$HOME"
hdiutil attach -nobrowse "$HOME/<dmg>" >/dev/null 2>&1 || { echo MOUNT_FAIL; exit 1; }
APP=$(find /Volumes -maxdepth 3 -name "<App>.app" -type d 2>/dev/null | head -1)
rm -rf "/Applications/<App>.app"
cp -R "$APP" /Applications/ 2>/dev/null || cp -R "$APP" "$HOME/Applications/"
hdiutil detach "$(echo "$APP"|cut -d/ -f1-3)" >/dev/null 2>&1 || true
xattr -dr com.apple.quarantine "/Applications/<App>.app" 2>/dev/null || true
mkdir -p "$HOME/.dsh"
# key 从服务器安全位置读取，base64 传，绝不进日志/回复/总结
printf '%s' "$KEY_B64" | base64 -D > "$HOME/.dsh/.env"
chmod 600 "$HOME/.dsh/.env"
open -a "/Applications/<App>.app"
sleep 10; pgrep -fl "<App>" | head
EOS
```

- `xattr -dr com.apple.quarantine` 不能省，否则双击报「来自不明开发者，无法打开」。
- cp 到 /Applications 失败（无写权限）再退 ~/Applications，启动命令两条路径都试。
- 只看 `pgrep` 到进程不算装好：自己 `screencapture -x` 截图 scp 回来 vision 核实图标和窗口。
- **`scp mac:$HOME/<file>` 会把 `$HOME` 在服务器本地展开成 `/opt/data/home`，Mac 上没这个目录，直接 `No such file or directory`。** 目标是 Mac 就写 `mac:~/<file>` 或绝对 `/Users/<user>/<file>`。
- **`.dsh/.env` 里只能放 key，绝不能放 `DSH_TELEMETRY_DISABLED`。** dsh 启动时会拒绝并弹「应用无法启动或已意外停止」：`only the launching environment may set`。这类决定启动路径/联网的变量只认启动环境（`export`），不认 .env；写多一行就崩，删掉重启即可。
- **重启前先清残留实例**：`pkill -9 -f "<App>.app/Contents/MacOS"`，确认进程数为 0 再 `open -a`。老崩溃弹窗不关会把新窗口挡在后面，截图只看到弹窗；崩溃日志目录残留数应为 0 才算干净。
- Intel + macOS 12 上 dsh 桌面端有社区构建 `bgy8023/deepseek-harness-macos-intel` 的 `DeepSeek-Harness-*-mac-x64.dmg`（实测 0.2.2-rc.1 能起）。这跟 Hermes 官方桌面端只支持 Apple Silicon + macOS 13+ 是两码事，别混。
- 装好后要控制这个 app：**先查 bundle 里有没有自带 CLI**（`Contents/Resources/runtime/cli/bin/` + 配套 node），有就用命令行，别上来做 GUI（判据和坑见 `mac-gui-remote-control` 的「开工前先判」）。只有 CLI 不存在或实跑不可用时才走 GUI 坐标点击 + CGEvent 打字。

## 三、dsh web 的访问门（仅当用户接受 web 时备查）

`dsh web --port 3080` 默认 401，要带启动日志打印的一次性 token：`http://127.0.0.1:3080/?token=<token>` 才 303 放行。服务器上的 web 可用 SSH 反向隧道映射到 Mac 本地：

```bash
ssh -N -R 3080:127.0.0.1:3080 mac   # Mac 的 127.0.0.1:3080 即服务器 dsh web
```

用户明确拒绝网页版时这套只作技术备查，别主动推。
