# Level Framework: L5 vs L6 vs L7
## Distinguishing Senior, Staff, and Principal Engineers

---

## Overview

This framework helps calibrate interview answers and content depth across three engineering levels:
- **Senior (L5)**: Component designers
- **Staff (L6)**: Systems designers
- **Principal (L7)**: Organizational architects

**Key insight**: The progression is not about "knowing more" but about *thinking at larger scope*: component → system → organization.

---

## The Core Distinctions

### Senior Engineer (L5)
**Scope**: Individual components
**Timeline**: Quarters (3-6 months)
**Impact**: Team (5-10 people)
**Decisions**: Implementation choices

**Thinks about**:
- "How do I build this component?"
- "Which tool should I use?"
- "How do I make this work?"

**Example question**: "Design a feature store"
**L5 answer**: "I'd use Redis for online storage and S3 for offline storage. Features would be computed in Spark jobs and written to both..."

---

### Staff Engineer (L6)
**Scope**: Systems of components
**Timeline**: Years (1-2 years)
**Impact**: Organization (20-50 people, multiple teams)
**Decisions**: System architecture, tradeoffs

**Thinks about**:
- "How do components interact?"
- "What are the tradeoffs?"
- "What breaks in production?"
- "How do we operate this?"

**Example question**: "Design a feature store"
**L6 answer**: "I'd design for offline-online parity to prevent training-serving skew. Offline store (BigQuery, $2K/month) for historical point-in-time features. Online store (DynamoDB, $5K/month, <10ms p99) for serving. Same Spark pipeline writes both. This costs $7K/month but saves 20 hours/week of ML engineer time debugging skew ($50K/year value). Key failure mode is staleness—monitor feature timestamps, alert if >5 min old. Deployment: shadow mode for 1 week, canary at 10% for 1 week, full rollout."

---

### Principal Engineer (L7)
**Scope**: Platform / organizational capabilities
**Timeline**: Multi-year (3-5 years)
**Impact**: Company (100-1000 people, many teams)
**Decisions**: Strategic direction, build-vs-buy, when NOT to build

**Thinks about**:
- "Should we build this?"
- "How does this affect team structure?"
- "What's the 5-year TCO?"
- "Is there a simpler way?"

**Example question**: "Design a feature store"
**L7 answer**: "First question: do we need a feature store? We have 3 ML teams. Industry rule of thumb: build platform when 5+ teams with 70%+ overlapping needs. For 3 teams, I'd recommend shared library + oncall rotation for 1 year ($300K/year, 2 engineers). If we grow to 8+ teams, then invest in platform.

If building: 5-year TCO analysis. Build option: $2M year 1 (team of 8 engineers), $2M/year maintenance = $10M over 5 years. Buy option: Tecton at $500K/year = $2.5M over 5 years. Custom build makes sense if: (1) Feature store is competitive advantage (Google, Meta: yes. Typical company: no), (2) Can hire/retain 8 infrastructure engineers (SF: yes, other markets: hard), (3) Need deep customization (LLM features: maybe, typical ML: no).

For most companies: buy Tecton, focus ML talent on business problems. For companies where ML is the product: build in-house. If building, org structure: centralized platform team (10 engineers) + embedded ML infra (1 per product team) to balance standardization with customization speed."

---

## Detailed Comparison by Dimension

### 1. Systems Thinking

| Level | Thinking Scope | Example |
|-------|----------------|---------|
| **L5** | Component in isolation | "I'll use a transformer model for ranking" |
| **L6** | System of components | "I'll use 3-stage funnel: retrieval (ANN, 20ms) → ranking (transformer, 50ms) → re-ranking (diversity, 10ms). Total latency 80ms within 100ms SLA" |
| **L7** | Platform serving multiple systems | "Multi-stage funnel is standard pattern across 10 product teams. I'd build shared candidate generation service (1 team, 5 engineers) that all teams use for Stage 1. Teams customize Stage 2-3 for their use case. Saves $2M/year vs each team building their own." |

### 2. Quantification

