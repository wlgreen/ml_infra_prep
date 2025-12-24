# Feature Engineering & Feature Stores
#features #feature-store #training-serving-skew #point-in-time-correctness

← [[../00-index|Index]]

---

## Why Features Matter More Than Models

**Core insight**: In production ML, feature engineering determines 80% of model performance. Model architecture determines 20%.

**Reality**:
- Better features + simple model > worse features + complex model
- Most production ML bugs are **feature bugs**, not model bugs
- Training-serving skew (feature computation differences) is the #1 production ML failure mode

**Staff-level perspective**: Features are the **interface between data and models**. Getting this interface right is harder than training the model. Staff engineers design feature systems that prevent training-serving skew, enforce point-in-time correctness, and balance freshness vs cost.

**Principal-level perspective**: Feature platform decisions affect organizational velocity for years. A Staff engineer designs a great feature store. A Principal engineer decides if you need one—most companies with <5 ML teams don't (shared library works for 2 years). Premature feature platforms cost $2-5M in wasted engineering. But delaying when you have 15 teams duplicating work costs $2M/year in waste. The decision weighs organizational readiness (do teams have shared patterns?), team scaling trajectory (3 teams now, 15 in 2 years?), and competitive timeline (can we wait 2 years to standardize?). Principal engineers also decide: build in-house ($10M over 5 years) vs buy vendor like Tecton ($2.5M over 5 years) vs wait (shared library for $500K/year).

**What interviewers test**:
- Point-in-time correctness understanding
- Training-serving skew prevention
- Feature store architecture decisions
- Online vs offline feature computation tradeoffs
- Feature freshness SLAs and enforcement

**Interview anti-pattern**: Discussing feature engineering as "just create some features" without addressing correctness, parity, and operational concerns.

---

## Core Topics

### 1. [[point-in-time-correctness|Point-in-Time Correctness]] 🔥
**What it covers**: Ensuring features use historical values (as of prediction time), not current values

**Key concepts**:
- What: Features must reflect data available at prediction time, not future data
- Why: Using future data = label leakage → overestimated performance → production failure
- How: Event time-based feature computation, time-travel queries, versioned snapshots

**Real-world example**:
```
Training on 2024-01-15:
- WRONG: user_lifetime_clicks = 1000 (current value as of today)
- RIGHT: user_lifetime_clicks = 850 (value as of 2024-01-15)

If you use current value → model sees future clicks → overfits → fails in production
```

**Staff insight**: Most teams get this wrong initially. Implementing point-in-time correctness correctly is a **Staff-level skill**.

**Common bugs**:
- Joining on latest snapshot instead of historical snapshot
- Using current time instead of label time
- Not handling slowly-changing dimensions correctly

---

### 2. [[training-serving-skew|Training-Serving Skew: Prevention & Detection]] 🔥
**What it covers**: How feature computation diverges between training and serving, and how to prevent it

**Definition**: Training-serving skew = when features computed differently offline (training) vs online (serving).

**Why it happens**:
- Different code paths (Python for training, Java for serving)
- Different data sources (Hive for training, Redis for serving)
- Different compute paradigms (batch for training, real-time for serving)
- Different timing (point-in-time for training, current for serving)

**Impact**: Model performs well offline but fails online.

**Example**:
```
Offline (training):
  clicks_last_7d = COUNT(*) FROM clicks WHERE date >= CURRENT_DATE - 7

Online (serving):
  clicks_last_7d = redis.get("user:123:clicks_7d")
  # Updated by Flink pipeline

Problem: Offline includes partial days, online is exact 7-day rolling window
Result: Feature values differ by 10-15% → model underperforms
```

**Prevention strategies**:
1. **Shared code**: Same feature logic for offline and online
2. **Feature store**: Enforces parity by design
3. **Shadow evaluation**: Compare offline vs online feature values
4. **Automated testing**: CI/CD tests for feature parity

---

### 3. [[feature-store-architecture|Feature Store Architecture]] 🎯
**What it covers**: How feature stores work and when to build one

