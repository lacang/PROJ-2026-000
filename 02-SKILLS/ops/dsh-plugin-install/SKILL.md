---
name: dsh-plugin-install
description: "给服务器/Mac 的 DSH profile 装卸插件（含 super-agent）"
version: 1.0.0
author: hermes-agent
license: MIT
metadata:
  hermes:
    tags: [dsh, plugin, super-agent, mac]
    related_skills: [dsh-mobile-app-connect, weixin-dsh-bridge]
---

# DSH 插件安装（服务器 web profile / Mac 桌面端）

## When to Use / 何时用
用户要在 DSH 里加插件（如 `TianzeLuo/dsh-super-agent`「超级智能体」），或插件升级后要重装/换版本。

## 先盘清有哪几个 DSH
- 服务器：`DSH_HOME=<本机凭据文件>`（进程环境里就是这个）；`profiles/` 下 web、headless、acp、sdk、sdk-minimal、c152-feiyu-lab。**只有 web 是 web 面板类**（headless / c152-feiyu-lab 只有 dsh-base / dsh-feiyu，没有 webServer，web 类插件装了没面板也不适用）。
- Mac：`/Users/xuanbo/.dsh/profiles/` 有 desktop（App 用）、web、headless。Mac 没有全局 node/pnpm/dsh，要用 App 自带的 CLI：`"/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh"`（实测 0.3.0-rc.4 可跑 `plugin` 子命令，会调 App 内置 pnpm 11.28.5）。
- 服务器 DSH 版本 0.2.2-rc.5；Mac App 0.3.0-rc.4。

## 安装命令（先备份 package.json）

服务器：
```bash
export DSH_HOME=<本机凭据文件> PATH=<本机凭据文件>/bin:$PATH
cp -a <本机凭据文件>/profiles/web/package.json <本机凭据文件>/profiles/web/package.json.bak-$(date +%Y%m%d)-<tag>
export http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890
cd <本机凭据文件>/profiles/web
dsh plugin --profile web add github:TianzeLuo/dsh-super-agent
```

Mac：
```bash
cp -a ~/.dsh/profiles/desktop/package.json ~/.dsh/profiles/desktop/package.json.bak-$(date +%Y%m%d)-<tag>
cd ~/.dsh/profiles/desktop && "/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" plugin --profile desktop add github:TianzeLuo/dsh-super-agent
```
（Mac 的 web profile 同法换 `--profile web`。）

## 坑
- 插件市场页面（dsh-plugin 社区市场）「系统诊断」三条通道全红 / 收录 0 款不一定是本机网络：先看 `~/.dsh/profiles/<profile>/hub.log` 有没有 `diagnostics.done` 记录，再按 `dsh-plugin-management` 的「插件市场系统诊断」节复查。
- **服务器不设 `DSH_HOME=<本机凭据文件>` 会把插件装到 `/opt/data/home/.dsh/profiles/web`（HOME=/opt/data/home），并报 `ERR_PNPM_UNEXPECTED_STORE`（v10 vs v11 store）**。那个目录是废弃副本，别去修它；设对 DSH_HOME 后 48 秒装完。
- github 源插件走 `github:` 前缀；pnpm 可能提示 allowBuilds，按它打印的 key 加到 profile 的 `pnpm-workspace.yaml` 再跑。
- 装完 `package.json` dependencies 和 `dsh.profile.bundles` 里都应有该包；`node_modules/<pkg>` 存在。
- **必须重启对应进程才生效**：服务器 `dsh web` 走 `/opt/data/cache/start_dsh.sh`（kill 旧 pid 后跑，别 `pkill -f` 匹配到自己）；Mac 重启 App。用户说「等我说了再重启」就老实等着，只装不重启。
- 装完 `Packages: +1 -17` 之类不代表删了旧包，diff package.json 只看新增那一行即可；`node_modules/@deepseek-ai` 目录仍在就没事。

## 已完成记录
- 2026-12-24：`dsh-super-agent` 0.19.0 装到 服务器 web、Mac desktop、Mac web 三个 profile，未重启（等用户命令）。
