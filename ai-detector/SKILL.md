---
name: ai-detector
description: Comprehensive Chinese AI writing detection and scoring system. Use when users request to detect AI-generated content, score "AI味" (AI flavor), analyze writing authenticity, or evaluate whether Chinese text is human-written or AI-generated. Applies 100-point scoring system across language, structure, and content features.
---

# AI Detector (中文AI味评分系统)

Detect and score AI-generated Chinese content using a comprehensive 100-point evaluation system.

## Overview

This skill evaluates Chinese text for AI-generated characteristics ("AI味") across three dimensions:
- **Language features** (40 points): Templates, clichés, formality
- **Structure features** (30 points): Paragraph/sentence uniformity, list overuse  
- **Content features** (30 points): Specificity, personal voice, depth

**Score interpretation**:
- 0-20: Almost certainly human-written
- 21-40: Possibly AI-assisted, human-led
- 41-60: Mixed human-AI content
- 61-80: Primarily AI-generated
- 81-100: Almost certainly AI-generated

## Core Workflow

### Step 1: Initial Analysis

Read the text and identify basic characteristics:

1. **Text type** (academic, business, social media, blog, etc.)
2. **Length** (character count)
3. **Topic** and purpose
4. **Author context** (if available: age, profession, native language status)

This context informs scoring adjustments later.

### Step 2: Language Feature Analysis (40 points)

#### 2.1 Fixed Templates (0-15 points)

Search for rigid template patterns:

**Sequence markers**:
- "首先...其次...再次...最后..." (First... Second... Third... Finally...)
- "一方面...另一方面..." (On one hand... On the other hand...)
- "既要...又要...还要..." (Both... And... Also...)

**Total-part-total structure**:
- "综合来看..." (Overall...) → listing points → "总而言之..." (In conclusion...)

