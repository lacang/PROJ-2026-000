---
name: tencent-tokenhub-usage
category: ops
description: "Use when calling Tencent TokenHub (hy4/hunyuan) models."
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [TokenHub, 腾讯云, 混元, hy4, hunyuan, LLM, API]
    related_skills: [volcengine-ark-usage, hermes-runtime-diagnostics]
---

# 腾讯云 TokenHub：取 Key、挑模型、探活、算成本

## When to Use

- 用户要把腾讯混元（hy4 / hy4-flash / hy3 / hunyuan 系）或 TokenHub 上的第三方模型（kimi、glm、deepseek、minimax、mimo、step、hy-mt2）接进 Hermes 或自己的程序
- 用户问“我开通了哪些模型、哪些能真用”
- 要按 usage 算一单真实成本
- 出现 401002 / 401007 / 502xxx，需要判断是谁的问题

## 1. 端点与站点（第一件事，填错就 401002）

| 站点 | base_url |
|---|---|
| 国内（广州） | `https://tokenhub.tencentmaas.com/v1` |
| 国际（新加坡） | `https://tokenhub-intl.tencentmaas.com/v1` |

- **两个站点的 Key 互不通用**，报 `401002` 先查是不是打在另一个站上，不要去查额度。
- 老地址 `api.hunyuan.cloud.tencent.com/v1` 还在跑但正在迁往 TokenHub，新接入一律用上表，别照抄旧教程。
- 协议是 OpenAI 兼容：`/chat/completions`、`/models` 直接可用，SDK 里填 base_url + key 即可。

## 2. 入口：注册、生成 Key、付钱

1. **注册**：`cloud.tencent.com`，微信/QQ 登录后必须做实名认证（个人走微信/支付宝人脸核身），不实名开不了 API。
2. **生成 Key**：`console.cloud.tencent.com/tokenhub` → API Key 管理 → 创建。创建时可设日/月/总额度上限、IP 白名单、只允许调哪几个模型；**Key 只在创建时显示一次**，单主账号上限 50 个。
3. **付钱**：按量付费在费用中心 `console.cloud.tencent.com/expense/overview`（先充值后扣）；包月更便宜走 Token Plan `cloud.tencent.com/act/pro/tokenplan`。
4. **免费额度**：新用户每个语言模型送 100 万 token、一年有效，**首次调用自动到账**，不需要领。先用它跑通，别急着充值。

## 3. Key 落地：写文件、不回声

```bash
umask 077; printf '%s' '<KEY>' > <本机凭据文件> && chmod 600 <本机凭据文件>
```

- 用户会把 Key 直接贴进聊天。**收到就写进 600 文件，回复里只说“已写入 <路径>”，不要回显 Key**，也不要把它当命令行参数（会进 shell history 与进程列表）——脚本统一从文件读。
- 给固件写死的是设备令牌，不是这类模型 Key（见 `m5stack-firmware`）。

## 4. 探活：/models 列出来的不等于开通了

`GET /models` 返回的是平台模型目录（实测 138 个，含 3D、声音克隆、数字人），**不代表账号能用**。唯一判据是发一次真请求：

```bash
python3 scripts/probe_models.py --key-file <本机凭据文件> --only hy4,kimi,glm,deepseek
```

脚本逐个发 `max_tokens=8` 的最小请求，按返回码分类，并汇总 reasoning 占比。结论按三类报给用户：能跑 / 没额度 / 腾讯侧故障。

## 5. 错误码归责

| 码 | 含义 | 怎么办 |
|---|---|---|
| 401002 | Key 与站点不匹配 | 换 base_url，别查余额 |
| 401007 | 该服务无免费体验额度且未开通 | 控制台开通或充值；3D/克隆类基本是这条 |
| 400004 | 模型 ID 不存在 | `/models` 里列着也可能已下线，换同族在售名 |
| 502001 / 502003 | 上游后端不可用 | 腾讯侧问题，隔一会儿重试，别当自己配置错 |

## 6. 最大的坑：默认开深度思考

hy4 / hy3 默认开 reasoning，`usage.completion_tokens_details.reasoning_tokens` 会单列。问“1+1”也会先烧 8 个 token；给 `max_tokens=200` 时可能 187 全是思考、正文被截断。

- 接 Hermes 这类要出长回复的场景，`max_tokens` 不要压得太小，否则看起来像“模型不会说话”。
- 压成本前先看 `reasoning_tokens / completion_tokens` 占比，再决定是关思考还是调小上限——思考 token 按输出价计费。
- 判断一次调用真实成本：`非缓存输入×输入价 + cached×缓存价 + completion(含 reasoning)×输出价`。

## 7. 接进 Hermes（本机实战命令序列）

本机 config.yaml **同时存在两套模型配置**：顶部扁平的 `model.provider` / `model.base_url` / `model.default`，以及靠底部的 `providers:` 字典 + `runtime_provider` / `default_model` / `fallback_providers`。切供应商时两套都要改——只改顶部，底部的 `fallback_providers` 和 provider 默认 `model` 里还留着旧家，等于没撤干净。改完 `grep -n <旧供应商名> config.yaml` 全文扫一遍，只放过注释行。下面 `hermes config set` 主要动顶部扁平项，底部那套按实际结构补改。主力切腾讯 hy4-flash 跑通的命令序列：

