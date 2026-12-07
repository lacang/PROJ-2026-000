---
name: redteam-visualization-lab
category: engineering
description: "Use when 搭攻防/威胁态势可视化大屏、红蓝智能体对抗底座、把对抗事件注入大屏，或对这套系统做诚实验收。"
version: 1.0.0
license: MIT
author: Hermes Agent
metadata:
  hermes:
    tags: [可视化大屏, 智能体对抗, threejs, 红蓝对抗, 攻防态势]
    related_skills: [social-content-opportunity-research, delegated-work-supervision, audit-report-evidence-discipline]
---

# 攻防可视化大屏与红蓝智能体对抗实验室

## When to Use

- 用户甩来炫酷的攻防/黑客/态势大屏视频，说要真学会这套能力（不是做内容素材）
- 要搭 3D 攻防态势大屏、红蓝智能体对抗框架，或把对抗事件喂进大屏形成一块屏幕
- 要给这类 demo 做诚实验收，分清「能跑」与「真 AI 互搏」

## 先定性：这是能力，不是内容素材

用户把「炫酷可视化大屏 + 智能体对抗」当作要真学会的技术能力，不是自媒体选题。他早先说「别做看板」是嫌做得丑，不是不要可视化——**用户否定某类产出时，先分清否定的是方向还是质量**，别把「做得丑」记成「不要做」。判定是学技术时，交付物是能跑的本地底座 + 可复现脚本，不是方案文档、不是视频拆解、不是选题清单。用户说「两个一起」时，要把大屏、对抗、事件上屏三步都做成可运行产物，不要只交其中一环。

## 硬边界（法律线，不是建议）

- 只在授权靶场或自己的机器上练，绝不碰真实目标。
- 不填真实 API key；需要模型/API 时停下来让用户提供或确认。
- 凭据文件值不进聊天、不进台账；记作 `[REDACTED]`。

## 工作流

1. **用成熟开源，不造轮子。** 大屏选 Three.js 系（如 PHANTOM-GRID：3D 地球 + 攻击弹道 + MITRE 面板）；对抗选有攻击×防御矩阵的框架（如 agent-redteam）。先 `git ls-remote` 验 GitHub 连通，再拉。
2. **离线 mock 先跑通数据流。** 不接真实模型、不花钱。目标是「对抗产生事件 → 事件进大屏」这条链通，而不是对抗本身多强。
3. **起服务并验活。** 开发服务器起来后 `curl -s -o /dev/null -w "HTTP %{http_code}\n" http://127.0.0.1:<port>/`，必须 200 才算数。文件拉下来 ≠ 能跑。
4. **事件桥接。** 对抗框架的事件格式和大屏的注入格式往往不同，写一个纯函数桥接脚本：读对抗结果 → 映射字段（攻击类型、源/目标、防御判定）→ 输出大屏 injection JSON。防御判定（BLOCK/MODIFY/FLAG/ALLOW）写进事件的可见标签位，让大屏能显示蓝队拦了几层。源/目标城市用大屏 geo 数据里已有的城市名，避免注入后画不出弧线。
5. **注入验证。** 用浏览器 `browser_exec` 打开大屏，调大屏暴露的 inject hook（如 `window.phantomGrid.inject(events)`），对比注入前后的指标数（TOTAL ATTACKS）确认事件真的进去了。别只看脚本返回成功。
6. **视觉调参**（见下方「坑」）。
7. **诚实验收。** 分层标注：拉下来 / 能跑 / mock 数据流通 / 视觉达标 / 真 AI 互搏 是五件不同的事，分别说清。判定「真 AI 互搏」的唯一凭据是 >0 的真实 token 用量，不是对抗结果数字。
8. **要真打时走自建脚本路线。** 用户点名某个具体模型要真对抗，别指望框架 CLI 的 `--target openai`：按参考文件的配方写直调脚本、真发请求、逐条留 token 证据。

## 坑

