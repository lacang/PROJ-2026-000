# C152 Bridge 全双工 continuous 协议与隔离 staging 验证

## When to use

要在 c152-bridge 上做语音协议改造（全双工、插话、连续听写、静音控制），且生产正被看门狗盯着、不能改不能停机时。也用于接 Codex 设备端时对齐 continuous 的消息与字段。

## 生产源码的位置与取法

- 生产在宿主机 `<服务器IP>:/opt/c152-bridge`，容器里看不到（`/opt/c152-bridge` 不存在）。用 `ssh -i <SSH私钥路径> -o StrictHostKeyChecking=no root@<服务器IP>` 只读访问，scp 拷源码出来。
- 结构：`c152_bridge/{app.py,providers.py,doubao_voice.py}`。app.py 是 BridgeSession（文本控制 + 二进制音频帧），doubao_voice.py 封装豆包 Seeduplex WebSocket，providers.py 是外部 brain（feiyu/hermes/companion）。
- 生产没有单元测试。测试全部自己在 staging 里用标准库 `unittest` 建（环境无 pytest）：`python3 -m unittest discover -s tests -v`。

## 安全 staging 流程（顺序固定）

1. 建独立 staging 目录（放 `/opt/data/workspace/.../<服务>-staging/`），scp 拷入当前生产源码。
2. 立刻留一份 `<主文件>.PROD-BASELINE` 原始副本，作为收尾比对基线。
3. 看清门狗盯哪个端口：本机 `/opt/data/scripts/c152_bridge_guard.sh` 每分钟探 8765，不通就 `systemctl restart c152-bridge.service`。**staging 绝不绑被盯的端口**——mock 测试干脆不起监听；必须起验证服务时用别的端口（如 18765）且只绑 127.0.0.1，用完即关。
4. 改造只在 staging 目录落盘。把 voice/ws/brain 做成可注入依赖，外部副作用全部可 mock；不连真实豆包、不读凭据、不调付费模型、音频与转写不写盘。
5. 收尾自己验三件事：重跑全部测试看真实通过数；`ssh` 重算远端生产文件 sha256 与 baseline 副本逐字节比对（比哈希，不比大小/时间）；`ss -ltnp | grep -E ':8765|:18765'` 确认端口没被占。子代理说「没动生产」不算，哈希一致才算。

## continuous 协议契约（与 Codex 设备端对齐）

- 沿用 protocol=1 线格式，用 `listen.mode.set(mode="continuous")` 协商子模式；protocol=2 作前向兼容别名原样回显。PTT 老路径保持不动做回归保护。
- 21 字节音频头不变：kind=1 + id(16B) + seq(u32 BE) + N×1280B PCM16/16k（1280B=40ms，拆成 640B/20ms 送 Seeduplex）。continuous 下 id 段填 **stream_id**，PTT 仍填 turn_id。
- 一条连续 mic 流 = 一个 stream_id，贯穿多轮；每一句 utterance = 一个 request_id + 一个 turn_id（Bridge 生成 uuid4）。一句一脑，句中 `mode.set` 只影响下一句，不串当前轮。
- VAD 在 Seeduplex 侧：`conversation.item.input_audio_transcription.completed` 结束一句并触发一次外部 brain。
- 静音：`input_audio_mute.commit` / `input_audio_unmute.commit`（doubao_voice.py 里封成 mute()/unmute()）。
- 插话：`response.cancel` + 取消对应 brain task + 清该 request 的播放队列；ASR 会话保持同一条，不 close。TTS 用 `speech_text_buffer.commit` 在同一会话上做，绝不输完一句就 close 再新开。
- 迟到帧、seq 落后帧、错 stream 的帧一律丢弃，不串入下一轮。
- continuous 下设备不发 turn.start/turn.end（发了回 `turn_start_not_allowed_in_continuous`）；收到 turn.cancelled 立即丢弃该 turn 未播完的帧。

主要消息方向：
- D→B：session.start、listen.mode.set(mode,stream_id)、mode.set、mic.mute / mic.unmute(session_id,event_id)、turn.interrupt(turn_id,reason)、binary audio
- B→D：session.ready(+listen_modes)、listen.mode.updated / mic.muted / mic.unmuted、asr.partial / asr.final(turn_id,text,request_id,stream_id,mode)、assistant.text.delta、tts.start / tts.end、binary TTS(kind=2+turn_id+seq)、turn.completed / cancelled / error

## 坑

- 生产 continuous 分支原本显式返回 `continuous_mode_not_implemented`，注释说设备端 VAD 路径不存在——设备端（Codex）补上 VAD 后这个接缝才该解锁，别在服务器侧单独改线格式。
- 原实现每轮新建会话、ASR final 后 close 再重开做 TTS；continuous 的核心就是改掉这个「TTS 关闭持续 ASR 会话」，测试要用「session.create 恰好一次」来断言。
- 用户不懂技术，回报只给 staging 路径 / 协议字段 / 测试结果数字 / 与设备端接缝，长细节进报告文件；并明确声明生产未改、端口没占、凭据没碰、付费模型没调。
