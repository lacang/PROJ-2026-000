# 电商平台加购物车 / 备到结算页

用户要「放进购物车」「下好单我来付款」时用这份流程。共同前提：复用用户已登录的 CDP 浏览器（隧道 9223→9222），登录态靠 cookie 名确认（京东 `thor`、淘宝 `cookie2`/`sgcookie`、拼多多 `PDDAccessToken`）。加完必须回读验证，最后告诉用户购物车内容和付款入口；绝不点「提交订单 / 立即付款 / 确认支付」。

## 京东秒送（即时零售，一小时达）

入口 `hour.jd.com`，需**独立登录**（`plogin.m.jd.com?appid=2193`），与京东主站登录态不通用。

1. `PUT /json/new?https://hour.jd.com/aggregationChannel/home?...` 开标签；若跳 `plogin.m.jd.com` 登录页，让用户本人短信验证码登（滑块用户自己拖）。
2. 页面是 **Taro / React Native Web** 渲染：`element.click()` 和合成 pointer 序列完全不认，只能用 CDP `Input.dispatchMouseEvent` 发真实 mousePressed/mouseReleased。先滚动进视口再取 `getBoundingClientRect()` 中心，坐标跟随滚动重算。
3. 这是手机 H5，用 vw 单位布局。在桌面宽屏视口里会被放大错位、搜索栏尺寸算成 0、点不到。先 `Emulation.setDeviceMetricsOverride {width:390,height:844,deviceScaleFactor:1,mobile:true}` 让它按手机尺寸重排。
4. 首页是餐饮流（沙县小吃、蜜雪冰城等）；点商家卡片进店 → 商品右侧红色圆形「+」是加购按钮。按钮坐标靠 `Page.captureScreenshot` + vision 定位最稳（dpr=1 时截图像素 = CSS 像素 = `Input.dispatchMouseEvent` 坐标）。
5. 验证：底部购物车栏出现「N 件 ¥XX 共减 ¥XX」，点「明细」读商品合计/优惠/运费。加购成功判据是件数和金额变化，不是按钮变色。
6. 收尾 `Emulation.clearDeviceMetricsOverride` 还原视口，关掉临时标签。

## 淘宝 / 天猫（两三天达）

标准电商 DOM，普通 `button.click()` 就能加购（不像 Taro）。

1. `s.taobao.com/search?q=<urlencode 关键词>` 搜索页登录态正常；从结果里取商品链接（`a.href`，常是 `detail.tmall.com/item.htm?id=...`）。
2. 开详情页，`Array.from(document.querySelectorAll('button')).find(e=>e.innerText.trim()==='加入购物车')` 点它。
3. 若弹「请选择您要的商品信息」——必须先选 SKU 规格（如容量/颜色）再确认，否则加不进去。
4. 验证：`#J_MiniCart` 的「购物车 N」数量变化；或导航 `cart.taobao.com/cart.htm` 读第一条是否为刚加商品（含规格和价格）。
5. 用户原来购物车里可能已有很多件，只报本次新增的那件，别把整车当成刚加的。

## 拼多多（两三天达）

`mobile.yangkeduo.com` 搜索页，登录态靠 `PDDAccessToken`。纯移动 H5，别套淘宝的 DOM 点击套路。

1. 先设移动视口 `Emulation.setDeviceMetricsOverride {width:390,height:844,deviceScaleFactor:1,mobile:true}`，桌面宽屏会渲染错位。登录态失效判断：cookie 名 `PDDAccessToken` 还在也可能已作废（账号在手机重新登录会让本地 token 失效），访问 `personal.html` 若跳 `login.html` 就是掉了；别信 cookie 名，交还用户本人扫码登录。登录页的「发送验证码」按钮对脚本合成 click/pointer 免疫、表单常固定定位在视口下方点不到，别盲试，让用户扫码或自己点。
2. **搜索卡片点不进详情**：`element.click()` 和 `Input.dispatchMouseEvent` 都不导航，必须用真实 touch：`Input.dispatchTouchEvent` 发 `touchStart [{x,y,id:1}]` → 短暂 delay → `touchEnd []`。卡片中心用 JS `getBoundingClientRect()` 取（CSS 坐标）；别拿截图像素当坐标——截图是视口的约 1.9 倍（750×1628 对应 390×844），直接点会偏到别的卡片。
3. touch 事件发出后客户端可能等不到 CDP 回包而报错/超时；这不代表点击失败，用 URL 是否变化来判定，别据此重发。
4. **选规格**：`Array.from(document.querySelectorAll('*')).find(e=>e.children.length===0 && (e.innerText||'').trim()==='1000ml黑刻度').click()` 能选中，读 `已选：xxx` 文本确认；再点「确定」。搜索页那口价是最低规格的，选完规格价格会变。
5. **点击效果有延迟**：点完「确定」body 文本可能还是详情页，其实已跳到 `order_checkout.html`。用 `curl -s http://127.0.0.1:9223/json/list` 读标签 URL 判断是否真到了结算页，别只看页面文本。
6. 结算页核对规格、最终单价、收货地址、支付方式，确认是用户要的那款；停在结算页，不点「立即支付」。
7. 详情页右上角「更多」弹的是分享菜单遮罩（历史浏览/回到首页/帮助与反馈），会挡住规格层；挡住时点遮罩关掉再操作。
8. 用户要求挑好直接加收藏时（拼多多默认动作）：读完真实单价后退回商品页点收藏（按钮 `div[role=button]`，内有 span「收藏」），JS `el.click()` 即可。判据是 span 文字从「收藏」变「已收藏」、父级 class 变化。**DOM 重渲染有延迟**：点完立刻回读可能仍是旧的「收藏」，截图也会拍到旧状态，等 1-2 秒再回读 DOM 确认，别误判成没点上又去点第二次（会把收藏取消）。回读确认后报规格和价；别停在结算页、别点支付。

## 汇报格式

结论先行，按送达时效分层列：平台 / 商品 / 规格 / 价格（含补贴后价、原价）/ 数量 / 合计与优惠。再单独一段说「怎么付款」：网关页底部「领券结算」或购物车页「去结算」，最后一步用户自己点。
