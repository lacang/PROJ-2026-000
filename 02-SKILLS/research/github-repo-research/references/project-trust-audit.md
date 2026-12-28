---
title: 开源项目/App「靠谱吗」信任审计
type: reference
topic: 用户问被推荐的开源项目、安卓工具、APK 是否靠谱/安全/能不能装时的证据链与结论写法
---

# 开源项目 / App 信任审计

## 何时用

用户甩来一个被短视频/榜单推荐的工具（GitHub 项目、安卓 App、APK），接着问「这玩意靠谱吗」「安全吗」「能不能装」。交付 = 证据 + 结论，不是复述 README；只查 star 数就答「靠谱」等于没查。

## 核查顺序（一条链做完）

### 1. 身份与活跃度（GitHub API，带 `<本机凭据文件>`）

- owner：`GET /users/<login>` → `created_at`、`public_repos`、`followers`、`bio`、`company`。账号几个月新、仓库很少 = 独立开发者；profile 里 company/location 填大厂（如 Apple Inc / Cupertino）多是玩梗，不当证据也不当黑点。
- repo：`GET /repos/<o>/<r>` → `fork`/`parent`、`created_at`/`pushed_at`、`size`、`stargazers_count`、`forks_count`、`subscribers_count`、`open_issues_count`、`topics`。
- 人数与提交量：`GET /repos/<o>/<r>/contributors`；提交总数看 `GET .../commits?per_page=1` 响应头 `Link` 里 `rel="last"` 的 page 数（不要全拉）。
- issues：`/issues?state=all`（有没有人报毒/报 bug/报兼容问题）；releases：`/releases?per_page=30`，把各 asset 的 `download_count` 求和 = 累计下载量；tags 列表看发版节奏。
- CI：tarball 里 `ls -a .github` 看有没有 `workflows/`。**没有 CI = release 二进制是作者本地编的，无法证明二进制等于源码**——这条必须写进结论，不是小点。

### 2. 源码扫描（仓库小就整包拉，别逐文件）

```bash
curl -sL -m 180 -H "Authorization: Bearer $TOK" -o x.tar.gz \
  https://codeload.github.com/<o>/<r>/tar.gz/refs/heads/main
tar xzf x.tar.gz -C src --strip-components=1
```

然后在 `src/` 里 grep：

- 外联 URL：`grep -rhoE "https?://[a-zA-Z0-9._~:/?#@&'()*+,;=%-]+" --include=*.kt --include=*.java --include=*.xml --include=*.sh --include=*.gradle . | sort | uniq -c | sort -rn` → 看有没有非官方域名、短链、上传/统计端点。
- 埋点 SDK：`grep -rliE "firebase|umeng|bugly|analytics|telemetry|sentry|crashlytics"`。
- 二进制：`find . -type f \( -name '*.jar' -o -name '*.so' -o -name '*.dex' -o -name '*.aar' \)` → 只有 `gradle-wrapper.jar` 属正常；来路不明的 jar/so 单独看。
- 权限：`grep -rh uses-permission --include=AndroidManifest.xml . | sort | uniq -c`。
- 危险 shell：`grep -rnE '"(rm -rf|pm uninstall|pm disable|settings put|su -c)'`。
- 出处与许可：读 `NOTICE` / `LICENSE` / README 的「基于 X」段——fork 要写明基于谁哪个 commit、随附的 API 许可是否保留；`SECURITY.md` 还是 GitHub 模板没填 = 项目还嫩。

### 3. APK 二进制核验（Android 工具必做）

- 下载源：GitHub release asset 在国内常慢到超时（`curl` 退出码 28 就换源，别判「下载失败」）。Gitee 发行页：`curl -sL "https://gitee.com/api/v5/repos/<o>/<r>/releases/latest"` 拿 `assets[].browser_download_url`，下完再和 GitHub 发布的 `.sha256` 对。
- 哈希：`sha256sum x.apk` 对比官方 `.sha256`，必须一致。
- 证书：`unzip -p x.apk META-INF/*.RSA > cert.der && openssl pkcs7 -inform DER -in cert.der -print_certs -noout` → 看 subject；自签 CN=作者名属正常，Android debug 模板里的 `O=Google Inc.` 不代表 Google 签的。
- dex 扫描（Python zipfile，不用 apktool）：把所有 `classes*.dex`（及 `assets/*.dex` 这类内嵌 dex）拼成 bytes，`re.findall(rb'https?://[a-zA-Z0-9._~:/?#@&()*+,;=%-]{4,120}', dex)` 列外联域名；再搜 firebase/umeng/bugly/admob/pangle/gdt/bytedance 等 tracker 关键字；列 `lib/*/*.so` 看原生库。
- 更新通道：读代码里更新检查逻辑（是否同源/域名白名单校验、是否自动下载安装、有没有校验哈希）。

### 4. 社区与渠道旁证（web_search）

- 搜「<名> 靠谱 / 报毒 / 评价 / 翻车」；命中的多是 APK 聚合下载站（cr173 / 3h3 / 9k9k / 骑士助手之类）→ 说明已被搬运，提醒只认 GitHub releases / 官方镜像并核 sha256。
- 评论区/issue 里的实测反馈（主力机银行 App 报错、删组件后手机异常）比 README 可信。

### 5. 结论怎么写（聊天里 8–12 行，白话）

- 分两栏：**靠谱的地方**（开源许可与出处写明、源码无埋点、APK 哈希一致、持续更新）与**不靠谱的地方**（建仓短/单人、无 CI 二进制不可复现、配套闭源 App 才是变现、插件能跑 shell 脚本、第三方下载站已搬运）。
- 最后一句可执行结论（如「备用机可试，主力机别装」）+ 下载渠道纪律（只认 GitHub releases / 官方镜像并核 sha256）。
- 台账补一条「靠谱度复查」bullet：查了什么、结论、日期；workspace 仓 `git commit`。
- **点名闭源配套 App**：README 推你去的那个闭源应用（只发国内镜像、不在 GitHub）才是变现/引流端，开源项目是招牌。

## 坑

- star 涨得快不代表被审计过；建仓几天、单人提交、几百 star 是正常增长，结论里写「无独立审计」。
- 「无 CI」直接决定能否证明 release=源码，别略过。
- 说了「扫过源码」就要能报出 grep 了什么、发现了什么；没读代码前不说「看起来安全」。
- 视频作者主页写「主页获取」是引流，不等于官方发行渠道；官方渠道是仓库 releases 或 README 写的发行页。
- 下载超时是网络问题不是文件不可得：换镜像拿同一文件，用官方哈希坐实是同一个文件。
