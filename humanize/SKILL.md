---
name: humanize
description: Transform AI-generated tech content into authentic, human-flavored writing for technical blogs and WeChat Official Accounts. Features 11 diverse opening strategies with automatic selection and smart avoidance. NEW ENHANCEMENTS - Platform adaptation (Juejin/Zhihu/WeChat/Blog-specific styles), over-humanization warnings (negative examples library with 7 failure types), and 5-layer technical accuracy verification system. Balances 30% personal expression with 70% technical content. Use when creating tech tutorials, usage reviews, comparisons, or any content needing personal voice while maintaining technical credibility. Applies "战壕视角" (frontline perspective), real-world stories, and conversational Chinese tech writing.
---

# Humanize

## Overview

This skill helps remove "AI flavor" (AI味) from Chinese technical writing by applying proven humanization techniques. It detects AI-generated content patterns and transforms them into natural, engaging content with personal voice and authentic details.

## When to Use This Skill

Apply this skill when:
- Writing or editing Chinese technical blog posts
- Creating WeChat Official Account articles
- Transforming AI-generated drafts into human-sounding content
- Reviewing content that sounds "too AI"
- Needing to add personal voice to technical documentation

## How to Trigger This Skill

### Automatic Mode (Default - Recommended)
Just provide your content or request, and the skill will automatically select the most appropriate opening strategy:

```
"帮我改写这篇文章" → Auto-detect and apply best opening
"写篇介绍Prisma的文章" → Auto-select opening based on content type
"人性化这段文字" → Analyze and apply appropriate strategy
```

### Explicit Mode (Precise Control)
Specify the exact opening type you want:

```
"用对比触发型开头，写篇Express vs Fastify的文章"
"开头换成轻吐槽型"
"给我生成3个数据观察型的开头"
```

**Supported Opening Keywords:**
- 踩坑型 / 战壕视角 (pitfall/frontline)
- 数据观察型 (data/observation)
- 反常识型 (counter-intuitive)
- 问题溯源型 (problem-source)
- 工具方法型 (tool/method)
- 直接体验型 (direct-experience)
- 对比触发型 (comparison)
- 使用契机型 (usage-occasion)
- 预期现实型 (expectation-reality)
- 轻吐槽型 (light-complaint)
- 场景限定型 (scenario-limited)

### Smart Avoidance Mode
Ask to avoid repetition, and the skill will track recent opening types:

```
"写篇Kubernetes的文章，别用我最近用过的开头类型"
"最近别老用踩坑开头了"
```

### Interactive Mode
Request suggestions first:

```
"帮我写篇介绍Tailwind CSS的文章"
→ Skill suggests 2-3 suitable opening types
→ You choose, then it generates
```

## Opening Strategies

### Strategy Selection by Article Type

**Problem-solving / Debugging (问题排查类)**
→ Use: 踩坑型 (10% frequency), 数据观察型, 问题溯源型

**Tool/Library Review (工具/库使用心得)**
→ Use: 直接体验型, 对比触发型, 预期现实型, 轻吐槽型

**Best Practices / Architecture (最佳实践/架构)**
→ Use: 数据观察型, 反常识型, 场景限定型

**Tutorial / How-to (教程类)**
→ Use: 工具方法型, 使用契机型

### Opening Type Library

#### **1. Data/Observation Opening (数据/观察型)** - 30%
```
最近看了200多个生产环境的配置,发现80%的团队都在这个地方栽过跟头。
```
**Best for:** Best practices, experience summaries
**Authenticity:** Specific data + clear observation scope
**When to use:** When you have real statistics or broad observation experience

#### **2. Counter-Intuitive Opening (反常识/挑战型)** - 25%
```
都说Redis要用主从,但我们3年来一直用单机,QPS照样扛到50万。
```
**Best for:** Tech selection, performance optimization
**Authenticity:** Specific data + surprising conclusion
**When to use:** When challenging common assumptions with real experience

