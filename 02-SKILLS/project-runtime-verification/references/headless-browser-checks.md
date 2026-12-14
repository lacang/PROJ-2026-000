# 无头浏览器验证前端项目

## 先记住一句

**“页面空白”和“页面坏了”是两回事。** 在无图形界面环境里，渲染、字体、Service Worker 都会伪造出“坏了”的假象。下面的四步判定法能把它们区分开。

## 坑一：`innerText` 返回空串（最常导致误判）

`innerText` 返回的是**渲染后可见文本**，依赖布局与字体。容器缺中文字体时，字形缺失，它退化为 `''`——于是 DOM 明明有 5 万字符，你用 `innerText` 断言就是“渲染失败”。

```js
// 错：无头环境里可能返回 ''
element.innerText
// 对：直接读 DOM 文本节点，与渲染无关
element.textContent
```

同理，**`document.body.innerText.length` 不能用来判断页面是否有内容**。

## 坑二：截图里的中文全是 □□□

同一原因：容器没有 CJK 字体。不是编码问题、不是页面问题。

- **不要用截图看字。** 截图只能用来看布局、元素是否成形、颜色是否正常。
- 要真的核对中文文案时只有两条路：装字体（`fonts-noto-cjk`，无 sudo 时往往做不到），或改读 `textContent`。

## 坑三：Service Worker 首访会自己 reload 一次

装载 SW 后 `controllerchange` 常会触发一次 `location.reload()`。在那一刷的窗口里断言，会读到初始占位值（版本号显示 `v—`、列表为空、布局半落位）。

**正确等待**：轮询到 `performance.timeOrigin` 连续两次相同（间隔 1–2 秒）再断言。

```python
t0 = time.time(); last, stable = None, 0
while time.time() - t0 < 25:
    o = js("performance.timeOrigin")
    if o == last:
        stable += 1
        if stable >= 2: break
    else:
        stable = 0; last = o
    time.sleep(1.2)
```

## 坑四：`readyState` 长期停在 `interactive`

不代表页面坏了。有子资源未完成时 `load` 不触发，状态就停在 `interactive`。**不要拿 `readyState === 'complete'` 当唯一判据。**

## 坑五：网络慢 → 把“还没下完”当成“功能缺失”

首次访问要拉几百 KB 到几 MB 的 vendor 包。容器出口带宽可能很窄（尤其是 CDN），十几秒才下完。急着断言就会得到“容器全空”的假结论。

先看资源是否都完成：

```js
performance.getEntriesByType('resource')
  .map(e => ({name: e.name.split('/').pop(), done: e.responseEnd > 0,
              kb: Math.round(e.transferSize/1024), ms: Math.round(e.duration)}))
```

`transferSize === 0` 且 `duration` 很短 = 命中缓存；`responseEnd === 0` = 还没下完。

## 四步判定法（页面到底坏没坏）

1. `document.body.innerHTML.length` > 0 ？→ DOM 有东西
2. 目标元素的 `textContent` 有预期内容？→ JS 跑完了
3. 截图看**布局**成形（不看字）？→ 样式与渲染正常
4. 所有 `resource` 的 `responseEnd > 0`？→ 没卡在下载

四步都过 = **页面是好的，只是没字体或没等你**。

## 附：判断可点元素与导航

