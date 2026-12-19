# 从社媒「技能包/资料包」线索扒到实物

适用：视频只说「技能包升级了 / 历史 N 大技能一起分享」，评论区刷「求发」，视频文案没给下载地址。目标是把包真正下到手、验过能用、落盘。

## 1. 扒作者站点（先看是不是 SPA）

```bash
curl -sL -A 'Mozilla/5.0' https://<site>/ -o home.html
# 只有 <div id="root"> + /assets/index-XXXX.js 就是 SPA
grep -oE 'assets/[A-Za-z0-9_.-]+\.js' home.html
curl -sL https://<site>/assets/index-XXXX.js -o index.js
```

在 bundle 里 grep：`catalog`、`json`、`skill-pack`、`skillpack`、`storage`、`supabase`、`下载`、`网盘`、`api/`。路由 chunk 名（如 `TiebanPage-xxxx.js`）暴露功能面，逐个抓同目录 chunk 再 grep。

## 2. 静态清单优先

清单常放根目录公开 JSON（例：`https://<site>/skill-packs-catalog.json`），无鉴权直接给出全部包的 `id / name / version / objectPath`。包本体在 storage 需登录：`/storage/v1/object/authenticated/<bucket>/<file>` 带用户 Bearer 才下得动；**用 anon key 请求返回 `Object not found`，不要误判文件不存在**。

## 3. Supabase 后端：走 API 注册

- bundle 里 `VITE_SUPABASE_URL` 被构建替换为同源代理（例 `/api/supabase`）；anon key 是 bundle 里的 `eyJ...` JWT（role=anon）。所有请求 headers：`apikey: <anon>` + `Authorization: Bearer <anon>`。
- `POST /auth/v1/signup {"email":..., "password":...}` → 200 带 `confirmation_sent_at` 即已发 OTP 信。
- 读信：用 `imaplib.IMAP4_SSL(host, 993)` 直连邮箱（Roundcube 域名通常 993 可直连），`login` 后 `select('INBOX')`，翻 INBOX 与 Junk。信里是 6 位数字码；信到得快（十几秒），先等再查。
- `POST /auth/v1/verify {"type":"signup","token":"<6位码>","email":...}` → 返回 `access_token`（用户 JWT）。
- 下载：`GET /storage/v1/object/authenticated/<bucket>/<objectPath>`，`Authorization: Bearer <用户 access_token>`，逐个包落盘。

## 4. 解压：容器里没有 7z/unrar 时

```bash
# 7zz 静态包同时支持 rar / 7z
curl -sL -C - -m 120 -o 7z.tar.xz 'https://www.7-zip.org/a/7z2501-linux-x64.tar.xz'
# 校验：curl -sI 看 content-length，文件大小必须等于它（-m 太短会截断，-C - 续传）
tar -xJf 7z.tar.xz && ./7zz x -y -o<outdir> pack.rar
```

注意解压二进制路径相对当前目录别写错（在子目录里跑时是 `../7zz`）。

## 5. 验收与落盘

- 跑包里的主脚本确认可用（Python 标准库能跑的优先实测一条）。
- 整包复制进 `/opt/data/workspace/03_Research/<包名>/`，写 README 索引（包名 / 子技能数 / 入口 SKILL.md / 合计子技能数）；原始压缩包留 `_原始压缩包/`。
- 注册账号（邮箱+密码）写 `<本机凭据文件>.md`（600），含登录地址与用途。
- 台账该条备注、`工具线索速查册.md` 的状态改成「已核实并下载」并写存放路径。

## 6. GitHub 旁证

GitHub 仓库搜索可能搜到同名/近名包（他人转发），但常已删：search 索引里有、`/repos/<owner>/<name>` 404。先 API 确认存在再引用，不把已删仓库当下载源。共享 IP 上未鉴权 search 易 rate limit，用 `<本机凭据文件>`。
