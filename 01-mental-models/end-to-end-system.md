# End-to-End ML System Architecture
#mental-models #architecture #systems-thinking

← [[README|Mental Models]] | [[00-index|Index]]

---

## What This Mental Model Provides

**Core insight**: ML systems are **systems of pipelines**, not monolithic applications. Understanding the complete data and control flow from raw data → features → training → evaluation → serving → feedback reveals:

- Where latency budgets are consumed
- How failures propagate across components
- Why seemingly local changes have global impact
- What monitoring and debugging must cover

**Staff-level marker**: Ability to sketch the entire system in 2-3 minutes and immediately identify critical paths, bottlenecks, and failure modes.

---

## The Complete System: Four Interconnected Subsystems

### 1. Offline Training Pipeline (Batch)

```
Raw Data Sources → Data Processing → Feature Generation → Training → Validation
      ↓                 ↓                  ↓               ↓          ↓
[Logs, Events,    [Spark/Flink    [Feature Store    [Distributed [Eval Suite
 DB Snapshots,     Dedup, Join,    Offline Comp.     GPU Training Offline Metrics
 3rd Party]        Transform]      Point-in-time]    Checkpoint]  Slice Analysis]
      ↓                 ↓                  ↓               ↓          ↓
   Storage          Data Lake        Feature Tables   Model Blobs  Validation DB
```

**Purpose**: Generate high-quality training data and models in batch mode
**Latency**: Hours to days (training can take 12-72 hours)
**Throughput**: Billions of examples processed
**Cost structure**: Burstable compute (Spot instances, preemptible VMs), cheap storage
**Failure mode**: Can retry, recompute, backfill without user impact

**Critical path concerns**:
- **Data staleness**: Training on week-old data → model doesn't reflect recent patterns
- **Feature computation time**: 80% of pipeline time often spent in feature generation
- **Training duration**: Large models = slower iteration = slower experimentation
- **Validation coverage**: Offline metrics must predict online performance

