# Freefall（ai.freefall.app）配置速查

- 源码 `~/Projects/freefall`（`app/` Swift 前端 + `src/freefall` Python 后端），装好的 App 在 `~/Applications/Freefall.app`，菜单栏图标，不占 Dock。
- 用户配置 `~/.config/freefall/config.toml`：

  ```toml
  provider = "deepseek:deepseek-v4-1-flash-261214"

  [base_urls]
  deepseek = "https://ark.cn-beijing.volces.com/api/v3"
  ```

- keychain 约定：service `ai.freefall.app`，account `DEEPSEEK_API_KEY`。
- 两种 brain 模式，**互斥，只能选一**：
  - **App 自管（常态，用户在场测试用）**：`autoStartBrain=true`（默认），App 自己起 brain 并带 ownerToken。此时必须把 LaunchAgent 拆掉：`launchctl bootout gui/$(id -u)/ai.freefall.brain` + plist 改名 `.disabled`，否则它占住 8765，App 当外来监听拒连。
  - **LaunchAgent 常驻（锁屏/无人值守用）**：`.venv/bin/python -m freefall.cli serve --host 127.0.0.1 --port 8765 --stt-language zh`，`EnvironmentVariables` 放 `DEEPSEEK_API_KEY`，plist chmod 600；App 侧 `defaults write ai.freefall.app autoStartBrain -bool false` 让它连外部 brain。
- 其他 defaults：`provider=DeepSeek`、`model=deepseek-v4-1-flash-261214`、`onboarded=true`、`providerPickedForMe=false`、`voiceLanguage=zh`、`speechModel=""`。
- **中文语音全套（用户说「我只负责说话，言出法随」时照这个写全，用户不用进设置）**：`voiceLanguage=zh`、`voiceOn=true`、`voiceEngine=system`、`voiceName=Tingting`（`say -v '?' | grep zh_CN` 里挑）、`voiceRate=0.5`、`voiceLocal=false`、`confirmRisky=true`、`countdown=3`、`captureMode=screen`、`showBuddy=true`、`followCursor=true`、`drawingOn=true`、`drawingsVisible=true`、`updateDailyCheck=false`、`speed=0.5`、`cursorSpeed=normal`、`pointerTolerance=standard`。
- **界面本身只有英文**（App 包里无 `.lproj`/Localizable）：用户说「设置都是英文帮我设好」= 把上面这些 defaults 替他写全，并告诉他界面英文但设置项已改好、不用进设置；别去翻翻译方案。
- 改设置前先 `osascript -e 'tell application "Freefall" to quit'`（或 pkill），写完 `open ~/Applications/Freefall.app` 再 `pgrep -fl Freefall` 验进程。

## 说话快捷键（companion）

- 存在 defaults 键 `companion`，是一个 JSON Data：`{"talk":{"keyCode":49,"modifiers":["control","shift"]},"open":{"keyCode":49,"modifiers":["shift","cmd"]},"memoryEnabled":true}`。默认 `talk` = ⌃Space，撞系统输入法切输入法时 App 会挪到 ⌃⇧Space。
- 改法（保留其它键，最稳）：`defaults export ai.freefall.app -` → `plistlib.loads` → `json.loads(p["companion"].decode())` 改字段 → `json.dumps(obj, separators=(",",":")).encode()` 回写 → `plistlib.dump` 到临时 plist → `defaults import ai.freefall.app /tmp/ff.plist`。改完重启 App，再 `defaults export` 读回 `companion` 核对。
- **「改成一个键」= 只能选功能键（F1–F20）**：`ShortcutRules` 要求快捷键带强修饰键（除 shift 外至少一个），除非 keyCode 是功能键；无修饰的普通键（空格、字母）在加载时会被判不合法并静默重置回默认。功能键码：F1..F12 = 122,120,99,118,96,97,98,100,101,109,103,111，F13=105。实测选 F5（keyCode 96, modifiers []）。
- 让 F 键不按 fn 直接发 F 码：`defaults write NSGlobalDomain com.apple.keyboard.fnState -bool true`（副作用：亮度/音量键变成要按住 fn 才生效，要跟用户讲）。
- 按键会真的注册到系统级 hotkey（Carbon `RegisterEventHotKey`，`app/Sources/FreefallApp/main.swift` 里 setup）；没注册上时设置页会标「taken」。

## 诊断「它没听到我说话」

按顺序分清两段：热键/收音 还是 识别（STT）。

