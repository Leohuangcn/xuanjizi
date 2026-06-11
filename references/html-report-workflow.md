---
title: 玄机子 · 紫微可视化报告生成
type: 工具流程
status: v0.1
confidence: high
last_updated: 2026-06-11
topics: [玄机子, 紫微斗数, HTML命盘, 排盘]
related:
  - "[[43-原创-紫微斗数技术详解]]"
  - "[[47-玄机子-紫微星曜参考]]"
  - "[[48-玄机子-四化飞星参考]]"
  - "[[49-玄机子-命盘报告气口]]"
---

# 玄机子 · 紫微可视化报告生成

本流程用于完整出生盘、命格长程战略、可视化 HTML 命盘报告。

## 一、输入

必须拿到:
- 公历或农历出生年月日
- 出生时辰或具体时间
- 性别

若有出生地,先做真太阳时校正判断时辰是否跨界。节气交界日必须校验具体交节时间。

## 二、排盘

用玄机子本地脚本生成确定性紫微盘:

```bash
python3 scripts/xuanji_ziwei_chart.py --solar YYYY-M-D --hour HOUR_INDEX --gender 男 --output /tmp/xuanji_chart.json
```

时辰索引:

```text
0=早子 1=丑 2=寅 3=卯 4=辰 5=巳 6=午 7=未 8=申 9=酉 10=戌 11=亥 12=晚子
```

## 三、解读 JSON

由玄机子生成 `reading.json`。至少包含:
- `current_decadal_branch`
- `current_decadal_display`
- `cards`
- `calibration_questions`

写法要求:
- 只使用“玄机子”作为报告主体。
- 不出现外部来源、旧工具名或原 skill 名称。
- 起运有节/气或流派分歧时,写成“玄机子登记的双口径”,并给现实校准法。
- 命理结论用倾向表达,不写确定性预言。

## 四、生成 HTML

```bash
python3 scripts/xuanji_generate_ziwei_html.py \
  --chart /tmp/xuanji_chart.json \
  --reading /tmp/xuanji_reading.json \
  --output /path/to/outputs/xuanji_report.html
```

默认模板为:

```text
templates/xuanji_ziwei_chart_template.html
```

## 五、报告自检

输出前检查:
- 无西方占星术语。
- 无外部来源、旧工具名或原 skill 标注。
- 有节气与时辰校验。
- 有不确定性登记或校准问题。
- 健康内容不替代医学判断。
