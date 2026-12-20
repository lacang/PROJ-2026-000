# Zero 上练围棋 / 死活题的选型（2026-12-20 调研）

## 设备约束

- 屏 320×170（fb 16bpp），终端约 45×10 字符 → 19 路摆不下，9 路勉强（9 行棋盘 + 状态行）。
- 完整桌面 + Chromium + grim：单文件 HTML 应用能直接在 Chromium 里开，不限于终端。
- 内存小，KataGo（含 KaTrain）不要碰；死活题纯 SGF 判定不需要引擎，几十 MB 就够。

## 对弈（跟 AI 下）

- termsuji-local（github.com/JollyGrin/termsuji-local，Go/bubbletea）：终端棋盘，9/13/19 路、10 档难度、悔棋、SGF；release 有 linux_arm64 二进制（约 6MB），引擎要本机装 gnugo。Zero 上只下 9 路。
- gnugo 本体：Debian 源里有，能当引擎也能 ASCII 盘面直下。
- dango（gsobell/dango）：ncurses 双人对下，无 AI，不推荐当主力。

## 死活题

- GitHub 没有终端 TUI 死活题工具（搜 tsumego tui / terminal / cli 均 0 结果）；成熟的都是 GUI/安卓/网页：Ten Thousand Tsumego（安卓，1 万题）、TsumegoLab（网页 + KataGo）、KaTrain（桌面）、frank_go（桌面，4700 题）、go-tsumego（单文件 HTML，18 题，可在 Zero 的 Chromium 里直接开）。
- 题库 SGF 合集：github.com/benjaminmantle/baduk-study-material（Cho Chikun 死活大全 900 题、玄玄棋经、Gokyo Shumyo）。
- 可行路线：写个薄终端 TUI（Python，读 SGF 题库、9 路内摆盘、判对错、提示/正解、进度记录），或把单文件 HTML 死活题塞进 Chromium。用户倾向死活题方向。