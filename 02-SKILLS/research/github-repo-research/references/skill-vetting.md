# Skill / 工具安全扫描（SkillSpector）

给「网上装来的 skill 到底安不安全」一个本地、可复核的判据，不用把 skill 内容交给任何外部模型。

## 安装与验证

装包走本机代理（pypi 直连静默超时），见主文的代理命令：

```bash
HTTPS_PROXY=http://127.0.0.1:7890 HTTP_PROXY=http://127.0.0.1:7890 ALL_PROXY=http://127.0.0.1:7890 \
  uv tool install 'skillspector @ git+https://github.com/NVIDIA/skillspector.git'
```

命令落在 `~/.local/bin/skillspector`，先 `skillspector --version` 确认。NVIDIA 官方项目，正确拼写是 SkillSpector（榜单字幕常写成 SkillSpecter）。

## 扫描命令

```bash
# 单个 skill，纯本地模式，不上传内容
skillspector scan <skill目录> --no-llm --format json --output <结果.json>
```

CLI 坑：

- **没有 `--json`**，JSON 输出参数是 `--format json`。照别的工具习惯敲 `--json` 会全部报错。
- 动手前 `skillspector scan --help` 确认当前版本的参数，版本间会变。
- **`--recursive` 不递归进子目录**：传 skills 根目录只扫顶层那几个 SKILL.md。要覆盖全库，用 `find <skills根> -name SKILL.md -printf '%h\n'` 逐个目录跑，别信一次递归就全扫了。

## 结果判读（最容易被误导的地方）

它是**启发式关键词扫描，宁可错杀**：把 `sudo`、`rm -f`、`tee -a /etc/fstab`、凭据路径／`credentials` 这类正常运维命令当危险模式。**报 CRITICAL/HIGH 不等于有问题**——先按命中的文件与行号读原文，是备份清理／挂载／systemd 改配置／凭据说明这类正规操作就判误报，不要据此删自己的 skill。反过来，报 0 也只是没命中已知模式，不等于绝对安全。

交付结论分层给：哪些 SAFE、哪些被报高危但逐行核对是误报、命中具体在哪几行。别只报一个分数。
