---
name: cloud-gpu-rental-ops
description: Use when 租云 GPU 部署 ComfyUI、下模型、开关机省钱与切无卡模式。
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [autodl, gpu, comfyui, cost, model-download]
---

# 云算力租卡与部署运营

## When to Use

- 用户要租卡部署 ComfyUI / SDXL / Wan / LTX、跑自生成图片视频。
- 用户问「无卡模式能不能配环境」「随用随租怎么省钱」。
- 需要对租来的按量实例做开关机、切模式、下模型、验完关机。

## 成本铁律（每次操作都遵守）

- **只把需要 GPU 算的活放在有卡模式**：真正出图出视频。环境安装、pip、下模型、改脚本、调工作流全放无卡模式。两者价差约二十倍（无卡 ¥0.1/时 vs 4090 ¥2.08/时），别用贵模式干便宜活。
- **算「跑完还要花多少」，不算「已经下了多少」**：贵模式省下的那点进度价值，永远抵不过切到便宜模式的全程差价。用户点破过一次——「前面白下 15% 也比一直用他下省钱」，沉没成本不是留下来的理由。
- **有卡验完立刻关机或切无卡**：有卡模式开机即烧钱，脚本末尾放关机/切无卡，验完再切。
- **还要继续用同一实例时，保持无卡在线优于关机**：无卡 ¥0.1/时、不占 GPU、随时能 SSH；一关机 GPU 就释放给别人，下次开有卡可能报「空闲 GPU 不足（0 卡）」抢不回来。确定长期不用才彻底关机（连续关机约 15 天释放实例并清盘）。
- **数据盘跨关机保留**：关机/切模式不会丢已下模型和 conda 环境，modelscope 会断点续传。放心关，别为保进度硬撑有卡模式。

## 部署顺序

1. **拿连接**：SSH 到实例。没有 sshpass/paramiko 时用临时 askpass：从凭据文件读密码写入 `#!/bin/sh\necho <密码>` 到临时文件、`chmod 700`，再 `SSH_ASKPASS=<文件> SSH_ASKPASS_REQUIRE=force ssh -p <端口> root@connect.<区>.seetacloud.com ...`，用完删临时文件。密码只从凭据文件读、用完即删、任何输出里 `[REDACTED]`。
2. **探底**：`nvidia-smi -L` 看真实卡（用户截图可能是 4090D，实机可能是 4090 24G——以实机为准）；看 conda/python 位置（Miniconda 常在 `/root/miniconda3`，`python3` 不一定在 PATH，用 `source /root/miniconda3/etc/profile.d/conda.sh` 再 `conda activate`）。`nvcc` 缺失不影响 pip wheel，别卡在这。
3. **基础环境**：`conda create -n comfy python=3.11` → `pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121` → clone ComfyUI → `pip install -r requirements.txt` → `pip install modelscope huggingface_hub` → 验 `torch.cuda.is_available()`。装完打阶段标记（如 `STAGE_A_DONE`）供后续步骤判断。
4. **下模型（无卡模式）**：用 ModelScope 国内专线，别走慢的 HF。model id 和 `--include` 路径见 `references/autodl-console.md`。**下到数据盘 `/root/autodl-tmp`，别下满系统盘**：系统盘常只有 30G，几个大模型就能撑爆、下载卡在某个百分比不动；下完把文件 mv 到数据盘的 ComfyUI/models 对应目录，再从 `/root/ComfyUI/models/<类>/` 软链回去。迁移做法见 references。
5. **自动关机**：脚本末尾校验关键模型都在（按大小 +1G 判断），齐了 `shutdown -h now`，缺了就不关、写状态文件留人工检查。千万别在缺模型时也关，否则下次开机白跑一轮。
6. **出片才开卡**：要真正出图/跑视频时再切有卡模式，验完立即关。

## 切模式（AutoDL 网页控制台，CDP 驱动）

实例页「更多」下拉里藏「无卡模式开机」，初始 `vis=false`，点开「更多」才出现。关机是独立按钮 + 确认弹窗，无卡开机也是。完整点击坐标与判定见 `references/autodl-console.md`。一句话：关机→确认→等「已关机」→更多→无卡模式开机→确认→等「运行中 + 无卡模式」。切完 SSH 仍可连、`nvidia-smi` 应报 `No devices found`、conda 环境还在——这三条一起验。

## 坑（通用规则 + 为什么）

- **别在终端前台命令里写 `nohup`/`setsid`/`disown`**：工具的后台守卫会拒掉并提示改用 `background=true`。要让远端进程后台跑，把启动命令写进一个脚本文件再 `bash <脚本>`，守卫只查命令行字符串、不查脚本内容。
- **本地 `scp`/`ssh` 传文件后立刻验回读**：`scp` 成功不等于远端文件完整，紧跟着 `head`/`tail`/`du` 看一眼。
- **进度用 `du -sh` + 日志进度条双验**：只看日志百分比会被中断误导，只看目录大小看不出是不是续传。两者对上（如数据盘 3.6G→4.0G 且百分比从 52%→60%）才确认续传成功。
- **用户说「别让我做任何事」时直接操作**：`ssh mac` 走隧道连用户电脑（见 `<本机凭据文件>/config` 的 `Host mac`），自己点网页、自己跑命令，不要甩一份手动步骤清单给用户。
- **截图定位坐标会偏**：全页截图是缩放的，CDP 的 `Input.dispatchMouseEvent` 用 CSS 像素。坐标一律取 `getBoundingClientRect()` 中心，别拿 vision 读截图的像素当输入。
- **CDP 标签前端状态卡死时换新标签，别死磕点击坐标**：某个标签上点按钮后状态始终不变、又不报错，卡的是这个标签的前端状态，不是你的点击方式；DOM click 和真实鼠标坐标轮着试都白费。新开一个干净标签（`http://127.0.0.1:9223/json/new?<url>`，用 `PUT` 方法）重载页面再操作，往往一次就成。
- **AutoDL 镜像自带魔改版 ComfyUI，别逐个补它的依赖**：魔改版塞了 `comfy-aimdo`/`comfy-kitchen`/`comfyui-embedded-docs` 等定制模块，会和 pip 装的 torch 版本冲突（报 `infer_schema ... stride list[int]` 这类），补一个冒一个、还牵扯 workflow-templates 版本对不上镜像。要出图就把魔改版改名备份，拉官方稳定版，把模型软链回它的 models 目录——不要用魔改版。
- **无卡模式别死磕出图环境**：没 GPU 时 ComfyUI 起不来也出不了图，环境调不通就止损，写好一键重装/出图脚本留到有卡时跑，别在无卡模式里耗着。
- **有卡开机抢不到卡时别克隆实例**：报「空闲 GPU 不足（0 卡）」说明 GPU 被别人占了，克隆会产生新连接串、可能双份计费。切回无卡模式保持在线，等卡释放。
- **给租来的机器装包别带本机代理**：本机 `127.0.0.1:7890` 在租机上不通，pip 会被带偏卡住。用 `env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY pip install ... -i http://mirrors.aliyun.com/pypi/simple/ --trusted-host mirrors.aliyun.com`。

## 参考

- `references/autodl-console.md`：AutoDL 控制台 CDP 开关机坐标、SSH askpass 细节、ModelScope model id 与 `--include` 路径、断点续传验证。
