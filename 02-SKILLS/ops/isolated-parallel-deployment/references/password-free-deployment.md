# 给已部署应用去掉应用级密码（免密部署）

适用：用户要求「所有工作台部署一律免密」，或交付方代码自带访问码/口令校验但用户不要密码。区别于网关层，应用层校验删 nginx 配置没用。

## 先分清两层，别删错对象

- **网关层**（nginx `auth_basic` / `auth_basic_user_file`）：挡公网入口。删 conf 两行 + `nginx -t` + reload，`.htpasswd` 留盘不引用。备份用 `bak-nopass-<时间戳>`。
- **应用层**（代码里的访问码）：挡具体接口，请求头要带 `X-*-Access` 一类标记。必须改源码或启动方式。
- 判据：无口令访问 401 且 `WWW-Authenticate` 是 nginx realm → 网关层；`/api/config` 返回 `privateService` 一类标记、前端弹「访问码」输入框 → 应用层。两层可叠加，删一层另一层仍在；用户说「一起免密码」时两层都要拆。

## 改应用层：先看校验怎么挂上去的

1. `grep -rn 'setupAccess\|privateService\|X-.*-Access\|401' *.mjs src/` 定位中间件挂载点和前端读取点。
2. 常见形态：`const privateService = enabled || vault || !!process.env.XXX_HASH; if (privateService) setupAccess(app, env)` —— 由「有无模型密钥」派生，所以只 unset hash 环境变量**不会**关掉校验（enabled 仍为真）。必须同时改两处：
   - 删掉/注释 `setupAccess(app, env)` 调用；
   - 把 `/api/config` 返回的标记改成 `false`，否则前端继续弹访问码输入框。
3. 前端若按 config 动态显示（`grep config.<flag> src/` 确认是动态渲染而非写死），不用重新 build，重启服务即生效。
4. 改前 `cp server.mjs server.mjs.bak-nopass-<时间戳>`；改完只提交源码这一个文件，备份移出工作区到 scratch，别让它出现在 `git status`。

## 精确重启：别用 `pgrep -f` 的子串匹配

同机常跑多个实例（不同项目/不同端口），命令行都叫 `node server.mjs`：

- `pgrep -f 'node server.mjs'` 会同时命中 `sh -c node server.mjs` 包装进程和真正的 node 进程，也会命中别的 athena 实例。杀错包装层后真进程仍占着端口，新进程 EADDRINUSE 静默退出，curl 继续被旧进程应答 —— 表现是「代码改了却没生效」。
- 精确定位：遍历候选 PID，用 `readlink /proc/<pid>/cwd` 匹配项目目录 **且** 读 `/proc/<pid>/environ` 里的 `PORT=` 匹配目标端口，两个都对上才是目标。
- 杀目标 node 连同它的 `sh -c` 父进程；轮询 `/proc/net/tcp` 里端口的十六进制条目（3217 → `:0C91`）确认释放后再启动。
- 启动沿用原进程环境变量（从 `/proc/<pid>/environ` 读），只去掉访问码 hash 那一项；密钥只传文件路径（600），不进命令行、不回显。用 `setsid` 脱离会话，避免随 agent 退出被杀。日志重定向独立文件，起来后 `tail` 确认 ready。
- 关键：改源码不重启 = 内存里还是旧代码；重启但没改源码里由密钥派生的校验 = 校验依旧挂载。

## 验证阶梯（缺一不可）

1. `curl /api/config` → 标记为 `false`；公网入口同值。
2. 无访问码 POST 受保护接口 → **403**（到达路由层，只差 same-origin 等头）说明校验已撤；**401** 说明还被挡。
3. 带齐正常请求头做一次真调用 → 200 且有正文。只看 401 变 403 不够，要一次真的成功调用才算「免密可用」。
4. 有账本/额度计数的服务，记调用前后计数，确认只多预期那几次。

## 「能不能用某平台部署」这类质疑

用户问「GitHub Pages 能不能部署」时，别凭平台常识一刀切。先读项目结构：有没有 `server.mjs` 这类后端、前端怎么调 API（`grep fetch src/`）。结论按两半给：纯静态 dist 能托管且地址固定，但依赖后端密钥的 AI 接口跑不了 —— 说清「能放壳、不能用核心功能」，不夸大也不一口回绝。
