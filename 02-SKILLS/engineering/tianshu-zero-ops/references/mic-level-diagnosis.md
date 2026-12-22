# 设备麦克风「录音电平过低」排查（先量后拆）

触发：设备/服务端回「录音电平过低」「靠近麦克风」，或主人说“对你说话没反应”，怀疑接线。

## 0. 这句话哪来的

- `zero.py` 转写失败后的 retry 判定：某片段 `rms.max() < 80` 且 `rms.max() < 2×median(rms)`（稳态底噪），或 `peak < 24`（几乎数字静音）→ 判“声音太小/没听到”。
- 也就是说：**先量电平，再谈硬件**。软件侧（默认录音源被改）也能造出同样的提示。

## 1. 查默认录音源（最快、最常中）

```bash
ssh zero "export XDG_RUNTIME_DIR=/run/user/\$(id -u); pactl info | grep 'Default Source'; pactl list sources short"
```

- 正常：`Default Source: alsa_input.platform-sound.stereo-fallback`。
- 异常：`tianshu_ta38_sink.monitor` / `auto_null.monitor` —— 录到的是虚拟声道的监听口，全零。
- 修：`pactl set-default-source alsa_input.platform-sound.stereo-fallback`。**设备重启、wireplumber 重启后可能跳回 monitor，改完的每步都复查一遍。**
- 顺带：`arecord -L` 里 `default` 指的是 PipeWire 的 Default ALSA Output，不是硬件卡；设备上卡 1 才是 ES8389（`cat /proc/asound/cards`）。

## 2. 量 PipeWire 路径的电平

```bash
ssh zero "export XDG_RUNTIME_DIR=/run/user/\$(id -u); arecord -q -D default -t raw -f S16_LE -r 16000 -c 1 -d 1 /tmp/g.raw; python3 -c \"import numpy as np; a=np.fromfile('/tmp/g.raw',dtype='<i2').astype(float); print('peak',int(abs(a).max()),'rms',round(float((a*a).mean()**0.5),1))\""
```

- 正常说话：peak 几百到几千；安静房间底噪 peak 几十。
- peak ≤ 15、rms 个位数 = 没信号（走第 3 步区分软件还是硬件）。
- 源码阈值（`zero.py`）只看 raw s16 的 peak/rms，换 flac/mp3 或别的采样率会让数字不可比，别改格式。

## 3. 绕过 PipeWire 直录硬件

```bash
ssh zero "export XDG_RUNTIME_DIR=/run/user/\$(id -u); \
  systemctl --user stop pipewire.socket pipewire pipewire-pulse.socket pipewire-pulse wireplumber; sleep 1; \
  arecord -q -D plughw:1,0 -t raw -f S16_LE -r 16000 -c 1 -d 2 /tmp/h.raw; <同上算 peak/rms>; \
  systemctl --user start pipewire.socket pipewire pipewire-pulse.socket pipewire-pulse wireplumber; sleep 2; \
  pactl set-default-source alsa_input.platform-sound.stereo-fallback"
```

- `-D plughw:1,0` 在 PipeWire 跑着时报「设备或资源忙」，必须先停 pipewire 用户服务。
- `systemctl --user` 走 ssh 必须先 `export XDG_RUNTIME_DIR=/run/user/$(id -u)`，否则报连不上总线。
- **判读坑**：直录开头 100ms 常有一次 32767 的冲激，随后掉到 rms ~10——这是 codec 上电 pop，不是麦克风有信号。按 100ms 分片看 rms（`a[:len(a)//1600*1600].reshape(-1,1600)`），持续几百以上才算活着。
- 直录完**务必**把 pipewire 和 wireplumber 起回来并重设默认源，否则主人完全没声音/录音源又变成 monitor。

## 4. 混音器与启动日志

- `amixer -c 1 scontrols`、`amixer -c 1 contents | grep -E 'name=|values='`。
- `ADC MUX`：0 = 麦克风输入（有底噪），1 = 全零；别把 0 改成 1。
- `PGAL Select` = Line 1P、`PGAR Select` = Line 1N、`Mic Jack Switch` = on 是正常差分麦接法。
- `dmesg | grep -i -E 'es8389|cardputerzero'` 见 `cardputerzero-audio sound: failed to set PGAL Select=Line 1P: -2`：驱动初始化没设进去，作线索记下来。
- 设备只有 352MB 内存：别在上面跑大 grep / 读大日志 / 装包，录制与计算都只碰 `/tmp/*.raw` 小文件。

## 5. 结论口径

- 默认源是 monitor → 软件坑，改回后复测有信号就完事。
- 默认源正常但电平仍个位数，直录硬件也只有上电 pop → 麦克风/接线问题。处置：先重启设备复测一次（排除驱动 mic bias 初始化），仍无信号再告诉主人查接线。
- 修好的判据是端到端：设备上真说一句，语音会话里能出现识别出的中文；只量到电平不算验收。
- **改回真麦克风后还要验「不自激」**：设备不做回声消除，播放期没静音就会把 TTS 收回去形成自问自答循环（现象是一开 App 就说个不停）。管住播放期麦克风（按真实 aplay/sink-input 时段静音，播完留 300–500ms 冷却）+ 最低 VAD 门限兜底；验收要真开 App 冷启动放着看一段，确认不碰它时安静、一问一答后自己能停。别把默认源改回 `*.monitor` 来「止血」——那会重犯全静音。
