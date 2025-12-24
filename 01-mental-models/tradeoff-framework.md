# ML Systems Tradeoff Framework
#mental-models #decision-making #staff-level

← [[README|Mental Models]] | [[00-index|Index]]

---

## Why This Framework Matters

**Core insight**: Every ML infrastructure decision involves tradeoffs. The difference between Senior and Staff engineers is:

- **Senior**: Recognizes tradeoffs exist, says "it depends"
- **Staff**: Quantifies tradeoffs with concrete numbers, proposes clear decision criteria

**Interview signal**: When you articulate tradeoffs explicitly and quantitatively, interviewers see Staff-level systems thinking.

**Purpose of this framework**: Provide a structured approach to:
1. Identify all dimensions being traded off
2. Quantify impact on each dimension
3. Make explicit decisions based on constraints
4. Communicate decisions clearly to stakeholders

---

## The Six Core Tradeoff Dimensions

### 1. Latency vs Accuracy

**What**: Lower latency often requires sacrificing model quality

**Why it exists**:
- More complex models → better accuracy but slower inference
- Larger candidate sets → better recall but more ranking time
- Fresh features → better accuracy but slower feature fetch

**Quantification template**:
- Current: [X ms latency, Y% accuracy]
- Alternative A: [X-50 ms latency, Y-3% accuracy]
- Alternative B: [X+20 ms latency, Y+5% accuracy]

#### Example: Recommendation System Ranking

**Context**: Recommendation system with p99 latency budget of 150ms

**Option 1: Single-stage ranking**
- Candidate retrieval: 10,000 items (100ms ANN search)
- Ranking: Deep neural network on all 10,000 items (300ms)
- **Result**: 400ms latency, 0.75 AUC (too slow)

**Option 2: Two-stage ranking** ✅
- Candidate retrieval: 10,000 items (100ms ANN search)
- First-stage ranking: Lightweight model on 10,000 → 500 items (20ms)
- Second-stage ranking: Deep neural network on 500 items (30ms)
- **Result**: 150ms latency, 0.72 AUC (acceptable)

**Tradeoff made**: Sacrificed 3% AUC to meet latency SLA
**Decision criteria**: User experience degrades >200ms, so latency is priority

**How to quantify**: A/B test different latency/accuracy points
- 150ms, 0.72 AUC → CTR = 2.5%
- 400ms, 0.75 AUC → CTR = 2.1% (latency hurt UX more than accuracy helped)

---

### 2. Cost vs Freshness

**What**: Fresher data/models require more expensive infrastructure

**Why it exists**:
- More frequent training → more GPU hours
- Streaming features → always-on Flink cluster
- Real-time serving → expensive GPU inference

**Quantification template**:
- Current: $X/month for Y hours of staleness
- Alternative A: $X+50%/month for Y/10 hours of staleness
- Alternative B: $X-30%/month for Y*2 hours of staleness

#### Example: Model Retraining Frequency

**Context**: E-commerce recommendation model, user behavior shifts weekly

**Option 1: Daily retraining**
- Training cost: $5,000/day (GPU hours) = $150k/month
- Data pipeline: $2,000/day (Spark jobs) = $60k/month
- **Total**: $210k/month
- **Freshness**: Model reflects data up to 1 day ago

**Option 2: Weekly retraining** ✅
- Training cost: $5,000/week = $20k/month
- Data pipeline: $2,000/week = $8k/month
- **Total**: $28k/month
- **Freshness**: Model reflects data up to 7 days ago

**Option 3: Real-time online learning**
- Streaming infrastructure: $50k/month (Flink, Kafka)
- Online training: $100k/month (continuous GPU)
- **Total**: $150k/month
- **Freshness**: Model reflects data up to 1 hour ago

**Tradeoff made**: Weekly retraining (7x cheaper than daily)
**Decision criteria**: A/B test showed daily vs weekly retraining had <1% CTR difference, not worth $182k/month
**Assumption**: User behavior doesn't shift significantly day-to-day (validated)

