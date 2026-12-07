# 长文档 → PDF → 发到聊天

Vault 里三万字的长文，用户不会在手机上读完 .md。他说「发个文档我扫一眼」时，要的是**排版好、能滑动翻的 PDF**，不是笔记原文件。

## 四步流水线

0. **先看机器上有没有现成转换器**：`/opt/data/scripts/md2pdf.py <in.md> <out.html> [标题]`（python-markdown + A4 打印 CSS，已含代码块 `pre-wrap`、表格边框、`page-break-inside: avoid`）。有就直接用，别重写一份（`write_file` 会以「已存在」拒绝，正好提醒你）。容器里常见缺 pandoc / wkhtmltopdf，缺了不要去 pip 装重型渲染器——Markdown → HTML → Chrome 打印这条路零新依赖。

1. **写 HTML**：用 Python `markdown` 把正文转 HTML（`extensions=["extra","sane_lists","nl2br","toc"]`），套一段 A4 打印 CSS：

```css
@page { size: A4; margin: 18mm 16mm; }
body { font-family: "Source Han Sans SC", "Noto Sans CJK SC", sans-serif;
       font-size: 10.5pt; line-height: 1.9; }
h1 { font-size: 22pt; } h2 { border-left: 3px solid #b8860b;
     padding-left: 8px; margin-top: 1.6em; }
table { border-collapse: collapse; width: 100%; }
td, th { border: .5px solid #ddd; padding: 4px 6px; }
```

字体名要取 `fc-list :lang=zh family` 里真实存在的那个，并先数一下有几个：`fc-list :lang=zh | wc -l` 返回 0 就不要往下走，写了系统没装的字体，打印出来是方框且不报错。

**Markdown 嵌套列表每级必须 4 个空格。** 2 个空格会被 python-markdown 拍平成同级，三层目录变一层。验收不要靠眼看：`document.querySelectorAll('ul ul').length` 必须是正数。

2. **打印**：`browser_exec` 打开 `file:///…html`，再

```python
b64 = cdp('Page.printToPDF', paperWidth=8.27, paperHeight=11.69,
          printBackground=True, marginTop=0.63, marginBottom=0.63,
          marginLeft=0.55, marginRight=0.55,
          displayHeaderFooter=True,
          headerTemplate="<div style='font-size:8px;width:100%;text-align:center;color:#888'>文档名</div>",
          footerTemplate="<div style='font-size:8px;width:100%;text-align:center;color:#888'>"
                         "<span class='pageNumber'></span> / <span class='totalPages'></span></div>")['data']
open('/opt/data/cache/scratch/out.pdf','wb').write(base64.b64decode(b64))
```

打印前先 `cdp('Emulation.setEmulatedMedia', media='print')`，否则屏幕样式和纸张样式不一致。页码只能用 header/footer 模板里的 `pageNumber` 占位符，正文里写不出来。

3. **验**：`pypdf.PdfReader(path)` → `len(reader.pages)`，**逐页** `extract_text()` 并打印每页字符数，而不是只抽首页与中间页。逐页跑一遍同时抓两类事故：末尾几页被截断（某页字符数掉到几百，且最后一页里找不到文档最后一节的标题），以及某页真的空白（页数为 N 但第 N 页无字 = 内容没渲完）。抽取时发现中文被抽成 `⼿` `⽬` 这类兼容区字形是正常的，不影响阅读。**不要用正则抓 PDF 里的 `/Count`**：页面树每个分支都带一个 `/Count`，先命中的通常是子树，会得到 8 页而实际 28 页。

   版式要看一眼：没有 poppler/PyMuPDF 时用浏览器代理——`Emulation.setDeviceMetricsOverride(width=794, height=1123)`（A4 在 96dpi 的宽）配 print 媒体截图，能看出目录缩进、引用块颜色、标题是否挤在一起。
4. **发**：回复里 `MEDIA:/绝对路径`，同时点名先看哪 2–3 节（他要扫一眼，不是通读）。文件名先 `cp` 一份纯 ASCII 的再发（中文名留在 workspace 里做正式版本），避免投递环节在路径编码上出岔子。

## 坑

- **别拿 Chrome 的 PDF 阅读器截图判空白页。** 缩略图栏是懒渲染的：7 页文档里后 3 页缩略图全白、页面也不出字，看着像渲染失败，`pypdf` 一抽每页 2 000+ 字符——PDF 是好的，只是视口还没画。判空白的唯一证据是 `extract_text()` 的字符数，不是截图。
- **代码块会撑破 A4 宽度**：长命令不加 `pre{white-space:pre-wrap;word-break:break-all}` 会被裁掉右半截，而页数和字符数都正常，只有人眼能发现。
- **先把文档自己的层级理顺再转 PDF。** 数据集/上游原文常自带 `##` 标题，直接塞进来会和文档节标题同级；生成前整体降一级，并把「编/集/模块/节」四级算准（模块与节差一级，不是同一层）。
- **先合并成一份再转。** 多集中文讲义要发 PDF 时，先把它们合成「编→集→模块→节」的总文件，再整体转；一次转一个再拼 PDF，页码、目录、页眉全是散的。
- **字数、页数、条数都现算，别沿用上一版。** 目录加进去以后行数会变，正文汉字数与引文条数要重新 `re.findall` 一遍再在头部写明；报错了数字，用户一比对就对整份文件起疑。
- **页数多不等于有用。** 28 页的附件价值在于「能翻」，回复里必须说清「先看命格总览、事业、财富」这种定位，否则他打开就关。
- **PDF 不是交付的终点。** 他要的是判断，PDF 只是载体；正文里该下的结论不能只存在于 PDF 里。
