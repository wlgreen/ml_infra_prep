# System Evolution & Technical Debt
## Managing ML Systems Over Time

**Why this matters for Staff+ interviews**: ML systems decay. Models stale, dependencies rot, infrastructure patterns ossify. Staff engineers don't just build systems—they evolve them over months and years, managing technical debt without grinding to a halt.

**Staff-level perspective**: Staff engineers balance velocity and sustainability. They quantify technical debt (oncall hours, velocity drag), prioritize paydown by ROI, and design incremental migrations that minimize risk.

**Principal-level perspective**: Principal engineers make multi-year strategic decisions that affect entire organizations. They decide when to sunset legacy systems ($800K/year maintenance vs $1M one-time migration), whether to build platforms (premature platforms waste $2-5M; delayed platforms cost $2M/year in duplication), and how technical architecture shapes team structure (centralized platform team vs federated model affects 50+ engineers). The hardest decisions aren't technical—they're organizational: coordinating 10 teams to migrate, deciding when simplicity beats sophistication, and knowing when NOT to build.

**What interviewers test**: Can you navigate the tension between shipping fast and building sustainable systems? Do you know when to pay down debt vs when to live with it? When to migrate vs rebuild? At Principal level: Can you make build-vs-buy decisions with 5-year TCO? Do you understand how technical decisions affect team structure and hiring? Can you identify when to sunset systems?

---

## Core Topics

### 1. [[lifecycle-stages|ML System Lifecycle Stages]] 🎯
**Why critical**: Different stages require different investments
- Prototype → Production → Platform maturity
- When to invest in infrastructure vs iterate on models
- Scaling challenges at each stage
- Operational maturity progression

### 2. [[migration-strategies|Migration Strategies]] 🔥
**Why critical**: Zero-downtime migrations are hard in ML
- Data migrations (schema changes, feature store migrations)
- Model migrations (architecture changes, versioning)
- Infrastructure migrations (cloud, framework upgrades)
- Rollback strategies

### 3. [[technical-debt-patterns|ML-Specific Technical Debt]] ⚡
**Why critical**: ML debt compounds faster than code debt
- Training-serving skew debt
- Feature debt (undocumented features, dependencies)
- Model debt (model zoos, versioning chaos)
- When debt is acceptable vs problematic

### 4. [[redesign-vs-iterate|When to Redesign vs Iterate]] 🎯
**Why critical**: Rewrites are expensive and risky
- Cost-benefit analysis of rebuilds
- Incremental vs big-bang migrations
- Organizational readiness
- Decision frameworks

### 5. [[platform-evolution|Platform Evolution Patterns]] 🎯
**Why critical**: Scaling from single-use to multi-team platform
- Abstraction layers and interfaces
- Backward compatibility strategies
- Platform adoption patterns
- When to build platform vs library

---

## How System Evolution Connects to Other Components

### System Evolution → [[../03-features/README|Features]]
**Connection**: Feature store migrations are high-risk evolution decisions affecting all ML teams

**Key dependency**: Feature schema changes require coordinating model retraining across teams

**Example**: Migrating from feature store v1 to v2 took Company X 9 months, 15 teams, $2M in engineering time

### System Evolution → [[../04-training/README|Training]]
**Connection**: Training infrastructure migrations affect model development velocity

**Example**: PyTorch 1.x → 2.x migration: 6 months, broke 30% of models, required retraining

### System Evolution ↔ [[../06-serving/README|Serving]]
**Connection**: Serving infrastructure evolution must maintain backward compatibility

**Example**: Migrating to new serving platform while supporting 50 production models requires dual-stack for 6 months

### System Evolution → [[../10-reliability/README|Reliability]]
**Connection**: Technical debt directly impacts oncall burden and system reliability

**Example**: Legacy monitoring debt caused 4-hour MTTR; paying down debt reduced to 30 minutes, saving $5M/year in outage costs

---

## Interview Anti-Patterns

❌ **Signals junior/mid-level thinking**:
- "Let's rewrite the entire system from scratch"
- "We'll fix technical debt next quarter" (never happens)
- "This migration will take 2 weeks" (takes 6 months)
- "We need perfect backward compatibility" (paralysis)

✅ **Signals Staff-level thinking (L6)**:
- "Incremental migration: run old and new systems in parallel for 3 months, gradually shift traffic"
- "This debt costs us $50K/month in oncall time—worth paying down. That debt is annoying but low impact—defer."
- "Migration phases: 1) new writes to both systems, 2) backfill historical data, 3) switch reads, 4) deprecate old system"
- "Backward compat for 6 months, then deprecate with migration guide and tooling"

