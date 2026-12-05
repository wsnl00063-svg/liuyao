# 铜钱法 · 六爻起卦

**A structured Liu Yao (six-line I Ching) charting engine after *Zengshan Buyi* (《增删卜易》).**
The program casts the coins, builds the chart, and lists checkable evidence. It does not choose the useful spirit (用神), and it does not issue a lucky-or-unlucky verdict. That judgment stays with you, or with a model such as Grok.

基于《增删卜易》的结构化六爻排盘：程序负责起卦、装卦，并列出可核对的卦面证据；**用神、吉凶、应期留给人与模型判断，不是程序结论。**

**Try it live / 在线体验：** [wsnl00063-svg.github.io/liuyao/liuyao.html](https://wsnl00063-svg.github.io/liuyao/liuyao.html)

Current UI version: **V5.1**. The page is a single static file. It works offline, and records stay in this browser only (`localStorage`).

当前页面版本为 V5.1。单文件静态页，可离线使用，卦例只存在本机浏览器。

## Screenshots / 界面

<p>
  <img src="docs/screenshots/home.png" alt="Casting view: the question, Beijing-time four pillars, and three coins" width="860">
</p>

<p>
  <img src="docs/screenshots/chart.png" alt="Chart result: 地火明夷 changing to 地天泰, with a one-click copy pack for an LLM" width="860">
</p>

The screenshots use a fixed example (Beijing time `2026-11-10 22:49`, lines `7 6 7 8 8 8`) so the chart is reproducible. They are not a reading, and they are not a claim about any real person.

截图用固定例卦，便于对照；不是断语，也不针对真人实事。

## Features / 功能

- **Cast or enter a hexagram.** Auto-toss one line at a time, toss all six, or type the coins by hand (6/7/8/9). Convention: the flower side is yang = 3, the character side is yin = 2.
- **Full traditional chart.** Four pillars (年柱按立春节时刻换年), 纳甲, 六亲, 六神, 世应, 八宫（含游魂、归魂）, 本卦 / 变卦, 伏神, and marks such as 空、月破、日冲、合.
- **Structured evidence, not a verdict.** The *Zengshan Buyi* helper lists conditions — 旺衰、生克、冲合、空破、动爻进退、回头克、飞伏, and candidate dates only when there is a basis. Each item can be traced to a rule id in the embedded source notes.
- **One-click pack for an LLM.** Default copy is the chart plus a fixed briefing: 取用 → 断卦 → 断曰. Optional packs: a six-section worksheet (断势、找病、找药、转势、进退、反证), the bare chart, or a research pack (白话速读、审题、术语释义、判断辅助).
- **You confirm the useful spirit.** The engine can suggest candidates from the question type and matter, but analysis aimed at “what this means for the question” waits until 用神 is confirmed. 应期 is listed as candidates, never as a prediction.
- **Optional literature contrast.** A switch can show notes from *Bushi Zhengzong* (《卜筮正宗》) for comparison only. The working school remains *Zengshan Buyi*.
- **Local history.** The last 50 charts can be kept, annotated with later outcomes, and exported or imported as JSON / text. Nothing is uploaded.

中文对照：

- **起卦：** 自动摇一爻、一键六爻，或手动点铜钱 / 输入 6、7、8、9。约定：背（花面）为阳＝3，字面为阴＝2。
- **排盘：** 四柱（年柱按立春精确时刻换年）、纳甲、六亲、六神、世应、八宫（含游魂、归魂）、本卦与变卦、伏神，以及空、月破、日冲、合等标记。
- **证据清单：** 按《增删卜易》列出旺衰、生克、冲合、空破、动爻进退、回头克、飞伏等条件；有依据才列应期候选。条目可核对内嵌规则编号。
- **交给模型：** 默认「一键复制」为卦盘 + 取用 / 断卦 / 断曰。也可复制六段式、纯卦盘，或展开专业研究盘。
- **用神需人确认：** 程序可按问法提出候选，但不代你定用神，也不把应期写成预测。
- **文献对照（可选）：** 可打开《卜筮正宗》对照，不并入《增删卜易》的分析。
- **本机历史：** 最近 50 条，可补记事后结果，可导出或导入。数据不上网。

## Engine output example / 引擎输出示例

The same example as the screenshots. The engine prints the chart below. Because 用神 was left unconfirmed, the helper lists only face-value facts and will not score support or obstruction for the question.

与截图同一例。未确认用神时，判断辅助只列卦面事实，不针对所问之事打出支持 / 阻碍。

```text
【所问】我女朋友的新工作能不能稳定下来？
【时间】2026-11-10 22:49（北京时间，0点换日）｜丙午年 己亥月 戊子日 癸亥时｜旬空午未
【卦象】地火明夷之地天泰｜本宫：坎宫水（游魂卦，变卦坤宫三世）｜世四爻 应初爻｜动爻：二
【六爻】上→初（六神 六亲 纳甲 阴阳动静 世应；动爻化出按本宫论六亲）
上爻 朱雀 父母 癸酉金 阴静
五爻 青龙 兄弟 癸亥水 阴静
四爻 玄武 官鬼 癸丑土 阴静 世
三爻 白虎 兄弟 己亥水 阳静
二爻 螣蛇 官鬼 己丑土 阴动 → 化子孙 甲寅木
初爻 勾陈 子孙 己卯木 阳静 应
【伏神】妻财 戊午火 伏于三爻兄弟亥水下
```

A few evidence lines from the same chart (still not a verdict):

同一卦的部分证据（同样不是断语）：

```text
· 二爻官鬼丑土｜月：休囚；日：日合·帝旺于日；变寅木：相·月生，日生
· 四爻官鬼丑土｜月：休囚；日：日合·帝旺于日；静而逢日合→合起
· 二爻官鬼丑土｜化寅木回头克；回头克之力：变爻寅得日辰生扶、得月生扶
· 一爻独发：二爻官鬼丑土。原书：“事之成败，由乎用神”，独发独静只作标注，不代替用神
· 妻财不上卦，伏于三爻
· 用神尚未确认；证据不足，不宜定出精确应期
```

The default copy pack ends with this briefing for the model:

默认复制包以这段断卦指令收尾，交给模型执行：

```text
【断卦指令】
请依《增删卜易》原文及相关卦例审题取用，详察日月旺衰、动变生克、原忌仇神及世应关系，抓住全卦主象断吉凶。尤其注意空破是否可解、动爻进退的喜忌、冲合绊合及三合成局条件，不得抓住单一不利或有利因素便提前下结论。须先全面审查有利与不利证据，再比较力量，不能先定吉凶再寻找依据。同一事情重占时，须注意原卦与问题是否发生实质变化，不可随意推翻前断。有应期依据才论应期，疑义如实指出，不迎合问卦者。

按以下次序作答：【取用】占什么，为什么取这一爻；【断卦】日月、动变、世应如何作用，最重要的卦理是什么；【断曰】按传统规则得出什么倾向，理由及不确定性。
```

## Use with Grok or another LLM / 如何配合 Grok 或其他模型

The intended split is: **the engine supplies evidence; the model (or a trained reader) interprets it.**

分工是：**引擎给证据，模型（或受过训练的人）做解读。**

1. Write the question in plain language. Add background only if it would change how the question is read.
2. Confirm or adjust the time (Beijing time). Default day change is at midnight; 23:00 day-change is in advanced settings, for checking old book examples or a different convention.
3. Cast or enter the six lines, then open the chart.
4. Optionally confirm 用神, the matter, or the person being asked about. You can skip this; the copy pack will say that 用神 is not yet confirmed.
5. Click **一键复制（交给 AI 断卦）** and paste into Grok (or any model that can follow *Zengshan Buyi*).
6. Read the model’s 取用 / 断卦 / 断曰 as a draft. The page does not know whether the draft is right.

若要看程序自己整理的步骤，可展开「专业研究盘」，或改用「复制六段式」。那仍是证据与提纲，不是吉凶结论。

## Project structure / 项目结构

This public repository is intentionally small: one page, one test file, and the screenshots for this README.

当前公开仓库很精简：一个页面、一份核验脚本，以及本说明用的截图。

```text
liuyao.html              # UI + embedded data and engines
liuyao-audit.test.js     # Node tests for calendar, charting, and copy text
docs/screenshots/        # README screenshots
```

Inside `liuyao.html` the logic is already split into scripts that also run under Node:

`liuyao.html` 里的逻辑按脚本分开，也可在 Node 中加载：

| Script id | Role |
| --- | --- |
| `liuyao-data` | 64 hexagrams, trigrams, and solar-term table (2000–2060, precomputed with lunar-python) |
| `liuyao-core` | Four pillars, 纳甲, 八宫世应, coin toss, chart assembly |
| `liuyao-zs` | *Zengshan Buyi* evidence helper (conditions and sources, no verdict) |
| `liuyao-bh` | Question typing, plain-language digest, and the copy packs |
| `liuyao-analyze` | Older dual-school helper, still used for the optional *Zhengzong* contrast |
| `liuyao-rules` / `liuyao-rules-zs` | Embedded rule notes and quotations |

日历要点：月柱按“节”的精确时刻交换，立春换年；日柱用儒略日推算。六亲以本宫五行为“我”；动爻化出的六亲也按本宫，不按变卦之宫。伏神取本宫八纯卦同爻位纳甲。

## Run locally / 本地运行

No build step. Open the file, or serve the folder:

无需构建，直接打开文件，或在目录里起一个静态服务：

```bash
# from this directory
python3 -m http.server 8080
# then open http://127.0.0.1:8080/liuyao.html
```

To verify the engine (calendar anchors, 纳甲, 八宫, 伏神, and the copy text):

核验排盘与复制文本（需 Node）：

```bash
node liuyao-audit.test.js
# prints "ok" when all checks pass
```

## Limits / 范围说明

- The embedded solar-term table covers **2000–2060**. Dates outside this range are not claimed to be correct.
- The working interpretive school is *Zengshan Buyi*. Other traditions are not merged into the main analysis.
- 朱熹《易学启蒙》变占、卦辞爻辞、六神与部分神煞 are shown as reference only.
- This is a study and drafting aid, not a substitute for reading the books, and not a prediction service.

节气表覆盖 2000–2060 年；判断体系以《增删卜易》为准；变占、卦辞、六神等只作参看。本工具用于排盘与起草，不是预测服务，也不能代替原书。

## License / 许可

Released under the [MIT License](LICENSE). Copyright (c) 2026 Simon Liu.

以 [MIT License](LICENSE) 发布。Copyright (c) 2026 Simon Liu.