```bash
hermes config set providers.tokenhub.base_url "https://tokenhub.tencentmaas.com/v1"
hermes config set providers.tokenhub.key_cmd "cat <本机凭据文件>"   # 不写明文进配置
hermes config set model.provider tokenhub
hermes config set model.default hy4-flash
hermes config unset model.base_url   # 关键！不清旧的 deepseek base_url 会盖住 provider 端点
```

- `key_cmd` 让每个 provider 从文件读 Key，避免明文落进 config。
- **必须 `unset model.base_url`**：否则顶层旧地址覆盖 provider 里的 base_url，改名也照样打去 DeepSeek。
- **模型在会话启动时锁定**：配置改完，当前会话仍是旧模型，下一条消息/新会话才生效，别没等就判断切换失败。
- 改完用 `hermes -z "只回答四个字：混元已就绪"` 起独立进程真发一次请求，不以「配置已写入」当成功。
- 换之前先备份：`cp config.yaml /opt/data/checkpoints/config.yaml.bak.$(date +%H%M%S)`，可回滚。
- **config.yaml 是受保护文件**：`patch` 工具会拒绝写它（提示改用 `hermes config` 或直接编辑）。`hermes config` 够不到底部那套结构时，写带 `assert old in s` 的 Python 文本替换脚本到 scratch、经 terminal 执行；改前备份，改后用带 yaml 的 python（`ls -d /opt/hermes/tools/python-3.14*/bin/python3 | head -1`）做 `yaml.safe_load` 校验再信。
- **大肥鱼/DSH 有三套互相独立的配置，切换前先分清用户用的入口对应哪一层**：
  1. **App 的"模型与推理"下拉列表 + 默认模型**：`<本机凭据文件>/profiles/{web,headless}/cordis.patch.yml` 里 `llm-pi-ai.config.providers.<厂商>`（`apiKeyEnv` / `api: openai-completions` / `baseURL` / `models[].id`）+ `agent-default-model.config.{provider,model}`。**只改 `feiyu.config.json` 不会让模型出现在 App 里**——用户在 App 里看不到新模型，就是改错了层。
  2. **dsh-feiyu 插件自己的 LLM 通道**：`<本机凭据文件>/feiyu.config.json` 的 `llm.base_url`/`model`/`params` + `<本机凭据文件>/feiyu-start.sh` 里 `LLM_API_KEY` 的来源文件（默认 `.hunyuan_key`）。
  3. **主 Hermes**：`/opt/data/config.yaml`（顶部扁平项 + 底部 `providers` / `fallback_providers`）。
  三者谁也不带动谁，按用户实际入口决定改哪几套。
- **cordis.patch.yml 里 key 只写环境变量名，不写值**：`apiKeyEnv: ARK_API_KEY` 之类，值在启动脚本里从 600 文件注入 `export ARK_API_KEY="$(cat <本机凭据文件>)"`。**看门狗 `dsh_web_guard.sh` 实际跑 `/opt/data/cache/start_dsh.sh`，不是 `feiyu_web_start.sh`**：两处都要注入，否则看门狗重启一次 key 就丢。
- **别手动杀 `dsh web` 再起**：它被看门狗和 Hermes gateway 守护，杀掉会被父进程用旧环境重新拉起一个 `--no-open` 实例，跟新实例抢同一个端口，表现为 health 时好时坏、key 时有时无。先 `ps -o pid,ppid,cmd` 看父链；要改配置就改启动脚本后让守护进程自己拉，或确认父链再动手。
- 每套切完都别只看文件：注入 env 后用对应通道真发一次——App 层让 `dsh web` 加载新配置后在会话里真发，插件层用插件自己的 `llm.mjs` 真发一条一次性消息（不进会话、不发平台），拿到非空回复才算生效。

价格（目录价，每百万 token）：hy4-flash 缓存命中 0.02 元 / 输入 0.5 / 输出 2；hy4 为 0.3 / 6 / 18。TokenHub 常有折扣（2026-11-30 前五折），以控制台为准。

实测坑：hy4-flash 默认开深度思考，探活时 `reasoning_tokens` 占输出约 98%，思考 token 按输出价 2 元计费——单价便宜不等于总账便宜，要同时看 reasoning 占比和缓存命中率。用户 84% 的 token 花在长对话重发，缓存命中价 0.02 元是这套场景真正的省钱点，前提是 prompt caching 真的命中。

选型建议（同等价位下）：主力对话 `hy4-flash`（1M 上下文）；翻译专活 `hy-mt2-lite`；要更强推理再上 `hy4`/`hy3`。

- **视觉另选，别用对话模型顶**：hy4-flash / hy4 / hunyuan-t1-vision 即便 `input_modalities` 含 `image`，默认 thinking 会把正文吃空或拖到 120s 超时，不适合做图片理解。要读图用专门的视觉模型（实测 `hy-vision-2.0-instruct` 稳定，走工具约 8s）；先发已知图实测「非空且答对 + 秒级」再定，别凭 `input_modalities` 下单。
