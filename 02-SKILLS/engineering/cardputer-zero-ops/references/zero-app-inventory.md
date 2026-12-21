# Zero 应用显示名 → 包名（APPLaunch 菜单）

对照方法：读 `/usr/share/APPLaunch/applications/*.desktop` 的 `Name=`（多数 desktop 不归包管，`dpkg -S` 查不到，少数包自带）；`dpkg -l | grep <关键字>` 也能按 Description 搜。

| 菜单名 | 包名 | 说明 |
|---|---|---|
| TeeVee | teevee | 网络电视/广播 |
| CyberCam | cybercam | 赛博相机（离线相机） |
| CZ Cam | czcam | 相机（ISO/快门 HUD） |
| Cyber Eye | cyber-eye | 滤镜相机（Matrix 雨/热成像等） |
| Remote | zeroremote | 手机浏览器看屏幕/键盘/文件，走 Tailscale |
| Clawputer | clawputer | Claude Code 掌上版 |
| Colibri | colibri | 聊天 + REPL（可配模型，见 SKILL.md） |
| 起卦 | qigua | 梅花易数起卦 |
| CardShot | cardshot | 截屏/录屏，带网页访问 |
| Sparrow | sparrow | 星空 + 个人星盘（占星类） |
| TailZero | tailzero | Tailscale 管理 |
| Peers | cz-peers | Tailscale 设备列表 |
| Voice Input | voice-input | 语音输入 |
| （拼音输入） | cardputer-pinyin | 离线拼音输入 |
| PocketFish | pocketfish | 口袋鱼缸 |
| Qintian | qintian-zero | 黄历/历法 |
| Tianshu / Tianshu Next | tianshu-zero / tianshu-zero-next | 天枢聊天智能体 |
| 相机 | camera | M5 官方相机 |
| Cardputer TV | cardputer-zero-iptv | IPTV 播放器 |
| CardTube | cardtube | YouTube 音频/视频 |
| CardBili | cardbili | B 站客户端 |
| StreamPlayer | streamplayer | Emby/Jellyfin 播放器 |
| Frame | frame | 视频串流 |
| Tyrell Video | tyrell-video | 本地视频播放器 |
| Music / LoFiBox / Piano / Rec | m5cardputerzero-music / lofibox-cardputer-zero / m5cardputerzero-piano / m5cardputerzero-recorder | 音乐类 |
| PocketFish 之外的宠物 | z-pet / zerogotchi / cpzcat | 宠物/壁纸/猫键盘 |
| TIC-80 | tic80-c0 | 像素游戏小电脑（fantasy console）：自带小游戏 + 写代码做游戏，不是命令行工具 |
| TinyHermes | tinyhermes | 对接本机 Hermes 的客户端 |
| Zero Browser | zero-browser | 浏览器 |
| PAL 1 Zero | xianjian1-zero | 仙剑一：空壳引擎不带游戏数据，要导入 DOS 数据（见 zero-app-resource-recipes.md） |
| 其他 | applaunch、cz-battery-saver、czproxy、lan-proxy、zero-ssh、zerokiwix、zerosky、retro-zero、flightzero、planes-overhead、proj-2026-117、m5cardputerzero-files、m5cardputerzero-keyboard-guide、pocket-zero-tools、cz-wasdf、cardterm、airkeys-zero | — |

用户已从菜单删掉：teevee、cybercam、czcam、cyber-eye、zeroremote、clawputer、qigua、cardshot、sparrow、tailzero、voice-input、cardputer-pinyin、tinyhermes、frame、zero-browser。剩下的别主动推荐这几个。

最近一次清理又删：tianshu-zero（旧天枢）、cardtube、cardputer-zero-iptv、streamplayer、tyrell-video、lofibox-cardputer-zero、cpzcat、airkeys-zero、zerogotchi、zerokiwix。菜单剩 28 个，爸爸点名要留的：proj-2026-117（他的钦天/罗盘项目，菜单名「117」）、qintian-zero、tianshu-zero-next、cardbili、m5cardputerzero-music、flightzero、planes-overhead、m5cardputerzero-piano、z-pet、m5cardputerzero-recorder、zerosky。

再删：工具箱（pocket-zero-tools）、口袋鱼缸（pocketfish）——爸爸点名删的，别装回；两者是 dpkg 包，`dpkg -P` 会连带删 `.desktop`。

手动补装的预装应用（不归 dpkg，purge 别的包不会带回来）：计算器（`/usr/share/APPLaunch/bin/M5CardputerZero-Calculator` + `applications/calculator.desktop`，Name 中文、Exec 绝对路径、Icon=share/images/calculator.png），中文版二进制在 `/opt/data/cache/scratch/hanhua/out/`。

菜单体检用 `scripts/zero_menu_audit.sh`（逐条查 .desktop 的 Exec 存在性，相对路径按 /usr/share/APPLaunch 解析；`pocketfish.desktop` 的 Exec 原本就是相对路径 `bin/M5CardputerZero-PocketFish`，能解析不算坏）。