**What a feature store provides**:
- **Dual computation**: Batch (offline) and streaming/online (serving)
- **Parity guarantee**: Same features for training and serving
- **Point-in-time correctness**: Historical feature values for training
- **Feature registry**: Centralized definitions, versioning, lineage
- **Serving infrastructure**: Low-latency feature fetch (<50ms)
- **Monitoring**: Feature quality, freshness, drift detection

**Architecture**:
```
Feature Definitions (registry)
         ↓
    ┌────────────────────────┐
    │   Batch Computation    │ → Offline Features (Parquet/Delta)
    │   (Spark, daily)       │         ↓
    └────────────────────────┘   Training Pipeline
         ↓
    ┌────────────────────────┐
    │ Streaming Computation  │ → Online Features (Redis/DynamoDB)
    │ (Flink, real-time)     │         ↓
    └────────────────────────┘   Serving Pipeline
```

**When to build** (vs when not to):
- ✅ Build if: Multiple teams/models, need parity guarantees, >10 ML models in production
- ❌ Don't build if: Single team/model, can manage with simpler solutions

**Tradeoffs**:
- **Pro**: Enforces parity, reduces duplicate work, improves velocity
- **Con**: Operational complexity, requires dedicated team, can become bottleneck

**Staff insight**: Feature stores are **infrastructure**, not products. Don't build unless you have organizational need.

---

### 4. [[online-offline-feature-computation|Online vs Offline Feature Computation]] 📊
**What it covers**: Strategies for computing features in batch vs real-time

**Three computation patterns**:

**1. Offline-only (batch computed, cached for serving)**
- Example: `user_lifetime_clicks` (changes slowly)
- Computed: Spark job daily
- Served: From Redis (populated by batch job)
- Freshness: Up to 24 hours stale
- Tradeoff: Simple, cheap, but stale

**2. Online-only (computed at request time)**
- Example: `time_since_last_click` (depends on current time)
- Computed: At serving time (current_time - last_click_time)
- Served: Live computation
- Freshness: Real-time
- Tradeoff: Fresh, but must be fast (<5ms)

**3. Streaming (nearline, continuously updated)**
- Example: `clicks_last_7d` (rolling window)
- Computed: Flink updates counter on each click
- Served: From Redis (updated by Flink)
- Freshness: Seconds
- Tradeoff: Complex infrastructure, but fresh and fast

**Decision matrix**:

| Feature Type | Freshness Need | Computation Cost | Pattern | Infrastructure |
|--------------|----------------|------------------|---------|----------------|
| Historical aggregates | Low (daily OK) | High | Offline-only | Spark → Redis |
| Real-time context | Critical (seconds) | Low | Online-only | Request-time compute |
| Rolling windows | Medium (minutes) | Medium | Streaming | Flink → Redis |
| User profile | Low (daily OK) | Low | Offline-only | Batch → cache |
| Current time features | Critical | Very low | Online-only | Built-in |

**Staff insight**: Most features are offline-only (80%). Only use streaming for features that truly need freshness.

---

### 5. [[feature-freshness-sla|Feature Freshness & SLAs]] ⚡
**What it covers**: How to define and enforce feature freshness requirements

**Freshness SLA definition**:
- **Offline features**: How stale can they be? (e.g., < 24 hours)
- **Streaming features**: Max lag from event to feature update (e.g., < 5 min)
- **Online features**: Computation latency (e.g., < 50ms p99)

**Why freshness matters**:
- User just clicked item A → recommendations should reflect this (need fresh features)
- Market conditions changed → pricing model needs fresh market data
- Too stale → model uses outdated context → poor UX

**How to enforce**:
```python
# Monitoring freshness
def check_feature_freshness(feature_name):
    last_update = redis.get(f"{feature_name}:last_update_time")
    staleness = now() - last_update

    sla = feature_registry.get_sla(feature_name)  # e.g., 1 hour

    if staleness > sla:
        alert(f"Feature {feature_name} is stale: {staleness} > {sla}")
        metrics.increment(f"feature.{feature_name}.sla_violation")

    return staleness <= sla
```

