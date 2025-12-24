# Interview Preparation
#interviews #system-design #staff-level

← [[../00-index|Index]]

---

## How to Use This Section

**Purpose**: Synthesize all knowledge into interview-ready frameworks and answers.

**Staff-level perspective**: Staff interviews test systems thinking (complete architecture, not just components), quantified tradeoffs (specific numbers, not vague "it depends"), and operational maturity (monitoring, failure handling, deployment). You must demonstrate production experience through detailed examples with real costs, latencies, and scale.

**Principal-level perspective**: Principal interviews go beyond system design to organizational architecture. Interviewers test: (1) Platform thinking (when to build shared infrastructure vs one-off solutions), (2) When NOT to build (simpler alternatives, buy vs build, wait), (3) Multi-year evolution strategy (how systems scale from 5 → 50 teams), (4) Organizational impact (how technical decisions affect team velocity, hiring, costs). Most candidates fail Principal interviews by giving Staff-level answers—they design great systems but don't discuss organizational implications, cost at scale ($M/year thinking), or when simpler alternatives suffice.

**Contents**:
1. **Answer Framework**: How to structure system design answers (L6 vs L7)
2. **Common Questions**: High-frequency questions with worked solutions
3. **Grading Rubrics**: What distinguishes Senior vs Staff vs Principal
4. **45-Minute Structure**: How to manage time in interviews

---

## Staff-Level Answer Framework

### The 5-Part Structure

**Part 1: Clarify Requirements (5 min)**

Ask targeted questions to understand constraints:

```
"Let me clarify the requirements to ensure I'm designing the right system:

1. **Scale**: What's the expected QPS? Dataset size? Number of users/items?
   [Example: 10k QPS, 100M users, 10M items, 1B events/day]

2. **Latency**: What's the p99 latency SLA?
   [Example: <150ms p99 for serving]

3. **Availability**: What's the uptime requirement?
   [Example: 99.9% availability]

4. **Freshness**: How fresh do features/models need to be?
   [Example: Features <1 hour stale, models <7 days stale]

5. **Budget**: What's the infrastructure cost budget?
   [Example: <$100k/month]

These constraints will drive key architectural decisions around CPU vs GPU serving, training frequency, feature computation strategies, etc."
```

**Why this is Staff-level**:
- Shows systems thinking (asking about constraints first)
- Demonstrates you'll make data-driven decisions
- Sets up for quantitative tradeoff analysis later

---

**Part 2: High-Level Architecture (10 min)**

Start with end-to-end system diagram:

```
"Let me sketch the complete system architecture, showing offline and online paths:

┌─────────────────────────────────────────────────────────────┐
│                    OFFLINE PATH (Training)                   │
├─────────────────────────────────────────────────────────────┤
│ Raw Data → Feature Engineering → Training → Evaluation      │
│ (Events)   (Spark, batch)        (GPU)     (Offline metrics)│
│    ↓            ↓                   ↓           ↓            │
│  Storage   Feature Store        Model      Validation       │
│  (S3)      (Offline table)      Registry   Suite            │
└─────────────────────────────────────────────────────────────┘
                        ↓                  ↓
┌─────────────────────────────────────────────────────────────┐
│                     ONLINE PATH (Serving)                    │
├─────────────────────────────────────────────────────────────┤
│ User Request → Feature Fetch → Model Inference → Response   │
│ (API)          (Feature Store)  (GPU/CPU)       (<150ms p99)│
│                     ↓                 ↓              ↓       │
│                Cache/Redis        Batching       Logging     │
│                (precomputed)      (32-128)       (Events DB) │
└─────────────────────────────────────────────────────────────┘

**Critical boundaries**:
1. Offline/Online: Feature parity (prevent training-serving skew)
2. Training/Serving: Model versioning (ensure compatibility)
3. Data/Model: Point-in-time correctness (prevent label leakage)

I'll now drill into each component based on your priority..."
```

**Why this is Staff-level**:
- Shows complete system understanding (not just components)
- Identifies critical boundaries (where things break)
- Uses offline/online paths mental model
- Sets up for deep-dive based on interviewer interest

