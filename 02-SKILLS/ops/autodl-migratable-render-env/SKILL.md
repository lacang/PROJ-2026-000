---
name: autodl-migratable-render-env
description: Use when AutoDL 换卡/换实例要复用出图环境（ComfyUI+模型），避免重新配环境。
---

# AutoDL 可迁移出图环境

## 核心机制（官方文档核实，别再猜）
- 关机 / 无卡模式 → GPU 释放回池子，别人可租 → 下次正常开机可能抢不到卡（"空闲GPU不足"）。
- 按量计费：关机停费、按秒算；只有包年包月预留卡但一直扣钱。用量小+随用随退 → 按量+每次挑有空卡是对的，卡型无所谓。
- 保存镜像只拍**系统盘**，不拍数据盘。所以环境进镜像、模型进数据盘，分开迁。
- 连续关机 15 天释放实例清空数据，别关太久。
- 同主机 GPU 被占满时重启没用，只能挑别的卡建新实例。

## 环境构成
- 系统盘镜像：ComfyUI-new（纯净官方版）+ conda env comfy + torch 2.5.1+cu121 + 依赖 + render_sample.py + start_render.sh + Pony（系统盘真文件，约 6.5G）。
- 数据盘 /root/autodl-tmp/ComfyUI/models/：Wan2.2 / VAE / UMT5 视频三件套（约 12G）；Pony 原件也在，但日常出图不依赖它。
- 镜像：日常出图用含 Pony 的那版（comfy-pony-ready-20261209）；不含 Pony 的旧版（comfy-clean-pony-20261209）只作回退。
- 核心取舍：镜像只拍系统盘。要"开机就出图不搬模型"，常用模型必须以**真文件**（非软链）放进系统盘再存镜像。系统盘 30G，基础约 14G + Pony 6.5G ≈ 20.5G，留约 9G 余量；视频大模型塞不下，留数据盘/网盘。
- start_render.sh 的 Pony 分支：系统盘 checkpoints 里 Pony 是真文件（非软链）就直接用、不改；只有系统盘缺失才回退软链到数据盘。别让脚本把系统盘那份覆盖成指向数据盘的软链。

## 致命坑：魔改包污染
- comfy-aimdo / comfy-kitchen / comfyui-embedded-docs 会往 ComfyUI 源码注入 `import comfy_aimdo`，且 comfy-kitchen 的 `stride: list[int]` 注解和 torch 2.5.1 schema 冲突，导致连官方版 import 都崩（`ValueError: infer_schema ... stride list[int]`）。
- 解法：卸载这三个包 + 重新 clone 官方版（comfy-aimdo 安装时改过源码，旧目录已被污染，必须重新 clone）。
- 依赖别全量装（无卡 0.5 核解析卡死）。按 /root/start_render.sh 里的版本逐个装：transformers==4.44.2 + tokenizers==0.19.1 + huggingface-hub==0.24.7 + torchsde/trampoline + kornia/kornia_rs + aiohttp==3.10.11 + pydantic==2.9.2/pydantic-core==2.23.4/pydantic-settings==2.5.2。aiohttp 和 pydantic-settings 必须带依赖解析（不要 --no-deps），其余可 --no-deps。新版 ComfyUI 前端单独装 `comfyui-frontend-package`。
- transformers 别用 5.x（要求 torch>=2.6，与 2.5.1 冲突），降到 4.44.2。
- 装依赖时跳过 torch（环境已有 cu121），否则会被覆盖成 CPU 版。
- pip 的 `-i` 必须放在 `install` 后面，不能放在 pip 和 install 之间。

