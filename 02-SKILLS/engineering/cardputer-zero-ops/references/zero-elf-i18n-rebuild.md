# 编译型 ELF 应用中文化（交叉编译重建）

适用：界面文案写死在二进制里的 arm64 ELF（Keyboard-Guide 已验证走通全流程）。用户不点头重编时只做菜单/系统语言层；点头后按这条链做，一次一个应用。

**铁律：编译不占掌机。** 掌机同时是真机验证机，所有重编都在服务器 <服务器IP> 上做，产物最后一次性推回去装、只重启界面一次；装之前先跟用户打招呼。多应用并行时每包交给独立后台 `hermes -z` 子代理（见 `delegated-work-supervision`），统一禁令「不许 ssh 写掌机」，由父会话串行部署。

## 0. 造物链四步

1. 容器代理下源码 → 2. 本地改文案 + 重建字体 → 3. 服务器 aarch64 交叉编译 → 4. 推回设备、备份原版、实屏抓帧验证。

## 1. 拿源码（容器内走代理，别直连）

- `curl -sL -m 180 -x http://127.0.0.1:7890 -o x.tgz https://github.com/<owner>/<repo>/archive/refs/heads/<branch>.tar.gz`。GitHub 直连和 ghfast/gh-proxy 镜像都慢或截断（下到一半 tar 报 unexpected EOF）；容器代理 127.0.0.1:7890 可用（`curl -x http://127.0.0.1:7890 -I https://github.com` 200）。
- `git clone` 对 CardputerZero 的部分仓库拿到空仓库（`does not have any commits yet`），改下 archive tarball。
- 默认分支：Keyboard-Guide=main，launcher=master（先 `curl -s https://api.github.com/repos/<owner>/<repo>` 看 `default_branch`，不要猜）。
- 用户自有项目（天枢、117、钦天监）明确排除，不动。

## 2. 改文案

- 用 Python 按明文子串替换 `src/**/*.cpp|hpp` 里的字符串常量。C++ 源码里的 `\n`、`\"` 是反斜杠+字符两个字面字符，Python 模式串里也要写成 `'\\n'`、`'\\"'`；替换后用 `s.count(old)` 核对命中数，0 命中的打印 repr 看实际字节。
- 翻译前 `grep -rn` 全仓扫一遍英文字面量（不能只改 `guide_model.cpp` 这种主文件）——默认文案可能也在头文件里（Keyboard-Guide 的默认 prompt 在 `src/core/guide_types.hpp`，漏掉会让首屏仍是英文）。
- 界面里用于输入的练习目标串（如 `Hi,M5Stack!`）、keycap 名（shift/sym/fn/OK）、解析/日志串不要翻。
- 文案与常量要同步：view 里拿 prompt 前缀做比较的常量（如 `kOverviewPromptPrefix`）必须与 model 里生成文案的前缀逐字一致，改了一边忘另一边会走错分支。

## 3. 字体加汉字（lv_font_conv）

- 仓库 `src/assets/fonts/<font>/font_config.json` 的 `targets` 一般只有 `ranges: ["0x20-0x7E"]`，汉字不在里面，直接编会显示方块/缺字。
- 做法：收集译文里出现的所有非 ASCII 字符（读改后的 .cpp，`ord(ch)>127`），写成字符串塞进对应 size（10、14）的 `symbols` 字段，再跑生成脚本。
- 装工具：容器有 node，全局 npm 目录不可写（EACCES）→ 用局部前缀 `npm i --prefix /path/fonttools lv_font_conv --registry=https://registry.npmmirror.com`，二进制在 `fonttools/node_modules/.bin/lv_font_conv`；脚本用 PATH 找 `lv_font_conv`，用环境变量 `LV_FONT_CONV=<路径>` 指过去。
- 跑生成时顺带要 Python 包 png/lz4/Pillow（构建期 convert_images 也要），容器里缺 lz4 时换到有 `.venv` 的服务器上跑或先建 venv。
- 生成的 `src/assets/res_c/*.c` 和 `src/assets/assets.h` 是构建输入，改字体后连它们一起传回服务器。

