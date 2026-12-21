# Cardputer Zero 中文化（把设备界面翻成中文）

目标：菜单名、系统语言、能改的软件界面全部中文。一次动一层，改前备份，改后用 preview/截图验证。

## 1. 菜单名（.desktop）

- 目录 `/usr/share/APPLaunch/applications/*.desktop`（28 条，不归 dpkg 管，直接改）。
- 改 `Name=`、`Name[zh_CN]=`、`Comment=`、`Comment[zh_CN]=` 四行；原件先 `cp -a` 到 `/home/admin/backup-desktop-<date>/` 可回滚。
- APPLaunch 只在启动时读 .desktop，改完要 `systemctl --user restart APPLaunch`（或正常重启桌面）才看得到。
- 验证菜单前先 `systemctl --user is-active APPLaunch.service`：屏幕可能被另一个 app 的 transient 单元占着（如 `tianshu-review421.service`），别杀别人的进程，等它结束再起 APPLaunch 截图。
- 常用中文名对照：Calendar 日历 · CardBili 哔哩哔哩 · cardterm 终端 · Colibri 蜂鸟 · cz-battery-saver 省电 · cz-peers 设备互联 · czproxy CZ 代理 · cz-wasdf WASDF 文件管理 · Files 文件 · FlightZero 航班雷达 · Keyboard Guide 键盘指南 · LAN Proxy 局域网代理 · Music 音乐 · Piano 钢琴 · Planes Overhead 头顶航班 · PocketFish 口袋鱼缸 · Tools 工具箱 · qintian 钦天监 · Rec 录音 · Retro-Zero 复古游戏 · tianshu-next 天枢 · PAL 1 Zero 仙剑一 · ZClaw 智爪 · ZeroSky 星空 · Zero SSH SSH 终端 · Z-Pet 电子宠物 · Camera 相机 · 117 保留。

## 2. 系统语言

- 镜像 `locale -a` 只有 `C.utf8`；`/etc/locale.gen` 里 zh_CN.UTF-8 是注释掉的，`/usr/share/locale` 已有 zh_CN 翻译包。
- 生成：`sudo -n localedef -i zh_CN -f UTF-8 zh_CN.UTF-8`（不用改 locale.gen 再 locale-gen，慢）。
- 设默认：`sudo -n update-locale LANG=zh_CN.UTF-8 LANGUAGE=zh_CN:zh`（写 `/etc/default/locale`，下次登录/启动生效）。

## 3. 应用界面分三类，先分类再承诺

1) 自带 i18n，只改配置：
   - lan-proxy：`~/.config/lan-proxy/language.json` 写 `"cn"`（`client.py load_language()` 默认 en；UI 自带头文件式 EN 词典，中文文案就在源码里）。
   - zero-ssh：`detect_language()` 读 `LC_ALL/LC_MESSAGES/LANG` 或 `/etc/default/locale` → 系统语言改成 zh 后自动中文（`tr(zh,en)` 双语）。
   - tianshu-next：`~/.config/tianshu-next/threads.json` 的 `options.zh` / `language_set`。
   - xianjian1-zero：`launcher.py` 本身即中文，无需改。
   - Calendar（ELF）：`~/.config/cardputerzero-calendar/config.txt` 里 `language=auto` 会读 LANG/LC_ALL，系统语言切 zh 后自动中文（strings 里有 Auto/English/Chinese/Japanese，不必改配置）。ZeroSky 带 kChineseFonts；CardBili 带 zh-TW 翻译表 → 这些在应用内设置里切。
2) Python / PIL 或 shell 脚本：可改源码翻译（cz-battery-saver、cz-peers、zero-ssh 的 python、z-pet 的 pygame）。
3) 编译好的 arm64 ELF（多数）：界面英文写死在二进制，没有语言包，改不了；要中文得拿 M5 开源代码重编译（github.com/CardputerZero 组织下的 launcher 等）。属于大工程，没人点名别主动承诺；用户点头后整条流水线（容器代理下源码、lv_font_conv 字体加汉字、服务器交叉编译、fb 拓帧验证）见 `references/zero-elf-i18n-rebuild.md`。先扫一遍再下结论：`cd /usr/share/APPLaunch/bin && for f in *; do echo "$(strings "$f" | grep -ciE '中文|chinese|zh_CN|简体') $f"; done | sort -rn`；实测只有 cardterm/CardBili/zerosky/Calendar/cz-wasdf/mihomo 有零星中文串，且 /usr/share/locale 下没有对应 .mo 资源，实际不生效（cardterm/zerosky 会读 LANG/LC_ALL，但无翻译表）。

## 4. PIL 应用汉化要点

- 字体必须换成 CJK：`/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc`，PIL `ImageFont.truetype(path, size, index=2)`；
  .ttc 索引 0=JP、1=KR、**2=SC**、3=TC、4=HK —— 不写 index 会画出日文字形/缺字。粗体用 `NotoSansCJK-Bold.ttc`。
- 320×170 屏：14px 中文一行约 22 字，标签 4 字内；长英文句子拆短或缩写。
- 改完先编译检查：`python3 -m py_compile file.py`；目录属 root 时它往 `__pycache__` 写会 PermissionError → `sudo -n` 跑或 `python3 -c "import py_compile; py_compile.compile(p, cfile='/tmp/x.pyc')"`。
- 预览验证：很多 PIL 应用有 `--preview out.png`（如 cz-battery-saver），把图拉回本地用 vision 看有无方块/截断；lan-proxy `--preview` 支持 `--lang cn`。
- 备份：`sudo -n cp -n <原文件> /home/admin/backup-i18n-<date>/`，改完 `sudo -n cp` 覆盖；整目录（如 /opt/z-pet）备份按目录：`sudo -n tar czf $B/z-pet-orig.tar.gz -C /opt z-pet`。
- pygame 应用（z-pet）：字体在 `core/display.py` 的 `FONT_PATHS_SANS`/`FONT_PATHS_MONO` 候选表，把 `/usr/share/APPLaunch/share/font/AlibabaPuHuiTi-3-55-Regular.ttf`（设备自带 8.5MB 中文 TTF）放最前——`pygame.font.Font` 读不了 .ttc 索引，别指望 NotoSansCJK ttc。数据文件里的展示文字（`data/species.json` 的 name/tagline/ability.name/desc）也要翻，id、数值、evolutions 键不动。
- 终端 TUI 应用（cz-peers，ANSI 文本界面）：代码自带 `text_width/clip` 按 east_asian_width 算格宽，可直接全翻；APPLaunch 终端约 45 列、中文每字 2 格，一条文案别超约 22 个汉字。只翻界面串：tailscale 命令输出解析串（'Connection refused' 等）、ssh 参数、JSON 键保持英文。
- 大应用（几千行、几百条串）可拆给子代理在本地拷贝里翻，回来先本地 `py_compile` + JSON 校验，再 tar 覆盖设备并留原版备份。

## 5. SSH 传文件坑

- 用 `ssh ... 'tar czf - 路径' > x.tar.gz` 拉文件时，同一命令行里再 `; ls; wc -l` 的输出会跟着 tar 流写进 stdout，gzip 报 trailing garbage、tar 解压状态 2（有时只解出前面几个）。追加信息要 `>&2` 或另起一次 ssh。
- scp 走不了（要 askpass），拉文件一律 `ssh ... 'cat 路径' > 本地文件 2>/dev/null`；拉 tar 同理。
- `tar czf - --exclude='__pycache__' 路径`：`--exclude` 必须写在文件参数前面，放到后面 GNU tar 直接报错退出（exit 2）。
