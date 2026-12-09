# HomePod 局域网直连播放状态实测（pyatv）

用途：判断封闭音源（HomePod/AirPlay 设备）能否通过局域网直连读出播放状态，从而决定歌词屏走直连还是麦克风识曲。这是路线决策门，不是常驻服务——只在临时 venv 里跑，测完即停，不刷固件、不装常驻服务、不改家庭访问权限。

## 在哪台机器跑
必须跑在音源所在的家庭局域网机器上（mDNS/Bonjour 不跨网段、不走隧道）。容器和云服务器扫不到 HomePod。先自动识别 OS（`uname -s`：Darwin 走系统 python3，Linux 走 python3），再决定后续命令。远程机无 `timeout` 命令时（macOS 默认没有），用后台进程 + 写文件 + sleep + kill 控制探测时长。

## 临时 venv 装 pyatv（老 Intel Mac / Python 3.9 的坑）
在 Python 3.9 + LibreSSL 的老 Mac 上，`pip install pyatv` 会因 cryptography 走源码编译失败（报 openssl-sys / maturin pep517 build-wheel failed）。机制：pyatv 新版的传递依赖 `chacha20poly1305-reuseable` 新版要求 `cryptography>=47`，而该版本在这套工具链上无预编译 wheel，只能源码编译。

解法：用约束文件钉住有 wheel 的老版本组合，一次性安装：
```
cryptography==37.0.2
chacha20poly1305-reuseable==0.0.3   # 只要求 cryptography>=36.0.2
pyatv==0.14.0                        # 只要求 cryptography>=36.0.2
```
```bash
python3 -m venv ~/.atvtest_venv
VENV=~/.atvtest_venv
printf 'cryptography==37.0.2\nchacha20poly1305-reuseable==0.0.3\n' > /tmp/atv_constraints.txt
"$VENV/bin/pip" install -i https://pypi.tuna.tsinghua.edu.cn/simple -c /tmp/atv_constraints.txt pyatv==0.14.0
"$VENV/bin/python" -c "from importlib.metadata import version; print(version('pyatv'))"
```

装包走网络的两条规则：
- 国内镜像（清华源）**不要挂代理**，代理会把国内流量也拖慢到超时；用 `env -u HTTP_PROXY -u HTTPS_PROXY -u ALL_PROXY -u http_proxy -u https_proxy -u all_proxy` 清掉代理再 pip。
- 官方源超时则挂代理。先判断走哪条路，别在一条慢路上反复重试。
- 别用 `pyatv.__version__`（0.14 无此属性），用 `importlib.metadata.version('pyatv')`。
- urllib3 的 `NotOpenSSLWarning`（LibreSSL 2.8.3）是无害告警，grep 掉即可，不影响连接。

## 前置检查：mDNS 能否看到设备（不依赖 pyatv）
```bash
# macOS 无 timeout：后台跑 dns-sd 写文件，sleep 后 kill
/usr/bin/dns-sd -B _airplay._tcp local. > /tmp/airplay_scan.txt 2>&1 &
PID=$!; sleep 10; kill $PID 2>/dev/null; wait $PID 2>/dev/null; cat /tmp/airplay_scan.txt
```
看到设备实例名即 mDNS 正常。注意区分真音源和 Mac 自己/Apple TV 等其它 AirPlay 设备——按型号判断，HomePod mini 2 是 `AudioAccessory11,1`。

## 扫描设备
```bash
"$VENV/bin/atvscript" scan --output json
```
返回每台设备的 name / address / identifier / device_info.model_str / version / services。多台同类设备时按用户给出的名称让用户选，不自行挑。HomePod 常见协议端口：airplay 7000、companion 49153、raop 7000。

## 关键发现：metadata 无需配对即可读
pyatv 0.14 对 HomePod 走自动协议，`atvscript --id <ID> playing --output json` 在**未配对**状态下就能读到 title / artist / album / genre / total_time / device_state / app（AirMusic, com.apple.Music）。所以直连路线在“读曲目元信息”上可行。

但 `position` 常返回 `null`——进度能否稳定读到是这条路线的命门，必须按下面的交互测试专门验证，不能凭一次读数下结论。`--protocol` 参数只接受 dmap/mrp，别写 airplay/airplaying；不指定 protocol 让自动协商即可连上 HomePod。