**Tradeoff**: Freshness vs cost
- Fresher features → more expensive infrastructure (streaming, always-on)
- Staleness tolerable → cheaper (batch, scheduled)

**Staff question to ask**: "How fresh do features really need to be?" (Many teams over-invest in freshness)

---

### 6. [[feature-versioning|Feature Versioning & Lineage]] 🎯
**What it covers**: How to version features and track lineage

**Why versioning matters**:
- Feature logic changes → must version (v1, v2, v3)
- Model trained on feature v1 → must serve with feature v1 (not v2)
- Reproducibility → must know which feature version was used

**Versioning strategies**:

**1. Semantic versioning (major.minor.patch)**:
```python
feature_definition = {
    "name": "user_click_count_7d",
    "version": "2.1.0",  # Major.minor.patch
    "logic": "...",
    "breaking_change": False  # v2.0.0 was breaking, v2.1.0 is backward compatible
}
```

**2. Timestamp-based versioning**:
```python
feature_snapshot = {
    "name": "user_click_count_7d",
    "computed_at": "2024-01-15T00:00:00Z",
    "data_version": "2024-01-14",  # Data cutoff
}
```

**Lineage tracking**:
```python
model_metadata = {
    "model_id": "model_v123",
    "features": {
        "user_click_count_7d": "v2.1.0",
        "user_lifetime_spend": "v1.5.2",
        "item_category_affinity": "v3.0.0",
    },
    "training_data_date_range": ["2024-01-01", "2024-01-30"],
}

# When serving model_v123, must use exact feature versions
```

**Staff insight**: Feature versioning is often overlooked until teams have version compatibility issues. Build versioning from day 1.

---

### 7. [[feature-reuse-vs-duplication|Feature Reuse vs Duplication]] 📊
**What it covers**: When to reuse features vs duplicate computation

**Centralized (reuse)**:
- Pros: Single source of truth, consistent definitions, less duplicate work
- Cons: Coupling (changes affect many models), governance overhead, can slow teams down

**Decentralized (duplication)**:
- Pros: Team autonomy, faster iteration, no coupling
- Cons: Duplicate work, inconsistent definitions, harder to maintain

**Staff-level approach**: Hybrid
- **Reuse** for stable, widely-used features (user demographics, item metadata)
- **Duplicate** for experimental or model-specific features (fast iteration)
- **Promote** from duplicate → shared when feature proves valuable

**Governance**:
```python
# Feature registry tracks owners and consumers
feature = {
    "name": "user_click_count_7d",
    "owner": "recommendations_team",
    "consumers": ["model_A", "model_B", "model_C"],  # 3 models depend on this
    "stability": "stable",  # vs "experimental"
}

# Breaking change requires approval from all consumers
```

---

## How Features Connects to Other Components

### Features → [[../04-training/README|Training]]
**Connection**: Point-in-time correctness prevents label leakage; feature quality determines model quality

**Key dependency**: Offline feature computation generates training data; feature versioning ensures reproducibility

**Example**: Training data generation requires historical feature snapshots with point-in-time correctness. At Company X, fixing point-in-time bugs required retraining 20 models over 2 months ($400K in compute + engineering time).

### Features ↔ [[../06-serving/README|Serving]]
**Connection**: Training-serving skew prevention is critical for production model performance

**Key dependency**: Online feature computation serves real-time predictions; feature freshness SLAs determine serving latency

**Example**: Company Y's training-serving skew (Python vs Java feature logic) caused 15% model performance degradation in production. Took 3 months to diagnose, 6 months to fix with unified feature store.

### Features → [[../02-data-layer/README|Data Layer]]
**Connection**: Event time semantics are foundational for feature correctness

**Key dependency**: Data quality issues propagate directly to feature quality; backfills require recomputing all features

**Example**: Data pipeline delay caused features to be 6 hours stale, degrading recommendation quality by 8%. Fixed by adding data freshness SLAs and alerting.

