---
name: ios-sideload-app-ops
category: ops
description: "用 SideStore 重签自建 iOS App 并排查服务端不可用"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [ios, sidestore, sideload, ipa, nexus, ops]
    related_skills: [rootless-service-ops, nginx-service-gateway]
---

# 自建 iOS App 的侧载安装与服务端排障

## When to Use

- 发了一个未签名 IPA（候选版/预发布），用户问怎么签名、怎么装
- 手机上的自建 App（天枢 Nexus 这类）显示「服务暂时不可用 / 服务器暂时没有响应」
- 装完要确认版本号、要看服务端是否健康

## 发 IPA 与重签安装（SideStore，全在手机上做）

1. 把 IPA 直接发给用户（`MEDIA:/绝对路径.ipa`），同时给线上预发布链接（纯文本 URL）。一句话说明是未签名版、需自签、真机未验就当候选版。
2. 用户手机上用 SideStore 重签，**不需要电脑**：
   - 把 IPA 存进「文件」App（隔空投送，或把聊天文件存到文件）
   - SideStore → 我的 App → 右上角 + → 选 IPA → 用**用户自己的** Apple ID 登录（不是我的）
   - 覆盖安装老版本即可，装完开 App 核对版本号
3. 弹出 **App Contains Extensions** 时选第一项 **Keep extensions using the main profile**：扩展与主 App 共用一个 App ID，只占 1 个名额、功能完整。第二项为每个扩展单独注册 App ID 会多占名额；红色 Remove 会砍掉扩展功能。
4. 提示 App 数量超限时：先删 SideStore 里一个不用的旧 App 再签。

## 手机上「服务暂时不可用」的排查顺序

App 顶部提示「服务暂时不可用 / 你的登录状态已保留 / 重试连接」，**先怀疑后端进程挂了，不要怀疑 App 或登录态**。先一句话回用户「不是 App 的事，我在查服务端」，再动手。

1. 本机（容器）看有没有在听：`ss -ltnp | grep 3095`，`kill -0 $(cat /opt/data/nexus/prototype/.state/nexus.pid)`
2. 不在就拉起：`cd /opt/data/nexus/prototype && ./run.sh`（脚本自带 setsid nohup 并等到 healthz 通过；已有 pid 存活时幂等返回）
3. 本机验：`curl -sS -m 4 http://127.0.0.1:3095/healthz` → `{"ok":true,"service":"tianshu-nexus"}`
4. 公网链路验在**宿主机**上做（`ssh -i <SSH私钥路径> root@<服务器IP>`）：`curl -k https://127.0.0.1:8443/nexus/healthz` 或从容器 SSH 过去 `curl --resolve <服务器IP>:8443:10.2.0.16 https://<服务器IP>:8443/nexus/healthz`。**容器里 curl 公网 IP:3095 / 8443 超时是 NAT 不回流，不代表服务挂**——别把它当故障证据。
5. 宿主机 nginx `nexus-https.conf` 把 `/nexus/` 反代到 `172.17.0.2:3095`；容器 IP 用 `hostname -I` 核对，变了要改 nginx。

### 无故挂掉的判断与兜底

- **先分清是「容器重启」还是「OOM」再谈原因**：`nexus.log` 末尾是正常 healthz 200、没有 traceback、pidfile 还指着不存在的 PID 时，两条路都像被杀。看 s6/init 进程的启动时刻：`ps -eo pid,lstart,cmd | grep -E 's6-supervise|dashboard' | head`；如果它们的启动时间正好是 nexus.log 末行那分钟，就是**容器重启把进程带走**（Nexus 没有自启，重启后没人拉起），不是内存杀。`free -m` 里 swap 打满只是旁证，不能单凭它下 OOM 结论。
- 结论要对应修法：容器重启 → 必须挂**跨容器重启存活**的自启（Hermes cron/no_agent 或 s6/rootless service）；只是会话内后台 loop（`terminal(background=true)`）连容器重启都活不过，只能当临时补丁。不管哪种，**先拉起服务再给看守**。
- 看守脚本 `/opt/data/scripts/nexus_guard.sh`：每 20 秒 `curl -m 3 http://127.0.0.1:3095/healthz`，失败就跑 `run.sh`，日志 `.state/nexus_guard.log`。**按 `rootless-service-ops` 的做法挂成 Hermes cron（no_agent + deliver=local，脚本放 /opt/data/scripts 只填裸文件名）**，不要只起一个会话内的后台 loop（会话/宿主退出就没了）。
- `terminal` 工具拒绝前台命令里带 `&`，也不能靠 `pgrep -f` 在一条命令里判重（会匹配到自己）。

## 回话口径

- 用户在气头上（骂脏话）时：第一句直接给结论「修好了，点重试连接就能进」，然后两三句讲清楚原因（服务端进程被内存挤掉，不是 App）、已经加了看守；不要辩解、不要先列排查过程。
- 结论要给证据：healthz 返回 ok、公网 8443 返回 200。
- 用户装完骂「怎么这么丑 / 我的 X 呢」时：先认「这块我没盯住」，一句讲清为什么（审计判了不许的做法、开发照做了、回执又把“改了代码”当成“已修”），然后说已派重做和下一版节奏；不要拿审计报告或自测结果辩解，也别回避「我没验到真实效果」这句。

## 天枢 Nexus 现成路径（按需回查）

| 东西 | 位置 |
|---|---|
| 服务端 | `/opt/data/nexus/prototype/`（`run.sh`、`server.py`、`.state/nexus.pid`、`.state/nexus.log`、`.state/tts.env`） |
| 候选包目录 | `/opt/data/nexus-release-candidates/<版本>-hermes-dsh/`（IPA、`SHA256SUMS`、`INSTALL.md`、`VERIFY-R2.md`） |
| 预发布 | `https://github.com/lacang/nexus/releases/tag/hermeskit-<版本>-rc` |
| nginx | 宿主机 `/etc/nginx/conf.d/nexus-https.conf`，监听 10.2.0.16:8443 与 100.85.55.62:8443，反代 172.17.0.2:3095 |
| 真机验收清单 | 每个候选目录的 `INSTALL.md` 第 2 节 |
