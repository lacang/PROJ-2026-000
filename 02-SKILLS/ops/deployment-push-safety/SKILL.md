---
name: deployment-push-safety
description: Use when a push must be rollback-safe and dry-run verified.
version: 1.0.0
author: 大骚鱼
license: 自用
metadata:
  hermes:
    tags: [ops, deployment, rollback, dry-run, docker]
    related_skills: [project-runtime-verification, verification-before-completion]
---

# 部署推送安全（回滚优先 + 干跑门禁）

推送类操作（容器镜像、发行包、配置发布）一旦覆盖正式标签/版本就可能不可逆。本技能规定这类操作的标准做法：先留退路，再干跑验证，最后才实推。前置条件不齐时只交付「已验证可执行的方案」，不伪造一次成功推送。

## When to Use（何时用）
- 更新并推送 Docker Hub / 镜像仓库 / 任何覆盖正式标签的发布
- 方案被要求「可回滚」「一键回滚」「先备份旧版」
- 需要证明脚本控制流正确，但本机没有真实守护进程或凭据

## 标准流程（顺序不可颠倒）
1. 核验前置条件：目标仓库、版本号、源码目录、凭据环境变量是否齐备。任一缺失就停在「只准备」，列清单告诉用户缺什么，不要推送。
2. 备份旧版：push 前查询目标标签当前摘要，按摘要另存为独立归档标签（含版本+时间戳+commit），先推归档标签。正式标签绝不原地覆盖。
3. 生成一键回滚脚本：按旧摘要 pull → retag 正式标签 → push，落到留痕目录。首次推送（目标标签不存在）生成「无旧版可退」提示脚本，不编造旧摘要。
4. 构建 + 本地 smoke test：容器起不来就中止，此时归档已备份、正式标签未动。
5. 打标 + 推送：只推归档标签、版本标签、正式标签三类。
6. 核对新摘要 + 写 meta 留痕：时间/目标/版本/commit/旧摘要/新摘要/归档标签/回滚脚本路径/操作人。

## 干跑门禁（硬规则）
- 默认 DRY_RUN=1，只对 push / login 做门禁，只读查询（inspect/pull/tag/build）照常执行。
- 凭据只在 DRY_RUN=0 时强制校验；干跑必须能在无密钥环境跑通。
- 凭据只从环境变量读，不写进脚本、不进日志。
- 变量区用 `${VAR:-默认值}` 形式，允许同名环境变量覆盖，便于测试不改文件。

## 坑（按步骤）
- 备份：先推旧版归档再动正式标签。覆盖正式标签会毁掉唯一可恢复的版本。
- 首次推送：meta 里备份标签字段显式写「无」，别写拼出来的归档标签名。幻影指针会让回滚指向不存在的镜像。
- 推送后摘要核对：失败也要继续写 meta，别让 set -e + pipefail 把只读查询失败变成「已推未记账」的中止；给失败值一个「请手工核对」占位。
- 收尾：验证不通过就执行对应回滚脚本，不在原标签上硬修。
- Git 提交：只 add 本次改动的文件；工作区常驻其他任务的 staged 变更，别顺手一起提交。
- 容器里向私有 GitHub 仓推提交（无凭据缓存，又不把 token 写进 URL/命令行）：把凭据文件路径（600）交给 `GIT_ASKPASS` 脚本，按提示文本分支——`case "$1" in *sername*) echo x-access-token;; *) cat <token 文件>;; esac`，再 `GIT_ASKPASS=<script> GIT_TERMINAL_PROMPT=0 git push`。用户名和密码两个提示都回同一个串会报 `Invalid username or token`；也不要用 `git remote set-url` 把 token 拼进 URL，它会落进 `.git/config`。
- 新报告落盘后挂进项目索引（PROJECT_INDEX.md 报告表），否则等于没写。

## 无真实基础设施时的验证
见 references/mock-harness-verification.md：用 PATH 前置的桩二进制验证控制流，不碰生产。

## 诚实边界
已验证脚本 ≠ 已发布。前置条件不齐时，交付「修正+验证过的方案 + 缺口清单」，明确告诉用户真实推送没做，绝不编造推送摘要或回滚结果。