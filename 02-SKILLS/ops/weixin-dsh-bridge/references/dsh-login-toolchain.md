# 给 DSH 子代理接登录态工具链

给大肥鱼（DSH）加一条带登录态的采集/抓取能力时按这个顺序做。核心原则：**先查它自己有没有工具，再决定要不要接；能配置覆盖就不改代码；配好不算通，真读到数据才算通。**

## 步骤

1. **先查 agent 自带工具，别拿通用抓取下结论。**
   看 `<本机凭据文件>/plugins/<plugin>/tools/commands/`，有没有现成的 `<平台>.mjs`。通用 `web fetch` 在动态站点只返回空壳页，说明该抓取器不行，不等于 agent 没有专用工具。凭空壳页宣布「它读不了」是最常见误判。

2. **找配置的覆盖字段，不改 JS 主代码。**
   读 `tools/lib/paths.mjs` 和工具入口头部，grep 配置文件名（`feiyu.config.json`），确认 `python` / `script` / `cookie` 这类字段是否可覆盖。写死在 JS 里的 Windows 路径优先用配置字段挡掉——主代码一升级，手改的部分全丢。只有 Python 底层脚本里的常量没法配置时，才做最小 env override，并保留原值兜底：
   ```python
   LOCAL_CHROME_PATH = os.environ.get("ENV_NAME") or "<原 Windows 路径>"
   ```
   改完 `py_compile` 验语法。

3. **依赖用系统 Python 装，别用 agent venv 的 python。**
   venv 的 `python3` 常没有 pip；用 `/usr/local/bin/python3`。PyPI 直连超时就换镜像：
   ```bash
   /usr/local/bin/python3 -m pip install -i https://pypi.tuna.tsinghua.edu.cn/simple patchright
   /usr/local/bin/python3 -c 'import patchright; print("OK")'
   ```
   把该解释器路径填进覆盖字段的 `python`。这是安装修复，不是「此工具不可用」的结论。

4. **Chrome 路径用 env 注入，并写进所有启动脚本。**
   Linux 上另装 Chrome，把 `export ENV_NAME=<Chrome 路径>` 加进 `feiyu-start.sh`、web start、相关 `start_dsh.sh` **全部**启动脚本。只手动注入一次，重启后能力会静默消失。没有该 env 行的脚本要单独找锚点插入，别假设每个脚本结构一样。

5. **cookie：只给目标域、归一化、600 权限。**
   - 从浏览器导出的整份 cookie 里**只保留目标域**，其它服务的会话（邮箱、支付）一律不给，缩小凭据暴露面。
   - 新版 Chrome 导出的 `partitionKey` 可能是对象，patchright 只认字符串；把它归一化（`pk.get("topLevelSite", "") or ""`），否则整次采集会在加载 cookie 阶段崩掉。
   - 目标文件 `chmod 600`；绝不打印 cookie 值，绝不写进 git、日志、报告或聊天。

6. **用真实只读命令验证，不看「配置写好了」。**
   `dsh headless` 跑一次真实只读采集（如 `douyin feed`），要看到条数、作者、文案、互动数字才算通。配置字段全在、语法也过，功能仍可能是死的——路径错了、cookie 格式不对都会这样。

7. **安全闸门跟着一起配。**
   写操作（评论 / 私信 / 回复 / 删除）保持工具自带的 `dryRun=true`，并在行为程序（AGENTS.md）里明令不得加 `--go`。给登录态等于给了账号写入能力，不能只靠工具的默认开关，规则层要再压一道。

## 坑（generalizable rule + why）

- **先查工具目录再判有无能力** —— 通用抓取器返回空壳只证明那个抓取器不行，不证明 agent 没有专用工具。
- **配置能覆盖就别改 JS 主代码** —— 主代码升级会把手改的部分整段冲掉。
- **env 写进所有启动脚本** —— 手动注入只对本次命令有效，重启后能力静默失效，排查时极难想到。
- **只给目标域 cookie** —— 整份浏览器 cookie 里还有支付、邮箱等会话，全给等于把整个账号交出去。
- **新格式 `partitionKey` 归一化成字符串** —— patchright 不接受对象，加载阶段就会崩，表现为「什么都没读到」而非报错。
- **验收认真实读取的结果** —— 配置存在不等于能力可用，文件落盘不等于链路通。
- **改前备份每个被改的文件** —— 能力接坏了要能按文件逐个回滚，不要只改不备份。
