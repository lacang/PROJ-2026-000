# 歌词屏设备两页 UI：tileview 封面/歌词 + 左右滑切

小屏（CoreP4X 或其 PC 模拟器）显示做成两页：第 0 页专辑封面（大图 + 歌名 + 进度条 + 时间），第 1 页歌词（状态栏 + 小封面 + 三行歌词，当前行高亮 + 进度条 + 时间）。左右滑动切换，顶部两个圆点标当前页。用 LVGL 8.x tileview 实现，别手工做页面容器再自己算滑动位移。

## 实现顺序
1. `lv_obj_t *tv = lv_tileview_create(scr)`，设成屏幕大小并居中，`lv_obj_set_scrollbar_mode(tv, LV_SCROLLBAR_MODE_OFF)`。
2. `lv_tileview_add_tile(tv, 0, 0, LV_DIR_RIGHT)` 建封面页、`lv_tileview_add_tile(tv, 1, 0, LV_DIR_LEFT)` 建歌词页——第 0 页允许右滑、第 1 页允许左滑，方向给反会滑不动。
3. 把两个 tile 对象指针存成静态全局（圆点回调里要比对）。
4. 每页内容摆好后，最后在 `scr`（不是 tile 里）建两个圆点，`lv_obj_align(..., LV_ALIGN_TOP_MID, ±12, 12)`——圆点放父容器才不会跟着 tile 滑走。
5. 编译：`pio run -e emulator_CoreP4X`（模拟器）；报错先看下面「坑」。

## 坑（LVGL 8.x）
- **坑：`lv_tileview_get_tile_act` 返回当前 tile 的 `lv_obj_t*` 指针，不是坐标 out 参数。** 写成 `lv_tileview_get_tile_act(tv, &col, &row)` 编译不过（LVGL 8.4）；判当前页用 `lv_obj_t *act = lv_tileview_get_tile_act(tv); bool cover = (act == g_cover);`，所以第 3 步必须存 tile 指针。
- **坑：只设 `bg_color` 不设 `bg_opa`，深色背景透出底层白底，浅色文字全糊。** LVGL 对象默认背景透明（`bg_opa` 非 COVER）；`scr`、tileview、每个 tile 三层都要 `lv_obj_set_style_bg_color(obj, dark, 0)` **加** `lv_obj_set_style_bg_opa(obj, LV_OPA_COVER, 0)`，少一层那层就透出 white backing。
- **坑：页码圆点只监听 `SCROLL_END` 不够，程序化切页不触发它。** `lv_obj_set_tile_id()` 切页只发 `LV_EVENT_VALUE_CHANGED`，手滑才发 `LV_EVENT_SCROLL_END`；圆点更新回调两个事件都 add，否则验证时程序化切页圆点不动、误判为坏。
- **歌词三行用预渲染的整行图片（含中文）比让 LVGL 现画中文省事**：`lv_img` 直接吃脚本生成的 RGB565 行图，避开 CJK 字体开关与字号问题；当前行黄、上下行灰靠生成三张不同颜色的行图实现。

## headless 验证（PC 模拟器，无真机手势）
- **坑：CGEventPost / 合成鼠标拖拽打不到 SDL 模拟器窗口，靠模拟滑动截图永远停在封面页。** 窗口拿不到焦点、拖拽落不到 LVGL indev；别在合成手势上调坐标。
- **正解：逐页单独验证渲染**——临时在 `lyrics_ui_init()` 末尾加 `lv_obj_set_tile_id(tv, 1, 0, LV_ANIM_OFF)`，编译、重启、截图确认歌词页；验完**删掉这行重编**，恢复封面起手。这样两页渲染都真截图看过，且不把验证代码留进正式构建。
- **汇报口径：截图证明的是「两页各自渲染正常」，不是「滑动手势已验证」。** tileview 原生手势 + 配置保证滑动，headless 没真验手势就如实说，别把两页渲染通过说成滑动通过。