## 4. 服务器交叉编译（构建机 ag@<服务器IP>）

- 工具链：`cmake`、`g++-aarch64-linux-gnu`（apt 装过即在）；设备本身没编译工具、内存 ~86M，不在设备上编。
- 依赖源码（lvgl v9.5.0、spdlog v1.17.0、smooth_ui_toolkit v2.13.0、miniaudio 0.11.25 等，看仓库 `bootstrap.sh`/`repos.json`）在容器走代理下成 tgz，传到服务器 `dependencies/<name>/` 里 `tar xzf ... --strip-components=1 -C <name>`。
- 构建期要 Python 包：仓库根 `python3 -m venv .venv` + `.venv/bin/pip install -i https://pypi.tuna.tsinghua.edu.cn/simple pypng lz4 Pillow`（CMake 会优先用 .venv 的 python，没有会停在 "pip3 install Pillow" 提示）。
- 命令：`cmake -S . -B build/cp0 -DKEYBOARD_GUIDE_USE_SDL=OFF -DCMAKE_TOOLCHAIN_FILE=cmake/aarch64-linux-gnu.cmake && cmake --build build/cp0 -j4`，产物在 `dist/<原名>`（Keyboard-Guide 约 4.85MB，原版 2.6MB）。
- **容器→服务器传文件**：`/opt/data` 在宿主机是 `/opt/hermes-agent/data`，ag 用户无权读/写 → `sudo -n bash -c "cp /opt/hermes-agent/data/... /home/ag/cz-build/ && chown ag:ag ..."`，通配符必须在 sudo 的 bash 里展开，放外面会被当前用户 shell 先展开成空。

## 4b. launcher 仓（APPLaunch 等）用 scons + SDK，不是 cmake

launcher（CardputerZero/launcher，默认分支 master）下 `projects/APPLaunch` 自带 SConstruct，走 SDK 的 scons 构建，和 Keyboard-Guide 的 cmake 链完全两套，别拿 cmake 去套。

