# 出语音卡顿 / 哒哒声：分片、采样率、播放缓冲只读排查

适用于主人说「出语音时有哒哒哒的卡顿感 / 一顿一顿 / 有杂音」。先确认走的是哪条路，再看参数，别先改 Hermes 的 TTS 配置。

## 先划清链路
主线天枢语音是：Hermes 出文本 → 宿主机 `/opt/tianshu/speech.py` 切句 → 豆包 24kHz s16le 单声道 → 设备播放 → PipeWire。**Hermes 的 `tts.provider`（piper-cn / edge-cli）不在这条链路上**，改 `config.yaml` 或 `apps/tts-piper-cn/synth.sh` 对掌机出声没有作用。
查证对象只有两个：设备上实装的文件（`/usr/lib/tianshu-next/console43.py`、`/usr/bin/tianshu-next`）和线上 `/opt/tianshu/speech.py`、`gateway.py`。`/opt/data/tianshu-116` 常是旧版，只看它会把早修好的问题当现状。

## 关键参数与位置（按符号名找，行号会漂）
实时通话（设备 `/usr/lib/tianshu-next/console43.py`）：
- `AUDIO_RATE = 24000`、`DEFAULT_FRAME_MS = 20`（每帧 960 字节）、`DEFAULT_PREBUFFER_MS = 80`、最长等 150ms、`DEFAULT_FADE_MS = 5`、`DEFAULT_PLAYBACK_GUARD_MS = 20`。
- `DEFAULT_APLAY_BUFFER_US = 100000`、`DEFAULT_APLAY_PERIOD_US = 20000`，起 `aplay -q -t raw -f S16_LE -r 24000 -c 1 -B 100000 -F 20000`，`stderr=sp.DEVNULL`。
- 播放循环按实时节拍写：每帧写完 `next_write += dur` 再 sleep 到下一拍。所以 aplay 缓冲常驻量 ≈ 起播预缓冲（80ms），**只把 `-B` 调大没有用**；要加余量得调预缓冲或去掉节拍写入。
- `self.underruns = 0` 只声明、全文件没有自增；aplay stderr 又被丢掉 → 设备侧没有任何欠载遥测。

自动朗读（设备 `/usr/bin/tianshu-next` 的 `speak()`）：
- `tts_parts` 首块 30 字、后续 120 字；`TTS_MAX_TEXTS = 30`、`TTS_MAX_CHARS = 8000`；每批重新起一个 `tts_stream` 子进程。
- `aplay` 同样是 24000 / S16_LE / 单声道，但**不带 `-B/-F`**，每个音频 delta 直接写管道、不按节拍；缓冲比通话路宽，只有跨批才会有空档。

服务端（宿主机 `/opt/tianshu/speech.py`、`gateway.py`）：
- `TTS_FIRST_CHUNK_CHARS = 6`、`TTS_MAX_CHUNK_CHARS = 120`；首块遇逗号可在 2 字处就切，会发出一个极短的首个 TTS 请求。
- `split_sentences` 句级切分；豆包 delta 原样 base64 下发，服务端不再分片、不做重采样；时长按 `bytes / 48000` 算（24k 单声道，正确）。
- `gateway.py` 的 `TTS_MAX_TEXTS = 30`、`TTS_MAX_CHARS = 8000`。

采样与重采样结论：
- 豆包出 24kHz 单声道，设备 aplay 也按 24kHz 单声道播，应用层没有二次重采样。
- 设备默认 sink 是 PipeWire，`s32le 2ch 48000Hz`，只有 PipeWire 把 24k 升 48k 这一层，一次，不算重复处理。
- Hermes 侧 `synth.sh` 是 piper 22050 → `ffmpeg -ar 24000` 单次重采样，与本链路无关。

## 日志能回答什么、不能回答什么
- `gateway.log` / `agent.log` 只有 `response ready … time=Xs` 和 `stream_diag`，没有 TTS 分片、buffer、underrun、resample 记录；`voice_timing.jsonl` 只有三段耗时。
- 所以卡顿结论只能写「代码读出的结构性风险」并标明「日志无欠载实据」，不许把代码推断写成日志证据。
- `errors.log` 里若有 Hermes 侧 edge-tts 的报错，属于旧通道，别当天枢根因。

## 最小改动模板（只建议，等主人拍板）
1. `console43.py` 的 `DEFAULT_PREBUFFER_MS` 80 → 250（最长等 150 → 400）；可先用环境变量 `TIANSHU_PLAY_PREBUFFER_MS=250` 验证，代价是起播多约 0.17s。这是这一路唯一能加抖动余量的常量。
2. `speech.py` 的 `TTS_FIRST_CHUNK_CHARS` 6 → 12，并把首块逗号切分门槛从 2 提到 4，避免 2 字首块和过密的句间淡入淡出。
3. 备选（改动较大，先留着）：去掉播放循环的实时节拍 sleep，改成只在缓冲不足时等，让 `-B` 真正被填满。

## 汇报口径
只读结论按「结论在前 → 具体文件与常量值 → 采样/重采样有没有重复 → 日志有没有证据 → 一两个最小改动及代价」讲；没实测的改动写「未实测」，不声称已修好。
