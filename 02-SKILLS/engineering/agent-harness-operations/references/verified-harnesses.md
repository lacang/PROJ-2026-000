# 已验证的两种 agent harness

同一台机器上都跑通过，互不冲突。都在 `<本机凭据文件>-global/bin/` 下（PATH 不自动带，用绝对路径或自己 export）。

## OpenCode（第三方，SST）

```bash
export NPM_CONFIG_PREFIX=<本机凭据文件>-global
npm i -g --allow-scripts=opencode-ai opencode-ai     # 不放行 postinstall 会得到空壳
<本机凭据文件>-global/bin/opencode --version          # 1.19.6
```

- `opencode models | grep -i <vendor>` 看它挂了哪些模型；`opencode/<model>-free` 前缀走它的 Zen 网关，不用 key、不用账号
- 非交互派活：`cd <工作目录> && opencode run "<任务>" --model opencode/<model>-free`
- 它会在工作目录里自己读文件、改、跑命令、验证，最后把结论打回来

**Zen 免费档的边界**（官方文档口径，用前复述给用户）：限时免费、上下文砍到 200K/输出 32K（付费档 1M/384K）、按 IP 限速、**该档零留存不用于训练**，但同批其他免费模型有的会留存——换模型前必须重查。接口只在 OpenCode 应用内可用，外部直调 403。

## DeepSeek Harness（官方，`@deepseek-ai/dsh`）

```bash
export NPM_CONFIG_PREFIX=<本机凭据文件>-global
npm i -g --allow-scripts=@deepseek-ai/dsh-subprocess-local,koffi,node-pty,@google/genai,protobufjs \
          @deepseek-ai/dsh                              # 671 个包，约 600 MB
```

原生模块清单必须全给，缺一个命令执行就是坏的。

- 它自己启动器：`dsh --help` 显示 `dsh [--profile] <name>`；profile 是「插件组合包 patch 层」叠加出来的运行配置，`web` / `headless` / `sdk` / `sdk-minimal` / `acp` 都是内置 profile，首次使用自动初始化到 `$DSH_HOME/profiles/<name>`
- **一次性任务用 headless**（最适合被上层 agent 调用）：

  ```bash
  export DSH_HOME=<本机凭据文件>
  set -a; . <本机凭据文件>; set +a          # 注入 DEEPSEEK_API_KEY，不要 echo 出来
  cd <工作目录> && dsh --profile headless "<任务>"
  ```

  跑完打印最终答案并退出，工作目录就是 workspace 根。日志里会先打 `[llm-deepseek-api-key] model listing ... loaded N model(s)`，N>0 说明 key 通。
- **Web 界面**：`dsh web --port 3080`，浏览器开 `127.0.0.1:3080`；探活返回 401 属正常（默认有访问控制）。实测 413 MB RSS。
- 插件管理走 `dsh plugin --profile <name> <pnpm args>`，不要手改 profile 目录里的 package.json。

## 选哪个

正经活、要走官方 API 和真模型 → dsh（官方，跟用户的 DeepSeek key 一套）。临时小事、想省 token → OpenCode 的免费档。两个可以并存，不冲突。
