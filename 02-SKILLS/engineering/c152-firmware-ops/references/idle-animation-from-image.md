# 参考图做成 C152 待机动画：切帧 → 内嵌 → 刷机 → 串口验收

用户给一张角色多姿势参考图，要「让她在表上动起来」时按这套走。产物是一段循环播放的待机动画，只改 app 区、不动 bootloader/分区表；换图重跑生成器即可复用。

## 1. 先找到真图、确认网格

- 消息里给的 `/workspace/generated_images/...` 这类路径常不存在；真图在入站目录 `cache/documents/native-inputs/<hash>/<file>.jpg`。先用 `test -f` / PIL 打开确认两个路径哪个真存在，用存在的那个，并读出尺寸。别拿不存在的路径硬往下走。
- 切帧前用 vision 确认参考图的网格布局（几列几行、每格是不是一个完整姿势），别凭文件名或印象猜。多姿势动作表常见 4 列×2 行 = 8 帧；有的格是服装/特效变体，按实际内容定帧数，不强行凑整。
- **C152 屏物理分辨率是 468×468、可视区是内切圆**（board 数据 `panel_co5300 width=468 height=468 offset_x=6`，半径 234）。帧图必须做成 468×468 正方形，不能沿用 400×400——400×400 被库放大到 468 会让角色顶到方形边，圆屏一裁就缺头脚/右下角。
- 切帧配方（PIL）：每格等分裁出 → 前景角色缩到画布的 ~88%（`FIGURE=0.88`，四周留安全边距让整个角色含羽毛/裙摆落进内切圆；用户常要求「人物再放大」，按反馈调这个系数）→ **背景用从原格四角采样的纯深蓝色**（`ImageStat` 取四角均值后纯色填充）→ 前景用极窄羽化 alpha 蒙版叠到正中 → JPEG `quality=90, optimize=True`。8 帧总计约 220KB。等分网格比逐格抠图省时且帧间尺寸一致。
- **别用「放大模糊的整格当背景」**：模糊的背景人物会和前景人物叠出一圈不自然的光晕/重影（用户一眼指出「人物周围一圈那个」）。四角采样纯色背景从根上避免；羽化只留极窄边缘融入背景，`feather≈fg_size*0.13` 偏大也会吃到角色轮廓，定稿要收窄。
- 羽化蒙版做法：`Image.new('L',(size,size),0)` → `ImageDraw.rectangle([f,f,size-f,size-f],fill=255)` → `GaussianBlur(f*0.7)`；`canvas.paste(fg,(off,off),mask)`。完全不做羽化会留下矩形接缝（vision 复查能抓到），但羽化范围过大又会出光晕——两种极端都要避。
- **PIL 在 `/usr/local/bin/python3`（13.0.0），不在 PlatformIO 的 penv python**——切帧/验图脚本一律用 `/usr/local/bin/python3` 跑，`python3` 在 penv 里会 `No module named 'PIL'`。重切后重新跑生成器刷新 C 数组（帧字节变了）。

## 2. 帧数据编进固件

- 写生成器脚本，把每个 jpg 字节编成 C 头文件：`PROGMEM const uint8_t frame_N[] = {...}` + `struct IdleFrame { const uint8_t* data; size_t len; };` + `IdleFrame idle_frames[]` + `idle_frame_count`。生成器留在产物目录，换图可重跑。
- 头文件顶部 `#include <pgmspace.h>`，否则 `PROGMEM` 未定义编不过。
- 主程序保留 greenfield 诊断底座 `M5.Display.wakeup(); M5.Display.setBrightness(255);`，动画叠在它上面，别另起炉灶（见 SKILL.md「greenfield 绿地固件刷完黑屏」）。

## 3. 画帧与节奏

