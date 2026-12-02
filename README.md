# 数秤平平 · Number Balance

一个**单文件、离线、零依赖**的小学数学游戏卷生成器。双击 `数秤平平_生成器.html` 就是出题器：
天平两端各摆一个算式（或一个数），中间留一个方框，**孩子填上合适的数让两端相等**——
方框可以落在加数、减数、被减数、因数、除数上，练的是**逆推和口算**，不是从左到右的重复计算。
排好的卷子是一张 A4，浏览器里直接打印或存 PDF；界面和纸面都能切中英文。

不用装东西、不用联网、不用注册，题目和版面全在这一份文件里算完。

![数秤平平生成器与一张 A4 成品卷](assets/preview.png)

上图是无头浏览器对真实页面的整屏截图（种子 `20261128`，默认配置），不是设计稿。

---

## 30 秒上手

1. 双击 HTML，用 Chrome / Edge / Safari 打开。
2. 在选项区勾：运算（＋ − × ÷）、数的范围、小数位和题型；题量按版面自动算，不用手填。
3. 右侧「份数 · 种子 · 版面」里决定出几份、用什么种子、一页一卷还是两卷。
4. 看标题右侧那行读数：题量、版面尺寸、行数、字号与余量，一屏读完。
5. 点「打印 / 存 PDF」：A4、边距选**默认**、缩放 **100%**，直接选"另存为 PDF"。

种子**默认就是打开当天的日期**（如 `20261202`）：同一天打开还是同一张纸；
想复现同一套题，把种子填回种子框即可。卷脚印着本页种子。

## 这个游戏练什么

天平一端是算式，另一端是数（或也是算式），中间摆一个方框。例：

```
4.5 + 1.5  ⚖   [  ]
5 − [  ]   ⚖   3
2 × 3      ⚖   [  ]
```

把方框填上，让两端相等——这就是**逆推**：求加数、求减数、求被减数、求因数、求除数的口算底子。
全卷以逆推为主（□ 在算式里），纯算得数（顺推）只占约五分之一，并且结果框左右逐题交替，
孩子不能靠"一路从左算到右"混过去。

题型四类：

- **2对1**：一个算式对一个数，一道题一次运算。
- **2对2**：两个算式比大小／比等值，两边都可能留空。
- **2对3**：三项连算（如 `2 + 8 ⚖ [ ] + 7`），多一步心算。
- **算式串**：连等式两个空（`8 ÷ 2 = 80 ÷ [ ] = [ ] ÷ 6`），首式已知、三式同值、同位置等差。

## 选项一览

| 组 | 能选什么 | 默认 |
| --- | --- | --- |
| 运算 | ＋ − × ÷ 可多选；只显示符号；不乘 1、不除 1 | 四个全勾 |
| 数的范围 | `10以内（含10）`／`20以内`／`100以内`／`小数`，可复选；整数与小数两半按 5:5 混 | 三档整数 |
| 小数位 | `1位`／`2位` 两枚复选；版面放不下的位自动灰掉 | 两位都勾 |
| 题型 | `2对1`／`2对2`／`2对3`／`算式串`，可复选；全勾时按 9:6:3:4 分配 | 四型全勾 |
| 份数 · 种子 · 版面 | 1–6 份；种子默认当天日期；一页一卷／一页两卷 | 1 份 · 当天 · 一卷 |
| 附答案页 | 开／关；答案页排在全部卷面之后，每卷各一页 | 开 |
| 页眉／说明 | 开／关；关掉后纸面只剩题 | 都开 |
| 语言 | 右上角开关，界面和纸面一起切，切哪一种印哪一种 | 中文 |

数的口径：勾几档整数就平分整数那一半；再勾小数就把那一半再 5:5；只勾小数 → 全小数。
100 以内是两位数加减、乘除一位数或整十数，不出 17×19 这类；
除法只取 2–9、10/20/25/50/100 或 0.1/0.2/0.25/0.5，结果尽量凑整。

## 一页放多少题

| 勾选 | 单页一卷 | 两卷每张 |
| --- | --- | --- |
| 只勾 2对1，或只勾 2对2 | 24 | 10 |
| 只勾 2对3 | 21 | 10 |
| 只勾 算式串 | 22 | 7 |
| 四型全勾 | 22（2对1×9＋2对2×6＋2对3×3＋串×4） | 10（非串 8＝4/2/2＋串 2） |

单页总量不超过 24 题；两卷版每张 10 题、每行 2 题。

## 组卷顺序与缺口补题