---

**Part 3: Component Deep-Dive (20 min)**

Drill into specific components with quantitative analysis:

```
**Example: Feature Serving**

"Feature fetch is often the bottleneck (50-60% of serving latency), so let me design this carefully:

**Requirements**:
- 10k QPS → ~100k requests/sec for features (10 features per request)
- p99 latency < 50ms (out of 150ms budget)
- Features: User profile (slow-changing), item metadata (static), user-item interactions (real-time)

**Architecture**:

Layer 1: Request-time features (computed on the fly)
- Example: time_since_last_click = current_time - last_click_time
- Latency: <1ms (simple arithmetic)

Layer 2: Cached precomputed features (Redis)
- Example: user_lifetime_clicks (changes slowly)
- Computed: Spark job daily → written to Redis
- Served: Redis lookup (<5ms p99)
- Cache size: 100M users × 100 bytes = 10GB (fits in Redis)

Layer 3: Streaming features (Flink → Redis)
- Example: clicks_last_7d (rolling window)
- Computed: Flink increments counter on each click
- Served: Redis lookup (<5ms p99)
- Handles: 1B events/day → 11k events/sec (Flink can handle)

**Latency breakdown**:
- Redis lookups: 3 × 5ms = 15ms (parallel lookups)
- Request-time compute: 1ms
- **Total: 16ms p99** (well within 50ms budget)

**Failure handling**:
- Redis timeout (>50ms) → Use stale cache (eventual consistency)
- Redis down → Fallback to default features (degraded predictions, but still serve)
- Monitor: Cache hit rate (SLO: >95%), freshness (SLO: <1 hour)

**Cost analysis**:
- Redis: 20GB cluster → $500/month
- Flink: 10 workers → $2k/month
- Spark: Daily jobs → $500/month
- **Total: $3k/month** (within budget)

**Tradeoffs**:
- Daily batch → cheap but stale (up to 24 hours old)
- Streaming → fresh (seconds) but 4x cost
- Choice: Use streaming only for features that need freshness (clicks_last_7d), batch for others

This design balances latency, cost, and freshness based on the requirements."
```

**Why this is Staff-level**:
- Quantifies everything (latency, cost, QPS)
- Breaks down by layer (request-time, cached, streaming)
- Discusses failure modes and mitigation
- Analyzes tradeoffs explicitly
- Connects back to requirements (150ms budget, cost)

---

**Part 4: Tradeoff Analysis (5 min)**

Discuss key decisions and alternatives:

```
"Let me highlight the key tradeoffs in this design:

**Decision 1: GPU vs CPU for serving**
- Option A: CPU serving
  - Latency: 100ms per inference
  - Cost: $50/instance × 20 instances = $1k/month
  - When to use: Low QPS (<100), small models

- Option B: GPU serving
  - Latency: 25ms per inference (4x faster)
  - Cost: $200/instance × 5 instances = $1k/month
  - When to use: High QPS (>1000), latency-critical

- **Choice**: GPU serving (10k QPS, need <150ms p99)
- **Justification**: QPS high enough to amortize GPU cost, latency requirement tight

**Decision 2: Training frequency**
- Option A: Daily retraining
  - Freshness: <1 day stale
  - Cost: $5k/day × 30 = $150k/month

- Option B: Weekly retraining
  - Freshness: <7 days stale
  - Cost: $5k/week × 4 = $20k/month

- **Choice**: Weekly retraining
- **Justification**: A/B test showed daily vs weekly CTR difference <1% (not worth $130k/month)
- **Revisit condition**: If data drift increases or CTR drops >2%, switch to daily

**Decision 3: Feature freshness**
- Most features: Daily batch (cheap, stale is OK)
- Real-time features: Streaming (expensive, freshness needed)
- **Hybrid approach**: 80% batch, 20% streaming (optimize cost vs freshness)

All decisions grounded in requirements (latency, cost, freshness SLAs)."
```

**Why this is Staff-level**:
- Explicit alternatives (not just one solution)
- Quantified tradeoffs (cost, latency, freshness)
- Clear decision criteria (when to revisit)
- Shows business awareness (cost-benefit analysis)

