# AI Writing Detection Patterns

## Model-Specific Fingerprints

### Claude Sonnet 4/4.5

**Signature Phrases:**
- Excessive agreement: "You're absolutely right!", "Excellent point!", "Perfect question!"
- Opening phrases: "I understand...", "What strikes me is..."
- Experiential language: "I genuinely feel", "That puzzles me"

**Distinctive vocabulary:**
- "Complex and multifaceted" (700x more than humans)
- "Intricate interplay" (100x more)
- "Played a crucial role" (70x more)
- Character name "Marcus" in fiction
- "That's a tough one..." when uncertain

**Chinese characteristics:**
- Basic to intermediate proficiency
- Natural and smooth flow
- Less accurate for complex grammar
- Struggles with highly technical texts

### GPT-4/GPT-4o

**Signature phrases:**
- "It's worth noting that..."
- "Additionally...", "Furthermore...", "Moreover..."
- "Certainly...", "Overall...", "Below is..."
- Formulaic: "In the fast-paced world of..."

**Structure patterns:**
- Rule of Three: three-item lists everywhere
- Em dash overuse (every 2-3 sentences)
- 3-5 paragraph essays with strict structure
- Immediate jumps into bullet points

**Distinctive vocabulary:**
- "Delve" (extremely common)
- "Tapestry", "Nuances", "Landscape"
- "Crucial", "Notable", "Considerable"
- Excessive qualifiers: very, quite, rather, somewhat

**Chinese patterns:**
- Better four-character idiom usage (成语)
- Improved word segmentation
- Still has character recognition errors

### Gemini 2.5 Pro

**Language patterns:**
- Conversational and explanatory tone
- Simple vocabulary: "sugar" over "glucose"
- Crystal-clear sentences
- Skimmable formatting

**Distinctive trigrams:**
- "the way for"
- "the cascade of"
- "is not a"
- "high blood sugar"

## Chinese AI Models

### Qwen (通义千问)

**Structure:**
- Encyclopedia-like approach
- Heavy use of bullet points
- 3-5 bullet points per section
- Formal academic tone

**Vocabulary:**
- Professional terminology
- "转化率", "GMV", "ROI" (e-commerce)
- "风控", "合规" (finance)

### DeepSeek

**Characteristics:**
- Strong logical reasoning
- Visible thinking chain (gray text)
- "假设...那么...", "因此...所以..."
- Rigorous and rational
- Less colloquial

### Doubao (豆包)

**Style:**
- Youth-oriented language
- Rich emotional expression
- Network slang friendly
- Casual tone
- Emoji usage

### Kimi

**Features:**
- Long-form content specialist
- Academic flavor
- Strong citation handling
- Literature review quality
- Structured chapters

## Universal AI Indicators

### Language Features

**Transition word overload:**
- 首先、其次、再次、最后
- 一方面、另一方面
- 不仅...而且...同时...
- 值得注意的是、需要强调的是

**套话词汇 (Empty phrases):**
- 综合性、系统性、全面性、深入性、创新性
- 推动、促进、提升、优化、强化、深化
- 体系、机制、框架、模式、格局、平台
- 有效地、切实地、积极地、主动地、充分地

**Lack of colloquial expressions:**
- No: 搞定、整、弄、干、折腾、捣鼓
- No: 嘛、呢、吧、啊、呀、哈、哦
- No: 挺、蛮、特、超、贼、老、可
- No network slang: yyds, 绝绝子, 破防, emo

### Structure Features

**Paragraph uniformity:**
- Consistent paragraph length (standard deviation < 1.0)
- Each paragraph 3-5 sentences
- Like using a template

**Sentence uniformity:**
- 15-25 characters per sentence
- Minimal variation
- Standard deviation < 5 characters

**List overuse:**
- >50% content in numbered/bulleted lists
- Formulaic enumeration
- Perfect parallel structure

### Content Features

**Lack of specifics:**
- No specific dates (年月日)
- No personal/place names
- No verifiable data
- No real scenario descriptions
- Missing 5W1H (Who/What/When/Where/Why/How)

**Lack of personality:**
- No personal experiences
- No clear personal opinions
- No emotional expression
- No personal idioms
- No unique metaphors

**Content shallowness:**
- Pure empty phrases
- Superficial observations
- No deep analysis
- No original insights

## Detection Confidence Levels

**High Confidence (85-95%):**
- Claude: sycophantic phrases + experiential language
- GPT-4: Rule of Three + em dashes + "delve/tapestry"
- DeepSeek Chinese: poetic maximalism visible
- Qwen: formal structure + encyclopedia approach
- Generic Chinese AI: transition phrase overload + perfect balance

**Medium Confidence (70-85%):**
- DeepSeek English: concise but less distinctive
- GPT-4o: improved naturalness
- GLM-4: academic tone overlaps with scholars

**Lower Confidence (60-70%):**
- Kimi: most human-like
- Advanced Claude with custom styling
- GPT-4o with careful prompting

## Scoring Criteria

### Language Features (40 points)

**Fixed templates (0-15):**
- Complete "首先其次再次最后": +15
- Partial sequence words (3+): +10
- Partial sequence words (1-2): +5
- Flexible variation: 0

**Empty phrase density (0-15):**
- >20 per 1000 chars: +15
- 10-20 per 1000 chars: +10
- 5-9 per 1000 chars: +5
- <5 per 1000 chars: 0

**Colloquial level (0-10):**
- No colloquial expressions: +10
- Rare colloquial (1-2): +7
- Some colloquial (3-5): +4
- Rich colloquial (5+): 0

### Structure Features (30 points)

**Paragraph uniformity (0-10):**
- Std dev < 1.0: +10
- Std dev 1.0-2.0: +7
- Std dev 2.0-3.0: +4
- Std dev > 3.0: 0

**Sentence uniformity (0-10):**
- Std dev < 5 chars: +10
- Std dev 5-10 chars: +7
- Std dev 10-15 chars: +4
- Std dev > 15 chars: 0

**List overuse (0-10):**
- >50% lists: +10
- 30-50% lists: +7
- 10-30% lists: +4
- <10% lists: 0

### Content Features (30 points)

**Specific details (0-10):**
- 0 specific elements: +10
- 1-2 elements: +7
- 3-4 elements: +4
- 5 elements: 0

**Personal touch (0-10):**
- 0 personal elements: +10
- 1-2 elements: +7
- 3-4 elements: +4
- 5 elements: 0

**Content depth (0-10):**
- Pure empty phrases: +10
- Shallow observations: +7
- Some depth: +4
- Deep insights: 0

## Score Ratings

| Score | Rating | AI Probability | Action |
|-------|--------|---------------|--------|
| 0-20 | Very low AI flavor | <10% | Almost certainly human |
| 21-40 | Low AI flavor | 10-30% | Possible AI assist, human led |
| 41-60 | Medium AI flavor | 30-60% | Human-AI hybrid, investigate |
| 61-80 | High AI flavor | 60-85% | Mainly AI generated, human edited |
| 81-100 | Very high AI flavor | >85% | Almost certainly AI |
