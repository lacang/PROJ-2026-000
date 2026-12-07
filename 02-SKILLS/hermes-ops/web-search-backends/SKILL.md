---
name: web-search-backends
category: hermes-ops
description: "Use when changing the agent's search/extract backend."
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [搜索, 抓取, plugin, DeepSeek, context-engineering]
    related_skills: [hermes-runtime-diagnostics, github-repo-research]
---

# 搜索与抓取后端：选、接、验

## When to Use

- 现成的 `web_search` / `web_extract` 中文结果肉、抓取被墙或太慢，要换后端
- 要往 Hermes 里注册一个自定义 web provider 插件
- 用户问“网页版和 API 差在哪”“能不能把某家的搜索接进来”

**判断口径**：网页版和 API 的差距主要在**应用层上下文工程**（每轮插时间、短系统提示、联网搜索、网页抓取），不在权重。优先补“能搜、能读、带出处”，而不是换模型。这一点要直说，别把“换模型”当方案报上去。

## 0. 先量，再换

同一个 query 对比三件事：**结果条数、摘要长度、中文命中质量**（有没有日期、站点、原文片段）。

判据：默认后端返回 `title + url + 一句话摘要`；DeepSeek 自研搜索返回 `snippet/summary`（几百字）、`rerank_score`、`authority`、`date`、`site_name`。拿中文长尾 query 比，不要拿“北京天气”比。

## 1. 接入顺序（四步，不要跳）

1. **先用 curl 打通接口**，拿到真实返回。没打通就写 provider，等于把网络问题伪装成代码问题。
2. **用 python 直接实例化 provider 跑一次** `search()` / `extract()`，看返回齐不齐（`search_ok` 要 `title/url/description`；`extract` 要 `document(url,title,content)`）。
3. **写配置钉住能力**：`web.search_backend` 与 `web.extract_backend` 分开写（只钉一个不会顺带改另一个）；配置里没有 `web:` 块就自己补一块。
4. **新开会话才生效**：插件在后端启动时被发现。先告诉用户什么时候生效，别让他试了以为没接上。

## 2. Hermes 的 provider 契约

- 位置：`$HERMES_HOME/plugins/web-<名字>/`，`provider.py` 写一个类，基底 `from plugins.web._common import BaseWebSearchProvider`。
- 必声明：`NAME`（配置里的键）、`DISPLAY_NAME`、`EXTRACT = True`（同时提供抓取）。
- `search(query, limit)` 返回 `search_ok([{title, url, description, position}, ...])`；失败返回 `search_fail(原因)`，**不要抛异常**，让工具层把失败当数据。
- `extract(urls)` 是 `async`，每个 URL 返回 `document(url, title, content)` 或 `page_error(url, 原因)`。
- 密钥一律 `provider_env("XXX_API_KEY")` 读，不硬编码、不打印。

**半成品插件不要留在 `plugins/` 里**：它参与发现，一个坏 import 能让整个后端启动报错。先写 scratch，验证过再移进去。

## 3. 已验证可用：DeepSeek Search / Fetch

接口、参数、返回字段、计费与坑见 `references/deepseek-search-fetch.md`。要点：

- `POST https://api.deepseek.com/v1/tools/search` 与 `/v1/tools/fetch`，Bearer 鉴权，**复用模型 key**。
- 中文搜索质量明显高于通用聚合；fetch 直接把网页转 Markdown，单页通常亚秒级。
- 两个接口按次计费；模型调用内触发的服务端搜索另有免费政策，以公告为准，不要自行推算。

## 4. 坑

- **坑：拿 `extra_body` 往模型请求里塞供应商侧工具。** Hermes 有自己的工具循环；供应商侧 server tool 要完整处理工具块与签名回传，改错一处整段对话就 400。**先换工具后端，不要改模型请求路径。**
- **坑：只换搜索不换抓取。** 搜索再好，抓回来的正文带满导航壳也没用；`EXTRACT = True` 一起给，两件事一起验。
- **坑：拿一次结果就下结论。** 旧、新后端各跑同一个中文长尾 query，把条数、摘要长度、是否带日期/站点并排报；说“更好”之前先有对照。
- **坑：把“配置里写了”当“已经生效”。** 插件发现发生在启动，改完要新开会话验证，以工具真实返回为准。
