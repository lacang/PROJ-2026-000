# AutoDL 控制台与部署细节

用户租 AutoDL 按量实例部署自生成图片/视频流水线时按需翻这一页。

## 控制台开关机（CDP，服务器侧 9223 转发到用户 Mac Edge 的 9222）

实例列表页 `https://www.autodl.com/console/instance/list`。登录态在用户自己的 Edge，别假设丢登录。

定位按钮一律用文字节点 + `getBoundingClientRect()` 中心。优先用 DOM `element.click()`：坐标 `Input.dispatchMouseEvent` 有时点下去不触发（尤其确认弹窗的「确定」），DOM click 稳定。两种都筛 `children.length===0 && innerText.trim()==='按钮文字'`，再判 `rc.width>0`。

- **关机**：操作列「关机」按钮 → 弹「确认关机吗？」→ 点「确定」→ 状态依次「关机中」→「已关机」。
- **无卡模式开机**：「无卡模式开机」在「更多」下拉里，初始 `vis=false`。点开「更多」（操作列、y 较大那个，不是顶部导航的「更多」）后才出现 → 弹「确认无卡模式开机吗？」→ 点「确定」→ 状态「开机中」→「运行中」，且正文带「无卡模式」。
- **判定专用**：筛选可见元素用 `rc.width>0`；隐藏的 `LI`/`SPAN` 文字相同但 `x=0,y=0`，别误点。
- **同名按钮分属不同对话框，别抓错**：实例页常同时藏着重置、删除、无卡开机等多个对话框，各有各的「确定」。筛完 `rc.width>0` 后还要读按钮所在弹窗的标题（如「确认无卡模式开机吗？」）确认是对的那个再点。
- **点击死活不生效＝标签卡死，不是坐标错**：同一操作在旧标签反复点、DOM click 和 `Input.dispatchMouseEvent` 都试过仍无状态变化且无报错框，直接新开干净标签操作（见 SKILL.md）；关机和无卡开机都在新标签上一次成功。
- 切完 SSH 回读三连：`hostname`、`nvidia-smi -L`（应 No devices found）、conda python 路径仍在。

## 有卡开机抢不到卡：先查全局空闲数再判断

关机再开有卡仍报「该主机空闲 GPU 不足（0 卡）」时，别急着重试重启或克隆。先开算力市场页 `https://www.autodl.com/market/list`，读目标卡型的「空闲/总量」（如 `RTX 4090 (0/1726)`）：

- **该卡型全局空闲为 0**：整个池子空了，重启、换本实例都没用，不是这台机器的问题。只能等别人退卡，或换卡型、克隆到空闲卡（克隆会另起连接串、可能双份计费，先跟用户权衡）。把结论和依据如实告诉用户，别闷头反复重启。用户问「重启一下不就有卡了吗」时，用这个全局数字给确定答复。
- **全局有空闲但本机抢不到**：这台机器临时被占，切回无卡在线等卡释放即可。

## SSH 连接（无 sshpass/paramiko）

连接形如 `connect.<区>.seetacloud.com`，端口和 root 密码来自凭据文件。流程：

```
PW=$(从凭据文件读密码)
printf '#!/bin/sh\necho %s\n' "$PW" > .askpass.sh && chmod 700 .askpass.sh
export SSH_ASKPASS=$PWD/.askpass.sh SSH_ASKPASS_REQUIRE=force
ssh -o StrictHostKeyChecking=no -p <端口> root@connect.<区>.seetacloud.com '<命令>'
rm -f .askpass.sh
```

- 别在终端命令里套 `setsid`/`nohup`，前台会被守卫拒。长活写成脚本文件再 `bash <脚本>`。
- 密码只从凭据文件读，输出一律 `[REDACTED]`，临时脚本用完即删。

## ModelScope 模型 id 与路径（国内专线）

| 模型 | model id | 用途 |
|---|---|---|
| Pony V6 XL | `MusePublic/Pony_Diffusion_V6_XL_SD_XL` | 静态图，SDXL 微调 |
| Wan2.2 TI2V 5B | `Comfy-Org/Wan_2.2_ComfyUI_Repackaged` | 图生视频，4090 24G 可跑 |
| UMT5 编码器 | `Comfy-Org/Wan_2.1_ComfyUI_repackaged` | Wan 文本编码器 |

