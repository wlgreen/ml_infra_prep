# [Domain Name]

← [[../00-index|Index]]

---

## Why [Domain] Matters for Staff+ ML Engineers

**Core insight**: [1-2 sentence fundamental truth about this domain]

**Reality**:
- [What actually happens in production vs what people think]
- [Scale/cost/complexity reality that surprises people]
- [Common production learning that contradicts assumptions]

**Staff-level perspective**: [What separates Staff from Senior engineers in this domain - systems thinking, quantification, failure modes, operational maturity]

**Principal-level perspective**: [What separates Principal from Staff - organizational impact, platform strategy, multi-year vision, when NOT to build]

**What interviewers test**:
- [Key competency 1: e.g., systems thinking]
- [Key competency 2: e.g., quantified tradeoffs]
- [Key competency 3: e.g., failure mode analysis]
- [Key competency 4: e.g., operational maturity]

**Interview anti-pattern**: [Common Senior-level mistake that signals lack of systems thinking]

---

## Core Topics

### 1. [[topic-1|Topic Name 1]] 🔥
**What it covers**: [1-sentence description]

**Key concepts**:
- [Concept 1]
- [Concept 2]
- [Concept 3]

**Why it matters**: [Business/technical impact, Staff vs Principal perspective]

### 2. [[topic-2|Topic Name 2]] ⚡
**What it covers**: [1-sentence description]

**Key concepts**:
- [Concept 1]
- [Concept 2]

**Why it matters**: [Impact]

### 3. [[topic-3|Topic Name 3]] ⚡
[Repeat structure]

### 4. [[topic-4|Topic Name 4]] 🎯
[Repeat structure]

### 5. [[topic-5|Topic Name 5]] 📊
[Repeat structure]

---

## How [Domain] Connects to Other Components

### [Domain] → [[../other-domain/README|Other Domain 1]]
**Connection**: [How this domain's output/decisions affect the other domain]

**Key dependency**: [Specific interface or data flow]

**Example**: [Real scenario showing the connection]

### [Domain] ← [[../other-domain/README|Other Domain 2]]
**Connection**: [How the other domain affects this one]

**Key dependency**: [Specific interface]

**Example**: [Scenario]

### [Domain] ↔ [[../other-domain/README|Other Domain 3]]
**Connection**: [Bidirectional relationship]

---

## Interview Preparation

### High-Frequency Questions

1. **"[Common interview question 1]"**
   - See: [[topic-link|Relevant Topic]]
   - Key approach: [3-5 word summary]
   - Level signal: [What answering this well demonstrates]

2. **"[Question 2]"**
   - See: [[topic-link|Topic]]
   - Key approach: [Summary]

3. **"[Question 3]"**
   [Repeat for 5-7 questions]

### What Makes a Staff-Level Answer

**Senior (L5)** - Component-focused:
- Knows tools and frameworks
- Can design individual components
- Discusses happy path
- **Example**: "I'd use Spark for batch processing and deploy the model to Kubernetes"

**Staff (L6)** - Systems-focused:
- **Systems thinking**: Designs systems of components with clear boundaries
- **Quantification**: Provides specific numbers (latency, cost, scale)
- **Failure modes**: Proactively discusses what breaks and how to mitigate
- **Operational maturity**: Covers monitoring, debugging, rollback strategies
- **Business connection**: Links technical decisions to user impact, cost, velocity
- **Example**: "I'd use a 3-stage funnel (retrieval 20ms, ranking 50ms, re-ranking 15ms) to meet 100ms SLA. Retrieval uses HNSW on GPU for 95% recall@1000. Ranking uses transformer on CPU (batching 32 requests). This costs $5K/day but enables $2M/month revenue through better recommendations. Key failure mode is retrieval recall degradation—monitor with shadow evaluation and alert if drops below 90%."

**Principal (L7)** - Organizational-focused:
- **Platform thinking**: How this enables multiple teams/products
- **Organizational impact**: Effect on team structure, hiring, velocity across org
- **Long-term vision**: Multi-year evolution, when to invest vs defer
- **Build vs buy**: Strategic decisions on technology adoption
- **When NOT to**: Recognizes simpler alternatives, knows when ML isn't the answer
- **Example**: "Before building a recommendation platform, I'd evaluate: Do we have 5+ teams with 70%+ overlapping needs? (Platform threshold). What's the 5-year TCO: $10M to build + maintain vs $4M to buy Databricks? Is recommendations our competitive moat? (Google: yes, typical e-commerce: no). If building, I'd start with shared library for 1 year (2-3 teams), extract platform after patterns emerge. Platform team of 8 engineers, federated model with embedded ML infra per product team. This approach saved Company X $2M/year vs premature platform, enabled 40 teams by year 3."

---

## Common Anti-Patterns

### ❌ Anti-Pattern 1: [Name - e.g., "Over-Engineering for Future Scale"]

**What it looks like**: [Description of the mistake]

**Why it's wrong**: [Technical/organizational cost]

**What's missing**: [Staff/Principal-level thinking that's absent]

**Instead**: [Correct approach]

**Example**: [Real scenario]

### ❌ Anti-Pattern 2: [Name]
[Repeat structure for 4-5 anti-patterns]

---

## What Distinguishes Levels in [Domain]

### Senior (L5)
- [Capability 1: e.g., knows tools]
- [Capability 2: e.g., can implement components]
- [Capability 3: e.g., understands common patterns]
- **Limitation**: [What's missing - usually systems view, failure modes]

### Staff (L6)
- [Capability 1: systems thinking]
- [Capability 2: quantified tradeoffs]
- [Capability 3: failure mode analysis]
- [Capability 4: operational maturity]
- **Beyond Senior**: [What they add - cross-component thinking, production reality]

### Principal (L7)
- [Capability 1: platform/org-level architecture]
- [Capability 2: multi-year technical strategy]
- [Capability 3: organizational impact]
- [Capability 4: build-vs-buy, when NOT to build]
- **Beyond Staff**: [What they add - org coordination, strategic vision, simplification]

---

## Key Takeaways

1. **[Takeaway 1]**: [Elaboration with Staff and Principal perspective]
2. **[Takeaway 2]**: [Elaboration]
3. **[Takeaway 3]**: [Elaboration]
4. **[Takeaway 4]**: [Elaboration]
5. **[Takeaway 5]**: [Elaboration]
6. **[Takeaway 6]**: [Elaboration]

**Staff-level principle**: [One-sentence synthesis for L6]

**Principal-level principle**: [One-sentence synthesis for L7 - organizational/strategic]

---

**Study Path**:
1. Start with [[topic-1|Foundation Topic]] - [Why: establishes core concepts]
2. Study [[topic-2|Critical Topic]] - [Why: most common interview question]
3. Read [[topic-3|High-Frequency Topic]] - [Why: appears in 70% of interviews]
4. Review [[topic-4|Advanced Topic]] - [Why: distinguishes Staff from Senior]
5. Understand [[topic-5|Principal Topic]] - [Why: shows organizational thinking]

← [[../00-index|Index]]
