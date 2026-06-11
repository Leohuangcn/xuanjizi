# 玄机子 xuanjizi

玄机子是一个面向 AI agent 的中文术数合参 skill 与紫微斗数 HTML 报告生成器。它把传统术数的计算、结构化解读和视觉化报告拆成可复用的脚本、模板与参考资料，方便在 Codex、Claude、OpenAI Agents 或本地命令行中使用。

本项目只使用东方术数体系，不包含西方占星术。当前重点支持：

- 紫微斗数排盘与十二宫可视化
- 子平八字、滴天髓、格局与调候参考
- 奇门遁甲、大六壬、梅花易数、铁板神数风格边界说明
- 结构化命盘解读 JSON 到 HTML 报告渲染
- Apple-like glass 风格的中文命盘页面模板

> 提醒：本项目用于传统文化研究、结构化自我反思与文本生成辅助，不作确定性预言，也不替代法律、医疗、投资、心理咨询等专业意见。

## 快速开始

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python scripts/xuanji_ziwei_chart.py \
  --solar 1991-8-15 \
  --hour 1 \
  --gender 男 \
  --output examples/sample-chart.json

python scripts/xuanji_generate_ziwei_html.py \
  --chart examples/sample-chart.json \
  --reading examples/sample-reading.json \
  --output examples/sample-report.html
```

然后在浏览器打开 `examples/sample-report.html`。

## 作为 Codex Skill 使用

把整个仓库目录放入 Codex skills 目录，或把 `SKILL.md`、`scripts/`、`templates/`、`references/` 一起安装为一个 skill。触发时可以这样说：

```text
用 $xuanjizi 根据这个出生信息做紫微和八字合参，并生成 HTML 命盘报告。
```

Skill 入口会引导 agent：

1. 先确认出生资料、性别、历法、时区与地点。
2. 用脚本生成紫微斗数结构化盘。
3. 按参考资料做多术数合参，输出 `reading.json`。
4. 用 HTML 模板生成可浏览报告。
5. 明确标注概率、取象边界和需要用户反馈校准的问题。

## 文件结构

```text
xuanjizi/
├── SKILL.md
├── agents/openai.yaml
├── scripts/
│   ├── xuanji_ziwei_chart.py
│   └── xuanji_generate_ziwei_html.py
├── templates/
│   └── xuanjizi_chart_template.html
├── references/
│   ├── bazi-methods.md
│   ├── ziwei-guide.md
│   ├── ziwei-stars.md
│   ├── four-hua.md
│   ├── qimen-liuren-meihua.md
│   ├── numerology-methods.md
│   ├── report-style.md
│   └── html-report-workflow.md
└── examples/
    ├── sample-reading.json
    ├── sample-chart.json
    └── sample-report.html
```

## 生成解读 JSON

`xuanji_generate_ziwei_html.py` 需要一个 `reading.json`。最小结构如下：

```json
{
  "current_decadal_display": "34-43岁",
  "current_decadal_branch": "午",
  "cards": [
    {
      "title": "命格主轴",
      "badge": "示例星曜",
      "body": "<strong>这里写结构化解读。</strong>",
      "full": true
    }
  ],
  "calibration_questions": [
    {
      "text": "哪一段人生转折最明显？",
      "hint": "用于校准大限与流年。"
    }
  ]
}
```

完整示例见 `examples/sample-reading.json`。

## 许可

MIT License。欢迎 fork、改造和二次创作。