1. 依赖：`python3 -m venv <dir>/lvenv && lvenv/bin/pip install -i https://pypi.tuna.tsinghua.edu.cn/simple scons parse requests tqdm`（系统 pip3 被 PEP 668 挡）。
2. SDK：**必须用 launcher 仓锁定的那个 submodule commit，不要拿 m5stack/M5Stack_Linux_Libs 的 master。** 锁定的 sha 这样取：`curl -s -x http://127.0.0.1:7890 https://api.github.com/repos/CardputerZero/launcher/contents/SDK | python3 -c "import sys,json;print(json.load(sys.stdin)['sha'])"`，再下 `https://codeload.github.com/m5stack/M5Stack_Linux_Libs/zip/<sha>` 解到 `launcher/SDK`。症状：master 的 SDK 不读 `build/config/config_tmp.mk`，跨编配置（sysroot/工具链）传不进 os.environ，scons 掉进 pkg-config 分支报 `NameError: pkg_config_cflags is not defined`；换锁定 commit 后 `SDK/tools/scons/project.py` 里能看到 `--defaults ... config_tmp.mk` 与 `CONFIG_TOOLCHAIN_SYSROOT` 分支，构建即通。判断对不对一格：`grep -c config_tmp SDK/tools/scons/project.py` 大于 0 才是对版本。
3. SDK 要的第三方源码都在 `SDK/github_source/<name>/`，缺哪个 scons 会报 Fatal，按 `SDK/github_source/source-list.sh` 里的 `git_clone_and_checkout_commit <url> <commit>` 行用 codeload zip 下（`https://codeload.github.com/<owner>/<repo>/zip/<commit>` 走容器代理），解包到 `SDK/github_source/<name>`。APPLaunch 基线要的是：`lvgl/lvgl_9_5/lvgl`（dianjixz/lvgl，要求放在三级目录 `github_source/lvgl/lvgl_9_5/lvgl`，104MB zip）、`github_source/eventpp`（wqking/eventpp）、`sigslot`、`smooth_ui_toolkit`、`spdlog`（都在 `ext_components/*/SConstruct` 里写死了 commit，照抄）。缺项时 `SDK/tools/scons/SConstruct_tool.py` 的 check_component 会在没有 tty 的环境里弹 Y/N 读 input 抛 EOFError 卡住——补文件比改脚本好；真要改，把它落回 `GIT_REPO_PATH/<name 小写>` 并 `export CONFIG_REPO_AUTOMATION=y`。
4. 交叉 sysroot：`projects/APPLaunch/SConstruct` 会读 `ext_components/cp0_lvgl/sdk_version.txt` 的版本号，去 `https://github.com/CardputerZero/M5CardputerZero-UserDemo/releases/download/<ver>/sdk_bsp.tar.gz` 下预编译 sysroot（约 436MB，代理下，`curl -C -` 续传）。放成 `SDK/github_source/static_lib_<ver>/` 并写入 `version` 文件（内容 `<ver>`）。**没有它时 cp0_lvgl 的 SConstruct 会掉进 pkg-config gio-2.0 分支报 glib 缺失，这是误导：不是叫你去 apt 装 libglib2.0-dev，是 sysroot 没就位。**
5. 编（用锁定 SDK 时这组 export 必须带齐，缺了会找不到 `curl/curl.h` 或走错分支）：
   `su - ag -c "cd /home/ag/cz-build/launcher/projects/APPLaunch-cn && export CONFIG_DEFAULT_FILE=linux_x86_cross_cp0_config_defaults.mk GIT_REPO_PATH=/home/ag/cz-build/launcher/SDK/github_source CONFIG_REPO_AUTOMATION=y CONFIG_TOOLCHAIN_SYSROOT=/home/ag/cz-build/launcher/SDK/github_source/static_lib_v0.0.7 CONFIG_GCC_DUMPMACHINE=aarch64-linux-gnu CONFIG_TOOLCHAIN_PREFIX=aarch64-linux-gnu- PATH=/home/ag/cz-build/lvenv/bin:\$PATH && scons -j3"`，产物 `dist/M5CardputerZero-APPLaunch`，4 核约 3–5 分钟（全量，含 lvgl 例子）。改文案改**副本目录** `projects/APPLaunch-cn`（`cp -a APPLaunch APPLaunch-cn`），原目录留作基线对照与回滚；改前先确认基线能编过再动文案。
6. 体积大、下载慢的坑：容器没 unzip → `python3 -c "import zipfile; zipfile.ZipFile(...).extractall(...)"`；大文件 curl 会超时但已在下 → 先 `tar tzf` 验完整，断了用 `curl -C -` 续传再 scp。
7. 启动器字体（两条路）：
   - 位图 `LV_FONT_SOURCE_HAN_SANS_SC_16_CJK` 只有约 1200 个字（`unicode_list_1` 12 条 + `unicode_list_5` 1187 条），译文 350+ 个不同汉字里大部分会掉字，**别以为 lv_conf 开了它就够**。
   - 设置页走的是 FreeType：`ext_components/cp0_lvgl/include/settings_fonts.hpp` 的 `sans()` 原只取 DejaVuSans（无汉字，中文全豆腐块）。改成回退链 `cjk("NotoSansCJK-Regular.ttf", "DejaVuSans.ttf", "AlibabaPuHuiTi-3-55-Regular.ttf")` 即可——仓库自带 `projects/APPLaunch/APPLaunch/share/font/NotoSansCJK-Regular.ttf` 与 `AlibabaPuHuiTi-3-55-Regular.ttf`，不用 lv_font_conv，改前留 `.bak`。
   - 用 `lv_font_montserrat_*` 的页面（坦克大战/贪吃蛇/SSH/Python/CLI 终端的帮助浮层、SSH 表单）没有汉字字形，改字前必须先换字体，属于明确的未完成项，汇报时要单列。

