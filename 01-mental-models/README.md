# Mental Models for ML Systems
#mental-models #fundamentals #staff-level

← [[00-index|Back to Index]]

---

## Why Mental Models Matter

**Purpose**: Provide reusable frameworks for reasoning about ML infrastructure decisions

**Staff-level differentiation**: Senior engineers know components. Staff engineers understand systems through mental models that reveal:
- Where complexity hides
- Why naive designs fail
- How to decompose problems systematically
- What questions to ask first

**Principal-level perspective**: Mental models at L7 aren't just for designing systems—they're for deciding which systems NOT to build, when to standardize vs allow diversity, and how technical architecture shapes organizational structure. The Offline/Online mental model determines whether you need separate teams for batch vs real-time (millions in headcount). The Control/Data Plane model determines platform team size (8 person platform team vs 68 engineers all doing everything = $2M/year saved at Company X).

**Interview insight**: Interviewers assess mental models by observing:
- How you structure ambiguous problems
- What you consider before proposing solutions
- Whether you identify hidden assumptions
- How you navigate tradeoffs

---

## Core Mental Models

### 1. [[end-to-end-system|End-to-End System Architecture]] 🔥
**What it covers**: Complete data and control flow from raw data to user-facing predictions

**Why it exists**: Most ML failures happen at system boundaries, not within components. Understanding the full system reveals integration challenges, latency budgets, and failure propagation.

**When to use**:
- System design interviews (always start here)
- Debugging cross-component issues
- Capacity planning and cost analysis
- Identifying bottlenecks

**Key concepts**:
- Data flow: offline training pipeline vs online serving path
- Control flow: model deployment, configuration updates, rollbacks
- Resource flow: GPU allocation, storage, network bandwidth
- Feedback loops: how online data influences offline training

---

### 2. [[control-vs-data-plane|Control Plane vs Data Plane]] 🎯
**What it covers**: Separation between configuration/orchestration (control) and actual data processing (data plane)

**Why it exists**: Mixing control and data plane logic causes:
- Cascading failures during deployments
- Inability to rollback safely
- Performance degradation from config fetches in hot path
- Difficult testing and staged rollouts

**When to use**:
- Designing serving infrastructure
- Planning deployment strategies
- Debugging production incidents
- Evaluating system reliability

**Key concepts**:
- Control plane: model registry, feature definitions, experiment config, routing rules
- Data plane: feature computation, model inference, caching, logging
- Interface contracts: how data plane queries control plane (cached, versioned, fallback)
- Failure independence: data plane continues serving when control plane is unavailable

---

### 3. [[offline-vs-online-paths|Offline vs Online Paths]] 🔥
**What it covers**: Dual pipeline architecture for batch training and real-time serving

**Why it exists**: Training and serving have fundamentally different requirements:
- Latency: Training can take hours; serving needs <100ms
- Throughput: Training processes billions of examples; serving handles individual requests
- Consistency: Training needs reproducible datasets; serving needs fresh features
- Cost: Training uses cheap batch compute; serving uses expensive always-on resources

**When to use**:
- Feature engineering decisions
- Debugging training-serving skew
- Optimizing cost and resource allocation
- Designing feature stores

**Key concepts**:
- Offline path: batch data processing, feature backfills, training at scale
- Online path: streaming features, real-time inference, low-latency serving
- Consistency challenges: point-in-time correctness, feature freshness
- Hybrid patterns: nearline processing, cached features with TTL

---

### 4. [[tradeoff-framework|ML Systems Tradeoff Framework]] 🎯
**What it covers**: Systematic approach to analyzing ML infrastructure decisions

**Why it exists**: Every ML systems decision involves tradeoffs. Staff engineers quantify tradeoffs rather than handwaving "it depends." This framework provides structure for evaluating alternatives.

**When to use**:
- Every system design decision
- Comparing architectural alternatives
- Prioritizing optimization work
- Communicating decisions to stakeholders

**Key dimensions**:
- Latency vs Accuracy
- Cost vs Freshness
- Consistency vs Availability
- Velocity vs Safety
- Generality vs Performance
- Simplicity vs Flexibility

---

## How to Apply Mental Models in Interviews

### Typical Interview Question
"Design a recommendation system for an e-commerce platform."

### Weak Answer (Senior-level)
"We'll use collaborative filtering. Store user interactions in a database, train a model with PyTorch, and deploy it to serve recommendations via an API."

**What's missing**:
- No system boundaries identified
- No data flow or component interaction
- No discussion of tradeoffs
- No consideration of scale or failure modes

### Strong Answer (Staff-level)
"Let me start by sketching the end-to-end system architecture to identify key components and boundaries...

**Offline path**: Batch processing of user interactions → feature engineering (user/item embeddings) → distributed model training → evaluation against hold-out set → model registry.

**Online path**: User request → feature fetch (embeddings from feature store + realtime context) → multi-stage retrieval (ANN for candidates) → ranking model inference → response.

**Critical boundaries**:
1. Offline/online: Need point-in-time correctness for features to avoid training-serving skew
2. Retrieval/ranking: Different latency budgets (retrieval: 10ms, ranking: 50ms) and compute (CPU vs GPU)
3. Training/serving: Must version models and features together for reproducibility

**Key tradeoffs to explore**:
- Freshness vs cost: How often do we retrain? Online learning vs batch?
- Latency vs accuracy: Two-stage (fast retrieval + accurate ranking) vs single-stage?
- Consistency vs availability: Feature store replication, caching strategies

