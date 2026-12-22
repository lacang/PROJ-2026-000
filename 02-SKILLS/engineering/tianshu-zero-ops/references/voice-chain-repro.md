# 语音链路实测配方（天枢）

## 在宿主机上复现一条「读不完」的长消息

设备侧取文本（`threads.json` 里 turns 每条有 `a` 字段）：

```
ssh -i <本机凭据文件>/id_zero admin@100.92.67.38 'cat ~/.config/tianshu-next/threads.json' > /tmp/threads.json
python3 - <<'PY'
import json
d=json.load(open('/tmp/threads.json'))
items=d if isinstance(d,list) else d.get('threads',d)
msgs=[t['a'] for tr in items for t in tr.get('turns',[]) if len(t.get('a','') or '')>400]
json.dump(msgs, open('/tmp/long_msgs.json','w'), ensure_ascii=False)
PY
scp -i <SSH私钥路径> /tmp/long_msgs.json root@<服务器IP>:/tmp/
```

服务端跑（`gateway.py` 不可执行，要照强制命令的命令行）：

```
echo '{"op":"tts_stream","texts":["一句话。","第二句。"]}' | sudo -n /usr/bin/python3 -I /opt/tianshu/gateway.py
```

输出每行一个 JSON：`audio`（base64 PCM，24000Hz s16le mono，秒数 = 字节/48000）、`done`、`error`。

## 看真错误码：直接调 speech.py 的内核

exec `speech.py` 源码到自定义命名空间（`__name__` 不是 `__main__`，不会跑入口），拿 `DoubaoDuplex` / `tts_setup` / `tts_receive`，用 `/opt/c152-bridge/.venv/bin/python -I` 跑：

```
for i, part in enumerate(parts):
    await voice.speak_text(part)
    while True:
        ev = await tts_receive(voice)
        k = ev.get('type','')
        if k == 'response.output_audio.delta': n += len(base64.b64decode(ev['delta']))
        elif k == 'response.done': break
        elif k == 'error': raise RuntimeError(ev)
```

异常原样打印会给出 `DoubaoRealtimeError code=55000000 phase=tts_submission`。

## 实测事实（可直接引用）
- 558 字长回复按设备 `tts_parts` 切成 18 段（5~59 字）：逐段单发 18/18 成功，合计约 102 秒；18 段放同一请求 71.8 秒后失败，只出 74.3 秒音频。
- 80 段短句连跑：第 33 段后累计音频 60.0 秒、耗时 71.6 秒时 55000000。
- 单条 500 字：71.3 秒时 55000000。
- 16 段 × 1.6~1.8 秒音频（累计 29 秒）：全成。
- 报错后新开会话连跑 3 段：正常。
- 轮换修好后的真机重放：482 字长回复 → 11 段 → 1 批 → 71.1 秒音频，done=True、无 error、aplay rc=0，一次性读到底（设备 `speak()` 同一条路径，见 `scripts/tts_real_device_test.py`）。

## 设备端真机重放（要真出声就这条）

宿主机探针只证明服务端能吐多少秒；要让主人听见、要验整条设备链路（切分 → ssh mux → aplay 管道 → 喇叭），就把 `scripts/tts_real_device_test.py` 拷到掌机 `/tmp` 后台跑，日志写 `/tmp/tts_real_test.log`：

```
scp scripts/tts_real_device_test.py zero:/tmp/
ssh zero "setsid nohup python3 /tmp/tts_real_device_test.py > /tmp/tts_real_test.log 2>&1 < /dev/null &"
# 等 70~100 秒后
ssh zero "cat /tmp/tts_real_test.log; pgrep -af tts_real_device_test"
```

- 文本默认取 `threads.json` 里最后一条 >400 字回复；要指定就 `--text` 从 stdin 喂。
- 判定：每批 `done=True err=None rc=0`，`total_audio` 超过 60 秒仍无 55000000 才算通。
- 设备 UI 空闲时不占音频设备，可以直接跑；跑的时候主人在听，报告要问他「有没有读完、中间有没有断」。
- 这是真机播放验收，不是真人按键验收（没按 F4）——报告里要写清这一点。

## 边界探针
判断「是不是会话级上限」就用短句连发到失败，记累计音频秒数；再开新会话续跑验证可恢复。这类探针一次 1~2 分钟，放后台。
