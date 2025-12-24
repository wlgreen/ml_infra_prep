# ML Infrastructure Knowledge Map
## Staff-Level Interview Preparation

**Purpose**: Comprehensive, production-grade ML systems knowledge for Staff/Principal interviews
**Scope**: End-to-end ML infrastructure from data ingestion to serving
**Level**: Staff/Principal engineer depth with systems thinking

---

## System Overview: The ML Lifecycle

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         OFFLINE PATH (Batch)                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Raw Data → Data Processing → Feature Eng → Training → Evaluation       │
│  (Logs,     (Spark/Flink)    (Features    (Distrib.  (Offline          │
│   Events)                      Store)       GPU)      Metrics)          │
│                                   ↓            ↓         ↓              │
│                            Offline Feat.   Model    Validation          │
│                            Computation    Registry   Suite              │
│                                   ↓            ↓         ↓              │
└───────────────────────────────────┼────────────┼─────────┼──────────────┘
                                    ↓            ↓         ↓
┌───────────────────────────────────┼────────────┼─────────┼──────────────┐
│                           ONLINE PATH (Real-time)                        │
├───────────────────────────────────┼────────────┼─────────┼──────────────┤
│                                   ↓            ↓         ↓              │
│  User Request → Feature Fetch → Inference → Response                    │
│  (API/Event)   (Online Store)  (GPU/CPU)   (< p99 SLA)                 │
│                      ↑              ↑           ↓                        │
│                Streaming      Model Serving   Logging                   │
│                Features       Infrastructure   ↓                         │
│                      ↑              ↑         Feedback                   │
│                      └──────────────┴───────────┘                        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                    EXPERIMENTATION & LEARNING                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  A/B Tests ←→ Metrics Analysis ←→ Model Comparison ←→ Iteration        │
│  (Traffic    (Statistical       (Shadow/Canary)    (Continuous         │
│   Split)      Significance)                          Improvement)       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Content Overview

This vault contains **70+ deep-dive topics** organized across **12 knowledge domains**:

| Domain | Topics | High-Frequency ⚡ | Failure Modes 🔥 | Staff-Level 🎯 |
|--------|--------|------------------|------------------|----------------|
| 01. Mental Models | 4 | 2 | 0 | 4 |
| 02. Data Layer | 7 | 2 | 3 | 2 |
| 03. Features | 7 | 4 | 2 | 4 |
| 04. Training | 11 | 4 | 1 | 8 |
| 05. Evaluation | 5 | 2 | 2 | 3 |
| 06. Serving | 8 | 3 | 3 | 3 |
| 07. Retrieval & Ranking | 5 | 3 | 1 | 2 |
| 08. Experimentation | 6 | 2 | 3 | 2 |
| 09. Benchmarking | 5 | 3 | 2 | 1 |
| 10. Reliability | 5 | 4 | 2 | 2 |
| 11. System Evolution | 5 | 1 | 1 | 5 |
| 12. Interview Prep | 3 | 3 | 0 | 2 |

**Legend**: ⚡ High-frequency interview topics | 🔥 Common failure modes | 🎯 Staff-level depth required

**Quick start paths**:
- **Interview prep (1-2 weeks)**: Focus on ⚡ topics + [[INTERVIEW-ONE-PAGER|One-Pager]]
- **Comprehensive study (6-8 weeks)**: Follow the 8-week plan below
- **Targeted learning**: Start with any domain README, follow links to deep-dives

---

## Critical Boundaries Where Systems Fail

1. **Offline/Online Boundary** → Training-serving skew, feature consistency
2. **Data/Model Boundary** → Leakage, temporal validity, label quality
3. **Evaluation/Production Boundary** → Offline metrics don't predict online impact
4. **Development/Production Boundary** → Reproducibility, versioning, rollback
5. **Model/Infrastructure Boundary** → Resource constraints, latency budgets

**Staff-level insight**: Most ML system failures occur at boundaries, not within components. Understanding interface contracts and data flow across boundaries is crucial.

**Principal-level insight**: Boundaries represent organizational and technical debt accumulation points. The hardest problems aren't technical—they're coordinating 5 teams with different incentives to agree on interface contracts, deprecation timelines, and who owns the SLA when something breaks at 3am.

---

## Core Knowledge Domains

### 01. Mental Models [[01-mental-models/README|→]]
**Why it matters**: Provides frameworks for reasoning about ML systems

