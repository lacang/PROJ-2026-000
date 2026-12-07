# 密钥 / API 汇总页（自托管，单页 + Basic Auth）

场景：密钥散在 `.env`、多个 `600` 权限的点文件、OAuth token.json 里，用户要「汇总到同一个页面」。交付物是一个手机能看的静态页，不是聊天里的 key 列表。

## 设计约束

1. **脚本只存清单，不存明文。** 生成器里只有「名称 → 来源路径 → 用途」的对照表，值在渲染那一刻从原文件读。这样脚本可以进 git，页面不能。
2. **一张卡三行**：值（可复制）、用途（哪个服务、对应网址）、来源（哪个文件，方便轮换时改对地方）。
3. **默认可见、一键全局遮蔽。** 加 `body.hide code{filter:blur(5px)}`，顶部一个切换按钮。他在地铁上打开时能一键糊掉。
4. **缺值显式标红**，不要静默跳过——缺项就是配置错了。
5. **服务入口类密钥要和网址写在同一行**，否则他拿到口令也不知道往哪儿输。

## 生成器骨架

```python
GROUPS = [
    ("一、模型与推理 API", [
        ("DeepSeek API Key", env("DEEPSEEK_API_KEY"), "<本机凭据文件>", "主模型；platform.deepseek.com"),
    ]),
    ("二、服务器入口口令", [
        ("网页工作台 /wb/", f(".wb_pass"), "<本机凭据文件>", "用户 wb；http://<ip>/wb/"),
    ]),
    # 三、数据源与推送 / 四、网盘与备份
]
```

- `f(name)` 读 `/opt/data/<name>` 去空白，空串当 None；`env(key)` 扫 `.env` 的同名前缀行。
- 渲染后做一次自检：`sum(1 for g in GROUPS for it in g[1] if not it[1]) == 0`，非零就在输出里报出缺的是哪几条。
- 页尾写生成时间与总条数，方便判断是不是陈旧副本。

## 部署（宿主机 nginx 已有一个总入口时）

1. 生成到本地临时件，`ssh ... "mkdir -p /srv/www/keys && cat > /srv/www/keys/index.html"` + `chmod 644`（走 stdin 重定向，不 scp 临时目录）。
2. 在**已生效**的 conf 里插一个 location，复用既有 htpasswd：

```nginx
location /keys/ {
    auth_basic "vault";
    auth_basic_user_file /etc/nginx/.wb_htpasswd;
    alias /srv/www/keys/;
    index index.html;
}
```

3. 插入用「锚点 + 幂等守卫」：`if 'location /keys/' not in s:` 才插，插在 `location /wb/ {` 之前；先 `cp deploy.conf deploy.conf.bak-<时间戳>`，再 `nginx -t`、`systemctl reload nginx`。
4. `alias` 不要配 `try_files`（会按 URI 拼错路径）；单页只给 `index index.html`。

## 验收（缺一不可）

```bash
PW=$(cat <本机凭据文件>)
curl -s -o /dev/null -w '%{http_code}\n' http://<ip>/keys/                     # 必须 401
curl -s -o /dev/null -w '%{http_code}\n' -u wb:$PW http://<ip>/keys/           # 必须 200
curl -s -u wb:$PW http://<ip>/keys/ | grep -c "class='card"                    # 条目数
curl -s -u wb:$PW http://<ip>/keys/ | grep -c "当前读不到"                     # 必须 0
```

再用手机宽度截图看一次排版（390×844），这类页面十次有八次是长值溢出把卡片撑破。

## 交付话术要点

- 先给链接和用户名，口令说「和你工作台那个一样」，不在聊天里复述。
- 说清风险一句：这一页等于全部钥匙，别截图外发。
- 给「手机丢了先改哪四类」的清单：入口口令、控制台口令、模型 key、代码托管 PAT。
- 页面上凡是「只在本机有一份」的密钥（备份加密口令这类），当场提醒他复制到手机密码管理器——顺手关掉一个真实隐患。
