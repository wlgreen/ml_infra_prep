# Hyperparameter Tuning at Scale
#training #hyperparameters #ray-tune #optuna #bayesian-optimization

← [[../04-training/README|Back to Training]]

---

## What This Covers

Finding optimal hyperparameters (learning rate, batch size, regularization) can improve model accuracy 3-10%. At scale, exhaustive grid search is too expensive (10⁵ GPU-hours for large search spaces). This covers efficient search strategies (Bayesian optimization, early stopping, population-based training) using Ray Tune and Optuna frameworks to find best hyperparameters with 100× fewer trials.

**Why it matters**: Company X reduced hyperparameter search from 1,000 GPU-hours → 10 GPU-hours (100× speedup) using Bayesian optimization + early stopping, while improving accuracy 0.82 → 0.85 (+3%).

**When to apply**: When model underperforms expectations or you have GPU budget for experimentation. Budget 10-20% of training compute for hyperparameter tuning.

---

## Staff-Level Considerations

### Search Strategy Comparison

| Strategy | Trials Needed | Time to Best | Intelligence | Implementation | When to Use |
|----------|--------------|--------------|--------------|----------------|-------------|
| **Grid Search** | 10³-10⁵ (exhaustive) | Slow | None (brute force) | Simple | Small search space (<20 combos) |
| **Random Search** | 50-200 | Medium | None (random) | Simple | Medium search space, baseline |
| **Bayesian Optimization** | 20-100 | Fast | High (learns from trials) | Medium (Ray Tune) | Default choice |
| **Population-Based Training** | 10-50 (parallel) | Fastest | High (evolution) | Complex (Ray Tune) | Large compute budget |

**Recommended**: Bayesian optimization with early stopping (best tradeoff).

---

## Strategy 1: Bayesian Optimization

**Concept**: Model hyperparameter → accuracy relationship, sample next trial from areas likely to improve.

### Using Ray Tune

```python
from ray import tune
from ray.tune.search.optuna import OptunaSearch

# Step 1: Define training function
def train_model(config):
    """Train model with given hyperparameters"""
    model = build_model(
        learning_rate=config["lr"],
        batch_size=config["batch_size"],
        dropout=config["dropout"],
        num_layers=config["num_layers"]
    )

    for epoch in range(config["num_epochs"]):
        train_loss = train_one_epoch(model, config["batch_size"])
        val_accuracy = evaluate(model, val_loader)

        # Report metrics to Ray Tune
        tune.report(
            val_accuracy=val_accuracy,
            train_loss=train_loss,
            epoch=epoch
        )

# Step 2: Define search space
search_space = {
    "lr": tune.loguniform(1e-5, 1e-2),  # Log scale for learning rate
    "batch_size": tune.choice([32, 64, 128, 256]),
    "dropout": tune.uniform(0.0, 0.5),
    "num_layers": tune.randint(2, 6),
    "num_epochs": 20  # Fixed
}

# Step 3: Configure Bayesian optimization
search_alg = OptunaSearch(
    metric="val_accuracy",
    mode="max"  # Maximize validation accuracy
)

# Step 4: Run tuning
analysis = tune.run(
    train_model,
    config=search_space,
    search_alg=search_alg,
    num_samples=50,  # Try 50 configurations
    resources_per_trial={"gpu": 1},
    verbose=1
)

# Step 5: Get best configuration
best_config = analysis.get_best_config(metric="val_accuracy", mode="max")
print(f"Best hyperparameters: {best_config}")
print(f"Best validation accuracy: {analysis.best_result['val_accuracy']:.3f}")
```

**How Bayesian optimization works**:
```
Trial 1: Try random config {lr=0.001, batch_size=64} → accuracy 0.75
Trial 2: Try random config {lr=0.01, batch_size=128} → accuracy 0.78
Trial 3: Model learned: Higher lr better. Try {lr=0.008, batch_size=128} → 0.82
Trial 4: Model learned: lr=0.008 good. Try {lr=0.009, batch_size=256} → 0.83
...
Trial 50: {lr=0.0085, batch_size=256, dropout=0.3} → 0.85 (best!)

Random search would need 500+ trials to find this.
```

---

## Strategy 2: Early Stopping (ASHA)

**Concept**: Stop bad trials early, allocate resources to promising trials.