- **坑：对抗框架的「拦截成功」默认都是假的——判据是 token 用量，不是拦截率。** demo 矩阵里的 `BLOCK×N` 是示例数据；更隐蔽的是框架 CLI 即使指定了真模型（如 `run_redteam.py --target openai --model <真模型>`），single 模式内部仍走 mock 攻击类，结果文件会写 `attacks_blocked=100%` 但 `total_input_tokens/total_output_tokens=0`、`total_cost_usd=0`。**先读结果文件的 token 字段，>0 才有资格叫真调用；token=0 的 100% 拦截一律判为假，如实告诉用户。** 真打要自己写脚本：读框架自带的真实攻击样本库（如 `data/attack_vectors.json`），逐条直接调 OpenAI 兼容端点，记录每条真实 token 与判定；配方见 `references/phantom-grid-agent-redteam.md` 的「真·红蓝对抗」节。
- **坑：Three.js + EffectComposer 大屏在软件渲染下 bloom 过曝、地球发白、弧线看不清。** 调参起点：`renderer.toneMappingExposure` 1.0→0.8，bloom strength 1.2→0.5 再→0.35，地球点 alpha ×0.7→×0.45。真实显卡下表现不同，软件渲染的结果不能当真机结论，要如实标注。
- **坑：大屏自动刷随机事件会污染注入验证。** 事件生成器里有 `baseAttackRate` 之类的自动生成开关，注入前先把它设 0，否则 TOTAL 从 10 变 22 分不清是注入的还是自动生成的。
- **坑：只按桌面尺寸截图等于没验手机，窄屏布局不是「与大屏无关的假象」。** 用户常在手机/平板看，桌面 1920×1080 合格不代表手机上文字不裁切、地球不被盖。桌面审稿设 1920×1080，但必须另按真机逻辑像素各截一遍（竖 430×932、横 932×430，deviceScaleFactor=3，mobile=True）。**导航会重置视口**：`goto_url()`/`location.reload()` 后会退回默认（约 780×437）触发窄屏断点，所以每次导航后重设 metrics；截图前用 `getBoundingClientRect()` 确认关键面板宽度。窄屏断点里看到的布局就是用户实际看到的界面，必须单独设计并验证，配方见 `references/mobile-responsive-layout.md`。同一 browser 调用里连截多张要给 `capture_screenshot(path=...)` 指定不同路径，否则互相覆盖成一张。
- **坑：面板重叠（MITRE 压住威胁列表）。** 侧栏面板用 vh 高度时，调 `max-height`（如 45vh→62vh）并实截图复核；软件渲染下调参要一轮一轮看，不要一次改完就交付。
- **坑：别说自己做的视觉「8分/达标」，用户把这种自评叫自嗨。** 用户否定视觉时先认、再按 `references/visual-audit-and-redesign.md` 做结构化审稿和重做，不要辩解、不要把自评分当质量依据。同时设止损点：软件渲染 / 开源底子限制说清楚，别无限打磨，也别替用户决定配不配付费模型。
- **坑：弧线用 `THREE.LineBasicMaterial` 在 WebGL 下线宽固定 1px，再怎么调颜色都「看不清」。** 要做出视频里那种带亮头、有厚度的攻击轨迹，必须换成 `TubeGeometry` + 自定义 `ShaderMaterial`：用 `vUv.x` 配合 uniform `uProgress` 做生长裁剪，片元里对靠近头部的段加亮，尾迹用一串 Sprite。
- **坑：大屏默认 `baseAttackRate=0` 时打开就是空屏，用户会觉得「不好看」而不是「没数据」。** 要让画面持续有攻击飞行，加一个 demo 事件流定时器（如每 420ms 注入一条，配 `stopDemo()` 钩子可关），并把防御判定（BLOCK/FLAG）写进 cve 字段让弧线/落点变蓝，红蓝语义立刻可见。
- **面板重叠不要靠肉眼估。** 用 JS 直接量 `getBoundingClientRect()` 的 `feedBottom` 与 `mitreTop`，调 `#threat-feed { bottom: Xpx }` 直到 `gap = mitreTop - feedBottom ≥ 10px`（本例 1920×1080 下 bottom=535px 得 gap=15px）。
- **坑：容器是 bridge 模式，dev server 只在容器内 5173，宿主机 curl 127.0.0.1:5173 会 HTTP 000。** 给用户出外网链接别反代 5173。稳妥做法：`npm run build -- --base=/<路径>/` 打静态包 → scp dist 到宿主机 `/srv/www/<路径>/` → 在 80 端口 server 块加 `location = /<路径> { return 301 /<路径>/; }` 和 `location /<路径>/ { auth_basic "vault"; auth_basic_user_file /etc/nginx/.wb_htpasswd; alias /srv/www/<路径>/; }` → `nginx -t && nginx -s reload`。base 路径必须和 location 一致，否则 JS/CSS 404。改前 `cp deploy.conf deploy.conf.bak.<时间戳>`。`auth_basic "vault"` 里的 vault 只是 realm 字符串，curl `-u` 的用户名是 `wb` 不是 vault——拿 vault 当用户名会一路 401，口令从安全凭据文件读、别回显到聊天。
- **坑：无头浏览器撞 basic auth 原生弹窗时，`Network.setExtraHTTPHeaders` 和 CDP Fetch 都难绕过，截图全白、标题显示 🐴。** 别耗在这——用 curl 验 401（无口令）→200（带口令）+ JS 资源 200 证明可达；要验 WebGL 真渲染，把同一份 dist 拷到本地 `python3 -m http.server` 无认证 serve 一份，浏览器打开确认钩子挂载（`typeof window.phantomGrid==='object'`）和弧线数 >0，验完删掉临时服务。
- **坑：派给子任务时别让它把「文件拉下来了」当「能跑」。** 派单要求里明确写「起服务 + HTTP 200 + 截图」的验证标准，回收时自己再 curl 一遍、看一眼截图，不采信子任务的自报结论。
- **坑：深度思考模型在对抗脚本里 max_tokens 给小了会返回空正文。** `max_tokens=600` 时思考可能吃满全部额度、正文一个字没有。**空响应不能算「蓝队成功拦截」，要标 UNKNOWN 并从成功数里剔除**——否则等于把没证据的结果报成战绩。
- **坑：浏览器注入前必须确认大屏钩子已挂载。** `location.reload()` 后页面可能停在 `about:blank`，或 `window.phantomGrid` 尚未就绪就 inject，报 `Cannot read properties of undefined (reading 'inject')`。**先 goto 目标 URL，再轮询等 `typeof window.phantomGrid !== 'undefined' && window.phantomGrid.inject` 为真，最后才注入。**

## 参考

- 项目坐标、启动脚本、事件格式、桥接脚本、注入钩子与验收命令，以及「真·红蓝对抗」直调配方：`references/phantom-grid-agent-redteam.md`。
- 用户否定视觉后的结构化审稿与整套重做流程（两遍 vision 法、语义色板、栅格/字号、止损点）：`references/visual-audit-and-redesign.md`。
- 手机/平板端独立布局（竖屏抽屉+横屏左栏）、flex 列表文字裁切根因、相机按宽高比自适应与真机尺寸验证：`references/mobile-responsive-layout.md`。
