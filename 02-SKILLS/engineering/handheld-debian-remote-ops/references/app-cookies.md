# 掌机应用的登录态 cookie

## ZeroTube（YouTube 播放）
- 读 `~/.config/zerotube/cookies.txt`，Netscape 格式，权限 0600，只保留 YouTube/Google 行。
- 登录页显示的 `http://<掌机IP>:8791/` 是让用户网页粘贴 cookie 的入口；直接 scp 把 `cookies.txt` 放到上面的路径等效，不用走网页、也不用起 helper 服务。
- 验证：`python3 -c "exec(open('/usr/lib/zerotube/zerotube-helper.py').read().split('if __name__')[0]); print(signed_in())"` 返回 True 才算登录成功。helper 在 `/usr/lib/zerotube/zerotube-helper.py`。
- 放文件前先备份旧的（`.bak.<时间戳>`）；`Sign out` 会删这个文件。
- cookie 从哪来：见 `remote-browser-cdp-ops` 技能的 `references/cookie-export-via-cdp.md`（用户浏览器已登录时走 CDP，别碰钥匙串）。
