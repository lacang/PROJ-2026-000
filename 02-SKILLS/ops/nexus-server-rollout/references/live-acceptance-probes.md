# 线上实测：路径表与无付费探针

## 登录与公用写法

- 基址 `https://<服务器IP>:8082/nexus/`，`httpx.Client(base_url=..., trust_env=False, verify=True, follow_redirects=False)`。
- `POST api/login {"password": <读 <本机凭据文件>>}` → `{ok, secure, csrf}`；之后写操作带 `x-nexus-csrf: <csrf>`，Cookie 自动。结尾 `POST api/logout` 带 csrf 释放会话。
- 所有读接口未登录都应 401，登录后 `cache-control: no-store`（shared-capabilities 是 `private, no-store`）。

## 精确路径（容易写错的）

| 用途 | 路径 |
| --- | --- |
| 三站登记 | `mobile-sites.json`（根路径，不是 /api/nexus/） |
| 版本 | `api/version`（登录后；未登录 401） |
| 通知策略 | `api/nexus/notification-policy`（GET/PUT） |
| Dot | `api/dot/status`、`api/dot/memory`、`api/dot/briefing` |
| 会话列表 | `api/agents/hermes/sessions`、`api/agents/dsh/sessions`（各回 60 条） |
| 附件列表 | `api/agents/{agent}/sessions/{sid}/attachments`（真实 sid；未登录 401） |
| 附件穿越 | `api/agents/{agent}/sessions/{sid}/attachments/..%2f..%2fetc%2fpasswd/download` → 404 |
| DSH 历史页 | `api/agents/dsh/sessions/{sid}/history-page?after=0&limit=5`（必须真实 sid，假 id 会打到上游回 502 `history_unavailable`） |
| 语音能力 | `api/nexus/speech`（configured/resource） |
| 工具/技能 | `api/nexus/tools` |
| 共享授权 | `api/nexus/shared-capabilities`（items 211、tool_policy=read_only_fixed_arguments）、`shared-connectors`、`shared-audit` |

## 通知策略 CAS

- GET 返回 `enabled/timezone/start/end/minimum_priority/exceptions` + `error/compare_and_swap`。
- 只取那 6 个字段组成 `cur`；`stale = dict(cur); stale["enabled"] = not cur["enabled"]`；PUT `{**cur, "expected_policy": stale}` → 409。
- PUT `{"enabled": "yes"}` → 400，且再 GET 确认策略未变。
- `expected_policy` 是完整合法策略对象，不是哈希；把 GET 原样多带 error/compare_and_swap 会被 validate 判 400（看起来像 CAS 失败，其实是多余键）。

## 共享连接器与自动共享协议 v3

授权文件 `prototype/.state/shared_capability_grants.json`（0600）字段：`github_repos`、`mcp_tools`、`trusted_skills`、`auto_context_ids`。只放精确只读条目（`read_only:true` + 固定 `arguments` + `env_keys` 引用），不批量开能力。

- GitHub 连接器：`github_repos:["lacang/nexus"]`；服务环境（`nexus-runtime.env`，600）必须另有 `GITHUB_TOKEN`（值复用 `<本机凭据文件>`），否则运行期取不到凭据，体检里 `github_credential_present False`。
- stdio MCP：`{server:"basic_memory", tool:"bm_man", read_only:true, transport:"stdio", command:"/opt/data/apps/bm-venv/bin/bm", argv:["mcp"], arguments:{}, env_keys:[]}` 实测可跑（它自带的 README 工具，只读）。`bm_list` 必填 `project`、`bm_search` 也要项目配置，最小 env（无 HOME）下失败，属契约不匹配，别放进 grants。
- 技能：`trusted_skills:[{name:"hermes-ops/nexus-flow", sha256:"<SKILL.md 的 sha256>"}]`，name 是相对 skills 目录的路径。
- 自动资料：`auto_context_ids` 取 `GET api/nexus/shared-capabilities` 返回的 `memory:<64hex>` / `project:<64hex>` / `skill:<64hex>`，**原样完整拷**。打印时截断过（如 `[:40]`）再写回去，v3 的正则匹配不上，那条资料会静默不进上下文。

实测顺序：

1. `GH_TOKEN=$(cat <本机凭据文件>) python prototype/connector_readiness.py --state-dir <state>` → `grant_state valid`、`github_repos`/`mcp_tools` 计数、`github_credential_present True`。
2. 单连接器：`POST api/nexus/shared-connectors/test` `{id, confirmed:true, expected_revision}` → `verified_read`。
3. 跨模型 v3 实测：`POST api/chat/sessions {title, provider, model}` 建两个**不同 provider** 的会话（发之前先确认该模型能答，别拿 upstream 挂了的线路）；再 `POST api/chat/sessions/{sid}/messages` 带
   `shared_scope {scope_version:3, confirmed:true, provider, model, base_url, confirmed_at, nonce, ids:[], connector_revisions:{}, local_items:[]}`，问题写成必须读工具才答得出的（如「lacang/nexus 最近一条提交的 hash 和标题」）。看 SSE 里工具被真正调起（如 `GitHub · lacang/nexus`、`basic_memory · bm_man`）且回答引用了工具读到的具体值，才算接通。
