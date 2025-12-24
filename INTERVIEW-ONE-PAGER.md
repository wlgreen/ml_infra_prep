# ML Infrastructure Interview One-Pager
## Staff/Principal (L6/L7) Quick Reference

---

## Core System Architecture

**Offline Path (Training)**:
```
Raw Data → Processing → Feature Engineering → Training → Evaluation
(Logs)     (Spark)     (Feature Store)       (GPU)     (Metrics)
```

**Online Path (Serving)**:
```
Request → Feature Fetch → Inference → Response
(API)     (Online Store)  (GPU/CPU)   (<p99 SLA)
```

**Experimentation Loop**:
```
A/B Tests ↔ Metrics Analysis ↔ Model Comparison ↔ Iteration
```

---

## Critical Boundaries (Where Systems Fail) 🔥

1. **Offline/Online** → Training-serving skew, feature consistency
2. **Data/Model** → Label leakage, temporal validity
3. **Evaluation/Production** → Offline metrics ≠ online impact
4. **Development/Production** → Reproducibility, versioning
5. **Model/Infrastructure** → Resource constraints, latency budgets

**Staff insight**: Most ML failures occur at boundaries, not within components.

---

## High-Frequency Interview Topics ⚡

### Must-Know Topics (appear in 60%+ interviews)
1. **Point-in-time correctness** → Prevent label leakage
2. **Training-serving skew** → Feature parity (offline/online)
3. **Offline vs online metrics** → Correlation and alignment
4. **Multi-stage funnels** → Retrieval → Ranking → Re-ranking
5. **Latency optimization** → Break down budget, identify bottlenecks
6. **Cost-performance tradeoffs** → GPU vs CPU, batch vs streaming
7. **A/B testing rigor** → Assignment consistency, guardrails
8. **Distributed training** → Data/Model/Pipeline parallelism
9. **Regression detection** → Automated monitoring, rollback
10. **Migration strategies** → Multi-phase rollout, tech debt

### Key Numbers to Know
- Latency: p99 < 100-200ms for serving
- QPS: 1K-100K typical scale
- Training: $5K-$1M per run (100M-100B params)
- GPU vs CPU: 4x faster, 4x cost
- Feature staleness: <1 hour (streaming), <24 hours (batch)
- A/B test significance: >95% confidence, >5% improvement

---

## The 5-Part Answer Framework

### Part 1: Clarify Requirements (5 min)
Ask about:
- **Scale**: QPS? Dataset size? Users/items?
- **Latency**: p99 SLA? (<100ms typical)
- **Freshness**: Feature staleness? Model retraining?
- **Budget**: Infrastructure cost constraints?
- **Availability**: Uptime requirement? (99.9% typical)

### Part 2: High-Level Architecture (10 min)
- Draw end-to-end diagram (offline + online paths)
- Identify critical boundaries
- Label components with latency/cost estimates
- Set up for deep-dive

### Part 3: Component Deep-Dive (20 min)
Pick 2-3 components, quantify:
- **Latency breakdown**: Feature fetch (50ms) + Inference (30ms) + ...
- **Cost analysis**: GPU ($200/instance × 5) + Redis ($500) + ...
- **Failure modes**: Timeout → cached features, Server down → fallback
- **Tradeoffs**: Daily batch ($500/mo, 24h stale) vs Streaming ($2K/mo, <1min)

### Part 4: Tradeoffs (5 min)
Discuss alternatives:
- Option A: [approach, latency, cost, when to use]
- Option B: [approach, latency, cost, when to use]
- **Choice**: [decision + justification with numbers]
- **Revisit condition**: When to switch approaches

### Part 5: Operations (5 min)
- **Monitoring**: System health + Data quality + Model performance
- **SLOs**: Availability (99.9%), Latency (p99 <100ms), Freshness (<1h)
- **Deployment**: Shadow → 5% canary → 25% → 50% → 100%
- **Failure handling**: Graceful degradation, fallbacks

---

## Senior vs Staff vs Principal

### Senior (L5)
- Knows tools (PyTorch, Spark, Kafka)
- Designs components (feature pipeline, serving)
- Discusses happy path
- "We'll use Spark and train on GPUs"

### Staff (L6)
- **Systems thinking**: Complete architecture + boundaries
- **Quantified tradeoffs**: Specific latency/cost/QPS numbers
- **Failure modes**: What breaks and mitigation
- **Operational maturity**: Monitoring, SLOs, deployment
- "Offline: Spark ($500/mo) trains weekly ($20K/mo). Online: GPU serving (30ms, $1K/mo), Redis cache (5ms, $500/mo). Total p99 <150ms. Failure: timeout → cached features."

### Principal (L7)
Beyond Staff, adds:
- **Validate if ML needed**: Compare vs simpler alternatives
- **Platform thinking**: Multi-tenant vs one-off (10x cost savings)
- **Organizational impact**: Team velocity, cost at scale ($M/year)
- **Evolution strategy**: Year 0-1 (manual) → Year 1-2 (library) → Year 2-5 (platform)
- **Build vs buy**: Custom ($10M over 5y) vs Vendor ($2.5M) vs Wait
- "Before designing, validate if ML is worth it vs popularity-based ranking. If justified, build multi-tenant platform: $50K/mo vs $200K/mo (10 teams, dedicated infra). Self-service → teams ship features in days, not weeks."

---

## Common Interview Anti-Patterns ❌

**Red flags**:
- ❌ No clarifying questions (jumping to solution)
- ❌ Vague tradeoffs ("it depends", no numbers)
- ❌ Only happy path (no failure discussion)
- ❌ Components in isolation (no system boundaries)
- ❌ No monitoring/operations (just building)
- ❌ Over-engineering (100x current scale)

