---
name: openssh-key-to-pkcs8
description: Use when 第三方 SSH 客户端要 PKCS#8 PEM 私钥、现有密钥是 OpenSSH 格式.
---

# OpenSSH 私钥转 PKCS#8 PEM

## 何时用
iOS 远程控制 App、部分第三方 SSH 客户端只收**未加密 PEM、PKCS#8 格式**的 Ed25519/ECDSA 私钥，明确拒绝 OpenSSH 格式、openssl(RSA/DSA)、公钥。此时把手上的 `-----BEGIN OPENSSH PRIVATE KEY-----` 转成 `-----BEGIN PRIVATE KEY-----`。

## 两个坑（都实测踩过）
- `ssh-keygen -p -m PKCS8 -f key -P '' -N ''` 会打印“saved with new passphrase”**假成功**，文件头仍是 OPENSSH——不要用。
- `openssl pkey -in openssh_key` 读不了 OpenSSH 私钥，报 `No supported data to decode / EncryptedPrivateKeyInfo unsupported`——不要用。

## 正确做法（python cryptography）
```python
from cryptography.hazmat.primitives.serialization import load_ssh_private_key, Encoding, PrivateFormat, NoEncryption
key = load_ssh_private_key(open('id','rb').read(), password=None)
open('id_pkcs8','wb').write(key.private_bytes(Encoding.PEM, PrivateFormat.PKCS8, NoEncryption()))
```
容器里通常有 cryptography；没有就 `pip install cryptography`。

## 必做验证（缺一不可）
1. 头行确认为 `-----BEGIN PRIVATE KEY-----`。
2. 转换前后公钥原始 32 字节必须一致：`public_key().public_bytes(Encoding.Raw, PublicFormat.Raw)` 比对——一致则说明服务器 authorized_keys 无需改动。
3. 用新私钥实连一次 `ssh -i key_pkcs8 -o BatchMode=yes user@host 'echo LOGIN_OK'`，确认能登录再交付。

## 交付纪律
私钥绝不贴聊天正文，密码/密钥一律不回显。提醒用户对端「全选三行、头尾都要、passphrase 留空」。原 OpenSSH 密钥不动，服务器配置不改。
- 若对方打不开聊天文件附件（本环境微信就打不开 .pem），改走带「复制」按钮的网页（如 /keys/ 页）或 Telegram 文件传输，让对方自己复制；仍不要把明文贴进聊天。
- 验证连入可在服务器 `grep 'Accepted publickey' /var/log/auth.log` 看接受的指纹，用 `ssh-keygen -lf <pub>` 对照，确认确实是新私钥连入，而非密码或旧密钥。