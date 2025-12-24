# [Topic Name]

← [[README|Domain Name]] | [[../00-index|Index]]

---

## Why [Topic] Matters

**Core insight**: [1-2 sentence fundamental problem or truth this topic addresses]

**The problem**: [Concrete description of what goes wrong without understanding this]

**Staff-level insight**: [What separates Staff understanding from Senior - systems view, quantification, operational awareness]

**Principal-level insight**: [What separates Principal from Staff - organizational impact, when to invest, platform implications]

**Interview signal**: [What demonstrating this knowledge shows about your level]

---

## [Main Concept Section 1]

### [Subsection 1.1]
[Content with detailed explanation]

**Example**:
```python
# Code example showing the concept
```

### [Subsection 1.2]
[Content]

---

## [Main Concept Section 2]

[Continue with 3-5 main sections covering the topic thoroughly]

---

## Staff-Level Considerations

### Beyond Senior

**What Senior engineers typically do**:
- [Approach 1: component-level thinking]
- [Approach 2: implementation-focused]
- [Approach 3: happy path only]

**What Staff engineers add**:
- **Systems thinking**: [How this topic connects to other components, interface contracts]
- **Quantification**: [Specific numbers - latency, cost, scale impacts]
- **Failure modes**: [What breaks in production, how to detect and mitigate]
- **Operational maturity**: [Monitoring, alerting, debugging, rollback strategies]
- **Tradeoff analysis**: [Cost-benefit of different approaches with real numbers]

**Example scenario**:
[Detailed example showing Staff-level thinking in action]

---

## Principal-Level Perspective

### Organizational and Strategic Considerations

**Platform thinking**:
- [How this would work as a platform serving multiple teams]
- [Standardization vs customization tradeoffs]
- [Investment required for platform vs one-off solutions]

**When to invest vs when to defer**:
- **Invest if**: [Conditions that justify building robust solution]
- **Defer if**: [When simpler approach or manual process is fine]
- **Example**: [Real decision scenario with 5-year TCO analysis]

**Team and organizational impact**:
- [How technical decisions affect team structure]
- [Hiring implications]
- [Effect on development velocity across organization]

