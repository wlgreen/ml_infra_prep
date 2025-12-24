# Model Comparability Challenges
## Why "Model B is 2% Better" Might Be Wrong

**The problem**: Model A scores 85% AUC, Model B scores 87% AUC on the same test set. You deploy Model B. It performs worse than Model A in production.

**Why this happens**: Models weren't compared fairly. Different training data, different preprocessing, different evaluation splits, different feature versions—dozens of confounds that invalidate the comparison.

**Staff-level insight**: Fair model comparison requires controlling for everything except the model architecture/hyperparameters you're actually testing. Most teams don't do this rigorously.

---

## Common Comparability Failures

### Failure 1: Training/Test Set Leakage

**Scenario**: Comparing models trained at different times

```
Model A (January):
  - Trained on data: Jan 1 - Jan 20
  - Tested on: Jan 21-31

Model B (February):
  - Trained on data: Jan 1 - Feb 20
  - Tested on: Jan 21-31  ← Same test set as Model A

Result: Model B has seen the future (data from Jan 21-31 is "past" by Feb)
```

**Problem**: Model B's training data partially overlaps or is temporally closer to test set
- Data leakage if there's time-series correlation
- Model B appears better but it's just seeing more recent patterns

**Fix**: Use consistent train/test splits

```
Fair comparison:
Model A:
  - Train: Jan 1-20
  - Test: Jan 21-31

Model B:
  - Train: Jan 1-20 (SAME as Model A)
  - Test: Jan 21-31 (SAME as Model A)

Now differences are due to model, not data
```

### Failure 2: Data Recency and Quality Drift

**Scenario**: Models trained on data from different time periods

```
Model A: Trained on data from Q1 2023
Model B: Trained on data from Q4 2023

Both tested on: Q4 2023 test set
```

**Problem**: Model B has data from same period as test set, Model A doesn't
- User behavior may have changed (Q1 → Q4)
- Product changes (new features, content)
- Seasonal effects (holiday shopping in Q4)

**Why Model B looks better**: It's trained on more recent data, not because the architecture is better

**Fix**: Ensure temporal consistency

```
Fair comparison (testing if new architecture helps):

Model A (baseline architecture):
  - Train: Q3 2023
  - Test: Q4 2023

Model B (new architecture):
  - Train: Q3 2023 (SAME training period)
  - Test: Q4 2023

Now we're testing: Does new architecture improve on same data?
```

### Failure 3: Different Feature Sets

**Scenario**: Models use different features

```
Model A: Uses features v1 (50 features)
Model B: Uses features v2 (75 features, including 25 new features from v1)

Model B scores 5% better
```

**Question**: Is Model B better because of:
1. The model architecture/hyperparameters?
2. The 25 new features?
3. Interaction between architecture and features?

**Problem**: Can't tell what caused the improvement

**Fix**: Ablation testing

```
Test 1: Model A + features v1 (baseline)
Test 2: Model A + features v2 (isolate feature impact)
Test 3: Model B + features v1 (isolate architecture impact)
Test 4: Model B + features v2 (combined effect)

Now you can measure:
  - Feature improvement: Test 2 - Test 1
  - Architecture improvement: Test 3 - Test 1
  - Interaction effect: Test 4 - (Test 2 + Test 3 - Test 1)
```

### Failure 4: Different Preprocessing or Data Cleaning

**Scenario**: Teams independently preprocess data

```
Model A preprocessing:
  - Missing values: Drop rows
  - Outliers: Winsorize at 99th percentile
  - Text: Lowercase, remove punctuation

Model B preprocessing:
  - Missing values: Impute with median
  - Outliers: Drop values > 3 std dev
  - Text: Lowercase, lemmatize

Model B scores better
```

**Problem**: Differences might be due to preprocessing, not model

**Example**: Model B imputes missing values → sees more training data → better coverage
**Example**: Model A drops outliers → cleaner data → better calibration

**Fix**: Use identical preprocessing pipeline

```python
# Shared preprocessing pipeline
def preprocess(data):
    data = handle_missing_values(data)  # Same for both models
    data = handle_outliers(data)        # Same for both models
    data = clean_text(data)             # Same for both models
    return data

train_data = preprocess(raw_train_data)

model_a = train_model_a(train_data)
model_b = train_model_b(train_data)
```