#### **3. Problem-Source Opening (问题溯源型)** - 20%
```
为什么Node.js的内存泄漏这么难查?因为大部分人根本没搞清楚V8的GC机制。
```
**Best for:** Deep dives, architecture analysis
**Authenticity:** Direct, no fluff, gets to the essence
**When to use:** When explaining fundamental concepts or root causes

#### **4. Tool/Method Opening (工具/方法型)** - 15%
```
今天分享个调试技巧:用Chrome的Memory Profiler三步定位内存泄漏。
```
**Best for:** Tool tutorials, tips sharing
**Authenticity:** Practical, straight to the point
**When to use:** When sharing specific techniques or workflows

#### **5. Real Pitfall Opening (真实踩坑型)** - 10% MAX!
```
上周四凌晨2点,监控突然报警,CPU直接打满...
```
**Best for:** Incident postmortems, special cases
**Authenticity:** Specific time + details
**⚠️ CRITICAL:** Limit to 10% to avoid appearing fake!
**When to use:** Only for genuine production incidents with specific details

### Usage Review Openings (使用心得类专用)

#### **6. Direct Experience Opening (直接体验评价型)** - Most Common
```
用了一个月Prisma，说几个真实感受。
Bun真的比Node快吗？测了三天，结果有点意外。
```
**Characteristics:** Straightforward, no fluff, immediate topic entry
**Authenticity:** Clear usage duration + no value judgment upfront

#### **7. Comparison Trigger Opening (对比触发型)**
```
从Express迁到Fastify，主要是因为这三点。
试了五个状态管理库，最后还是选了Zustand。
```
**Characteristics:** Shows selection context and comparison scope
**Authenticity:** Has filtering process, not blind recommendation

#### **8. Usage Occasion Opening (使用契机型)**
```
公司让我调研ORM方案，顺手试了试Prisma。
重构老项目时接触到Zod，发现确实好用。
```
**Characteristics:** Explains why you used it, not writing for writing's sake
**Authenticity:** Has specific usage scenario

#### **9. Expectation vs Reality Opening (预期vs现实型)**
```
Tauri号称比Electron轻，实际打包出来还是60MB。
都说Vite快，但我们的老项目迁移过去反而慢了。
```
**Characteristics:** Breaks expectations, shows real experience
**Authenticity:** Has gap, not blind praise

#### **10. Light Complaint/Recommendation Opening (轻吐槽/轻推荐型)**
```
Vercel的免费额度，个人项目够用了。
Turborepo的配置，真的不如想象中简单。
```
**Characteristics:** Casual, like chatting with friends
**Authenticity:** Conversational + no excessive decoration

#### **11. Scenario-Limited Opening (场景限定型)**
```
小团队用Notion做知识库，这些坑要注意。
个人博客用Astro，性能和开发体验都不错。
```
**Characteristics:** Clear scope, no exaggeration
**Authenticity:** Limited use cases, honest about limitations

### Authenticity Checklist

Before publishing, check:
- [ ] In past 5 articles, is pitfall opening used more than 2 times?
- [ ] Are times/data specific? (Avoid "前几天", "很多")
- [ ] Are there verifiable details? (Tool versions, error messages, config params)
- [ ] Does conclusion match your tech stack? (Don't write about tech you don't use)
- [ ] Are failure experiences real? (Readers can sense if you actually tried)

### Authenticity Enhancement Tips

**1. Leave blank space and uncertainty**
```
❌ 我找到了完美的解决方案
✅ 这个方法目前看起来稳定,但不确定高并发下会不会有问题
```

**2. Admit limitations**
```
❌ 这个方案适用于所有场景
✅ 我们的QPS在1万以下,更大的量级没测试过
```

**3. Show thought process**
```
❌ 后来我用了XXX方法
✅ 一开始想用Redis,但考虑到团队没人会,最后还是选了MySQL
```

**4. Usage review principles**
- ✅ **Lightweight:** 1-2 sentences to enter topic, no preamble
- ✅ **Specific:** State duration and scenario clearly
- ✅ **Restrained:** Don't use "完美", "最佳", "必须"
- ✅ **Balanced:** Mention both pros and cons
- ❌ **Avoid:** "今天给大家分享", "让我们一起探索"

