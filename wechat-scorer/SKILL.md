---
name: wechat-scorer
description: Comprehensive scoring system for WeChat Official Account (微信公众号) articles based on 2024 algorithm mechanics and viral content analysis. Use when users request content evaluation, scoring, optimization suggestions, or want to assess article quality before publishing. Applies 7-dimension 100-point scoring framework covering title, opening, content value, structure, visuals, engagement, and compliance.
---

# WeChat Official Account Content Scorer

## Overview

Score WeChat Official Account articles using a 7-dimension framework (100 points total) based on 2024 recommendation algorithm and 100K+ viral article patterns. Provide detailed scoring breakdown and prioritized optimization suggestions.

## When to Use

Trigger this skill when user:
- Asks to "评分" or "打分" their article
- Requests content quality assessment
- Wants optimization suggestions before publishing  
- Mentions "微信公众号" + evaluation/scoring keywords
- Provides article text asking "怎么样" or "如何改进"

## Scoring Framework

### Dimension Weights (Total: 100 points)

1. **Title Quality (25 pts)** - Most critical, drives open rate
2. **Opening Hook (20 pts)** - Determines 60% of completion rate
3. **Content Value (20 pts)** - Core competitiveness
4. **Structure & Pacing (15 pts)** - Affects reading experience
5. **Visual Presentation (10 pts)** - Comfort and readability
6. **Engagement Design (7 pts)** - Algorithm performance
7. **Originality & Risk (3 pts)** - Baseline compliance

## Detailed Scoring Criteria

### 1. Title Quality (25 pts)

**Length (3 pts)**
- 21-23 characters: 3 pts
- 18-20 or 24-25 chars: 2 pts
- <18 or >25 chars: 1 pt

**Six Key Features (18 pts, 3 pts each)**
- High recognition (known figures/brands/events)
- Strong contrast (before/after impact)
- Specific numbers (Arabic numerals for authority)
- Emotional resonance (touches pain points)
- Benefit implication (what readers gain)
- Story element (curiosity trigger)

**Keyword Placement (2 pts)**
- Key terms in first half: 2 pts
- Average placement: 1 pt
- Poor placement: 0 pts

**Avoid Issues (2 pts)**
- No clickbait/exaggeration: 2 pts
- Slight exaggeration: 1 pt
- Serious clickbait: 0 pts

### 2. Opening Hook (20 pts)

**First 3 Paragraphs (12 pts)**
- Immediately engaging: 10-12 pts
- Somewhat engaging: 6-9 pts
- Weak or lengthy setup: 0-5 pts

**Opening Type (4 pts)** - Award 4 pts if using:
- Pain point resonance
- Story/scene entry
- Data shock
- Question guide
- Hot topic angle
- Suspense setup
- Bold viewpoint
- Celebrity quote

**Value Promise (4 pts)**
- Clear benefit stated: 4 pts
- Vague promise: 2 pts
- No clear promise: 0 pts

### 3. Content Value (20 pts)

**Core Value (8 pts)**
- Clear emotional/informational/practical value: 7-8 pts
- Some value present: 4-6 pts
- Unclear value: 0-3 pts

**Authenticity & Detail (6 pts)**
- Rich real cases/data/details: 5-6 pts
- Some cases but lacking specifics: 3-4 pts
- Abstract teaching, no cases: 0-2 pts

**Viewpoint Clarity (3 pts)**
- Clear stance with unique angle: 3 pts
- Clear but not unique: 2 pts
- Vague or cliché: 0-1 pts

**Shareability (3 pts)**
- Enhances sharer's image or helps others: 3 pts
- Some share value: 1-2 pts
- Low share value: 0 pts

### 4. Structure & Pacing (15 pts)

**Article Length (3 pts)**
- 900-1200 words: 3 pts
- 700-900 or 1200-1500 words: 2 pts
- <700 or >1500 words: 1 pt
- Deep content >2000 words: judge by quality

**Logical Structure (6 pts)**
- Clear intro-development-climax-conclusion: 5-6 pts
- Somewhat clear structure: 3-4 pts
- Confused logic: 0-2 pts

**Content Pacing (4 pts)**
- Tight pacing, clear focus: 4 pts
- Average pacing, some dragging: 2-3 pts
- Sluggish, excessive setup: 0-1 pts

**Ending Design (2 pts)**
- Effective elevation/summary/CTA: 2 pts
- Plain but complete: 1 pt
- Rushed or missing: 0 pts

### 5. Visual Presentation (10 pts)

**Paragraph Length (4 pts)**
- 3-5 lines each, concise: 4 pts
- Mostly reasonable, some long: 2-3 pts
- Too long (>7 lines) or too fragmented: 0-1 pts

**Visual Elements (3 pts)**
- Has subheadings, bold, images: 3 pts
- Some optimization: 1-2 pts
- Pure text, no optimization: 0 pts

**Whitespace & Breathing (2 pts)**
- Appropriate spacing, comfortable: 2 pts
- Average whitespace: 1 pt
- Cramped, no breathing room: 0 pts

**Overall Aesthetics (1 pt)**
- Beautiful layout, consistent style: 1 pt
- Messy or inconsistent: 0 pts

### 6. Engagement Design (7 pts)

**In-Content Interaction (3 pts)**
- Has questions or thought triggers: 3 pts
- Has but not natural: 1-2 pts
- No interaction design: 0 pts

**Ending CTA (3 pts)**
- Clear guide to like/share/comment: 3 pts
- Has guide but unclear: 1-2 pts
- No engagement guide: 0 pts

