# 反代页面汉化 / nginx sub_filter 注入脚本配方

适用于：上游是只读镜像或前端打包产物（改不了或不想改），要把网页界面改成中文，或给页面脚一块公共 JS。

## 1. 先判：上游是不是已经有 i18n

```bash
grep -o 'localStorage\.[gs]etItem([^)]*)' /opt/hermes/hermes_cli/web_dist/assets/*.js | head
# Hermes dashboard：i18n-DMVSNUSb.js 里 M=`hermes-locale`，语言表含 zh=`简体中文`
```

已有 i18n 的话，**只设默认值，不碰文案**：在 `<head>` 里插一行经典脚本（比 module 早执行，module 默认 defer）：

```js
try{ if(!localStorage.getItem('hermes-locale')) localStorage.setItem('hermes-locale','zh'); }catch(e){}
```

只在 key 缺失时写，用户手动切回英文后不被覆盖。确认 i18n 的读取函数会校验 locale 在支持列表里（Hermes 是 `A.includes(e)`，`zh` 在列表里）。

## 2. nginx 注入

在目标 `location /<前缀>/ {` 里追加：

```nginx
proxy_set_header Accept-Encoding "";
sub_filter '</head>' '<script src="/<前缀>/zh.js"></script></head>';
sub_filter_once on;
```

- 不要写 `sub_filter_types text/html;`——它是默认值，写了 `nginx -t` 会报 `duplicate MIME type "text/html"`（无大害但碍眼）。
- 上游为 gzip 时 sub_filter 匹配不到，`Accept-Encoding ""` 必须加。
- 注入点用 `</head>`（SPA index 与登录页都有）；`sub_filter_once on` 避免多处 `</head>` 重复插。
- nginx 自己生成的 401/403 错误页也会被注入——别把 401 页里的 `<script src="...zh.js">` 当成“登录页已生效”。

静态脚本要放 **nginx worker（www-data）可读** 的目录，不要放 `/opt/...`（常见 750 hermes:hermes）：

```nginx
location = /hermes/zh.js {
    alias /var/www/hermeszh/zh.js;   # 目录 755 / 文件 644
    default_type application/javascript;
    add_header Cache-Control "no-cache";
}
```

`location =` 精确匹配不继承 `/hermes/` 的 `auth_basic`，脚本免登录可取；需要的话自己加。

## 3. 登录页（SSR）的 DOM 词典

SPA 之外的服务端渲染页（登录页）不走 i18n，在同一个 zh.js 里判 `!document.getElementById('root')`，做 text-node 词典：

- 收集页面上全部文案（标题/tagline/表单 label/按钮/footer），做 `英文原句 -> 中文` 精确匹配（`node.nodeValue.trim()`）。
- 标题、`<title>`、属性（title/aria-label/placeholder）单独处理。
- JS 事后填进 `.form-error` 的报错文案不会在 DOMContentLoaded 时存在，要对 `.form-error` 挂 MutationObserver 再翻。
- 品牌名（Nous Research）不翻；`document.documentElement.lang = 'zh-CN'`。

## 4. 验证与回滚

```bash
# 1) 脚本本身 200 且是 JS
grep -c 'zh.js' <(curl -s -u 'wb:<pwd>' http://<host>/hermes/login)   # 应是 1
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' http://<host>/hermes/zh.js
# 2) 登录后 SPA index 也注入了（POST /hermes/auth/password-login → cookie）
curl -s -u 'wb:<pwd>' -b jar.txt http://<host>/hermes/ | grep -c 'zh.js'
```

- 改前 `cp deploy.conf deploy.conf.bak-<语义>-<时间戳>`；nginx 脚本改完先 `nginx -t`，不过就 cp 回备份。
- 回滚 = 把备份装回去 + `systemctl reload nginx`；新删 `/var/www/xxx/zh.js`。
- 验收要注意 nginx basic auth 与应用本身登录是两层：`-u wb:<nginx 口令>` 过了 nginx，再用 `POST /auth/password-login {"provider":"basic","username":"admin","password":"..."}` 拿应用 cookie，两套凭据都从凭据本取，不要猜。

## 5. 已知实例：Hermes dashboard

- 静态目录 `/opt/hermes/hermes_cli/web_dist`（容器镜像内，root 所有，不要动）；nginx 在宿主机，改 `deploy.conf` + `/var/www/hermeszh/zh.js`，容器重建/升级不丢。
- SPA 自带语言菜单（右上角）：切英文会写 `hermes-locale=en`，我们的默认值不再覆盖。
- 登录页由 `hermes_cli/dashboard_auth/login_page.py` 服务端渲染，文案是硬编码英文；不动 Python，做 DOM 词典即可。
- 验证点：nginx 401 页会被注入造成错觉；旧浏览器 tab 可能还缓存旧 HTML，让用户刷一次。
