# Training Systems
#training #distributed-training #gpu #reproducibility

← [[../00-index|Index]]

---

## Why Training Infrastructure Matters

**Core insight**: Training infrastructure determines **iteration velocity**, which determines team productivity. Fast training = fast experiments = faster product improvements.

**Reality**:
- Training is often **more expensive** than serving (GPUs for hours/days vs serving milliseconds)
- Training iteration speed is the **bottleneck** for ML teams (not model quality)
- Poor training infrastructure = days to train → slow experimentation → slow product velocity

**Staff-level perspective**: Training systems is where **distributed systems expertise** meets **ML knowledge**. Understanding GPU efficiency, fault tolerance, and resource scheduling is critical. Staff engineers design training systems that maximize GPU utilization, minimize iteration time, and enable reproducible experiments.

**Principal-level perspective**: Training infrastructure at scale is a resource allocation problem with $10M+/year implications. A Staff engineer optimizes GPU utilization to 60% MFU. A Principal engineer decides: Do we buy 500 GPUs ($5M upfront + $2M/year) or rent from cloud ($8M/year)? Do we centralize scheduling (1 platform team, fair sharing, 80% utilization) or federate (faster iteration, 40% utilization, costs $4M/year extra in idle GPUs)? These decisions affect hiring (need CUDA experts?), team structure (shared infrastructure team?), and competitive advantage (faster model iteration = product velocity). Most critical: knowing when NOT to build custom training infrastructure—vendors like Modal/Anyscale work for 90% of companies.

**What interviewers test**:
- Distributed training paradigms (data parallel, model parallel, pipeline parallel)
- GPU utilization and efficiency (MFU, HFU, bottlenecks)
- Fault tolerance and checkpointing strategies
- Reproducibility and lineage tracking
- Training data generation correctness
- Resource scheduling and multi-tenancy

**Interview anti-pattern**: Only discussing model training algorithms without addressing infrastructure, scale, efficiency, or operational concerns.

---

## Core Topics

### 1. [[distributed-training-paradigms|Distributed Training Paradigms]] 🔥
**What it covers**: How to parallelize training across multiple GPUs/machines

**Four main paradigms**:

**1. Data Parallelism (DP)** - Most common
- Each GPU has full model copy
- Split batch across GPUs
- Synchronize gradients via AllReduce
- Scales to ~8-64 GPUs (gradient sync becomes bottleneck)

**2. Model Parallelism (MP)** - For large models
- Split model across GPUs (each GPU has part of model)
- Forward/backward pass requires GPU-to-GPU communication
- Needed when model doesn't fit on single GPU

**3. Pipeline Parallelism (PP)** - Hybrid approach
- Split model into stages across GPUs
- Process micro-batches in pipeline
- Reduces bubble time (idle GPUs waiting)

**4. ZeRO (Zero Redundancy Optimizer)** - Memory optimization
- Partition optimizer states, gradients, parameters across GPUs
- Reduces memory per GPU without model parallelism
- Enables larger batch sizes

**Staff insight**: Most teams start with DP, add PP/ZeRO only when models don't fit. Understanding **when** to use each is key.

**Common interview question**: "How would you train a 100B parameter model?"

---

### 2. [[gpu-utilization-efficiency|GPU Utilization & Efficiency]] 📊
**What it covers**: Measuring and optimizing GPU usage

**Key metrics**:

**1. Model FLOPs Utilization (MFU)**
- What: % of GPU's theoretical FLOPs actually used for compute
- Good: >50% MFU
- Excellent: >70% MFU
- Typical: 30-40% MFU (lots of headroom!)

**2. Hardware FLOPs Utilization (HFU)**
- What: % of hardware FLOPs (including memory ops)
- Usually lower than MFU

**3. GPU Memory Utilization**
- What: % of GPU memory used
- Target: >80% (underutilization = wasted capacity)
- Too high (>95%): Risk of OOM, can't increase batch size

**Bottlenecks**:
- **CPU → GPU data loading**: Data pipeline too slow (GPUs idle waiting for batches)
- **GPU ↔ GPU communication**: Gradient sync overhead in DP
- **Memory bandwidth**: Large models spending time moving weights
- **Kernel inefficiency**: Operations not optimized for GPU

**Staff insight**: Doubling GPU count doesn't double training speed. Communication overhead, data loading, and memory bandwidth limit scaling.

---

