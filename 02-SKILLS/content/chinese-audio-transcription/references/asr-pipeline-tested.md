# 中文长音频转写：实测结论（FunASR 路线）

在一集 40:48 的直播培训录音上做过完整 A/B，结论如下，别再重复踩。

## 选型

- **主力：Paraformer-large + fsmn-vad**（`/opt/data/scripts/asr_full.py`）。136 段 / 12034 字 / 174 秒，**14 倍实时**，4 核。术语准确："敏感肌""洗脸巾""连毛巾的钱都省了"全对。
- **SenseVoiceSmall：淘汰。** 有标点、也快，但细节掉档——同一句输出"连毛巾都钱都少"。对比时它是最容易误导人的选项：读起来更顺，信息更错。
- **whisper（faster-whisper）small/medium：淘汰。** 两者都把"敏感肌"听成"黎明鸡"，medium 还要 0.51x 速度。问题在中文词表，不在模型大小——别再用"换个更大的 whisper"当解法。

## 标点

- 不要单独跑 `punc_ct-transformer` 给长段落补标点。它按单句设计，喂 400 字一段会吐出满屏双标点（"缺氧在哪里？？"），整段不可用。
- 正确做法：**不追标点**。Paraformer 原始文本 + 段级时间戳足够 LLM 判读；交付给人看时再重新断句。

## 流程

1. ffmpeg 出 f32le 16k 单声道管道喂模型，别让模型自己解码文件。
2. 按 600 秒切片循环 `generate(sentence_timestamp=True)`，控内存、失败可续。
3. 输出 JSONL（start/end/text），秒级时间戳。
4. 按 5 分钟窗口聚合，逐块打分建台账；**全窗口必须都有行**，覆盖率 100%，不抽样。

## 环境

- venv：`/opt/data/tools/funasr-venv`（torch 2.15 / funasr 1.4.27），模型缓存 `/opt/data/home/.cache/modelscope` 约 1.2G 起步。
- CPU 占满时用 `nice -n 15`；和编译/下载并行不冲突，只是都变慢。
- 10 小时课程按 14x 估算约 45 分钟转完，别再按早期 1.04x 的测量排期（那是短切片 + 反复加载模型导致的假象）。
