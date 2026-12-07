# 命盘计算的可用配方

> 下列每条都是实际跑过、并与第二来源或手算对齐过的。改参数前先重做校验。

## 一、八字与大运（`lunar-javascript`）

```js
const {Solar} = require('lunar-javascript');
const s = Solar.fromYmdHms(1994, 8, 1, 11, 45, 0);   // 本地钟表时间
const ec = s.getLunar().getEightChar();
console.log(ec.getYear(), ec.getMonth(), ec.getDay(), ec.getTime());
console.log(ec.getDayGan(), ec.getDayXunKong());
console.log(ec.getTaiYuan(), ec.getMingGong(), ec.getShenGong());

const yun = ec.getYun(1);          // 1 = 男命，0 = 女命
const ss  = yun.getStartSolar();   // ← 起运的**具体日期**，报告里要写这个
console.log(yun.getStartYear(), yun.getStartMonth(), yun.getStartDay(),
            yun.isForward() ? '顺行' : '逆行', ss.toYmdHms());
yun.getDaYun().forEach(d => console.log(d.getGanZhi(), d.getStartYear(),
                                        d.getEndYear(), d.getStartAge()));
```

要点：

- **起运日必须落到具体日期**。十年前后的大运切换，靠"虚岁"估会错一年，用户当场对不出来。
- 交接日期直接决定"你现在站在换运后第几天"这类结论——这是全篇最有说服力的一句话。
- 流年干支用 `Solar.fromYmd(y, 6, 1).getLunar().getYearInGanZhiExact()`（取年中避免跨年边界）。

## 二、紫微斗数（`iztro`）

```js
const {astro} = require('iztro');
const a = astro.bySolar('1994-8-1', 6, '男', true, 'zh-CN');
// timeIndex：0=子 1=丑 2=寅 3=卯 4=辰 5=巳 6=午 7=未 8=申 9=酉 10=戌 11=亥
console.log(a.chineseDate);   // ← 拿这个跟八字对，必须一致
```

**索引常量必错一次。** `timeIndex` 的 0 起点在不同库/文档里不一致是常态：传 5 得“己巳”而八字是“庚午”，就是差了一位。

**校验点**：`a.chineseDate` 的时柱必须等于八字引擎（或五鼠遁手算）的时柱。不等就换索引重跑，不要“看上去像”就采用。

五鼠遁（手算备用）：甲己日→子时起甲子，乙庚日→丙子，丙辛日→戊子，丁壬日→庚子，戊癸日→壬子。

## 二.5、紫微大限与流年（`iztro` horoscope）

```js
const a = astro.bySolar('1994-08-01', 6, '男', true, 'zh-CN');
const h = a.horoscope('2027-06-15');
// h.decadal / h.yearly / h.monthly / h.daily
console.log(h.yearly.heavenlyStem + h.yearly.earthlyBranch, h.age.nominalAge);
console.log(h.yearly.mutagen);        // ← 顺序固定：禄、权、科、忌
h.yearly.palaceNames.forEach((n, i) =>
  console.log(n, '→ 本命', a.palaces[i].name, a.palaces[i].earthlyBranch));
```

要点：

- **流年十二宫不在另一个数组里**：`yearly.palaceNames[i]` 与 `a.palaces[i]` 同索引，逐位套用本命宫位与星曜即可得到「流年官禄落本命哪一宫、上面压着什么星」。
- `mutagen` 只给星名，**位置要自己回查**：在本命名表里找该星落在哪一宫，再叠上流年十二宫的宫名。禄忌落在同一颗星的两端（本命化禄、流年化忌）就是「禄忌交战」，是最该说的一条。
- 大限与流年同干时（如戊申年落在戊辰大限）同一组四化被引动两次，那一年是该大限的峰值年，值得单独拎出来讲。
- `horoscope()` 的入参只要落在目标年内的任意日期；月/日层面再用 `monthly`/`daily`。

## 三、印度占星：热带 → 恒星黄道

Lahiri 岁差，基准 2000-01-01 = 23°51′11″，年变 50.29″：

```python
sec = 23*3600 + 51*60 + 11 + days_since_2000 * (50.29/365.25)
ayanamsa = sec / 3600.0        # 1994-08-01 → 23.7774° = 23°46′39″
```

恒星位置 = 回归黄道绝对度数 − ayanamsa（负则 +360），再取 `//30` 得星座、`%30` 得度数。

**这一步会让用户吓一跳，因为几乎所有星座都变了一个**（例：狮子太阳 → 巨蟹太阳；天蝎上升 → 天秤上升）。要解释：两个都对，是两个层面（内心运作 vs 给人印象），不是算错了。

上升与天顶同样要减岁差（`ASC_sidereal = ASC_tropical − ayanamsa`）。

## 四、Vimshottari 大运

```python
abs_moon = 月亮恒星绝对度数（0–360）
NAK_SPAN = 360/27                     # 13°20′
nak = int(abs_moon // NAK_SPAN)        # 0-based 星宿序号
frac = (abs_moon % NAK_SPAN) / NAK_SPAN
order = ["太阳","月亮","火星","罗睺","木星","土星","水星","计都"]
yrs   = {"太阳":6,"月亮":10,"火星":7,"罗睺":18,"木星":16,"土星":19,"水星":17,"计都":7}
start = order[nak % 8]                # 出生时所在大运的主星
left  = yrs[start] * (1 - frac)       # 该运剩余年数
```

从出生生日开始，先扣掉 `left`，再按 `order` 顺序累加满年。星宿表（0-based）：昴宿 Krittika(太阳)、毕宿 Rohini(月亮)、觜宿 Mrigashira(火星)、参宿 Ardra(罗睺)、井宿 Punarvasu(木星)、鬼宿 Pushya(土星)、柳宿 Ashlesha(水星)、星宿 Magha(计都)，此后每 8 个循环。

## 五、梅花：时间卦

```python
年支序数（子=1 … 亥=12）+ 农历月 + 农历日          = A
A % 8  或 8 → 上卦；  (A + 时支序数) % 8 或 8 → 下卦；(A + 时支序数) % 6 或 6 → 动爻
```

先天八卦数：1 乾、2 兑、3 离、4 震、5 巽、6 坎、7 艮、8 坤（余 0 时取 8）。

只要动爻在上卦，变卦的上卦换成该爻变后的卦（乾上爻变 → 兑）。

**本命层面的梅花只能当旁证。** 梅花本是随时起卦，用出生时刻定格只能算"先天卦"，报告里必须标明这一点。

## 六、交叉一致的检查清单

写报告前逐条过一遍，任何一条不过就不写解读：

- [ ] 时柱：八字引擎 == 紫微 `chineseDate` == 五鼠遁手算
- [ ] 日柱与旬空：与用户已有资料（如有）一致
- [ ] 节气区间：确认生月所属节气段（跨节当天要特别小心）
- [ ] 真太阳时：校正后仍在同一时辰（否则时柱存疑）
- [ ] 西占行星度数：与用户已有资料一致（如无则标明来源为自算）
- [ ] 印占：岁差数值写出，恒星位置可手算复核
