# icloudpd 选项与资产身份（v1.36.x 实测 `--help`）

## 安装形态（影响架构）

- PyPI wheel 装完后 `site-packages/icloudpd/icloudpd` 是编译后的 ELF 二进制，包内无 Python 模块可 import。**不要 import icloudpd**。
- 枚举/统计资产：另装 `pyicloud_ipd`（同上游库，有 wheel），或先用 CLI 的 `--only-print-filenames` 拿清单。

### 用 pyicloud_ipd 枚举资产（实测可用做法）

PyPI 的 `pyicloud_ipd 0.9.9` wheel 在 Python 3.12+ 跑不起来（依赖 `future` → `imp` 已移除、旧 `keyring` 用 `from collections import Callable`），而且它的 `PyiCloudService` 写死 `www.icloud.com`、不支持 `--domain cn`，拿它连大陆账号只会得到 `Invalid email/password combination` / `Unknown reason` 这种假失败。改用 icloudpd 仓库里的新版源码包：

```bash
git clone --depth 1 https://github.com/icloud-photos-downloader/icloud_photos_downloader.git /tmp/icloudpd_src
SP=venv/lib/python3.14/site-packages
rm -rf $SP/pyicloud_ipd && cp -r /tmp/icloudpd_src/src/pyicloud_ipd $SP/
cp -r /tmp/icloudpd_src/src/foundation $SP/
cp /tmp/icloudpd_src/src/icloudpd/paths.py $SP/icloudpd/paths.py   # 新版只 import 这一个 icloudpd 模块
uv pip install --python venv/bin/python -i https://pypi.tuna.tsinghua.edu.cn/simple -U keyring srp typing_extensions
```

- `site-packages/icloudpd/` 里本来是 launcher（`__main__.py` 转调 39MB ELF），只往里加 `paths.py`，别覆盖 `__main__.py` 和二进制，CLI 照旧能用。
- 装完 `pyicloud-ipd 0.9.9` 的 dist-info 残留着没关系；下回 `uv pip install keyring` 之类升级可能把旧 `pyicloud_ipd` 拉回来，重装依赖后要复查。**别 `uv pip install -U pyicloud-ipd`**：0.10.x 又依赖 `imp`（Python 3.14 已删）且 `future` 报错，升级反而把能跑的环境弄坏。
- 新版构造函数签名不同（`domain` 第一参数，密码传零参 callable）：

```python
from pyicloud_ipd.base import PyiCloudService
api = PyiCloudService('cn', apple_id, lambda: password, cookie_directory=COOKIE_DIR, with_family=False)
# cookie 目录里已有 icloudpd --auth-only 成功后写的 session → requires_2fa=False，不用再过 2FA
for a in api.photos.all:        # 迭代 PhotoAsset
    a.id                        # master recordName = 归档主键 asset_id
    a.filename, a.size, a.created, a.item_type                 # item_type 是大写 'IMAGE' | 'MOVIE'（比较前先 .lower()）
    {str(k): int(v.size or 0) for k, v in a.versions.items()}   # 键是枚举名：'ORIGINAL','THUMB','MEDIUM','ALTERNATIVE','ADJUSTED'；值是对象取 .size
```

- `versions` 的键是 `AssetVersionSize`/`LivePhotoVersionSize` 的枚举成员（`str(k)` 得大写名，要原始小写串用 `k.value`）；别按 `'original'`/`'adjusted'` 字符串去查，查不到。Live Photo 的视频版本键在 `versions` 里没见到（枚举只有 ORIGINAL/ADJUSTED/MEDIUM/THUMB），判 Live Photo / RAW+JPEG / 编辑版要以实际落盘文件或 icloudpd 行为准，别把没读到的当不存在。
- 全库枚举慢：实测约 1500 条 / 35 秒（2 万条 ≈ 7.5 分钟，内存只占 50MB 上下，纯只读列清单不占盘）。放后台跑（`nohup ... > logs/inv.log 2>&1 &`），每 500 条打一行进度，结果写 `data/icloud_inventory.json`，别在前台干等。`len(api.photos.all)` 与实枚举条数会差一两条，以迭代计数为准。
- 下载：始终交 icloudpd CLI（分块、partial 续传、损坏检测都已在其内部）。