---

**Part 5: Operational Concerns (5 min)**

Discuss monitoring, failure handling, deployment:

```
"For production readiness:

**Monitoring** (3 layers):
1. System health: Error rate (<0.1%), latency p99 (<150ms), QPS
2. Data quality: Feature null rates (<1%), distribution shifts (KL divergence <0.1)
3. Model performance: Online CTR (within 5% of baseline), model age (<7 days)

**Deployment strategy** (gradual rollout):
1. Shadow evaluation (0% traffic, validate offline)
2. 5% canary (1 day, catch obvious failures)
3. 25% → 50% → 100% (if metrics pass guardrails)
4. Auto-rollback if CTR drops >5% or error rate >1%

**Failure handling**:
- Feature store timeout → Use cached features (eventual consistency)
- Model server down → Fallback to simpler model (heuristic-based)
- Upstream data failure → Alert, use previous day's data (stale but available)

**SLOs**:
- Availability: 99.9% (8.7 hours downtime/year acceptable)
- Latency: p99 < 150ms (per requirement)
- Model freshness: <7 days (per requirement)
- Feature freshness: <1 hour (per requirement)

This ensures the system is reliable, monitorable, and can recover from failures gracefully."
```

**Why this is Staff-level**:
- Proactive (monitoring, deployment, failure handling)
- Quantified SLOs (specific numbers)
- Multi-layer approach (system/data/model)
- Shows operational maturity

---

## Common Interview Questions (Worked Examples)

### Question 1: Design a Recommendation System

See full worked example in [[recommendation-system-design|Recommendation System Design]]

**Key components**:
- Offline: Batch feature computation, training, evaluation
- Online: Candidate retrieval (ANN), ranking (GPU inference), caching
- Critical: Training-serving skew prevention, latency optimization

---

### Question 2: How to Train a 100B Parameter Model

See full answer in [[../04-training/distributed-training-paradigms|Distributed Training]]

**Key points**:
- 3D parallelism: Data parallel (8-way) + Pipeline parallel (16-stage) + Tensor parallel (8-way)
- Memory: ZeRO-1 for optimizer states, activation checkpointing
- Efficiency: 60-70% scaling efficiency (communication overhead)
- Cost: ~$800k for full training run

---

### Question 3: Reduce Serving Latency from 500ms to 100ms

See full answer in [[../06-serving/latency-optimization|Latency Optimization]]

**Key steps**:
1. Profile and break down latency (identify bottleneck)
2. Optimize bottleneck (often feature fetch, not model)
3. Use caching, batching, parallelization
4. Quantify improvements (50ms → 300ms reduction)

---

### Question 4: Prevent Training-Serving Skew

See full answer in [[../03-features/point-in-time-correctness|Point-in-Time Correctness]]

**Key strategies**:
1. Shared code for feature computation (offline and online)
2. Feature store with dual computation paths
3. Shadow evaluation (compare offline vs online feature values)
4. Automated testing in CI/CD

---

### Question 5: Debug 10% CTR Drop Overnight

See full answer in [[../10-reliability/README|Reliability]]

**Key steps**:
1. Check system health (error rate, latency)
2. Check data quality (null rates, distribution shifts)
3. Check model performance (which segments affected)
4. Timeline correlation (what changed?)
5. Root cause + mitigation (short-term and long-term fixes)

---

## Grading Rubrics: Senior vs Staff vs Principal

### Senior (L5)

**Strengths**:
- Knows tools and frameworks (PyTorch, Spark, Kafka)
- Can design individual components (feature pipeline, model serving)
- Discusses happy path (how things work when working)
- Proposes reasonable solutions

**Gaps**:
- Missing systems thinking (components in isolation, not integrated)
- Vague tradeoffs ("it depends", no quantification)
- Doesn't proactively discuss failure modes
- Limited operational awareness (monitoring, deployment)

**Example answer**:
"We'll use Spark for feature engineering, train with PyTorch on GPUs, and serve with TensorFlow Serving. We'll cache predictions in Redis."

---

### Staff (L6)

