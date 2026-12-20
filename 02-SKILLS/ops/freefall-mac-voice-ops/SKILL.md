---
name: freefall-mac-voice-ops
description: Use when 调 Mac 上 Freefall 语音自动化软件（说话键、中文、STT 桥）。
---

# Freefall（Mac 语音自动化软件）运维

主机：`ssh mac`（用户 xuanbo，2015 MBP，macOS 15.8.4）。

## 关键路径
- 应用：`~/Applications/Freefall.app`；源码：`~/Projects/freefall`（venv `.venv`，Python 3.11.18）。
- 配置：`~/.config/freefall/config.toml`；brain 进程：`freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider deepseek:deepseek-v4-1-flash-261214 --stt-language zh`。
- 默认域：`ai.freefall.app`；companion 设置存在 defaults 的 `companion` 键（JSON bytes：`{"talk":{keyCode,modifiers},"open":{...},"memoryEnabled":true}`）。
- 日志：`~/Library/Logs/Freefall/{brain.log,brain-daemon.log}`；就绪状态：`~/Library/Application Support/Freefall/readiness.json`。

## 设置方法
- 改配置先 `defaults export ai.freefall.app -` → plistlib 改 `companion` → `defaults import`，然后 quit + `open ~/Applications/Freefall.app`（改完必须重启 App 才重读）。
- 快捷键规则：无强修饰键的快捷键只有功能键（F1–F20）允许；所以「一个键」= F5（keyCode 96, modifiers []），并 `defaults write NSGlobalDomain com.apple.keyboard.fnState -bool true` 让 F 键单独生效（副作用：亮度/音量需 fn+）。
- 命令框（可直接打字，不用说话）：⇧⌘空格（keyCode 49, shift+cmd）。
- 中文语音：`voiceLanguage=zh`、`voiceEngine=system`、`voiceName=Tingting`、`voiceRate=0.5`、`voiceOn=true`、`confirmRisky=true`、`countdown=3`、`captureMode=screen`。

## STT：默认 deepseek:asr 会 401
- brain 的 DEEPSEEK_API_KEY 是方舟 key，打 api.deepseek.com 的 `/v1/tools/asr` 必 401；方舟没有 `/audio/transcriptions`（404）。
- 解法：本地桥 `~/.local/bin/ark_stt_shim.py`（端口 8790，LaunchAgent `com.dashao.ark-stt-shim`，key 在 `~/.config/freefall/ark_key` 600），把 OpenAI 格式 `/v1/audio/transcriptions` 转发到方舟 chat/completions 的 `input_audio`（模型 `doubao-seed-2-2-turbo-261215`）。
- config.toml：`stt = "openai-compatible:doubao-audio"` + `[base_urls] "openai-compatible" = "http://127.0.0.1:8790/v1"`（键名要加引号）。
- 不要走本地 onnx-asr（local-stt 要 Python 3.12/3.13，本机 venv 是 3.11）。

## 验证（别凭日志猜）
1. 造样本：`say -v Tingting -o /tmp/t.aiff "打开浏览器" && afconvert -f WAVE -d LEI16@16000 -c 1 /tmp/t.aiff /tmp/t.wav`。
2. 用项目自己的代码跑：`cd ~/Projects/freefall && .venv/bin/python` 里 `cfg=load_config()`，`make_stt(cfg.stt, cfg).transcribe(pcm, 16000)` 应回「打开浏览器」。
3. 桥日志 `~/Library/Logs/Freefall/ark-stt-shim.log` 有 `POST /v1/audio/transcriptions 200` 才说明 App 真的走过桥。

## 豆包输入法
- 已装在 `/Library/Input Methods/DoubaoIme.app`（bundle `com.bytedance.inputmethod.doubaoime`），没有 CLI；已写进 `AppleEnabledInputSources`（需 `killall cfprefsd`）。

## 坑（都踩过）
- 从 Mac 读密钥时 `ssh mac 'cat file'` 的 stdout 会夹带 `Warning: Permanently added ...` 行；只取 `^ark-` 开头那行并核长度（46/47），否则拼出多行 key 写进配置直接坏掉。
- 窗口里显示 `Not connected` 只是 Live 模式没开，不代表语音链路断了；判据仍是 `~/.freefall/memory.json` 里有字 + 桥日志 200。
- 用户说「没听到/不好用」时先看证据再动配置：`~/.freefall/memory.json` 的 `tasks[].text` 就是 App 实际转写出来的文字（有字＝STT 通了）；配合 `screencapture` 截图看窗口里 Recent 那行和模型回话。
- 转写正常但模型回「我不太确定你指的是哪个窗口或哪段话」＝ 说的是动作集里没有的动作（如「鼠标转三圈」），不是 STT 坏了；让用户换成它能做的（打开访达/打开 Safari/在备忘录打一行字）。
- 测试 STT 配置必须用 `load_config()` 读 `~/.config/freefall/config.toml`；裸 `Config()` 只是默认值，看不出改没改到。
- 改完 config.toml 要重启 App（osascript quit + open），重启后 `brain.log` 里不再出现 `note: ... using deepseek:asr` 才算 stt 生效。
- **给爸爸本人用的说话键只能是一键（F5），别配 ⌃⇧Space 这类组合键**：2026-12-20 配成三键，他问「是 Shift 加空格吗」后直接骂「改成一个键呀，我不会用」。交付说明只写「按 F5 说话」，不解释组合键。
- **交付前三个依赖各跑一次真实请求**：文本模型、STT（验证节那套 `make_stt` 样本）、权限（屏幕录制/辅助功能/麦克风/语音识别）；任一项 401/超时当场换方案，不通不交。2026-12-20 就是没先测 STT 默认 deepseek:asr 会 401，让他在 25 分钟里骂了五轮。
- 锁屏时 App 读不到钥匙串，所以 brain 要常驻成 LaunchAgent（key 存 600 的独立文件，plist 里不写明文）；交付前 `pgrep -f 'freefall.cli'` 确认在跑。
