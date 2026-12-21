---
name: tianshu-zero-ops
description: "Use when 查、测、改天枢 Zero 掌机助手（天枢/语音链路/界面改造/派单验收）。"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [天枢, tianshu, Cardputer-Zero, 语音链路, doubao, 掌机]
    related_skills: [cardputer-zero-ops, full-capability-workflow, delegated-work-supervision]
---

# 天枢 Zero 掌机助手（运维与改造）

天枢是给主人用来「先商量、再派活」的聊天掌机（Cardputer Zero 上跑的 tianshu-zero-next），不是发一句办一句的派单终端。

## When to Use
- 主人提到天枢、掌机上的聊天/语音/界面、朗读断掉、方向键、派发/任务入口、钦天监移植
- 要查/测/改天枢的语音链路或界面，或者要派天枢的任务卡

## 立场规矩（先于一切技术步骤）
- 主人在掌机上抛想法、连着追加需求时 = 讨论，不是派单。顺序：复述需求清单 → 只读查 → 查到的实话念给他 → 给方案让他选 → 他拍板才派任务。
- 掌机上口头讲完的需求，动手前先整理成一条微信消息让他确认（POST `http://127.0.0.1:8652/send`，头 `X-Mirror-Token` 读 `<本机凭据文件>`，body `{"text": ...}`，回 `{"ok":true}` 才算发出）。他回一句再派。
- 屏幕只有 320×170：汇报只写结论和下一步，不列步骤不贴命令。
- 界面改造的硬口径（主人定的）：① 没文字输入的界面（菜单/列表/选项/结果页）方向键直接上下左右选，不用 FN 不用组合键；只有真正的文本输入框才保留 FN 层，失焦立刻收回。② 录音时长按分:秒显示，能超过 60 秒（3 分钟、5 分钟都行），不做固定短上限。③ 会停留很久的常驻页（信息屏各页、占卜/起卦页）角落必须放 WiFi、电量、时间，小字贴角、不抢主内容；设置这类短暂页不用加。状态取系统真实值（离线/无 WiFi 要有区别显示），不许画假值；各页共用一个绘制函数。

## 代码与通路地图
- 源码仓：GitHub `lacang/PROJ-2026-116`，主文件 `zero.py`（设备 UI/语音拼接）、`speech.py`（服务端语音工作进程）、`gateway.py`（服务端强制命令入口）。**没有单一「当前源码」路径**：`/opt/data/tianshu-116` 可能停在旧版（0.4.8）；活跃开发在 `/opt/data/tianshu-116-work/worktrees/<分支>`（`feat_ui-0.4.16`、`dsh_qintian` 等）。动手前先对齐版本，见「已查实的坑」。
- 设备：`ssh zero`（`admin@100.92.67.38`，key `<本机凭据文件>/id_zero`）。安装包 `tianshu-zero-next`；主程序 `/usr/bin/tianshu-next`，辅助模块 `/usr/lib/tianshu-next/`（`ui.py`、`console43.py`、`pinyin.py`），配置 `~/.config/tianshu-next/`（`threads.json` 是会话历史）。
- 服务端：宿主机 `ssh -i <SSH私钥路径> root@<服务器IP>`，代码在 `/opt/tianshu/`。设备用 `tianshu@100.85.55.62` 的 SSH 强制命令进来，实际执行 `sudo -n /usr/bin/python3 -I /opt/tianshu/gateway.py`（`gateway.py` 本身不可执行，要测就得照这个命令行跑）。
- 语音进程用 `/opt/c152-bridge/.venv/bin/python -I /opt/tianshu/speech.py`，豆包封装在 `/opt/c152-bridge/c152_bridge/doubao_voice.py`（`DoubaoDuplex`）。语音一类的 rpc 有 `/run/tianshu-speech.lock` 串行锁，等 2.5 秒拿不到就回「服务正忙」。
- 后台 DSH 任务卡会直接改 `/opt/tianshu`（看 `ls -lt /opt/tianshu` 的 mtime 和 `ps aux | grep 'dsh headless'`）。测线上进程前先看一眼有没有人在改，避免把别人的中间态当结论。

## 语音实时对话纪律（最高优先级）
- 语音轮里**禁止先调工具再开口**：先出声，不沉默超过 2 秒；不许「嗯 / 我去查」之后就调工具没影。
- 每句话都要有内容：要么答，要么接话继续聊。要查的当场说「我去查，大概几分钟，你先说别的」，然后不影响对话。
- 语音轮里任何工具、后台、派活一律异步：说了就丢后台，不占语音输出；查完用一句「查到了，是」插回来，不等工具跑完才说话。
- 超过 10 秒的活不留在语音轮里等；能并的工具调用并一次，能免的查证直接免。
- 主人插话、改口径、骂人时先接话，工具全往后排；不许拿「正在查」当不说话的理由。问「听见没有 / 在不在」先答在。
- 主人要「ChatGPT 语音那种边聊边查」的体感：先答一句人话，再后台查，回来补一句结论。