**Multi-year evolution**:
- **Year 0-1**: [What's appropriate at startup/prototype stage]
- **Year 1-2**: [Production maturity investments]
- **Year 2-5**: [Platform evolution timeline]

**When NOT to build**:
- [Conditions where this sophisticated solution is over-engineering]
- [Simpler alternatives that work for 80% of cases]
- **Example**: "Company X saved $2M by using [simple approach] instead of [complex solution] because [business context]"

---

## Implementation Strategies

### Strategy 1: [Approach Name] ✅

**Approach**: [Description]

**When to use**: [Specific conditions]

**Implementation**:
```python
# Detailed code example
```

**Tradeoffs**:
- **Pros**: [Advantage 1], [Advantage 2]
- **Cons**: [Disadvantage 1], [Disadvantage 2]
- **Cost**: [Actual cost implications]
- **Scale**: [How it performs at different scales]

**Real-world example**: [Company/scenario where this worked]

### Strategy 2: [Alternative Approach] ⚡
[Repeat structure for 2-4 strategies]

---

## Common Mistakes and How to Fix

### Mistake 1: [Name] 🔥

**Wrong approach**: [Description of incorrect implementation]

**Why it fails**: [Technical reason + production impact]

**What's missing**: [Staff-level consideration that was overlooked]

**Fix**: [Correct approach with explanation]

**Example**:
```python
# Before (wrong)
# [Bad code]

# After (correct)
# [Fixed code with explanation]
```

**Principal consideration**: [How this mistake scales to org-level issues]

### Mistake 2: [Name]
[Repeat for 3-5 mistakes]

---

## Interview Application

### Question: "[Typical interview question on this topic]"

#### ❌ Weak Answer (Senior-level)
"[Quote of mediocre answer that shows component-level thinking]"

**What's missing**:
- No systems thinking (doesn't connect to other components)
- No quantification (no numbers, just vague statements)
- No failure modes (only discusses happy path)
- No operational awareness (doesn't mention monitoring, rollback)

**Signals**: Senior-level, component-focused, lacks production experience

---

#### ✅ Strong Answer (Staff-level)
"[Quote of excellent answer demonstrating]:
- Systems thinking (connects multiple components)
- Quantification (specific latency/cost/scale numbers)
- Failure modes (proactively discusses what breaks)
- Operational maturity (monitoring, deployment, rollback)
- Tradeoff analysis (cost-benefit with numbers)"

**Why this is Staff-level**:
- **Systems thinking**: [Specific example from answer - e.g., "discusses how feature store connects to training AND serving"]
- **Quantification**: [Numbers used - e.g., "p99 latency 50ms, costs $5K/month"]
- **Failure modes**: [Proactive failure consideration - e.g., "staleness monitoring, circuit breakers"]
- **Operational maturity**: [Production awareness - e.g., "shadow mode, gradual rollout, automatic rollback"]
- **Business connection**: [Impact framing - e.g., "reduces oncall by 40%, saves $200K/year"]

**Signals**: Staff-level, systems thinker, production-hardened

---

#### 🎯 Principal-Level Extension
"[Additional perspective showing org-level thinking]:
- Platform implications (how this scales to 10+ teams)
- Strategic decisions (build vs buy with 5-year TCO)
- Organizational impact (team structure, velocity)
- When NOT to build (simpler alternatives)
- Long-term vision (multi-year evolution)"

**Why this is Principal-level**:
- **Platform thinking**: [Example - e.g., "This becomes shared platform when 5+ teams need it, before that it's premature"]
- **Strategic analysis**: [Example - e.g., "$10M to build vs $4M to buy Vendor X over 5 years"]
- **Organizational impact**: [Example - e.g., "Centralized team of 10 engineers vs federated model affects 40 product teams"]
- **Simplification**: [Example - e.g., "For most companies, simple heuristic works better than ML here"]
- **Multi-year vision**: [Example - e.g., "Year 1: shared library, Year 2: extract patterns, Year 3: self-service platform"]

**Signals**: Principal-level, organizational strategist, knows when NOT to build

---

## Quantitative Framework

[If applicable: decision matrix, cost analysis, or quantitative model]

**Example: Cost-Performance Analysis**

| Approach | Latency | Cost/month | Complexity | When to use |
|----------|---------|------------|------------|-------------|
| Simple | 100ms | $1K | Low | <10K QPS, prototype |
| Optimized | 20ms | $10K | Medium | Production, <100K QPS |
| Sophisticated | 5ms | $50K | High | >100K QPS, latency-critical |

**Decision framework**:
```
If QPS < 10K and latency SLA > 100ms:
    → Use Simple ($1K/month)
Elif QPS < 100K and latency SLA > 20ms:
    → Use Optimized ($10K/month)
Elif latency SLA < 10ms:
    → Use Sophisticated ($50K/month)

Principal consideration: Is latency improvement worth cost?
    - Calculate revenue impact of latency reduction
    - If 10ms improvement = $5K/month revenue → not worth $49K extra cost
    - If 10ms improvement = $500K/month revenue → worth the investment
```

---

## Summary: Key Takeaways

1. **[Takeaway 1]**: [Core concept with Staff and Principal perspectives]
2. **[Takeaway 2]**: [Practical application with production reality]
3. **[Takeaway 3]**: [Common failure mode and how to avoid it]
4. **[Takeaway 4]**: [Tradeoff with quantified costs/benefits]
5. **[Takeaway 5]**: [Interview relevance and level signal]
6. **[Takeaway 6]**: [Connection to other system components]

**Staff-level principle**: [One-sentence synthesis for L6 - systems thinking, operational maturity]

**Principal-level principle**: [One-sentence synthesis for L7 - organizational impact, strategic decisions, when NOT to build]

**Interview relevance**: [How frequently tested, what it signals, must-know vs nice-to-know]

---

## Related Notes

**Within this domain**:
- [[sibling-topic-1|Related Topic 1]] - [How it connects, e.g., "Builds on concepts from..."]
- [[sibling-topic-2|Related Topic 2]] - [Connection]

**Cross-domain connections**:
- [[../other-domain/topic|Related Topic in Domain X]] - [Interface or dependency]
- [[../other-domain/topic|Another Topic]] - [How they interact]

**Prerequisites**:
- [[../prereq-domain/topic|Foundation Topic]] - [Why you need this first]

**Next steps**:
- [[../next-domain/topic|Advanced Topic]] - [Natural progression]

← [[README|Domain Name]] | [[../00-index|Index]]
