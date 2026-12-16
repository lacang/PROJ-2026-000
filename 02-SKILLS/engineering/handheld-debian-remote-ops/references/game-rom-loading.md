# 往掌机灌游戏 ROM

## 读 ROM 的目录约定
- retro-zero 是 libretro 前端，从 `$HOME/roms`（掌机即 `/home/admin/roms`）读游戏。放到这个目录，打开应用即在列表里出现，无需改配置。
- ROM 有两份 kit：`/opt/data/zero-01/kit/optional/roms/gba/`（主用）和 `/opt/data/zero-01/card-package/kit/optional/roms/gba/`（打包副本）。**别假设主用目录根目录就是中文版**——实测主用目录根目录混着英文原版，成品中文 ROM 反而齐备在 `card-package/` 那份。动手前对全盘 `*.gba` 算 MD5、和汉化清单比对，把成品找齐，别急着重新下载。英文原版一律放 `_english_original/` 子目录留回滚。

## 灌装流程（走 Mac 跳板，装完校验）
1. 容器侧打包：`cd <romdir> && tar czf gba-roms.tar.gz roms`。gba 格式压不动多少，体积基本是原样（如 185M→79M）。
2. `scp` 到 Mac `/tmp/`，Mac 上 `md5 -q` 记下源校验值。
3. 掌机侧一律放 `/home/admin/`，绝不进 `/tmp`（tmpfs 会满）。Mac 上用 `rsync -P --partial -e "ssh $OPTS" /tmp/gba-roms.tar.gz admin@<host>:/home/admin/gba-roms.tar.gz` 传，断了能续。
4. 同一条 ssh heredoc 里做校验+解压：`md5sum /home/admin/gba-roms.tar.gz` 对源值，再 `tar xzf` 到 `/home/admin/`。
5. 注意 tar 里是 `roms/roms/` 嵌套：解压后 `cp roms/roms/*.gba roms/`，再 `rm -rf roms/roms`，否则 retro-zero 读不到。
6. 确认 `ls /home/admin/roms/*.gba | wc -l` 和 `du -sh /home/admin/roms` 符合预期，删掉传上去的 tar.gz。

## LVGL 前端的中文乱码（字体写死，装系统字库没用）
- retro-zero 是 LVGL 应用，字体（Montserrat）编译进二进制，读不到系统装的 Noto CJK。`fc-list :lang=zh` 有中文字体也没用，别去装系统字库。
- 中文 ROM 文件名在这类前端里显示成方块/乱码。解法：把文件名改成 ASCII。
- ASCII 名来源：`file -b <rom>` 会读卡带内部标题，如 `Game Boy Advance ROM image: "POKEMON LEAF" (BPGE01, Rev.01)`。用正则 `"([^"]+)"` 取标题，非字母数字替换成下划线。这样既 ASCII 又有意义，比拼音好认。
- 改名前在同目录写一份中文对照表（原名 -> 新名）供回滚、对号；文件内容不动，只改文件名。
- 去重：不同游戏内部标题截断后可能相同（如两个 SUPER_MARIOB），加 `_2` 后缀区分。

## 批量打汉化补丁（现成中文 ROM，不重新翻译）
用户说"把汉化补丁打上 / 所有游戏必须纯中文"时，通常是替换成现成简中 ROM，不是从零翻译（从零翻译走 `translate-retro-game`）。走 MD5 清单驱动：
1. 找清单：`<gba>/.cn_staging/` 里 `mapping.json`（中文名→archive.org ch-gba 的 zip）、`result.json`（每款 `old_md5`=英文原版、`new_md5`=汉化后）、`dl.py`（下载器）。`new_md5` 是验收的唯一基准。
2. 找成品：对全盘 `*.gba` 算 MD5（Python hashlib 流式读，别在掌机上算），命中 `new_md5` 的就是已汉化 ROM。命中不齐再去 archive.org 的 ch-gba 下对应 zip 解裸文件；本地能找齐就绝不重下。
3. 覆盖主用目录：逐款 `md5(源)==new_md5` 才拷到目标同名文件，拷完再 `md5(目标)==new_md5` 复核。原英文版先 `cp -n` 进 `_english_original/` 留回滚。
4. "所有游戏纯中文"要连重复英文副本一起处理：根目录里换名重复的同款英文版（如 `超级马力欧世界-Advance2.gba`、`马力欧卡丁车-超级巡回赛.gba`，MD5 命中 `old_md5`）也移到 `_english_original/`。验收看顶层每个 `.gba` 的 MD5 都在 `new_md5` 集合里，非中文残留必须为 0。
5. 同步三处：主用 kit、`card-package` kit、掌机 `/home/admin/roms/` 都要更新并逐款 MD5 复核，别只改一处——掌机上玩的才是真正交付。
6. 掌机侧保留 ASCII 短名（`POKEMON_LEAF.gba` 等），按对照表映射到中文名源文件，scp **覆盖同名目标文件**（不是改文件名）。先在掌机 `mkdir -p /home/admin/roms/_english_original` 把现有英文版备份进去。
7. 真机加载验证：`/usr/bin/retro-zero /home/admin/retrozero/cores/mgba_libretro.so <rom>`，判据看日志（`game geometry: 240x160`、`starting emulation loop`、CPU 持续占用）。全屏直扫（direct scanout）时 `grim` 抓到的是桌面壁纸、直读 `/dev/fb0` 是旧桌面残影，都抓不到游戏画面——**别拿截图抓不到当成加载失败**，以模拟器日志为准。
8. 更新 `README-游戏列表.md`：把英文原版 MD5 表换成汉化版（含汉化组、版本、`new_md5`），注明英文备份位置。

## 坑
- Mac wrapper 脚本日志路径写 Mac 本地（`~/xxx.out`），别写掌机路径，否则日志静默丢失误判失败（详见 SKILL.md 远程命令节）。
- rsync 的进度输出含大量 `\r`，读日志时按最后 100% 行和最终字节数判断完成，别被中间速率波动误导。
