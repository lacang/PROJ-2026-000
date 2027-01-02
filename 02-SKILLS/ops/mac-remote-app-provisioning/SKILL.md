---
name: mac-remote-app-provisioning
description: "SSH 配 Mac 桌面 App 与升级"
version: 1.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [mac, ssh, defaults, keychain, tcc, launchagent]
---

# 通过 SSH 给 Mac 桌面 App 配模型、权限、自启

## When to Use

- 用户说「把 Mac 上那个 App 配好」而人不在屏幕前
- 要给第三方桌面 App 换模型、填 API key、开屏幕录制 / 辅助功能 / 麦克风 / 语音识别权限、设开机自启
- App 带 doctor / status 自检命令，可以自证配置生效

## 铁律

- **先回一句再开工**：用户等一两分钟就会急。接到活先回「正在配，几分钟」再开始 ssh 探测；连续多轮探测时每隔几轮插一句进度，别一串工具调用闷头跑到底再说话。报进度要报**分段结论**（如「热键已确认、卡在识别」），只说「在查」「在测」等于没说，用户会当成你什么都没干。
- **配置存在 ≠ 生效**：每改一处都用 App 自带 doctor/status 或真实调用验证（用 App 自己的 provider 代码发一次最小请求），再回话。
- **锁屏时别跟屏幕较劲**：login keychain 是锁的，合成键盘/鼠标事件被 lock screen 的 secure input 吞掉（osascript keystroke、CGEvent 都试不通，试 1 次不成就停）。判锁屏：`ioreg -n Root -d1 -a | grep -A1 CGSSessionScreenIsLocked`。
- **锁屏下要让 App 拿到 key**：把后端/helper 做成 LaunchAgent，key 放 `EnvironmentVariables`（plist chmod 600），App 设成连外部后端（如 `autoStartBrain=false`），不依赖 keychain。
- 凭据不进命令行参数、不回显：key 先落本地文件再 scp，用完 rm。

## 流程

### 1. 摸清 App 怎么读配置

`defaults read <bundle id>`、`~/.config/<app>/config.toml`、`~/Library/Application Support/<app>`，有源码就 grep `UserDefaults` / `forKey:` / `Keychain` / `config.py`。别猜键名。

### 2. 写配置

- defaults 写 Codable 结构体要写 JSON Data：python `json.dumps(obj, separators=(',',':')).encode().hex()`，再 `defaults write <bundle> <key> -data <hex>`。先读编码器的 CodingKeys 确认字段名和可选字段语义（比如缺 key 走默认值、显式 null 才是关）。
- OpenAI 兼容客户端接 Ark：`provider = "deepseek:<model-id>"` + `[base_urls]` 里 `deepseek = "https://ark.cn-beijing.volces.com/api/v3"`；模型 id 带日期后缀。
- 改完 `pkill -f "<App>.app/Contents/MacOS"` 再 `open <App>`（走 LaunchServices 的 GUI 会话），别直接跑二进制（那在 ssh 会话里，TCC/keychain 上下文不同）。

### 3. keychain（只在解锁时有意义）

`security unlock-keychain -p <pw> ~/Library/Keychains/login.keychain-db` 的解锁只跟当前 ssh 会话绑定，会话一断 keychain 又锁上；`security add-generic-password` 写进去的条目 App 在锁屏时读不到。锁屏时一律走 LaunchAgent 注入 env 的路线。

### 4. LaunchAgent 常驻后端

- plist 放 `~/Library/LaunchAgents/`，**chmod 600**（里面有 key），`RunAtLoad` + `KeepAlive`。
- 装载：`launchctl bootout gui/$(id -u)/<label> 2>/dev/null; launchctl bootstrap gui/$(id -u) <plist>`；验证：`launchctl list | grep <label>`、tail 日志、`lsof -nP -iTCP:<port> | grep ESTABLISHED`（应看到 App 和后端各一条连接）。
- **LaunchAgent 后端和 App 自启后端互斥**（Freefall 这类带 ownerToken 的 App）：设了 `autoStartBrain=true` 就让 App 自己起 brain，必须 `bootout` 并把 plist 改名 `.disabled`；否则登录时 LaunchAgent 先占了端口，App 当它是外来监听直接拒连。反过来要常驻就用 `autoStartBrain=false` 连外部 brain。

### 5. TCC 权限