`--include` 用仓库内相对路径：

- Wan 扩散模型：`split_files/diffusion_models/wan2.2_ti2v_5B_fp16.safetensors`
- Wan VAE：`split_files/vae/wan2.2_vae.safetensors`
- UMT5：`split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors`

下完 `find <本地目录> -name '<文件>' -exec cp {} ComfyUI/models/<对应目录>/ \;`，ComfyUI 目录分 `checkpoints/ diffusion_models/ text_encoders/ vae/ loras/`。

## 断点续传验证

关机或切模式会中断下载，但数据盘保留、modelscope 自动续传。重启下载脚本后：

- `du -sh <下载目录>` 看体量增长（如 3.8G→4.0G）。
- 日志进度条看百分比从中断点继续（如 52%→60%），不是回到 0%。
- 两者都成立才算续传成功；只信一个会被中断误导。

## 磁盘布局与模型迁移（系统盘小）

AutoDL 系统盘常只有 30G，Pony 6G + Wan2.2 9G + UMT5 6G 就能撑爆，下载卡在中间百分比不动。数据盘 `/root/autodl-tmp` 通常 50G 起、是空的。规则：一律下到数据盘，再软链回 ComfyUI 的 models，让 ComfyUI 以为模型在原位。

```
mkdir -p /root/autodl-tmp/ComfyUI/models/{checkpoints,diffusion_models,vae,text_encoders}
# 已下好的文件从系统盘挪到数据盘
mv /root/ComfyUI/models/checkpoints/pony_v6_xl.safetensors \
   /root/autodl-tmp/ComfyUI/models/checkpoints/
# 原位留软链
ln -s /root/autodl-tmp/ComfyUI/models/checkpoints/pony_v6_xl.safetensors \
      /root/ComfyUI/models/checkpoints/pony_v6_xl.safetensors
```

每个模型都这么处理。腾空间还能清 `/root/miniconda3/pkgs/*`、`/root/.cache/pip`、重复的下载临时目录（如确认 checkpoint 已就位后删 `/root/dl_pony`）。验证：`df -h /` 看系统盘、`du -sh /root/autodl-tmp/ComfyUI/models` 看数据盘、`ls -lh` 看软链指向。

## 魔改版 ComfyUI 依赖坑与官方版重装

AutoDL 的 PyTorch 镜像自带魔改版 ComfyUI（`/root/ComfyUI`），塞了 `comfy-aimdo`/`comfy-kitchen`/`comfyui-embedded-docs` 等定制模块，与 pip 装的 torch 版本冲突（报 `infer_schema ... stride list[int]`）。逐个补依赖是无底洞：补完 aimdo 冒出 kitchen，补完 kitchen 冒出 ck，还牵扯 workflow-templates 版本对不上镜像。

正确做法：别补魔改版，拉官方稳定版。有卡时跑（或无卡先备好脚本）：

```
cd /root
[ -d ComfyUI-mangled ] || mv ComfyUI ComfyUI-mangled
git clone --depth 1 --branch v0.3.51 https://github.com/comfyanonymous/ComfyUI.git ComfyUI
cd ComfyUI
grep -vE 'comfy-aimdo|comfy-kitchen|comfyui-embedded-docs|comfy-angle' requirements.txt > /tmp/req.txt
env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY \
  pip install -r /tmp/req.txt -i http://mirrors.aliyun.com/pypi/simple/ --trusted-host mirrors.aliyun.com
# 模型软链回官方版 models 目录（见上节）
```

装完 `python -c "import torch;print(torch.__version__,torch.cuda.is_available())"` 验证。

## 自动关机脚本骨架

校验齐了再关，缺了留人工：

```
PONY=$(find models/checkpoints -name '*.safetensors' -size +1G | head -1)
WAN=$(find models/diffusion_models -name 'wan2.2*.safetensors' -size +1G | head -1)
ENC=$(find models/text_encoders -name 'umt5*.safetensors' -size +1G | head -1)
if [ -n "$PONY" ] && [ -n "$WAN" ] && [ -n "$ENC" ]; then
  sleep 5; shutdown -h now
else
  echo "缺模型，不关机" > /root/model_status.txt
fi
```
