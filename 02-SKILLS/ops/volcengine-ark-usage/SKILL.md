---
name: volcengine-ark-usage
description: Use when calling Volcengine Ark (ark- keys).
---

# 火山方舟（Ark）调用要点

## 入口

key 在 `<本机凭据文件>`（600）。统一走 `/opt/data/apps/ark/ark.py`（调用 + 记账 + 额度守卫），视频另走 `seedance.py`（日限 + 条数记账）。**别裸 curl**，否则没账可查。

```bash
cd /opt/data/apps/ark
python3 ark.py image --size 1024x1536 --out /path/out.jpg "<提示词>"   # 出图，成功打印“已保存 …（6144 token）”
python3 ark.py chat "<问题>"                                        # 文本/视觉
python3 ark.py ledger                                              # 记账与额度
```

竖版人像用 `--size 1024x1536`，不传就用默认尺寸。

Base URL：`https://ark.cn-beijing.volces.com/api/v3`
- 文本/视觉：`POST /chat/completions`（图片用 `image_url` + base64 data URL）
- 出图：`POST /images/generations`
- 出视频：`POST /contents/generations/tasks`（异步），查询 `GET /contents/generations/tasks/{id}`
- 列模型：`GET /models`（返回 id、domain、能力）

## 三个报错的含义（别猜）

| 报错 | 真实原因 |
|---|---|
| `ModelNotOpen` | 控制台没点“开通” |
| `InvalidEndpointOrModel.NotFound` | 模型 id 写错——**id 带日期后缀**，如 `doubao-seedance-1-0-pro-fast-251015`，少一段就 404；或传的是 `ark-<uuid>` 接入点 ID 但这把 key 没绑定它 |
| 401/403 | key 失效或这把 key 没开该模型权限 |

**用户发来的 `ark-<uuid>` 接入点 ID 别当成万能钥匙**：它是控制台里单独绑定的推理接入点，跟"按模型 id 调用"是两条路。实测两把 key 拿它请求都 404，而同一把 key 直接传模型 id（如 `deepseek-v4-1-flash-261017`）却 200。拿到接入点 ID 先探一次；不通就改用验证过的模型 id，别在接入点上死磕。

## 探活：/models 列得出 ≠ 这把 key 调得到

`GET /models` 是账号级模型目录。同一账号下多把 key 看到的列表一样，但各自的**可调用模型白名单不同**。实测一把专用 key 能列出 48 个模型，调其中 26 个文本模型全 403，只有两个 `deepseek-v4-1-flash-*` 能通——它就是为那两个模型买的。

- 换 key 后别拿 `/models` 当能用证明，**逐个候选模型发最小请求**（`max_tokens=8`）分类：`OK` / `HTTP403`=这把 key 没开该模型权限 / `HTTP404 InvalidEndpointOrModel`=模型 id 写错。候选多时线程池并发探，几秒出结果；key 值只走文件读入 header，不进命令行。
- **只看 HTTP 200 不够，要验 `content` 非空**。有的模型（实测 glm-5-3-flash）返回 200 但 `content` 为空、正文全在 `reasoning_content` 里，切过去就是哑炮；探活时打印 content 前几十字确认真有正文再定。
- 关思考的参数名各家用各家的：Ark 上是 `thinking: {"type": "disabled"}`（不是别处的 `enable_thinking`）；有的模型不认这个参数照样吐 reasoning，只能换模型。挑到能回正文的就定下来（kimi-k3-1-pro、glm-5-2-260617 实测可用）。

## 计费（2026-11 官方价，核实过）

**报钱给用户之前先查官方「价格示例」表（元/秒或元/个），不要自己拿 usage tokens × 单价反算。** token 用量跟默认时长、帧率、分辨率一起变，口算必然偏差；我就把 2.5-flash 的 5 秒片报成 10 块（实际 4.97），因为那条测试任务默认跑的是 10 秒。

提交视频任务时**显式指定时长**（`--duration 5`）；不指定就吃默认值，一条顶两条的钱。

出图按张：Seedream-5.0-flash **0.12 元/张**（返回 usage 里的 6144 token 只是等价折算，不是按 token 结）。

出视频按 token，折算成秒更直观（720p，输入不含视频，5 秒 16:9）：

| 模型 | 元/秒 | 5 秒一条 |
|---|---|---|
| 1.0-pro-fast | 0.09 | ¥0.45 |
| 1.0-pro | 0.32 | ¥1.62 |
| 2.0-mini | 0.50 | ¥2.48 |
| 2.0-fast | 0.80 | ¥4.00 |
| 2.5-flash | 0.99 | ¥4.97 |
| 2.5 标准 | 1.51 | ¥7.56 |

