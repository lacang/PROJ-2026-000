# 天枢 Nexus iOS：截图与 IPA 通道

## 源码与分支

- 主仓库 `/opt/data/nexus`，worktree 在 `/opt/data/worktrees/nexus-*`。
- 0.8.3 主线分支 `feat/nexus-hermes-dsh-merge`（worktree `/opt/data/worktrees/nexus-hermes-dsh-merge`），玻璃原语在 `ios/Modules/NexusHermesKit/Sources/NexusDesignTokens/NexusGlass.swift`，页面在 `ios/NexusCore/Sources/NexusCore/`。
- 设计类改动提交在 nexus 仓库（本地 commit，不 push main）。

## 模拟器截图（验真玻璃）

- 仓库 `lacang/nexus-ci`，分支 `probe/083-screenshots`，workflow「Probe 0.8.3 simulator screenshots (macos-26 / Xcode 26.2)」，push 到该分支即触发。
- nexus-ci 分支里是 `ios/` 源码的一份拷贝，不是引用 nexus 仓库：改完 `NexusGlass.swift` 要 cp 过去、commit、push 才生效。`ios/preview-083.sh` 在临时拷贝里打预览补丁并跑 `xcodegen` + 模拟器截图。
- 该 runner 用 Xcode 26.2 / iOS 26.2，走 `glassEffect` 分支，能验 Liquid Glass；产物 artifact 名 `083-previews`。
- 下载用 `/opt/data/cache/scratch/gh_shots_watcher.py <run_id>`；它硬编码输出目录，改一份副本换 OUT 目录，别覆盖旧截图。

## IPA 构建

- 仓库 `lacang/nexus`，workflow `ios-unsigned-ipa.yml`，`workflow_dispatch` 指定分支。
- runner 是 macos-15 / Xcode 16.4，编译时走 `.ultraThinMaterial` 回落分支；所以截图（iOS 26）和 IPA（回落）两条路都要看过。
