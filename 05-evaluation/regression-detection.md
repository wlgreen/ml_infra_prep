# Regression Detection Systems
## Catching Quality Degradation Before User Impact ⚡

**The problem**: Your model's CTR quietly drops from 3.2% to 2.8% over 2 weeks. By the time someone notices, you've lost $500K in revenue.

**Why this is hard**: ML metrics are noisy. Daily CTR variance is ±0.1%. How do you distinguish real degradation from noise?

**Staff-level insight**: Regression detection is a statistical problem (hypothesis testing) + operational problem (alert fatigue) + business problem (when to rollback).

---

## What is Regression Detection?

**Definition**: Automated monitoring that alerts when model quality degrades beyond acceptable thresholds.

**Not just monitoring**: Monitoring shows you *what* happened. Regression detection tells you *when to act*.

```
Monitoring: "CTR is 2.9% today (was 3.2% last week)"
Regression detection: "CTR drop is statistically significant (p=0.003),
                       exceeds -5% threshold, triggered automatic rollback"
```

---

## Why ML Metrics Degrade

### 1. Distribution Shift
**Example**: Model trained on summer data, deployed in winter
- User behavior changes (holiday shopping, weather-dependent patterns)
- Content distribution shifts (news topics, trending items)
- **Detection**: Monitor feature distributions, not just output metrics

### 2. Data Quality Issues
**Example**: Upstream pipeline bug causes 30% of features to be null
- Feature value drift (scaling changed, missing values)
- Label corruption (logging bug, definition change)
- **Detection**: Feature value statistics, null rate monitoring

### 3. Infrastructure Changes
**Example**: Feature cache TTL increased from 5min to 1hr
- Features are staler → predictions worse
- Latency SLA changed → timeouts → fallback to worse model
- **Detection**: Feature freshness metrics, timeout rate monitoring

### 4. Feedback Loops
**Example**: Recommendation model surfaces clickbait → users click but don't engage → next model trained on shallow clicks
- Model shifts user behavior
- New behavior creates worse training data
- **Detection**: Long-term trend monitoring, user satisfaction surveys

### 5. Model Staleness
**Example**: Model hasn't retrained in 6 months, world has changed
- New products not in training data
- User preferences evolved
- **Detection**: Time since last training, coverage of recent items

---

## Statistical Foundations

### Challenge: Noisy Metrics

**Example: CTR monitoring**

```
True CTR: 3.0%
Daily observed CTR with variance:
  Mon: 2.9%
  Tue: 3.2%
  Wed: 2.8%
  Thu: 3.1%
  Fri: 3.3%  ← Is this a real improvement or noise?
  Sat: 2.7%  ← Is this a real regression or weekend effect?
```

**Problem**: Can't use simple thresholds ("alert if CTR < 2.9%") because you'll get false positives every day.

### Solution 1: T-Test (Comparing Means)

**When to use**: Metric is approximately normal, comparing current period vs baseline period

**Example**:
```python
from scipy import stats

# Baseline: last 2 weeks before deployment
baseline_ctrs = [3.1%, 2.9%, 3.2%, 3.0%, ..., 3.1%]  # 14 days

# Current: 3 days since deployment
current_ctrs = [2.7%, 2.8%, 2.9%]  # 3 days

t_stat, p_value = stats.ttest_ind(current_ctrs, baseline_ctrs)

if p_value < 0.05 and mean(current_ctrs) < mean(baseline_ctrs):
    alert("CTR regression detected, p={:.3f}".format(p_value))
```

**Pros**: Simple, widely understood, works for most metrics
**Cons**: Assumes normality, sensitive to outliers, needs sufficient sample size

### Solution 2: Mann-Whitney U Test (Distribution Shift)

**When to use**: Metric is not normal, or you care about distribution changes not just mean

**Example**:
```python
# Detects if current distribution is shifted down
u_stat, p_value = stats.mannwhitneyu(
    baseline_ctrs,
    current_ctrs,
    alternative='greater'  # baseline > current
)

if p_value < 0.05:
    alert("CTR distribution shifted down, p={:.3f}".format(p_value))
```

**Pros**: Non-parametric, robust to outliers, detects distribution changes
**Cons**: Less powerful than t-test if data is actually normal

### Solution 3: Bootstrap Confidence Intervals

**When to use**: Small sample sizes, non-standard metrics

