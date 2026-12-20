# 读 DSH 桌面会话日志判断它在不在干活

## 何时用

用户问「他那边进度怎么样」「现在 dsh 在干嘛」「它是不是停了」。不要只靠进程 CPU 和窗口标题猜——直接读 DSH 落在 Mac 本地的会话文件，那里有每一步的真实事件和它自己的判断。

## 会话文件在哪、怎么解

- 路径形如 `~/.dsh/sessions/<slug>/<session-id>/session.v4.jsonl.zstd`，zstd 压缩的 JSONL。**可能有多个会话，按 mtime 取最新的那个**，别读错成历史会话。
- Mac 上没有 `zstd` 命令行，也没有 zstandard 模块时：`python3 -m pip install --quiet --user zstandard`。
- 解压 + 逐行解析（ssh mac 上跑）：

```python
import glob, os, json, time
import zstandard as zstd
files = glob.glob(os.path.expanduser("~/.dsh/sessions/*/*/session.v4.jsonl.zstd"))
f = max(files, key=os.path.getmtime)   # 取最新会话
data = zstd.ZstdDecompressor().stream_reader(open(f, "rb")).read().decode("utf-8", "replace")
lines = data.splitlines()
for ln in lines[-80:]:
    try: d = json.loads(ln)
    except Exception: continue
    t = d.get("type", ""); da = d.get("data") or {}
    # 关键事件：turn/start、turn/end、assistant/message、tool/call、tool/result
    # da 里通常有 turn / step；assistant/message 正文在 da.message.content
    print(t, da.get("turn"), da.get("step"))
```

- 另有一个会话索引 `~/.dsh/storages/session_projcache/sessions/<session-id>.json`，含 `turnBoundary`，可用来定位轮次边界。

## 取回最初立项原文（用户给 DSH 的第一句话）

用户说「你去读一下最初那个立项说明，我给 DSH 的第一句话」时，仓里的项目书可能是整理重排过的版本，原文在会话里：

- 本机路径 `<本机凭据文件>/sessions/--root--/<session-id>/session.v4.jsonl.zstd`（在 Mac 上是 `~/.dsh/...`）；`<session-id>` 从 `~/.dsh/storages/session_projcache/sessions/<id>.json` 的 mtime 对出来，别拿错会话。
- 容器里没有 `zstd` 命令行、也没装 `zstandard` 模块时，Hermes 自己的 Python 3.14 带标准库：`from compression import zstd; data = zstd.decompress(open(p,'rb').read()).decode('utf-8','replace')`。第一行是文件头，之后每行一个事件。
- 正文在 `type == 'user/message'` 的事件里，文本是 `data['content']` 里各块的 `text` 拼起来。**按顺序把前几条都打头 200 字看一眼再定哪条是立项书**——第一条 `user/message` 可能是会话包装或系统注入，真正的立项书常是第二条（本项目里是 6544 字那份《立项书 V1.0》，含「阶段一：个人史料基础设施」「首期验收标准」）。
- 解出来先落 `/opt/data/cache/scratch/orig_first_msg.txt`，再按章节号（第十二/十三/2.6 这类）逐段和交接包对照，偏离写进裁定文档要带章节号。

## 判断「在跑 / 停了」的多路证据，缺一不可

1. **会话 mtime**：`stat -f "%Sm" -t "%H:%M:%S" <session.v4.jsonl.zstd>` 对 `date +%H:%M:%S`。mtime 停在几十分钟前 = 没在写。
2. **末尾事件类型**：最后是不是 `turn/end`。有 `turn/end` 且 mtime 不前进 = 这轮正常收工，**不是卡住、也不是在跑**。
3. **进程 CPU**：`ps -p <pid> -o pid,etime,%cpu,comm`。长期 0.0% 印证空闲。
4. **GUI 状态**：截图看输入框是否为空、有无「深度求索中」或停止按钮（见 `mac-gui-remote-control`）。
5. **它自己的话**：末尾 `assistant/message` 常直接写明卡在哪（磁盘不足、点不动按钮、等用户操作）。这是最准的一句话结论。

