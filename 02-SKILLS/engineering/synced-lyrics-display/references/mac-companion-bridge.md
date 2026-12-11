# 伴生机桥接：pyatv 读状态 + HTTP 服务喂小屏

本用户选定路线：HomePod 自播，家庭局域网内一台常开 Mac 用 pyatv 读元数据并查歌词/封面，开 HTTP 服务；小屏只拉 HTTP。全程不投放、不识曲。

## 锁设备：pyatv scan 必须带 identifier
局域网里常有多台 AirPlay 设备（HomePod + Apple TV + 其它）。服务扫描时不带 identifier，会连到协议先匹配的错设备（典型：连成 Apple TV），表现为「服务连上了但接口一直空闲」，而同一时刻 `atvscript` 对目标 HomePod 明明读得到歌。修法：配置里写死目标 identifier，`pyatv.scan(loop, identifier=HOME_ID, timeout=10)` 锁定。多台同类设备先让用户按名称选，identifier 记进配置。排查顺序：先 `atvscript --id <ID> playing` 证明目标能读到，再看服务连的是谁——两者对不上就是设备锁错，不是歌词/进度代码坏了。

## HTTP 接口最小集
绑 `0.0.0.0`（小屏从局域网访问，本机 curl 通不等于小屏能通；确认防火墙放行）。
- `/now`：返回 title/artist/album/total_time/position/play_state/lyrics/cover_ver/source/updated，外加一个服务器时间戳字段供小屏本地推算进度。
- `/cover`：JPEG 原图。
- `/cover.bin?w=200&h=200`：4 字节大端 `>HH` 宽高头 + RGB565 像素流（字节数 = 4 + w*h*2）。给没有 JPEG 解码器的 LVGL 用。
- `/ping`：返回 pong，供小屏探活。

**进度本地推算**：小屏每 250ms 拉一次 `/now`，但按响应里的时间戳 + 已过时间自己往前推 position，别只用请求返回那一帧的值（网络抖动会让进度条一顿一顿）。收到新的服务器 position 时校正一次。切歌（title 变或 play_state 归零）时重置并重查歌词。

## 歌词：网易云带时间轴 LRC
中文歌网易云覆盖优于 LRCLIB，后者仅作备选。按 `歌名 歌手` 搜 `https://music.163.com/api/search/get`，取第一条 song 的 id 与 lrc。LRC 用正则解析 `[mm:ss.xx]文本` 成 `{"t": round(t,2), "text": txt}`，按 t 排序。纯音乐（lrc 空）只显示歌名歌手；Live/Remix/现场版做模糊匹配再查。行高亮按 position 落区间选当前行，留 1–2 秒可调偏移（设备先报歌名、约 2 秒后才出声，见直连探针参考）。歌词与封面按 `歌名|歌手` 做内存缓存，歌没换不重查。

## 封面：搜索结果无 picUrl 时用 song/detail 补
网易云搜索返回的 album 对象常只有 `picId`、没有 `picUrl`，直接取 picUrl 会拿到空值、封面一直不下来。修法：搜索拿到 song id（`sid`）后再调 `https://music.163.com/api/song/detail?ids=[%s]`，从 `dd["songs"][0]["album"]["picUrl"]` 取真实封面 URL 下载。请求带 `User-Agent: Mozilla/5.0` + `Referer: https://music.163.com/`，否则被挡。

## 封面给 LVGL：伴生机预转 RGB565，别让板端解 JPEG
官方 CoreP4X 工程未开 `LV_USE_JPEG`，板端喂 JPEG 解不出来。把转换放伴生机：用 Pillow `Image.open(...).convert("RGB").resize((w,h))`，逐像素转 RGB565 `((r&0xF8)<<8)|((g&0xFC)<<3)|(b>>3)`，前面拼 `struct.pack(">HH", w, h)`。小屏拿到就是宽度、高度、像素流，直接建 lv_image descriptor。换封面用 `cover_ver` 触发，版本号不变不重新拉（200×200 RGB565 约 80KB，频繁拉浪费）。

## pyatv 常驻服务环境
复用直连探针那套临时 venv（pyatv==0.14.0 + cryptography==37.0.2 + chacha20poly1305-reuseable==0.0.3），另装 Pillow。国内源安装（清华源）别挂代理。

**要「开机自启 + 崩溃自愈」用 launchd 托管，别用 nohup/disown**（后者只活在当前登录会话，重启就没，满足不了开机自启）：写 `~/Library/LaunchAgents/com.xuanbo.lyrics-companion.plist`，`RunAtLoad=true` + `KeepAlive=true`；`ProgramArguments` 直接写 venv python 和服务脚本的绝对路径，**托管目标进程本身，不包一层 start.sh**（多一层脚本，KeepAlive 到底看脚本还是子进程就说不清）；`WorkingDirectory` 设服务目录，`StandardOutPath`/`StandardErrorPath` 指向同一个 server.log，`EnvironmentVariables` 里给 PATH。改完 `launchctl bootstrap gui/$(id -u) <plist>`（或 `launchctl load`）加载。

**验证自愈不能只看 plist 在不在**：`launchctl list | grep -i lyrics` 有标签、`lsof -nP -iTCP:8765 -sTCP:LISTEN -t` 有 PID、`/ping` 回 pong；再 kill 那个 PID，10 秒内重查 PID 变了且 `/ping` 恢复 pong 才算自愈通过。**真重启才会验到 RunAtLoad，别把「自愈通过」说成「重启验证过」**——这是两份不同的证据。

临时起一下（不要求自启）才用 `nohup <venv>/python <服务脚本> > log 2>&1 & disown`（macOS 只写 `&` 会被 zsh 以 tty output 挂起）。重启服务用 `lsof -nP -iTCP:8765 -sTCP:LISTEN -t` 取精确 PID 再 kill，别用 `pkill -f`（会误杀承载进程、被安全策略拦）。

## 验证顺序（别跳步）
1. 伴生机本机：`/ping`=pong、`/now` 有歌名且 position 递增、`/cover.bin` 字节数=4+w*h*2、头部宽高正确。
2. 局域网另一台机器 curl 伴生机 IP 的同样接口，确认绑定与防火墙。
3. 拉回封面存图肉眼确认是这首歌的封面（防 picId/picUrl 取错图）。
4. 最后才上小屏。任何一步不通就停在该步，别带着未验证的服务去调固件。