## 读主人在 Zero 上说了什么（「我刚在 Zero 上跟你说的」）
- 主语是「Zero 上面发的」= 去读设备 `~/.config/tianshu-next/threads.json`（`ssh zero`），不是 `session_search`、不是微信历史。
- 结构：顶层 threads 列表，每条有名字、`agent` 字段（`hermes` 是主对话线程，空的是快速/无 agent 会话）、`turns`（role/content）。**语音没发出去的草稿另存在草稿字段里，不在 turns 中**——只抽 turns 会漏掉他最新说的那条，必须连草稿一起抽。
- 用 python 拉下来按线程抽全部 user 消息（rsync/scp 到 scratch 再解析，别在设备上跑粗 grep），把长语音里逐句的抱怨整理成编号清单再发回微信让他确认；他骂「你他妈去读一下」时先给一句「在读」再发清单。
- 同一份文件里的抱怨就是后续任务卡的原始需求：整理清单时顺手把每条标成 语音交互 / 界面 / 派单规矩 三类，派卡直接照着抄。

## 语音链路排障法（先量再改）
1. `ssh zero` 看实装版本：`dpkg -l | grep tianshu`，读 `/usr/bin/tianshu-next` 的 `speak()` / `tts_parts` / `tts_batches`，确认走的是哪条 op（老版 `tts`，新版 `tts_stream`）。
2. 直接拿主人在抱怨的那条消息当测试文本：设备 `~/.config/tianshu-next/threads.json` 里的 turns，写个小脚本 pull 到 `/tmp/long_msgs.json`。
3. 在宿主机按设备同样的切分函数跑 `tts_stream`，按 `bytes/48000` 换音频秒数计时长；单段跑一遍、整批跑一遍、边界探针跑一遍（见 `references/voice-chain-repro.md`）。
4. 报错只给泛化文案（设备侧「朗读失败 · F4 重试」/服务端 `emit(error=...)`），要看真错误必须直接调 `speech.py` 里的 `stream_tts` 等价逻辑，把异常原样打出来。

## 已查实的坑
- **改之前先对齐版本**：拿设备 `/usr/bin/tianshu-next` 的字节数 / md5 / 内嵌版本号（`grep -o '0\.[0-9]*\.[0-9]*'`、`dpkg -l | grep tianshu`）跟本地比对，`ls -lt /opt/data/tianshu-116-work/worktrees` 取 mtime 最新、`zero.py` 字节数一致的那棵，只改它。旧树里查到的缺陷（`text[:240]`、非流式 `tts`）设备上可能早就修过了——先 grep 设备的二进制确认现状再下结论，别把旧树当现状；万一改错树立刻 `git checkout -- <file>` 收回，别把旧树的小修补留成噪音。
- 老版路径 `speech.py` 里 `op == "tts"` 有 `text[:240]` 硬切；新版走 `tts_stream`（0.4.16 的 `zero.py` 已有 `tts_parts`/`tts_batches`，先短句后 120 字、按批发 `tts_stream`）。查的是哪条路先确定，另一条路上的截断不算数。
- 主人催「太慢了」时先一句短话认下、给下一步（≤1 分钟），再继续查；长沉默查证比答案晚到更招骂。
- 豆包实时语音单个会话累计合成约 60 秒音频后必报 `55000000`（phase=tts_submission），之后这次会话的剩余文本全丢。不是账号额度、不是单条文本长度、不是响应条数上限：单条 500 字一样在 ~70 秒时报错；16 段短句（累计 29 秒）全过；报错后新开会话立刻能接着读。所以把长回复切成小段（`tts_parts`）解决不了，必须**按累计音频时长（~45 秒留余量）轮换 Doubao 会话**，并把 55000000 当可重试（重连继续读而不是终止）。
- 设备 `speak()` 是一条常开的 `aplay` 管道把多批音频串起来读，轮换会话时不要关 aplay，听感才不断。
- 设备 ssh 登录会打印一行「SSH may not work until a valid user has been set up」，是 banner，不是失败。设备登录也可用 askpass：`SSH_ASKPASS=/opt/data/cache/scratch/ap_zero.sh SSH_ASKPASS_REQUIRE=force setsid -w ssh admin@100.92.67.38 ...`。
- 测长语音要在宿主机跑（设备只管播放），别把测试塞进主会话前台。