- 每帧先 `fillScreen(TFT_BLACK)` 再 `drawJpg`，别只画不擦——上一帧残留在换帧时叠出花屏/文字残影。
- **画帧必须显式居中 1:1，别用 5 参数简写。** `drawJpg(data,len,0,0,w,h)` 的 `datum` 默认 `top_left`、scale 自动算，只会把图从左上角贴着放大到 w×h，**根本不居中**；帧图小于屏或屏幕是圆形时，视觉上就是「图偏左上、右下缺一块」。正确调用走完整参数：
  ```cpp
  M5.Display.drawJpg(f.data, f.len,
                     0, 0, M5.Display.width(), M5.Display.height(),
                     0, 0, 1.0f, 0.0f, datum_t::middle_center);
  ```
  `scale_x=1.0f` 让 468×468 帧按 1:1 画、`datum_t::middle_center` 按屏幕正中对齐。库源码 `image_info_t::begin()` 里 datum 的 `top_center`/`middle_left` 分支算出 `offX/offY=(fit - w*zoom)/2` 来居中——传 `top_left` 就跳过这段，所以必须显式传 middle_center。用户报「图不居中/右下不全」时优先查这里，别先怪切帧。
- 重切帧后先用 vision 验单帧：角色头顶/脚底/羽毛是否都落在内切圆内（到圆心距离 < 234）、背景有无矩形接缝、**人物周围有无模糊光晕/重影圈**；确认无误再编数组刷机。
- 帧间隔用常量（如 `kFrameIntervalMs=700`），`millis()` 驱动循环，到 `idle_frame_count` 回绕。
- **屏幕只画动画，一个字都别往上写。** BUTTON/GESTURE/TOUCH/帧号等状态一律 `Serial.printf` 走串口。C152 电容触摸会误触发（启动日志大量 `i2c write error : ack wait`），用 `getCount()>0` 去切"诊断界面"会把文字层叠在 JPG 帧上，真机就是"角色图+底部黑条文字"。表盘是给用户看的成品，不是调试面板。
- 触摸/按键照读，但只打串口、不改屏幕内容——既验收了键仍响应，又不会留文字残影。

## 4. 编译与刷机

- `export PATH="/opt/data/home/.platformio/penv/bin:$PATH"; pio run -e m5stack-stopwatch`，确认 SUCCESS 与固件字节数/Flash 占用。
- 只重刷 app：`split -b 131072 -d firmware.bin seg_`，从 `0x10000` 起按 `0x10000 + i*131072` 逐段写，每段独立连接、断链重试 3 次，只认 `Hash of data verified`，最后 hard reset。bootloader/分区表不动（分段刷机与 app 偏移细节见 SKILL.md「刷机断链」）。
- 刷前身份核验用 `--before default_reset`（见 SKILL.md「刷前先验设备身份」）。Mac 上 esptool 在 `~/Library/Python/3.9/bin/esptool.py`，不是容器里的路径——凡在 Mac 上执行的脚本一律写 Mac 路径。

## 5. 串口验收

- 用合规脚本抓（open 前后 `s.dtr=False; s.rts=False`，或按需 RTS 主动复位抓启动日志；细节见 SKILL.md「抓交互日志的坑」）。
- 通过判据：出现 `idle animation ready - N frames` + `[anim] frame k/N` 连续循环 + `detected board=30 name=M5StopWatch` + 亮度 255 + 触摸/按键事件。连续两轮帧日志才算真在循环，单帧日志不足以证明动画跑起来。
- 另须确认屏幕无任何诊断文字：`grep -cE 'TOUCH AGAIN|BUTTON|GESTURE|TRACKING|TOUCH \('` 应为 0，并请用户实拍确认画面只有角色、无底部文字条。串口里触摸/按键计数为 0 不代表屏幕没被误触发——别用"用户碰了屏幕"去解释画面上的文字，用户否认时先查自己代码里往屏幕写文字的调用。

## 7. 多组动作循环包（现成 N 组素材 → 分组轮播）

