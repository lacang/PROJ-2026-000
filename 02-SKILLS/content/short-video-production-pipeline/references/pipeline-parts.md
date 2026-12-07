# 零件盘点与发现命令

## 发现命令（干活第一步就跑）

```bash
for d in /opt/data/apps/*/; do echo "=== $d ==="; ls "$d" | head -20; done
# 看用途：每个目录的 README.md 或主脚本头部注释
```

## 已知零件（按流水线环节；用时复核路径仍存在）

- 选题情报：`apps/ciw`（14 个免登录公开源 → SQLite → 看板/选题雷达）
- 选题→口播稿：`apps/copywriter/copywriter.py`（三版稿+标题+封面，程序化硬校验；模型 key 读环境变量/受保护文件）
- 配音（免费）：`apps/tts-edge/.venv/bin/edge-tts`（中文女声 zh-CN-XiaoxiaoNeural，出 mp3+srt）
- 文生图/对话（费钱，记账）：`apps/ark/ark.py image|chat`
- 文生视频（费钱，每日 2 条闸门）：`apps/ark/seedance.py`
- 素材→成片：`apps/cutflow/cutflow.py`（转写→逐句删留→真剪→字幕重排→竖屏 1080×1920；
  用 `apps/dycap/.venv/bin/python` 跑）
- 分发只存草稿：`apps/draftdrop/upload.py`（硬编码拒绝发布/发表）
- 取链/对标拆解：`apps/casecard/fromlink.py`（抖音链接 → 作品详情/台账）

## 编排层落点

`/opt/data/apps/shortvideo/pipeline.py`（薄编排层，默认干跑，plan.json 记账，六环节串联；
配套 README 记零件表、用法、边界、自检结论）。