### Features → [[../11-system-evolution/README|System Evolution]]
**Connection**: Feature store migrations are high-risk, multi-team coordination challenges

**Example**: Migrating from feature store v1 to v2 at Company X took 9 months, 15 teams, $2M in engineering time. Principal-level decision: phased migration with dual-write for 6 months to enable rollback.

---

## Interview Preparation

### High-Frequency Questions

1. **"How do you prevent training-serving skew?"**
   - See: [[training-serving-skew|Training-Serving Skew]]
   - Key: Shared code, feature store, shadow evaluation

2. **"What is point-in-time correctness and why does it matter?"**
   - See: [[point-in-time-correctness|Point-in-Time Correctness]]
   - Key: Historical values, not current; prevents label leakage

3. **"When would you build a feature store vs not build one?"**
   - See: [[feature-store-architecture|Feature Store Architecture]]
   - Key: Org scale, parity needs, operational complexity

4. **"How do you decide whether to compute features offline vs online?"**
   - See: [[online-offline-feature-computation|Online vs Offline Computation]]
   - Key: Freshness requirements, computation cost, infrastructure

5. **"How do you handle feature versioning?"**
   - See: [[feature-versioning|Feature Versioning]]
   - Key: Versioning strategy, lineage tracking, reproducibility

### What Makes a Staff-Level Answer

**Senior (L5)** - Component thinking:
- "We compute features in Spark and serve them from Redis"
- "We use a feature store to share features"
- Focuses on: individual component design, tool selection

**Staff (L6)** - Systems thinking:
- Discusses **point-in-time correctness** explicitly: "Historical features must use event time, not processing time, to prevent label leakage"
- Explains **training-serving skew** prevention: "Shared feature library writes to both offline (S3) and online (DynamoDB) stores from same Spark job"
- Quantifies **freshness tradeoffs**: "Daily batch costs $10K/month with 24h staleness. Streaming costs $80K/month for 1min freshness. For most features, daily sufficient."
- Shows **operational awareness**: "Monitor feature staleness with p99 timestamps. Alert if >6h old. Shadow mode validates offline-online parity before rollout."
- Connects to **downstream impact**: "Feature bugs cause model failures. At Company X, training-serving skew degraded CTR by 15%, costing $2M/month in lost revenue."

**Principal (L7)** - Organizational thinking:
- **Build vs buy decision**: "We have 3 ML teams. Building feature store costs $2M year 1 (8 engineers) + $2M/year maintenance = $10M over 5 years. Buying Tecton costs $500K/year = $2.5M over 5 years. Since ML isn't our core competency, buy Tecton and focus engineers on business logic, not infrastructure."
- **Platform timing**: "Don't build feature platform until 5+ teams with clear shared patterns. We have 3 teams with different use cases. Better: shared Python library for 2 years ($500K/year, 2 engineers). Extract platform when we hit 8+ teams and patterns emerge."
- **Organizational structure**: "Centralized feature platform requires 10-person team ($2.5M/year) + embedded ML infra (1 per product team) to balance standardization with iteration speed. This affects hiring: need infrastructure engineers, not just ML engineers."
- **When NOT to build**: "Vendor solutions (Tecton, Feast) cost $300K-$500K/year. Only build in-house if: (1) Feature store is competitive advantage (true for Google/Meta, false for most companies), (2) Can hire 10 infra engineers (hard outside SF), (3) Willing to invest $10M over 5 years."
- **Multi-year evolution**: "Year 0-1: Shared library, 3 teams. Year 1-2: Extract common platform at 8 teams. Year 2-5: Self-service deployment, multi-tenancy. Premature platform at Year 0 wastes $2M."

---

## Common Anti-Patterns

### Interview Anti-Pattern Examples

❌ **Signals Junior/Mid-level thinking**:
- "We'll use a feature store" (without discussing when/why/build-vs-buy)
- "Compute features in Spark" (without discussing point-in-time correctness or training-serving skew)
- "Features need to be fresh" (without quantifying freshness requirements or cost)