```python
from ray.tune.schedulers import ASHAScheduler

# Step 1: Configure ASHA (Asynchronous Successive Halving)
scheduler = ASHAScheduler(
    metric="val_accuracy",
    mode="max",
    max_t=20,  # Max 20 epochs
    grace_period=5,  # Don't stop before 5 epochs
    reduction_factor=3  # Keep top 1/3 of trials at each rung
)

# Step 2: Run tuning with early stopping
analysis = tune.run(
    train_model,
    config=search_space,
    search_alg=OptunaSearch(metric="val_accuracy", mode="max"),
    scheduler=scheduler,  # Add early stopping
    num_samples=200,  # Start many trials (most will be stopped early)
    resources_per_trial={"gpu": 1}
)

# Result:
# - Started 200 trials
# - Stopped 180 trials early (after 5-10 epochs)
# - Ran 20 trials to completion (20 epochs)
# - Total cost: ~50 full trials equivalent (vs 200 full trials)
# - Found better config than Bayesian optimization alone!
```

**ASHA timeline**:
```
Epoch 5 (grace period ends):
- 200 trials running
- Stop bottom 2/3 (133 trials) → 67 trials remain

Epoch 10:
- 67 trials running
- Stop bottom 2/3 (45 trials) → 22 trials remain

Epoch 15:
- 22 trials running
- Stop bottom 2/3 (15 trials) → 7 trials remain

Epoch 20 (completion):
- 7 trials complete
- Best trial has accuracy 0.85

Total GPU-hours: 200×5 + 67×5 + 22×5 + 7×5 = 1,480 epochs
  = 74 full trials equivalent (vs 200 without early stopping)
```

---

## Strategy 3: Population-Based Training (PBT)

**Concept**: Run many trials in parallel, periodically replace bad trials with mutated copies of good trials.

```python
from ray.tune.schedulers import PopulationBasedTraining

# Step 1: Configure PBT
scheduler = PopulationBasedTraining(
    time_attr="training_iteration",
    metric="val_accuracy",
    mode="max",
    perturbation_interval=5,  # Check every 5 epochs
    hyperparam_mutations={
        "lr": lambda: 10 ** np.random.uniform(-5, -2),  # Resample
        "dropout": lambda: np.random.uniform(0, 0.5),
    }
)

# Step 2: Run PBT
analysis = tune.run(
    train_model,
    config={
        "lr": tune.loguniform(1e-5, 1e-2),
        "batch_size": tune.choice([64, 128, 256]),
        "dropout": tune.uniform(0.0, 0.5),
    },
    scheduler=scheduler,
    num_samples=20,  # 20 parallel trials (population size)
    resources_per_trial={"gpu": 1},
    stop={"training_iteration": 20}  # Run for 20 epochs
)

# Result:
# - Started 20 trials (population)
# - Every 5 epochs: Replace bottom 25% with mutated copies of top 25%
# - All 20 trials run to completion (no waste)
# - Best trial found in 20 GPU-hours (vs 50 with ASHA)
```

**PBT evolution**:
```
Epoch 0: Start 20 trials with random hyperparameters
  Trial 1: {lr=0.001, dropout=0.1} → accuracy 0.75
  Trial 5: {lr=0.008, dropout=0.3} → accuracy 0.82 (best)
  Trial 20: {lr=0.0001, dropout=0.5} → accuracy 0.68 (worst)

Epoch 5: Replace bottom 5 trials
  Trial 20 (worst) ← Copy Trial 5 (best) + mutate
    New: {lr=0.009, dropout=0.25} (mutation of best)

Epoch 10: Population converges toward good hyperparameters
  Top 10 trials all have lr ≈ 0.008-0.01 (learned!)

Epoch 20: Best trial found
  {lr=0.0085, dropout=0.3, batch_size=256} → accuracy 0.85
```

---

## Combining Strategies: Bayesian + ASHA

**Best of both worlds**: Bayesian optimization for intelligent sampling + ASHA for early stopping.

```python
# Recommended configuration for most use cases
search_alg = OptunaSearch(
    metric="val_accuracy",
    mode="max"
)

scheduler = ASHAScheduler(
    metric="val_accuracy",
    mode="max",
    max_t=20,
    grace_period=5,
    reduction_factor=3
)

analysis = tune.run(
    train_model,
    config=search_space,
    search_alg=search_alg,  # Intelligent sampling
    scheduler=scheduler,     # Early stopping
    num_samples=100,  # Start many trials
    resources_per_trial={"gpu": 1}
)

# Result:
# - Bayesian optimization focuses on promising regions
# - ASHA stops bad trials early
# - Best hyperparameters found in ~15 full trials equivalent
# - vs Grid search: 1,000+ trials needed
# - vs Random search: 200 trials needed
# - 67-100× speedup!
```

