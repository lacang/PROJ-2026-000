---
name: nexus-server-rollout
description: "天枢 Nexus 服务端发版部署与生产验收"
version: 1.0.0
author: 大骚鱼
license: 自用
metadata:
  hermes:
    tags: [ops, nexus, deployment, acceptance, rollback, sideload]
    related_skills: [isolated-parallel-deployment, nginx-service-gateway, ios-sideload-app-ops, deployment-push-safety]
---

# 天枢 Nexus 服务端发版部署与生产验收

用户甩来「天枢 Nexus Build N 全量部署与生产验收」，给私库 lacang/nexus 的冻结提交、docs/HERMES-BUILD33.md 式文档和 scripts/nexus_build*.sh 脚本时走这套。目标：真上线 + 真验收 + 可回滚 + 逐项清单，不是审计报告。

## When to Use

- 用户发来「天枢 Nexus Build N 全量部署与生产验收」或 Nexus 服务端升级/发布/回滚任务，点名私库 lacang/nexus 的冻结提交与 scripts/nexus_build*.sh。
- 要改 Nexus 的运行时配置、语音、SideStore 源或排查它上线后的问题。

## 现场（先核再动）

- 容器内生产代码 /opt/data/nexus/prototype，状态 /opt/data/nexus/prototype/.state（600，chat.db/events.db/providers.json/tts.env/mobile-sites.env/nexus.pid），发布目录 /opt/data/nexus/releases（source.json + version.json + IPA），Python /opt/hermes/.venv/bin/python。
- 服务：uvicorn 监听 0.0.0.0:3095，由 /opt/data/scripts/nexus_guard.sh 每 20 秒查 healthz 并用 prototype/run.sh 拉起。
- 对外：https://<服务器IP>:8082/nexus/（宿主 nginx stream ssl_preread 分流 8082 → 127.0.0.1:10443，LE IP 证书 nexus-ip，nexus-cert-maintain.timer 续期）；/dsh/ → 容器 3080，/hermes/ → 宿主 9119；SideStore 源 = releases/source.json。宿主 root@<服务器IP> 用 <SSH私钥路径>。
- 生产仓库 /opt/data/nexus 有自己的 git 历史和未提交改动，先看 git status/diff，别覆盖或清理。

## 标准流程

1. **取冻结提交到独立检出**（别动生产仓库）：
   ```
   cd /opt/data/cache/scratch && mkdir nexus-git && cd nexus-git && git init -q
   git remote add origin https://github.com/lacang/nexus.git
   git config credential.helper '!f() { echo username=x-access-token; echo password=$GH_TOKEN; }; f'
   git config --global url."https://github.com/".insteadOf "git@github.com:"
   GH_TOKEN=$(cat <本机凭据文件>) git -c http.version=HTTP/1.1 fetch --filter=blob:none --depth=2 origin <sha>
   git sparse-checkout init --cone && git sparse-checkout set scripts prototype docs tests tools macos
   git checkout -q FETCH_HEAD && git rev-parse HEAD HEAD^
   ```
   HEAD 必须等于点名提交、HEAD^ 等于脚本写死的父提交。
2. **备份**（切换前）：/opt/data/nexus-backup/pre-build<N>-<date>/ 下放代码 tar（不含 .git）、.state 全量拷贝、ssh 拉一份宿主 nginx conf。
3. **stage 预检**：`bash scripts/nexus_build33.sh stage` 会跑几十组单测 + 用 gh 下 CI 产物 + 验包，产出 STAGED 目录（release-receipt.json + 验过的 IPA）。放后台跑并 notify，别前台等。
4. **运行时配置**：写 /opt/data/nexus/prototype/.state/nexus-runtime.env（600），键必须在 nexus_runtime.KEYS 白名单内；旧 tts.env/mobile-sites.env 的值搬进来，路径类变量（NEXUS_STATE_DIR/RELEASES_DIR/PASS_FILE）放启动环境。跑 `nexus_runtime.py --state <state> --check` 看 configured_sources。
5. **切代码**：冻结检出 prototype/ 与 scripts/ 覆盖进生产（保留 .state），run.sh 走 nexus_runtime.py --exec；kill $(cat .state/nexus.pid)，等看守用新 run.sh 拉起，确认新 pid 的 /proc/<pid>/environ 里有 NEXUS_RUNTIME_LOADER_PROTOCOL。
6. **probe**：`export NEXUS_STATE_DIR NEXUS_PYTHON NEXUS_PASS_FILE NEXUS_RELEASES_DIR NEXUS_PUBLIC_BASE=https://<服务器IP>:8082/nexus; bash scripts/nexus_build33.sh probe`，必须全绿，不为变绿删检查。
7. **publish + verify**：`... publish <STAGE>` 然后 `... verify`（verify 会带 --expected-version/--expected-build 并跑 check_source 线上 SHA 校验，要 errors=0 warnings=0）。
8. **补真实验证**：登录态逐个 GET 关键读接口（providers、devices、projects、tasks、speech、schedule-inventory 等）；语音要真合成一次拿到 audio/mpeg 才算过。
9. **写回执**到 /opt/data/workspace/09_Projects/Nexus-<version> 部署回执.md 并 git 提交。
10. **答复固定五项**：手机填的地址、能否直接装（版本/构建/IPA sha/字节/最低 iOS）、是否要重登（重启后 app-sessions 清空，密码没改）、还缺哪些功能、生产版本 + 校验结果 + 回滚位置；真机项（签名/麦克风/语音打断/原站登录）单列。