## 坑

- **别把「后台任务数」当成「正在思考」**：DSH 顶部显示「N 个后台任务」是会话统计，不代表当前在生成；要看 Input 框、停止按钮、对话区状态行。
- **日志文件可能只有几行、写好几小时没动**：例如某个补导脚本的 `/tmp/*_import.log` 停在磁盘保护行（`low disk ... waiting`），那说明脚本早就停了，不是「在跑」。要读日志最后一行 + mtime，不要只看它存在。
- **用户说「导到某月某号了」要对得上现场证据**：照片类任务的编号（如 `R002xxxx`）和拍摄日期不是一回事。先查库里日期范围、再查会话里它实际处理的编号，对不上就如实说「对不上我查到的东西」，别顺着用户的话编一个进度。
- **读取全程只读**：`sqlite3 "file:<db>?mode=ro"`、解压日志只读。用户在 monitor 场景常说「只盯不接手」，此时绝不写照片库、不改脚本、不指挥 DSH；直到用户明确改口「让它接着弄」才通过 GUI 递话。

## 服务器侧（<本机凭据文件>）补充：判一次会话/蜂群任务跑完没

- 会话目录 `<本机凭据文件>/sessions/<slug>/<session-id>/session.v4.jsonl.zstd`，slug 是 cwd 路径变体（`--opt-data--`、`--root--`）；按 mtime 找最近改动的那个目录。解压优先用 Hermes 的 python 3.14 标准库 `from compression import zstd`，或 `/usr/local/bin/python3`（已挂 Hermes venv，带 `zstandard`）。
- 判「跑完没」看最后一条事件：末行 `turn/end` 且 `data.reason.kind == "completed"` = 这轮正常收工，mtime 停在此后就是没在跑；末尾还停在 `step/start` 或在写 `assistant/message` 才是真在跑。
- 判「是不是用了蜂群」：聚合事件 `type == "tool/call"` 的 `data.name` 计数——出现 `agent_teams_create` / `agent_teams_status` / `subagent` / `list_agents` / `wait_agent` / `send_message` 才是蜂群；只有 `bash`/`edit` 那是一个个串着干。同名工具包在 `@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-agent-team`。
- 用户说「我今天拿蜂群跑了一个，现在应该也在跑吧」——先查最新会话的末事件与 mtime 再答，不要把「应该」当事实；跑完了就说跑完以及结论（哪一步收尾、多少门禁绿）。
- **用户说「我刚发给 DSH 那条，好像截断了」**：找那次派单的会话（mtime 最近的几个里，首条 `user/message` 是口语长句的那个），把 `data.content` 拼出全文，报字数和结尾。语音转写会把词拆错（Cardputer 写成 Carpaccio、审计写成「审。G」），**错词不等于截断**；全文在、结尾有收束就不算截，如实说「收到全文，只是转写错词」。
- 没 `zstd` 命令行、python 也没 `zstandard` 时，Node（v26）也自带：`require('zlib').zstdDecompressSync(fs.readFileSync(p)).toString('utf8')`，一行解压。
- **看哪些会话是语音来的**：多个会话 mtime 相近、首条 `user/message` 是同一段口语长句，就是那次派单的多个子会话/重试；别把重复派单当成任务又跑了一遍。

## 递进：从「只读盯」到「让它接着弄」

用户先说「你盯着他，不要接手」，后又说「让 Deepseek 接着弄」——**后一条覆盖前一条**。改口后通过 GUI 把指令送进输入框（方法见 `mac-gui-remote-control` 的「往输入框送文字」）。递完话后确认三件套：输入框清空 + 新用户气泡 + 「深度求索中」状态；再盯会话 mtime 是否重新开始走。
