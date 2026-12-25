---
name: swiftui-glass-ui
description: SwiftUI 毛玻璃/材质界面设计与截图验收
version: 1.0.0
author: Hermes Agent
type: skill
metadata:
  hermes:
    tags: [ios, swiftui, glass, ui, nexus]
    related_skills: [ios-sideload-app-ops]
---

# SwiftUI 毛玻璃（材质）界面

## When to Use

给 iOS/SwiftUI App 做毛玻璃、半透明浮层、"玻璃"视觉时；或用户说"这不叫毛玻璃""这不像玻璃"时加载。

## 第一原则：毛玻璃后面必须有东西可模糊
`.ultraThinMaterial`、`glassEffect(.regular)` 只是把身后的像素模糊透出来。底是纯白/纯黑/极淡渐变时，玻璃看起来就是实色卡片，用户一眼判假。**先造可见色场，再谈材质。**

## 步骤

1. 查现状：找玻璃原语（如 `nexusGlass` / `.background(.ultraThinMaterial)` / `glassEffect`）和它后面的背景组件（如 `NexusBackdrop` / `chatPaper`）。看背景的色团透明度：低于约 0.15 的径向渐变在白/黑底上等于没有。
2. 改背景为色场：4 个大圆 `Circle().fill(tint.opacity(a))` + `.blur(radius: 90)`，用 `GeometryReader` 按屏宽高定位（尺寸用 w*1.0–1.15，offset 用 w/h 比例），`.ignoresSafeArea()`、`.allowsHitTesting(false)`。
   - 透明度：浅色 0.18–0.40，深色 0.14–0.34；用 `@Environment(\.colorScheme)` 分别取值。
   - 至少一个主题色（跟 `accentIndex` 联动）+ indigo + teal + 暖色（orange 低一点），避免只有一色雾。
3. 玻璃面：`.background(.ultraThinMaterial, in: RoundedRectangle(cornerRadius: r, style: .continuous))` + 高光描边 `LinearGradient(white 0.55 → white 0.10 → primary 0.09)`、0.75pt + 很轻的 shadow（black 0.06, radius 10, y 4）。iOS 26 走 `glassEffect(.regular, in: ...)`。
4. 性能：只给栏/卡/浮层加材质，不给列表每一行加 blur。
5. 验收：模拟器截图，浅色和深色各一张，看图里玻璃后有没有颜色透出来。截图发给用户确认，别只报"改了"。

## 坑

- 照抄旧版本"玻璃"参数前先看旧背景：旧版可能本来就是白底假玻璃。用户说不是毛玻璃时，别再把旧常量当基准。
- 旧常量被单测断言（如 `XCTAssertEqual(NexusGlassSpec.backdropAccentOpacity, 0.065)`）：保留旧常量别删，新参数另加常量。
- 材质上叠 shadow 要很轻，重了就像实心卡片。
- Linux 容器没有 swiftc，改完 Swift 只能靠 CI 编译验证；本地不要写"已验证编译"。

## 参考

- `references/nexus-ios-build-screenshots.md`：天枢 Nexus 的 CI 模拟器截图与 IPA 构建通道。
