# 从没有 gh 的容器里接 GitHub 私有仓库

用 OAuth device flow + 纯 HTTP 完成授权，不依赖 `gh` 二进制。适用于：headless 容器、无 sudo、没有 `GITHUB_TOKEN`、宿主机的授权看不见。

---

## 0. 先分清三件事

| 问题 | 怎么确认 |
|---|---|
| 容器能不能连 GitHub？ | `curl -sS -o /dev/null -w '%{http_code}' --max-time 10 https://api.github.com` → `200` |
| 容器里到底有没有凭据？ | 查 `$HOME/.config/gh/hosts.yml`、`$HOME/.git-credentials`、`$HOME/.netrc`、`$HOME/.ssh`、`env | grep -i github`、`grep '^GITHUB_TOKEN=' $HERMES_HOME/.env` |
| 宿主机上的授权能不能用？ | `findmnt -T $HERMES_HOME -o TARGET,SOURCE` —— 只有挂载点内的目录是共享的，宿主机 `~/.config/gh` 与 `~/.ssh` 在容器里**完全不可见** |

只要第二行全空、第一行是 200，就说明「网络通、只差凭据」，直接走下面流程，不要去装 `gh`（release 资源走 CDN，速度常远低于 API，下载十几 MB 可能几十分钟）。

---

## 1. 申请 device code

```python
import json, urllib.request, urllib.parse
CLIENT_ID = "178c6fc778ccc68e1d6a"   # GitHub CLI 的公开 client_id
body = urllib.parse.urlencode({"client_id": CLIENT_ID, "scope": "repo read:user"}).encode()
req = urllib.request.Request("https://github.com/login/device/code", data=body,
                             headers={"Accept": "application/json", "User-Agent": "hermes-agent"})
d = json.load(urllib.request.urlopen(req, timeout=20))
# d["user_code"]、d["verification_uri"]、d["expires_in"]（约 900 秒）、d["interval"]
```

把 `verification_uri` + `user_code` 给用户。**只请求需要的 scope**：私有仓库读写用 `repo`，认身份用 `read:user`；不要 `admin:org`、`delete_repo`。

---

## 2. 让用户在**系统浏览器**里确认（这一步最容易翻车）

把链接发到微信/Telegram 之类的聊天里时，明确写一句：**「长按链接 → 在浏览器中打开，不要在应用内置浏览器里完成」**。

内置 webview 里 GitHub 的 OAuth 页面常常卡在登录态或按钮点不动，而轮询那边只会一直返回 `authorization_pending`——看起来像「用户没点」，实际是流程压根没走完。判断依据：

- `authorization_pending` 持续几十次不变 → 没完成确认（不是过期，过期会返回 `expired_token`）
- 直接重新申请一个 code 并把「用系统浏览器」说清楚，比让用户反复重试旧 code 快

成功的页面标志是绿勾 + `Congratulations, you're all set!`。

---

## 3. 轮询取 token 并落盘

```python
# 轮询 POST https://github.com/login/oauth/access_token
#   client_id / device_code / grant_type=urn:ietf:params:oauth:grant-type:device_code
# 错误码：authorization_pending（继续等）/ slow_down（间隔 +5s）/ expired_token / access_denied
import os
p = "<本机凭据文件>"                       # 工作区之外
fd = os.open(p, os.O_WRONLY|os.O_CREAT|os.O_TRUNC, 0o600)
os.write(fd, tok.encode()); os.close(fd); os.chmod(p, 0o600)
```

**落位规则：放到工作区根目录之外、但仍在持久挂载点内。** 工作区里的 `.gitignore` 管不到这一步——文件根本不在仓库扫描范围，这比依赖忽略规则更安全。别把 token 写进 `$HOME`，`$HOME` 可能不在挂载点上，容器重启就没了。

---

## 4. 给 git 配凭据（不要把 token 塞进 remote URL）

```bash
python3 - <<'PY'
import os
tok = open("<本机凭据文件>").read().strip()
p = "<本机凭据文件>-credentials"                    # 同样在工作区之外
fd = os.open(p, os.O_WRONLY|os.O_CREAT|os.O_TRUNC, 0o600)
os.write(fd, f"https://x-access-token:{tok}@github.com\n".encode()); os.close(fd)
os.chmod(p, 0o600)
PY
cd <workspace>
git config --local credential.helper "store --file=<本机凭据文件>-credentials"
```

`remote` 本身保持干净：`git remote add origin https://github.com/<user>/<repo>.git`。
把 token 拼进 URL 会让它出现在 `git remote -v`、进程列表、报错信息里。

---

## 5. 建私有仓库 + 首推

```python
# POST https://api.github.com/user/repos
{"name": "<repo>", "description": "...", "private": True, "has_issues": True,
 "has_wiki": False, "auto_init": False}
```

```bash
cd <workspace>
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git push -u origin main
```

`auto_init: false` —— 让远端保持空仓，否则首推会遇到 unrelated histories。

---

## 6. 推送后必须验的四件事

```python
# a) 可见性
r = GET /repos/<user>/<repo>          # r["private"] 必须为 True
# b) 匿名访问（真正的私有证明）
GET /repos/<user>/<repo> 不带 Authorization   → 期望 HTTP 404
# c) 远端文件树里没有敏感文件
t = GET /repos/<user>/<repo>/git/trees/main?recursive=1
[f for f in files if f.endswith((".env",".key",".pem",".db",".log",".sqlite"))]  → 必须为空
# d) 本地与远端同一 commit
git rev-parse HEAD == git rev-parse origin/main
```

只有 (b) 返回 404 才能说「是私有的」。看到 `private: true` 就宣布私有不够——要有一个**不依赖返回值**的旁证。

---

## 7. 坑

| 坑 | 机制 | 做法 |
|---|---|---|
| 用户在应用内置浏览器里点 OAuth 链接 | webview 的登录态与系统浏览器是两套，流程走不完却只表现为 `authorization_pending` | 发链接时直接要求「在浏览器中打开」 |
| 反复轮询旧 code | code 约 900 秒有效，但用户可能早就关了页面 | 等几十秒没动静就换新 code，别让用户重试旧的 |
| 为装 `gh` 反复续传 | release 资源走 CDN，与 API 不同链路，速度可能差两个数量级 | 直接用 HTTP device flow，根本不需要 `gh` |
| 把 token 写进工作区再 `.gitignore` | 忽略规则只挡已跟踪路径的提交，防不住 `git add -f`、防不住别处复制 | 放工作区根目录之外 |
| token 拼进 remote URL | 会出现在 `git remote -v`、`ps`、报错输出里 | 用 `credential.helper store --file=...` |
| 以为宿主机授权可以复用 | 容器只挂载指定目录，宿主机 `~/.config/gh`、`~/.ssh` 不在其中 | 先 `findmnt -T $HERMES_HOME` 确认挂载范围，再决定要不要重新授权 |

---

## 8. 授权范围与后续维护

- device flow 拿到的 token 是 `repo` **全范围**，无法像 fine-grained PAT 那样限到单仓。需要更小粒度时改用 fine-grained PAT（单仓库 + `Contents: Read and write` + 90 天）。
- OAuth token 不过期，泄露后要手动吊销：GitHub → Settings → Applications → Authorized OAuth Apps。
- 吊销/换 token 后，同步更新 `.github_token` 与 `.git-credentials` 两处，否则 git 会用旧的报 403。