## Core Workflow

### 0. Platform Adaptation (NEW!)

**Before you start, determine the target platform:**

Quick platform selection:
- **Juejin (掘金)** → Young devs, practical, code-heavy (30-40% code)
- **Zhihu (知乎)** → Rational, data-driven, logic-oriented (20-30% code)
- **WeChat** → Story-driven, mobile-first, interaction-focused (<20% code)
- **Blog** → Flexible, in-depth, comprehensive (code unlimited)

**Trigger with:**
```
"写篇适合掘金的文章"
"改成知乎风格"
"这篇要发公众号"
```

**Or auto-detect from context.**

For detailed platform guidelines, read `references/platform-adaptation.md`.

**Quick adaptation:**
- Juejin: Practical opening + specific data + code examples
- Zhihu: Rational analysis + comparison + objective tone
- WeChat: Story opening + short paragraphs + interaction CTA
- Blog: Comprehensive structure + detailed explanation

### 1. Quick Assessment

First, quickly identify if content has AI flavor:

**Immediate red flags:**
- Uses "首先、其次、再次、最后" pattern
- Contains 10+ empty phrases per 500 characters (综合性、系统性、全面性...)
- Completely lacks colloquial expressions
- Has uniform paragraph/sentence lengths
- Missing specific details (names, dates, numbers)

If 3+ red flags present → proceed to full detection and humanization.

### 2. Detect AI Patterns (Optional Full Scan)

For comprehensive analysis, read `references/ai-detection-patterns.md` which contains:
- Model-specific fingerprints (Claude, GPT, Gemini, Chinese models)
- Universal AI indicators
- Scoring system (0-100 points across 3 dimensions)
- Confidence levels by model

**When to use full scan:**
- Content source unknown or needs verification
- Client requires AI detection report
- Creating training examples

**Quick scoring (without reading reference):**
- **Language** (40pts): template usage + empty phrases + colloquial level
- **Structure** (30pts): paragraph uniformity + sentence uniformity + list overuse  
- **Content** (30pts): specific details + personal touch + depth

Scores:
- 0-20: Very low AI flavor
- 21-40: Low AI flavor (possible AI assist)
- 41-60: Medium AI flavor (human-AI hybrid)
- 61-80: High AI flavor (mainly AI)
- 81-100: Very high AI flavor (almost certainly AI)

### 3. Apply Humanization Techniques

For detailed techniques, read `references/humanization-techniques.md` which includes:
- Core principles (vary structure, reduce transitions, add personal elements)
- Specific word substitutions
- Chinese-specific techniques (colloquial elements, network slang, dialects)
- Structural techniques
- Content enhancement strategies

**⚠️ CRITICAL: Avoid Over-Humanization!**

Before applying techniques, be aware of common pitfalls (see `references/negative-examples.md`):
- ❌ Over-colloquialization (粗俗语言, 过度口语化)
- ❌ Excessive emotionalization (emoji过载, 情绪发泄)
- ❌ Overuse of internet slang (小众梗, 阴阳怪气)
- ❌ Loss of professionalism (娱乐化, 标题党)
- ❌ Fabricated experiences (虚假具体化)

**Balance point:** 30% personal expression + 70% technical content

**Quick humanization checklist (no reference needed):**

1. **Remove fixed templates**
   - Replace "首先其次再次最后" with natural transitions
   - Vary transition words: 不过, 另外, 所以

2. **Add specific details**
   - Include dates: "去年10月" instead of "近年来"
   - Add names: "科大讯飞" instead of "某公司"
   - Use numbers: "3小时" instead of "较长时间"

3. **Inject personal voice**
   - Add experiences: "我刚开始也不信..."
   - Include opinions: "说实话..."
   - Show emotions: "太爽了!", "服了"

4. **Break uniform structure**
   - Vary sentence length: short (5字), medium (15-20字), long (40-60字)
   - Mix paragraph sizes: single-sentence, medium (3-5句), long (8-15句)

5. **Add colloquial flavor**
   - Use particles: 呢、吧、啊
   - Add slang: 搞定、折腾、yyds
   - Include intensifiers: 挺、特别、超