## 认证相关

| 选项 | 用途 |
|---|---|
| `--domain {com,cn}` | 大陆账号试 `cn`，不行回 `com` |
| `--cookie-directory DIR` | session 存哪儿（放 700 的 etc/ 下） |
| `--auth-only` | 只建 cookie/session，不下载（接授权时先用它） |
| `--password-provider {console,keyring,parameter,webui}` | 默认 parameter→keyring→console；非交互用 `parameter`（环境/参数） |
| `--mfa-provider {console,webui}` | console 在终端读 6 位码 → 用 pty 后台进程 + process_manage 喂 |
| `--mfa-no-auto-push` | 改走 SMS 而不推设备 |
| `--adp-web-access` | 开户高级数据保护（ADP）的账号要 web 访问授权，首次需在 Apple 设备确认 |
| `--webui-api` | 只读状态 API（/api/status）供外部监控，需配 webui provider |
| `--notification-script` / SMTP 选项 | 2FA/会话过期时告警 |

单独跑 `icloudpd --auth-only` 时不要加 `--password` 在命令行里（会进 ps/日志）；优先用环境变量或 password-provider parameter。

喂 6 位码不需要挂 pty：`printf '<6位码>\n' | ./venv/bin/icloudpd --auth-only --domain cn --username ... --cookie-directory etc/cookies --no-progress-bar` 一次过（实测 `requires_2fa` 转正、session 落盘）。码从设备推来后有时效，拿到就立刻喂。

## 认证失败码与凭据排查

登录前先确认「哪个 Apple ID 持有图库」：`ssh mac "defaults read MobileMeAccounts" | grep -E 'AccountID|DisplayName'` 读 Mac 上当前登录的 Apple ID，别凭猜测选账号。

| 现象 | 含义 / 动作 |
|---|---|
| `-20101` Invalid email/password combination | Apple 拒绝该密码。**不是 ADP**（ADP 的表现是 `ACCESS_DENIED`，要 `--adp-web-access`）。也不是版本 bug：同密码换旧版 icloudpd 仍 `-20101` 即可排除。 |
| `-900007` + HTTP 421 `Authentication required for Account` | 短时间失败次数太多，被 Apple 限流。**停手，冷却 15–30 分钟**再试；整个排查里换密码组合不超过 2–3 次。 |
| 无 TTY 跑 `--auth-only` 时抛 unhandled exception（PYI 报错 / PyiCloudConnectionException） | 密码其实是对的，走到 2FA 了：日志里能见到 `verify/trusteddevice/securitycode` 或 `authType: hsa2`。改 pty 后台跑再喂 6 位码。 |
| `Apple insists on using iCloud.com for your request` | 该账号属 com 区，`--domain` 换 `com`。 |

凭据取用顺序（用户说「你有密码」时）：

1. 先读 `<本机凭据文件>.md` 的 Apple ID 段（主密码 / App 专用密码）。
2. 专用密码被 `-20101` 拒而用户说没改过时，别在聊天里反复逼他确认：`session_search("专用密码")` 翻会话历史，用户往往在别的会话给过另一组密码（主密码）。主密码一改，Apple 会把此前生成的**所有 App 专用密码一起吊销** —— 「凭据里那条失效」和「用户没改过」可以同时为真。
3. 主密码过第一步会出现 2FA 提示（发码到设备）；App 专用密码可用时无需 2FA。两条路都摆给用户挑。
4. 从 `.credentials.md` 正则抽密码时截断在 `（` / `(` 前并核对长度（专用密码 16 位字母 + 3 个 `-` = 19 字符）；`\S+` 会把中文括号后缀（如「（4-4-4-4」）一起抓进去导致假失败。
5. 登录成功后回写 `.credentials.md` 备注哪条已失效、哪条可用（明文不回聊天）。

## 增量 / 去重 / 命名

