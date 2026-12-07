# 视频烧录中文字幕（ASS / libass）

用户说「加上字幕，字幕调试好颜色、字号和字体」时走这条。交付是**烧进画面的硬字幕**成品视频，不是外挂 srt、不是默认样式。

## 1. 逐句时间轴：字级时间戳拿不到时的降级

- Paraformer 配 `sentence_timestamp=True` 后，`r[0]['sentence_info'][i]['timestamp']`（字级）和 `r[0]['timestamp']` **都可能是空数组**；再加 `model_kwargs={'use_timestamp':True}` 也不出。别反复试开关，直接降级。
- 实际能拿到的最细粒度是 VAD 30 秒段（`max_single_segment_time=30000`）的 `start/end/text`。
- 降级办法：段内按标点断句，每句时长 = 段时长 × 该句字数 / 段总字数。直播口播语速均匀，逐句滚动跟读够用，远好于整段 30 秒刷屏。
- 断句用 `re.split(r'([，。！？、；,.!?~啊呢吧呀哦嗯])', text)`，超长句再按 `max_chars` 硬切。**`max_chars` 由屏宽和字号定，不是固定值**：竖屏 540 宽、字号 52 时一行最多 **9 字**（9×52≈468 < 540）；18 字一行（936px）超宽会被裁掉出画。见第 5 节。
- **切完核对首末时间**：第一句 start 要贴段起点、末句 end 要贴段终点。筛选段时必须取「起点落在成片范围内」的段；用 `end>起点` 这种条件会把跨起点的段算进来，平移后出现只有零点几秒的畸形句，一眼可辨。
- 若剪辑是从原片截取的一段（如 690→1530 秒），把对应 ASR 段的 start/end 统一减去起点后再生成字幕。

## 2. 生成 ASS

- 用 `scripts/build_ass.py <in.jsonl> <out.ass> [max_chars] [font_size] [style]`。输出约每 2–3 秒一条短句，铺满全片。
- `PlayResX/PlayResY` 必须等于源视频分辨率，否则字号和边距全错。竖屏直播是 540×960。
- 字体用 **Source Han Sans SC（思源黑体）**：`/opt/data/home/.fonts/f.otf` 已装、fontconfig 能找到；`Fontname` 写 `Source Han Sans SC`。
- 底部居中：`Alignment: 2`、`MarginV: 120`（540×960）、`BorderStyle: 1`、`Outline: 3`、`Shadow: 1`、`Bold: -1`。
- 三套现成 style：
  - `white`：白字 `&H00FFFFFF&` + 黑描边 `&H00000000&` + 半透黑底 —— 干净百搭
  - `yellow`：黄字 `&H0000FFFF&` + 黑描边 —— 亮眼但撞金黄/明亮背景，最不清晰
  - `brand`：白字 + 红描边 `&H0019328C&` + 半透红底 —— 对比最强
- 字号 52 在 540×960 上醒目；用户要更大/更小再改。

## 3. 烧录

- ffmpeg 必须带 libass（本机 `/usr/local/bin/ffmpeg` 已带 `ass` / `subtitles` / `drawtext` 滤镜和 fontconfig、libfreetype）。看 `ffmpeg -version` 的 configuration 里有没有 enable-libass 即可确认。
- **坑：`-ss` 放 `-i` 前面字幕烧不上。** `ffmpeg -ss 60 -i in.mp4 -vf ass=x.ass` 出来是无字幕画面——输入定位与滤镜时间轴对不上。必须 `-ss` 后置：`ffmpeg -i in.mp4 -ss 60 -t 1 -vf "ass=x.ass" -frames:v 1 -update 1 out.jpg`。全片烧录不要 `-ss`：`ffmpeg -i in.mp4 -vf "ass=x.ass" -c:v libx264 -preset veryfast -crf 20 -c:a copy out.mp4`（要重编码，字幕是画上去的）。
- **坑：抽单帧要加 `-update 1`**，否则 image2 muxer 报 "does not contain an image sequence pattern"，虽然文件仍会写出。
- **别用文件大小判断样式是否生效**：三版大小可能很接近，必须逐张看图确认颜色/描边真的不同。

## 4. 三版同帧对比让用户挑

- 同一时间点各烧一帧（白/黄/红底），用 PIL 横向拼接 + 顶部标签（如「1 WHITE / 2 YELLOW / 3 RED-BG」），一条 MEDIA: 发过去让用户回数字选，再据此烧全片。
- **PIL 在 funasr-venv 里没有**，但 Hermes 自带 python（execute_code 内核）有；拼图、看图这类用 execute_code，别用 funasr-venv 跑。
- 明亮/麦田/浅色背景上黄字撞色最差、白字红底最清晰——推荐红底，但让用户拍板，不替他定。

## 5. 出画（字幕被裁）与验收

- **一行字数 × 字号必须小于画面宽度，否则出画（贴边被裁）**。540 宽竖屏 + 字号 52：18 字一行（约 936px）必然出画，改 9 字一行（约 468px）实测左右各留约 105px 空白、不出画。`scripts/build_ass.py` 默认 `max_chars=9`；竖屏别传更大的值，除非同步缩小字号。
- **验收别只靠 vision 看图（可能超时），做像素差分更硬**：同一时间点、同样把 `-ss` 放 `-i` 后面，各生成一张「无字幕原帧」和「烧字幕帧」，两图相减求出字幕像素的 x 范围，看是否落在画面内、左右留白是否对称。出画时字幕 x 会贴到 0 或画面宽，留白消失。
- **生成对比帧时两帧的 `-ss` 位置必须相同且都后置**，否则两张不是同一时刻，差分全是画面内容噪声、结论无效（同第 3 节 `-ss` 后置坑）。
