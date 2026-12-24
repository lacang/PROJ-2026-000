# 语音/TTS 状态只读核查（「现在调试是什么情况」）

主人问「语音/TTS 现在什么情况」= 只读盘点现状，不改文件、不重启。按下面五处看，汇报只给「做到哪步 / 卡点 / 下一步」。

## 0. 先分清两条通道
- **主线：天枢 Zero 实时语音**（设备 `tianshu-next` → SSH 强制命令 → 宿主机 `/opt/tianshu/speech.py` → 豆包实时语音）。主人平时说的「TTS」大多是这条。
- **旧语音桥**：`/opt/data/scripts/voice_relay.py`（监听 8097，faster-whisper + edge-tts `zh-CN-XiaoxiaoNeural`，日志 `/opt/data/logs/voice_relay.log`）。日志停在前几天不代表主线停了，别拿它下结论。

## 1. 最新进展在专项工作区，不在 05_Reports
- 看 `ls -lt /opt/data/tianshu-116-work/ | head`：P0 语音专项会在 `voice-p0-<日期>/` 下留 README、`reports/`（各席位报告）、`release/tianshu-0.4.22-N*`、`locks/device.log`（真机测试/装包时间线）、`evidence/`。这里的 mtime 比 05_Reports 新，报告未汇总前只有这里有真相。
- 先读工作区 `README.md`，再 `tail -3 locks/device.log` 看最后一次真机动作，再看最新 `reports/07-repro.md` 末节（真机 HIL 结果）。
- 正式卡 48 的收尾报告/回执可能还没落 `05_Reports`/`08_System/工程交接`；没有就写「报告未落盘」，别当已完成。

## 2. 真机实装状态
```
ssh zero 'dpkg -l tianshu-zero-next | tail -1; sha256sum /usr/lib/tianshu-next/console43.py /usr/bin/tianshu-next'
```
- 版本/哈希要跟 `release/tianshu-0.4.22-N/` 的 `SHA256SUMS` 对，不只看锁文件里「装过」。
- 自激根治标志：`console43.py` 里 `self.hot_mic = False`（旧版是 True）+ 播放期静音/尾部冷却。grep 这一行确认，别只看版本号。
- 看设备是否活着：`ssh zero 'pgrep -af tianshu-next'`；`/home/admin/.config/tianshu-next/` 下 `voice_timing.jsonl`、`voice_event_seq` 的 mtime。

## 3. 延迟拆账（现在慢在哪一段）
- 设备 `~/.config/tianshu-next/voice_timing.jsonl` 最后几行：`question_to_token_ms`（ASR 出字→模型首 token）、`token_to_audio_ms`、`token_to_play_ms`。TTS 首音 300~600ms 属正常。
- 网关 `/opt/data/logs/gateway.log`：`response ready: platform=api_server chat=tianshu:voice:main ... time=Xs api_calls=N`。
- 判读：`question_to_token_ms` 3~7 秒 = 慢在 Hermes 系统提示/首 token，不是 TTS、不是设备；TTS 延迟只占几百毫秒。

## 4. 验证 47A 提示瘦身是否真的生效（重点坑）
- 47A 的实现是 `config.yaml` 的 `channel_overrides["tianshu:voice:main"]`（`prompt_mode: minimal`、`toolsets`、`system_prompt`）+ `/opt/data/scripts/card47a_hermes_patch/sitecustomize.py`，靠 `/run/hermes-service/gateway-default/run` 的 `PYTHONPATH` 注入。
- **网关重启/容器重建会重建 run 脚本，PYTHONPATH 注入静默消失**，config 还在但补丁不生效。所以「配置存在≠生效」：先 `grep -n PYTHONPATH /run/hermes-service/gateway-default/run`，没有 `card47a_hermes_patch` 就是没生效。
- 最终以 state.db 为准（`sqlite3` 命令不存在，用 `/opt/hermes/.venv/bin/python` + `sqlite3.connect('file:/opt/data/state.db?mode=ro',uri=True)`）：
  - `sessions` 里 `session_key='agent:main:api_server:dm:tianshu:voice:main'`，`system_prompt` 列是 NULL，取 `system_prompt_hash`。
  - `system_prompts.prompt` 是 JSON，`json.loads` 后看 `tools` 个数：**19 = 没生效（全量），约 10 = 瘦身生效**；看 `tools` 里有没有 `browser_exec/delegate_task/skill_view` 也能判断。
- 恢复办法：`sh /opt/data/scripts/card47a_apply_gateway_patch.sh`（会重启 gateway、打断当前回合，要挑语音空闲窗口；报告里写「待主会话执行/需窗口」）。

## 5. 汇报口径
- 三句：现在做到哪步（装了哪个版本、修掉了什么、实测数字）→ 卡点（哪项没生效/没验收完，带证据一句）→ 下一步（明确动作 + 是否要重启窗口）。
- 没实测的写「未实测/未验收」，不把工作区里的候选版说成已上线。
