# 云端备份验证闸门（删本地备份前）

用户口径常是「先备到网盘/仓库，备完就可以删本地」。删之前逐类确认云端有对应且完整；没上云的类整类跳过，哪怕它很小也别顺手删。

## 清单命令（百度网盘 BaiduPCS-Go）

```bash
BAI=/opt/data/tools/baidupcs/BaiduPCS-Go-v4.0.2-linux-amd64/BaiduPCS-Go
"$BAI" who                          # 确认登录态仍是本人账号，别用过期 token 误判
"$BAI" ls /HermesBackup/state-db    # state.db 备份族
"$BAI" ls /apps/bypy/vault-backup   # vault/workspace、server、core 加密包
```

现成的上传/核验脚本在 `/opt/data/scripts/`：`vault_pan_backup.py`、`upload_state_db_backup.py`、`upload_server_backup.py`、`state_db_netbackup.sh`，复用它们而不是重写上传通道。

## 判定规则

- 每类看云端最新一份的**日期 + 大小**，和本地打算保留的最新一份对齐；大小差一点点是当前库还在写，属正常。
- 要精确远端 size 时走 xpan API（`vault_pan_backup.py` 的 `token()`/`api()`；token 在 `/opt/data/home/.config/baidupan/token.json`），别只信 CLI 的四舍五入显示。
- 某类云端**完全没有**对应文件 → 整类不删（ciw 的 `workstation_*.db.gz` 就没上云，别碰）。
- 本地每类始终留最新 1 份做即时回滚点；云端只作异地恢复，不替代本地最新份。

## 容器 / 宿主机路径映射

容器内 `/opt/data` = 宿主机 `/opt/hermes-agent/data`。用 vault SSH root 删 root 属主文件时**必须写宿主机路径**，否则删的是空路径：

```bash
ssh -i <SSH私钥路径> -o StrictHostKeyChecking=no -o ConnectTimeout=15 root@<host> \
  'rm -f /opt/hermes-agent/data/state_backups/<file>'
```

删完 `ssh ... 'ls <dir>'` 复核剩余，再 `df -h /opt/data` 看 Available 是否真的涨了。