**Example**:
```python
def bootstrap_ci(data, n_bootstraps=10000, ci=95):
    """
    Compute confidence interval via bootstrapping
    """
    bootstrapped_means = []
    for _ in range(n_bootstraps):
        sample = np.random.choice(data, size=len(data), replace=True)
        bootstrapped_means.append(np.mean(sample))

    lower = np.percentile(bootstrapped_means, (100 - ci) / 2)
    upper = np.percentile(bootstrapped_means, 100 - (100 - ci) / 2)
    return lower, upper

baseline_ci = bootstrap_ci(baseline_ctrs)  # [2.9%, 3.3%]
current_mean = np.mean(current_ctrs)       # 2.8%

if current_mean < baseline_ci[0]:
    alert("CTR below baseline CI")
```

**Pros**: Works for any metric, no distributional assumptions
**Cons**: Computationally expensive, requires careful interpretation

---

## Setting Thresholds

### Absolute vs Relative Thresholds

**Absolute threshold**: "Alert if CTR < 2.8%"
- **Pro**: Simple, clear business impact
- **Con**: Doesn't scale with baseline (2.8% is fine if baseline is 2.5%, bad if baseline is 3.5%)

**Relative threshold**: "Alert if CTR drops >5% relative to baseline"
- **Pro**: Scales with baseline, consistent sensitivity
- **Con**: Small baselines lead to over-sensitivity (5% of 0.1% CTR = 0.005% absolute)

**Staff-level approach**: Use both

```python
def check_regression(current, baseline, abs_threshold, rel_threshold):
    """
    Alert if either threshold is violated
    """
    abs_drop = baseline - current
    rel_drop = abs_drop / baseline

    if abs_drop > abs_threshold or rel_drop > rel_threshold:
        return True, f"Absolute drop: {abs_drop:.3f}, Relative drop: {rel_drop:.1%}"
    return False, None

# Example: CTR regression
is_regression, message = check_regression(
    current=2.7%,
    baseline=3.0%,
    abs_threshold=0.2%,   # Don't care about <0.2% absolute drops
    rel_threshold=0.05    # Care about >5% relative drops
)
```

### Severity Levels

**Multi-tier thresholds** prevent alert fatigue:

```
Metric: CTR
Baseline: 3.0%

Severity levels:
  INFO:     -2% (2.94%) → Log, no alert
  WARNING:  -5% (2.85%) → Alert team, investigate
  CRITICAL: -10% (2.70%) → Page on-call, prepare rollback
  EMERGENCY: -15% (2.55%) → Automatic rollback
```

**How to set thresholds**:
1. Measure historical variance (std dev of metric)
2. Set WARNING at 2× std dev (95% confidence)
3. Set CRITICAL at 3× std dev (99% confidence)
4. Adjust based on business impact (revenue metrics get tighter thresholds)

---

## Handling Alert Fatigue

### Problem: False Positive Rate

**Example**: 20 metrics monitored, 5% false positive rate per metric
- Expected false positives per day: 20 × 0.05 = 1 alert/day
- Over time, team ignores alerts ("cry wolf effect")

### Solution 1: Multiple Hypothesis Correction

**Bonferroni correction**: Divide significance level by number of tests

```python
n_metrics = 20
significance_per_metric = 0.05 / n_metrics  # 0.0025

# Now only alert if p < 0.0025 instead of p < 0.05
# Reduces false positives from 1/day to 0.05/day
```

**Downside**: Reduces statistical power, may miss real regressions

### Solution 2: Composite Metrics

**Instead of** monitoring 20 metrics independently:
**Monitor** 1 composite score + drill down when triggered

```python
# Health score combines multiple metrics
health_score = (
    0.4 * ctr_zscore +
    0.3 * engagement_zscore +
    0.2 * revenue_zscore +
    0.1 * latency_zscore
)

if health_score < -2.0:  # 2 std devs below baseline
    alert("Model health degraded")
    report_individual_metrics()  # Show which metrics are bad
```

### Solution 3: Require Multiple Consecutive Violations

**Single day violation**: Might be noise
**3 consecutive days**: Likely real problem

```python
def consecutive_violations(metric_history, threshold, n_consecutive=3):
    """
    Alert only if threshold violated for n consecutive periods
    """
    violations = [m < threshold for m in metric_history[-n_consecutive:]]
    return all(violations)

# Example
ctr_last_3_days = [2.7%, 2.8%, 2.7%]
baseline = 3.0%
threshold = 2.85%

if consecutive_violations(ctr_last_3_days, threshold, n_consecutive=3):
    alert("CTR below threshold for 3 consecutive days")
```

---

## Rollback Decisions

### When to Rollback Automatically