### 3. [[checkpointing-fault-tolerance|Checkpointing & Fault Tolerance]] 🔥
**What it covers**: How to handle failures during long training runs

**Why it matters**: Training for 3 days → hardware failure at 2.9 days → lost 3 days if no checkpointing

**Checkpointing strategies**:

**1. Full checkpoint (save everything)**
- Model weights, optimizer state, learning rate schedule, RNG state, training step
- Resume training from exact state
- Size: 100GB+ for large models
- Frequency: Every N steps (e.g., every 1000 steps)

**2. Incremental checkpoint (save deltas)**
- Only save changed parameters
- Smaller, faster
- More complex to restore

**3. Sharded checkpoint (distributed)**
- Each GPU saves its partition
- Enables parallel save/load
- Critical for large model training

**Fault tolerance patterns**:

**Pattern 1: Preemptible VMs + checkpointing**
- Use cheap preemptible GPUs (70% cheaper)
- Checkpoint every 15-30 min
- Auto-resume on preemption
- Tradeoff: 10-20% time overhead for checkpointing, but 70% cost savings

**Pattern 2: Redundant training (rare)**
- Run 2 identical training jobs
- If one fails, use the other
- Expensive (2x cost), only for critical/expensive jobs

**Pattern 3: RAID-style checkpointing**
- Save checkpoints to multiple locations (S3 + local disk)
- Prevents data loss from storage failures

---

### 4. [[training-data-generation|Training Data Generation]] 🔥
**What it covers**: How to generate correct, high-quality training datasets

**Key principles**:

**1. Point-in-time correctness** (see [[../03-features/point-in-time-correctness|detailed note]])
- Features must use historical values, not current values
- Prevents label leakage

**2. Label delay handling**
- Users may click/convert days after impression
- Must wait for labels to stabilize before training
- Example: Wait 7 days for click labels, 30 days for conversion labels

**3. Negative sampling**
- Many tasks have extreme class imbalance (1:1000 positive:negative ratio)
- Subsample negatives to manageable ratio (1:10, 1:100)
- Must account for sampling in training (sample weights, calibration)

**4. Data version and lineage**
- Track exactly which data was used for training
- Enables reproducibility and debugging
- Example: `train_data_v123 = events[2024-01-01 to 2024-01-30] + labels[processed_2024-02-07]`

**Common bugs**:
- Label leakage from future data
- Selection bias from negative sampling
- Data duplication inflating training set
- Outdated training data (model trained on old patterns)

---

### 5. [[reproducibility-lineage|Reproducibility & Lineage Tracking]] 🎯
**What it covers**: How to ensure training runs are reproducible

**Why reproducibility matters**:
- Debugging: "Model v123 performs badly, what changed?"
- Compliance: "Prove this model was trained on approved data"
- Experimentation: "Did model improvement come from data or code change?"

**What to track**:

```python
training_metadata = {
    # Model
    "model_id": "model_v123",
    "model_architecture": "transformer_large",
    "model_checkpoint": "s3://models/model_v123.pth",

    # Code
    "git_commit": "abc123def456",
    "training_script": "train.py",
    "library_versions": {
        "pytorch": "2.0.1",
        "transformers": "4.30.0",
    },

    # Data
    "training_data": {
        "events_table": "s3://data/events/2024-01-01-to-2024-01-30/",
        "features_version": "v2.3.1",
        "labels_processed_date": "2024-02-07",
        "num_examples": 1_000_000_000,
    },

    # Hyperparameters
    "hyperparameters": {
        "learning_rate": 1e-4,
        "batch_size": 2048,
        "num_epochs": 10,
        "warmup_steps": 1000,
    },

    # Environment
    "num_gpus": 64,
    "gpu_type": "A100",
    "training_duration_hours": 24,
    "training_cost_usd": 5000,

    # Randomness
    "random_seed": 42,
    "pytorch_seed": 42,
    "numpy_seed": 42,
}
```

