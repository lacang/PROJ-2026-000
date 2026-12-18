# 夸克网盘：登录态到手后的转存、列目录、下载

接 `references/finding-free-share-links.md` 的「夸克扫码登录」段：常驻 chromium（固定 `--user-data-dir` + `--remote-debugging-port=9333`）里扫完码、页面已无「登录账号」后，走下面这套。

## 1. 取 cookie 交给 python 用（别在页面里点下载）

页面上点「下载」对非会员大文件会弹客户端/受限，网页 UI 不适合批量。从 CDP 拿 cookie 出来直接调接口最快：

```python
# t 是连着该标签页的 CDP 连接（见 finding-free-share-links 的 Tab.send）
r = t.send('Network.getAllCookies')
ck = {c['name']: c['value'] for c in r['result']['cookies']
      if 'quark' in c['domain'] or 'uc' in c['domain']}
json.dump(ck, open('/opt/data/cache/scratch/quark_cookies.json', 'w'))  # 600，不进聊天
```

容器重启会把常驻 chromium 和内存里的登录态一起清掉（cookie 文件里的值也可能已失效）：先 `pgrep -f "remote-debugging-port=9333"` 验进程，没有就按 `finding-free-share-links` 的「夸克扫码登录」重开常驻 chromium 并再扫一次，导完 cookie 先用一个列目录请求试 200 再开工。

## 2. 转存（保存到网盘）

- 在分享页上点页面里文字为「保存到网盘」的元素；要**先选中文件**，没选就点会提示「请先选择文件」。分享页默认没勾选时点它照样触发保存（实测点一次出现「保存成功 已保存至：…」）。
- 落在账号根目录的 `来自：分享` 文件夹（多门课都在里面），不是按课程名建目录。
- 别点「立即查看/查看保存文件」：它会去拉起夸克客户端（「正在打开夸克客户端，请稍候…」）。直接 `Page.navigate` 到 `https://pan.quark.cn/list#/list/all`。
- 判成功的依据是列目录（下一节）能看到文件，不是弹窗那句「保存成功」。

## 3. 列目录（找 fid）

```python
h = {'Cookie': ckstr, 'User-Agent': UA, 'Referer': 'https://pan.quark.cn/'}
# pdir_fid=0 根；返回 data.list，每项 {fid, file_name, file_type(0 目录 / 1 文件), size, pdir_fid}
u = ('https://drive-pc.quark.cn/1/clouddrive/file/sort?pr=ucpro&fr=pc&uc_param_str='
     f'&pdir_fid={fid}&_page=1&_size=100&_fetch_total=1&_fetch_share=1'
     '&_sort=file_type:asc,updated_at:desc')
```

递归 walk `file_type == 0` 的子目录，把 `{fid, name, size, path}` 落一份 `files.json`，后续下载/跳过/统计都据此。

## 4. 取直链并下载：必须用客户端 UA，否则 23018

```python
API = 'https://drive-pc.quark.cn/1/clouddrive/file/download?pr=ucpro&fr=pc'
r = requests.post(API, headers={**h, 'Origin': 'https://pan.quark.cn',
                  'Content-Type': 'application/json;charset=UTF-8'},
                  json={'fids': [fid]}, timeout=30).json()
url = r['data'][0]['download_url']
# 下载请求同样要带 Cookie + UA + Referer，否则 412
get = requests.get(url, headers={'Cookie': ckstr, 'User-Agent': UA,
                 'Referer': 'https://pan.quark.cn/'}, stream=True)
```

**UA 是这一节的关键**：用浏览器 UA 调 `file/download`，大文件会被拒：

```json
{"status":400,"code":23018,"message":"download file size limit[fid]"}
```

实测 4 MB 的能出链、203 MB 的直接 23018（非会员的大小限制）。换成夸克 PC 客户端 UA 后同一个 fid 立刻返回 code 0，直链 200 且 `content-length` 等于文件 size：

```
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) quark-cloud-drive/2.5.20 Chrome/100.0.4896.160 Electron/18.3.5.4-b478491100 Safari/537.36 Channel/pckk_other_ch
```

（来自开源 Gopeed 夸克扩展 / Quark-Yuan 的写法：客户端 UA 拿到的直链才不受网页端 23018 限制。）实测速度约 8.5 MB/s（204 MB 24 秒）。

- 直链有过期时间（URL 里带 `auth_key`/`token`），过期返回 403/412 就重新 POST 一次拿新链，别缓存复用。
- 下载完校验字节数 == `size`，或多段文件至少核对 content-length。
- 响应头里有新的 `__puus` 时 cookie 会续期；出现 401/10000/40001 就回浏览器重取一次 `Network.getAllCookies`。

## 5. 落地流水线

91 个文件 19.8 G 这种量不要整包落盘：一边下一边 `ffmpeg -i v.mp4 -vn -ac 1 -ar 16k -b:a 64k a.mp3`，删 mp4，跑 ASR（见主技能 §5 / chinese-audio-transcription），删 mp3，只留 jsonl 转写。余盘先 `df -h /opt/data` 对一下最大单文件。