## 验证闭环（无卡模式即可做，不用等有卡）
- CPU 起服务：`cd /root/ComfyUI-new && python main.py --listen 0.0.0.0 --port 8188 --cpu`
- `curl /object_info` HTTP 200 + 453 节点 = 环境 OK（关键节点 KSampler/CheckpointLoaderSimple/VAEDecode/CLIPSetLastLayer/SaveImage）。
- CheckpointLoaderSimple 的 ckpt_name 校验认 `pony_v6_xl.safetensors` = 模型软链接对了。
- 提交测试工作流看 `got prompt` + 模型加载日志 = 出图管线通。CPU 模式慢，真出图等有卡。

## 致命坑：pkill 自杀 + 网页下拉
- 杀残留进程别用 `pkill -f "main.py"` 或 `pgrep -f "comfy/bin/python"`：SSH 命令行本身含这些字样，会匹配到会话自身导致命令中断、输出全空。用 /root/start_render.sh 里的 /proc cmdline 精确匹配（排除 $$）。
- 网页"更多"下拉按钮在横向滚动区右缘（x≈1304 > 视口1252），真实鼠标够不着。先 `window.scrollTo(document.documentElement.scrollWidth,0)` 滚到最右，按钮回到 x≈1169，再 JS dispatch mouseover 展开，点可见的"保存镜像"。
- 保存镜像必须先关机（弹窗"为确保数据一致请在关机状态下保存镜像"）。官方确认镜像只拍系统盘。保存中实例别开机，否则数据不一致。

## 网页操作走 API，别跟空白表格较劲
- 实例列表表格常渲染成空（显示"共1条"但 .el-table__cell=0），多标签/刷新/改视口都修不好。别耗在 UI，直接调网页同款 API。
- 鉴权：页面上下文 fetch，header `Authorization` 直接放 localStorage `token` 原值（无 Bearer 前缀）；不带则 AuthorizeFailed 登录超时。
- 字段名错一个就 RequestParameterIsWrong：存镜像是 `image_name` 不是 `name`；开网盘是 `sign` 不是 `region`。关机路径是 `power_off`（`stop` 不存在）。
- 读镜像状态走 `/console/image` 页面文本，别用 private/list（空 body 报错）；监控要认"就绪"这个词。
- 网盘只按区域隔离、免费约 21G；默认每次换卡的"不同卡"若跨区，网盘方案要先评估。完整接口表与逆向方法见 references/autodl-web-api.md。

## 每次换卡出图流程
1. 算力市场挑有空闲 GPU 的主机（任意卡型，用几分钟就退）。
2. 同地区建实例，按量计费，镜像选含 Pony 的那版（comfy-pony-ready）——日常出图到这步就够，不用搬模型。
3. 只有要视频时才接视频三件套：跨实例拷贝数据盘 `/root/autodl-tmp/ComfyUI`（~100MB/s）或网盘中转。纯 Pony 出图跳过此步。
4. 有卡开机 SSH 进来，`bash /root/start_render.sh`（自动接软链+验证+import+起 HTTP 服务 8188）。
5. `cd /root/ComfyUI-new && /root/miniconda3/envs/comfy/bin/python render_sample.py` 出图。
6. 用完关机退卡。

## 凭据与连接
- AutoDL SSH 串/账号/密码在 <本机凭据文件>.md 的 `## AutoDL` 段，值一律 [REDACTED] 不回显。
- sshpass/paramiko 不可用，用临时 askpass 脚本：从 credentials 读密码生成脚本，必须 chmod 700（可执行）；只有 600 会报 "Permission denied, please try again"，看着像密码错其实是脚本不可执行。export SSH_ASKPASS + SSH_ASKPASS_REQUIRE=force，用完删除。
- scp 不吃 SSH_ASKPASS（静默失败，文件没传过去），传远端脚本改用 `echo <base64> | base64 -d > /root/xxx.sh` 走 ssh stdin。scp 用 -P，ssh 用 -p（端口别搞混）。
- 网页登录态在 CDP 127.0.0.1:9223，cdp2.py 支持 cookies/view/goto/eval/click/url/shot。

## 详细手册
/opt/data/workspace/08_System/AutoDL可迁移出图环境-操作手册.md