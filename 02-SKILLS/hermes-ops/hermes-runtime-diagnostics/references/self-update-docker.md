# Hermes Docker 版自更新配方

适用：Hermes 跑在宿主机 Docker 容器里（如容器名 `hermes-gateway`，compose 工程 `hermes-agent`），要从容器内把整套镜像升到上游新版。

## 0. 判定当前版本与是否值得升

```bash
hermes --version            # Hermes Agent vX.Y.Z (日期) · upstream <sha>；Install method: docker
hermes update --check       # Docker 版必然输出：✗ hermes update doesn't apply inside the Docker container
```

- 上面那条 `✗` 是设计如此（容器里只有发布镜像、没有工作树），不是故障。
- 上游查两处（容器内需走自己的代理 `127.0.0.1:7890`，或宿主机自己的代理口）：

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890
curl -s "https://api.github.com/repos/NousResearch/hermes-agent/releases?per_page=30" | python3 -c "import sys,json;[print(r['tag_name'], r['published_at'][:10]) for r in json.load(sys.stdin)]"
curl -s "https://hub.docker.com/v2/repositories/nousresearch/hermes-agent/tags?page_size=25" | python3 -c "import sys,json;[print(t['name'], t.get('last_updated'), t['digest'][:20]) for t in json.load(sys.stdin)['results']]"
```

- Docker Hub 上该仓库同时发 `latest` / `main` / `canary`（+ canary 日期 tag）和明确的 `vX.Y.Z` 版本 tag（如 v1.0.7 / v1.0.8 / v1.1.0；`latest` 常与最新 `vX.Y.Z` 同 digest）。compose 里 pin `vX.Y.Z`，回滚可审计；查 tag 用上面那条 hub API。
- 汇报口径：目前版本号+日期、上游最新版本号+日期、中间跨了几个大版本、升级方式（拉镜像+重建）、预计停机窗口、风险点（平台适配器迁成插件、config schema 迁移），说一句「没实测」比说「应该没问题」好。

## 1. 摸清宿主机拓扑（从容器内通过 SSH 到宿主机）

```bash
ssh -i <SSH私钥路径> root@<host> "docker inspect <容器名> > /root/<容器名>.inspect.json"
# 关键字段：Labels 里 com.docker.compose.project.config_files（compose 文件路径）、Mounts、Config.Image / Image、HostConfig.RestartPolicy
```

**坑：compose 文件的 `image:` 可能和正在跑的镜像不一致。** 容器可能是旧 compose 起的，文件后来被人改成了某个本地 pinned tag（甚至那个 tag 根本不存在——`docker image inspect <tag>` 报 `No such image`）。照原样 `docker compose up -d` 会失败。重建前必须：

```bash
docker inspect --format '{{.Config.Image}} {{.Image}}' <容器名>
docker image inspect <compose 里的 image> --format '{{.Id}}'    # No such image 就是不一致
```

## 2. 宿主机出网：找宿主机自己的代理口

容器里的 mihomo 监听 `127.0.0.1:7890`，宿主机上的代理**不是同一个端口**。

```bash
ss -lntp | grep -E '789[0-9]|108[0-9]'
ps aux | grep -iE 'clash|mihomo|xray|v2ray|sing-box' | grep -v grep
curl -s -m 15 -x http://127.0.0.1:7893 -o /dev/null -w 'proxy:%{http_code}\n' https://hub.docker.com/v2/
```

实测宿主机上 mihomo 开两个口（如 7893 / 7894），只有一个能通；两个都测一次，不要猜。宿主机直连境外返回 `000`（curl 静默失败），`curl -s -m 15` 要配 `-w` 才看得出。

## 3. 拉镜像：绕开 dockerd 的代理配置

`docker pull` 的网络请求由 **daemon** 发，CLI 的 `HTTP(S)_PROXY` 不起作用；要让 daemon 走代理得改 systemd drop-in 并 `systemctl restart docker`——**那会把包括你自己在内的所有容器带停**。不想动 dockerd 就走 skopeo：

```bash
apt-get install -y skopeo
nohup env HTTPS_PROXY=http://127.0.0.1:7893 HTTP_PROXY=http://127.0.0.1:7893 \
  skopeo copy --override-os linux --override-arch amd64 --retry-times 3 \
  docker://nousresearch/hermes-agent:latest \
  docker-archive:/root/hermes-new.tar:nousresearch/hermes-agent:<新tag> \
  > /root/skopeo_pull.log 2>&1 &
