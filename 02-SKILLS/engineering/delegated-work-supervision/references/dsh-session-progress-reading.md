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

## 递进：从「只读盯」到「让它接着弄」

用户先说「你盯着他，不要接手」，后又说「让 Deepseek 接着弄」——**后一条覆盖前一条**。改口后通过 GUI 把指令送进输入框（方法见 `mac-gui-remote-control` 的「往输入框送文字」）。递完话后确认三件套：输入框清空 + 新用户气泡 + 「深度求索中」状态；再盯会话 mtime 是否重新开始走。