**Emphasis patterns**:
- "值得注意的是..." (It's worth noting...)
- "需要强调的是..." (It must be emphasized...)
- "更为重要的是..." (More importantly...)

**Scoring**:
- Complete template (all parts present): +15 points
- Partial patterns (3+ uses): +10 points
- Occasional patterns (1-2 uses): +5 points
- Varied structure, no templates: 0 points

#### 2.2 Cliché Density (0-15 points)

Calculate AI buzzword density using `references/ai_keywords.md`:

**Formula**: `(AI keyword count / total characters) × 1000`

**Scoring**:
- Density > 20 words/千字: +15 points
- Density 10-20 words/千字: +10 points  
- Density 5-9 words/千字: +5 points
- Density < 5 words/千字: 0 points

**Key AI buzzwords** (see full list in ai_keywords.md):
- Adjectives: 全面的、系统的、综合的、深入的、创新的
- Verbs: 推动、促进、提升、优化、强化、深化
- Nouns: 体系、机制、框架、模式、格局、平台

#### 2.3 Colloquialism (0-10 points)

Count colloquial expressions:

**Types to check**:
- Spoken verbs: 搞定、整、弄、干、折腾
- Particles: 嘛、呢、吧、啊、呀、哈
- Internet slang (2024-2025): yyds、绝绝子、破防、内卷、i人/e人
- Regional dialect: 倍儿(Beijing)、嗲(Shanghai)、巴适(Sichuan)

**Scoring**:
- No colloquial expressions: +10 points
- Very few (1-2): +7 points
- Some (3-5): +4 points
- Rich colloquialisms (>5): 0 points

**Read** `references/detection_features.md` for detailed colloquial expression lists.

### Step 3: Structure Feature Analysis (30 points)

#### 3.1 Paragraph Uniformity (0-10 points)

Calculate paragraph length standard deviation:

1. Split text into paragraphs (by blank lines/newlines)
2. Count sentences per paragraph (split by 。!?.)
3. Calculate standard deviation

**Scoring**:
- StdDev < 1.0 (highly uniform): +10 points
- StdDev 1.0-2.0: +7 points
- StdDev 2.0-3.0: +4 points  
- StdDev > 3.0 (natural variation): 0 points

**Insight**: AI generates uniform paragraphs; humans vary greatly (1 sentence → 15 sentences).

#### 3.2 Sentence Uniformity (0-10 points)

Calculate sentence length standard deviation:

1. Split all sentences (by 。!?.)
2. Count characters per sentence
3. Calculate standard deviation

**Scoring**:
- StdDev < 5 chars (highly uniform): +10 points
- StdDev 5-10 chars: +7 points
- StdDev 10-15 chars: +4 points
- StdDev > 15 chars (natural variation): 0 points

**Insight**: AI prefers 15-25 character sentences; humans range 5-60 characters.

#### 3.3 List Overuse (0-10 points)

Calculate percentage of content in lists:

**List markers**:
- Numeric: "1."、"2."、"一、"、"二、"
- Bullets: "-"、"•"、"◦"
- Sequential: "第一"、"第二"、"第三"

**Scoring**:
- >50% list content: +10 points
- 30-50% list content: +7 points
- 10-30% list content: +4 points
- <10% list content: 0 points

### Step 4: Content Feature Analysis (30 points)

#### 4.1 Specificity (0-10 points)

Check for concrete details using the 5W1H framework:

**Checklist** (mark present items):
- [ ] Specific dates (year/month/day: 2023年10月、去年夏天)
- [ ] Names (people: 王老师、李经理; places: 深圳、人民广场)  
- [ ] Specific numbers (not percentages: 3小时、20页、1500元)
- [ ] Real scenarios (detailed events with context)
- [ ] Verifiable facts (product names, companies: 科大讯飞、ChatGPT)

**Scoring**:
- 0 items checked: +10 points (abstract/generic)
- 1-2 items: +7 points
- 3-4 items: +4 points
- All 5 items: 0 points (highly specific)

**Example contrast**:
- ❌ Generic: "近年来,技术发展迅速" (In recent years, technology developed rapidly)
- ✅ Specific: "去年10月,我们学校引入了科大讯飞的智慧课堂系统" (Last October, our school introduced iFlytek's Smart Classroom system)

#### 4.2 Personal Voice (0-10 points)

Check for personal elements:

**Checklist** (mark present items):
- [ ] Personal experiences (narratives with "我" + past tense)
- [ ] Clear personal opinions ("我觉得"、"我认为"、"在我看来")
- [ ] Emotional expressions (太、超、真的 + adjectives; exclamations)
- [ ] Personal idioms (recurring phrases unique to author)
- [ ] Creative metaphors ("就像"、"好比" with original comparisons)

**Scoring**:
- 0 items: +10 points (impersonal)
- 1-2 items: +7 points
- 3-4 items: +4 points
- All 5 items: 0 points (strong personal voice)

#### 4.3 Content Depth (0-10 points)

Evaluate analytical quality (requires judgment):

**Assessment criteria**:
1. Does it present novel insights or unique perspectives?
2. Does it include logical reasoning and argumentation?
3. Does it analyze root causes deeply?
4. Does it offer practical, actionable solutions?
5. Does it demonstrate critical thinking?

**Scoring** (subjective evaluation):
- Purely hollow clichés: +10 points
- Has viewpoints but shallow: +7 points
- Moderate depth: +4 points
- Deep insights and analysis: 0 points

**Read** `references/scoring_rubric.md` for detailed examples and scoring guidance.

### Step 5: Calculate Total Score

Sum all dimension scores:

```
Total Score = Language (0-40) + Structure (0-30) + Content (0-30)
```

**Provide detailed breakdown**:

```
语言特征: __/40分
  - 固定模板: __/15分
  - 套话词汇: __/15分
  - 口语化: __/10分

结构特征: __/30分
  - 段落均匀性: __/10分
  - 句子均匀性: __/10分
  - 列举过度: __/10分

内容特征: __/30分
  - 具体细节: __/10分
  - 个人色彩: __/10分
  - 内容深度: __/10分

总分: __/100分
```

### Step 6: Interpret and Report

Map score to AI probability:

| Score | Rating | AI Probability | Interpretation |
|-------|--------|----------------|----------------|
| 0-20 | 极低AI味 | <10% | Almost certainly human-written |
| 21-40 | 低AI味 | 10-30% | Possibly AI-assisted, human-led |
| 41-60 | 中等AI味 | 30-60% | Mixed human-AI, needs investigation |
| 61-80 | 高AI味 | 60-85% | Primarily AI-generated, human-edited |
| 81-100 | 极高AI味 | >85% | Almost certainly AI-generated |

**Context adjustments**: Consider reducing score by 10-20 points if:
- Author is non-native Chinese speaker (naturally more formal)
- Text is highly specialized domain (technical jargon expected)
- Text type is inherently formal (academic papers, government docs)
- Time-constrained writing (rushed completion)

### Step 7: Provide Recommendations

Based on score and context, suggest next steps:

**For high AI scores (>60)**:
1. Highlight specific AI indicators found
2. Suggest verification methods (ask for drafts, writing process, etc.)
3. Recommend discussion with author if stakes are high
4. Note any contextual factors that might explain high score

**For mixed scores (40-60)**:
1. Acknowledge uncertainty
2. List evidence for both human and AI authorship
3. Suggest additional investigation if needed
4. Consider legitimate AI-assisted workflows

**For low AI scores (<40)**:
1. Note strong indicators of human authorship
2. Highlight distinctive human elements found
3. Explain why score is low despite any formal language

## Usage Examples

### Example 1: Analyzing a blog post

**User request**: "这篇文章是AI写的吗?"

**Workflow**:
1. Read the text, identify: personal blog, 800 characters, tech topic
2. Check language: found "首先其次最后" template, 8 cliché words, 2 colloquialisms
3. Check structure: paragraph stddev 0.8, sentence stddev 4.2, 15% lists
4. Check content: has specific dates/names, some personal opinions, moderate depth
5. Calculate: Language 25 + Structure 17 + Content 14 = **56 points** (中等AI味)
6. Report: "Mixed content with moderate AI indicators. Template usage and uniform structure suggest AI involvement, but personal elements indicate human editing."

### Example 2: Quick assessment

**User request**: "快速检测这段文字的AI味"

**Fast method**:
1. Scan for "首先其次再次最后" → Present (+15 language)
2. Count clichés in first 200 chars → 6 found, high density (+10 language)
3. Check for any "我觉得"/"我" + personal story → None (+7 content)
4. Quick estimate: ~50-70 points (likely AI-generated)
5. Report: "High AI probability based on template usage and lack of personal voice. Full analysis recommended if accuracy matters."

## Important Notes

**Limitations**:
- No detection method is 100% accurate
- Formal writing styles naturally score higher
- Non-native speakers may write more formally
- Some humans deliberately write in "AI style"

**Best practices**:
1. Always provide score breakdown, not just final number
2. Consider context (text type, author background, purpose)
3. Explain reasoning for each dimension score
4. Acknowledge uncertainty for ambiguous cases
5. Avoid absolute claims ("definitely AI" / "definitely human")

**When to read references**:
- `ai_keywords.md` - When scoring cliché density (2.2)
- `detection_features.md` - For detailed feature descriptions and examples
- `scoring_rubric.md` - For complete scoring guidance and examples

## Key Principles

1. **Be transparent**: Show all calculations and reasoning
2. **Be contextual**: Adjust interpretation based on text type and author
3. **Be nuanced**: Avoid binary human/AI judgments
4. **Be helpful**: Focus on actionable insights, not just scores
5. **Be humble**: Acknowledge detection limits and uncertainty