Let me now drill into [specific component based on interviewer direction]..."

**What makes this Staff-level**:
- Applies end-to-end system model to structure the problem
- Identifies boundaries and failure modes
- Uses offline/online paths model to separate concerns
- Applies tradeoff framework to guide decisions
- Shows operational awareness (versioning, reproducibility)

---

## Anti-Patterns to Avoid

### ❌ Jumping to Implementation Without Structure
- Proposing specific technologies (Kafka, Redis, PyTorch) before understanding the problem
- Designing components in isolation without considering integration
- Ignoring data flow and focusing only on compute

**Fix**: Always start with mental models (end-to-end system, offline/online paths) to structure thinking

### ❌ Discussing Happy Path Only
- Assuming data is clean, systems are reliable, features are available
- Not considering failure modes, edge cases, degraded states

**Fix**: Use mental models to systematically identify failure modes at boundaries

### ❌ Vague Tradeoff Discussions
- "It depends on the use case"
- "We need to balance performance and cost"
- "Choose based on requirements"

**Fix**: Use tradeoff framework to quantify alternatives with concrete numbers

### ❌ Mixing Abstraction Levels
- Discussing GPU kernel optimization while sketching high-level architecture
- Jumping between data layer and serving layer without completing thoughts

**Fix**: Use mental models to maintain consistent abstraction level, then zoom in

---

## Practice Exercises

### Exercise 1: System Boundary Analysis
Pick any ML system you've worked on. Identify:
1. All system boundaries (offline/online, data/model, eval/prod)
2. What data crosses each boundary?
3. What could go wrong at each boundary?
4. How is correctness enforced?

### Exercise 2: Control vs Data Plane Decomposition
For a model serving system:
1. List all configuration that affects serving (model versions, feature definitions, routing rules)
2. For each config, determine: control plane or data plane?
3. How should data plane cache control plane state?
4. What happens if control plane is unavailable?

### Exercise 3: Tradeoff Quantification
For a recent technical decision:
1. What were the alternatives?
2. What dimensions were traded off? (latency, cost, complexity, etc.)
3. What were the quantitative impacts? (specific numbers)
4. What assumptions did the decision depend on?
5. Under what conditions would you revisit the decision?

---

---

## How Mental Models Connect to Other Components

### Mental Models → [[../02-data-layer/README|Data Layer]]
**Connection**: Offline/online paths mental model applies directly to data ingestion and processing architecture

**Example**: Separating batch (offline) and streaming (online) data pipelines based on latency and cost requirements.

### Mental Models → [[../03-features/README|Features]]
**Connection**: Control/data plane separation determines feature store architecture (feature definitions vs feature computation)

**Example**: Feature definitions in control plane (versioned, cached) vs feature values in data plane (computed, cached).

### Mental Models → [[../04-training/README|Training]]
**Connection**: Offline path encompasses entire training pipeline from data to model registry

**Example**: Understanding distributed training as offline path optimization problem.

### Mental Models → [[../06-serving/README|Serving]]
**Connection**: Online path and control/data plane separation are foundational for serving architecture

**Example**: Model registry (control) vs model inference (data) must be separated for reliability.

---

## What Distinguishes Levels

**Senior (L5)**:
- Knows individual components (features, training, serving)
- Can implement within established patterns
- Focuses on making specific components work

**Staff (L6)**:
- Applies mental models to structure complex problems
- Identifies system boundaries and failure modes
- Quantifies tradeoffs with concrete numbers
- Designs systems using end-to-end thinking
- **Example**: "Using offline/online paths model, I separate batch feature computation ($10K/month, 24h lag) from streaming ($80K/month, 1min lag) based on freshness requirements."

**Principal (L7)**:
- Uses mental models to make organizational decisions
- Determines when to standardize vs allow diversity
- Connects technical architecture to team structure
- Decides what NOT to build
- **Example**: "Applying Control/Data Plane thinking at org scale: 8-person platform team (Control Plane) serves 60 product engineers (Data Plane). Previous model: 68 people all doing everything. Control/Data separation saved $2M/year, increased velocity 3×. This architectural pattern became organizational pattern."

---

## Key Takeaways

1. **Mental models structure ambiguous problems**: End-to-end system, offline/online paths, control/data plane
2. **System boundaries reveal failure modes**: Most issues occur at interfaces, not within components
3. **Quantify tradeoffs systematically**: Use framework to compare alternatives with concrete numbers
4. **Start with structure, then drill down**: Mental models maintain consistent abstraction level

**Staff-level principle**: Mental models enable systematic reasoning about complex systems. They reveal where complexity hides, why naive designs fail, and what questions to ask first. Apply them early in problem-solving to structure thinking before proposing solutions.

**Principal-level principle**: Mental models at scale become organizational patterns. Control/Data Plane determines team structure (platform vs product teams). Offline/Online paths determines whether you need separate batch and streaming teams. Technical architecture shapes organizational structure (Conway's Law). The best technical decision is often the one that enables the right organizational structure. Apply mental models to make strategic decisions that affect 100+ engineers for years.

---

**Next Steps**:
1. Read [[end-to-end-system|End-to-End System Architecture]] for complete system understanding
2. Study [[control-vs-data-plane|Control vs Data Plane]] for reliability patterns
3. Master [[offline-vs-online-paths|Offline vs Online Paths]] for feature engineering
4. Practice [[tradeoff-framework|Tradeoff Framework]] on real decisions

← [[00-index|Back to Index]]
