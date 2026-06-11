---
name: xuanjizi
description: Use this skill when the user wants Chinese metaphysics analysis or a reusable report generator based only on traditional systems such as Ziwei Doushu, Bazi, Qimen Dunjia, Da Liu Ren, Meihua Yishu, Tieban-style summaries, and Ditian Sui. Use it to compute a Ziwei chart, create structured reading JSON, and render a polished Chinese HTML report. Do not use Western astrology.
---

# 玄机子

玄机子用于东方术数合参、紫微斗数排盘、结构化解读与 HTML 命盘报告生成。只使用紫微、八字、七政四余、铁板神数风格、奇门遁甲、大六壬、梅花易数、滴天髓等传统体系；不要引入西方占星术。

## 工作流

1. 确认输入：出生日期时间、性别、出生地、历法类型、是否闰月、时区。若用户没有特别说明，公历日期按出生地当地时间处理。
2. 生成紫微斗数盘：
   ```bash
   python scripts/xuanji_ziwei_chart.py --solar YYYY-M-D --hour HOUR_INDEX --gender 男 --output chart.json
   ```
   时辰索引：`0=早子, 1=丑, 2=寅, 3=卯, 4=辰, 5=巳, 6=午, 7=未, 8=申, 9=酉, 10=戌, 11=亥, 12=晚子`。
3. 阅读必要参考：
   - 紫微排盘和星曜：`references/ziwei-guide.md`、`references/ziwei-stars.md`、`references/four-hua.md`
   - 八字与滴天髓：`references/bazi-methods.md`
   - 奇门、大六壬、梅花：`references/qimen-liuren-meihua.md`
   - 铁板与数理边界：`references/numerology-methods.md`
   - 报告语气：`references/report-style.md`
   - HTML 生成：`references/html-report-workflow.md`
4. 产出 `reading.json`，至少包含：
   - `current_decadal_display`
   - `current_decadal_branch`
   - `cards`
   - `calibration_questions`
5. 渲染 HTML：
   ```bash
   python scripts/xuanji_generate_ziwei_html.py --chart chart.json --reading reading.json --output report.html
   ```

## 解读原则

- 先论结构，再论概率，最后给行动建议。
- 紫微看宫位、星曜、四化、三方四正与大限；八字看旺衰、格局、调候、用神与流年触发。
- 奇门、大六壬、梅花适合问事与时间点校准，不要把临时问事盘硬当终身命盘。
- 铁板神数在本 skill 中只作文学化总结与风格化断语，必须说明不是精确条文检索。
- 对冲突结论要写出取舍理由，不要把所有象义堆在一起。
- 所有结论都用“倾向、概率、结构、触发条件”表达，不作绝对断言。

## HTML 报告

默认模板在 `templates/xuanjizi_chart_template.html`，标题为“元亨利贞”，页脚为“进德修业 利涉大川”。模板支持：

- 十二宫位网格
- 命宫、身宫、当前大限标记
- 四化标签
- 解读卡片
- 概率条
- 手相互证可选区块
- 校准问答

## 输出口径

回答用户时可以解释传统术数依据，但要保留边界：

- 这是传统文化分析，不是科学诊断。
- 报告适合用于自我观察、复盘、规划和反思。
- 若涉及健康、法律、财务、心理危机等高风险事项，建议用户咨询专业人士。