| Level | Numbers Provided | Example |
|-------|------------------|---------|
| **L5** | Few or none | "GPU serving is faster" |
| **L6** | Specific numbers with context | "GPU serving: 10ms p99, costs $50/hour, serves 4000 QPS. CPU serving: 50ms p99, costs $20/hour, serves 640 QPS. Break-even at ~500 QPS" |
| **L7** | Multi-year TCO with business impact | "At 10K QPS, GPU costs $36K/month vs CPU $25K/month (+$11K). But 40ms latency improvement increases engagement 2% = $500K/month revenue. ROI: spend $132K/year to gain $6M/year revenue (45× return). Migration cost: 6 months, 10 engineers = $600K one-time" |

### 3. Failure Modes

| Level | Failure Discussion | Example |
|-------|-------------------|---------|
| **L5** | Happy path only | "The model will return predictions" |
| **L6** | Specific failure modes + mitigation | "Failure modes: (1) Feature fetch timeout (mitigation: 100ms timeout + fallback to cached), (2) Model serving down (circuit breaker + fallback to simple model), (3) Prediction cache cold (pre-warm on deploy). Monitor: error rate, fallback rate, latency p99" |
| **L7** | Organizational failure patterns + prevention | "Across 10 product teams using shared serving platform, failure patterns: (1) One team's bad model causes resource exhaustion for all (mitigation: resource quotas per team), (2) Platform team becomes bottleneck (mitigation: self-service deployment + embedded infra engineers), (3) No oncall ownership (mitigation: platform team owns infra, product teams own model quality). Cost of platform failure: $1M/hour revenue impact across all teams, so invest in 99.9% availability ($500K/year SRE team worth it)" |

### 4. Operational Maturity

| Level | Operations Discussion | Example |
|-------|----------------------|---------|
| **L5** | Basic monitoring | "We'll monitor error rates" |
| **L6** | Comprehensive operations | "Monitoring: prediction latency (p50/p99), error rate, fallback rate, feature staleness. Alerting: latency p99 >100ms for 5min, error rate >1% for 5min. Deployment: shadow mode 3 days, canary 5% for 1 week with auto-rollback if metrics degrade >5%. Debugging: distributed tracing, request replay, shadow evaluation" |
| **L7** | Operational standards across org | "Set org-wide SLO framework: p99 latency <100ms (user-facing), <500ms (batch). All teams report to central dashboard. SRE team (5 people, $750K/year) provides: (1) Oncall training, (2) Incident management playbooks, (3) SLO review quarterly. This standardization reduced MTTR from 4 hours to 30 minutes across organization (saves $5M/year in outage costs)" |

### 5. Business Connection

| Level | Business Awareness | Example |
|-------|-------------------|---------|
| **L5** | Technical focus | "The model improves accuracy by 2%" |
| **L6** | Technical→Business link | "2% accuracy improvement reduces false positives from 10K to 8K per day. Each false positive costs $5 in customer service, so saves $10K/day = $3.6M/year" |
| **L7** | Strategic business impact | "ML platform enables 40 product teams to ship models 10× faster (1 week instead of 10 weeks). Velocity improvement: 40 teams × 10 models/year × 9 weeks saved = 3600 engineering weeks/year saved. At $200K engineer cost, that's $14M/year value. Platform costs $3M/year to operate, so ROI is 4.7×. This velocity is competitive advantage—enables quarterly product launches vs competitors' annual cadence" |

---

## Interview Answer Patterns

### Pattern 1: Problem Clarification

**L5**: Jumps to solution
- "I'd build a feature store using Redis and S3"

**L6**: Asks about scale, requirements
- "What's the QPS? How many features? Latency SLA? Number of ML models?"

**L7**: Asks about business context, alternatives
- "Before designing, what's the business problem? Do we have 5+ teams that need this? What's the competitive landscape? Is feature store our moat or commodity? What's the build-vs-buy trade-off?"

---

### Pattern 2: Architecture Description

**L5**: Describes components
- "Feature store has two parts: online and offline storage. Spark jobs compute features."

