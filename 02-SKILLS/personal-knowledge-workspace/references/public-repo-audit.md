# 审计一个已存在的公开仓库：个人数据与凭据

用于：接手别人的（或自己很久以前建的）公开仓库、准备把它转为公开、或怀疑“里面是不是漏了什么”。
**目标和漏洞是两类东西**：凭据是“能被人拿去用”，个人可识别数据是“能对上真实的人”。`.gitignore` 只防前者，后者只能靠主动扫。

---

## 1. 先拿全仓目录树，不要 clone

上百 MB 的仓库全量 clone 可能几十分钟（GitHub 传输链路常远慢于 API）。先只拿元数据：

```python
# GET /repos/{owner}/{repo}  → size(KB)、default_branch、private
# GET /repos/{owner}/{repo}/git/trees/{branch}?recursive=1   → 每个 blob 的 path + size
```

这只是一份 JSON，102 MB 的仓库也能秒回（注意响应里的 `truncated: true`，遇到要改用分层遍历）。

拿到后按顶层目录聚合，先看体积分布——**大块头往往就是泄漏点**（素材、语料、导出数据）：

```python
for k,c in size.most_common(15): print(k, c/1048576, 'MB', top[k], 'files')
```

---

## 2. 文件名扫描（两道）

```python
凭据 = r"\.env|key|secret|token|password|credential|\.pem|\.p12"
个人 = r"出生|生辰|八字|命盘|本人|我的|个人信息|简历|身份证|护照|手机|地址|体检|工资"
```

第一道抓“key/secret”会大量误报（`key-fact-audit`、`monkey` 之类）；**误报无所谓，漏报才致命**。第二道才是 `.gitignore` 永远抓不到的那类。

---

## 3. 匿名可读性 = 真正的暴露证明

仓库公开不等于某个文件被索引到。直接打 raw 域名，不带任何凭据：

```python
url = "https://raw.githubusercontent.com/{owner}/{repo}/{branch}/{quoted_path}"
urllib.request.urlopen(urllib.request.Request(url, headers={"User-Agent": "anon"}))
# HTTP 200 → 任何人不登录就能下；404 → 不可达
```

**中文路径必须 `urllib.parse.quote()`**，否则 `urllib` 在 `putrequest` 阶段抛 `UnicodeEncodeError: 'ascii' codec can't encode characters`——这不是文件不存在，是请求根本没发出去。用 `requests` 也一样要转义。

---

## 4. 看内容形状，不看内容值

确认某个文件是不是真的敏感，读下来**只打印结构**（键名、类型、长度），不打印任何值：

```python
def shape(o, ind=0, key="根"):
    if isinstance(o, dict):
        print("  "*ind + f"{key}: 对象({len(o)} 键)")
        for k, v in o.items(): shape(v, ind+1, k) if isinstance(v,(dict,list)) else print("  "*(ind+1)+f"- {k}: {type(v).__name__}")
```

键名一行就足够判定了（`经度_东经`、`本地钟表时间`、`城市` 这些出现即定性），而具体值不该进聊天记录、报告或日志。

顺手对同一目录下的文档也跑一遍正则，把“看起来敏感但实际干净”的排除掉，报告才写得准：

```python
风险 = {"IP/域名": r"\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b",
        "密钥串": r"(sk-[A-Za-z0-9]{16,}|ghp_[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16})",
        "密码字段": r"(password|passwd|密码|口令)\s*[:=]\s*\S",
        "私钥块": r"BEGIN [A-Z ]*PRIVATE KEY"}
```

---

## 5. 删之前先证明“没人用”

代码搜索，只搜文件名本身：

```
GET /search/code?q="<文件名>" repo:{owner}/{repo}   → total_count
```

`0` 才说明删掉不会让功能挂掉。**在公开仓库里删文件是对别人系统的写操作**，没这一步就是拿功能冒险。

---

## 6. 说清“删除 ≠ 消失”

从 HEAD 删掉只是让当前版本没有它。历史里仍在，任何 `git log --diff-filter=A` 或 clone 都能翻出来。

| 处置深度 | 做法 | 代价 |
|---|---|---|
| 止血 | `git rm <file>` + 加 `.gitignore` + 提交 | 一分钟；历史仍有 |
| 彻底 | `git filter-repo --path <file> --invert-paths` 后强推 | 全仓 SHA 重写，所有人要重新 clone；上百 MB 仓库要本地全量 |

**报告必须把这两档分开写**，别用“已修复”盖过去。另外：**已经公开过的个人数据默认视为已泄露**——清理是止血，不是恢复。

---

## 7. 逐条对照表

| 检查 | 命令/调用 | 通过标准 |
|---|---|---|
| 仓库体积与可见性 | `GET /repos/{o}/{r}` | 心里有数：`size`、`private` |
| 全量文件清单 | `GET .../git/trees/{br}?recursive=1` | 拿到 path 列表，无 `truncated` |
| 凭据文件名 | 正则扫 path | 命中逐个人工确认 |
| 个人数据文件名 | 正则扫 path | 同上，这类必看 |
| 文档里是否夹密钥 | 正则扫文本 | IP/密钥/密码/私钥块全 0 |
| 匿名可读 | `raw.githubusercontent.com` 不带凭据 | 敏感文件应为 404 |
| 是否被引用 | `/search/code` | 敏感文件应为 0 |
| 处置建议 | —— | 分“止血”与“彻底”两档写给用户 |
