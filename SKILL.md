---
name: mbti-test
description: MBTI 人格测试助手。通过 28 道互动测试题，确定用户的 4 字母人格类型（16 种），生成详细的可视化 HTML 报告，包含人格解读、优势劣势分析和职业建议。触发词：MBTI 测试、mbti、sbti 测试、16 型人格、人格测试、性格测试、我是什么人格、测测我的人格。
version: "1.0.0"
agent_created: true
metadata:
  openclaw:
    emoji: "🧠"
    homepage: https://github.com/bettermen/mbti-test
---

# MBTI Personality Test

AI-powered MBTI personality test. Conduct a 28-question interactive assessment, calculate the user's 4-letter type across 16 personality types, and generate a visual HTML report with detailed analysis.

## When to Use

Trigger this skill when the user:
- Asks to take an MBTI test or personality assessment
- Uses keywords: MBTI, mbti, SBTI, sbti, 16型人格, 人格测试, 性格测试, 我是什么人格, 测我的人格
- Asks about their personality type in a testing context

## Skill Resources

- `references/questions.md` — 28 questions, 7 per dimension (E/I, S/N, T/F, J/P)
- `references/types.md` — Detailed descriptions of all 16 MBTI types
- `assets/report-template.html` — HTML report template with `{{PLACEHOLDERS}}`

## Workflow

### Phase 1: Introduction

Briefly introduce the test to the user:

```
我将为你进行 MBTI 人格测试。共 28 道题，每题二选一（A 或 B）。
请根据你的真实感受作答，没有对错之分。准备好了吗？开始吧！
```

Then proceed to Phase 2.

### Phase 2: Present Questions

Read `references/questions.md` to load all questions. Present questions in 4 batches, one per dimension:

**Batch 1: 维度一 — 精力来源 (E vs I)** — Questions 1-7
**Batch 2: 维度二 — 信息获取 (S vs N)** — Questions 1-7
**Batch 3: 维度三 — 决策方式 (T vs F)** — Questions 1-7
**Batch 4: 维度四 — 生活方式 (J vs P)** — Questions 1-7

For each batch, format questions clearly:

```
【维度一：精力来源 — 外向(E) vs 内向(I)】

1. 参加完社交活动后，你通常感觉？
   A. 精力充沛，还想继续
   B. 需要独处来恢复能量

2. 遇到问题时，你更倾向于？
   A. 找朋友讨论，边说边理清思路
   B. 先自己思考，想清楚了再说

...（7 题全部展示）

请回答 1-7 题，每题的选项（A 或 B），例如：1A 2B 3A 4A 5B 6A 7B
```

After the user answers, confirm briefly and move to the next batch. If the answer format is unclear, ask the user to re-answer in the format: `1A 2B 3A...`

**CRITICAL**: Show ALL 7 questions in a batch at once. Do NOT ask one question at a time.

### Phase 3: Calculate Results

After all 4 batches, calculate scores:

**Scoring rule:** A = 0 points, B = 1 point per question.

**Dimension determination** (7 questions each, range 0-7):
- E/I: score 0-3 → E; score 4-7 → I
- S/N: score 0-3 → S; score 4-7 → N
- T/F: score 0-3 → T; score 4-7 → F
- J/P: score 0-3 → J; score 4-7 → P

**Exact tie at 3-4 split:** If a dimension scores exactly 3, the result is borderline. Mark it with a note but still assign per the rule: 0-3 → first letter, 4-7 → second letter. Mention in the report that this dimension is "接近平衡" (nearly balanced).

Example: 
- User answers E/I questions: A,B,A,A,B,A,A → score = 2 → E
- User answers S/N questions: B,B,A,B,B,B,A → score = 5 → N
- User answers T/F questions: A,A,A,B,A,B,A → score = 2 → T
- User answers J/P questions: B,B,B,A,B,B,B → score = 6 → P
- Result: **ENTP**

### Phase 4: Generate Report

1. Read `references/types.md` and locate the section for the determined type code (e.g., `## ENTP`)
2. Parse the type description sections: 别名, 概览, 性格特点, 优势, 劣势, 适合职业, 代表人物
3. Read `assets/report-template.html` as the base template
4. Replace all `{{PLACEHOLDERS}}` with the user's actual data:

**Placeholder mapping:**

| Placeholder | Source | Format |
|-------------|--------|--------|
| `{{TYPE_CODE}}` | Calculated 4-letter code | e.g., "ENTP" |
| `{{TYPE_ALIAS}}` | types.md — 别名 | e.g., "机智的辩论家" |
| `{{TYPE_NAME}}` | types.md — 标题 | e.g., "辩论家（发明家）" |
| `{{DIMENSION_BARS}}` | Calculated scores | Generated HTML for 4 dimension bars (see below) |
| `{{OVERVIEW}}` | types.md — 概览 paragraph | Plain text |
| `{{TRAITS}}` | types.md — 性格特点 bullet points | Convert bullets to `<p>` paragraphs, use `<br>` for line breaks |
| `{{STRENGTHS_TAGS}}` | types.md — 优势 | Generate `<span class="tag tag-green">优势词</span>` tags |
| `{{WEAKNESSES_TAGS}}` | types.md — 劣势 | Generate `<span class="tag tag-orange">劣势词</span>` tags |
| `{{CAREERS_TAGS}}` | types.md — 适合职业 | Generate `<span class="tag tag-blue">职业名</span>` tags |
| `{{FAMOUS}}` | types.md — 代表人物 | Plain text |

**Dimension bars HTML generation:**

For each of the 4 dimensions (E/I, S/N, T/F, J/P), generate a bar visualization:

```html
<div class="dimension">
  <div class="dim-label left">{{LEFT_LETTER}}</div>
  <div class="bar-wrap">
    <div class="bar-center"></div>
    <div class="bar-fill bar-left" style="width:{{LEFT_PCT}}%"></div>
    <div class="bar-fill bar-right" style="width:{{RIGHT_PCT}}%"></div>
  </div>
  <div class="dim-label right">{{RIGHT_LETTER}}</div>
  <div class="dim-score">{{LEFT_SCORE}} : {{RIGHT_SCORE}}</div>
</div>
```

Where for E/I dimension with B count = 2:
- LEFT_LETTER = E, RIGHT_LETTER = I
- LEFT_PCT = (7-2)/7 * 50 = 35.7 (A answers percentage of half-bar)
- RIGHT_PCT = 2/7 * 50 = 14.3 (B answers percentage of half-bar)
- LEFT_SCORE = 5, RIGHT_SCORE = 2

The calculation: total bar width is 100%. Left half max 50%, right half max 50%.
- leftWidth = (7 - bCount) / 7 * 50
- rightWidth = bCount / 7 * 50

Example for E(5) vs I(2): leftWidth = 35.7%, rightWidth = 14.3%

5. Write the completed HTML to the workspace as `mbti-report-{{TYPE_CODE}}.html`
6. Present the report to the user using `preview_url`

### Phase 5: Deliver

After presenting the report:
- Show a summary of the type (type code + alias + one-line description)
- Use `deliver_attachments` to deliver the HTML report file
- Offer to explain any aspect of the result in more detail

## Important Notes

- All communication with the user is in **Chinese (简体中文)**
- Do NOT skip phases — always complete all 4 question batches before calculating
- If the user stops mid-test, save progress and offer to resume
- The HTML report must be fully self-contained (no external CSS/JS dependencies)
- Replace ALL placeholders in the template; do not leave any `{{...}}` tags in the final output
- If a dimension score is exactly 3 (borderline), add a note: "(接近平衡)" next to the result letter
