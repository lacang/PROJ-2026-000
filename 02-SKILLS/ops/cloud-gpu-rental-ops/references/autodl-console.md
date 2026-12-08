# AutoDL 控制台与部署细节

用户租 AutoDL 按量实例部署自生成图片/视频流水线时按需翻这一页。

## 控制台开关机（CDP，服务器侧 9223 转发到用户 Mac Edge 的 9222）

实例列表页 `https://www.autodl.com/console/instance/list`。登录态在用户自己的 Edge，别假设丢登录。

定位按钮一律用文字节点 + `getBoundingClientRect()` 中心，`Input.dispatchMouseEvent` 发 mousePressed/mouseReleased。

- **关机**：操作列「关机」按钮 → 弹「确认关机吗？」→ 点「确定」→ 状态依次「关机中」→「已关机」。
- **无卡模式开机**：「无卡模式开机」在「更多」下拉里，初始 `vis=false`。点开「更多」（操作列、y 较大那个，不是顶部导航的「更多」）后才出现 → 弹「确认无卡模式开机吗？」→ 点「确定」→ 状态「开机中」→「运行中」，且正文带「无卡模式」。
- **判定专用**：筛选可见元素用 `rc.width>0`；隐藏的 `LI`/`SPAN` 文字相同但 `x=0,y=0`，别误点。
- 切完 SSH 回读三连：`hostname`、`nvidia-smi -L`（应 No devices found）、conda python 路径仍在。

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
