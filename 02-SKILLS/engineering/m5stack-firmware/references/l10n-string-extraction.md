# 固件汉化：提取可翻文案（按渲染调用点，不按全量扫描）

社区固件（Bruce / Flipper 移植这类）界面文字是英文硬编码在 C++ 字符串字面量里的，没有语言包系统。要汉化，第一步是把可翻文案提取成清单。方法错了，清单里一半是垃圾。

## 全量扫描的坑（第一版实测翻车）

扫全部字符串字面量再按特征过滤，结果一半是噪音：协议名（`Ford V0`）、设备名（`Netgear`、`ipad`）、MAC 片段（`C4:AE:12`）、技术串（`USB CDC`、`spi_ss`）。翻成中文毫无意义，还污染词表。

## 正确判据：按渲染调用点定位

一个字面量只有**与 UI 渲染调用同行**时才算界面文字。覆盖的调用点：
- Bruce / Arduino：`display.`、`tft.`、`canvas.`、`ui.`、`setCursor`、`drawCentreString`、`setTextDatum`、`drawString`
- Flipper：`canvas_draw_str`、`canvas_draw_str_aligned`、`widget_add_string_element`、`widget_add_text_box_element`、`dialog_message`、`elements_multiline_text`、`elements_text_scroll`、`submenu_add_item`、`menu_add_item`、`variable_item_list_add`、`furi_string_printf`

两条线都要做，否则漏掉结构体数组里的菜单项：
1. **渲染候选**：渲染调用点同行的字符串，直接可译。
2. **菜单候选**：`submenu_add_item / menu_add_item / variable_item_list_add` 等 API 的第一个字符串参数，以及结构体/数组初始化块里 `{"label", cb}` 形态（同元素里至少一个回调记号：标识符 / `&` / `[lambda`），纯字符串数组、命令行参数表、函数调用参数要排除。

每条记录带：`file / line / text / func（顶层 { 前行含 ( 的启发式函数名）/ src（行摘要）/ kind / dynamic / template / width_cjk / width_risk / dup / data_hint`。

## 预处理三件事（都会毁行号）

- 先剥离注释（把注释替换成等长空白，保住行号），否则注释里的引号会当成字符串开头。
- 处理转义（`\"`、`\\`）；只解常见转义，未知序列原样保留，避免 `unicode_escape` 的 DeprecationWarning。
- 多行拼接（`"aaa" "bbb"`）只取到片段，是已知局限。

## 动态串与长度风险

- 含 `+` 拼接或 printf 家族的标 `dynamic: true`：格式化串的模板就是格式串本体（保留 `%s` 等占位符）；拼接串把字面量拼起来、变量处用 `…` 占位（`"RSSI: " + x + " dBm"` → `'RSSI: … dBm'`）。
- 宽度风险按屏宽折算：240px 一行约 20 个中文字（半角 0.5 字宽、全角 1 字宽），超过就标 `width_risk`。实测菜单项普遍短、没风险，风险集中在按键提示这类超长文案上，要么缩短译文要么换行。
- 明显是数据表的（MAC/UUID、全大写枚举、键码表、JS 绑定表）标 `data_hint: true`，翻译时直接跳过。

## 实测规模（两个固件）

| | 渲染候选（去重） | 菜单候选（去重） | 其中 data_hint |
|---|---|---|---|
| Bruce 1.17 `src/`（560 文件） | 274 | 984 | 39 |
| Flipper 移植 `applications/`（1503 文件） | 369 | 444 | 146 |

两者加起来是候选不是工作量：同一词在不同界面含义不同，按上下文逐条过才算数。

## 工具与参考

- 现成实现：`/opt/data/workspace/09_Projects/ADV-MSP/04_资源库/scan_strings.py`（`--mode ui` 高置信清单 / `--mode all` 宽谱候选，`--out-menu` 出菜单清单），已实测产出上述数字。
- 先看既有中文 fork 的译法（Bruce 有 `sunshinexk/Bruce-Cardputer-zh`），对照它翻译，不重造词表。
- 只读工具：不修改源码、不写设备。