## 4c. 多应用并行分包（一轮把剩下的都做完）

- 公共说明写一份 `BRIEF.md`（构建机路径、代理、已备好的依赖与 venv、掌机只读纪律、产物落 `hanhua/out/<原文件名>`、每包 `REPORT.md` 要写哪些栏、硬截止时间），每包一份 `task.md`（按包列优先级顺序、能交几个交几个）。
- 启动：`start_all.sh` 里对每包 `( cd <包目录> && timeout 2400 hermes -z "$(cat task.md)" > run.log 2>&1; echo "$pkg exit=$? $(date +%H:%M:%S)" >> status.log ) &` 然后 `wait`，整个脚本 `terminal(background=true, notify=true)` 跑；`hermes -z` 干活期间 run.log 只有一行警告、结束才吐总结，别误判没在跑——看 `ps -eo pid,etime,args | grep 'hermes -z'`。
- 任务说明里写明「掌机一律不许写（不 scp、不装、不重启、不改文件），只允许只读对比」，统一由父会话部署；子代理实测一包两应用约 10–15 分钟。
- 子代理写完 REPORT 后可能还会继续改再覆盖 `out/` 里的二进制（第一批产物是半成品）；**部署前 `md5sum` 比 out 与设备，不一致就再装一次并复核**，别信任第一次 scp 的结果。
- 装的时候若掌机屏正被用户开着别的 app（如天枢）占着：只 `sudo -n install` 文件，不 `systemctl --user restart APPLaunch`（会把用户踢出当前会话），告诉用户下次回桌面生效；要重启前先看 `pgrep -af tianshu-next`。

## 5. 部署 + 验证

- 备份原版：`sudo -n cp -n /usr/share/APPLaunch/bin/<名> /home/admin/backup-i18n-<date>/<名>.orig`，覆盖后 `chmod 755`。
- 验证中文字符串在不在：`python3 -c 'd=open(path,"rb").read(); print(d.count("中文串".encode()))'`；或 `grep -ac 中文串 二进制`（`strings`/`grep` 默认按 4 字节算串长，两个字的汉语词会被跳过，恒为 0 是假象）。反查源码同理：替换脚本可能把中文写成 `\xe8\xae\xbe` 字节转义，扫 UTF-8 汉字得 0 不代表没改，要把转义解回再统计字形覆盖。
- 实屏抓帧（grim 不可用或屏幕被别的 app 占着时）：设备 fb 是 320×170、16bpp、stride 640 → `sudo -n cat /dev/fb0 | head -c 108800 | base64 -w0`，本地 Python 按 RGB565 解（`v=lo|hi<<8; r=(v>>11)&31; g=(v>>5)&63; b=v&31`，各乘 255/31 或 255/63）转 PNG 后 vision 看。
- 短起应用抓帧：本地写 `cap.sh`（`(timeout 14 <app> >/tmp/log 2>&1 &); sleep 3; sudo -n cat /dev/fb0 | head -c 108800 | base64 -w0`）用 `ssh 'bash -s' < cap.sh` 跑；启动会占屏但退出后 tianshu-next 这类常驻 app 会自己重绘回原画面，不丢状态。
- 抓回来的 base64 前面可能混着 SSH 提示行，取最后一条长度 >1000 的行再 b64decode。

## 6. 待译大仓盘点

- launcher 仓库（projects/APPLaunch 等，含 AppStore/Calculator/ZClaw/CameraApp）77MB，APPLaunch 单独约 2049 个字符串字面量——是最大头，按文件分批翻、先翻 UI 可见 label 与 settings，别一次全改。
- 未找到开源源码的：航班雷达、头顶航班、CZ 代理、cardterm、仙剑一、retro-zero、口袋鱼缸。