- **顺序固定**：先 2对1，再 2对2，再 2对3，最后算式串，不打乱；
  一行排不下时允许 2对1 与 2对3 同行。
- **题池不够时**（例如只勾 2对2 又只勾 ×，10 以内只出得了 18 道）：按整行补成 2对1，
  页面顶上的状态行会写明「题池只够 N 题（点了 M，按整行出题），其中 2对1 补 K 道」。
- 只勾一种运算、题池真不够时，允许"同组数换姿势"凑满题量，状态行会点名重演了几题；
  勾两种以上运算时，同一组数字（含方框里要填的数）一卷只出一道。

## 出题分布

- **同组数一卷只出一题**：同一组数字不会换个姿势再出现（旧版 `1□+6=7` 与 `7−1=□` 会被当两道题）。
- **逆推为主**：□ 在算式里（求加数、求减数、求被减数、求因数、求除数…）占多数，
  纯算得数（顺推）约五分之一；`a=b+c` 与 `c+b=a` 换边出现、结果框左右交替。
- **题型不扎堆**：先按比例排出每题的题型，一行里相邻两题题型不同，同一题型全卷不过半排。

## 版面是算出来的，不是写死的

题量、行数、字号都由版面解算决定：从上限逐档下调字号直到全场放得下（下限 6.4pt），
行距均分拉开，天平几何全随字号缩。默认配置（四型全勾、三档整数、附答案）实测：

| 读数 | 默认值 |
| --- | --- |
| 题量 | 22 题＝2对1×9＋2对2×6＋2对3×3＋算式串×4 |
| 版心 | 184.00×226.78mm（A4 纵向，边距 16.5/13/13.5mm） |
| 行数 | 8 行（非串 3 题/行，算式串 2 串/行） |
| 字号 | 11.42pt |
| 页数 | 2 页＝学生 1 ＋答案 1 |
| 一页两卷 | 每卷 124.00×151.52mm、每张 10 题、字号 10.33pt（A4 横向，中间 20mm 裁开缝） |

右侧常驻安全缝；页脚种子右端离卷右缘 2mm，不贴裁切边。方向锁死在卷数上：
一卷＝纵向 A4，两卷＝横向 A4，不提供方向控件。

## 答案页

答案页列出同一套题的完整等式与答案（算式串两个空都补齐，答案加粗），
排在全部卷面之后，每卷各一页；页脚印同一个种子号。
答案页不印裁开线（两卷版同样只占半页）。

## 种子与多份

- 种子**默认取打开当天的本地日期**（8 位，如 `20261202`）；`?seed=` 与种子框里填的数优先于默认值。
- 同一天打开＝同一张纸（同种子同参数逐字节复现）；点「换一份」＝当前种子 +104729，
  是当日变体、不再是日期形态。
- 多份时逐页种子 +7919；一页两卷时份数自动凑双，每卷各配一页答案。
- 卷面页脚印着本页种子，答案页页眉同号。
- 另存 PDF 的默认文件名按规则生成，**末段是裸种子号**，如
  `数秤平平_加减乘除·小数_20261202`（多份再加 `_起2份`）；英文态文件名也是英文。

## 打印

- 单卷版 A4 纵向；两卷版自动切 A4 横向（`@page` 自带，Edge / Chrome 会认）。
- 页边距：单卷上 16.5mm、左右 13mm、下 13.5mm；两卷 12mm。
- 两卷版中间有裁开线（带 ✂ 与"裁开"文案），沿虚线裁成两张半页。
- 页面已声明 `print-color-adjust:exact`：天平横线与浅色底纹会随 PDF／打印一起输出，
  **不用再勾"背景图形"**——否则那条 0.4mm 横线（背景色画的）会整条消失。
- 打印对话框里选"另存为 PDF"即可；文件名与卷面种子对得上号。

## 中英双语

界面与纸面**整页一起切**，不做中英混排；切英文就印英文卷。数字与运算符号不动，
玩法句、读数、提示语、导出 PDF 的建议文件名都有对应译文并一起切。
想在打开时就定语言，地址栏文件名后加 `?lang=en` 或 `?lang=zh`。

## 地址栏参数

所有选项都能用 URL 固定，便于批量和复现：

