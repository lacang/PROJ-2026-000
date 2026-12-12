# 服务器端独立工作台页（iframe 嵌 token 认证的 web 应用）

给一个 token 认证、公网上已有入口的 web 应用（如 DSH `/dsh/`）配一个「单独、漂亮、有任务卡」的自建页面。核心是模板 + 生成脚本 + nginx alias + 同域 iframe，不碰官方前端源码。

## 三步生成

1. `scripts/ds_template.html`：单文件、内联 CSS/JS，token 位置留 `__TOKEN__` 占位符。左侧任务卡（`data-prompt` → 点击复制），右侧 `<iframe id="fr" src="/dsh/?token=__TOKEN__">`；手机端两个 tab 切 `.pane`。
2. `scripts/gen_ds_page.py`：正则 `token=([A-Za-z0-9_-]+)` 从 `/root/.dsh_url` 读 token，`str.replace('__TOKEN__', tok)`，写 `/srv/www/ds/index.html`。容器开发视角 `/opt/data/scripts`，宿主机执行视角 `/opt/hermes-agent/data/scripts`（bind mount），同一份文件两处可见。
3. nginx（宿主机，先 `cp deploy.conf deploy.conf.bak-$(date +%s)`）：`location = /ds { return 301 /ds/; }` + `location /ds/ { alias /srv/www/ds/; index index.html; }`；`nginx -t` + reload。插入前判重，脚本幂等，别插进错的 server 块。

## token 自动同步

- `dsh web` 每次重启换 token。启动脚本（`start_dsh.sh`）里轮询日志最多 30 秒抓 `token=`，写容器 `<本机凭据文件>` + 宿主机 `/root/.dsh_url`（600），再调用生成脚本重生页面。固定 `sleep 2` 会抓空、`tail -1` 会抓到旧值或重试行。
- 清理旧进程要精确 PID：`pkill -f 'dsh web'` 会匹配到执行它的 bash 自己并返回 `exit -15`；用 `pgrep`/`ps -eo pid,args | grep ...` 取 PID 再 `kill`，同时确认 loopback 转发进程没残留占端口，否则新实例 `EADDRINUSE` 起来、日志被重试刷屏、token 永远抓不到。
- iframe src 带 token 访问 `/dsh/?token=...`：首包 303 + `Set-Cookie`，浏览器/iframe 自动带 cookie 后 200。curl 不带 cookie jar 会假 401，用 `curl -c jar -b jar -L -o /dev/null -w '%{http_code}'`。

## 去掉官方前端的毛玻璃

- 同域 iframe 才能读 `contentDocument`；`/ds/` 与 `/dsh/` 同 host 满足同源。
- `frame.onload` 后注入 `style#no-blur`：`*{backdrop-filter:none!important;-webkit-backdrop-filter:none!important}` 到 `frame.contentDocument.head`；`setTimeout(deblur,400)` + `setTimeout(deblur,1500)` 覆盖异步样式。官方 CSS 里的 `backdrop-filter` 有多处，只靠外层页面写规则管不到 iframe 内部。
- 用户偏好：给这个用户做的页面一律零毛玻璃（blur 拖内存、老机器发热），用实色 + 实边框。

## 验证（headless 浏览器打公网 IP 会拿到离线恐龙页，别据此改前端）

- `curl` 状态码 + 标题 + 关键文案 + token 注入计数：`curl -s http://<host>/ds/ | grep -ao '工作台'`；`grep -ao 'token=[A-Za-z0-9_-]*'` 有值；`grep -ao 'backdrop-filter:none'` 存在。
- 内联 JS 抽出来 `node --check` 过语法。
- cookie 流程端到端：`curl -c jar -D - -o /dev/null '<host>/dsh/?token=...'` 看 303 + Set-Cookie，再 `curl -b jar -L -o /dev/null -w '%{http_code}'` 看 200。
- 本机 `curl 127.0.0.1/<path>` 与公网各打一次；容器内打公网 IP 可能被透明代理污染成别处的响应，判活只认服务器本机和同 server 块另一个端口，详见 `nginx-service-gateway` 的对应坑。
- 截图取证拿不到时就用上面的 curl 三件套替代，不要反复换浏览器会话或据此改动前端。