✅ **Signals Principal-level thinking (L7)**:
- "Before migrating, let's evaluate: do we need this system at all? Legacy serving platform costs $800K/year maintenance. New platform costs $1M one-time migration + $400K/year maintenance. But we could use vendor solution for $300K/year with zero migration. For most companies, buy the vendor—focus engineering on differentiated problems."
- "This feature store migration affects 15 teams. I'd spend 3 months on organizational readiness: exec sponsorship, embedded engineers per team, shared migration tooling, weekly syncs. Technical migration is easy; organizational coordination is hard. Budget $2M total: $500K technical, $1.5M coordination and team time."
- "We have 3 different serving platforms across the org. Consolidation would save $2M/year in maintenance. But forced migration costs $3M and breaks 40 teams' workflows. Better: deprecate slowly over 3 years, only migrate when teams need new features. Cost-effective and low-risk."
- "Platform evolution decision: We have 8 ML teams, each building similar infrastructure. Do we centralize? 5-year analysis: Centralized platform team (10 eng, $2.5M/year) vs current state (8 teams × 2 eng each = 16 eng, $4M/year). Savings: $1.5M/year. But platform becomes bottleneck, slows iteration 30%. If iteration speed = revenue, centralization loses. Better: shared library now, platform at 15+ teams."

---

## Common Failure Modes 🔥

1. **Rewrite from scratch**: 18 months, misses requirements, teams resist migration
2. **Debt accumulation**: Small debts compound, system grinds to halt
3. **Migration without rollback**: New system breaks, can't go back, outage
4. **Premature platform**: Build platform before use cases are understood
5. **Breaking changes**: Force migration without backward compat, break downstream

---

## What Distinguishes Levels

**Senior (L5)**:
- Implements features, follows existing patterns
- Identifies technical debt
- Executes migrations planned by others

**Staff (L6)**:
- Designs migration strategies
- Prioritizes debt paydown by impact
- Decides when to rebuild vs patch
- Plans system evolution over quarters
- Balances velocity vs sustainability

**Principal (L7)**:
- Sets technical direction for platform evolution
- Identifies cross-team debt patterns
- Designs platform interfaces for multi-year evolution
- Connects technical decisions to organizational impact
- Knows when to sunset systems

**Example - Platform Consolidation Decision at Company X**:
- **Context**: 50 ML teams, 3 different serving platforms (built over 5 years by different teams)
- **Technical debt**: $4M/year in duplicate maintenance (12 eng across 3 platforms), inconsistent SLOs, hard to share learnings
- **L7 analysis**:
  - **Option A - Forced migration**: Consolidate to 1 platform. Savings: $2.5M/year maintenance. Cost: $5M migration (18 months, breaks workflows for 30 teams), high organizational resistance
  - **Option B - Slow deprecation**: Freeze investment in 2 legacy platforms, make new platform best option (self-service deployment, better monitoring). Let teams migrate when they need new features over 3 years. Cost: $1M investment in new platform improvements. Natural migration: 15 teams in Year 1, 20 in Year 2, 15 in Year 3
  - **Option C - Do nothing**: Accept $2.5M/year ongoing cost, avoid migration risk
- **Principal decision**: Option B. Reasoning: Organizational velocity matters more than short-term cost savings. Forced migration would block 30 teams for 6 months = $6M in opportunity cost. Slow deprecation aligns incentives—teams migrate when it benefits them. Total 3-year cost: $7.5M maintenance + $1M investment = $8.5M vs Option A $5M migration + $4M maintenance = $9M. Option B cheaper AND lower risk.
- **Organizational strategy**: Created "Platform Rationalization" working group (Principal + 5 staff from different teams), quarterly scorecards on migration progress, exec-level reporting. Technical problem became organizational coordination challenge. After 3 years: 48 teams on unified platform, $2.5M/year saved, zero major incidents from migration.

---

## Key Takeaways

1. **Systems decay**: Models stale, dependencies rot, patterns ossify—plan for evolution from day one
2. **Incremental migration**: Run old and new in parallel, gradually shift traffic, always have rollback
3. **Debt is quantifiable**: Measure cost (oncall hours, velocity drag), prioritize by ROI
4. **Rewrite rarely**: Incremental evolution beats big-bang rewrites 95% of the time
5. **Platform last**: Build for one use case, extract patterns, generalize to platform—not vice versa

**Staff-level principle**: System evolution is a continuous process, not a phase. The goal isn't zero debt (impossible) but managing debt at acceptable levels while maintaining velocity.

**Principal-level principle**: The hardest evolution decisions aren't technical—they're organizational. Forced migrations break teams; slow deprecation aligns incentives. The best platform is the one you don't build until patterns emerge. When evaluating legacy systems, ask first: "Do we need this at all?" Most expensive technical decision: building when you should buy, or migrating when you should sunset.
