# Flipper 系 fork 固件深度汉化（u8g2 路线）

适用：小海豚等 Flipper-Zero-meets-M5Stack 系 fork，UI 全硬编码英文、无翻译框架的 ESP32 固件。已实测编译成功并验证（290 条翻译表 + wqy12 字库）。

## 先查三件事（决定汉化可行性）
1. **UI 是否硬编码英文**：`grep -rn 'locale\|l10n' components/ applications/` 若 locale 组件只管日期/时间格式、无语言资源文件 → 无翻译框架，UI 字符串全在 .c 里。
2. **绘制统一入口**：所有文本是否过同一函数（如 `canvas_draw_str()` → `u8g2_DrawUTF8()`）。有 → 单点拦截查表替换，不用改几千处源码。
3. **中文字体现成**：u8g2 自带 `u8g2_font_wqy12_t_gb2312`（208KB，GB2312 全汉字，数据在 `u8g2_fonts.c`）及 wqy13/14/15/16、`unifont_t_chinese1/2/3`。不用另找字库。

## 落地步骤
1. 写 `zh_dict.c/.h`：英文→中文查表，`zh_lookup(text)` 未命中返回原文；挂进 gui 组件 CMakeLists 的 SRCS。
2. 改绘制层（如 `canvas.c`）：
   - `canvas_set_font()`：FontPrimary/FontSecondary 换 `u8g2_font_wqy12_t_gb2312`（中文字库同时含拉丁，不用双字体）。
   - `canvas_draw_str()`：绘制前 `str = zh_lookup(str)`。
   - `canvas_draw_str_aligned()`：**也必须替换**，且宽度计算用替换后的中文串（`u8g2_GetUTF8Width`），否则居中/右对齐偏移。
3. 重编。字库是编译进代码的，增量 ≈ 208KB+；编前先看分区表剩余空间（如 factory 分区 6MB、固件 3MB，剩 3.2MB 够）。

## 覆盖率审计：刷出来还有英文的真正原因（全中文硬要求）

- **「机制对了」不等于「全中文了」**：`zh_lookup` 是整串 `strcmp` 精确匹配，字典没有的词原样显示——不报错、不乱码、不崩溃。所以界面一半中文一半英文时，别怀疑机制坏了、刷错固件、字库缺字，就是字典漏词。用户不接受部分中文，覆盖率没量化之前不许报「汉化完成」。
- **量化再动手**：跑 `scripts/zh-coverage-audit.py --root <源码根> --dict <zh_dict.c路径>`，它扫 `canvas_draw_str*` 调用里的字符串字面量、去重、与字典 key 比对，给出「绘制串总数 / 已覆盖 / 未覆盖 / 覆盖率」和未覆盖清单。实测一个小海豚 fork：256 条绘制英文串，原字典只覆盖 62 条（24%），补 169 条后到 231 条（90%）。
- **按缺口补，不靠真机截图手补**：一张截图只暴露十几处，实际漏词一两百条。以未覆盖清单为准批量补 `zh_table`，补完重跑审计确认覆盖率上升，再编译。
- **覆盖率只统计 hook 层，到 90% 也不等于全中文**：应用名/菜单项在数组字面量里（见「第二层」节），审计扫不到，必须单独改源码。协议名按「译名来源」节处理（有现成用现成，没有的中英对照），别一句「保留英文」糊过去。含 `%` 或运行时拼接的动态串整串匹配不到，是这套机制的天花板——如实说明做不到 100% 无死角，别承诺。
- **补词后另存新版本**：新文件名（如 v1.1.0），不覆盖旧整包；旧包和原始备份保留可回滚。

## 第二层：数组字面量（应用名/菜单项，不走 zh_lookup）

`zh_lookup` 只拦经 `canvas_draw_str*` 绘制的串。菜单项/应用名常以字面量存在别处，补字典对它们无效，刷出来仍是英文：
- `applications/**/application.fam` 的 `name=` / `name_zh=` 字段 → `configure.py` 生成到 `generated/applications.c`（可能有多份：主程序与不同 target），应用启动器从那里读显示名。
- 各 `*_scene_start.c` 的菜单数组（红外 `InfraredMenu[]`、BLE Spam 子菜单等）、`loader_applications.c` 的列表。
- **改 `.fam` 后必须 `touch main/CMakeLists.txt` 触发重新 configure**，否则 `generated/applications.c` 不更新，中文名进不了固件。改完 grep 确认中文串已进 `generated/applications.c`。
- **只改显示字符串，不改 id / 变量名 / 路径 / 文件名**。
- 编译后静态验证：新中文串在 ELF + app bin + 合并整包三处都命中；旧串精确归零（二进制里 `find` 返回 -1）；magic `0x0=e9 / 0x8000=aa50 / 0x10000=e9`；`zh_lookup` 与 `u8g2_font_wqy12_t_gb2312` 符号在位。