**Strengths**:
- **Systems thinking**: Designs complete systems (components + boundaries + failure modes)
- **Quantified tradeoffs**: Concrete numbers (latency, cost, QPS), explicit alternatives
- **Failure modes**: Proactively discusses what breaks and how to mitigate
- **Operational maturity**: Monitoring, SLOs, deployment strategies, debugging
- **Connects to business**: Latency → UX → metrics, cost → ROI

**Example answer**:
"The complete system has offline and online paths. Offline: Spark computes features daily ($500/mo), trains model weekly ($20k/mo) on 64 GPUs. Online: Feature fetch (50ms, cached in Redis), GPU inference (30ms, batched 32), total p99 <150ms.

Key tradeoff: GPU serving costs 4x more but is 4x faster. Given 10k QPS and <150ms SLA, GPU is justified.

Failure handling: Feature store timeout → cached features. Model server down → fallback to heuristic (popularity-based).

Monitoring: System health (latency, errors), data quality (null rates, drift), model performance (online CTR).

This design balances latency, cost, and reliability per requirements."

**Difference from Senior**:
- Complete system (not just components)
- Quantified (50ms, 30ms, 4x, 10k QPS)
- Failure modes (timeout → cached, server down → fallback)
- Operational (monitoring layers)
- Tradeoffs (GPU cost vs latency)

---

### Principal (L7)

**Strengths** (beyond Staff):
- **Architectural vision**: Sets direction for ML platform (multi-tenancy, self-service)
- **Cross-cutting concerns**: Identifies opportunities for shared infrastructure
- **Organizational impact**: Discusses how design affects team velocity, costs at scale
- **Long-term thinking**: Evolution strategy, technical debt mitigation
- **When not to ML**: Simpler alternatives, cost-benefit of ML vs rules

**Example answer** (same question, Principal framing):
"Before designing, I'd validate if ML is the right approach. What's the baseline (popularity-based ranking)? If it's only 5% worse than ML, might not be worth the infrastructure complexity and cost.

Assuming ML is justified, I'd design a **multi-tenant serving platform** that supports this rec system plus other models company-wide:

**Platform approach** (vs one-off system):
- Shared serving infrastructure → 10 teams → 10x utilization vs dedicated
- Common feature store → reduce duplicate work across teams
- Standardized deployment → faster iteration (1 day vs 1 week per model)

**Organizational impact**:
- Team velocity: Self-service feature platform → teams ship features in days, not weeks
- Cost: Shared GPU cluster → $50k/mo vs $200k/mo if each team had dedicated
- Quality: Centralized monitoring → catch data quality issues before they reach production

**Evolution strategy**:
- **Phase 1** (months 1-3): Build for this rec system (validate approach)
- **Phase 2** (months 4-6): Generalize for 2-3 other models (find common patterns)
- **Phase 3** (months 7-12): Open self-service platform to all teams (scale org-wide)