**Why this subsystem exists separately**: Training needs:
- Full historical data for patterns (can't train on single requests)
- Deterministic, reproducible datasets (bit-for-bit the same each run)
- Expensive GPU compute (can't keep GPUs running 24/7 for serving)
- Label data (which requires waiting for user feedback)

---

### 2. Online Serving Pipeline (Real-time)

```
User Request → Feature Fetch → Model Inference → Post-processing → Response
     ↓              ↓                ↓                 ↓              ↓
[API Call,    [Feature Store  [Model Server    [Business Rules, [JSON/Proto
 Event]        Online Comp.    GPU/CPU Batch    Filtering,       < p99 SLA]
               Cache Layer]    Async Exec.]     Ranking Fusion]
     ↓              ↓                ↓                 ↓              ↓
  Latency       20-50ms          30-80ms           5-10ms         <150ms total
  Budget                                                          (p99 target)
```

**Purpose**: Serve predictions in real-time with strict latency SLAs
**Latency**: 50-200ms p99 (depending on application)
**Throughput**: Thousands of QPS per model
**Cost structure**: Always-on resources, expensive (GPU for inference)
**Failure mode**: Impacts users immediately, requires graceful degradation

**Critical path concerns**:
- **P99 latency dominates UX**: Average latency is irrelevant; tail latency matters
- **Feature fetch often slowest**: Database/cache lookups dominate inference time
- **GPU utilization**: Serving spiky traffic on expensive GPUs requires batching
- **Cold start problem**: Model loading takes 30-60s, unacceptable for first request

**Why this subsystem exists separately**: Serving needs:
- Low latency (humans wait <200ms)
- High availability (99.9%+ uptime)
- Fresh features (user just clicked, need realtime context)
- Always-on infrastructure (can't wait for batch jobs)

**Training vs Serving dichotomy creates the central challenge**:
- Training uses features computed one way (batch, reproducible)
- Serving uses features computed another way (realtime, fresh)
- **Training-serving skew**: When these don't match, model performs poorly in production

---

### 3. Experimentation & Feedback Loop

```
Production Traffic → A/B Test Assignment → Variant Selection → Logging
         ↓                    ↓                    ↓              ↓
    [User ID Hash]    [Experiment Config    [Model A vs B]  [Events DB
                       Assignment Cache                      Labels, CTR
                       Consistency!]                         Feedback]
         ↓                    ↓                    ↓              ↓
    Assignment          Assignment Logs      Metrics DB      Training Data
    Consistency         (for analysis)       (A vs B)        (next iteration)
         └────────────────────┴──────────────────┴──────────────┘
                                    ↓
                          Statistical Analysis
                          [Causal Impact, Guardrails]
```

**Purpose**: Safely test new models, gather labeled data, measure online impact
**Latency**: Assignment <5ms, analysis in hours/days
**Complexity**: Statistical rigor + infrastructure integration
**Failure modes**:
- Biased assignments (hash collision, config bugs)
- Assignment drift (users see different variants)
- Delayed logging (events lost or out of order)

**Critical path concerns**:
- **Assignment consistency**: User must see same variant across sessions
- **Logging completeness**: Missing 1% of events → biased analysis
- **Guardrail enforcement**: Bad model could hurt revenue/trust
- **Statistical power**: Need enough traffic to detect meaningful differences

**Why this subsystem exists**: Can't deploy new models blindly; need:
- Statistical evidence of improvement (or lack of harm)
- Online metrics (offline metrics don't predict user behavior)
- Labeled data from production (for next training iteration)
- Safety mechanisms (rollback, guardrails)

---

### 4. Control Plane (Orchestration)

```
Model Registry ← Training Pipeline
      ↓
Model Version, Metadata, Lineage
      ↓
Deployment Service → Serving Infrastructure
      ↓                        ↓
[Canary, Shadow,          Model Loaded
 Blue/Green Deploy]       in Memory
      ↓                        ↓
Experiment Config →   A/B Assignment
      ↓                        ↓
Feature Definitions → Feature Computation
                     (Offline & Online)
```

**Purpose**: Manage configuration, deployments, versions without touching data plane
**Latency**: Config fetches cached (< 1ms), deployments take minutes
**Correctness**: Must version everything together (model + features + code)
**Failure mode**: Control plane down → serving continues with last config

**Critical responsibilities**:
- **Model versioning & lineage**: Which training run produced this model?
- **Feature schema versioning**: Which features does model expect?
- **Experiment configuration**: Who sees which model variant?
- **Deployment orchestration**: Canary → shadow → full rollout
- **Rollback capability**: Instant revert to previous version

**Control vs Data plane separation** (see [[control-vs-data-plane|detailed note]]):
- **Control plane**: Configuration, versioning, orchestration (can be slow)
- **Data plane**: Actual feature computation and inference (must be fast)
- **Interface**: Data plane caches control plane state, continues if control plane fails

---

## How the Four Subsystems Interact

### Offline → Online Flow

```
Offline Training:
  Raw Data → Features (batch) → Training → Model Blob → Model Registry
                                                              ↓
                                                    [version, metadata]
                                                              ↓
Online Serving:                                               ↓
  Request → Features (realtime) → Load Model from Registry → Inference
```

**Key challenge**: Features computed differently offline vs online
**Solution**: Feature store with offline/online parity guarantees

### Feedback Loop: Online → Offline

```
Online Serving:
  Request → Inference → Response → User Interaction → Logging
                                                          ↓
                                                    [events, labels]
                                                          ↓
Offline Training:                                         ↓
  Logs → Training Data Generation ← (user feedback) ─────┘
```

**Key challenge**: Label delay (users take time to click/buy)
**Solution**: Delay training examples by label delay + safety margin

### Control Plane Coordination

```
Training Completes → Model Registry (control) → Deployment Service
                                                        ↓
                                            [canary experiment created]
                                                        ↓
Serving Queries:                                        ↓
  Request → Assignment (from experiment config) → Model Version Selection
```

**Key challenge**: Deploying new model version safely
**Solution**: Shadow → canary → staged rollout with automated guardrails

---

## Critical System Boundaries (Where Things Break)

### Boundary 1: Offline/Online Feature Computation 🔥

**What crosses**: Feature definitions, feature values
**What differs**:
- Offline: Batch computed, point-in-time correct, uses historical data
- Online: Streaming/realtime, fresh, uses live data

**Failure mode**: Training-serving skew
- Training: `user_clicks_last_7_days` computed from batch job (exactly 7 days)
- Serving: `user_clicks_last_7_days` computed from cache (maybe 6.8 days old)
- Result: Model sees different feature distribution → poor performance

**How to prevent**:
- Shared feature computation code (same logic offline/online)
- Feature store with versioning and validation
- Shadow evaluation (compare offline and online feature values)
- [[../03-features/point-in-time-correctness|Point-in-time correctness]] enforcement

### Boundary 2: Training Data ↔ Model

**What crosses**: Training examples (features + labels)
**What differs**:
- Training assumes labels are correct, features don't leak future
- Reality: Labels can be noisy, delayed, biased; features can leak

**Failure mode**: Data leakage and label quality issues
- Leakage: Using features that won't be available at serving (e.g., future click data)
- Label bias: Only logging clicks on model-shown items (selection bias)
- Label delay: Conversion labels available 30 days late

**How to prevent**:
- Strict anti-leak validation ([[../04-training/anti-leak-strategies|see training section]])
- Label delay tracking and training data time cutoffs
- Propensity weighting for biased labels

### Boundary 3: Offline Evaluation ↔ Online Performance

**What crosses**: Model performance metrics
**What differs**:
- Offline: Held-out test set, static, reproducible
- Online: Live user traffic, dynamic, evolving

**Failure mode**: Offline AUC improves but online CTR drops 🔥
- Test set not representative of current traffic
- Offline metrics don't capture user experience (e.g., latency impact)
- Model overfits to test set distribution

**How to prevent**:
- Online A/B tests before full rollout ([[../08-experimentation/README|experimentation]])
- Shadow evaluation (run new model, log predictions, don't serve)
- Offline metric must correlate with online metric (validate historically)

### Boundary 4: Model Development ↔ Production

**What crosses**: Model binaries, code, configuration
**What differs**:
- Development: Jupyter notebooks, ad-hoc scripts, GPU colab
- Production: Versioned, reproducible, monitored, SLA'd

**Failure mode**: "Works on my machine" syndrome
- Trained model uses library version not available in production
- Model depends on data source that's different in prod
- Can't reproduce model (random seeds, data version not tracked)

**How to prevent**:
- Containerization (Docker) with pinned dependencies
- Model lineage tracking (data version, code commit, hyperparameters)
- Reproducibility tests (retrain from metadata, get same model)

---

## How to Use This Mental Model in Interviews

### Opening Clarification Questions (Grounded in System Model)

"Before I start designing, let me clarify a few things about the system boundaries:

1. **Offline/Online**: What's the latency requirement for serving? What's acceptable for training iteration?
2. **Feedback loop**: How quickly do we get labels? (impacts online learning feasibility)
3. **Scale**: Expected QPS for serving? Dataset size for training?
4. **Failure tolerance**: What's the availability requirement? Can we degrade gracefully?

This helps me understand which parts of the system are latency-critical vs batch-optimized, and where to focus the design."

**Why this is Staff-level**: Shows you're thinking about the complete system before diving into components.

### Structuring Your Design Answer

1. **Start with the end-to-end flow** (2-3 min):
   - Sketch offline and online paths
   - Label critical boundaries
   - Identify control plane vs data plane

2. **Identify key tradeoffs** (1-2 min):
   - Latency vs accuracy (e.g., retrieval/ranking stages)
   - Cost vs freshness (e.g., training frequency)
   - Consistency vs availability (e.g., feature store replication)

3. **Drill into components** based on interviewer interest (remaining time):
   - But always maintain awareness of system context
   - "This cache design impacts our offline/online consistency..."
   - "This training approach affects deployment frequency..."

4. **Proactively discuss failure modes** (throughout):
   - At each boundary, what could go wrong?
   - How would we detect and mitigate?

### Red Flags to Avoid

❌ **Designing components in isolation**
- "Here's the training system. [separate] Here's the serving system."
- Missing: How do they integrate? What about versioning? Deployment?

❌ **Ignoring system boundaries**
- Proposing "use the same features for training and serving" without addressing how
- Not considering offline/online computation differences

❌ **No failure mode discussion**
- Only discussing happy path
- Not considering what happens when components fail or are slow

---

## Operational Implications

### Monitoring Must Cover the Full System

Not just components, but boundaries:

| Component | Metrics | Boundary Metrics |
|-----------|---------|------------------|
| Training | Training loss, eval AUC | Data freshness, feature schema drift |
| Feature Store | Cache hit rate, latency | Offline/online feature value divergence |
| Serving | p99 latency, QPS | Model version skew, feature fetch failures |
| Experiments | Assignment rate | Logging completeness, analysis validity |

**Staff insight**: Most production issues are **integration failures** at boundaries, not component failures.

### Debugging Requires System-Wide View

**User report**: "Recommendations are bad for me"

**Component-level debugging** (Senior):
- Check model serving latency → normal
- Check feature fetch → working
- Check model version → latest

**System-level debugging** (Staff):
1. Check user's experiment assignment → in 10% canary for new model
2. Check when canary started → 2 days ago
3. Check training data time range for new model → trained on data from 1 month ago
4. **Root cause**: Canary model is stale (trained before user's recent interactions were processed)
5. **Fix**: Delay canary until model is trained on fresh enough data

**Difference**: Staff engineer understood the **offline/online feedback loop** and **deployment timeline**.

---

## Advanced: Evolutionary Stages

Real ML systems evolve through stages (see [[../11-system-evolution/README|system evolution]]):

### Stage 1: Script → Model
- Jupyter notebook → pickle file → Flask endpoint
- No offline/online separation (same code)
- No experimentation (just deploy)
- **Breaks**: When traffic grows, need caching, serving infra

### Stage 2: Offline Pipeline + Serving Infra
- Batch training pipeline (Airflow + Spark)
- Dedicated serving infrastructure (TensorFlow Serving)
- Feature store (offline/online split)
- **Breaks**: When need continuous deployment, A/B testing

### Stage 3: ML Platform
- Automated training pipelines with triggers
- Experimentation infrastructure built-in
- Model registry and deployment automation
- Monitoring and observability across stack
- **Breaks**: When need multi-tenancy, resource efficiency

### Stage 4: ML Operating System
- Shared platform for many teams/models
- Resource scheduling and isolation
- Cost attribution and optimization
- Self-service with guardrails
- **Mature companies**: Netflix, Uber, Meta, Google

**Interview relevance**: Showing awareness of evolution demonstrates strategic thinking (Principal-level signal).

---

## Summary: Key Takeaways

1. **ML systems are four interconnected subsystems**: Offline training, online serving, experimentation, control plane
2. **Boundaries are where systems fail**: Offline/online, training/serving, eval/prod, dev/prod
3. **Each subsystem has different constraints**: Latency, cost, failure tolerance
4. **Control/data plane separation enables reliability**: Config changes without impacting hot path
5. **Feedback loops close the system**: Online data → offline training → online serving
6. **Staff-level thinking**: Start with full system, identify boundaries, discuss integration challenges

---

**Related Notes**:
- [[control-vs-data-plane|Control vs Data Plane]] - Deep dive on separation of concerns
- [[offline-vs-online-paths|Offline vs Online Paths]] - Feature computation parity
- [[tradeoff-framework|Tradeoff Framework]] - How to analyze decisions
- [[../10-reliability/failure-modes|ML System Failure Modes]] - What breaks and how to detect

← [[README|Mental Models]] | [[00-index|Index]]