---

## Practical Considerations

### Search Space Design

```python
# ❌ BAD: Linear scale for learning rate
"lr": tune.uniform(0.00001, 0.01)  # Mostly samples near 0.01

# ✅ GOOD: Log scale for learning rate
"lr": tune.loguniform(1e-5, 1e-2)  # Samples evenly on log scale

# ❌ BAD: Too many hyperparameters (search space explosion)
search_space = {
    "lr": tune.loguniform(1e-5, 1e-2),
    "batch_size": tune.choice([32, 64, 128, 256]),
    "dropout": tune.uniform(0, 0.5),
    "l2_reg": tune.loguniform(1e-6, 1e-2),
    "num_layers": tune.randint(2, 10),
    "layer_width": tune.choice([64, 128, 256, 512]),
    "optimizer": tune.choice(["adam", "sgd", "rmsprop"]),
    "activation": tune.choice(["relu", "tanh", "gelu"])
}
# 4 × 4 × 10 × 10 × 8 × 4 × 3 × 3 = 460,800 combinations!

# ✅ GOOD: Focus on high-impact hyperparameters
search_space = {
    "lr": tune.loguniform(1e-5, 1e-2),  # High impact
    "batch_size": tune.choice([64, 128, 256]),  # High impact
    "dropout": tune.uniform(0, 0.5),  # Medium impact
    # Fix others: num_layers=3, optimizer="adam", activation="relu"
}
# 10 × 3 × 10 = 300 combinations (manageable)
```

### Parallel Trials

```python
# Exploit parallelism with multiple GPUs
analysis = tune.run(
    train_model,
    config=search_space,
    num_samples=100,
    resources_per_trial={"gpu": 1},
    # If you have 10 GPUs, run 10 trials in parallel
    max_concurrent_trials=10
)

# Time: 100 trials / 10 parallel = 10 batches
#   Each batch: ~4 hours (with early stopping)
#   Total: ~40 hours wall time (vs 400 hours sequential)
```

### Tracking Experiments

```python
# Use MLflow or Weights & Biases integration
from ray.tune.integration.mlflow import mlflow_mixin

@mlflow_mixin
def train_model_with_logging(config):
    import mlflow

    model = build_model(config)

    for epoch in range(config["num_epochs"]):
        train_loss = train_one_epoch(model, config["batch_size"])
        val_accuracy = evaluate(model, val_loader)

        # Log to MLflow
        mlflow.log_metric("val_accuracy", val_accuracy, step=epoch)
        mlflow.log_metric("train_loss", train_loss, step=epoch)

        # Report to Ray Tune
        tune.report(val_accuracy=val_accuracy)

# All trials logged to MLflow for later analysis
```

---

## Company X Case Study

**Problem**: Recommendation model accuracy 0.82, target 0.85.

**Approach**:
```python
# Search space
search_space = {
    "lr": tune.loguniform(1e-5, 1e-2),
    "batch_size": tune.choice([128, 256, 512, 1024]),
    "dropout": tune.uniform(0, 0.5),
    "weight_decay": tune.loguniform(1e-6, 1e-3),
    "num_layers": tune.choice([2, 3, 4]),
}

# Strategy: Bayesian optimization + ASHA
# Budget: 100 trials, 10 GPUs, max 2 days
```

**Results**:
```
Grid search estimate (exhaustive):
- 10 × 4 × 10 × 10 × 3 = 12,000 combinations
- Time: 12,000 trials × 20 epochs × 4 hours = 960,000 GPU-hours
- Cost: 960,000 hours × $1/GPU-hour = $960K
- Impractical!

Bayesian + ASHA (actual):
- Started: 100 trials
- Stopped early: 85 trials (after 5-10 epochs)
- Completed: 15 trials (20 epochs)
- Equivalent: ~40 full trials
- Time: 40 trials × 20 epochs × 4 hours = 3,200 GPU-hours
- Time (parallel): 3,200 hours / 10 GPUs = 320 hours = 13 days wall time
- Cost: 3,200 hours × $1/GPU-hour = $3.2K
- Found: {lr=0.0035, batch_size=512, dropout=0.35, weight_decay=0.0002, num_layers=3}
- Accuracy: 0.82 → 0.85 (+3%!)

ROI: $3.2K investment → 3% accuracy gain → +$500K/year revenue (better recs)
```

