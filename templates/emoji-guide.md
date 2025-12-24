# Emoji Usage Guide
## Consistent Visual Indicators Across All Domains

---

## Topic Priority Markers (in Lists)

**Usage**: Use EXACTLY ONE priority emoji per topic in domain READMEs

### 🔥 Critical / Must-Know
**When to use**:
- Extremely high-frequency interview topic (appears in 80%+ of ML systems interviews)
- Foundational concept that other topics build upon
- Failure here causes catastrophic production issues
- Distinguishes Staff from Senior level

**Examples**:
- Training-serving skew
- Point-in-time correctness
- Offline vs online metrics alignment
- Multi-stage funnel architecture

**Interview impact**: Not knowing this immediately signals lack of production ML experience

---

### ⚡ High-Priority
**When to use**:
- Common interview topic (appears in 40-70% of interviews)
- Important for Staff-level understanding
- Production-critical but not catastrophic if misunderstood
- Frequently causes issues but with known mitigations

**Examples**:
- Feature versioning
- Shadow evaluation
- GPU vs CPU serving decisions
- Load testing strategies

**Interview impact**: Demonstrates solid Staff-level knowledge

---

### 🎯 Targeted / Specific
**When to use**:
- Specific scenario or advanced technique
- Important for particular domains but not universally critical
- Shows depth in specialized area
- Principal-level considerations

**Examples**:
- Product quantization for ANN search
- Hedged requests for tail latency
- Stratified negative sampling
- Platform evolution patterns

**Interview impact**: Differentiates strong Staff from Principal, shows domain expertise

---

### 📊 Data / Metrics-Focused
**When to use**:
- Quantitative analysis, monitoring, measurement
- Cost-performance tradeoffs
- Benchmarking and performance optimization
- Metrics design and interpretation

**Examples**:
- MFU/HFU GPU utilization metrics
- Regression detection systems
- Cost-performance analysis
- Slice-based evaluation

**Interview impact**: Shows quantitative thinking, operational maturity

---

## Content Markers (Inline Usage)

**Usage**: Use inline within text to highlight specific patterns

### ✅ Correct Approach / Best Practice
**When to use**: Mark recommended approaches, correct implementations, Staff-level thinking

**Example**:
```markdown
✅ **Staff-level framing**: "I'd design a 3-stage funnel with latency budgets per stage..."
```

---

### ❌ Anti-Pattern / Common Mistake
**When to use**: Mark incorrect approaches, things to avoid, Junior/Mid-level thinking

**Example**:
```markdown
❌ **Naive answer**: "We'll use Kafka for streaming" (without discussing semantics)
```

---

### 🔥 Critical Failure Mode (Inline)
**When to use**: Inline within text to mark production failure scenarios

**Example**:
```markdown
**Common failure mode** 🔥: Retrieval recall drops to 60%, ranking can't recover...
```

---

## Application Rules

### Rule 1: One Priority Emoji Per Topic
**Correct**:
```markdown
### 1. [[training-serving-skew|Training-Serving Skew]] 🔥
### 2. [[feature-versioning|Feature Versioning]] ⚡
### 3. [[feature-reuse|Feature Reuse]] 🎯
```

**Incorrect** (don't use multiple):
```markdown
### 1. [[training-serving-skew|Training-Serving Skew]] 🔥⚡🎯  ← TOO MANY
```

---

### Rule 2: Consistent Meaning Across Domains
**Do**: Use 🔥 for critical/must-know topics in ALL domains
**Don't**: Use 🔥 for high-priority in one domain and critical in another

---

### Rule 3: Inline Markers for Examples
**Correct**:
```markdown
✅ **Staff-level answer**: "Design 3-stage funnel..."
❌ **Weak answer**: "Use collaborative filtering..."
```

**Use freely in**:
- Interview answer comparisons
- Anti-pattern sections
- Code examples (correct vs incorrect)
- Decision frameworks

---

### Rule 4: Emoji in Filenames = Never
**Don't**: Name files with emojis
**Do**: Use descriptive names only

**Correct**: `training-serving-skew.md`
**Incorrect**: `🔥training-serving-skew.md`

---

## Priority Assignment Guidelines

### How to Decide Which Emoji

**Ask these questions**:

1. **Interview frequency**: Does this appear in >70% of interviews?
   - Yes → 🔥 or ⚡
   - No → 🎯

2. **Production impact**: Does misunderstanding this cause outages?
   - Yes, critical → 🔥
   - Yes, but recoverable → ⚡
   - Specific cases only → 🎯

3. **Level signal**: What does this demonstrate?
   - Distinguishes Senior from Staff → 🔥 or ⚡
   - Distinguishes Staff from Principal → 🎯
   - Quantitative thinking → 📊

4. **Foundational**: Do other topics depend on this?
   - Yes, foundational → 🔥
   - Somewhat → ⚡
   - Independent topic → 🎯

---

## Examples by Domain

### Domain 02: Data Layer
```markdown
### 1. [[time-semantics|Event Time vs Processing Time]] 🔥
   (Critical, 80% of interviews, foundational)

### 2. [[schema-evolution|Schema Evolution]] ⚡
   (Common, important but not catastrophic)

### 3. [[exactly-once-semantics|Exactly-Once Semantics]] 🎯
   (Specific scenario, advanced)

### 4. [[data-quality-validation|Data Quality Monitoring]] 📊
   (Metrics-focused, operational)
```

### Domain 06: Serving
```markdown
### 1. [[latency-optimization|Latency Optimization]] 🔥
   (Critical, defines serving systems)

### 2. [[batching-strategies|Batching Strategies]] ⚡
   (Common, important for GPU efficiency)

### 3. [[tail-latency-mitigation|Tail Latency Mitigation]] 🎯
   (Advanced technique, Principal-level)

### 4. [[cost-performance-tradeoffs|Cost-Performance Analysis]] 📊
   (Quantitative, strategic decisions)
```

---

## Migration Checklist

When standardizing domains, verify:

- [ ] Each topic in README has EXACTLY ONE priority emoji
- [ ] Emoji choices match guidelines (🔥 for critical, etc.)
- [ ] Consistent emoji meaning across all domains
- [ ] Inline markers (✅❌) used in examples and anti-patterns
- [ ] No emojis in filenames
- [ ] Interview sections use ✅❌ for answer comparisons

---

## Quick Reference

| Emoji | Meaning | Interview Frequency | Level Signal | Use in Lists |
|-------|---------|--------------------|--------------| -------------|
| 🔥 | Critical/Must-Know | 80%+ | Staff vs Senior | Yes, one per topic |
| ⚡ | High-Priority | 40-70% | Solid Staff | Yes, one per topic |
| 🎯 | Targeted/Specific | 20-40% | Staff vs Principal | Yes, one per topic |
| 📊 | Data/Metrics | Varies | Quantitative thinking | Yes, one per topic |
| ✅ | Correct/Best Practice | N/A | Shows right approach | Yes, inline |
| ❌ | Anti-pattern/Mistake | N/A | Shows what to avoid | Yes, inline |

---

**Principle**: Emojis are visual prioritization signals. Use them consistently to help learners identify must-know vs nice-to-know content quickly.