**How to quantify**: A/B test retraining frequencies
- Daily retrain: CTR = 2.52%
- Weekly retrain: CTR = 2.50% (-0.8% relative, not statistically significant)
- Cost difference: $182k/month
- **Decision**: Weekly retraining (not worth cost for 0.02% CTR)

---

### 3. Consistency vs Availability

**What**: Strong consistency requires coordination, which hurts availability

**Why it exists** (CAP theorem):
- Consistent reads → must wait for writes to propagate → slower, less available
- Available reads → might return stale data → inconsistent

**Quantification template**:
- Consistency: How stale can data be? (seconds, minutes, hours)
- Availability: What's acceptable uptime? (99%, 99.9%, 99.99%)

#### Example: Feature Store Replication

**Context**: Feature store serving 100k QPS, features updated hourly

**Option 1: Strong consistency (single master)**
- All reads/writes go to single database
- **Consistency**: Always fresh (< 1s staleness)
- **Availability**: 99.5% (single point of failure)
- **Latency**: p99 = 100ms (cross-region read)

**Option 2: Eventual consistency (replicated)** ✅
- Writes to master, async replicate to read replicas
- Reads from nearest replica
- **Consistency**: Eventually fresh (< 5 min staleness)
- **Availability**: 99.95% (replicas provide redundancy)
- **Latency**: p99 = 20ms (local read)

**Tradeoff made**: Accepted 5min staleness for 5x better latency and higher availability
**Decision criteria**: Features updated hourly, so 5min staleness is acceptable
**Failure mode**: If master fails, replicas continue serving (stale but available)

**How to quantify**: Measure impact of stale features
- 5min staleness → features differ from fresh in <1% of requests
- CTR impact: <0.1% (negligible)
- **Decision**: Eventual consistency is sufficient

---

### 4. Velocity vs Safety

**What**: Moving fast increases risk of bugs/outages

**Why it exists**:
- More frequent deployments → less testing per deployment
- Automated systems → less human review
- Rapid iteration → accumulate technical debt

**Quantification template**:
- Velocity: Deployments per week, experiment launch time
- Safety: Incident rate, rollback frequency, validation coverage

#### Example: Model Deployment Process

**Context**: ML platform supporting 50 models across 10 teams

**Option 1: Manual review + staged rollout** (slow, safe)
- Process: Code review → offline eval → shadow eval → 5% canary (1 week) → 50% (1 week) → 100%
- **Velocity**: 4 weeks from code to full production
- **Safety**: 1 incident per 100 deployments (1% incident rate)

**Option 2: Automated deployment** (fast, risky)
- Process: Offline eval → auto-deploy to 100% if eval passes
- **Velocity**: 1 day from code to full production
- **Safety**: 10 incidents per 100 deployments (10% incident rate)

**Option 3: Automated with guardrails** ✅ (fast, safe)
- Process: Offline eval → shadow eval (auto) → 5% canary with automated guardrails → auto-promote if metrics pass → 50% → 100%
- Guardrails: Auto-rollback if CTR drops >2%, latency exceeds SLA, error rate >0.1%
- **Velocity**: 3-5 days from code to full production
- **Safety**: 2 incidents per 100 deployments (2% incident rate)

**Tradeoff made**: Invested in automation + guardrails to get both velocity and safety
**Decision criteria**: 4-week deployment cycle was bottleneck (teams wanted to iterate faster)
**Investment**: 2 engineer-months to build automated guardrails

**How to quantify**: Track metrics over time
- Before (manual): 4 weeks deploy time, 1% incident rate
- After (automated + guardrails): 4 days deploy time, 2% incident rate
- **Result**: 7x faster deployment, 2x incident rate (acceptable tradeoff)

---

### 5. Generality vs Performance

**What**: General-purpose systems are slower than specialized ones

**Why it exists**:
- Generic solutions handle many use cases → more overhead
- Specialized solutions optimize for specific case → less flexibility