- `--file-match-policy {name-size-dedup-with-suffix,name-id7}`：默认前者按名字+大小去重。**归档系统用 `name-id7`**，是资产身份的锚点：id7 = `base64.b64encode(asset_id.encode())[:7]`（`pyicloud_ipd/services/photos.py` 的 `apply_file_match_policy`）。落盘名 = `<stem>_<id7><ext>`；icouldpd 会给无扩展名的资产补上扩展名（台账 `filename` 没 `.PNG`、落盘有）；Live 视频是 `<stem>_<id7>_HEVC.MOV`（id7 插在 `_HEVC` 前，仅原件为 HEIC 时如此；JPG 实况的 MOV 是 `<stem>_<id7>.MOV`）；也可能带 `_<大小>` 去重后缀。**归档系统配 `--live-photo-mov-filename-policy original`**：视频与原图同 stem（`<stem>_<id7>.MOV`，无 `_HEVC`），与苹果原样一致；默认 `suffix` 的 `_HEVC` 只给 HEIC 实况视频加，两种命名并存会让按文件名猜角色的匹配出错。
- **下载文件 ↔ 台账对账**：先按 `rel_path` 查；查不到就按 id7 反查 —— 文件名用 `^(?P<base>.+)_(?P<id7>[A-Za-z0-9+/]{7})(?P<rest>(_[A-Za-z]+)?\.[^.]+)$` 拆出 id7 与 base，`SELECT ... FROM files WHERE filename LIKE base||'%'` 候选中比 `base64(asset_id)[:7] == id7` 且去扩展名后相等；带 `_HEVC` 的取 `role='live_mov'` 那一行。**别只做 `filename` 精确匹配**：对不上会 `ensure_file` 造出 `unknown-<id7>:original` 孤儿行，pending 永不清零、同一文件还会被再传一遍。若已造出孤儿行：对每个孤儿行找到原行 → 删原行的 pending `cloud_copies` → 把孤儿行的 `cloud_copies` 改挂原行 → 把 `rel_path/size_bytes/sha256/local_state` 拷回原行 → 删孤儿行。
- `--only-print-filenames`：只列出「尚未下载」的文件，不下载不删。用来做待下载预告和统计。
- `--folder-structure {#:%Y/%m/%d,none}`：默认按年月日分目录；缓存太碎可改 `none`（改前确认占位树路径规则一致，否则 skip-existing 全失效）。
- `--temp-suffix`：默认 `.part`，下载中的临时文件。
- `--recent N` / `--until-found N` / `--skip-created-before/after` / `--album`：分批与筛选开关，**筛选跑不当作完整扫描**。
- `--skip-screenshots` / `--skip-videos` / `--skip-live-photos` / `--exclude-filename`：可做过滤，但没选就别当已归档。

## 文件形态对应

| 需求 | 选项 |
|---|---|
| 原图（含 RAW） | 默认 `--size original` |
| 编辑后版本 | `--size adjusted`（缺失则回退 original） |
| RAW+JPEG 取哪一个 | `--align-raw {as-is,original,alternative}` |
| Live Photo 视频 | `--live-photo-size {original,adjusted,...}`，默认 original；视频默认放图片同目录 `_HEVC` 后缀，`--live-photo-mov-filename-policy original` 可去掉后缀 |
| 侧车元数据 | `--xmp-sidecar` / `--xmp-sidecar-only`（写 .xmp，含 GPS、评分、Keyword、CreateDate；不含 asset id） |
| EXIF 拍摄时间 | `--set-exif-datetime` |

判 RAW+JPEG、Live Pair：同一 asset 的多个 version，或同编号双文件。**不能只靠同名**（同名不同内容也常见）；靠 asset_id 归属。

## 归档系统一律禁用（写进代码黑名单，不进命令行）

`--auto-delete`、`--delete-after-download`、`--keep-icloud-recent-days`、`--delete-list`、`--delete-list-max`、`--prune-orphans`、`--prune-orphans-adopt-existing`。
（它们都会删 iCloud 或本地原件；即使文档说安全也不用。）

## 坑

- 新版修复了登录 503（Apple 要 `X-Apple-Frame-Id` 头），**锁最新补丁版**；旧版卡在第一步登录。
- v1.36.0 起 `--auto-delete` 改成按 asset id 双重扫描，但归档系统本来就不用它。
- 无 TTY 时进度条自动关，日志要 `--no-progress-bar` 保证一行一条。
- 下载到一半断网会留 `.part`，重跑从 partial 续；不要手动清 `.part`，除非确认损坏。