**Technical debt mitigation**:
- Design interfaces for evolution (feature store API versioned, supports migration)
- Incremental complexity (start simple, add sophistication as needed)
- Avoid premature optimization (don't build for 100 models when you have 1)

This platform approach has higher upfront cost but 10x ROI at organizational scale."

**Difference from Staff**:
- Challenges assumptions (validate ML is needed)
- Platform thinking (multi-tenant vs one-off)
- Organizational impact (team velocity, cost at scale)
- Evolution strategy (phased approach)
- Long-term view (3-12 month roadmap)

**Additional Principal-level signals**:
- **Build vs Buy decisions**: "Feature store options: (1) Build on S3+Spark: $2M first year (8 eng team). (2) Tecton managed: $500K/year, zero ops. For most companies: buy unless >50 ML engineers or feature platform is competitive advantage."
- **When NOT to build**: "Most companies don't need custom serving platforms. Managed solutions (SageMaker, Vertex AI) cost $500K-$1M/year. Build custom only if: >100 models, <10ms latency requirements, specialized hardware."
- **Organizational structure implications**: "Control/Data Plane separation at org scale: 8-person platform team (Control Plane) serves 60 product engineers (Data Plane). Previous model: 68 people all doing everything. Separation saved $2M/year, increased velocity 3×."
- **Multi-year evolution with specific timelines**:
  - "Year 0-1: Manual feature engineering (5 data scientists, $1M/year). Works fine."
  - "Year 1-2: Feature reuse becomes bottleneck (80% duplicate work). Build shared library ($200K investment)."
  - "Year 2-5: At 15 teams, shared library insufficient. Build feature platform (8 eng team, $2M/year). Saves $3M/year in duplicate work."
  - "Premature platform anti-pattern: Building feature platform at Year 0 wastes $2M (no proven use cases)."

---

## 45-Minute Interview Time Management

**Structure**:

**0-5 min: Clarify requirements**
- Ask about scale, latency, cost, freshness
- Don't skip this (drives all decisions)

**5-15 min: High-level architecture**
- Draw end-to-end system diagram
- Identify offline/online paths
- Label critical boundaries

**15-35 min: Component deep-dive**
- Drill into 2-3 components (based on interviewer interest)
- Quantify latency, cost, QPS
- Discuss tradeoffs

**35-40 min: Failure handling & operations**
- Monitoring, SLOs, deployment
- Graceful degradation
- Debugging approach

**40-45 min: Q&A and wrap-up**
- Answer interviewer questions
- Clarify any points
- Summarize key decisions

**Time management tips**:
- If interviewer wants to deep-dive on one component → adjust time allocation
- If running long on architecture → move faster, less detail
- Save 5 min for operational concerns (monitoring, deployment)
- Don't get stuck on one detail (flag and move on)

---

## Interview Red Flags to Avoid

❌ **No clarifying questions** (jumping straight to solution)
❌ **Vague tradeoffs** ("it depends", no quantification)
❌ **Only happy path** (not discussing failures)
❌ **Missing systems boundaries** (components in isolation)
❌ **No numbers** (latency, cost, QPS all missing)
❌ **Over-engineering** (building for 100x current scale)
❌ **Under-engineering** (ignoring scale constraints)
❌ **No monitoring/operations** (just building, not operating)

---

## Practice Recommendations

**Week 1-2**: Study fundamentals
- Mental models
- Data layer
- Features
- Read all READMEs, understand key concepts

**Week 3-4**: Deep-dive high-frequency topics
- Point-in-time correctness
- Training-serving skew
- Distributed training
- Latency optimization

**Week 5-6**: Practice system design questions
- Use 45-min timer
- Record yourself (audio/video)
- Critique: Did I clarify requirements? Quantify tradeoffs? Discuss failures?

**Week 7-8**: Mock interviews
- With peers (give and receive feedback)
- Focus on time management
- Identify gaps and iterate

**Continuous**: Build vocabulary
- Use terms correctly: SLI/SLO, p99, training-serving skew, point-in-time correctness
- Speak in systems language: components, boundaries, failure modes, tradeoffs

---

## Key Takeaways

1. **Structure matters**: Clarify → Architecture → Deep-dive → Operations → Wrap-up
2. **Quantify everything**: Latency, cost, QPS (no vague answers)
3. **Think in systems**: Components + boundaries + failure modes
4. **Tradeoffs are mandatory**: Always discuss alternatives and why you chose X over Y
5. **Operations separate Staff from Senior**: Monitoring, deployment, debugging
6. **Business awareness**: Connect technical decisions to UX, cost, velocity

**Staff-level principle**: Staff interviews require demonstrating systems thinking (complete architecture with boundaries), quantified tradeoffs (specific numbers, not vague), and operational maturity (monitoring, failure handling, deployment). Success = interviewer says "This person has built production ML systems at scale." Most common failure mode: treating components in isolation without discussing system boundaries, failure modes, or operational concerns.

**Principal-level principle**: Principal interviews test organizational thinking beyond system design. You must discuss: (1) When NOT to build (buy vs build with 5-year TCO, simpler alternatives), (2) Platform vs one-off decisions (when to centralize infrastructure, cost implications at scale), (3) Multi-year evolution (how systems scale from 5 → 50 teams, when to invest), (4) Organizational impact (how technical decisions affect team velocity, hiring, $M/year costs). Most candidates fail Principal interviews by giving Staff-level answers—they design excellent systems but don't discuss whether the system should be built at all, organizational implications, or evolution strategy. Success = interviewer says "This person thinks like a technical leader who makes multi-million dollar infrastructure decisions."

---

## How Interview Prep Connects to All Domains

### Interview Prep → [[../01-mental-models/README|Mental Models]]
**Connection**: Mental models (end-to-end system, offline/online paths, control/data plane) structure your interview answers

**Example**: Starting every system design with offline/online paths diagram shows systems thinking immediately. Using control/data plane to explain feature store architecture signals Staff-level understanding.

### Interview Prep → [[../02-data-layer/README|Data Layer]]
**Connection**: Data layer questions test understanding of batch vs streaming tradeoffs, warehouse choices

**Example**: "Design data infrastructure for ML" → Discuss Snowflake ($2M/year, managed) vs S3+Spark ($2.1M/year, 8 eng team). Most companies should buy.

### Interview Prep → [[../03-features/README|Features]]
**Connection**: Feature engineering questions are highest frequency for Staff ML roles

**Example**: "Prevent training-serving skew" → Point-in-time correctness, shared feature computation code, shadow evaluation. This topic appears in 60%+ of Staff ML interviews.

### Interview Prep → [[../04-training/README|Training]]
**Connection**: Distributed training questions test understanding of scale, parallelism strategies, cost

**Example**: "Train 100B parameter model" → 3D parallelism, ZeRO, activation checkpointing. Quantify: $800K for full training run, 60% MFU, 2 weeks wall-clock time.

### Interview Prep → [[../05-evaluation/README|Evaluation]]
**Connection**: Evaluation questions test understanding of offline-online gap, regression detection

**Example**: "How do you validate a new model?" → Offline metrics (filter 80% of bad models) → A/B test (validate online impact). Discuss offline-online correlation explicitly.

### Interview Prep → [[../06-serving/README|Serving]]
**Connection**: Serving questions are mandatory for Staff ML roles; test latency optimization, cost-performance

**Example**: "Serve model at 10k QPS, <100ms p99" → Break down latency budget, choose GPU vs CPU, discuss batching, caching, failure handling.

### Interview Prep → [[../07-retrieval-ranking/README|Retrieval & Ranking]]
**Connection**: Multi-stage funnel architecture is core to recommendation/search system design

**Example**: "Design recommendation system" → Retrieval (ANN, 1000 candidates, 20ms) → Ranking (transformer, top 100, 50ms) → Re-ranking (business logic, final 10, 5ms).

### Interview Prep → [[../08-experimentation/README|Experimentation]]
**Connection**: A/B testing questions test understanding of assignment consistency, guardrails, statistical rigor

**Example**: "How do you safely deploy new models?" → Shadow mode (0% traffic) → Canary (5%, auto-rollback if metrics drop >5%) → Full deployment.

### Interview Prep → [[../09-benchmarking/README|Benchmarking]]
**Connection**: Performance questions test understanding of offline vs online, GPU metrics, cost-performance

**Example**: "Why is production latency 50ms when your benchmark showed 5ms?" → Offline benchmark missing feature fetch (30ms), serialization (10ms), queueing (5ms).

### Interview Prep → [[../10-reliability/README|Reliability]]
**Connection**: Operational questions test ML-specific monitoring, debugging, incident response

**Example**: "Debug 10% CTR drop overnight" → Systematic debugging: system health → data quality → model performance. Root cause: upstream data feed failure (price nulls).

### Interview Prep → [[../11-system-evolution/README|System Evolution]]
**Connection**: Evolution questions test Principal-level thinking (multi-year roadmap, when to invest)

**Example**: "How do ML systems evolve from startup to scale?" → Year 0-1 (manual), Year 1-2 (shared library), Year 2-5 (platform). Quantify when to invest.

---

**Next Steps**:
1. Review all section READMEs (solidify understanding)
2. Practice 5-10 system design questions (timed)
3. Record yourself, critique, iterate
4. Do mock interviews with peers
5. Build confidence through repetition

← [[../00-index|Index]]
