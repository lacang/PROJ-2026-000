# bdpan CLI（百度网盘官方智能体 CLI）速查

来源：`baidu-netdisk/bdpan-storage`（Apache-2.0），skill 目录 `skills/baidu-drive/`。用官方 CDN 安装，带 SHA256 校验。

## 安装

```bash
curl -fsSLO https://raw.githubusercontent.com/baidu-netdisk/bdpan-storage/main/skills/baidu-drive/scripts/install.sh
bash install.sh --yes
# 装到 ~/.local/bin/bdpan，可用 `bdpan version` 核对
```

## 登录（OOB 设备码，无图形界面）

```bash
{ printf 'yes\n'; sleep 900; } | bdpan login --accept-disclaimer --device-code
```

输出含 `二维码链接` 与 `用户码`，把链接发给用户点开确认。有效期 5 分钟。

其它登录开关（自动化场景可用，无需交互）：

- `bdpan login --accept-disclaimer --get-auth-url` → 只取授权链接
- `bdpan login --accept-disclaimer --set-code <码>` / `--set-code-stdin` → 提交用户回传的授权码
- `--qrcode` 出终端二维码（容器里没人看得见，别用）

配置文件在 `~/.config/bdpan/config.json`（token 加密存储，禁止读取内容或贴进对话）。用完 `bdpan logout` 清掉。

## 常用命令

| 命令 | 用途 |
|---|---|
| `bdpan whoami` | 登录状态 |
| `bdpan quota` | 网盘总容量/已用/剩余 |
| `bdpan ls /apps/bdpan` | 列目录（输出带可点击链接） |
| `bdpan transfer list <分享链接> -p <提取码>` | 只看分享里有什么，不转存 |
| `bdpan transfer <分享链接> -p <提取码> -d <子目录>` | 转存到 `/apps/bdpan/<子目录>`，秒传 |
| `bdpan download <远端路径> <本地目标文件路径>` | 下载单文件；第二个参数是**目标文件路径**，不是目录 |
| `bdpan rm <远端路径>` | 删网盘副本（下完清理） |
| `bdpan transfer select ...` | 只转存分享里的某几个文件 |

分享链接可以直接带 `?pwd=xxxx`，此时不必再给 `-p`。

## 实测数据（4 核小机器，会员账号）

- 转存 73.6 GB / 6 个文件：**3.7 秒**（秒传，无流量）
- 下载：**约 10 MB/s**，4.8 GB 文件约 8 分钟
- 下载中的文件名是 `<目标>.part`，完成后改名
- 音频抽取：10 小时课 → 16k 单声道 mp3 约 300 MB

## 备选：BaiduPCS-Go（仅当官方 CLI 走不通）

`qjfoidnh/BaiduPCS-Go` v4.x 支持 `transfer <分享链接> <提取码>` 与多线程下载，二进制约 5 MB。

- 登录只能靠 `BDUSS` + `STOKEN`（`login -bduss= -stoken=` 或 `login -cookies="..."`），常规账号密码登录已长期失修。
- 取 BDUSS/STOKEN 需要用户自己开浏览器开发者工具捞 cookie，等于把会话凭据过一遍聊天记录 —— 只有在官方 CLI 不可用时才走这条，并提醒用户用完 `logout`/改密。
- 未登录时 `transfer` 报「获取分享项元数据错误」，这是正常失败，不是链接失效。

## 备选二：bypy 公共 appid 的 token + 自建分段下载器（唯一实测能下 12 GB+ 的路线）

官方 CLI 的 30 分钟单次超时是硬伤，超过约 12 GB 的单文件永远下不完。用 `y-itao/baidupan` 拿 bypy 那只公开 app（scope `basic,netdisk`）的 token，然后**不用它的 download 子命令**，直接用本 skill 的 `scripts/bd_dl.py` 分段下载。

### 授权：设备码会过期，默认走 oob 授权码

- 设备码：`python3 -m baidupan auth --device` → 输出 `https://openapi.baidu.com/device` + 6 位码。**10 分钟内用户不确认就作废**，进程报 `Device code auth failed: invalid code , expired or revoked`。设备页支持 `?code=<用户码>` 预填，可以把整条 URL 做成一张二维码，扫一次直达授权页。
- 授权码（不限时，用户随时做）：`https://openapi.baidu.com/oauth/2.0/authorize?response_type=code&client_id=q8WE4EpCsau1oS0MplgMKNBn&redirect_uri=oob&scope=basic,netdisk&display=page` → 用户登录并点授权 → 页面出现一串 code → `python3 -m baidupan auth --code <码>`。页面会写「百度个人云存储Python客户端」，这是 bypy 的 app 名，正常。
- 授权码一次性、10 分钟有效；用户把码贴回来要立刻用。
- 验活：`python3 -m baidupan quota` 能报出容量与已用（如 14 TB / 已用 11.3 TB）即 token 有效；`whoami` 报账号名。token 落 `~/.config/baidupan/token.json`，不打印。

### 取文件：绕开 CLI 的 ls/download

CLI 的 `ls` / `download` 报 `API error -9`：它把根固定在 `/apps/bypy`，而 bdpan 转存的文件在 `/apps/bdpan/`。**用 token 直接调 xpan 接口**：

```python
# 列目录（任何绝对路径都行）
pan.baidu.com/rest/2.0/xpan/file?method=list&dir=/apps/bdpan/daya/<目录>&web=1&access_token=<AT>
# → errno 0 + list[{fs_id,size,server_filename}]
# 取直链
pan.baidu.com/rest/2.0/xpan/multimedia?method=filemetas&fsids=[<fs_id>]&dlink=1&access_token=<AT>
```