上面 1~6 节是「一张多姿势网格图 → 8 帧」；当素材是**现成的动作包**（若干组，每组独立 PNG 帧 + GIF 预览 + 索引 md，如四组动作各 12 帧）时，按本节走。

- **先读素材自带索引 md + 一组首帧**：用 vision 确认单帧是竖版立绘（如 296×444）、纯色背景、全身居中、无装饰，就能直接复用第 1 节切帧配方。竖版帧缩放按高度定：`target_h = CANVAS*FIGURE`，`target_w = src_w*(target_h/src_h)`，别按宽度缩导致脚底出画。
- **容量先验**：帧数从 8 涨到几十时先算总字节。`default_16MB.csv` 里 app0 是 `0x640000`（6.25MB）；48 帧 × 约 18KB ≈ 863KB + 程序 0.8MB ≈ 1.4MB，远够用。刷机 `split -b 131072` + `0x10000 + i*131072` 循环自动适配段数（1.4MB 是 11 段），不用改偏移，只换 FW 文件名。
- **轮播状态机用显式三变量，别靠相邻帧 group 变化累加遍数**：正确写法是 `current_group` / `frame_in_group` / `group_repeat`。`frame_in_group++` 到 `kFramesPerGroup` 归零并 `group_repeat++`；`group_repeat` 到 `kLoopsPerGroup` 归零并 `current_group++`（到组数回绕）。踩过的坑：第一版用「当前帧 group ≠ 上一帧 group 就 group_repeat++」，刚跨进第 2 组就被当成播完 2 遍直接跳过，串口组序列变 `0→1→3` 漏掉一组。**按相邻帧差异推状态必漏组，必须用计数器显式推进。**
- 帧间隔按素材预览帧率定（GIF 约 8fps → `kFrameIntervalMs=130`），别沿用静态待机的 700ms，否则动作像幻灯片。
- **轮播验收要查组序列不漏组，不只是查帧在跳**：从 `[loop] ... group=N` 日志抽 group 号、对连续重复去重（`awk 'NR==1||$0!=p{printf "%s ",$0;p=$0}'`），确认所有组号都出现且按序循环（如 `0 1 2 3 0 1 2`）。只数总帧数会漏掉被跳过的组——上面的 bug 就是 122 帧看着在跑、实际少一组。
- **多帧大图固件"串口在跑≠屏幕在显示"**：48 帧 × 468×468 的固件曾出现串口 `[loop]` 正常滚、app 11 段全 verify OK、帧数据 hash 与 jpg 逐字节一致，但真机屏幕黑。帧数从 8 涨到几十是显示风险点，不是单纯容量问题（app0 6.25MB 装得下）。这类"程序活着但屏黑"只能靠用户实拍确认，容器侧无从判定；定位时做单变量对照（draw 代码+帧间隔照抄已亮版本、只换帧数据），根因未坐实前别下结论。
- 用户迟迟不回屏幕状态时，退回到他已认可能显示的固件（如 8 帧定版 bin），把一个待确认问题交回去，别让设备停在未验收的实验版上（详见 SKILL.md「串口活着 ≠ 屏幕在显示」）。

## 6. 留痕与回滚

git 单独开分支，产物目录放：原图、每帧 jpg、生成的 C 头、生成器脚本、动画版与动画前 main.cpp、固件 bin、README（写清素材尺寸/切法/帧数/字节数/刷机偏移/验收日志）。README 里标明回退到动画前 main.cpp 重编重刷 app 即可恢复，不动分区表。
- 推含大固件 bin 的分支会断链（`send-pack: unexpected disconnect while reading sideband packet` / `remote end hung up unexpectedly`），不是推失败——直接重试，并加 `git -c http.postBuffer=524288000 push <remote> HEAD:<branch>` 稳定上传。push 输出 `Everything up-to-date` 前先看 `git log origin/<branch>..HEAD` 确认本地 commit 是不是真上去了，别被旧提示误导。