- `[role=button], button, a` 能拿到大部分，但 SPA 常用 `div` + 事件委派，会漏。改用类名正则（`card|entry|quick|grid|tile|btn|chip`）扫。
- 先用 `document.querySelectorAll('[id^="view-"]')` 列出所有视图容器，再找切换函数（很多 SPA 把 router 存在模块内、没挂到 `window`，只能靠点元素触发）。
- **`el.click()` 没反应就换真鼠标，别继续调选择器。** 事件委派在 `pointerdown/pointerup` 上的卡片，合成 `click()` 不触发，表现是“点完页面一点没变”，很容易被误读成页面坏了。拿到元素中心坐标后 `click_at_xy(x, y)`。
- **坐标要夹到视口内。** `rect.y + rect.height/2` 可能落在视口外（按钮被底边切掉一半时中心正好越界），点击静默无效。取 `min(center_y, innerHeight - 10)`，并且每次滚动后重新算——上一次的坐标不能复用。
- **`body.innerText` 里有某句话 ≠ 用户看得见。** 淡出的 toast 仍有 `display:block` 与正的高度，只有 `opacity: 0`。判可见性要 `getBoundingClientRect()` 加上 `getComputedStyle(el).opacity`，两条一起看。

## 往 React 受控输入框填值（直接 value= 不触发 onChange）

React 受控 textarea/input 的值由内部 tracker 管，直接 `el.value = "x"` 改了 DOM 却不会触发 React 的 onChange，看起来"填了没反应"、提交时还是空。用原型上的原生 setter 绕开 tracker，再派发冒泡的 `input` 事件：

```python
js("(()=>{const t=[...document.querySelectorAll('textarea')].find(e=>e.placeholder.includes('关键词'));"
   "const s=Object.getOwnPropertyDescriptor(HTMLTextAreaElement.prototype,'value').set;"
   "s.call(t, 文本); t.dispatchEvent(new Event('input',{bubbles:true}));})()")
```

先按 placeholder 或标签定位输入框再填。填完可读回 `t.value` 确认。真实推理前若页面弹 `confirm`（如"模型可能出错"提示），先 `js("window.confirm=()=>true; window.alert=()=>{}; 'ok'")` 自动确认，否则点击会卡在弹窗。

## iPhone PWA 用 CDP 模拟，真机项单独标未验证

无真机时可用 CDP 模拟移动端视口 + UA + 离线，验证到"模拟通过"这一档：

```python
cdp("Emulation.setDeviceMetricsOverride", width=390, height=844, deviceScaleFactor=3, mobile=True)
cdp("Emulation.setUserAgentOverride", userAgent="Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ... Mobile/15E148 Safari/604.1")
# 检查：manifest link 存在、'serviceWorker' in navigator、getRegistrations().length、scrollWidth<=innerWidth
# 离线重载：
cdp("Network.enable")
cdp("Network.emulateNetworkConditions", offline=True, latency=0, downloadThroughput=0, uploadThroughput=0)
goto_url(url); # 之后断言 DOM 仍有内容、textContent 非空
cdp("Network.emulateNetworkConditions", offline=False, latency=0, downloadThroughput=-1, uploadThroughput=-1)
```

**边界**："添加到主屏幕"必须在真 Safari + 可信 HTTPS 下完成，回环 http 做不了。模拟通过只能写"PWA 在 iPhone 视口/UA 下渲染与离线重载正常"，真机安装验证单独列为未测项，别声称 PWA 全通过。

## 验证的终点是“走完主流程”

登录/起盘/下单这种一步操作不够。真浏览器里走一遍**有数据产出**的流程，再用文本比对关键结果（星曜落宫、金额、行数），才能说“部署成功”。纯 `200` + 截图首屏只能证明壳子还在。

---

# 静态冒烟（不执行 JS）

定时任务里每天都要跑的，是**这一层**。它只发 HTTP 请求、不启浏览器，几秒钟跑完，能抓住部署期事故；抓不住渲染期事故。

## 断言四件套

1. 首页 HTTP 200 且字节数够（有过 `<500` 字节就是发布截断的案例）
2. 首页引用的**同源** js/css/webmanifest 逐个请求，全部 200 且非空
3. Service Worker 的缓存版本号与首页构建参数**一致**
4. 任一失败 → 打印「站点: 哪个资源: 什么状态」→ 退出码 1；全过 → 零输出

