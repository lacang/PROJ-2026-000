# 钦天监：仓库 / Pages / 8083 / 掌机 四个面，版本与口径分开答

用户问「钦天监仓库现在啥样 / 是最新的吗 / 我设备上是最新的吗」时逐面查、逐面说，别用一面代表全部。

1. **源码仓库 `lacang/PROJ-2026-002`**（旧名 `lacang/qintianjian`——GitHub API 对旧名回 301，`curl -sL` 或按 repo id 查）。本地 `/opt/data/work/qintianjian`，`git fetch origin --tags && git status -sb`。版本看 `CHANGELOG.md` 顶部、`releases/v<NNN>.json` 的 `version` / `deploy.status`。main 是网页版；**掌机版的源码在同仓 `feature/cardputer-zero` 分支的 `zero/` 目录（`zero/QA.md` 记回归），不在 main**。查掌机修了什么：`git fetch origin feature/cardputer-zero`，`git show <sha> --stat` 看它动了哪些文件；提交说明写「网页源文件没有变更」意思是该分支只改了 zero/，不等于网页没修。
2. **掌机版 `qintian-zero`（独立程序）**：`/usr/bin/qintian`，desktop `/usr/share/APPLaunch/applications/qintian.desktop`，`dpkg -l | grep -i qintian`，README 首行写版本与构建基线。**构建基线不等于落后**：跨程序版本号不可比，「设备是不是最新」按提交内容判（曾据「基线 v136」误答「掌机落后网页一版」，被用户纠正「不是一个东西」；实际掌机 0.4.1 先带了交节修法）。
3. **GitHub Pages**：`https://lacang.github.io/PROJ-2026-002/`，版本看 `sw.js` 的 `CACHE = 'qintian-v<NNN>'` 或 `index.html` 的 `main.js?v=<NNN>`。
4. **自建 8083**：`http://<服务器IP>:8083/`，文件在宿主机 `/srv/www/qintianjian/app`（`ssh -i <SSH私钥路径> root@<服务器IP>` 免密，属主 `ag:webdev`）。它和 Pages 是两次部署，**可能差一版**（见过 Pages 已 v137、8083 还停 v136——用户看到的「网页没改」就是这层）。补 8083：
   - 容器里没有 rsync，用 tar 流解到新目录再换名（不要把 rm 写进流程）：
     `ssh -i … root@… 'mkdir -p /srv/www/qintianjian/app.new'`
     `cd /opt/data/work/qintianjian/app && tar czf - . | ssh -i <SSH私钥路径> -o StrictHostKeyChecking=no root@<服务器IP> 'tar xzf - -C /srv/www/qintianjian/app.new && chown -R ag:webdev /srv/www/qintianjian/app.new'`
     `ssh … 'mv /srv/www/qintianjian/app /srv/www/qintianjian/app.bak-v<旧>-<日期> && mv /srv/www/qintianjian/app.new /srv/www/qintianjian/app'`
   - 读回 `index.html` 的 `v=<新>`、`sw.js` 的 `qintian-v<新>`，再取 8083 的 vendor bundle 用 node 实算探针（见下节）；
   - 更新台账：`06_Operations/DSH交接总册.md` 里「钦天监排盘」那行的版本号；
   - 提醒用户 PWA 有旧 sw 缓存，强刷一次才见新版。

## 交节口径：civil 还是 switchCivil

- `civilForPaipan` 出两个钟：`eff.civil`（真太阳时校正后的钟面，上海 04:03 → 03:55:06）与 `eff.switchCivil`（绝对钟面 04:03）。**年柱/月柱按节气物理瞬时、全国同时换，必须用 switchCivil**；日柱/时柱按当地真太阳时用 civil。拿 civil 比节气，月柱切点会随经度平移（经度 + 均时差能差 8 分钟）。
- v137 起的现况：`paiBazi`（八字）、`paipan`（六爻）、`paiQiMen`（奇门）年月柱走 switchCivil；v136 的 `resolvePaipanTime`（首页四柱、天时卦等共用）却拿 civil 比立春，交节后首页四柱仍停在上一个月（乙巳年 己丑月），v137 改走 switchCivil，各面统一。掌机 0.4.1 独立实现了同一原则（`zero/QA.md` 有立春前/当秒/后秒三例回归）。
- 复现探针：北京时间 2026-02-04 04:03、上海（lat 31.2304, lonEast 121.4737）、`trueSolarTime:true`，立春约 04:02 → 正确 丙午年 庚寅月（`paiBazi`/`paipan`/`paiQiMen`/`resolvePaipanTime` 全一致）；v136 的 `resolvePaipanTime` 给 乙巳/己丑。
- 用 node 验 bundle，不用开浏览器（文件后缀不是 `.mjs` 时先拷成 `.mjs` 再 import，免得 CJS/ESM 报错）：
  ```
  curl -s "<站点>/vendor/liuyao-core.js?v=137" -o /tmp/lc.mjs
  node -e "import('/tmp/lc.mjs').then(m=>{const inp={year:2026,month:2,day:4,hour:4,minute:3,second:0,gender:'男',lat:31.2304,lonEast:121.4737,trueSolarTime:true};
  const t=m.resolvePaipanTime(inp);console.log(t.yearGanZhi,t.monthGanZhi,'|',m.paiBazi(inp).year.ganZhi,m.paiBazi(inp).month.ganZhi,'|',JSON.stringify(m.paipan({...inp,yaoValues:[7,8,7,8,7,8]}).siZhu),'|',JSON.stringify(m.paiQiMen(inp).siZhu))})"
  ```
  本地仓用 `app/vendor/liuyao-core.js` 当新版基准，旧版 bundle 取 8083 现存文件存成第二个 `.mjs`，两个 `import` 并行跑同一探针，就能看出差在哪一层入口。

顺带：钦天监是用户自有项目，中文化清单里要排除（见 SKILL.md 中文化节）。