```

- 4–5 GB 的 tar，下载期间 `docker-archive` 文件逐步增长；`pgrep -f "skopeo copy"` 还在就继续等。
- `--override-os linux --override-arch amd64` 用来打破 manifest list 选择（宿主是 x86_64 就用 amd64）。
- `docker-archive` 的目标名里自己给 tag：`<repo>:<tag>`，之后 `docker load -i` 就带着这个 tag 进本地镜像库。

拉完先单测，**再动正在跑的容器**：

```bash
docker load -i /root/hermes-new.tar
docker run --rm --entrypoint /opt/hermes/bin/hermes nousresearch/hermes-agent:<新tag> --version
```

### 走代理拉不动 / `unexpected EOF`：换国内 Docker Hub 镜像

过代理拉 5 GB 的层容易十几分钟零进展或 `fatal: unexpected EOF`，重试也救不回。换镜像源前先测 manifest 状态码，不要凭印象挑：

```bash
for m in docker.1ms.run daocloud.io hub.rat.dev dockerproxy.net mirror.ccs.tencentyun.com; do
  printf '%-32s ' $m
  curl -s -m 10 -o /dev/null -w '%{http_code}\n' "https://$m/v2/nousresearch/hermes-agent/manifests/latest"
done
```

实测 `docker.1ms.run` / daocloud 们 401，`dockerproxy.net` 与 `mirror.ccs.tencentyun.com` 200；腾讯云那个直连（不带代理）12M/s，几分钟就完。用法只是把 `docker://` 换成镜像源域名，并去掉 `HTTPS_PROXY`；`--override-*` 参数照旧：

```bash
skopeo copy --override-os linux --override-arch amd64 --retry-times 3 \
  docker://mirror.ccs.tencentyun.com/nousresearch/hermes-agent:latest \
  docker-archive:/root/hermes-new.tar:nousresearch/hermes-agent:<新tag>
```

- 宿主机能直连镜像源时最省事：`docker pull mirror.ccs.tencentyun.com/nousresearch/hermes-agent:vX.Y.Z && docker tag mirror.ccs.tencentyun.com/nousresearch/hermes-agent:vX.Y.Z nousresearch/hermes-agent:vX.Y.Z`，不用 skopeo、daemon 也不用配代理。skopeo 那条留给 daemon 拉不动或要离线 tar 的场合。
- 拉取中判断“是不是卡住”：`pgrep -f 'skopeo copy'` 在、tar 文件在长、`docker load` 还没轮到，就是正常；一次 `unexpected EOF` 后整条要重拉（不能续传）。
- 换源、重启拉取前先确认旧的 skopeo 已死，别两个写同一个 tar。

## 4. 备份

```bash
BK=/opt/hermes-agent/backups/pre-update-$(date +%Y%m%d-%H%M%S)
mkdir -p "$BK"
cp -a /opt/hermes-agent/docker-compose.yml "$BK"/
cp -a /opt/hermes-agent/data/config.yaml /opt/hermes-agent/data/.env "$BK"/
cp -a /opt/hermes-agent/data/memories /opt/hermes-agent/data/plugins /opt/hermes-agent/data/cron "$BK"/
tar czf "$BK/skills.tgz" -C /opt/hermes-agent/data skills
echo "$BK" > /root/hermes_update_bk_path     # 回滚脚本读这个
du -sh "$BK"
```

`data/` 可能几十 GB（工作台、state.db），**不要整目录 tar**，按上面挑配置、记忆、插件、cron、技能。state.db 迁移前如需留底，单独 `cp` 到 `/opt/hermes-agent/backups/`。

## 5. 重建——会杀掉自己，必须脱管执行

`docker compose up -d` 换成新镜像 = 杀掉容器里的网关和你的当前回合（比步骤 7 的网关重启更彻底，连会话进程都没了）。做法是把整条链写成宿主机脚本，`setsid nohup` 脱离 ssh 跑，并在 `up -d` 之前留出时间让本轮回复先发出去。

脚本骨架（写到宿主机 `/root/hermes_do_update.sh`，`chmod +x`，`setsid nohup ... < /dev/null &`）：

```bash
#!/bin/bash
LOG=/root/hermes_update_run.log
exec >> "$LOG" 2>&1
echo "=== start $(date) ==="
# 等拉取结束
for i in $(seq 1 240); do pgrep -f "skopeo copy" >/dev/null || break; sleep 10; done
pgrep -f "skopeo copy" >/dev/null && { echo "STILL PULLING - abort"; exit 1; }
docker load -i /root/hermes-new.tar || { echo LOAD_FAILED; exit 1; }
docker image inspect nousresearch/hermes-agent:<新tag> --format "IMGID {{.Id}}" || { echo NO_IMAGE; exit 1; }
docker run --rm --entrypoint /opt/hermes/bin/hermes nousresearch/hermes-agent:<新tag> --version
# 改 compose 的 image 行（先确认旧行存在）
python3 - <<'PY'
p="/opt/hermes-agent/docker-compose.yml"
s=open(p).read()
s=s.replace("image: <旧image>", "image: nousresearch/hermes-agent:<新tag>")
open(p,"w").write(s)
print([l for l in s.splitlines() if l.strip().startswith("image:")])
PY
sleep 60                      # 让本轮回复发出、落盘
 docker compose -f /opt/hermes-agent/docker-compose.yml up -d
echo "compose rc=$?"
# 验证循环：新容器能 exec --version
for i in $(seq 1 40); do sleep 5; docker exec hermes-gateway /opt/hermes/bin/hermes --version && break; done
docker ps --filter name=hermes-gateway --format '{{.Names}} | {{.Status}} | {{.Image}}'
docker logs --tail 60 hermes-gateway
echo "UPDATE_SCRIPT_DONE $(date)"
cp "$LOG" /opt/hermes-agent/data/cache/scratch/update_result.log   # bind mount 内，新容器可读
```