### 4. Context-Specific Application

**Technical blog posts (战壕视角 - frontline perspective):**
```
Structure: Problem discovered → Initial attempts (failures) → Investigation → Solution → Lessons learned
Voice: First-person, show debugging process, mention tools/versions
Tone: Conversational but professional, share frustrations and wins
Openings: 踩坑型 (sparingly!), 数据观察型, 问题溯源型
```

**Tool/Library reviews (工具库使用心得):**
```
Structure: Context → Experience → Pros/Cons → Specific scenarios → Conclusion
Voice: Direct evaluation, balanced perspective, specific metrics
Tone: Casual but informative, like chatting with a colleague
Openings: 直接体验型, 对比触发型, 预期现实型, 轻吐槽型
```

**WeChat Official Accounts:**
```
Opening: Surprising statement, personal story, or hot topic hook
Avoid: "今天给大家分享...", "首先让我们了解..."
Prefer: "去年的今天,我...", "说实话,我一开始也不信..."
Openings: All types work, but vary frequently to avoid pattern
```

**Social media:**
```
Short paragraphs (1-3 sentences)
Moderate emoji usage
Network slang appropriate for platform
Interactive elements (questions)
Openings: 轻吐槽型, 反常识型, 预期现实型
```

### 5. Technical Accuracy Check (NEW!)

**MANDATORY FINAL STEP before publishing:**

After humanization, verify technical correctness using the 5-layer check system (see `references/technical-accuracy.md` for details):

**Layer 1: Terminology** (30 seconds)
- [ ] API/function names unchanged?
- [ ] Technical concepts use standard terms?
- [ ] Framework/library names accurate?
- [ ] Configuration parameters correct?

**Layer 2: Data** (30 seconds)
- [ ] Performance numbers accurate?
- [ ] Version numbers complete?
- [ ] Percentages/multipliers preserved?
- [ ] Configuration values exact?

**Layer 3: Logic** (1 minute)
- [ ] Cause-effect relationships clear?
- [ ] Applicability conditions stated?
- [ ] Dependencies mentioned?
- [ ] Limitations specified?

**Layer 4: Code** (if applicable)
- [ ] Code logic intact?
- [ ] Key steps preserved?
- [ ] API calls accurate?

**Layer 5: Conclusions** (30 seconds)
- [ ] Conclusions have qualifiers?
- [ ] Data not exaggerated?
- [ ] Avoid absolute statements?
- [ ] Test environment info retained?

**Quick check (2 minutes total):**
```
1. Compare original vs. rewritten side-by-side
2. Verify all numbers match
3. Verify all technical terms match
4. Verify logic flow intact
5. If ANY discrepancy found → Fix before publishing
```

**Golden rule:** Accuracy > Readability. When in conflict, choose accuracy.

## Quick Reference Guide

### Top 10 AI Giveaways in Chinese

1. **首先其次再次最后** - The ultimate template
2. **综合性、系统性、全面性...** - Empty adjectives
3. **推动、促进、提升、优化...** - Vague action verbs
4. **值得注意的是、需要强调的是** - Meta-commentary phrases
5. **All sentences 15-25 characters** - Robotic uniformity
6. **Perfect paragraph symmetry** - Template structure
7. **Zero colloquial expressions** - No 搞定, 折腾, 呢吧啊
8. **No specific details** - Missing who/what/when/where
9. **No personal experiences** - Generic observations only
10. **Overly positive tone** - Forced 正能量 ending

### Top 10 Humanization Moves

1. **Break the template** - "三个原因。一是... 二呢... 还有个关键的..."
2. **Add real details** - "去年10月,在深圳出差时..."
3. **Use colloquial verbs** - 搞定 instead of 完成, 折腾 instead of 处理
4. **Vary sentence length** - Mix 5字短句 with 40-60字长句
5. **Add particles** - 呢、吧、啊、哦
6. **Include emotions** - "太爽了!", "服了", "真没想到"
7. **Share failures** - "试了15种方法都不行..."
8. **Add self-talk** - "我寻思着...", "想想也是..."
9. **Use rhetorical questions** - "这能不让人生气吗?"
10. **Personal anecdotes** - "那次我为了解决这个bug..."