**Deep-dive topics**:
- [[01-mental-models/end-to-end-system|End-to-End System Architecture]] 🎯
- [[01-mental-models/control-vs-data-plane|Control Plane vs Data Plane]] 🎯
- [[01-mental-models/offline-vs-online-paths|Offline vs Online Paths]] ⚡
- [[01-mental-models/tradeoff-framework|ML Systems Tradeoff Framework]] ⚡

### 02. Data Layer [[02-data-layer/README|→]]
**What interviewers test**: Understanding of data correctness, scalability, temporal semantics

**Deep-dive topics**:
- [[02-data-layer/data-ingestion-patterns|Data Ingestion Patterns]] ⚡
- [[02-data-layer/time-semantics|Time Semantics (Event Time, Processing Time)]] 🔥
- [[02-data-layer/schema-evolution|Schema Evolution & Backwards Compatibility]] 🎯
- [[02-data-layer/data-quality-validation|Data Quality & Validation]] 🔥
- [[02-data-layer/backfills-reprocessing|Backfills & Reprocessing Strategies]] ⚡
- [[02-data-layer/exactly-once-semantics|Exactly-Once vs At-Least-Once Semantics]] 🎯
- [[02-data-layer/data-failure-modes|Data Failure Modes]] 🔥

### 03. Feature Engineering & Feature Stores [[03-features/README|→]]
**What interviewers test**: Point-in-time correctness, training-serving skew prevention

**Deep-dive topics**:
- [[03-features/point-in-time-correctness|Point-in-Time Correctness]] ⚡🔥
- [[03-features/training-serving-skew|Training-Serving Skew: Prevention & Detection]] ⚡🔥
- [[03-features/feature-store-architecture|Feature Store Architecture]] 🎯
- [[03-features/online-offline-feature-computation|Online vs Offline Feature Computation]] ⚡
- [[03-features/feature-freshness-sla|Feature Freshness SLAs]] 🎯
- [[03-features/feature-versioning|Feature Versioning & Evolution]] 🎯
- [[03-features/feature-reuse-vs-duplication|Feature Reuse vs Duplication]] 🎯

### 04. Training Systems [[04-training/README|→]]
**What interviewers test**: Distributed systems knowledge, GPU efficiency, reproducibility

**Deep-dive topics**:
- [[04-training/training-data-generation|Training Data Generation & Anti-Leak]] 🔥
- [[04-training/distributed-training-paradigms|Distributed Training Paradigms (DP, MP, PP, ZeRO)]] ⚡🎯
- [[04-training/gpu-utilization-efficiency|GPU Utilization & Efficiency]] ⚡
- [[04-training/resource-scheduling|Resource Scheduling & GPU Sharing]] 🎯
- [[04-training/checkpointing-fault-tolerance|Checkpointing & Fault Tolerance]] 🎯
- [[04-training/reproducibility-lineage|Reproducibility & Lineage Tracking]] 🎯
- [[04-training/training-frequency-freshness|Training Frequency & Model Freshness]] ⚡
- [[04-training/model-compression-techniques|Model Compression Techniques]] 🎯
- [[04-training/hyperparameter-tuning-scale|Hyperparameter Tuning at Scale]] 🎯
- [[04-training/mixed-precision-training|Mixed Precision Training]] ⚡
- [[04-training/online-incremental-learning|Online & Incremental Learning]] 🎯

### 05. Evaluation & Validation [[05-evaluation/README|→]]
**What interviewers test**: Understanding that offline metrics ≠ online impact

**Deep-dive topics**:
- [[05-evaluation/offline-vs-online-metrics|Offline vs Online Metrics Alignment]] ⚡🔥
- [[05-evaluation/slice-analysis|Slice-Based Analysis & Fairness]] 🎯
- [[05-evaluation/regression-detection|Regression Detection Systems]] ⚡🔥
- [[05-evaluation/shadow-evaluation|Shadow Evaluation Infrastructure]] 🎯
- [[05-evaluation/model-comparability|Model Comparability Challenges]] 🎯

### 06. Model Serving & Inference [[06-serving/README|→]]
**What interviewers test**: Latency analysis, resource optimization, reliability

