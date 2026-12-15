# 往掌机灌游戏 ROM

## 读 ROM 的目录约定
- retro-zero 是 libretro 前端，从 `$HOME/roms`（掌机即 `/home/admin/roms`）读游戏。放到这个目录，打开应用即在列表里出现，无需改配置。
- 现成游戏包在 `/opt/data/zero-01/kit/optional/roms/gba/`：中文版 `.gba` 在根目录，英文原版单独放 `_english_original/` 子目录。要中文版就只拷根目录那批。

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

## 坑
- Mac wrapper 脚本日志路径写 Mac 本地（`~/xxx.out`），别写掌机路径，否则日志静默丢失误判失败（详见 SKILL.md 远程命令节）。
- rsync 的进度输出含大量 `\r`，读日志时按最后 100% 行和最终字节数判断完成，别被中间速率波动误导。