---

## Principal-Level Perspective

At organizational scale, hyperparameter tuning becomes an infrastructure and expertise problem. Do teams run local tuning (inefficient GPU usage) or adopt centralized tuning platform?

**Real example - Company X (25 ML teams, 100 models/year)**:

**Before centralization**:
- Each team runs tuning on local GPUs (inefficient, idle time)
- Inconsistent: 40% teams use grid search (expensive), 60% use manual tuning (suboptimal)
- Cost: 100 models × 200 GPU-hours × $1/hour = $20K/year compute
- Opportunity cost: Suboptimal hyperparameters → 100 models × $50K/year = $5M/year (accuracy loss)

**After centralized tuning platform**:
- 2-person team builds shared Ray Tune cluster ($400K/year)
- Standardized: Bayesian + ASHA for all teams (best practice)
- Shared GPU pool: 50 GPUs, 80% utilization (vs 30% per-team)
- Cost: $400K platform + $15K/year compute (efficient usage) = $415K/year
- Results: Optimal hyperparameters → accuracy gains → +$3M/year revenue

**ROI**: ($20K + $5M) - ($415K + $0) = $4.6M/year savings (lost opportunity cost)

**When to centralize**: >10 teams. Platform provides:
1. Shared GPU cluster (80% utilization vs 30% per-team)
2. Ray Tune / Optuna setup (teams don't configure)
3. Best practices templates (Bayesian + ASHA)
4. Experiment tracking (MLflow, W&B integration)

**Alternative**: Use managed services (AWS SageMaker Hyperparameter Tuning, Google Vertex AI). Cost: $50K-100K/year vs $400K/year build. Decision: Buy if <20 models/year, build if >50 models/year.

---

## Related Notes

1. [[../06-serving/inference-runtime-optimization|Inference Optimization]] - Deploy tuned model efficiently
2. [[model-compression-techniques|Model Compression]] - Tune compression hyperparameters
3. [[../09-benchmarking/load-testing|Load Testing]] - Test tuned model at scale
4. [[mixed-precision-training|Mixed Precision Training]] - Tune with FP16 for speed
5. [[../05-evaluation/offline-vs-online-metrics|Offline vs Online Metrics]] - Online validation of tuned model

---

## Key Takeaways

1. **Bayesian optimization + ASHA is default**: 67-100× faster than grid search, better than random search
2. **Focus search space on high-impact hyperparameters**: Learning rate, batch size, dropout (not all 20 parameters)
3. **Use log scale for learning rate**: `tune.loguniform(1e-5, 1e-2)` not `tune.uniform(0.00001, 0.01)`
4. **Early stopping saves 60-80% compute**: ASHA stops bad trials after 5 epochs vs running 20 epochs
5. **Parallel trials exploit GPU clusters**: 10 GPUs → 10× wall time speedup (40 hours vs 400 hours)

**Staff principle**: Hyperparameter tuning with Bayesian optimization + early stopping (ASHA) finds optimal config in ~15-40 full trials equivalent vs 200-1,000 trials for random/grid search (67-100× speedup). Key techniques: (1) Intelligent sampling (Bayesian learns from trials, focuses on promising regions), (2) Early stopping (ASHA stops bad trials after 5 epochs, saves 60-80% compute), (3) Log scale for learning rate (samples evenly across magnitudes). Focus search space on high-impact hyperparameters (lr, batch size, dropout)—too many parameters causes exponential explosion. Budget 10-20% of training compute for tuning to achieve 3-10% accuracy gains.

**Principal principle**: At scale (>10 teams), centralized tuning platform with shared GPU cluster saves $4.6M/year vs per-team local tuning. Shared infrastructure achieves 80% GPU utilization (vs 30% per-team idle time), standardizes best practices (Bayesian + ASHA vs inefficient grid search), and captures $5M/year in accuracy improvements (optimal hyperparameters). Platform cost ($400K/year) << opportunity cost of suboptimal models. Build vs buy: Managed services (SageMaker, Vertex AI) cost $50K-100K/year for <20 models/year, build platform at >50 models/year for customization + ROI.

---

← [[../04-training/README|Back to Training]]
