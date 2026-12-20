# Mac 上 Apple ID / iCloud 报「未知错误」

触发：用户说在 Mac 系统设置里输了 Apple ID 密码，还是弹「发生未知错误」/ 反复要密码 / iCloud 不同步。

## 第一步：先查是不是 OCLP 老机型 + 错误码 -22410（已实证的根因）

1. `nvram 4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102:opencore-version` 有值＝这台跑在 OpenCore 上（如 MacBookPro12,1 跑 macOS 15.8.x）。`sysctl -n hw.model` 看机型。
2. 抓输密码那一刻的 akd 日志（窗口 10 分钟，脚本 scp 跑，见主文件坑）：
   `log show --last 10m --style compact --predicate 'process == "akd"' | grep -iE '22410|selected protocol key|SRP|login error'`
   命中 `SRP authentication with server failed! ... com.apple.AppleIDAuthSupport Code=2` / `selected protocol key missing` / `Attempting to show login error: ... -22410` → **根因确定**：`/var/db/fpsd/adi/adi.pb` 设备认证文件过期，苹果 SRP 握手响应缺字段，界面就红字「发生未知错误」。和密码无关，重输多少次都一样，也不关网络/代理/时钟的事。
3. 修复（取自 github `yoy123/OCLP-Apple-Account-Fix` 的 `reset-apple-account.sh`，脚本里有一个 `Proceed? [y/N]` 交互）：
   - 下载 raw 脚本到容器 scratch，`scp` 到 `mac:/tmp/reset-apple-account.sh`。
   - 本地写一个 600 输入文件：第一行 sudo 密码（Mac 开机密码在 `.credentials.md` 备注里，别回显），第二行 `y`。
   - `ssh mac 'sudo -S -p "" bash /tmp/reset-apple-account.sh' < 本地输入文件`。
   - 脚本会：`pkill` App Store / System Settings → 把 adi.pb 移到 `/var/db/fpsd/adi/.reset-backup.XXXX/adi.pb`（备份，不删）→ `launchctl kickstart -k` 重启 `system/com.apple.adid`、`gui/$uid/com.apple.akd`、`gui/$uid/com.apple.appleaccountd` → 打开 App Store。
   - 让用户**在 App Store 左下角登录**（不是系统设置里的 Apple ID 面板），账号密码输完可能要 6 位验证码；登录成功后再回系统设置看 Apple ID / iCloud。
   - 验证：`pgrep -lf 'adid|akd|appleaccountd'` 是新 PID、App Store 进程在、`/var/db/fpsd/adi/` 里旧 adi.pb 已不在原位。别只看脚本 exit 0。
   - 没修好之前别急着退到「退出 Apple ID 重登」——先确认日志里不再出 -22410。

## 重置 adi.pb 之后仍失败：看流程卡在哪一步

adi.pb 重置只解决 SRP 握手。日志里 -22410 消失、密码被接受、苹果把验证码推到信任设备（手表/手机）——这是进展，不是修好了。

- 用 akd 的 signpost 判断卡点：`grep -iE 'ServerDrivenSecondaryAction|trustedDeviceSecondaryAuth|secondaryAuth'`。
  - `BEGIN [50]: ServerDrivenSecondaryAction  ActionKey=...trustedDeviceSecondaryAuth` → 约 30 秒后 `END ... Error=...-7019`，同时 `Request to show server UI came back with error: AKAuthenticationError Code=-7019`：Mac 上输 6 位验证码的「服务器界面」开了约 30 秒就失败，App Store 随即弹回「发生未知错误」。
  - 处置：让用户先把手表上的码盯住，Mac 弹出验证码框后 30 秒内输完；同时问清「输完密码后 Mac 上到底有没有出现输验证码的框」——没出现是 UI 没弹出，不是码错。这一步尚未实证修好，别对用户说已解决。
- akd 收到 `response_status=503` + `got more data: 190 bytes` + `AppleIDAuthSupport: setError: 6:SendRequestAndCreateResponse: Failed to parse the response` → 苹果 GSA 边缘拒了这个请求，不是网络断。在 Mac 上只换 `X-Mme-Client-Info` 一个头探测：

```bash
for hdr in '<MacBookPro12,1> <macOS;15.8.4;24H326> <com.apple.AuthKit/1 (com.apple.akd/1.0)>' '<MacBookPro12,1> <Mac OS X;15.8.4;24H326> <com.apple.AuthKit/1 (com.apple.akd/1.0)>'; do
  code=$(curl -s -o /tmp/g.out -w '%{http_code}' --max-time 10 -X POST --data-binary t -H "X-Mme-Client-Info: $hdr" https://gsa.apple.com/grandslam/GsService2)
  echo "$code | $(wc -c < /tmp/g.out) bytes | $hdr"
done
```

  `<macOS;` 回 503（190 字节 HTML）＝被边缘拒；换 `<Mac OS X;` 回 401/404（约 172 字节）＝到了 GSA。系统 akd 发哪个标签由系统自己定，这条只用来判定是否被边缘挡，别去改 SystemVersion.plist 或系统文件。

## 其余诊断（排除用，按顺序）

1. 账号状态：`defaults read MobileMeAccounts | grep -iE 'LoggedIn|NeedsPassword|Name ='`
   - `LoggedIn = 1` 但某个 service 带 `MSNeedsPassword = 1`（如 `PHOTO_STREAM`）＝ 账号还在，但该服务凭据失效要重新验证。
2. 网络：`scutil --proxy` 确认没系统代理；`curl -s -o /dev/null -w '%{http_code}\n' https://appleid.apple.com` 有 HTTP 响应（403/404 也算通）即可。
3. 时钟：`sntp time.apple.com` 看偏差，秒级没问题；差几分钟先修时钟（主文件坑里有 sntp 持续变慢的根治）。
4. 关键日志（窗口 ≤15 分钟，写成脚本 scp 跑）：
   - `log show --last 15m --style compact --predicate 'process == "accountsd"' | grep -i 'declined an identical'`
   - 命中 `The user has declined an identical request to renew credentials for <acct> within the past 24 hours. Suppressing the password prompt and failing immediately.` → 续期失败后 accountsd 记下「已拒绝」，24 小时内不再弹密码框、直接失败。**这是症状不是根因**，`killall accountsd` 也清不掉（重启后日志照样出现）。别把它当第一步结论。
   - `log show --last 15m --style compact --predicate 'process == "akd"' | grep -iE '401|AKAuthenticationError|reauth'`
   - 典型：`AKAuthenticationError Code=-7026` + HTTP 401 + `Unable to reauthenticate with nil authenticationHandler` → 存着的 token 过期被苹果拒了。
5. 看当前屏幕确认 UI：`screencapture -x /tmp/shot.png` 拉回来看；`AppleIDSettings` appex 日志里 `Purged keychain reader` 常是密码框出现的时刻，之后紧跟的 akd 错误才是用户看到的那次失败。

## 注意

- 别把 401 当「密码错」让用户反复重输；也别在聊天里让用户发密码。
- 汇报时把证据摆出来：OCLP nvram 值、-22410 日志原文、哪个 service MSNeedsPassword、网络/时钟都正常。
- 用户会注意到后台自动化（Freefall / WorkBuddy / edge-cdp 这类会截屏、带 TCC 权限的）在跑并质疑干扰——排查前先把这类自启停掉（`launchctl bootout gui/$(id -u)/<label>` + `pkill`），但 `com.hermes.tunnel` 是反向隧道，永远别碰。
