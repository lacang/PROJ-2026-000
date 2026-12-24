---
name: mac-dsh-plugin-row-disable
description: "Mac DSH 插件行禁用与排查"
---

# Mac DSH 插件行级开关与发热排查

## 何时用
Mac 上的 DeepSeek Harness（DSH）桌面 app 因插件特效发热、风扇响，或需要关掉某个插件但不想卸载包。

## 关键路径
- 配置根：`~/.dsh/profiles/desktop/`
- 用户补丁层：`cordis.patch.yml`，应用在所有 bundle 层之后
- 已装插件与禁用记录：`~/.dsh/profiles/desktop/.dsh-market/state.json` 的 `installTimes`、`disabled`
- 插件目录：`~/.dsh/profiles/desktop/node_modules/`
- Electron 用户数据：`~/Library/Application Support/@deepseek-ai/dsh-desktop/`
- 增装/升级插件（CLI 在 app 包里、node 在 `~/.dsh/dsh-runtimes/.../dependencies/`）见 `agent-harness-operations` 技能的 DSH 插件安装参考页。

## 定位特效
1. 先跑 `timeout 12 ssh -o ConnectTimeout=8 mac 'echo MAC_OK'` 确认隧道。
2. `ps aux | grep -iE "deepseek|harness"` 看 Renderer 与 GPU 进程的 CPU 和累计 TIME。Renderer 持续高占用说明渲染特效在吃资源。
3. 插件的 `package.json` description 与 `README.zh.md` 常直接写明「停用本行即回到原生外观」，先读再动手，不要瞎编配置项名。
4. 行 id 来自主包 `cordis.patch.yml` 的 `- insert:` 列表，不在用户 patch 里。

## 关行
1. 先备份：`cp cordis.patch.yml cordis.patch.yml.bak-<主题>-YYYYMMDD`。
2. 在用户 patch 末尾追加两行：`- id: <行 id>` 下一行两个空格缩进 `disabled: true`。这是 dshmarket 官方热禁用格式，HMR 约 1 秒生效，重启后也持久。
3. 只关最相关的那一行，不要顺手卸载整个包。壁纸引擎这类包还有别的用户可见功能，最小改动优先。

## 重启与验证
- 优雅重启：对主进程 `kill -TERM`，确认旧进程全退，再 `/usr/bin/open -a "DeepSeek Harness"`。
- 验证 CPU 必须看累计 TIME 在固定窗口的差值。`ps` 的 `%CPU` 是进程生命周期平均值，刚重启后不可信。
- 复查 patch 行在位、备份文件存在，再写报告。

## 坑
- ssh 到 mac 是非交互 zsh，`/usr/bin` 可能不在 PATH，`curl`、`head` 会 command not found。用绝对路径或 `python3` 做 HTTP 探测。
- DSH web 接口根路径返回 401，token 在启动日志里。不要为了诊断去回显凭据。
- `shutil.copy2` 做备份保留原 mtime，备份文件时间显示为原文件修改时间属正常。
- 用户要求不瞎编配置项名时，先从 `dshmarket/lib/types/patch.d.ts` 或 README 找到官方写法再改。