- 先跑 App 自检看缺哪几项。两张库：用户级 `~/Library/Application Support/com.apple.TCC/TCC.db`（Microphone、SpeechRecognition、ListenEvent）；系统级 `/Library/Application Support/com.apple.TCC/TCC.db`（Accessibility、ScreenCapture），系统级要 sudo（Mac 密码在 `<本机凭据文件>.md`，用 `sudo -S` 从 stdin 喂，别放命令行）。
- **`csreq` 列不能为 NULL**：NULL 的行 tccd 直接忽略（写了也在库里，但 doctor 照样报缺）。复用 App 已有行的 csreq（哪怕是 auth_value=0 的拒绝行），没有就 `codesign -d -r- <app>` 取要求文本再 `csreq -r 文件 -b out` 生成。
- **改完必须确认 tccd 换了 PID**：`killall tccd` 常静默无效，用 `sudo kill -9 $(pgrep -x tccd)`，再重启 App 看状态。
- SQL、取 csreq、askpass 写法见 `references/tcc-grant.md`。
- 需要用户在 GUI 里点开关/输密码的授权（系统扩展、DriverKit）不在 TCC 库里，走 `mac-gui-remote-control` 的坐标点击 + CGEvent 键盘。

### 6. 验证

- doctor 里缺的项消失；App↔后端 ESTABLISHED；用 App 自己的 provider 代码发最小请求拿到回复。
- 语音：确认 App 在没有云端 STT key 时是否回退 Apple 本机语音（swiftc 小脚本查 `SFSpeechRecognizer.supportsOnDeviceRecognition`，中文 zh-CN 实测 true）。有回退就告诉用户不用开付费语音模型。

### 7. 升级 Mac 上的 App / CLI（SSH，无人值守）

- **先查最新版**（在服务器上查 npm 即可）：`npm view @deepseek-ai/dsh version`、`npm view @openai/codex version`。
- **DSH 桌面端（Intel Mac）**：官方 `download.deepseek.com` 的 DMG 只有 Apple Silicon；Intel 机用社区构建 `github.com/coldmountein/deepseek-harness-intel` 的 releases（`/releases/latest` 里取 `deepseek-harness-*-mac-x64-unsigned.dmg`，名字带 unsigned）。装法：`defaults read "/Applications/DeepSeek Harness.app/Contents/Info.plist" CFBundleShortVersionString` 读现版 → `ditto -c -k --keepParent` 把旧 App 备份成 zip 到 `~/dsh-upgrade-backup-<日期>/` → `pkill -f "DeepSeek Harness"` → `hdiutil attach -nobrowse` → 删旧 App、`cp -Rp` 新的 → `xattr -dr com.apple.quarantine` + `codesign --force --deep --sign -` → `hdiutil detach`。用户数据在 `~/.dsh/`（profiles: desktop/headless/web）不在 App 包里，换 App 不动配置。
- **Codex CLI**：Mac 上没有 node/npm，`codex` 是独立二进制：`/usr/local/bin/codex` 和 `~/.local/bin/codex` 都是指向 `~/.local/libexec/codex/<版本>/bin/codex` 的软链。升级从 GitHub release 下 `openai/codex` 标签 `rust-v<版本>` 的 `codex-x86_64-apple-darwin.tar.gz`（Intel）→ 解包出 `codex` → 复制到 `~/.local/libexec/codex/<新版本>/bin/codex` → 改两条软链 → `xattr -dr com.apple.quarantine`。
- **装第三方 .pkg（Tailscale 这类）**：在服务器下包（Mac 上 curl `pkgs.tailscale.com` 返 502，服务器能通），`ssh mac 'cat > /tmp/x.pkg' < x.pkg` 传 22MB 没问题；装包要管理员授权（本机密码不要写进命令行参数）。装包返回 0 只说明 App 到了 /Applications，**不等于能用**：带网络扩展的 App 还要用户在 GUI 里批准系统扩展，先 `systemextensionsctl list` 看对应 bundle 状态，`[activated disabled]` 就是没批、`[activated enabled]` 才算生效；没批前 `tailscale up --auth-key=…` 会一直挂着不返回，必须用本机 `timeout` 包住。
- **验收**：`defaults read <Info.plist> CFBundleShortVersionString` 和 `/usr/local/bin/codex --version` 都等于目标版本号才算完；后台装完记得 `open -a "DeepSeek Harness"` 把 App 拉起来。
- 下载大文件（DMG 300MB+、tar.gz 130MB+）加 `curl -fL --retry 3`，整个流程放后台跑，别占对话。
- 下载卡住/龟速：先试直连——`env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY -u ALL_PROXY -u all_proxy curl -L --fail --retry 8 --retry-all-errors -C - -o <file> <url>`（走代理可能只有几 KB/s 还频繁超时，直连可到几百 KB/s）；`-C -` 对 nightly.link 这类 GitHub Actions 产物镜像同样续传有效，续传前 `stat -f '%z' <file>` 看已有字节。下完必须核对官方大小 + `shasum -a 256` 一致才算完成，别只看 curl 退出码。用户说「下好放系统下载文件夹」就 `mv` 到 `~/Downloads/` 并 `ls -la` 回读。
- 关桌面 App：`osascript quit` 与 `kill -TERM` 都可能不退出（`pgrep -f "DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness"` 还在），`kill -9 <pid>` 才掉；`open -a "DeepSeek Harness"` 拉起后 `pgrep` 确认新 PID。