### Failure 5: Evaluation Metric Mismatch

**Scenario**: Different metrics favor different models

```
Model A optimized for: Precision
Model B optimized for: Recall

Evaluation metric: F1 score

Result: Model B wins (F1 weights recall and precision equally)
```

**But**: If you evaluate on precision, Model A wins
**And**: If you evaluate on AUC, results might differ again

**Problem**: No single "best" model—depends on metric choice

**Fix**: Evaluate on the metric that matches business goals

```
Business goal: Minimize false positives (precision critical)
  → Use precision as primary metric
  → Model A likely better

Business goal: Minimize missed cases (recall critical)
  → Use recall as primary metric
  → Model B likely better

Business goal: Balance both
  → Use F1 or precision-recall curve
```

---

## Ensuring Fair Comparisons

### Checklist for Model Comparison

**Data**:
- [ ] Identical training sets (same time period, same examples)
- [ ] Identical test sets (same holdout split or same temporal period)
- [ ] Identical preprocessing (missing values, outliers, normalization)
- [ ] Identical feature engineering (same feature versions)

**Training**:
- [ ] Identical train/validation split (for hyperparameter tuning)
- [ ] Comparable hyperparameter search effort (don't over-tune one model)
- [ ] Same random seeds for reproducibility (if stochastic)

**Evaluation**:
- [ ] Identical metrics
- [ ] Identical evaluation code (same implementation)
- [ ] Statistical significance testing (is difference real or noise?)

**Infrastructure**:
- [ ] Same hardware (CPU vs GPU can affect results via numerical precision)
- [ ] Same software versions (framework updates can change behavior)
- [ ] Same inference settings (batch size, quantization)

### Reproducibility Requirements

**Minimum for reproducibility**:

```yaml
Model Experiment Config:
  model_id: "model_b_v2"
  architecture: "transformer_encoder"
  hyperparameters:
    learning_rate: 0.001
    batch_size: 256
    layers: 12
    hidden_dim: 768

  data:
    train_start: "2023-10-01"
    train_end: "2023-10-31"
    test_start: "2023-11-01"
    test_end: "2023-11-07"
    preprocessing_version: "v3.2"
    feature_version: "v5.1"

  training:
    framework: "pytorch==2.0.1"
    random_seed: 42
    num_epochs: 10
    early_stopping: true

  evaluation:
    metrics: ["auc", "precision@k=10", "ndcg@k=10"]
    test_split: "holdout_temporal"

  environment:
    hardware: "V100 GPU x 4"
    os: "Ubuntu 20.04"
```

**Why this matters**:
- 6 months later, you can re-run the exact same experiment
- Someone else can verify your results
- You can debug if production results differ

---

## Handling Unavoidable Differences

### Scenario: Comparing Models Trained at Different Times

**Real-world situation**: You want to compare new model (trained today) with baseline model (trained 6 months ago)

**Problem**: Can't use same training data (baseline used old data)

**Solution: Retrain baseline on current data**

```
Baseline model (retrained):
  - Architecture: Same as 6 months ago
  - Training data: Current data (last 30 days)

New model:
  - Architecture: New architecture
  - Training data: Current data (last 30 days)

Fair comparison: Does new architecture beat baseline on current data?
```

**Cost**: Retraining baseline takes time/compute
**Benefit**: Valid comparison

### Scenario: Different Feature Sets (Intentional)

**Real-world situation**: New model uses features that weren't available when baseline was trained

**Problem**: Can't give old model new features (it wasn't designed for them)

**Solution: Document the confound, test incrementally**

```
Test 1: Baseline + old features vs New model + old features
  → Measures: Architecture improvement

Test 2: New model + old features vs New model + new features
  → Measures: Feature improvement

Combined: Baseline + old features vs New model + new features
  → Measures: Total system improvement
```

**Report**:
```
Total improvement: +8%
  - Architecture contributes: +3%
  - New features contribute: +4%
  - Interaction: +1%
```

---

## Statistical Significance

### Problem: Noise vs Real Improvement

**Example**:
```
Model A: 85.2% accuracy
Model B: 86.1% accuracy

Difference: +0.9%

Is this real or just random variance?
```

### Solution: Hypothesis Testing