**Staff-level signals** ✅:
- ✅ Clarify constraints first (data-driven decisions)
- ✅ Quantify everything (latency, cost, QPS)
- ✅ Proactive failure discussion (what could go wrong)
- ✅ Systems thinking (components + boundaries + interfaces)
- ✅ Operational awareness (monitor, debug, deploy)

---

## Top 3 Failure Modes to Discuss 🔥

### 1. Training-Serving Skew
**Problem**: Features computed differently offline vs online
**Example**: Offline uses batch SQL, online uses streaming Flink → 15% value divergence
**Solution**: Shared code + Feature store + Shadow evaluation
**Signal**: "I'll ensure feature parity by..."

### 2. Offline-Online Metric Misalignment
**Problem**: Model with high offline AUC has low online CTR
**Example**: Offline AUC 0.85 → online CTR drops 5%
**Solution**: Offline metrics filter 80% bad models, A/B test validates online impact
**Signal**: "Offline metrics predict but don't guarantee online performance"

### 3. Point-in-Time Correctness Violations
**Problem**: Training features use future data
**Example**: user_lifetime_clicks uses current value (1000) not historical (850) → label leakage
**Solution**: Event-time queries, time-travel, versioned snapshots
**Signal**: "Features must reflect data available at prediction time"

---

## Example: Recommendation System (45-min structure)

**Clarify (5 min)**: 10K QPS, 100M videos, 500M users, <100ms p99
**Architecture (10 min)**: 3-stage funnel (Retrieval → Ranking → Re-ranking)
**Deep-dive (20 min)**:
- **Retrieval**: 100M → 2K candidates, 20ms (ANN on GPU, HNSW)
- **Ranking**: 2K → 100, 50ms (Transformer 100M params, CPU batching)
- **Re-ranking**: 100 → 20, 15ms (Diversity, freshness rules)
- **Total**: 85ms p99 (within 100ms SLA)

**Tradeoffs (5 min)**:
- GPU serving: 4x faster (25ms) but same cost (high QPS amortizes)
- Daily retraining: $20K/mo vs Weekly: $20K/mo (A/B test: <1% CTR diff)

**Operations (5 min)**:
- Monitor: Latency p99/stage, Recall@2K, NDCG@100, Online CTR
- Deploy: Shadow → 5% canary → Full (auto-rollback if CTR -5%)
- Failure: ANN timeout → fallback to popularity, Model down → cached predictions

---

## 12 Knowledge Domains

1. **Mental Models** → End-to-end thinking, offline/online paths
2. **Data Layer** → Time semantics, schema evolution, backfills
3. **Features** ⚡ → Point-in-time, skew prevention, feature stores
4. **Training** → Distributed paradigms (DP/MP/PP), GPU efficiency
5. **Evaluation** ⚡ → Offline ≠ online, regression detection
6. **Serving** ⚡ → Latency optimization, GPU vs CPU, batching
7. **Retrieval/Ranking** ⚡ → Multi-stage funnels, ANN search
8. **Experimentation** → A/B testing, assignment consistency, guardrails
9. **Benchmarking** → FLOPs ≠ latency, cost-performance frontiers
10. **Reliability** → ML failure modes, SLIs/SLOs, debugging
11. **System Evolution** → Lifecycle stages, migrations, tech debt
12. **Interview Prep** → This framework

---

## Key Principles (Memorize These)

**Systems**: "Most ML failures occur at system boundaries, not within components. Understanding interface contracts is crucial."

**Features**: "In production ML, features determine 80% of performance. Training-serving skew is the #1 failure mode."

**Metrics**: "Offline metrics filter bad models (80%). A/B tests validate online impact. High offline AUC doesn't guarantee high online CTR."

**Latency**: "Feature fetch is often 50-60% of serving latency. Optimize the bottleneck, not the model."

**Cost**: "GPU serving: 4x faster but 4x cost. Justified only for high QPS (>1K) or tight latency (<50ms)."

**Deployment**: "Shadow (0%) → Canary (5%) → Full (100%). Auto-rollback if metrics drop >5%. Never skip canary."

**Platform**: "Build shared platforms when: >10 teams, proven patterns, 2-3 year ROI. Otherwise, shared library for <5 teams."

**Principal**: "Before designing systems, ask: Is ML needed? Could simpler alternatives work? What's the organizational cost at scale?"

---

## Time Management (45-min interview)

- **0-5 min**: Clarify requirements
- **5-15 min**: High-level architecture diagram
- **15-35 min**: Deep-dive 2-3 components (quantify!)
- **35-40 min**: Operations (monitoring, deployment, failures)
- **40-45 min**: Q&A, wrap-up

**Critical**: Always save 5 min for operations. This separates Staff from Senior.

---

## Pre-Interview Checklist

- [ ] Can you draw the end-to-end ML system (offline + online)?
- [ ] Can you explain training-serving skew with an example?
- [ ] Can you break down serving latency into components?
- [ ] Can you discuss GPU vs CPU tradeoffs with numbers?
- [ ] Can you design a 3-stage retrieval/ranking funnel?
- [ ] Can you explain point-in-time correctness?
- [ ] Can you discuss A/B testing with guardrails?
- [ ] Can you describe monitoring layers (system/data/model)?
- [ ] Can you explain deployment strategies (shadow/canary)?
- [ ] Can you discuss when NOT to use ML?

**If you answered "yes" to 8+**: You're ready for Staff interviews
**If you answered "yes" to all 10**: You're ready for Principal interviews

---

**Last Updated**: 2025-12-19
**Usage**: Print and review 1 hour before interview
**Full vault**: See `/Users/leo/ml_infra_prep/00-index.md`
