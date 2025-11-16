# WeChat Skills Marketplace

A collection of specialized skills for WeChat Official Account (微信公众号) content creation, analysis, and optimization.

## Overview

This marketplace provides professional tools for creating high-quality WeChat content, detecting AI-generated text, humanizing technical writing, and optimizing articles for maximum engagement.

## Available Skills

### 1. AI Detector (`ai-detector`)

Comprehensive Chinese AI writing detection and scoring system.

**Use cases:**
- Detect AI-generated content
- Score "AI味" (AI flavor) in Chinese text
- Analyze writing authenticity
- Evaluate if text is human-written or AI-generated

**Key features:**
- 100-point scoring system
- Analysis across language, structure, and content features
- Detailed authenticity reports
- Specific improvement recommendations

### 2. Humanize (`humanize`)

Transform AI-generated tech content into authentic, human-flavored writing.

**Use cases:**
- Tech tutorials and how-to guides
- 踩坑 (pitfall) stories and debugging experiences
- Tech comparisons and reviews
- Performance optimization posts
- Technical blog posts

**Key features:**
- "战壕视角" (frontline perspective) approach
- Real-world stories and examples
- Conversational Chinese tech writing style
- Reduces AI-generated feel

### 3. WeChat Scorer (`wechat-scorer`)

Comprehensive scoring system based on 2024 WeChat algorithm mechanics.

**Use cases:**
- Content evaluation before publishing
- Article quality assessment
- Optimization suggestions
- Competitive analysis
- Performance prediction

**Key features:**
- 7-dimension scoring framework (100 points total)
- Covers title, opening, content value, structure, visuals, engagement, and compliance
- Algorithm-aligned recommendations
- Viral content analysis

### 4. WeChat Writer (`wechat-writer`)

微信公众号内容创作专家，提供全方位写作指导。

**Use cases:**
- 创作公众号文章
- 优化标题和开头
- 策划选题和内容结构
- 设计排版和视觉元素
- 提升阅读量和互动

**Key features:**
- 标题优化和爆款公式
- 内容策划和结构设计
- 排版规范和视觉优化
- 互动引导和留存技巧
- 算法友好的优化建议

## Installation

This marketplace is located at:
```
/Users/yunjun/.claude/plugins/marketplaces/wechat-skills
```

## Usage

To use a skill from this marketplace, invoke it in Claude Code:

```
For AI detection:
"检测这篇文章的AI味道并打分"

For humanization:
"把这篇技术文章改写得更有人情味"

For content scoring:
"给这篇公众号文章打分并提供优化建议"

For content creation:
"帮我写一篇关于XXX的公众号文章"
```

## Skill Architecture

```
wechat-skills/
├── .claude-plugin/
│   └── marketplace.json
├── ai-detector/
│   ├── references/
│   └── SKILL.md
├── humanize/
│   ├── references/
│   └── SKILL.md
├── wechat-scorer/
│   └── SKILL.md
├── wechat-writer/
│   ├── references/
│   └── SKILL.md
├── .gitignore
└── README.md
```

## Workflow Integration

These skills work together seamlessly:

1. **Content Creation Flow**:
   ```
   wechat-writer → ai-detector → humanize → wechat-scorer
   ```
   - Create content with wechat-writer
   - Check AI flavor with ai-detector
   - Humanize if needed with humanize
   - Score and optimize with wechat-scorer

2. **Content Optimization Flow**:
   ```
   wechat-scorer → humanize → wechat-scorer
   ```
   - Score existing content
   - Humanize based on feedback
   - Re-score to validate improvements

3. **Technical Writing Flow**:
   ```
   wechat-writer → humanize → ai-detector
   ```
   - Draft technical content
   - Apply humanization techniques
   - Verify authenticity score

## Best Practices

### For Maximum Engagement
1. Use **wechat-writer** for initial content creation
2. Apply **wechat-scorer** to identify weak points
3. Use **humanize** to add personal touch to technical content
4. Run **ai-detector** to ensure authentic feel
5. Final pass with **wechat-scorer** for optimization

### For Technical Content
1. Start with **wechat-writer** for structure
2. Apply **humanize** for "战壕视角" approach
3. Use **ai-detector** to check for AI patterns
4. Optimize with **wechat-scorer** recommendations

## Version History

- **1.0.0** (2025-10-26): Initial release
  - AI Detector skill
  - Humanize skill
  - WeChat Scorer skill
  - WeChat Writer skill

## License

Copyright (c) 2025 Yun Jun. All rights reserved.

## Support

For issues, questions, or feature requests, please contact:
- Email: yunjun@example.com
- Project: WeChat Content Tools

## Related Projects

- WeChat content analysis tools
- AI writing detection systems
- Content optimization frameworks