要点：
- `compose up` 失败时容器还在旧镜像上跑，别急着回滚；先看 compose 报错（多半是 `image:` 拼错或 tag 不存在）。真回滚 = `cp "$BK/docker-compose.yml" /opt/hermes-agent/docker-compose.yml` 再 `up -d`。
- 旧镜像 id 在你重建后变成 dangling，**在确认新版本稳定之前不要执行任何 `docker image prune`**；回滚就靠它。
- `docker compose up -d` 会按 compose 文件重建容器，容器名/端口/卷/环境变量都来自文件——重建前先确认 compose 单元本身的参数与当前运行容器一致（`docker inspect` 里的 Mounts / PortBindings / Env 可以逐项对）。

## 6. 重启后谁去报结果：一次性 cron 或宿主机脚本直发

本回合随容器一起死了，没人会主动发消息。两个做法任选：

**做法 A（更简单）：宿主机脚本验证完直接 `hermes send`。** `docker exec hermes-gateway /opt/hermes/bin/hermes send -t weixin "更新完成：vA → vB，容器已重建，版本核对通过"` —— `hermes send` 不需要网关在线，重建后容器起来就能发。验证失败就自动回滚（`cp` 备份的 compose → `up -d`）再发失败消息。

**做法 B：一次性 cron。**

- `cronjob_manage(action=create, schedule='in 12m', deliver='origin', repeat=1)`
- prompt 自包含：读 `/opt/data/cache/scratch/update_result.log`，结尾没有 `UPDATE_SCRIPT_DONE` 就用 `sleep 30` 重读（最多等 8 分钟）；确认 `docker exec hermes-gateway /opt/hermes/bin/hermes --version` 版本号正确、容器在跑、网关日志无致命报错；用一两句白话报「升到几号版本、通没通、有没有报错」。
- cron 数据在 bind mount 的 `$HERMES_HOME/cron` 里，容器重建不丢，新网关起来会照表触发。

## 7. 验收

- `docker exec hermes-gateway /opt/hermes/bin/hermes --version` 版本号与日期是新版
- `docker ps` 里容器 Up、image 是新 tag
- `docker logs --tail 60 hermes-gateway` 无 Traceback / config 迁移报错
- 用户真在微信/TG 发一句收到回复（新镜像里的平台适配器在跑）
- 平台适配器已被改成插件形态的大版本升级：确认 `$HERMES_HOME/plugins/platforms/<platform>` 仍在、`config.yaml` 里 plugins.enabled 仍含它

## 8. 升级后汇报「现在和之前有什么不一样」

用户会拿这句话问有没有新功能。拿备份里的 `config.yaml` 与升级后的 `$HERMES_HOME/config.yaml` 逐块 diff，再数 `plugins/` 目录新冒出的平台适配器，别只背 release notes：

```bash
diff -u "$BK/config.yaml" /opt/hermes-agent/data/config.yaml | head -80
ls /opt/hermes-agent/data/plugins /opt/hermes-agent/data/plugins/platforms
```

实测能看出三类，按这个顺序说：① 版本本身（从哪个版本到哪个、含多少 PR 的 release）；② 配置 schema 自动迁移（如 `_config_version` 递增、平台适配器插件化并把旧配置迁过去、多了默认插件）；③ **少量旧参数会回落成默认**（如 delegation 细项）——这一条要主动说，别只报好的。然后确认三件用户最在意的：记忆/技能/定时任务/会话还在不在、容器在跑、聊天通道通；再说升级后遗留的死会话、宿主机 tar/脚本要去清（见 `delegated-work-supervision` 的 DSH 清理节）。

**升级完的窗口里，旧的一次性 cron 要收尾**：`cronjob_manage list` 里 `repeat: 1` 且已跑完的汇报 job 用 `remove` 摧掉，宿主机 `/root` 上的镜像 tar 和临时 updater 脚本删掉，报一个 `df -h /` 数字。
