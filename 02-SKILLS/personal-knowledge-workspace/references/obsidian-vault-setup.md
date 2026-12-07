# Obsidian 客户端与 Vault 的部署边界

## 先把边界说清楚（用户几乎一定会问"你不就装在服务器上吗"）

| | 在哪 | 干什么 |
|---|---|---|
| **Vault（库）** | 服务器上的 Markdown 目录 | 存 md、双链、frontmatter、`.obsidian/` 配置 |
| **Git** | 服务器 → 私有远端 | 版本、跨机副本 |
| **Obsidian（客户端）** | **用户自己的电脑/手机** | 只是阅读器：点链接、看图谱、全文搜 |

Obsidian 是 Electron 桌面程序，**没有 headless 版本**；容器里通常无图形界面、无 sudo → 装不上，装了也起不来。这不是缺陷：**库已经建好了，缺的只是用户设备上的一个阅读器。**

类比：仓库在 GitHub 上，但手机上要装 App 才看得见；App 不是 GitHub 本身。

## 给用户的三档方案（按成本从低到高）

1. **零安装**：直接看 GitHub 网页（私有仓库登录即可）。md 渲染、目录跳转都有，缺点是双链点不动、没图谱。
2. **电脑装客户端**（体验最好）：
   ```bash
   git clone https://github.com/<user>/<vault>
   ```
   装 Obsidian → "打开文件夹作为仓库" → 选 clone 下来的目录。
3. **手机装客户端**：同步要配 Obsidian Git 插件或 Working Copy，麻烦，非必需。

**建议先走第 1 档**——今天就能看，觉得"链接点不动太烦"再升级。不要让用户在没看过内容之前先折腾安装。

## 预置 `.obsidian/`（否则第一次打开是一堆默认设置）

```json
// .obsidian/app.json
{
  "attachmentFolderPath": "08_System/assets",
  "newFileLocation": "folder",
  "newFileFolderPath": "00_Inbox",
  "alwaysUpdateLinks": true,
  "showUnsupportedFiles": false,
  "promptDelete": true,
  "trashOption": "local"
}
```

```json
// .obsidian/appearance.json
{ "baseFontSize": 16, "theme": "obsidian" }
```

```json
// .obsidian/core-plugins.json
{
  "file-explorer": true, "global-search": true, "switcher": true,
  "graph": true, "backlink": true, "outgoing-link": true,
  "tag-pane": true, "page-preview": true, "templates": true,
  "outline": true, "word-count": true, "file-recovery": true,
  "canvas": true, "properties": true, "daily-notes": false
}
```

配套：附件目录要先建出来并放一份 README 说明"为什么集中放、命名规则"。

**`.obsidian/workspace.json` 与 `.obsidian/cache` 必须留在 `.gitignore` 里**——那是每台设备各自的窗口布局与索引缓存，提交了会互相打架，而且每次打开都产生一次无意义 diff。

## 兼容性自检（建完库先跑，别等用户打开才发现）

| 检查 | 判据 |
|---|---|
| frontmatter 合法 | 每个 `---…---` 块的每行形如 `key: value` 或以 `- ` 开头的列表项 |
| 文件名无敏感字符 | `* ? < > \| : " \\` 全部不出现（否则双链建不起来） |
| 双链目标在库内 | 解析 `[[target]]` 的 target，按 Vault 根相对找 `target` 或 `target.md` |
| 无 frontmatter 的文件 | 正常，Obsidian 照样能打开，不必强补 |

死链检查要跳过围栏代码块与行内代码，否则文档里的语法示例（`[[文件]]`）会全被误报。`grep`/`rg` 不能用——它们不知道链接相对哪个文件解析。