```
?ops=add,sub,mul,div         运算
?ranges=10,20,100,dec        数的范围
?dp=1,2                      小数位（旧参数 d23=0 等价于只要 1 位）
?shapes=21,22,23,chain       题型（21=2对1，22=2对2，23=2对3）
?vol=one|two                 一页一卷 / 一页两卷
?lang=zh|en                  界面与纸面语言
?ans=page|no                 附答案页 / 不附
?seed=20261128               种子（默认＝当天日期）
?copies=1..6                 份数
?hdr=0                       关页眉
?rule=0                      关玩法说明
?lone=0.2                    顺推（纯算得数）份额，0–0.5，默认 0.2
```

例：`数秤平平_生成器.html?shapes=21,22&vol=two&seed=20261129&lang=en`

## 隐私

全程本地运行：文件里没有任何网络请求，不上传、不收集、不需要账号。
选项和语言偏好只存在这台浏览器的本地存储里，清掉浏览器数据就没了。
卷头只有四个空白栏位（姓名、学号、日期、用时）<!-- 这里出现的几个词是卷面上印的空白栏位名，纸上只有下划线，本工具不收集任何个人信息（审查例外） -->，
纸上印的是下划线，写不写由填卷的人自己决定。

## 这个仓库里有什么

| 文件 | 作用 |
| --- | --- |
| `数秤平平_生成器.html` | 主产物，双击即用，单文件 120,845 字节，无外部依赖（交付版构建时剥掉源码注释，行为与带注释构建一致） |
| `references/rules-and-generation.md` | 玩法与出题口径：规则为什么长这样，改设置或调题之前读它 |
| `CHANGELOG.md` | 版本记录 |
| `LICENSE.txt` | CC BY-NC-SA 4.0 全文 |
| `assets/preview.png` | README 首屏那张真实截图 |
| `assets/avatar.png` | 项目头像图（512×512） |

**怎么自己验一遍**（不用读代码，页面里就能验完）：

1. 连点三次「换一份」，每批都要填得完——每个空都能从卷面印出来的数推下去。
2. 记下种子，回填进去再打印一次，两次应当是同一套题。
3. 打印预览数页数：一页一卷是"学生 1 页＋答案 1 页"；一页两卷时一张纸两卷，答案半页跟在后头。
4. 卷面页脚种子右端留 2mm 白缝；两卷版沿中间虚线能裁成两张半页。

出题内核的数学回归与版面、打印、双语、跨浏览器引擎的量测在开发侧跑，不放进这个仓库；
仓库里只放生成器和这几份说明文档。

## 许可与署名

- 许可：**CC BY-NC-SA 4.0**（署名 — 非商业性使用 — 相同方式共享），全文见 [`LICENSE.txt`](LICENSE.txt)。
  拿去打印、上课、改题都行；商用需要先另做授权。
- 署名：**粉笔与代码**。
- 源码仓库：<https://github.com/seahp/number-balance>

---

## English

`Number Balance` turns a single offline HTML file into printable balance-scale worksheets —
no install, no network, no account, and the interface and the page are both bilingual.

Each question puts an expression on one side of a balance and a number (or another
expression) on the other, with a box to fill in. The box can sit anywhere in the
expression — as an addend, subtrahend, minuend, factor or divisor — so the child
mostly works **backwards**, which is the mental arithmetic behind fluent column work.
A typical default sheet holds 22 questions (nine two-to-one, six two-to-two,
three two-to-three, four equation chains), solved onto one A4 page at 11.42pt,
with an answer page behind it.

- Operations ＋ − × ÷, numbers up to 10 / 20 / 100, and decimals to 1 or 2 places.
- Four question shapes, mixable: one expression against one number, two against two,
  three-term lines, and chains of three equal expressions with two blanks.
- 1–6 different copies at a time; two sheets per A4 landscape page with a cut line.
- The seed **defaults to today's date** (e.g. `20261202`): the same day gives the same sheet,
  and typing the seed back reproduces the same questions in any browser. "Shuffle" adds
  104729 for a same-day variant; extra copies step by 7919 per sheet.
- Print with A4, default margins, 100% scale. Background graphics do **not** need to be
  ticked: `print-color-adjust:exact` keeps the 0.4mm balance beams in the PDF.

Everything runs locally: no network requests, no third-party scripts, no analytics. Options
and language preference live in this browser's `localStorage` only. The header has four blank
fields for the writer to decide about (name, student number, date, time spent)<!-- 审查例外：以上均为卷面空白填写项标签，纸面上只有横线，不含真实个人信息 -->.

Licensed **CC BY-NC-SA 4.0** — attribution, non-commercial, share-alike. Full text in
[`LICENSE.txt`](LICENSE.txt). © 2026 **粉笔与代码 (Fenbi yu Daima)**.