```python
REF = re.compile(r'(?:href|src)\s*=\s*["\']([^"\']+)["\']')
for m in REF.finditer(html):
    u = urljoin(base, m.group(1)).split("?")[0]
    if urlparse(u).netloc != urlparse(base).netloc: continue      # 外链不管
    if not u.endswith((".js", ".css", ".webmanifest")): continue
    # 去重后逐个 GET，断言 200 且 len(body) > 0
```

## 版本号漂移（最值钱的一条）

SW 的缓存名与首页的构建参数是两个地方，**忘了同时 bump 的表现是：新版本发布成功，老用户永远看到旧的**。这类问题用户报“我这边改了、你那边没变”，极难排查，所以值得每天自动比对。

```python
m1 = re.search(r"main\.js\?v=(\d+)", html)                    # 首页构建参数
_, sw = fetch(urljoin(base, "sw.js"))
m2 = re.search(r"CACHE\s*=\s*'qintian-v(\d+)'", sw.decode("utf-8", "ignore"))
# 两者不相等 → 报「老用户会卡在旧缓存」
```

## 这一层的边界（必须写在脚本注释和汇报里）

- 它**不执行 JS**：页面能 200、资源全在，但 JS 抛异常导致白屏，它抓不到。
- 它**不验数据**：接口返回空数组它也不知道。
- 所以结论措辞是“部署层正常”，不是“页面正常”。真要判渲染，回到上面那份四步判定法。

## 写完必须做负向测试

改成一个必然 404 的地址跑一遍，确认它会打印失败并返回非 0。**没做过负向测试的检查脚本，等于没检查。**

---

# 没有浏览器时：用 jsdom 测前端模块

要验的是"这个视图模块渲染出来的 HTML 对不对"，不是"页面在真实浏览器里好不好看"，就不必启浏览器。

## 做法

1. 把模块的 `import` 行整段删掉，前面粘一段**桩**（只提供渲染需要的形状：`$`、`escapeHtml`、数据访问函数、假的盘/牌数据）。
2. `export function` → `function`，`export {...}` 删掉，末尾再补一份 `export {...}` 只导出要调的那几个。
3. jsdom 建 DOM → `globalThis.document = dom.window.document` → `await import()` → 调渲染函数 → 对 `innerHTML` 做子串/计数断言。

```js
const dom = new JSDOM('<!doctype html><html><body></body></html>', { url: 'https://x.test/' });
globalThis.document = dom.window.document;
globalThis.localStorage = dom.window.localStorage;
const m = await import('./view_test.mjs');
const body = document.createElement('div'); body.id = 'x-body';
document.body.appendChild(body); body.innerHTML = m.renderView(); m.mountView();
assert(/标题/.test(body.innerHTML));
```

## 三个必踩的坑

- **每次都要从干净源码重新拼装测试文件。** 在上一次拼装好的产物上二次加工，会把桩和上次的 `export` 一起带进来，表现为 `SyntaxError: Identifier 'x' has already been declared`。桩单独存一个文件，用 `cat stub.mjs stripped.js > test.mjs` 拼。
- **桩里别重复声明源码已有的常量。** 同一个模块级 `const` 在桩和源码里各一份，同样是重复声明报错——拼接前先 grep 一遍符号表。
- **Node 的 `crypto` / `navigator` 是只读全局，不能赋值覆盖。** 想给 `getRandomValues` 打桩会直接 `TypeError: Cannot set property`。好处是：Node ≥ 20 自带 Web Crypto，**CSPRNG 相关代码可以不打桩、用真随机去测**。

## 随机性怎么验（不是"看着挺随机"）

统计检验，跑 5 万次：

- 全量覆盖：每个可能结果都出现过（78 张牌 → 78/78）
- 无重复：单次抽取内部无重复元素、长度恒定
- 首位分布卡方：`χ² = Σ(观测-期望)²/期望`，自由度为 n-1；落在合理区间（如 df=77 时 50–110）才算通过

**只测"能跑"不测分布，等于没验随机。**