- **dlink 裸请求 403，换 UA 也没用；必须在 dlink 末尾拼 `&access_token=<AT>` 才返回 206**。这是整条链路最关键的一步，实测四种 UA 全部 403、拼 token 立刻 206。
- 拼上 token 后支持 `Range`，可任意切片。
- 注意列目录用的是 `xpan/file?method=list`，`xpan/multimedia?method=listall` 用 `method=listall` 会 400。

### 下载：`scripts/bd_dl.py`

```bash
python3 /opt/data/scripts/bd_dl.py <fs_id> "/apps/bdpan/daya/<目录>/<文件>" "/opt/data/cache/daya/<文件>" 16
```

- 16 线程 × 16 MB 段，写稀疏文件（先 truncate 到总长），完成段记进 `<目标>.state.json`，**重启从断点续**；403/400 自动刷新 dlink 重试，单段最多 6 次。
- 实测 17.8 GiB：聚合 **10.6 MB/s**，与单线程同速——说明限速是账号级，**并发的价值是没有单次时限 + 能续传，不是提速**。19 GB 约 30 分钟、23 GB 约 35 分钟。
- 下完 `ffmpeg -i 源 -vn -ac 1 -ar 16000 -b:a 64k 出.mp3`，再删本地源与 `.state.json`；网盘副本不要顺手删（用户可能还要）。
- 两集以上串行跑一个 shell（下完一集抽音频删源再下一集），峰值磁盘只占最大单文件。

## 写操作：建目录 / 上传 / 删除 / 轮转

同一个 token（scope 含 `netdisk`）可写。三件必须记住的事：**写操作一律 POST 表单**、**`filemanager` 的 `opera` 放 query**、**删除要看 `info[]` 里的逐项 errno**。

```python
BASE = "https://pan.baidu.com/rest/2.0/xpan"

def api(path, params, form=None):
    q = urllib.parse.urlencode(dict(params, access_token=AT))
    url = f"{BASE}{path}?{q}"                      # 路径在 ? 前，拼错会落到 xpan 根
    data = urllib.parse.urlencode(form).encode() if form is not None else None
    req = urllib.request.Request(url, data=data, headers={"User-Agent": "pan.baidu.com"})
    return json.load(urllib.request.urlopen(req, timeout=60))

# 建目录：isdir=1，size=0，rtype=3（GET 会 errno 2）
api("/file", {"method": "create"}, {"path": "/apps/bypy/vault-backup", "isdir": "1", "size": "0", "rtype": "3"})

# 上传：precreate 探块（带 block_list 可秒传）→ superfile2 传 4MB 分片 → create 落盘
api("/file", {"method": "precreate"}, {"path": remote, "size": n, "isdir": "0",
    "autoinit": "1", "rtype": "3", "block_list": json.dumps(md5s)})
api("/file", {"method": "upload", "type": "tmpfile", "path": remote},
    {"partseq": i})   # 分片内容用 multipart，或用 REST 的 superfile2 直传
api("/file", {"method": "create"}, {"path": remote, "size": n, "isdir": "0",
    "rtype": "3", "uploadid": uploadid, "block_list": json.dumps(md5s)})

# 删除：opera 在 query，filelist 是 JSON 数组，async 放表单
r = api("/file", {"method": "filemanager", "opera": "delete"},
        {"async": "0", "filelist": json.dumps([p1, p2])})
ok = r.get("errno") == 0 or all(x.get("errno") == 0 for x in r.get("info") or [])
```

- **`opera=copy` 实测直接 `errno 2`**，不要用复制来造轮转测试数据；要凑份数就传几个几 KB 的随机小文件，文件名照日期格式命名。
- **轮转排序用文件名日期，不用 `server_mtime`**：刚上传的 mtime 全是“刚刚”，按时间倒序会把当天那份排到最旧。
- **大于 4 GB 的文件，`list` 返回的 `md5` 不是标准 md5**（含字母的 32 位自定义编码），与本地 `md5sum` 永远不等，不要拿它做完整性验收；用分段长度 + 整轨解码。
- 备份包交付前要回环：下回来 → 解密 → `tar -tzf` 数条目。上传成功、远端大小一致都不算备份可用。

## 坑

- **容器里 bdpan 不在 PATH 上**：装在 `/opt/data/home/.local/bin/bdpan`（wrapper + `bdpan.real`），先 `export PATH=/opt/data/home/.local/bin:$PATH`。跑前先 `bdpan whoami --json --no-check-update` 看 `authenticated: true`，已登录就直接用，不用重走设备码；每次调用带上 `--agentname hermes --session-input '<用户原话>' --session-id '<时间戳-随机>' --auth-flow cli --skill-name baidu-drive --skill-version 1.7.8`，同一会话后续加 `--auth-confirmed`。
- **第二个参数是文件路径，不是目录。** `bdpan download <远端> /dir` 而 `/dir` 已存在时，它先下到 `/dir.part`，下满后 `rename` 失败，报「本地文件不可写: rename ...: file exists」，**并把 `.part` 一起删掉**——几个小时和几十 GB 白跑。永远传 `目录/文件名.扩展名`，上级目录先 `mkdir -p`。
- 官方 CLI 的授权范围是 `/apps/bdpan/`（相对路径都落在这里），写绝对路径要确认权限。
- 转存会占**用户自己的网盘空间**，几十 GB 起步，先 `bdpan quota` 确认再动手，下完立刻删。
- 该工具处于公测期，登录/接口可能变；失败时先看它返回的错误码再决定要不要换 BaiduPCS-Go。
