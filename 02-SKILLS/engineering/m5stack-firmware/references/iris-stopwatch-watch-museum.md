# iris StopWatch（C152）扩展：表盘 / 赏析页

## 何时用

- 在 StopWatch C152 上新增页面（名表赏析、腕表博物馆、表盘展示等）。
- 底座是 `drgncabe/m5stack-stopwatch-iris` 这类 iris 工程：ServiceManager + 多 Screen/App，板定义 `esp32s3box` / 16MB，编译环境与已验证底座一致。

## 素材决策：表盘矢量重绘，不用抓来的照片

- 不要把网络抓的腕表照片当表盘。搜具体表款抓到的图片经常跑题（搜计时码表抓到登月照），关键表款还常常一张都抓不到；照片在圆屏上要裁切、清晰度差，更做不了秒针 / 陀飞轮动效。一屏糊图直接触碰用户的审美硬门槛。
- 表盘一律用 M5GFX 绘图 API 在固件里画：外圈测速刻度、计时小盘、时标、品牌字、指针全是矢量图形，清晰锐利，复杂功能才能动起来。
- 找公认好看的成熟项目对标绘制思路（如逐像素重建表盘的开源项目），但外部仓库反复拉不下来时立刻停止重试——矢量方案本身不依赖任何外部资产，别让素材卡住整个活。
- 批次按用户勾选推进：先做盘面清晰、动效好表现、辨识度高的表款，素材难找或盘面难画的放第二批。

## iris 新增一个 Screen：2 个新文件 + 7 处平行表

以 `WatchMuseumScreen` 为例，新建 `include/iris/screens/WatchMuseumScreen.h` 和 `src/screens/WatchMuseumScreen.cpp`，类继承 `Screen`，override `enter/exit/update/draw/handleTouch/onButtonA/onButtonB`。然后按顺序改：

1. `include/iris/screens/Screen.h`：`ScreenId` 枚举加一项，放在 `Count` 之前。
2. `include/iris/App.h`：加该屏的 `#include`。
3. `include/iris/App.h`：成员区加 `WatchMuseumScreen watchMuseumScreen_;`。
4. `src/App.cpp`：`kMainMenuItems[]` 加一项 `{"显示名", ScreenId::Xxx}`。
5. `src/App.cpp`：构造函数初始化列表按成员声明顺序加 `watchMuseumScreen_(),`。
6. `src/App.cpp`：`registerScreens()` 加 `screenManager_.registerScreen(ScreenId::Xxx, &watchMuseumScreen_);`。
7. `src/App.cpp`：`kAppDefinitions[]` 加一条 `AppDescriptor`；秒针这类连续动效用 `AppUpdateClass::Realtime`。

**为什么这 7 处缺一不可**：`ScreenManager` 用 `std::array<Screen*, Count>` 按 `ScreenId` 下标索引，菜单项、注册、descriptor 是三套互不引用的平行表。漏注册则进页黑屏；漏 descriptor 则页面不被驱动更新、翻页不重绘；枚举没加则数组越界。改完用 search_files 数新 `ScreenId` 的出现次数，确认 7 处齐全再编译。

## 圆屏绘制要点

- C152 是 466×466 圆 AMOLED，圆心约 (233, 233)。表盘放中间，表款名 / 赏析文字放上下的窄信息带（y≈8 与 392–452）。
- 文字别越过圆边：第 y 行的可用半宽按 `sqrt(r² − (y−233)²)` 算，先算再画，否则角落文字被裁。
- 字体用 M5GFX 内置 `fonts::FreeSans*pt7b`，但**不是所有字号都存在**：实测这版 M5GFX 有 `FreeSans9pt7b/12pt7b/12ptBold/18ptBold/24ptBold`，没有 `FreeSans5pt7b/6pt7b`——引用不存在的字号直接编译报 `'FreeSansXpt7b' is not a member of 'fonts'`。小字号统一退回 9pt，别凭数字猜字号存在。
- 赏析文案若留在 FreeSans 默认 ASCII 字体里写中文，**编译通过、刷得进，屏幕上是方块**（该字体无中文字形）。用户看不懂英文界面，正解是切 `fonts::efontCN_*`（字号规则见主技能「efontCN 当灰度字库」坑），不要因为省事就把赏析文字改成英文糊过去。
- 静态盘面只在 `needStatic_` 置位时重画，指针按时间每帧重画：既省电，又让动效与渲染解耦。直接用 `M5.Display.drawCircle/fillCircle/drawLine/drawString`，无需建 `M5Canvas`。