## 译名来源（信达雅，禁止自造）

用户硬要求：信达雅；先找中文世界已有译名，找不到才中英对照；不接受自己逐条造词。自造译名会被现成译名打回（实例：`泛洪`→垃圾信息、`寻找Flipper`→查找我的设备、`学习新遥控器`→真机 UI 的学习新遥控）。

查证顺序（权威度递减）：
1. **本地已积累的对照表**（先查，最快）：`/opt/data/cache/scratch/dolphin_zh/core_terms.json`、`learned_terms.json`（各百余条）+ 源码 `components/gui/zh_dict.c`（约 1300 条）。`scene_titles.json` 是纯英文待译清单，不是对照表。
2. **官方中文文档**：`https://docs.flipper.net/zero/zh/<slug>`（markdown 源可直接读，如 `.../infrared.md`）。注意 Flipper Zero **官方固件本身没有简中语言包**（GitHub tree 里 `localiz*.txt` / `strings.json` / `.ftl` 均为 0），只有 locale 服务框架——别再去找官方固件语言包，找不到。
3. **国内汉化组真机 UI**（最贴近界面标签）：`kalicyh/Momentum-Firmware-CN` 的 `CN-Clipper` 分支，源码里 `XXX_UI_TEXT("English", "中文")` 内联与 `application.fam` 的 `name_zh=` 是真机上的中文。
4. **Flipper 中文网更新日志**：`https://www.flippercn.com/update/<YYYYMMDD>/index.html`，逐条列「英文程序名 + 中文名 + 版本」。

联网方法：容器需 `export HTTP_PROXY=HTTPS_PROXY=http_proxy=https_proxy=http://127.0.0.1:7890`；GitHub 用 API recursive tree 列全文件路径，再 `raw.githubusercontent.com` 取目标文件 grep `UI_TEXT("en","zh")` / `name_zh=`。

- 每条译名记 **来源 URL + 置信度**（官方文档 / 社区真机 UI / 社区中文网 / 无现成来源），落报告；查不到的写「无现成来源」，别把参考义当现成译名。
- **本地未提交的汉化稿不算外部权威来源**，只是自己之前的草稿。
- 无现成来源时用短中英对照 `中文(English)`（如 `行走(Walk)`、`追踪(Tracker)`），括注紧跟无空格；串变长可能撑爆小屏菜单，属已知风险写进报告，不因此回退。
- 游戏名/产品名（Pong、Tamagotchi）中文世界有通称（乓 / 拓麻歌子，见中文维基），但非该小游戏作者的官方中文 → 中英对照 `Pong 乒乓` / `Tamagotchi 拓麻歌子`。

## 生成翻译表时避坑
- **提取字符串时滤掉字模/汇编**：u8g2 字体位图、内联汇编串（`lsl r6, r6, #16` 之类）会淹没真 UI 词。限定扫 `applications/` 目录，排除含 `\t`/寄存器模式的串。
- **写 .c 时转义坑**：Python 里的 `\n` 已是真实换行，直接写进 C 字符串就是裸换行 → 编译报 `missing terminating " character`。
- **绝不能用 `unicode_escape` 整体转义**：它把中文也转成 `\uXXXX`，运行时是 ASCII 序列不是真汉字，`zh_is_chinese` 判 UTF-8 也失效。只转义 ASCII 控制字符（`\n`→`\\n`、`"`→`\\"`、`\\`→`\\\\`），中文保持 UTF-8 原样。

## 验证（不信 exit code）
- `xtensa-esp32s3-elf-nm` 查 ELF：`zh_lookup` 应是 `T`（代码段）、`u8g2_font_wqy12_t_gb2312` 应是 `D`（数据段）。
- 直接在 bin 里搜 UTF-8 字节：`'确定'.encode()` in bin → True，证明翻译串真实进固件。
- 体积对比：汉化版 ≈ 原版 + 字库增量，符合预期。

## 汉化边界（用户可接受的标准）
- 翻：按钮/菜单/状态/提示/设置项等高频界面词。
- **协议名/技术代号**（MIFARE/Sub-GHz/Bad USB/iButton/NFC/GPIO/WiFi）保持英文——翻成中文反而失真。
- **产品名/游戏名/无现成来源的专名**（Pong/Tamagotchi/Walk/Tracker）按「译名来源」节找现成译名，找不到用中英对照或保留英文，别自己造单一中文名冒充现成。
- 未命中翻译表的串原样显示，不会乱码。

## 真机风险（编译过≠布局好）
原字体 8px（helvB08/haxrcorp4089），中文最小 12px → 行高变大，菜单/列表布局可能偏。必须真机看渲染和布局再定是否调 `canvas_font_params` 的 leading/height。这是全网少见 ADV 汉化成品的根因，不是字库问题。