## Example Transformation

**Before (AI味浓 - 87/100 score):**
```
当前,随着科技的不断发展,人工智能技术在各个领域得到了广泛应用。首先,在教育领域,
AI技术有效提升了教学效率;其次,在医疗领域,AI辅助诊断提高了准确率;再次,在金融领域,
AI风控系统降低了风险;最后,在制造业,AI优化了生产流程。总而言之,人工智能技术的发展
对社会进步具有重要意义。
```

**After (Low AI flavor - 22/100 score):**
```
说实话,一开始我也不信AI能写出像样的东西。去年10月吧,公司让我们试用ChatGPT写周报,
我就抱着玩玩的心态试了试。

结果第一次生成的内容,我笑出了声——它把公司名都写错了,还瞎编了个根本不存在的项目。
拜托,那个项目半年前就砍掉了好吗?

后来我发现,AI确实能帮忙整理思路、扩充字数,但那些关键的技术细节、踩过的坑、
debug花了多少时间,它是绝对写不出来的。所以现在我的用法是:让AI生成一个框架,
然后我自己往里填真实的内容。你们觉得这样算作弊吗?
```

**Changes applied:**
- Removed 首先其次再次最后 structure
- Added specific time (去年10月) and scenario (公司让我们试用)
- Included personal reaction (我笑出了声)
- Added specific details (ChatGPT, 周报, 项目名写错)
- Used colloquial language (拜托, 好吗, 搞定)
- Varied sentence length (from 12 to 40+ characters)
- Ended with engaging question

## Resources

### references/ai-detection-patterns.md
Comprehensive guide to AI writing patterns including:
- Model-specific fingerprints (Claude, GPT, Gemini, Chinese AI models)
- Universal indicators across language, structure, and content
- Detailed scoring system (0-100 points)
- Confidence levels by detection difficulty

**When to read:** Full AI detection needed, creating detection reports, or learning model-specific patterns.

### references/humanization-techniques.md
Complete toolkit for removing AI flavor:
- Core principles and specific word substitutions
- Chinese colloquial elements, network slang, regional dialects
- Structural variation techniques
- Content enhancement with personal touch
- Context-specific applications (tech blogs, WeChat, social media)
- Quality checklist and common pitfalls

**When to read:** Detailed humanization needed, working on specific content types, or learning advanced techniques.

### references/negative-examples.md
Warning guide for over-humanization with real failure cases:
- Over-colloquialization that damages professionalism
- Excessive emotionalization that drowns technical points
- Overuse of internet slang that alienates readers
- Over-entertainment that loses technical depth
- Self-check list to maintain balance

**When to read:** Before publishing, when unsure about tone appropriateness, or learning what NOT to do.

### references/platform-adaptation.md
Platform-specific style guidelines with detailed adaptation strategies:
- Juejin (掘金): Young developers, practical focus, code-heavy
- Zhihu (知乎): Rational analysis, data-driven, logic-oriented
- WeChat Official Account: Mobile-first, story-driven, interaction-focused
- Personal Blog: Flexible, in-depth, SEO-friendly
- Cross-platform publishing strategies and quick adaptation checklist

**When to read:** Publishing to specific platforms, optimizing for different audiences, or maximizing reach.

### references/technical-accuracy.md
Systematic checks to preserve technical correctness during humanization:
- 5-layer verification: terminology, data, logic, code, conclusions
- Common error types and how to avoid them
- Before/during/after workflow
- Quick checklist for final review

**When to read:** After any rewrite, before publishing, or when accuracy is critical.

## Notes

**Balance is key:** Aim for natural, authentic writing that matches the target audience and context. Don't over-correct into unprofessional or forced casualness.

**Iterative approach:** For complex content, apply techniques gradually:
1. Remove obvious templates
2. Add specific details
3. Vary structure
4. Refine tone

**Maintain accuracy:** Humanization should preserve factual accuracy and original intent. Never sacrifice correctness for style.
