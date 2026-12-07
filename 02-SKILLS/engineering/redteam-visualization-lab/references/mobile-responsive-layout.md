# 大屏的手机/平板响应式布局

用于用户在手机（竖屏/横屏）或 iPad 上打开态势大屏，反馈「盖住地球 / 文字裁成半截 / 顶部还有播放器 / 全是 bug」时。桌面截图合格不代表手机能用——**用户实际就在手机上看，窄屏布局不是可以打发的副产品**。

## 核心原则

不要把桌面绝对定位缩一缩就当移动端。为竖屏、横屏各写一套独立布局，再按真机逻辑像素验证。

- 竖屏：`@media (max-width:600px)`。
- 横屏/矮屏：`@media (max-height:520px)`。
- 中间宽度 601–1400px 保留桌面收窄版：`@media (min-width:601px) and (min-height:521px) and (max-width:1400px)`。

## 几个必踩的坑与修法

- **窄屏断点复用桌面定位 = 全屏覆盖 / 负高度。** 桌面 `#threat-feed{top:88;bottom:560}` 在 430px 高的横屏手机上 `bottom:560` 使高度算成负数，文字被压得只剩上半截；竖屏若设 `top:76;bottom:76` 则整列铺满盖住地球。**任何 `bottom:X` 都必须小于「视口高 − top」，否则高度为负。** 修法：竖屏改底部抽屉卡片（`top:auto; bottom:80; left/right:10; height:34vh; max-height:340px`）；横屏改左侧窄栏（`left:12; width:250; top:54; bottom:38`）。
- **flex 纵向列表文字被上下裁切，根因是 `flex-shrink`。** `#feed-list{display:flex;flex-direction:column}` 里的条目默认 `flex-shrink:1`，容器放不下时被压缩，配合条目上的 `overflow:hidden` 就把文字上下切掉。**给列表项 `.feed-item{flex-shrink:0}` 让它保持自然高度、交给容器滚动**，再加底部 `mask-image:linear-gradient(#000 92%,transparent)` 让最后一条半露看起来是渐隐而不是被切。
- **播放器控件在状态大屏上是误入元素，移动端更要藏掉。** `.header-right{display:none}` 一并藏掉倍速/暂停/截图；顶部只留 logo + LIVE 状态。
- **移动端隐藏次要面板**：`#stats-panel,#mitre-panel,#attack-detail{display:none}`；保留图例和状态栏，状态栏只留 2–3 项（隐藏第 3、5 项），字号 9px。图例竖屏居中换行紧凑排、横屏改右下角竖排，别压在地球上。

## 相机按宽高比自适应（Three.js 地球）

- 透视相机在窄的竖屏里会把球左右裁掉。按 aspect 算距离：`dist = aspect>=1.5 ? 16 : Math.min(34, 17.5*Math.sqrt(1.5/aspect))`，并相应抬高 `controls.maxDistance`（否则被 clamp）。抽成 `fitCamera()`，初始和 `resize` 都调用。
- 要把球从底部卡片上方顶上去，用**纯平移**：`camera.position.y -= drop` 且 `controls.target.y = -drop` 一起动。只改 target 不改相机位置达不到预期（会改变视角而非平移），实测单独挪 target 球仍被切。
- 横屏左侧有面板时，把注视点左移（`controls.target.x = -1.8`）让球在右侧剩余空间居中。横屏球偏大被底栏裁时，把横屏距离从 16 调到约 19。

## 验证（真机尺寸，不只 1920×1080）

1. 类型检查 → 构建 → 本地无认证 serve 同一份 dist。
2. 用 CDP `Emulation.setDeviceMetricsOverride` 设竖屏 `430×932`、横屏 `932×430`（`deviceScaleFactor=3, mobile=True`）各截一张。**同一 browser 调用里连截多张必须给 `capture_screenshot(path=...)` 指定不同路径，否则互相覆盖成一张。**
3. 每个朝向跑一遍纯描述 vision（只描述看到什么，不评价），逐项确认：文字完整不裁切、地球未被卡片盖/未贴边裁切、无播放器控件、图例不压球。改完复检再交付。
4. 部署后提醒用户强制刷新破缓存；线上 curl 验无口令 401 / 带口令 200 / 新哈希 JS-CSS 200。
