# 乱码文件名还原

## 两种成因，别搞混方向

| 现场形态 | 成因 | 处理 |
|---|---|---|
| `ÀÏÅ£ÆÆ³µ.txt` | GBK 字节被按 Latin-1 解读，再存成 UTF-8 | Latin-1 → GBK 还原 |
| `.鍗у簳.pages.icloud` | 本身就是正确的 UTF-8 中文，只是远端终端 locale 显示错乱 | **不要动** |

搞错方向的后果是把好名字改成乱码，比不改更糟。用 Python 打 `repr()` 和 `os.fsencode(f)` 看真实字节，再决定。

## 正确还原（先 dry-run）

```python
import os, unicodedata
d = os.path.expanduser("~/Documents")
for f in sorted(os.listdir(d)):
    p = os.path.join(d, f)
    if os.path.isdir(p) or f.startswith(".DS"):
        continue
    base, ext = os.path.splitext(f)
    n = unicodedata.normalize("NFC", base)       # 必须：macOS 存的是 A+U+0300 组合形式
    if not all(ord(c) < 256 for c in n):         # 已经是正常中文，跳过
        continue
    try:
        nb = bytes([ord(c) for c in n]).decode("gbk")
    except Exception:
        continue                                 # 纯 ASCII / 不是 GBK，跳过
    if nb == base:
        continue
    print(f, "=>", nb + ext)                     # dry-run 先看，确认通顺中文
```

确认后再把 `print` 换成 `os.rename(p, os.path.join(d, nb + ext))`，并在改名前列一次 `os.path.exists` 防覆盖。

## 为什么这几种写法都失败

- `f.encode('utf-8').decode('gbk')`：正常中文会被转成乱码（方向反了）。
- `f.encode('latin-1').decode('gbk')`：只对未被 NFD 拆分的少数文件有效。
- `all(ord(c) < 256 for c in f)` 直接过滤：Python3 在 macOS 上对非 UTF-8 文件名返回 surrogate 字符（码点 > 0xFFFF），会被整体跳过——所以要先 NFC 归一化，再判断。
- 只用 `os.fsencode(f).decode('gbk')`：`fsencode` 用的正是 surrogateescape 路径，拿到的是已被 Python 重新编码的字节，不是原始 GBK 字节。

## `.icloud` 占位符

`.<原名>.icloud` 是 iCloud 的未下载占位符，扩展名要原样保留（`os.path.splitext` 已处理）。改的是前半段。