## 持久采样脚本（scripts/atv_probe.py）
用 pyatv 持久连接每秒读一次 `metadata.playing()`，给每个样本加本地时间戳。标记 FIRST_READ / STATE_CHANGE / tick，并把切歌相关事件单独打点：TITLE_CHANGE（首次新歌名）、INFO_EMPTY（曲目信息短暂为空）、POSITION_RESET（旧歌名配零进度）。用户点名要保留的这三类事件必须单独 tag，否则会被每秒 tick 淹没、事后翻不出来。用法与实现见 `scripts/atv_probe.py`。要点：
- pyatv 0.14 API 差异：状态字段是 `playing.device_state`（不是 `play_state`）；`pyatv.scan(loop, ...)` 第一个参数是 loop；`pyatv.connect(conf, loop=loop)`。
- 脚本先 scp 到目标机再跑；用后台进程启动、单独确认采样文件在增长后再让用户操作，避免用户白操作一轮。
- stderr 里的 urllib3 告警可丢弃，但脚本报错必须能看见——先前台短跑 3 秒验证输出格式正确，再起长采样。
- 需要经 ssh heredoc 内联生成分析脚本时，别用带反斜杠转义的 Python 3.9 f-string（表达式里不能有反斜杠，会直接 SyntaxError）；改成 write_file 写本地文件再 scp 过去。

## 切歌事件打点：设备先报歌名、后出声
实测切歌时，TITLE_CHANGE 先到（新歌名 + 旧 total、state 仍 Paused、pos=0），约 2 秒后才 STATE_CHANGE 转 Playing、进度从 0 走。机制：HomePod 先更新元数据、音频随后才起播。**歌词同步以 position 为准，不要用“歌名出现的瞬间”当起播点**——那个时刻设备还没出声，按它对齐会整体提前约 2 秒。报告里要把这个时间差明确写出来。

按歌名点播能拿到干净的切换事件；用“下一首”可能受播放队列或单曲循环影响，切歌后歌名不变、无法确认真换了曲目。验证切歌一律让用户说“Siri，播放某歌手的某首歌”按歌名点播。

## 交互测试流程（必须一步一步来）
1. 采样器就绪并确认在写文件后，才提示用户对 HomePod 说“嘿 Siri，播放某位歌手的某首歌”，由 HomePod 自己起播，电脑/手机都不投送。
2. 等用户明确回复“开始了”，从此刻起等约 30 秒再取首个读数；这一步必须在采样运行期间完成。
3. 用 `atvscript push_updates` 监听状态变化（保持 stdin 打开），同时采样脚本每半秒到一秒轮询。
4. 暂停/继续播放/下一首**逐步提示**，每步等用户确认听到变化再进下一步。暂停保持 10 秒，恢复后至少播放 5 秒。记录暂停时秒数是否停住、恢复是否从原处继续、切歌后何时收到新歌名、新歌进度是否归零。
5. 测完停掉监听和采样进程。
6. 用户确认“听到了新歌”的时刻要打一个本地时间戳样本（写单独的时间戳文件），从首次读到新歌名起再记 15 秒，输出切换前后有变化的行；用户听到与设备返回歌名不一致时直接写明，不要替设备圆场。

## 停采样进程（别用 pkill -f）
`pkill -f atv_probe` 会被安全策略拦截（怕误杀承载网关的解释器）。停法：后台会话用 process_manage 的 kill 停；远程机 SSH 断开后 Python 子进程仍活着，用 `pgrep -f "[a]tv_probe.py"`（方括号写法避免匹配到 pgrep 自身）拿精确 PID 再 `kill -9`，父 zsh 外壳和 Python 子进程两个都要杀，普通 kill 信号可能被忽略。最后确认残留数为 0。

## 判定陷阱：不能单凭秒数递增判定进度可靠
pyatv 可能按设备给出的时间锚点在本地推算进度（position），所以秒数增长不等于设备真的上报了精确播放位置。**必须保留首次接入读到的秒数和每次状态变化前后的读数做对照**；若 position 一直为 null 或状态变化时才跳变，判定为“有曲目但没有可靠进度”，歌词无法逐行对齐。延迟只能估算时，明确标注“估算”。

## 失败分类（报告时归入对应一类）
- 找不到设备：mDNS 扫不到 / 不在同网段。
- 连接或授权失败：scan 到但 connect 报错；此时元数据能力记为“未验证”。
- 连接成功但没有曲目信息：playing 返回空或报错。
- 有曲目但没有可靠进度：元数据齐全但 position 缺失/不随时间正确变化。

## 报告格式
最后给一张可复制的小表，每行是：中途接入 / 暂停 / 恢复 / 切歌，列 = 曲目 | 状态 | 实际读到的秒数 | 结论。另附 pyatv 版本、能读到的设备系统版本，以及一句结论：电脑端直连读到了哪些数据、还缺哪些证据。**报告中隐去 IP、设备标识（identifier/MAC）和任何配对凭据**，只留设备名与型号。