**L6**: Describes system with interfaces and failure modes
- "3-layer architecture: (1) Ingestion (Kafka → Flink, 1min latency), (2) Storage (offline: S3, online: DynamoDB), (3) Serving (read API, <10ms p99). Critical interface: same computation writes both stores (prevents skew). Failure modes: staleness (monitor timestamps), cache misses (pre-warm), upstream data delays (fallback to stale)."

**L7**: Describes platform strategy and evolution
- "Phase 1 (Year 0-1): Shared library for 2-3 teams, manual deployment. Phase 2 (Year 1-2): Extract common platform after patterns emerge, 8-person team. Phase 3 (Year 2+): Self-service deployment, multi-tenancy, cost allocation. This staged approach avoids premature platform (saves $2M in wasted effort) while capturing savings when scale justifies it (saves $4M/year at 10+ teams). Alternative: buy Tecton for $500K/year if ML isn't our core competency."

---

### Pattern 3: Tradeoff Analysis

**L5**: States opinion
- "GPUs are better for serving"

**L6**: Quantifies tradeoffs
- "GPU: 10ms latency, $50/hour, good for >500 QPS. CPU: 50ms latency, $20/hour, good for <500 QPS. Tradeoff depends on QPS and latency SLA."

**L7**: Includes organizational and multi-year factors
- "GPU vs CPU decision affects team structure: GPU requires specialized ML infra team ($1M/year). Also affects vendor lock-in: switching cloud providers harder with GPU workloads. 5-year TCO: GPU saves $500K/year in compute but costs $1M/year in specialized team, net negative ROI unless we're at >50K QPS. Strategic consideration: if latency drives revenue (ads, recommendations), GPU worth it regardless of cost. If batch workloads (analytics), CPU sufficient. Decision should align with company strategy: growth vs profitability, fast vs cheap."

---

## When to Show Principal-Level Thinking

### Appropriate Times:
✅ Build vs buy decisions
✅ Platform vs one-off decisions
✅ Multi-year evolution planning
✅ Team structure and organizational impact
✅ When to NOT build something
✅ Vendor selection and strategy
✅ Cost optimization at org scale
✅ Technical debt prioritization across teams

### Don't Overdo It:
❌ Don't immediately jump to org-level in every answer (seems disconnected)
❌ Don't skip Staff-level details to get to Principal (need both)
❌ Don't use Principal-level as excuse to avoid technical depth (still need details)
❌ Don't bring up org structure if question is specifically technical

**Balance**: Show technical depth (Staff-level) THEN extend to organizational implications (Principal-level).

---

## Content Writing Guidelines

### For README Files

**Include all three levels**:
```markdown
### What Makes a Staff-Level Answer

**Senior (L5)**:
- [Component-level capability]
- Example: [Quote]

**Staff (L6)**:
- [Systems-level capability]
- Example: [Quote showing systems thinking, quantification, failure modes]

**Principal (L7)**:
- [Org-level capability]
- Example: [Quote showing platform strategy, build-vs-buy, team impact]
```

### For Deep-Dive Files

**Include dedicated sections**:
```markdown
## Staff-Level Considerations
[Systems thinking, quantification, failure modes]

## Principal-Level Perspective
[Platform thinking, strategic decisions, org impact, when NOT to build]

## Interview Application
### Weak Answer (Senior-level)
### Strong Answer (Staff-level)
### Principal-Level Extension
```

---

## Key Takeaways

1. **L5 → L6**: Component → System (add: interfaces, failure modes, quantification, operations)
2. **L6 → L7**: System → Organization (add: platform thinking, strategic decisions, team impact, simplification)
3. **Interview pattern**: Start with clarification, show L6 technical depth, extend to L7 strategy
4. **Content pattern**: All levels in READMEs, dedicated sections in deep-dives
5. **Balance**: Need L6 systems thinking before L7 strategy (don't skip levels)

**Principle**: Each level adds a layer of scope, not just more knowledge. Great L7s are great L6s who also think about organizations and strategy.