## 坑（绑步骤）

- **步骤 1 GitHub 到容器约 16KB/s，整包 clone/fetch 会 early EOF**：走 `--filter=blob:none --depth=2` + 稀疏检出，只要几十到几百 KB 的树对象；还要整包就走 codeload tarball 后台下。逐文件下载时 raw.githubusercontent.com 的路径必须用 commit SHA，用 blob SHA 会返回 14 字节的 `404: Not Found` 占位文件，别把它当内容。
- **步骤 3 脚本里导出了 NEXUS_STATE_DIR 会让 test_paths_relative_to_module 失败**（device_ops_api.STATE_DIR 读 env，测试断言等于模块目录）。别改源码，直接跑 `bash scripts/nexus_coordinate_release.sh /opt/data/nexus /opt/data/nexus/prototype/.state <branch> <sha> lacang/nexus-ci <public_sha> <run_id> <artifact_id> <artifact_name> <zip_sha> <ipa_sha> <version> <build> com.tianshu.nexus`，它用 --state 参数、不读 env，先 unset NEXUS_STATE_DIR 再跑。
- **步骤 5 生产仓库 remote 是 SSH，容器没 key**：靠上面的 insteadOf + credential.helper 让脚本里的 `git fetch origin` 走 https；别把 token 写进 remote URL 或 .git/config。
- **probe 的 running_revision 拿运行进程回报的 loaded_sha256 对比冻结检出里 RECEIPT_MODULES（server.py/turn_registry.py/session_store.py/persona_contract.py/image_quote_api.py/inflight_get.py）的文件哈希**：生产 prototype 必须与冻结检出逐字节一致，这 6 个文件一个都不能改。必须做的兼容修正放在它们之外——新增模块 + 改 run.sh 走新入口（如 nexus_entry.py 先 import server 再 apply 补丁，run.sh 写 `uvicorn nexus_entry:app`），nexus_runtime.py、run.sh 不在哈希清单里。
- **nexus-runtime.env 是白名单，多一个键整份失效**：legacy tts.env 只允许 NEXUS_TTS_KEY/APP_ID/ACCESS/SPEAKER 四项，带 NEXUS_TTS_RESOURCE 就整份被跳过（静默）→ 把 KEY/SPEAKER 搬进 nexus-runtime.env；token 形状的未知键会被忽略，其它未知键直接报错。
- **豆包语音 3.0 与 1.0 不通用**：现网 key 对 seed-tts-1.0 返回 403，3.0 走 voice.cn-beijing.volces.com/api/v3/text-to-speech/{speaker}/streaming + X-Api-Key（音色 multi_female_tuanzi_v3_uranus_bigtts）返回 200。新 build 若把资源写死 1.0，按上一条在 RECEIPT_MODULES 外做 compat 层保住 3.0，并用真合成验证。
- **重启方式**：不要碰 443/其他业务/网关，只 kill nexus pid 让看守拉起；切换前确认没有在途任务（task_journal 最近时间戳）。
- **报告里未接通要写具体缺项**：知识库状态（basic-memory status 端点）、联网搜索（NEXUS_SEARCH_URL 适配器）、Hermes 插件盘点（NEXUS_HERMES_PLUGIN_STATUS_URL）、共享连接器（shared_capability_grants.json 0 个）、openai/grok 未配 key。别把「接口返回 200」写成「功能可用」，配置存在 ≠ 合成/调用通过。
