---
name: git-secret-scrubbing
description: "Use when 清理 git 历史凭据或私仓转公有。审计全历史→清洗→验空→改可见性。"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [git, github, security, credentials, repo-visibility]
    related_skills: [server-disaster-recovery, github-repo-research]
---

# Git 历史凭据清理与仓库公开化

## When to Use

- 用户要把私有仓库改成公有、或对外发布仓库给第三方 agent 读
- 发现某个密钥、登录态、口令文件曾进过 git 历史，要彻底抹掉
- 判断「这个仓库能不能直接公开」——公开前必须先审计，不能一键转

若对象不是 git 历史、而是活代码/测试/脚本/运行进程里的鉴权机制（如「任何项目不许出现访问码」），用 `auth-mechanism-purge`；本技能只管 git 历史与仓库可见性。

## 铁律：公开的是全历史，不是当前 HEAD

把私仓转公有，等于把**每一个历史版本**都公开。当前 HEAD 里只有「口令」这类说明文字，不代表旧版本没有明文。动手前必须审计全部历史，否则泄露不可逆（Git 历史被爬虫缓存、fork 后删不干净）。

用户已明确授权这类不可逆改动时，直接做保护性清理再执行，边做边少说，最后一句话报结果——不要逐步汇报审计细节，用户对磨叽零容忍。

## 步骤 1：列仓库与可见性

```bash
TOKEN=$(cat <本机凭据文件>)
curl -s -H "Authorization: token $TOKEN" "https://api.github.com/user/repos?per_page=100&affiliation=owner" \
 | python3 -c "import json,sys; [print(r['private'],r['name'],r['size']) for r in json.load(sys.stdin)]"
```

token 从文件读，全程不回显值。先搞清一共几个私仓、各多大，再逐个审计。

## 步骤 2：审计（只报结构/数量，绝不回显值）

三层都要扫，缺一层就可能漏：

```bash
# a) 当前 HEAD：命中文件名 + 计数
grep -rlIE '敏感模式' . --exclude-dir=.git

# b) 每个历史版本：某文件若只有 1 个版本也要单独看
git log --all --format='%H' -- "<file>" | while read c; do git show "$c:<file>"; done | grep -cE '模式'

# c) 全部 blob（覆盖任何分支/孤儿提交）：
git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname)' \
 | awk '$1=="blob"{print $2}' | while read oid; do git cat-file blob "$oid" 2>/dev/null; done \
 | grep -aoIE '(gho_[A-Za-z0-9]{30}|ghp_[A-Za-z0-9]{30}|BEGIN [A-Z ]*PRIVATE KEY|access_token)'
```

识别真凭据看**内容形态**，不要只认 token 前缀：44 字符的 base64 短串可能就是备份解密密钥；网盘登录态 json 里 `active_uid`/`appid` 等字段有值就是可用的真登录态。命中「口令/密码」这类中文词多半是说明文字，要区分清楚再决定是否删。

## 步骤 3：从自包含脚本反向提取被误删的密钥

历史清理常把工作区的 `.backup_key`、`pcs_config.json` 一起带走。它们通常还嵌在单文件一键重建脚本尾部的 base64 块里，可以反向解出恢复：

```bash
MARK=$(grep -n '^__RESCUE_KIT_B64__$' "一键重建.sh" | head -1 | cut -d: -f1)
tail -n +$((MARK+1)) "一键重建.sh" | base64 -d > kit.tar.gz
tar xzf kit.tar.gz -C extract/
```

解出的密钥立即 `chmod 600` 放回救援目录，再继续清理。

## 步骤 4：从全部历史删除敏感文件

优先用 `git-filter-repo`；装不上就用 git 内置的 `filter-branch`（无需外部依赖，效果相同）：

```bash
FILTER_BRANCH_SQUELCH_WARNING=1 git filter-branch -f --index-filter \
  'git rm -rf --cached --ignore-unmatch "路径1" "路径2"' \
  --prune-empty -- --all
```

`-- --all` 覆盖所有分支。命令里的凭据路径要写全，路径写错等于没删。

## 步骤 5：tag 是凭据残留的头号死角

`filter-branch -- --all` **不重写 tag**，tag 仍指向含凭据的旧提交，`git log --all` 会因此继续命中那两个文件——这就是清理后一验证还有残留的常见原因。tag 必须本地+远端一起删：

```bash
git tag -l                              # 列出全部 tag，逐个判断是否指向旧历史
git tag -d <旧tag>
git push origin :refs/tags/<旧tag>
```

filter-branch 输出里出现 `Ref 'refs/tags/...' is unchanged` 就是它在提示你 tag 没被重写，别忽略。

## 步骤 6：物理删除悬空对象

不 gc，凭据对象还躺在 `.git` 里，本地可被检出、后续误操作可能重新推上去：

```bash
git for-each-ref --format='%(refname)' refs/original/ | while read r; do git update-ref -d "$r"; done
git reflog expire --expire=now --all
git gc --prune=now --aggressive
```

## 步骤 7：验空（三项都为 0 才算干净）

```bash
git log --all --oneline -- "<paths>" | wc -l                    # 路径引用 = 0
git rev-list --objects --all | grep -cE '(backup_key|pcs_config)' # git 对象 = 0
# 步骤 2c 的全 blob 扫描再跑一次，token/私钥命中 = 0
```

三项都过再往下走。

## 步骤 8：强推 + 改可见性 + 匿名验证

```bash
git push -f origin main
curl -s -X PATCH -H "Authorization: token $TOKEN" -H 'Accept: application/vnd.github+json' \
  -d '{"private":false}' https://api.github.com/repos/<owner>/<repo> \
 | python3 -c "import json,sys; d=json.load(sys.stdin); print(d.get('private'),d.get('visibility'))"
curl -s -o /dev/null -w 'HTTP=%{http_code}\n' https://github.com/<owner>/<repo>   # 匿名 200 才算公开成功
```

强推会改写历史，其他 clone 必须重新拉取。已暴露过的 token 视为泄露，改完可见性后安排轮换。

## 坑

- **只扫当前 HEAD 就转公开**：旧版本的明文会一并公开，且不可撤回。全历史 + 全 blob 两层都要扫。
- **清理后忘记删 tag**：tag 挂住旧提交，`git log --all` 仍能读到凭据对象。tag 也是公开的，必须本地+远端删净。
- **不 gc**：悬空对象留在本地仓库，等于钥匙还在。
- **把说明文字当真凭据删、或把短 base64 当无害留下**：前者白做工，后者泄露密钥。按内容形态判断，短 base64 也可能是真钥匙。
- **token/私钥值回显到聊天或日志**：审计和输出一律只报数量、结构、哈希前 12 位。
- **边做边长篇汇报**：用户已授权时直接做完再一句话报结果，逐步解释审计过程会被当成磨叽。