**Quantification template**:
- Generality: How many use cases supported? How easy to onboard new use case?
- Performance: Latency, throughput, cost for specific use case

#### Example: Model Serving Infrastructure

**Context**: Company has 100+ models (small, medium, large)

**Option 1: Specialized serving per model**
- Each team builds custom serving (TensorFlow Serving, TorchServe, custom Flask)
- **Generality**: Low (each team rebuilds wheels)
- **Performance**: Optimal (each model gets custom optimization)
- **Cost**: High (100+ separate infrastructure instances)

**Option 2: Generic multi-model serving platform** ✅
- Shared platform handles all models (abstracts GPU batching, caching, monitoring)
- **Generality**: High (onboard new model in 1 day)
- **Performance**: Good (90% of custom optimized performance)
- **Cost**: Low (shared infrastructure)

**Option 3: Hybrid (platform + escape hatch)**
- Platform for 90% of models (generic)
- Escape hatch for critical 10% (custom optimization)
- **Generality**: High (platform for most)
- **Performance**: Optimal for critical models, good for others
- **Cost**: Medium

**Tradeoff made**: Built generic platform (option 2) for velocity, accepted 10% performance loss
**Decision criteria**: 10% performance loss for 10x faster onboarding (worth it for most models)
**Evolution**: Eventually added escape hatch for critical models (option 3)

**How to quantify**: Measure onboarding time and performance
- Custom serving: 2-4 weeks to deploy new model, p99 latency = 50ms
- Platform: 1 day to deploy new model, p99 latency = 55ms (+10%)
- **Decision**: Platform wins (velocity matters more than 10% latency for most models)

---

### 6. Simplicity vs Flexibility

**What**: Simple systems are easy to understand but rigid; flexible systems are powerful but complex

**Why it exists**:
- Adding configuration options → more use cases, but harder to reason about
- Hardcoded assumptions → easy to understand, but breaks when assumptions change

**Quantification template**:
- Simplicity: Lines of code, concepts to understand, time to onboard
- Flexibility: Number of use cases supported, customizability

#### Example: Feature Store Architecture

**Context**: Features for 50+ ML models

**Option 1: Simple (hardcoded batch + Redis)**
- Batch job computes features daily → writes to Redis
- Models read from Redis at serving
- **Simplicity**: 500 lines of code, 1 week to onboard engineer
- **Flexibility**: Only supports daily batch, no streaming, no point-in-time correctness

**Option 2: Flexible (full-featured platform)**
- Feature registry, versioning, lineage tracking
- Supports batch, streaming, online computation
- Point-in-time correctness, automated monitoring
- **Simplicity**: 50,000 lines of code, 4 weeks to onboard engineer
- **Flexibility**: Supports all use cases (batch, streaming, realtime)

**Option 3: Simple with clear upgrade path** ✅
- Start with option 1 (batch + Redis)
- Design interfaces to allow migration to option 2 later
- Migrate incrementally as needs arise
- **Simplicity**: 500 lines initially, grows to 10k over 2 years
- **Flexibility**: Starts limited, grows as needed