**Deep-dive topics**:
- [[06-serving/latency-optimization|Latency Optimization & Breakdown]] ⚡🔥
- [[06-serving/cpu-vs-gpu-serving|CPU vs GPU Serving Tradeoffs]] ⚡
- [[06-serving/batching-strategies|Batching Strategies (Micro, Dynamic, Adaptive)]] ⚡
- [[06-serving/caching-strategies|Caching Strategies & Invalidation]] 🎯
- [[06-serving/tail-latency-mitigation|Tail Latency Mitigation]] 🔥
- [[06-serving/multi-model-serving|Multi-Model Serving & Multi-Tenancy]] 🎯
- [[06-serving/graceful-degradation|Graceful Degradation & Fallbacks]] 🔥
- [[06-serving/inference-runtime-optimization|Inference Runtime Optimization]] 🎯

### 07. Retrieval & Ranking [[07-retrieval-ranking/README|→]]
**What interviewers test**: Multi-stage pipeline design, recall/precision tradeoffs

**Deep-dive topics**:
- [[07-retrieval-ranking/multi-stage-funnel|Multi-Stage Funnel Architecture]] ⚡🎯
- [[07-retrieval-ranking/ann-search|ANN Search Systems (HNSW, IVF, Product Quantization)]] ⚡
- [[07-retrieval-ranking/candidate-generation-vs-ranking|Candidate Generation vs Ranking]] ⚡
- [[07-retrieval-ranking/gpu-cpu-allocation|GPU vs CPU Allocation Across Stages]] 🎯
- [[07-retrieval-ranking/negative-sampling|Negative Sampling & Training Data]] 🔥

### 08. Experimentation & Online Learning [[08-experimentation/README|→]]
**What interviewers test**: Statistical rigor, coupling with serving infrastructure

**Deep-dive topics**:
- [[08-experimentation/a-b-testing-fundamentals|A/B Testing Infrastructure Fundamentals]] ⚡
- [[08-experimentation/assignment-consistency|Assignment Consistency & Bucketing]] ⚡🔥
- [[08-experimentation/guardrails-safety|Guardrails & Safety Constraints]] 🎯
- [[08-experimentation/statistical-pitfalls|Common Statistical Pitfalls]] 🔥
- [[08-experimentation/bandit-algorithms|Bandit Algorithms & Adaptive Experimentation]] 🎯
- [[08-experimentation/logging-bias-prevention|Logging Bias & Prevention]] 🔥

### 09. Benchmarking & Performance [[09-benchmarking/README|→]]
**What interviewers test**: Understanding FLOPs ≠ latency, cost-performance tradeoffs

**Deep-dive topics**:
- [[09-benchmarking/offline-vs-online-benchmarking|Offline vs Online Benchmarking]] 🔥
- [[09-benchmarking/load-testing|Load Testing Strategies]] ⚡
- [[09-benchmarking/gpu-utilization-metrics|GPU Utilization Metrics (MFU, HFU)]] ⚡
- [[09-benchmarking/cost-performance-tradeoffs|Cost-Performance Tradeoffs]] ⚡🎯
- [[09-benchmarking/microbenchmark-pitfalls|Why Microbenchmarks Mislead]] 🔥

### 10. Reliability & Observability [[10-reliability/README|→]]
**What interviewers test**: Operational maturity, failure mode analysis

**Deep-dive topics**:
- [[10-reliability/ml-failure-modes|ML-Specific Failure Modes]] ⚡🔥
- [[10-reliability/slo-sli-design|SLI/SLO Design for ML Systems]] ⚡🎯
- [[10-reliability/monitoring-alerting|Monitoring & Alerting Strategies]] ⚡
- [[10-reliability/debugging-ml-issues|Debugging Production ML Issues]] 🔥
- [[10-reliability/rollout-strategies|Rollout Strategies (Canary, Shadow, Blue-Green)]] ⚡

### 11. System Evolution & Technical Debt [[11-system-evolution/README|→]]
**What interviewers test**: Long-term thinking, migration planning

**Deep-dive topics**:
- [[11-system-evolution/lifecycle-stages|ML System Lifecycle Stages]] 🎯
- [[11-system-evolution/migration-strategies|Migration Strategies (Data, Models, Infrastructure)]] ⚡🎯
- [[11-system-evolution/technical-debt-patterns|ML-Specific Technical Debt Patterns]] 🔥🎯
- [[11-system-evolution/redesign-vs-iterate|When to Redesign vs Iterate]] 🎯
- [[11-system-evolution/platform-evolution|Platform Evolution Patterns]] 🎯

