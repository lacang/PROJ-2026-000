# 用桩二进制验证推送脚本控制流

本机没有 Docker 守护进程 / buildx / 凭据时，仍可验证部署脚本的门禁与回滚逻辑：把桩命令放在真实命令之前的 PATH 目录，让控制流走到每个目标分支。这是对控制流的验证，不是对远端仓库的发布，报告里要说清这个区别。

## 做法
1. 建 mockbin/，写入与真实命令同名的可执行桩，保持极薄（case 分发），只让控制流走到目标分支：
   - login → 打印成功
   - buildx imagetools inspect → 打印 `Digest: sha256:<64个a>`（模拟旧版存在）
   - push → 打印 `REAL_PUSH $*`，便于断言哪些 push 真的走到
   - run → 打印假 cid；inspect → 打印 `true`（让 smoke test 通过）；stop → 成功
   - git：rev-parse → 假 commit；pull → 成功
2. 用环境变量覆盖脚本变量（REPO/SRC_DIR/ARCHIVE_DIR/NEW_VERSION）指向临时目录，不碰真实留痕目录。
3. `env PATH="$MOCKBIN:$PATH" DRY_RUN=1 ... bash script.sh` 跑干跑；断言输出里没有任何 REAL_PUSH。
4. `env PATH="$MOCKBIN:$PATH" DRY_RUN=0 DOCKERHUB_TOKEN=dummy ...` 跑实推路径；断言归档/版本/正式三类标签的 REAL_PUSH 都在，meta 里新摘要已入账。
5. 执行生成的 rollback-*.sh（同样前置 mockbin），断言出现「回滚完成」且正式标签被重新 push。
6. 首次推送分支：另建一个 mockbin-firstpush，其 buildx 桩直接 exit 1，让脚本走「目标标签不存在」分支；断言回滚脚本写「无旧版可回滚」、meta 的备份标签写「无」。
7. `bash -n` 语法检查；每个分支记录退出码。

## 要点
- 断言要同时看日志文本和落盘文件（meta、回滚脚本内容）：有些关键值只写进文件不打印，只 grep 日志会得到假阴性。
- 桩不模拟真实副作用，只为让分支可达；push 用可识别前缀打印，断言才可靠。
- 临时目录每次运行用新时间戳，避免上一轮的 meta / 回滚脚本混进本轮断言。