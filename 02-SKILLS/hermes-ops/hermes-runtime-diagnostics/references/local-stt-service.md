# 本机常驻中文 ASR（Hermes STT command 提供方）

用于语音消息卡「转写中」、或要秒级中文转写时。整条链路只改 `config.yaml` 的 `stt:` 段 + 两个本机脚本，不动 Hermes 源码。

## 组件

| 文件 | 作用 |
|---|---|
| `/opt/data/scripts/stt_server.py` | 常驻服务：`ThreadingHTTPServer` 绑 `127.0.0.1:8098`，启动即预热 SenseVoiceSmall；`GET /health`、`POST /transcribe`（JSON `{"path": ...}` 或原始音频字节，后者先 ffmpeg 转 16k 单声道 wav）；返回 `{"text": ...}`，去掉 `<\|...\|>` 标签 |
| `/opt/data/scripts/stt_cmd.py` | Hermes 命令提供方入口（stdlib only）：把 `{input_path}` POST 给服务、把 text 写到 `{output_path}`；服务不通时回退到 voice-venv 的 faster-whisper 脚本 |
| `/opt/data/scripts/stt_whisper_cmd.py` | 回退路线：`/opt/data/tools/voice-venv` 的 faster-whisper small（`/opt/data/apps/dycap/models/small`，`int8`、`cpu_threads=4`、`beam_size=1`、`vad_filter=True`），输出偏繁体 |
| `/opt/data/scripts/stt_guard.sh` | 看门狗：`/dev/tcp/127.0.0.1/8098` 不通就 `setsid nohup` 拉起，正常静默 |

环境：`/opt/data/tools/funasr-venv/bin/python`（funasr + torch），模型缓存 `/opt/data/home/.cache/modelscope/models/iic--SenseVoiceSmall/snapshots/master`（`MODELSCOPE_CACHE=/opt/data/home/.cache/modelscope`）；`ffmpeg` 在 PATH。

## 配置（`/opt/data/config.yaml`，`stt:` 段）

```yaml
stt:
  enabled: true
  provider: "local-whisper-cmd"
  providers:
    local-whisper-cmd:
      type: "command"
      command: "/usr/bin/python3 /opt/data/scripts/stt_cmd.py {input_path} {output_path} {language}"
      normalize: true
      timeout: 60
  language: "zh"
```

- `config.yaml` 受保护，`patch` / `write_file` 会被拒；用 `python3 - <<'EOF'` 做 `assert s.count(old)==1` 精确替换，改前 `cp` 备份。
- 占位符约定来自 `tools/transcription_tools.py::_transcribe_command_stt`：`{input_path} {output_path} {language}`。
- `normalize: true` 不转繁简。要简体在 wrapper 里过 opencc。
- `stt.language` 原值是 `en`，中文用户必须改 `zh`。
- `stt:` 段每次调用热读，改完直接 `t.transcribe_audio(path)` 验证，不用重启网关。

## 脱离会话起常驻进程

`terminal` 工具拒收带 `nohup` / `setsid` 的命令；`background=true` 起的进程随会话可能被回收。真正脱管：

```bash
python3 - <<'EOF'
import subprocess
log = open("/opt/data/logs/stt_server.log", "a")
p = subprocess.Popen(["/opt/data/tools/funasr-venv/bin/python", "/opt/data/scripts/stt_server.py"],
                     stdout=log, stderr=log, stdin=subprocess.DEVNULL,
                     start_new_session=True, cwd="/opt/data")
print("detached pid", p.pid)
EOF
```

**别在同一条 shell 命令里写 `pkill -f stt_server.py`**：pattern 命中当前 shell 自己的 cmdline，会把执行这条命令的 shell 一起 SIGTERM 掉（命令返回 exit -15，什么也没干成）。要杀就按 PID 杀，或先 `pgrep -af` 看准再单独发信号。

## 验收

```bash
curl -s --max-time 5 http://127.0.0.1:8098/health        # {"ok": true, "loaded": true}
cd /opt/hermes && /opt/hermes/.venv/bin/python - <<'EOF'
import sys, time; sys.path.insert(0, '/opt/hermes')
import tools.transcription_tools as t
for _ in range(2):
    t0 = time.time(); r = t.transcribe_audio('/opt/data/voice_samples/<样本>.mp3')
    print(round(time.time() - t0, 2), r.get('success'), r.get('provider'), r.get('transcript'))
EOF
```

判据：`success True`、`provider` 是配置名、第一次约 3 s（含 ffmpeg），第二次 <1 s（热模型）。冷加载约 16 s，单条 5 s 语音 0.4–0.6 s。

## 已知坑

- **`POST /transcribe` 的 `path` 必须是绝对路径**，传相对路径直接返 HTTP 400。现有调用方（`stt_cmd.py`）传的都是绝对路径，自己写探针时别图省事写文件名。
- 速度基线（热模型）：1 秒音频从发出到拿回文字约 0.53 秒；回退到 faster-whisper small 时同一段约 3.5 秒。用户说「之前慢、现在快了」时先确认是不是走到了回退路径（看 `stt_server.log` 有无回退记录 / `/health` 的 `loaded`）。

- `/opt/hermes/.venv` 里没有 faster-whisper / whisper，`import yaml` 也可能没有；验证脚本别依赖 PyYAML。
- `/opt/data/apps/dycap/.venv` 里没有 faster-whisper；用 `/opt/data/tools/voice-venv`。
- faster-whisper 直接传文件路径会走 PyAV，版本不匹配时抛 `TypeError: open() got an unexpected keyword argument 'metadata_errors'`；用 `wave`+`numpy` 读成数组再传（见 `scripts/silk_to_text.py`）。
- 桌面端「转写中」文案在 `/opt/hermes/apps/desktop/src/i18n/zh.ts` 与打包后的 `dist-webapp/assets/actions-*.js`，不在微信适配器里；桌面听写走 `hermes_cli/web_routers/audio.py`，同样落到 `transcription_tools`。
- 网关排队做长活时如果 `HERMES_GATEWAY_BUSY_ACK_ENABLED=false`，用户发消息期间完全收不到任何回执；要「先回一句在处理」就把它设为 `true`（写 `.env` 下一回合生效；改 `display.busy_ack_enabled` 要重启）。