**Criteria for automatic rollback**:
1. **Critical metrics**: Revenue, user safety, system availability
2. **Clear degradation**: >3 std devs from baseline, p < 0.001
3. **Rapid degradation**: Metrics drop sharply within hours/minutes

**Example policy**:
```
Auto-rollback if ANY of:
  - Revenue drops >20% for 2+ hours
  - Error rate >5% for 30+ minutes
  - p99 latency >2s for 1+ hour
  - CTR drops >15% for 6+ hours with p < 0.001
```

### When to Require Manual Review

**Criteria for manual review**:
1. **Moderate degradation**: 2-3 std devs, p < 0.05
2. **Trade-offs**: One metric improves, another degrades
3. **Expected behavior**: Seasonal effects, known experiments

**Example**:
```
Manual review if:
  - CTR drops 5-10% (statistically significant but moderate)
  - CTR down but engagement up (trade-off)
  - Weekend/holiday (expected variance)
```

---

## Implementation Patterns

### Pattern 1: Continuous Monitoring Pipeline

```
Production metrics (live traffic)
    ↓
Aggregated hourly/daily
    ↓
Statistical tests (t-test, Mann-Whitney, bootstrap)
    ↓
Threshold checks (absolute, relative, composite)
    ↓
Alert routing (INFO, WARNING, CRITICAL)
    ↓
Action (log, notify, rollback)
```

### Pattern 2: A/A Testing for Calibration

**Problem**: How do you know your regression detection is well-calibrated?

**Solution**: Run A/A tests (same model in control and treatment)
- Expected: No alerts (models are identical)
- Reality: False positive rate = alert rate in A/A tests

**Example**:
```
Run 20 A/A tests over 1 month
Alerts triggered: 1

False positive rate: 1/20 = 5%
→ Threshold calibration is good (matches target 5%)

If alerts triggered: 5
False positive rate: 5/20 = 25%
→ Thresholds too sensitive, increase p-value or require more consecutive violations
```

### Pattern 3: Regression Dashboards

**Essential elements**:
1. **Time series**: Metric over last 30 days with confidence bands
2. **Statistical tests**: Current p-values, test statistics
3. **Threshold status**: Distance from WARNING/CRITICAL thresholds
4. **Attribution**: Potential causes (deployment times, upstream changes)

---

## Interview Deep-Dive Questions

### Q: "Your model's precision dropped from 85% to 82% over one week. Do you rollback?"

**Weak answer**: "Yes, any drop in precision is bad."

**Strong answer**:
> "I'd investigate before deciding on rollback. Questions:
>
> 1. **Is the drop statistically significant?** Run t-test comparing this week vs baseline. If p > 0.05, might be noise. If p < 0.01, likely real.
>
> 2. **What's the absolute impact?** 85% → 82% is 3.5% relative drop. If this is a fraud detection system with 1M transactions/day and false positives cost $10 each, that's $35K/day impact. Strong case for rollback.
>
> 3. **Is it uniform or slice-specific?** Check if all user segments dropped equally or if it's concentrated. If new users dropped 85% → 70% but power users stayed 90%, that's a different decision (maybe rollback to protect growth).
>
> 4. **Did anything else change?** Check for: deployment timestamp (is drop correlated?), upstream data changes (feature distribution shift?), traffic composition (more bot traffic?), seasonal effects (weekend vs weekday).
>
> 5. **What about other metrics?** If precision dropped but recall improved 82% → 88%, there might be a trade-off worth accepting. Check business-level metrics (revenue, user satisfaction).
>
> **Decision framework**:
> - If p < 0.01, impact >$50K/day, no compensating metric improvements → Rollback immediately
> - If p < 0.05, moderate impact, investigate for 24 hours, rollback if continues
> - If p > 0.05, likely noise, monitor for another week
>
> I'd also set up automated regression detection going forward: t-test with p < 0.01, -5% relative threshold, 2 consecutive days, automatic page on-call."

---

## Key Takeaways

1. **Statistical rigor**: Use hypothesis tests (t-test, Mann-Whitney), don't rely on eyeballing metrics
2. **Multiple thresholds**: Combine absolute, relative, and statistical significance
3. **Manage alert fatigue**: Use composite metrics, multiple hypothesis correction, consecutive violations
4. **Automate critical rollbacks**: Revenue, safety, availability should trigger automatic rollback
5. **A/A testing**: Validate your regression detection via A/A tests to measure false positive rate

**Staff-level principle**: Regression detection is a balance between catching real problems quickly (minimize time-to-detect) and avoiding alert fatigue (minimize false positives). The right threshold depends on business impact, team capacity, and cost of false negatives vs false positives.
