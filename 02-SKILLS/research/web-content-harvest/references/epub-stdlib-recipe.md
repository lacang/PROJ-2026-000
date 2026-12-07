# 纯 stdlib 生成 EPUB（多章 → 单文件）

不需要 pip 装任何库，`zipfile` + `html` + `uuid` + `urllib.parse` 就够。适合把抓下来的多页文章合成手机能读的电子书。

## EPUB 包结构（顺序有讲究）

```
mimetype                    # 内容固定 application/epub+zip，必须第一个写、且 ZIP_STORED 不压缩
META-INF/container.xml      # 指向 OEBPS/content.opf
OEBPS/content.opf           # metadata + manifest（每章一个 item）+ spine（阅读顺序）
OEBPS/toc.ncx               # 目录，navPoint 按章节顺序
OEBPS/style.css             # 正文样式
OEBPS/ch001.xhtml ...       # 每章一个 XHTML
```

`mimetype` 必须是 ZIP 里的第一条、且 `compress_type=zipfile.ZIP_STORED`，否则部分阅读器不认。其余文件用 `ZIP_DEFLATED`。

## 关键代码点

```python
import re, zipfile, html as H, uuid
from urllib.parse import quote

# 章节切分：md 里每章以 '## N. 标题' 开头
parts = re.split(r'\n## ', md)
chapters = []
for p in parts[1:]:
    title, body = p.split('\n', 1)
    title = re.sub(r'^\d+\.\s*', '', title.strip())
    chapters.append((title, body))

def inline(t):
    t = H.escape(t)
    t = re.sub(r'\*\*(.+?)\*\*', r'<strong>\1</strong>', t)
    t = re.sub(r'(?<!\\)\[([^\]]+)\]\([^)]+\)', r'\1', t)  # 链接只留文字
    return t

# 段落按空行切，标题行单独成 hN，其余成 <p>，行内换行用 <br/>
# 每章包成完整 XHTML：xmlns="http://www.w3.org/1999/xhtml"，meta charset=utf-8
```

`content.opf` 的 manifest 要给 css / ncx / 每章各一个 `<item>`，spine 用 `<itemref idref=…>` 按顺序列章；`toc.ncx` 的 navPoint `playOrder` 从 1 递增。字体样式里写系统真实存在的中文字体名（`fc-list :lang=zh family`），不写没装的字体。

## 验收（两条都要跑）

```python
z = zipfile.ZipFile(OUT)
assert z.testzip() is None                      # zip 结构完好
n = sum(1 for name in z.namelist() if name.startswith('OEBPS/ch'))
assert n == len(chapters)                        # 章节数对得上
assert 'OEBPS/content.opf' in z.namelist() and 'OEBPS/toc.ncx' in z.namelist()
```

`testzip()` 只证明压缩包没坏，不证明章节没漏；必须另外数章节数。

## 坑

- `mimetype` 放第二位或被压缩 → 阅读器打不开。
- 正文没做 `html.unescape` → `&amp;` 这类实体原样显示。
- XHTML 少了 `xmlns` → 严格阅读器报错。
- 只验 `testzip()` 不数章节 → 漏抓的篇目照样「校验通过」。