**Approach 1: Bootstrap Confidence Intervals**

```python
import numpy as np

def bootstrap_metric(predictions, labels, metric_fn, n_bootstrap=10000):
    """
    Compute confidence interval for a metric via bootstrapping
    """
    n = len(predictions)
    metrics = []

    for _ in range(n_bootstrap):
        # Sample with replacement
        indices = np.random.choice(n, size=n, replace=True)
        sample_preds = predictions[indices]
        sample_labels = labels[indices]
        metrics.append(metric_fn(sample_preds, sample_labels))

    return np.percentile(metrics, [2.5, 97.5])  # 95% CI

# Example
model_a_ci = bootstrap_metric(model_a_preds, labels, accuracy)
model_b_ci = bootstrap_metric(model_b_preds, labels, accuracy)

print(f"Model A: 85.2% (CI: {model_a_ci[0]:.1f}% - {model_a_ci[1]:.1f}%)")
print(f"Model B: 86.1% (CI: {model_b_ci[0]:.1f}% - {model_b_ci[1]:.1f}%)")

# If CIs don't overlap, difference is likely real
# If CIs overlap significantly, difference might be noise
```

**Approach 2: Paired T-Test**

```python
from scipy import stats

# Compare models on same examples (paired comparison)
model_a_correct = (model_a_preds == labels).astype(int)
model_b_correct = (model_b_preds == labels).astype(int)

t_stat, p_value = stats.ttest_rel(model_b_correct, model_a_correct)

if p_value < 0.05:
    print(f"Model B is significantly better (p={p_value:.4f})")
else:
    print(f"Difference not statistically significant (p={p_value:.4f})")
```

**Interpretation**:
- p < 0.01: Very strong evidence of difference (99% confidence)
- p < 0.05: Strong evidence (95% confidence)
- p >= 0.05: Weak evidence (might be noise)

---

## Interview Deep-Dive Questions

### Q: "You're comparing two recommendation models. Model A gets 82% precision, Model B gets 85% precision. Which do you deploy?"

**Weak answer**: "Model B, it has higher precision."

**Strong answer**:
> "I'd need to verify the comparison is fair before deciding. Questions:
>
> **1. Data comparability**:
> - Were they trained on the same data (same time period, same preprocessing)?
> - Were they tested on the same holdout set?
> - If not, Model B might just have fresher training data or easier test examples.
>
> **2. Feature consistency**:
> - Do they use the same features? If Model B uses 20 additional features, the improvement might be from features, not the model architecture.
> - Are feature versions identical? Stale features in Model A could explain the gap.
>
> **3. Statistical significance**:
> - Is 3% difference significant? With 10K test examples, 95% CI is roughly ±0.5%, so 3% is likely real (p < 0.01).
> - With 1K test examples, 95% CI is ±1.5%, so 3% might be noise (p > 0.05).
> - I'd run bootstrap or t-test to confirm.
>
> **4. Other metrics**:
> - What about recall, F1, latency, compute cost? Model B might have higher precision but lower recall (bad for recommendation recall).
> - What about business metrics? 85% precision might optimize for clicks but hurt engagement.
>
> **5. Production factors**:
> - Can Model B run within latency SLA? Higher precision might require more complex model → higher latency.
> - Does Model B use features that aren't production-ready yet?
>
> **Decision**:
> - If fair comparison (same data, same features), statistically significant (p < 0.01), no latency issues, and other metrics look good → Deploy Model B via canary test.
> - If unfair comparison → Retrain Model A on same data as Model B and re-evaluate.
> - If not statistically significant → Not confident enough to deploy, need more data or longer A/B test."

---

## Key Takeaways

1. **Control for confounds**: Identical data, preprocessing, features, and evaluation are prerequisites for fair comparison
2. **Temporal consistency**: Models trained at different times aren't comparable without retraining on common data
3. **Ablation testing**: When comparing models with different features, isolate architecture vs feature impact
4. **Statistical rigor**: Always test if differences are significant (bootstrap, t-tests, confidence intervals)
5. **Document everything**: Reproducibility requires versioning data, code, hyperparameters, and infrastructure

**Staff-level principle**: Model comparison is a controlled experiment. If you wouldn't accept the experimental design in a scientific paper, don't accept it in production ML decisions.