1. **看 App 是否收音**：`log show --last 5m --style compact --predicate 'process == "Freefall"' | tail -40`。按住说话键那一刻会出现 `ReplayKit`/`SCStream`（开始抓屏收音）和 `com.apple.Accessibility:AXTTSResourceManager`（它在用 TTS 说话——多半是在播提示/错误）；只出现 TTS 没出现 SCStream 说明 `startListening()` 被前置检查拦住（`checkReadiness(for: .spoken)` 或 `disclosureAccepted`）。`readiness.json` 在 `~/Library/Application Support/Freefall/`：看 `problems`、`microphone`、`screen_recording`、`model_key`。
2. **看 brain**：`pgrep -fl Freefall`、`lsof -nP -iTCP:8765`（App↔brain 的 ESTABLISHED 连接）、`tail ~/Library/Logs/Freefall/brain.log`（只有启动几行，无逐句日志）、`brain-daemon.log`。App 自管模式下 App 一启动就连 brain，所以 brain 在跑不代表说过话。
3. **STT 链路**：默认 `stt = deepseek:asr` → `POST {base_url}/v1/tools/asr`，Bearer key，multipart `file=audio.wav`，无 model 字段、自动检测语言、单次 ≤120s（`src/freefall/audio/stt.py` 的 `DeepSeekTranscription`）。base_url 是 `https://ark.cn-beijing.volces.com/api/v3`，所以实际 URL 带 `/api/v3/v1/tools/asr`。可脱离 App 直接测：`say -v Tingting -o /tmp/t.aiff "打开访达"` → `afconvert -f WAVE -d LEI16@16000 -c 1 /tmp/t.aiff /tmp/t.wav` → 用 App 自己的代码走一遍：`.venv/bin/python -c` 里 `load_config()` → `make_stt(cfg.stt, cfg)` → `asyncio.run(rec.transcribe(pcm, rate))`，异常就是真相。
   - **已知死路**：key 是方舟（Ark）的 `DEEPSEEK_API_KEY` 时，`deepseek:asr` 打 Ark 域名回 401（`Your api key: ****xxxx is invalid`）或 404；Ark 没有 OpenAI 式 `/audio/transcriptions`（POST 回 404）。别在这条上重试。
   - **可用方案（实测通）**：方舟的 VLM 模型（如 `doubao-seed-2-2-turbo-261215`）在 `chat/completions` 里能吃 `input_audio`（base64 wav，`format: wav`），让它「只输出转写文字」。在 Mac 上起一个 OpenAI 兼容的本地 shim（`scripts/ark_stt_shim.py`，stdlib、127.0.0.1:8790、POST `/v1/audio/transcriptions` → Ark chat/completions，回 `{"text": ...}`），然后 `~/.config/freefall/config.toml` 写：

     ```toml
     stt = "openai-compatible:doubao-audio"
     stt_language = "zh"

     [base_urls]
     deepseek = "https://ark.cn-beijing.volces.com/api/v3"
     "openai-compatible" = "http://127.0.0.1:8790/v1"
     ```

     `openai-compatible` 在 `KEYLESS_VENDORS` 里，不用给 Freefall 配 key；shim 自己从 brain 进程 env 里取 `DEEPSEEK_API_KEY`（`ps eww -p <brain pid>`）存 `~/.config/freefall/ark_key`（chmod 600）。shim 用 LaunchAgent `com.dashao.ark-stt-shim` 常驻（KeepAlive）。重启 App 后 `brain.log` 里不再出现 `speech-to-text ... has no key, using deepseek:asr` 即生效。
   - 另一条本地方案（onnx-asr 的 `whisper:small` 等）要求 Python 3.12/3.13，venv 是 3.11 会直接报 `UNSUPPORTED`，换它要重建 venv，成本高。

## 验证

- `python -m freefall.cli doctor`（ssh shell 里会报 DEEPSEEK_API_KEY not set，正常，daemon 有）。
- provider 实测：`freefall.config.load_config()` + `freefall.providers.get_provider("deepseek:<id>", cfg)` + `freefall.types.Message("user", "...")`，async for 一遍 stream 看回复。
- 权限：屏幕录制、辅助功能在系统 TCC 库；麦克风、语音识别在用户库；做法见 `tcc-grant.md`。
- 快捷键读回验证：重启 App 后 `defaults export ai.freefall.app -` 里 `companion` 的 `talk` 仍是改后的值（被重置就说明不合法）。