1080p 只有 2.0 / 2.5 支持（¥12 / ¥18 起）。失败或审核不过不收费。

## 免费额度怎么认

开通页上**只有显示“免费推理额度 剩 X / 共 Y”的模型才免费**；没有那条的（仍显示“已开通”）一调就扣余额。视频的免费额度很小：200 万 token ≈ 8 条 5 秒片，别当无限用。

- **本账号这把 key（`<本机凭据文件>`）的免费额度绑在 `deepseek-v4-1-flash-261017` 这一个模型上**。用户明确：只有 `deepseek-v4-1-flash-261017` 走免费额度，填别的模型就扣余额——别给他推荐 `glm-5-2-260617` 之类能调但收费的。实测这把 key：261017 OK（content 正常回字），`glm-5-2-260617` 能调但收费，`kimi-k3-1-pro`/`doubao-seed-1-6-250615`/不带日期后缀的 `deepseek-v4-1-flash` 全 404。用户把 key 接进第三方客户端（Workbody）时，接口地址填 `https://ark.cn-beijing.volces.com/api/v3/chat/completions`。
- **配进 WorkBuddy/WorkBody 桌面端别直接写配置文件**：真实配置目录是 `~/.workbuddy/`（带点，不是界面文案写的 `~/workbuddy/`），但 `models.json` 由 App 用 AES-256-GCM 静态加密（`keyblob` + `at-rest` 加密层），明文 JSON 写进去会被 `readModelsFile()` 的 `catch{return[]}` 静默当成空配置，界面下拉里根本不出现。逆向 app.asar 拿到字段结构也没用——写入权在 App 自己手里。要配就走 App 的「添加模型」表单（内部 `addCustom` 会按加密格式写入）或它 daemon 的 RPC，绕不开 App 本身。接口地址 `https://ark.cn-beijing.volces.com/api/v3/chat/completions`，模型名 `deepseek-v4-1-flash-261017`，API Key 从 `<本机凭据文件>` 读（不回显）；高级项勾「工具调用」「图片输入」，「自定义协议」「OpenAI Responses API」不动。
- `deepseek-v4-1-flash-261017` 空正文坑：不传 `thinking` 参数时 content 为空、正文全在 `reasoning_content`；显式传 `thinking:{"type":"disabled"}` 或 `enabled` 都正常回 content。第三方客户端若回空正文，把「思考模式」开关勾上切一下即可。该模型 `context_window=1048576`（1M），支持图片输入（VLM）。

## 其他坑

- 人像出图：脸会跟着提示词里的人名走——年龄、皮肤状态、妆造一起搬过来，写“26岁、参考某某”能出来 38 岁的脸。去掉人名、只留骨相特征，并显式写“皮肤紧致无皱纹 / 面孔年轻饱满”；视线也要单独写（不写就默认低头）。生成后用 `vision_analyze` 先问“看起来多少岁”再定稿。完整流程见 `persona-and-character-design` 的定妆照一节。
- 运镜术语（“缓慢推近”）模型不一定认，写成画面描述（冷光从左侧进、人物占左下三分之一）更稳。
- 换模型不能接着超分，构图会变；要同构图得用同一段描述重出。
- 语音（TTS/ASR/声音复刻）**不在这套 API**，是火山语音技术另一套服务，控制台 `console.volcengine.com/speech`（不是方舟），凭据是 **App ID + Access Token**，不是方舟 API Key。
- 豆包端到端实时语音（做实时语音对讲选它，别选「实时音视频通话」——后者按通话分钟收费且功能重复）：控制台在「场景化模型 → 端到端实时语音」，名字不带「大模型/3.0/Seeduplex」字样但就是它。WebSocket `wss://openspeech.bytedance.com/api/v3/realtime/dialogue`；headers：`X-Api-Resource-Id=volc.speech.dialog`、`X-Api-App-Key=PlgvMymc7f3tQnJ6`、App ID 与 Token 走 `X-Api-App-ID` / `X-Api-Access-Key`。
- 开通陷阱：只点「试用」领免费额度——端到端实时语音 100 万 token/半年、语音合成3.0 2 万字符/半年、流式语音识别 20 小时/半年。**一点「正式开通」，免费额度立刻失效并开始扣费。** 端到端只有后付费（小时结），不支持买资源包抵扣。音色槽位/声音复刻按音色个数另收费，别顺手开。第三方软文里的「9 元/千分钟、送 1 万分钟包」与官方口径对不上，别信。

## 战略前提

AI 视频只做能力储备，不做产线（见 workspace `04_Decisions/ADR-006`）。原因：好看的 AI 视频供给过剩，瓶颈在分发不在产能。只在“拍不到的镜头”上用。