### 12. Interview Preparation [[12-interview-prep/README|→]]
**How to use this**: Practice frameworks, questions, and evaluation rubrics

**Resources**:
- [[12-interview-prep/README|Staff-Level Answer Framework]] ⚡ (5-part structure, time management)
- [[12-interview-prep/recommendation-system-design|Recommendation System Design (Worked Example)]] ⚡🎯
- [[INTERVIEW-ONE-PAGER|Interview One-Pager]] ⚡ (Quick reference guide)

**What's covered**:
- The 5-part answer framework (Clarify → Architecture → Deep-dive → Tradeoffs → Operations)
- Common system design questions with worked solutions
- Grading rubrics: Senior vs Staff vs Principal
- 45-minute interview time management
- Interview red flags and Staff-level signals

---

## How to Use This Vault

### For Interview Prep (1-2 months out)
1. **Week 1-2**: Master [[01-mental-models/README|Mental Models]] + [[02-data-layer/README|Data Layer]] + [[03-features/README|Features]]
2. **Week 3-4**: Deep dive [[04-training/README|Training]] + [[06-serving/README|Serving]] + [[07-retrieval-ranking/README|Retrieval]]
3. **Week 5-6**: Cover [[08-experimentation/README|Experimentation]] + [[10-reliability/README|Reliability]] + [[11-system-evolution/README|Evolution]]
4. **Week 7-8**: Practice with [[12-interview-prep/README|Interview Materials]], do mock interviews
5. **Ongoing**: Review [[05-evaluation/README|Evaluation]] and [[09-benchmarking/README|Benchmarking]] concepts

### For Deep Learning
- Start with any section's README for overview
- Follow links to deep-dive notes for implementation details
- Use bidirectional links to explore related concepts
- Review "Interview Signals" sections to calibrate depth

### Navigation Tips
- 📊 = Contains diagrams or visual explanations
- ⚡ = High-frequency interview topic
- 🔥 = Common failure mode discussed
- 🎯 = Staff-level depth marker

---

## Key Interview Insights

### What Distinguishes Staff from Senior

**Senior (L5)**:
- Knows tools and frameworks (Spark, PyTorch, TensorFlow)
- Can design components (a feature pipeline, a serving system)
- Understands common patterns (batch processing, model serving)
- Discusses happy path implementations

**Staff (L6+)**:
- Understands **why** patterns exist and when they break
- Designs **systems of components** with clear boundaries
- Articulates **tradeoffs** quantitatively (latency vs accuracy, cost vs freshness)
- Proactively discusses **failure modes** and mitigation
- Connects **ML behavior** to **infrastructure constraints**
- Shows **operational maturity** (monitoring, debugging, migrations)

**Principal (L7+)**:
- Sets **architectural direction** for ML platform
- Identifies **cross-cutting concerns** and platform opportunities
- Demonstrates **long-term thinking** (tech debt, evolution, scaling)
- Shows **organizational impact** (velocity, reliability, cost)
- Articulates **when not to ML** and simpler alternatives

### Common Interview Anti-Patterns

❌ **Naive answers that signal junior thinking**:
- "We'll use Kafka for streaming" (without discussing semantics, partitioning, failure modes)
- "Store features in a database" (without point-in-time correctness)
- "Cache predictions" (without discussing invalidation, consistency)
- "Use GPUs for serving" (without cost-latency-throughput analysis)
- "A/B test the model" (without assignment consistency, statistical rigor)

✅ **Staff-level framing**:
- Discuss **what could go wrong** before **what to build**
- Quantify **tradeoffs** with realistic numbers
- Show **systems thinking** (components + interfaces + failure modes)
- Reference **real-world constraints** (cost budgets, latency SLAs, GPU availability)
- Demonstrate **operational awareness** (monitoring, debugging, rollback)

---

## Success Metrics

After working through this vault, you should be able to:

1. **Design complete ML systems** end-to-end with clear component boundaries
2. **Articulate tradeoffs** quantitatively across the stack
3. **Identify failure modes** proactively and design mitigations
4. **Connect ML properties** to infrastructure decisions
5. **Demonstrate operational maturity** in monitoring, debugging, deployment
6. **Communicate at Staff level** with appropriate depth and breadth

---

**Last Updated**: 2025-12-19
**Target Level**: Staff (L6) / Principal (L7)
**Estimated Study Time**: 40-60 hours for comprehensive coverage
**Total Deep-Dive Files**: 70+ topics across 12 domains