**Tradeoff made**: Start simple (option 1), migrate incrementally to option 3
**Decision criteria**: Only 10% of features need streaming initially (don't over-engineer)
**Validation**: Revisit every 6 months (when do we need streaming?)

**How to quantify**: Measure complexity vs coverage
- Option 1: 500 LOC, supports 50% of use cases
- Option 2: 50k LOC, supports 100% of use cases
- Option 3: 500 LOC initially → 10k LOC after 2 years, supports 80% of use cases
- **Decision**: Option 3 (incremental complexity as needs grow)

---

## How to Apply This Framework in Interviews

### Step 1: Identify Tradeoff Dimensions

When given a system design question, immediately ask:

"Let me clarify the key constraints so I understand what we're optimizing for:
1. **Latency**: What's the p99 latency SLA? (e.g., <100ms, <500ms)
2. **Cost**: What's the budget? (e.g., $100k/month, minimize cost)
3. **Scale**: Expected QPS? Dataset size? (e.g., 10k QPS, 100B examples)
4. **Availability**: What's acceptable downtime? (e.g., 99.9%, 99.99%)
5. **Freshness**: How fresh do features/models need to be? (e.g., real-time, daily, weekly)
6. **Velocity**: How often do we deploy? (e.g., daily, weekly, monthly)"

**Why this is Staff-level**: Shows you're identifying tradeoffs before proposing solutions.

### Step 2: Quantify Alternatives

For each major decision, quantify alternatives:

"For the model serving architecture, I see three options:

**Option 1: CPU serving**
- Cost: $20k/month (cheaper)
- Latency: 200ms p99 (slower)
- Throughput: 5k QPS per instance

**Option 2: GPU serving**
- Cost: $80k/month (expensive)
- Latency: 50ms p99 (faster)
- Throughput: 20k QPS per instance

**Option 3: Hybrid (CPU for small models, GPU for large)**
- Cost: $50k/month (medium)
- Latency: 50ms for large models, 200ms for small models
- Complexity: Medium (need routing logic)

Given your latency SLA of <100ms and 15k QPS, I'd recommend option 3 (hybrid)..."

**Why this is Staff-level**: Concrete numbers, clear tradeoffs, justified decision.

### Step 3: State Assumptions and Revisit Conditions

"This design assumes:
1. User behavior doesn't shift significantly day-to-day (so weekly retraining is sufficient)
2. Features can tolerate 5min staleness (so eventual consistency is acceptable)
3. 90% of models are small (<1GB) and don't need GPU serving

We should revisit this design if:
- Weekly retraining shows >1% CTR degradation vs daily (trigger: monitor weekly)
- Feature staleness causes accuracy issues (trigger: shadow eval)
- More than 20% of models are large (trigger: model size metrics)"

**Why this is Staff-level**: Shows strategic thinking, identifies when to redesign.

---

## Common Interview Mistakes

### ❌ Mistake 1: Vague "It Depends"

**Weak answer**:
"Should we use CPU or GPU for serving? Well, it depends on the use case and requirements."

**Strong answer**:
"CPU vs GPU for serving depends on:
1. **Latency requirement**: GPU is 4-5x faster (50ms vs 200ms p99)
2. **Cost budget**: GPU is 4x more expensive ($80k vs $20k/month for 10k QPS)
3. **Model size**: Small models (<100MB) don't benefit much from GPU
4. **Throughput**: GPU amortizes cost at high QPS (>10k QPS)

Given your [latency SLA] and [QPS], I'd recommend [CPU/GPU] because..."

### ❌ Mistake 2: Not Quantifying

**Weak answer**:
"We'll retrain frequently to keep the model fresh."

**Strong answer**:
"We'll retrain weekly because:
- Daily retraining costs $150k/month (5x more than weekly)
- A/B test showed daily vs weekly has <1% CTR difference
- User behavior shifts are weekly (not daily) based on historical data
- If we see >1% degradation, we'll increase frequency"

### ❌ Mistake 3: Proposing One Solution Without Alternatives

**Weak answer**:
"We'll use a feature store to solve training-serving skew."

**Strong answer**:
"To solve training-serving skew, I see three options:

**Option 1: Shared library** (simple, no infrastructure)
- Pros: Easy to start, no new systems
- Cons: Still need to ensure offline/online call same code

**Option 2: Feature store** (best parity, needs infrastructure)
- Pros: Enforces parity by design, supports many teams
- Cons: Requires building/operating new system

**Option 3: Manual testing** (cheapest, fragile)
- Pros: No new code/systems
- Cons: Error-prone, doesn't scale

Given you have 10+ models and multiple teams, I'd recommend option 2 (feature store) because the infrastructure investment pays off at scale."

---

## Advanced: Multi-Dimensional Tradeoffs

Real decisions involve multiple dimensions simultaneously.

### Example: Feature Freshness Architecture

**Constraints**:
- Latency: <100ms p99
- Cost: <$100k/month
- Freshness: <1 hour
- Availability: 99.9%

**Dimensions traded off**:
1. Freshness vs Cost: Streaming is fresher but more expensive
2. Latency vs Availability: Single DB is fast but less available
3. Simplicity vs Flexibility: Hardcoded pipeline is simple but inflexible

**Comparison matrix**:

| Approach | Latency | Cost | Freshness | Availability | Complexity |
|----------|---------|------|-----------|--------------|------------|
| Daily batch + Redis | 20ms | $20k/mo | 24 hours | 99.5% | Low |
| Streaming + Redis | 20ms | $80k/mo | 5 min | 99.5% | High |
| Batch + Replicated DB | 50ms | $40k/mo | 24 hours | 99.9% | Medium |
| Streaming + Replicated | 50ms | $100k/mo | 5 min | 99.9% | High |

**Decision**:
Given <1 hour freshness requirement, batch (24 hours) doesn't work. Choose **streaming + replicated** (meets all constraints).

**Tradeoff**: Accepted high complexity for freshness + availability.

**Mitigation**: Invest in tooling to reduce operational burden (monitoring, auto-scaling).

---

## Practice Exercise: Apply Framework

**Scenario**: Design a recommendation system for an e-commerce platform

**Given constraints**:
- 50k QPS peak
- p99 latency <150ms
- 10M products, 100M users
- Budget: $200k/month
- User behavior shifts weekly

**Your task**:
1. Identify 5 major decisions (e.g., retrieval strategy, ranking model, feature freshness)
2. For each decision, list 2-3 alternatives
3. Quantify tradeoffs (latency, cost, accuracy, etc.)
4. Make a choice and justify based on constraints
5. State assumptions and revisit conditions

**Example answer** (partial):

**Decision 1: Candidate retrieval**
- Option A: ANN (HNSW) on full catalog (10M products)
  - Latency: 80ms, Recall: 0.90, Cost: $50k/mo (GPU for embeddings)
- Option B: Two-stage (coarse filter → ANN)
  - Latency: 40ms, Recall: 0.85, Cost: $30k/mo
- **Choice**: Option B (meets latency budget, acceptable recall)

**Decision 2: Model retraining frequency**
- Option A: Daily retraining
  - Freshness: 1 day, Cost: $150k/mo (GPU hours)
- Option B: Weekly retraining
  - Freshness: 7 days, Cost: $20k/mo
- **Choice**: Option B (user behavior shifts weekly per constraint)

... (continue for other decisions)

---

## Summary: How to Think About Tradeoffs

1. **Identify dimensions**: Latency, cost, freshness, availability, velocity, simplicity
2. **Quantify alternatives**: Concrete numbers for each option
3. **Make explicit decisions**: State choice and justification
4. **Document assumptions**: What must be true for this decision to hold?
5. **Define revisit conditions**: When would we redesign?

**Interview relevance**: Demonstrating structured tradeoff analysis is **the clearest Staff-level signal**.

**Common pattern**:
- Junior: Proposes one solution
- Senior: Recognizes tradeoffs, discusses alternatives
- **Staff**: Quantifies tradeoffs, makes explicit decision with clear criteria
- Principal: Connects tradeoffs to business/organizational impact

---

**Related Notes**:
- [[end-to-end-system|End-to-End System]] - System-wide tradeoffs
- [[../06-serving/cpu-vs-gpu-serving|CPU vs GPU Serving]] - Latency vs cost tradeoffs
- [[../04-training/training-frequency|Training Frequency]] - Freshness vs cost
- [[../10-reliability/slo-design|SLO Design]] - Availability vs cost tradeoffs
- [[../12-interview-prep/answer-framework|Interview Answer Framework]] - How to structure answers

← [[README|Mental Models]] | [[00-index|Index]]
