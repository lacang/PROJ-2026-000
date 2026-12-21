# Zero 应用补资源食谱

## Colibri 离线语音（中文语音输入，离线）

- 查状态：`colibri voice status`；就绪时打印模型目录 `~/.colibri/voice/model-v1`。子命令只有 status/install/uninstall/record。
- `colibri voice install` 会先试 huggingface.co 再试 hf-mirror.com；掌机网络抖，常报「连接中断…语音模型下载失败」。别反复重试，手动下。
- 模型来自 HF `csukuangfj/sherpa-ncnn-streaming-zipformer-small-bilingual-zh-en-2023-02-16` 根目录，落到 `~/.colibri/voice/model-v1/` 的文件名映射（清单含 sha256 藏在 `strings /usr/lib/colibri/worker` 的 built-in manifest）：

| 本地文件名 | 远端文件名 | 字节 |
|---|---|---|
| tokens.txt | tokens.txt | 56317 |
| encoder.ncnn.param | encoder_jit_trace-pnnx.ncnn.param | 111810 |
| encoder.ncnn.bin | encoder_jit_trace-pnnx.ncnn.bin | 39222748 |
| decoder.ncnn.param | decoder_jit_trace-pnnx.ncnn.param | 439 |
| decoder.ncnn.bin | decoder_jit_trace-pnnx.ncnn.bin | 6412296 |
| joiner.ncnn.param | joiner_jit_trace-pnnx.ncnn.param | 490 |
| joiner.ncnn.bin | joiner_jit_trace-pnnx.ncnn.bin | 7219652 |

- 下载在掌机本机做（容器侧未必能到 HF）：`curl -sL -C - --connect-timeout 15 --max-time 300 -o <本地名> https://huggingface.co/<repo>/resolve/main/<远端名>`。必须带 `-L`，HF 会 308 跳转；大文件断了用 `-C -` 续传。下完 `sha256sum` 对清单，`colibri voice status` 显示「离线语音已就绪」即成功。
- 用法：只能在本机 Colibri App/REPL 里打 `/voice record` 说话；远程 SSH 跑 `colibri voice record` 会回「此入口不支持远程启动录音，请使用本地 App」。

## 仙剑一（PAL 1 Zero / xianjian1-zero）

- 空壳引擎，不带游戏数据；报缺文件是缺 DOS 版数据，不是缺存档。
- 必需文件（同一目录、文件名全小写）：abc.mkf ball.mkf data.mkf f.mkf fbp.mkf fire.mkf gop.mkf map.mkf mgo.mkf pat.mkf rgm.mkf rng.mkf sss.mkf word.dat m.msg；可选 mus.mkf midi.mkf voc.mkf。
- 数据源：GitHub `handoing/Legend-of-Sword-and-Fairy` 的 `pal/` 目录（raw.githubusercontent.com 掌机能直连，单文件 11 MB 的 gop.mkf 可能第一次下空，重试即可）。
- 导入走 CLI，不用 UI：`cd /usr/share/APPLaunch/xianjian1-zero/app && python3 importer.py import ~/pal-data --confirm-owned-data`（拒绝 root、符号链接，只认顶层白名单名）。
- 导入完必须再建运行副本，否则 App 里点开始会卡在 preflight：`python3 jobs.py prepare <profile目录> ~/.local/share/palzero-upstream /tmp/prep.json`（返回 `{"kind": "prepared"}`，session/ 下有 READY.json）。
- 验收：`python3 importer.py status` 列出 `import-<id> IMPORTED_REQUIRES_PREFLIGHT 18 files`；然后 App 首页选「进度 1」→ Enter。
- 不满屏/字小：游戏原版 320×200，屏是 320×170，默认等比例缩放后有效画面只占 272×170（字缩到 85%）。把 `~/.local/share/palzero-upstream/import-*/session/run/sdlpal.cfg` 里 `KeepAspectRatio=1` 改 0（`cp -p` 先备份），同时改模板 `/usr/share/APPLaunch/xianjian1-zero/app/runtime.py` 里的 `'KeepAspectRatio': '1'` → `'0'`（否则重导入/重建 session 后又变回去），`py_compile` 验，重进游戏生效。拉满后字宽约 +18%；字高提不了，游戏字库就是 16×16 位图。
