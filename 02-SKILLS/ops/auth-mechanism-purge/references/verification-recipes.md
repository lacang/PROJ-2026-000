# 删除机制后的验空四轴（可直接运行片段）

在 `execute_code` 里跑，避开 null byte 和 shell 转义问题。

## 1. 源码正则扫描（跨多棵树）

```python
import os, re
ROOTS = ["/opt/data/Workspaces/proj-a", "/opt/data/Workspaces/proj-b"]
PAT = re.compile(r"setupAccess|ACCESS_SHA256|X-Access|服务器访问码|访问码|仅本次使用|\.a23_access")
SKIP = {"node_modules","dist",".git","build","coverage","playwright-report","test-results"}
total = 0
for root in ROOTS:
    c = 0
    for dp, dn, fn in os.walk(root):
        dn[:] = [d for d in dn if d not in SKIP]
        for f in fn:
            try: txt = open(os.path.join(dp, f), encoding="utf-8").read()
            except Exception: continue
            c += sum(1 for line in txt.splitlines() if PAT.search(line))
    total += c
    print(root, c)
print("合计残留", total)   # 必须为 0
```

## 2. 进程环境残留键扫描

不要 `grep /proc/<pid>/environ`（NUL 字节）。Python bytes 模式：

```python
import os
for pid in os.listdir("/proc"):
    if not pid.isdigit(): continue
    try:
        cmd = open(f"/proc/{pid}/cmdline","rb").read().decode("utf-8","ignore").replace("\0"," ").strip()
    except Exception: continue
    if cmd.endswith("node server.mjs"):   # 按实际服务命令匹配
        env = open(f"/proc/{pid}/environ","rb").read().decode("utf-8","ignore").split("\0")
        n = sum(1 for e in env if e.startswith("ACCESS_SHA256="))  # 被删的键
        cwd = os.readlink(f"/proc/{pid}/cwd")
        print(pid, cwd, "残留键数", n)   # 全部必须为 0
```

## 3. 脱敏恢复启动参数（用于原样重启）

只看键名和非敏感值，凭据值不回显：

```python
for e in env:
    if e.startswith(("PORT=","BIND=","KEY_FILE=","MAX_CALLS=")) and e:
        print(e)
    if e.startswith("ACCESS_SHA256="):
        print("ACCESS_SHA256=<存在,值不回显>")
```

用这些参数重启服务，去掉被删键。优先用 `terminal(background=True)` 起后台进程；`setsid nohup ... &` 在受 guard 的执行环境里可能被拦或带多余 wrapper，导致后续 kill 不干净。

## 4. HTTP 健康 + 构建测试

```python
import urllib.request
for port in [3207, 3217, 3227, 3237]:
    try:
        body = urllib.request.urlopen(f"http://127.0.0.1:{port}/api/config", timeout=4).read().decode()
        print(port, body)
    except Exception as e:
        print(port, "无响应", type(e).__name__)
```

构建/单测/e2e 用项目原生命令（如 `npm run build && npm test && npm run e2e`），把日志落盘再读结果，不只看 exit code。