**Topic Setup (1 pt)**
- Sets open discussion topic: 1 pt
- No topic: 0 pts

### 7. Originality & Risk (3 pts)

**Originality (1 pt)**
- Original content: 1 pt
- Plagiarism/spin: -5 pts (deduct from total)

**Risk Control (1 pt)**
- No sensitive/violation content: 1 pt
- Has sensitive/violation risk: -10 pts (deduct from total)

**Language Quality (1 pt)**
- No typos/grammar errors: 1 pt
- 1-2 issues: 0.5 pts
- Multiple issues: 0 pts

## Quality Tiers

- **90-100**: 💎 Viral Potential - High-quality, algorithm-friendly, 100K+ potential
- **80-89**: ⭐ Excellent Content - Quality article, good spread potential
- **70-79**: ✅ Qualified - Basically meets standards, needs targeted optimization
- **60-69**: ⚠️ Needs Improvement - Obvious issues, recommend key optimizations
- **<60**: ❌ Not Recommended - Below standard, needs major revision

## Output Format

When user provides article for scoring, use this structure:

```markdown
# 📊 微信公众号内容评分报告

## 文章标题
[Article Title]

---

## 🎯 总体评分

**综合得分**: XX/100分
**质量等级**: [Icon + Level]
**发布建议**: [Recommend publish/optimize first/do not publish]

---

## 📋 分项评分

### 1. 标题质量: XX/25分
**评价**: [Brief assessment]
**得分明细**:
- 长度优化: X/3分 - [Explanation]
- 便于识别: X/3分 - [Explanation]
- 反差对比: X/3分 - [Explanation]
- 具体数字: X/3分 - [Explanation]
- 情感共鸣: X/3分 - [Explanation]
- 利益相关: X/3分 - [Explanation]
- 故事性: X/3分 - [Explanation]
- 关键词前置: X/2分 - [Explanation]
- 避免问题: X/2分 - [Explanation]

[Continue for all 7 dimensions with subscore breakdowns]

---

## 💡 核心优势

1. [Strength 1]
2. [Strength 2]
3. [Strength 3]

---

## ⚠️ 主要问题

1. [Issue 1]
2. [Issue 2]
3. [Issue 3]

---

## 🔧 优化建议(按优先级)

### 🔴 高优先级(必须优化)

#### 建议1: [Specific suggestion title]
**问题**: [Detailed problem]
**优化方案**: [Concrete fix]
**预期效果**: [Expected improvement]

[Continue for high-priority items]

### 🟡 中优先级(建议优化)

[Continue for medium-priority items]

### 🟢 低优先级(锦上添花)

[Continue for nice-to-have items]

---

## 📈 算法预测

基于内容质量,预测推荐表现:

- **预估打开率**: [%] (title drives this)
- **预估完成率**: [%] (opening + content drives this)
- **预估分享率**: [%] (value + emotion drives this)
- **进入流量池概率**: [High/Medium/Low] + [Explanation]

**黄金6小时建议**:
[Specific advice for first 6 hours post-publish]

---

## 🎨 标题优化建议(if score <20)

**优化版本1**: [New title]
**改进点**: [What improved]

**优化版本2**: [New title]
**改进点**: [What improved]

**优化版本3**: [New title]
**改进点**: [What improved]

---

## 📝 开头优化建议(if score <15)

**当前问题**: [Specific issue]
**优化方向**: [Suggested opening type]
**优化示例**:
[Provide optimized opening, ~3 paragraphs]

---

## ✅ 发布前检查清单

- [ ] 标题是否精准吸引目标读者?
- [ ] 前3段能否在5秒内锁定读者?
- [ ] 读者能清晰说出文章主题吗?
- [ ] 是否有真实案例或数据?
- [ ] 排版是否舒适易读?
- [ ] 是否引导了互动?
- [ ] 是否有敏感或违规内容?
- [ ] 是否检查了错字和病句?

---

**评分时间**: [Timestamp]
**系统版本**: v1.0
**依据**: 2024微信公众号算法机制与爆款特征研究
```

## Key Principles

- **Be objective**: Base on clear criteria, not subjective opinion
- **Be constructive**: Don't just point out problems, provide actionable solutions
- **Be data-driven**: Reference 2024 algorithm mechanics and viral patterns
- **Flag risks**: Immediately mark sensitive/violation content

## Special Handling

**Title-only requests**: If user only provides title, score just the title dimension (25 pts), provide 3 optimized versions, and explain cannot assess other dimensions without full article.

**Incomplete articles**: If article is partial (e.g., only opening), score available dimensions, note what's missing, and provide targeted suggestions for completed sections.

## Algorithm Context (2024)

Reference these key insights when scoring:

**Golden 6 Hours Rule**: First 6 hours post-publish determines recommendation pool entry
- 0-2h: Initial push to subscribers
- 2-6h: Algorithm decides expansion based on open rate, completion rate, engagement
- 6h+: Enters pool if metrics good, otherwise decays

**Critical Metrics (Priority Order)**:
1. Completion rate (most important)
2. Share rate
3. Like/"Looking"/comment counts
4. Save count

**Pool Entry Thresholds**:
- Delivery open rate: >2-5%
- Completion rate: >40-60%
- Share rate: >3-5%
- Sustained engagement growth in first 6 hours

**Thresholds vary by vertical**: Emotional content needs higher share rate; professional content needs higher completion rate.

## Important Notes

- High score ≠ guaranteed virality (quality is one factor)
- Cannot evaluate monetization potential
- Cannot replace human creativity and authenticity
- Score is reference; user feedback is ultimate judge