✅ **Signals Staff-level thinking (L6)**:
- "Point-in-time correctness: historical features use event time snapshots. Training on 2024-01-15 uses feature values as of 2024-01-15, not current values."
- "Training-serving skew prevention: shared Spark pipeline writes to both offline (S3 for training) and online (DynamoDB for serving) stores. Shadow evaluation validates parity."
- "Freshness tradeoffs: daily batch $10K/month with 24h lag vs streaming $80K/month with 1min lag. Most features (80%) don't need streaming—only user real-time signals do."

✅ **Signals Principal-level thinking (L7)**:
- "Before building feature store: evaluate organizational readiness. We have 3 ML teams—too early for platform (build at 5+ teams). Use shared library for 2 years ($500K/year vs $2M/year platform). Extract patterns when we scale to 8+ teams."
- "Build vs buy: Feature store isn't our competitive advantage. Tecton costs $500K/year. Building in-house costs $10M over 5 years. Buy unless ML is core product (like Google/Meta)."
- "Organizational structure: Feature platform affects hiring and team structure. Centralized team (10 eng) + embedded infra (1 per product team). This coordination overhead only worth it at 15+ teams. Below that, shared library with weekly syncs sufficient."
- "When NOT to build: Most companies don't need feature stores. Manual processes work for 2 years at <5 teams. Red flag is building infrastructure before use cases are clear—causes $2M in wasted engineering (premature platform anti-pattern)."

---

### ❌ No Point-in-Time Correctness

**Bad**: Using current feature values for historical training data
**Impact**: Label leakage → model overfits → fails in production

**Fix**: Time-travel queries, event time-based computation, versioned snapshots

### ❌ Different Code for Training vs Serving

**Bad**: Python for training features, Java for serving features
**Impact**: Logic diverges → training-serving skew → model underperforms

**Fix**: Shared feature library, or feature store with dual computation

### ❌ No Freshness Monitoring

**Bad**: Features computed daily but no monitoring of last update time
**Impact**: Stale features go undetected → model uses outdated data

**Fix**: Freshness SLAs, automated monitoring, alerting on staleness

### ❌ No Feature Versioning

**Bad**: Changing feature logic without versioning → breaks deployed models
**Impact**: Model trained on v1 but served with v2 → performance degradation

**Fix**: Semantic versioning, lineage tracking, version compatibility checks

---

## Key Takeaways

1. **Point-in-time correctness prevents label leakage**: Use historical values, not current
2. **Training-serving skew is the #1 production bug**: Prevent with shared code or feature store
3. **Feature stores enforce parity**: But only build if you have organizational scale
4. **Most features are offline-only**: Only use streaming for features that truly need freshness
5. **Freshness is a tradeoff**: Fresher costs more; ask "how fresh do we really need?"
6. **Feature versioning is critical**: Models depend on specific feature versions

**Staff-level principle**: Features are the interface between data and models. Getting this interface right—point-in-time correctness, training-serving skew prevention, freshness tradeoffs—is harder and more impactful than model architecture choices.

**Principal-level principle**: The best feature platform is the one you don't build for 2 years until patterns emerge. Most companies with <5 ML teams don't need feature stores—shared libraries work fine. Premature platforms waste $2-5M in engineering. When you do build, the decision isn't technical (staff engineers handle that)—it's organizational: Can you hire 10 infra engineers? Will platform enable or bottleneck teams? Is feature infrastructure your competitive advantage or commodity? For most companies: buy Tecton, focus ML talent on business problems, not infrastructure.

---

**Study Path**:
1. Start with [[point-in-time-correctness|Point-in-Time Correctness]] (foundation)
2. Study [[training-serving-skew|Training-Serving Skew]] (critical production concern)
3. Read [[feature-store-architecture|Feature Store Architecture]] (when to build)
4. Review [[online-offline-feature-computation|Computation Strategies]] (tradeoffs)
5. Understand [[feature-freshness-sla|Freshness SLAs]] (operational concern)

← [[../00-index|Index]]
