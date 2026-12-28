---
name: chinese-tts-voice-selection
category: content
description: "挑中文 TTS 音色与本地部署对比"
version: 1.0.0
author: 大骚鱼
license: 自用
metadata:
  hermes:
    tags: [tts, 中文音色, voxcpm, edge-tts, 本地模型, 豆包语音]
    related_skills: [tianshu-zero-ops, hermes-runtime-diagnostics]
---

# 中文 TTS 音色选型（本地优先）

## When to Use

用户嫌现有语音难听、要「自然好听」「像豆包那样」的音色、要给角色定声音、要本地部署 TTS 或出候选样本对比。

## 铁律

- **本地优先**（用户明确：本地更可控），本地确实达不到才上火山/豆包语音；edge-tts 属联网方案，只做兜底与参照。
- **试模型前先算内存**。共享 16GB 无 GPU 容器里，fp32 权重峰值约等于权重文件 ×2（bf16 改 fp32 是翻倍）；`free -m` 的 available 不到一半就不试，参数量 ≥1B 或权重 ≥4GB 直接淘汰。OOM 冻结会连网关一起拖到失联，在用户眼里就是你又挂了。
- 试重活一律 `terminal(background=True)` + `nice -n 5` + `torch.set_num_threads(2)`，不占主会话。
- **只给真产物下结论**：必须把 mp3 发给用户听过，才谈「自然/好听」；「已生成」不算验收。微信附件上限 10MB，样本 10–30 秒够。
- 定下的音色必须可固定复现（克隆 prompt 或固定模型），不能每次生成换一个人。

## 先盘现成，再谈装新

- Hermes `text_to_speech` 当前 provider（工具返回里带 provider 字段，之前是 `piper-cn`，用户嫌难听）。
- edge-tts：`/opt/data/apps/tts-edge/.venv/bin/edge-tts --file <txt> --voice zh-CN-XiaoxiaoNeural --write-media <out.mp3>`。实测 `zh-CN-XiaoxiaoNeural`、`zh-CN-XiaoyiNeural` 可用，输出 24kHz 单声道 mp3（soundfile 能直接读）；`zh-CN-XiaohanNeural`、`zh-CN-XiaomengNeural` 输出 0 字节，别用。
- 豆包/火山语音 key 在 `<本机凭据文件>`（不外传）。ARK 的 `/api/v3/audio/speech` 探测 404，语音走豆包语音接口，不是 ARK 推理接口。
- **豆包语音合成 3.0 现成能用，先用它出试听再谈本地**：`POST https://voice.cn-beijing.volces.com/api/v3/text-to-speech/<voice_id>/streaming`，头 `X-Api-Key`，体 `{"text":"…","model_id":"doubao-seed-tts-3.0","output_format":{"format":"mp3","sample_rate":24000}}`，返回 JSONL 里的 base64 音频直接拼成 mp3。只认 3.0 音色：知性女声3.0=`multi_female_zhixingnv_v3_uranus_bigtts`、温柔小雅3.0=`multi_female_wenrouxiaoya_v3_uranus_bigtts`、温柔淑女3.0=`multi_female_wenroushunv_v3_uranus_bigtts`。用这把 key 直接打接口就能验开通，不用登控制台、不用验证码（完整接口与 Seeduplex 实时语音见 `volcengine-ark-usage` 技能）。
- **坑：3.0 请求体别带 `language_code` 和 `voice_settings.instructions`**——区域接口会回 `event:error` / `validation_error` / `invalid_parameters`（`Unsupported language_code "zh-CN" in this region`），一字节音频都不给。生产 `server.py` 的 v3 payload 只有 `text / model_id / enable_subtitle:false / output_format{format:mp3,sample_rate:24000,bit_rate:64000}`，照它写；返回 JSONL 里 `event:audio` 拼 base64、`event:final` 且 reason=CLOSED 才算完整。
- **试听交付走 `hermes send` 附件**：`hermes send --to weixin:<owner_id> "说明文字\nMEDIA:/abs/a.mp3\nMEDIA:/abs/b.mp3"`（一条消息可带多行 MEDIA:，owner id 从 `hermes send --list weixin --json` 取）。mp3 不能靠聊天里的 MEDIA 内联（只支持图片），别只给服务器路径让机主自己找。
- 本地环境：`/opt/data/tools/cosyvoice-venv`（python3.13，torch 2.16.0+cpu，voxcpm、soundfile、numpy），模型放 `/opt/data/tools/models/`；pip 走清华源。

## 本地模型实测（CPU / 16GB）

- **VoxCPM-0.5B**（`models/VoxCPM-0.5B`，1.5GB，唯一跑通的）：`config.json` 的 `dtype` 改 `float32`；`VoxCPM.from_pretrained(path, load_denoiser=False, optimize=False, device='cpu')`，`generate(text=..., prompt_wav_path=..., prompt_text=..., cfg_value=2.0, inference_timesteps=10)`，采样率取 `model.tts_model.sample_rate`。实测 2 线程下 7.4s 音频约 68 秒（RTF≈9），带 prompt 克隆 4.6s 音频约 51 秒（RTF≈11）；能出真音但要等，只适合短句。**不给 prompt 时音色每次随机**，要固定角色声线必须传 prompt_wav + prompt_text 做零样本克隆。
- **权重下载通道**：优先 modelscope `snapshot_download('OpenBMB/<模型>', local_dir=...)`，实测几分钟拉完（十几 MB/s）；hf-mirror 逐文件、GitHub 直连/代理都只有几百 KB/s 且会断流，只当备选。
- **VoxCPM2**（`models/VoxCPM2`，4.8GB）在 16GB 机器上两次被 OOM 杀（exit 137），已弃用，不再尝试。
- **两个装载兼容补丁**（写进测试脚本最前面）：
  ```python
  import torch
  torch.jit.script = lambda f=None, **k: (f if f is not None else (lambda g: g))  # torch 2.16 的 torch.jit 没有 script，import voxcpm 直接挂
  import torchaudio, soundfile as sf
  def _load(p):
      d, sr = sf.read(p, always_2d=True)
      return torch.from_numpy(d.T.astype('float32')), sr
  torchaudio.load = _load  # torchaudio 2.11 的 load 走 torchcodec 会失败，用 soundfile 顶掉
  ```
- **Kokoro 多语**（sherpa-onnx，`models/kokoro-multi`，model.onnx 325MB）：GitHub release 直连拉不动（curl 28 超时 / 56 SSL eof / 92 HTTP2 PROTOCOL_ERROR），改 hf-mirror `csukuangfj/kokoro-multi-lang-v1_1`。质量未验，只作备选，不当推荐。

## 交付与登记

- 候选样本命名 `声音候选-<voice>.mp3`，放 `/opt/data/workspace/02_Knowledge/Personal/assets/`，连同念的那句话一起发用户试听。
- 拍板后更新 `大骚鱼-形象与声音.md` 的声音一节（选了什么、模型路径、prompt、速度），并改 Hermes TTS provider 配置、回读验证；没验证前只说「候选」，不说「定好了」。

- **坑：在 16G 生产容器里直接加载 2B 语音模型。** 2026-12-22 测 VoxCPM 2B 吃满内存，整个容器卡死，主会话 5 分钟回不了话（爸爸连问「死啦？」）。测任何本地模型前先算内存预算（权重+峰值+现有占用+余量），超了就换小模型或套 `MemoryMax`，别让测试掐死主会话。