**Determinism vs speed tradeoff**:
- Fully deterministic training (same random seed → same results): Slower (can't use some optimizations)
- Non-deterministic training: Faster (allows async ops) but not fully reproducible

**Staff approach**: Track everything, but don't require bit-for-bit reproducibility (small numerical differences OK).

---

### 6. [[training-frequency-freshness|Training Frequency & Model Freshness]] 📊
**What it covers**: How often to retrain models

**Tradeoff**: Fresh models vs training cost

| Frequency | Cost | Freshness | When to Use |
|-----------|------|-----------|-------------|
| Real-time (online learning) | Very high ($100k+/mo) | Seconds | High-frequency trading, real-time bidding |
| Hourly | High ($50k/mo) | Hours | Trending content, news |
| Daily | Medium ($20k/mo) | 1 day | E-commerce, social feeds |
| Weekly | Low ($5k/mo) | 7 days | Recommendations (stable behavior) |
| Monthly | Very low ($1k/mo) | 30 days | Credit scoring, fraud (slow-changing) |

**How to decide**:

1. **Measure data drift**: How fast does data distribution change?
   - If weekly retraining shows no improvement over monthly → monthly is sufficient

2. **A/B test retraining frequencies**:
   - Daily retrain: CTR = 2.52%
   - Weekly retrain: CTR = 2.50%
   - Difference: 0.02% (not worth 4x cost)

3. **Business value of freshness**:
   - Revenue increase from fresher model > training cost → increase frequency
   - Otherwise: decrease frequency

**Staff insight**: Most teams over-invest in training frequency. Weekly is sufficient for 80% of use cases.

---

### 7. [[resource-scheduling|Resource Scheduling & Multi-Tenancy]] 🎯
**What it covers**: How to share GPU clusters across teams/jobs

**Challenges**:
- GPUs are expensive ($2-8/hour per GPU)
- Teams want dedicated access (guarantee capacity)
- But utilization is low if dedicated (GPUs idle when team not training)

**Scheduling strategies**:

**1. Fair-share scheduling**
- Each team gets % of cluster (e.g., team A: 40%, team B: 30%, team C: 30%)
- Unused capacity shared with other teams
- Prevents starvation

**2. Priority-based scheduling**
- Production training: High priority (always runs)
- Experimental training: Low priority (preempted when prod needs resources)
- Enables high utilization

**3. Quota-based scheduling**
- Each team has quota (e.g., 1000 GPU-hours/month)
- Can burst above quota if capacity available
- Prevents one team monopolizing cluster

**Gang scheduling** (for distributed training):
- Job needs N GPUs simultaneously (can't start with fewer)
- Scheduler must allocate all N at once
- Challenges: Fragmentation, waiting for enough GPUs

**Staff insight**: GPU utilization in shared clusters: 70-80% (vs 30-40% if dedicated to teams).

---

## How Training Connects to Other Components

### Training → [[../03-features/README|Features]]
**Connection**: Training data generation requires point-in-time correct features; feature quality determines model quality

**Key dependency**: Feature versions must be tracked for reproducibility; training pipeline consumes offline features

**Example**: At Company X, point-in-time correctness bug in features caused label leakage, resulting in 20% overfitted model performance. Required retraining 15 models over 6 weeks ($800K in compute + engineering time).

### Training → [[../05-evaluation/README|Evaluation]]
**Connection**: Training produces model candidates; evaluation determines which to deploy

**Key dependency**: Model checkpoints must be tagged with metrics for evaluation pipeline to select best candidate

**Example**: Company Y trains 50 model variants per week. Evaluation pipeline automatically selects top 3 for A/B testing based on offline metrics, reducing manual review from 5 hours to 30 minutes.

### Training ↔ [[../06-serving/README|Serving]]
**Connection**: Trained models are deployed to serving infrastructure; serving SLAs constrain model complexity

**Key dependency**: Model versioning and deployment orchestration; model size affects serving latency and cost

**Example**: Training team produced 500MB model with 98% accuracy. Serving team couldn't deploy (>100ms latency). Solution: model compression to 50MB, 97% accuracy, 20ms latency—acceptable tradeoff.

### Training → [[../02-data-layer/README|Data Layer]]
**Connection**: Training consumes massive data volumes (TBs); data quality issues cascade to model quality

**Key dependency**: Data freshness affects model staleness; schema changes break training pipelines

**Example**: Data pipeline delay caused training data to be 48 hours stale instead of 24 hours. Model quality degraded 3%, costing $500K/month in lost revenue. Fixed by adding data freshness SLAs and alerting.

---

## Interview Preparation

### High-Frequency Questions

1. **"How would you train a 100B parameter model that doesn't fit on a single GPU?"**
   - See: [[distributed-training-paradigms|Distributed Training]]
   - Key: Model parallelism, pipeline parallelism, ZeRO

2. **"Your training job keeps failing after 6 hours. How do you handle this?"**
   - See: [[checkpointing-fault-tolerance|Checkpointing]]
   - Key: Frequent checkpointing, preemptible VMs, auto-resume

3. **"How do you decide how often to retrain a recommendation model?"**
   - See: [[training-frequency-freshness|Training Frequency]]
   - Key: Measure data drift, A/B test frequencies, cost-benefit analysis

4. **"What's the difference between data parallelism and model parallelism?"**
   - See: [[distributed-training-paradigms|Distributed Training]]
   - Key: DP splits batch, MP splits model; when to use each

5. **"How do you ensure training reproducibility?"**
   - See: [[reproducibility-lineage|Reproducibility]]
   - Key: Track code, data, hyperparameters, random seeds, environment

### What Makes a Staff-Level Answer

**Senior (L5)** - Component thinking:
- "We use PyTorch DDP for distributed training"
- "We checkpoint every 1000 steps"
- "We retrain weekly"
- Focuses on: tool selection, basic implementation

**Staff (L6)** - Systems thinking:
- Discusses **scaling limits**: "Data parallelism scales to 64 GPUs with linear speedup. Beyond that, gradient sync overhead becomes bottleneck—need pipeline parallelism or ZeRO."
- Quantifies **efficiency**: "Our training achieves 55% MFU (good). Bottleneck is data loading—GPUs idle 20% of time waiting for batches. Solution: increase data loader workers from 4 to 16, pre-fetch 10 batches."
- Analyzes **tradeoffs**: "Checkpoint every 30 min: 5% training overhead, but enables preemptible VMs (70% cost savings). Total: pay 5% time penalty to save $50K/month on GPUs."
- Shows **cost awareness**: "Training costs $5K per run (64 A100s × 24 hours × $3/GPU-hour). Weekly retraining = $20K/month. Daily = $80K/month. A/B test showed daily vs weekly has 0.5% quality improvement—not worth 4× cost."
- Connects to **business impact**: "Faster training enables faster experimentation. Reducing train time from 24h to 6h means 4 experiments per day vs 1, accelerating product iteration 4×."

**Principal (L7)** - Organizational thinking:
- **Buy vs build vs rent decision**: "We need 200 GPUs. Options: (1) Buy on-prem: $2M upfront + $500K/year power/cooling = $4.5M over 5 years. (2) Cloud on-demand: $8M over 5 years. (3) Cloud reserved: $5M over 5 years. (4) Vendor (Modal/Anyscale): $3M over 5 years + gives us managed infrastructure. For most companies: rent or use vendor. Only buy if >500 GPUs sustained and have datacenter expertise."
- **Centralized vs federated**: "Centralized GPU cluster: 80% utilization (shared pool) but teams wait in queue (30% slower iteration). Federated: 40% utilization (dedicated per team) but zero wait (fast iteration). At Company X with 10 ML teams: Centralized saves $4M/year in GPUs but costs $6M/year in velocity (each team ships 30% fewer models). Net: federated better for growth stage. Centralized better for mature/cost-optimization stage."
- **Organizational structure**: "GPU infrastructure requires: (1) ML platform team (8 eng, $2M/year) for scheduling/monitoring, (2) CUDA optimization experts (3 eng, $1M/year) for performance, (3) SRE for hardware (2 eng, $500K/year). Total $3.5M/year team cost to serve 40 ML engineers. Only worthwhile if team size >30 engineers—below that, use vendor."
- **When NOT to build**: "Custom training infrastructure makes sense for Google/Meta with 1000s of GPUs and unique needs. For typical company with 50-200 GPUs: use Anyscale/Modal/AWS SageMaker. Building custom costs $2M year 1 + $1M/year maintenance = $6M over 5 years. Vendor costs $500K-$1M/year = $2.5-5M over 5 years, no ops burden, focus ML engineers on models not infrastructure."
- **Multi-year evolution**: "Year 0-1: Use cloud on-demand (<100 GPUs, high flexibility). Year 1-2: Reserved instances when usage patterns clear (100-300 GPUs). Year 2-3: On-prem if sustained load >300 GPUs and have datacenter. Mistake: buying GPUs year 0 before usage patterns clear—Company Y bought 500 GPUs, used 30% first year, $3M wasted."

---

## Common Anti-Patterns

### Interview Anti-Pattern Examples

❌ **Signals Junior/Mid-level thinking**:
- "We'll use 100 GPUs for distributed training" (without discussing scaling paradigms or efficiency)
- "Checkpoint every 1000 steps" (without analyzing tradeoff: overhead vs fault tolerance)
- "Retrain daily to keep models fresh" (without cost-benefit analysis)

✅ **Signals Staff-level thinking (L6)**:
- "Data parallelism to 64 GPUs (linear scaling), then pipeline parallelism for larger. Gradient sync overhead becomes bottleneck at 64+ GPUs with 10Gbps network."
- "Checkpoint every 30 min: 5% overhead but 70% cost savings from preemptible VMs. Net: $50K/month savings for $3K/month in extra compute time."
- "Weekly retraining costs $20K/month, daily costs $80K/month. A/B test showed 0.5% quality delta. Revenue impact: 0.5% = $100K/month. Worth daily retraining."

✅ **Signals Principal-level thinking (L7)**:
- "Before building training infrastructure: 200 GPUs needed. Options: buy $4.5M/5yr, cloud reserved $5M/5yr, vendor (Anyscale) $3M/5yr. Vendor wins unless >500 GPUs or unique needs. Most companies should use managed services."
- "Centralized vs federated GPU allocation: Centralized saves $4M/year (80% util vs 40%) but slows iteration 30%. For growth stage company, velocity > cost optimization. Use federated now, centralize when mature (2-3 years)."
- "Training platform team: 8 eng for scheduling + 3 CUDA experts + 2 SRE = $3.5M/year. Only worthwhile serving >30 ML engineers. Below that threshold, use vendor (Anyscale/Modal) for $500K/year, let ML team focus on models."
- "When NOT to build: Custom training infra makes sense for Google/Meta (1000s GPUs, unique scale). Typical company with 50-200 GPUs should buy vendor solution. Building costs $6M/5yr + ongoing ops burden. Vendor costs $2.5-5M/5yr, zero ops."

---

### ❌ No Checkpointing Strategy

**Bad**: Training for days without checkpoints
**Impact**: Hardware failure → lost days of training

**Fix**: Checkpoint every 15-30 min, async save to avoid blocking training

### ❌ Poor GPU Utilization

**Bad**: MFU <30%, GPUs idle waiting for data
**Impact**: Wasting 70% of GPU capacity (expensive!)

**Fix**: Profile training, optimize data loading, increase batch size

### ❌ No Reproducibility Tracking

**Bad**: Can't recreate previous training runs
**Impact**: Can't debug model regressions, compare experiments

**Fix**: Track code commit, data version, hyperparameters, random seeds

### ❌ Over-Training Frequency

**Bad**: Training daily when weekly would suffice
**Impact**: 4x higher cost for minimal gain

**Fix**: A/B test training frequencies, measure data drift

---

## Key Takeaways

1. **Training iteration speed determines team velocity**: Fast training = fast experiments
2. **Distributed training has scaling limits**: DP to 64 GPUs, then need PP/ZeRO for larger
3. **GPU efficiency matters**: MFU >50% is good, <30% is wasteful
4. **Checkpointing enables fault tolerance**: Save every 15-30 min, use preemptible VMs
5. **Reproducibility requires tracking everything**: Code, data, hyperparameters, environment
6. **Training frequency is a cost-benefit tradeoff**: Most use cases don't need daily training

**Staff-level principle**: Training infrastructure determines team velocity. The goal isn't maximum GPU utilization (easy to achieve with slow iteration)—it's maximizing experiments per week. Fast training = fast learning = fast product improvement. Optimize for iteration speed, not just compute efficiency.

**Principal-level principle**: Most companies should NOT build custom training infrastructure. Use vendors (Anyscale, Modal, SageMaker) until you have 500+ GPUs and unique needs like Google/Meta. The best training platform is the one you don't build—let vendors handle infrastructure so ML engineers focus on models. Resource allocation decisions (centralized vs federated, buy vs rent) aren't technical—they're organizational: velocity vs cost, team structure, hiring constraints. For growth-stage companies, velocity beats cost optimization every time.

---

**Study Path**:
1. Start with [[distributed-training-paradigms|Distributed Training]] (foundation, high-frequency)
2. Study [[gpu-utilization-efficiency|GPU Efficiency]] (optimization, cost)
3. Read [[checkpointing-fault-tolerance|Checkpointing]] (operational concern)
4. Review [[training-data-generation|Data Generation]] (correctness)
5. Understand [[reproducibility-lineage|Reproducibility]] (debugging, compliance)

← [[../00-index|Index]]