4. 回执：`GET api/nexus/shared-connectors` 看每条 `status=verified_read`、`model_success_count` 有增长、`last_used_at` 更新；`GET api/nexus/shared-audit` 条数与 `.state/shared_capability_audit.jsonl` 对应。
5. `shared-capabilities` 返回 `automatic_scope_version:3`、体检全绿，都只是前置条件不是接通证据——必须有两次真实模型调用 + 连接器计数增长。

## 快聊停止回执（不花钱）

1. `GET api/providers` 取一个真实 provider id（如 deepseek）。
2. `POST api/chat/sessions {"title":"verify-temp","provider":pid}` 带 csrf → sid。
3. `GET api/chat/sessions/{sid}/turn-status?request_id=<uuid4>` → 200 `gateway_state=unknown, dispatched=null, terminal=false, provider_billing_confirmed=false`。
4. `POST api/chat/sessions/{sid}/stop {"request_id":<同uuid>}` → 200 `gateway_state=not_dispatched, dispatched=false, terminal=true, ok=true, provider_billing_confirmed=false`。
5. `POST .../stop {"request_id":"bad"}` → 400。
6. `POST .../messages` 带 `voice_chat_only:true` 分别加 `shared_scope`/`system`/`max_tokens:900`/非布尔 → 全 400（在任何共享解析或上游调用前拒）。
7. `DELETE api/chat/sessions/{sid}` 带 csrf → 200。
8. 不发送普通消息给真实模型（会产生计费调用）。语音纯聊、后台任务独立请求 ID 的完整行为由本地假上游单测覆盖：`python -m unittest tests/test_providers_api.py tests/test_hermes_stop_receipt_race.py tests/test_stop_outcome.py tests/test_voice_background.py tests/test_provider_capability_gate.py tests/test_mobile_sites_contract.py tests/test_voice_revised_reply.py tests/test_voice_route_isolation.py tests/test_mobile_directory_reconnect.py`（venv 无 pytest；先 unset NEXUS_STATE_DIR）。

## 语音真合成

- `POST api/nexus/speech {"text":"测试","speaker":"multi_female_tuanzi_v3_uranus_bigtts"}` → 200 `audio/mpeg`，内容以 `\xff\xf3` 或 `ID3` 开头，几 KB。只在已开通账号上做这一句，不批量、不试新音色。

## 原生工作台 / 设备 / Portfolio（只读实测）

- 统一工作台前缀 `api/workbench/v1`，全部未登录 401：`agents`、`devices`、`agents/{agent}/sessions`、`sessions/{sid}/messages|state|turn-status|approvals`（agent 取 hermes / dsh / dsh-mac / codex / super-agent）。`agents` 里每个代理有 `status/status_known/source/capabilities`；`super-agent` 应为 `status=unknown, source=not configured`，会话列表 409。
- 正常但非 200 的语义（不是故障，别当失败）：未知 `request_id` 的 `turn-status` 回 404「未找到对应的运行/没有本次请求回执」；`POST .../approvals/{aid}` 一律 409「尚无已验证原代理审批提交能力；不得代为批准或切换沙箱」；dsh-mac 的 `messages` 409「Mac 桥当前未提供会话历史」，`state` 不带 `task_id` 回 `events:[] complete:false`，`approvals` 409；`approval_submit/approval_delegate/full_access/custom_config` 能力均 false 才算对。
- 设备：`api/devices` 回 `devices` 列表，每项 `id/name/online/status/type/source`；server/mac 应 online=true，mitv/zero/c152 无设备专属心跳时为 `online:null status:unknown`，p4x 未登记为 `unavailable`。`workbench/v1/devices` 只是代理关联，`status=unknown` 不代表硬件离线。
- Portfolio：`api/portfolio/v1/snapshot`（200、version=1、projects 数、partial、sources.paperclip）与 `stream`（SSE snapshot/heartbeat，带 `Last-Event-ID` 也不能错），未登录 401。`sources.paperclip.state=disabled` 表示未配 `NEXUS_PC_*` 且本机无 3100 服务，是未授权不是故障。

## 三站分别取证

- 云端 DSH：无 Cookie `GET /dsh/` 200 中文登录页；错口令 POST `/dsh-login/` 401；对的口令（`<本机凭据文件>`，`curl --data-urlencode password@file` 别落 shell 历史）303 + Set-Cookie；带 Cookie `GET /dsh/` 200 `<title>DeepSeek Harness`。
- Hermes：`GET /hermes/` 302 `location: /hermes/login?next=%2Fhermes%2F`，登录页 200。
- Mac DSH：先看 `mobile-sites.json` 里实际登记的 mac 地址（可能是 8082 上的 `/mac/` 登录桥，也可能是 tailscale funnel 域名，以登记值为准）。必须带浏览器 Accept：`curl -sk -H "Accept: text/html,application/xhtml+xml" <mac地址>`；8082 代理下应 200 中文「Mac DSH 登录」页，直连 funnel 应 302 到 `/mobile-access/login`；登录页带 Accept 200 HTML。无 Accept 得 401 JSON `{"error":"authentication_failed"}`，Host 不对得 403 JSON `{"error":"forbidden"}`，都是原站正常鉴权不是故障。Mac 侧看 `/Applications/Tailscale.app/Contents/MacOS/Tailscale funnel status`（应 `/ proxy http://127.0.0.1:3444`）、`~/.dsh/mobile-access/setup.json`、`~/.dsh/mobile-access/logs/dsh-mobile.log`。