### 8. GitHub 拉不动时给 Mac 配代理（ClashX 装着但没跑）

- 症状：`ssh mac 'curl -m 60 https://github.com/.../releases/download/...'` 挂满超时。`~/.zshrc` 里明明有 7890 的 export 块（带 `if nc -z 127.0.0.1 7890` 门），但 `lsof -nP -iTCP:7890 -sTCP:LISTEN` 空 = ClashX 没启动，块直接跳过。
- 起代理：`ssh mac 'open -a ClashX'`（走 GUI 会话），等 5~6 秒再看 7890 有 Listen；`curl -sI -x http://127.0.0.1:7890 -m 15 https://github.com` 回 `200 Connection established` 才算通。
- **.zshrc 只对交互 shell 生效**，桌面 App（如 DSH 的 bash 工具）抓不到 7890，必须另落两处：`~/.curlrc` 写 `proxy = "http://127.0.0.1:7890"` + `noproxy = "localhost,127.0.0.1,::1,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,*.local,*.cn,<服务器IP>"`（服务器直连，别把 ssh/内网绕进代理），以及 `git config --global http.proxy` / `https.proxy`。改完实测一条 range 下载看速度（走代理 1MB/s 以上）。
- ssh 到 Mac 的命令跑在 zsh 里：`echo ===` 会触发 glob 报 `no matches found`，分隔符写 `echo '---'`（带引号）。

## 坑

- doctor 在 ssh shell 里跑会报 "API key not set"——那只是 shell 没 export，不代表后台 daemon 没 key；看 daemon 日志里 `uses DEEPSEEK_API_KEY, from this environment` 这类 note。
- 系统库里有 `auth_value=0` 的旧行 = 之前被拒过，直接 update 成 2，别新插一行冲突。
- 快捷键撞系统输入法（⌃Space）时，App 的自动挪位可能只在已有保存设置时才生效；用 defaults 写一份完整 JSON 设置显式改掉。**用户不会按组合键、要求「一个键」时，只有功能键（F1–F20）合法**（App 的 ShortcutRules 拒绝无强修饰键的普通键，加载时会静默重置回默认）：把 `companion.talk` 写成功能键码 + 空 modifiers，并 `defaults write NSGlobalDomain com.apple.keyboard.fnState -bool true` 让 F 键不按 fn 直接发码（亮度/音量键会因此要按 fn，要告知用户）；改完重启 App 读回 `companion` 确认没被重置。
- `defaults write` 的数组/JSON 编码写错不会报错，读回 `defaults read` 核对。
- **App 自启的 brain 不在 `open` 时起，等用户第一次按住说话键才起**：`open` 后 `lsof -nP -iTCP:8765 -sTCP:LISTEN` 空是正常，不是启动失败；确认 App 在跑用 `pgrep -fl Freefall`（`pgrep -f freefall` 小写匹配不到 `Freefall.app`）。
- **`open -a ~/Applications/X.app` 不生效**（`-a` 接的是 App 名，不是路径）：用 `open ~/Applications/X.app` 或 `open -a Freefall`，开完 `pgrep -fl` 验证进程真在。

## 参考

- `references/tcc-grant.md` —— TCC 两张库的 SQL、csreq 取法、验证
- `references/freefall.md` —— Freefall（ai.freefall.app）具体配置值、中文语音全套 defaults、两种 brain 模式、STT 链路与本地 shim 修法
- `scripts/ark_stt_shim.py` —— 本机 OpenAI 兼容 `/v1/audio/transcriptions` shim，转发到方舟音频理解模型（Freefall 设 `stt = "openai-compatible:doubao-audio"` 指向它）
