# Debugging Production ML Issues
#reliability #debugging #incidents #root-cause-analysis

← [[../10-reliability/README|Back to Reliability]]

---

## What This Covers

ML issues require systematic debugging because failures are multi-layered (system → data → model) and non-obvious (no stack trace, gradual degradation). This covers a 6-step debugging framework, timeline correlation techniques, and a worked example of debugging a 10% CTR drop. The key is being systematic, not jumping to conclusions.

**Why it matters**: Company X engineer spent 2 days debugging "model issue" before discovering root cause was upstream data pipeline failure (item_price field broken). Systematic approach would have found it in 2 hours.

**When to apply**: Every production incident. Budget 30-40% of incident time on information gathering, not immediate fixes.

---

## Staff-Level Considerations

### The 6-Step Systematic Debugging Framework

```
Step 1: Quantify Symptoms
  → What metric changed? By how much? When? Which users?

Step 2: Check System Health
  → Is infrastructure working? Errors? Latency? Availability?

Step 3: Check Data Quality
  → Feature null rates, distributions, schema changes?

Step 4: Check Model Performance
  → Online metrics vs baseline? Which segments affected?

Step 5: Timeline Correlation
  → What changed when symptoms started? Deployments? Config changes?

Step 6: Root Cause Hypothesis
  → Test hypotheses systematically until you find the cause
```

**Core insight**: Most engineers skip Step 1 (quantification) and Step 5 (timeline correlation), jumping straight to "must be the model." Result: Waste days investigating wrong layer.

---

## Step 1: Quantify Symptoms

**Don't accept vague reports**. User says "recommendations are bad" → quantify.

```python
def quantify_symptoms(user_report):
    """Convert vague report to specific metrics"""

    questions_to_answer = [
        "Which metric degraded? (CTR, conversion, engagement, revenue)",
        "By how much? (5% drop vs 50% drop → different urgency)",
        "When did it start? (gradual over weeks vs sudden overnight)",
        "Which users affected? (all users, specific country/device, power users)",
        "Which items affected? (all items, specific categories)"
    ]

    # Example quantification:
    symptoms = {
        "metric": "CTR (click-through rate)",
        "magnitude": "-10% (2.5% → 2.25%)",
        "timing": "Started 2024-01-15 00:00 (sudden overnight drop)",
        "affected_users": "All users (not specific to geography/device)",
        "affected_items": "Price-heavy categories (electronics, appliances)",
    }

    return symptoms
```

**Example**:
```
Vague: "Recommendations seem bad"

Quantified:
- Metric: CTR dropped from 2.5% → 2.25% (10% relative drop)
- Timing: Started 2024-01-15 00:00 AM (sudden)
- Scope: All users, but only electronics/appliances categories
- Duration: Ongoing for 3 days

This immediately suggests: Data issue with price-sensitive categories (not model staleness)
```

---

## Step 2: Check System Health

**Rule out infrastructure failures first** (easiest to check).

```python
def check_system_health():
    """Verify infrastructure is working"""

    health_checks = {}

    # Check 1: Error rate
    error_rate = get_error_rate(last_hours=24)
    health_checks["error_rate"] = {
        "value": error_rate,
        "threshold": 0.001,  # 0.1%
        "status": "OK" if error_rate < 0.001 else "DEGRADED"
    }

    if error_rate > 0.01:  # >1%
        return {
            "root_cause": "System errors (not ML issue)",
            "action": "Check error logs, recent deployments"
        }

    # Check 2: Latency p99
    latency_p99 = get_latency_p99(last_hours=24)
    health_checks["latency_p99"] = {
        "value": latency_p99,
        "threshold": 150,  # ms
        "status": "OK" if latency_p99 < 150 else "SLOW"
    }

    if latency_p99 > 500:  # >500ms
        return {
            "root_cause": "Latency timeouts (users leaving before seeing recs)",
            "action": "Check feature store latency, model inference time"
        }

    # Check 3: Feature store availability
    feature_store_health = check_feature_store_health()
    health_checks["feature_store"] = feature_store_health

    if feature_store_health["status"] != "OK":
        return {
            "root_cause": "Feature store degraded/unavailable",
            "action": "Check feature store logs, database connection"
        }

    # Check 4: QPS (traffic volume)
    current_qps = get_current_qps()
    baseline_qps = get_baseline_qps()
    qps_change = (current_qps - baseline_qps) / baseline_qps

    health_checks["qps"] = {
        "current": current_qps,
        "baseline": baseline_qps,
        "change": f"{qps_change:+.1%}"
    }

    if abs(qps_change) > 0.50:  # ±50% traffic change
        return {
            "root_cause": "Unusual traffic pattern",
            "action": "Check for bot traffic, traffic source changes"
        }

    return {
        "root_cause": None,  # System health OK
        "health_checks": health_checks
    }
```

---

## Step 3: Check Data Quality

**Most ML issues are data issues**, not model issues.

```python
def check_data_quality():
    """Compare current data to baseline"""

    current_data = get_recent_serving_data(hours=24)
    baseline_data = get_baseline_data()  # From training time

    issues = []

    for feature_name in get_critical_features():
        # Check 1: Null rate increase
        current_null_rate = current_data[feature_name].isnull().mean()
        baseline_null_rate = baseline_data[feature_name].isnull().mean()

        if current_null_rate > baseline_null_rate * 3:  # 3× increase
            issues.append({
                "type": "null_rate_spike",
                "feature": feature_name,
                "current": f"{current_null_rate:.2%}",
                "baseline": f"{baseline_null_rate:.2%}",
                "likely_cause": "Upstream data pipeline failure",
                "action": "Check data source, validate pipeline"
            })

        # Check 2: Distribution shift
        if not current_data[feature_name].isnull().all():
            kl_div = compute_kl_divergence(
                current_data[feature_name].dropna(),
                baseline_data[feature_name]
            )

            if kl_div > 0.10:  # Significant shift
                issues.append({
                    "type": "distribution_shift",
                    "feature": feature_name,
                    "kl_divergence": f"{kl_div:.3f}",
                    "likely_cause": "New traffic source, upstream schema change",
                    "action": "Investigate traffic sources, compare feature values manually"
                })

        # Check 3: Out-of-range values
        if len(current_data[feature_name].dropna()) > 0:
            current_min = current_data[feature_name].min()
            current_max = current_data[feature_name].max()
            baseline_min = baseline_data[feature_name].min()
            baseline_max = baseline_data[feature_name].max()

            if current_min < baseline_min * 0.5 or current_max > baseline_max * 2:
                issues.append({
                    "type": "out_of_range",
                    "feature": feature_name,
                    "current_range": f"[{current_min:.2f}, {current_max:.2f}]",
                    "baseline_range": f"[{baseline_min:.2f}, {baseline_max:.2f}]",
                    "action": "Validate data source, check for outliers/bugs"
                })

    return issues
```

---

## Step 4: Check Model Performance

**Narrow down which segments are affected**.

```python
def check_model_performance():
    """Segment analysis to find where performance degraded"""

    current_ctr = get_online_ctr(days=7)
    baseline_ctr = get_baseline_ctr()

    overall_change = (current_ctr - baseline_ctr) / baseline_ctr

    segments = {
        "by_user_segment": {},
        "by_item_category": {},
        "by_geography": {},
        "by_device": {},
    }

    # Segment 1: By user type
    for user_type in ["new_users", "returning_users", "power_users"]:
        segment_ctr = get_ctr_by_segment(user_type=user_type, days=7)
        baseline_segment_ctr = get_baseline_ctr_by_segment(user_type=user_type)
        change = (segment_ctr - baseline_segment_ctr) / baseline_segment_ctr

        segments["by_user_segment"][user_type] = {
            "current_ctr": segment_ctr,
            "baseline_ctr": baseline_segment_ctr,
            "change": f"{change:+.1%}"
        }

    # Segment 2: By item category
    for category in get_top_categories():
        segment_ctr = get_ctr_by_segment(item_category=category, days=7)
        baseline_segment_ctr = get_baseline_ctr_by_segment(item_category=category)
        change = (segment_ctr - baseline_segment_ctr) / baseline_segment_ctr

        segments["by_item_category"][category] = {
            "current_ctr": segment_ctr,
            "baseline_ctr": baseline_segment_ctr,
            "change": f"{change:+.1%}"
        }

    # Find segments with biggest drops
    biggest_drops = []
    for category, metrics in segments["by_item_category"].items():
        change_pct = float(metrics["change"].strip('%'))
        if change_pct < -5:  # >5% drop
            biggest_drops.append({
                "segment": category,
                "change": metrics["change"]
            })

    return {
        "overall_change": f"{overall_change:+.1%}",
        "segments": segments,
        "biggest_drops": biggest_drops
    }
```

**Example output**:
```
Overall CTR change: -10%

Segment analysis:
- Electronics: -25% ❌ (worst)
- Appliances: -20% ❌
- Books: -2% ✅ (minimal)
- Clothing: +1% ✅ (no impact)

Conclusion: Issue specific to price-heavy categories → likely item_price feature issue
```

---

## Step 5: Timeline Correlation

**Find what changed when symptoms started**.

```python
def correlate_timeline(symptom_start_time):
    """Find changes around symptom start time"""

    # Window: ±6 hours around symptom start
    window_start = symptom_start_time - timedelta(hours=6)
    window_end = symptom_start_time + timedelta(hours=6)

    changes = []

    # Check 1: Model deployments
    model_deployments = get_deployments(
        service="model_serving",
        start=window_start,
        end=window_end
    )
    for deployment in model_deployments:
        changes.append({
            "type": "model_deployment",
            "timestamp": deployment["timestamp"],
            "details": f"Model {deployment['model_id']} deployed",
            "likelihood": "high" if abs((deployment["timestamp"] - symptom_start_time).total_seconds()) < 3600 else "medium"
        })

    # Check 2: Feature pipeline updates
    pipeline_updates = get_deployments(
        service="feature_pipeline",
        start=window_start,
        end=window_end
    )
    for update in pipeline_updates:
        changes.append({
            "type": "feature_pipeline_update",
            "timestamp": update["timestamp"],
            "details": update["description"],
            "likelihood": "high"
        })

    # Check 3: Upstream data source changes
    data_source_changes = check_data_source_changes(
        start=window_start,
        end=window_end
    )
    for change in data_source_changes:
        changes.append({
            "type": "data_source_change",
            "timestamp": change["timestamp"],
            "details": change["description"],
            "likelihood": "high"
        })

    # Check 4: Config changes
    config_changes = get_config_changes(
        start=window_start,
        end=window_end
    )
    for change in config_changes:
        changes.append({
            "type": "config_change",
            "timestamp": change["timestamp"],
            "details": change["description"],
            "likelihood": "medium"
        })

    # Sort by likelihood and time proximity
    changes.sort(key=lambda x: (
        {"high": 0, "medium": 1, "low": 2}[x["likelihood"]],
        abs((x["timestamp"] - symptom_start_time).total_seconds())
    ))

    return changes
```

---

## Step 6: Root Cause Hypothesis Testing

**Test hypotheses systematically**.

```python
def test_hypothesis(hypothesis):
    """Test a specific root cause hypothesis"""

    if hypothesis["type"] == "data_quality":
        # Hypothesis: item_price feature has high null rate
        recent_data = get_recent_serving_data(hours=24)
        null_rate = recent_data["item_price"].isnull().mean()

        if null_rate > 0.10:  # >10% nulls
            # Validate: Check CTR for items with null price vs non-null
            null_price_ctr = get_ctr(item_price_is_null=True)
            non_null_price_ctr = get_ctr(item_price_is_null=False)

            return {
                "hypothesis": "High null rate in item_price feature",
                "validated": True,
                "evidence": {
                    "null_rate": f"{null_rate:.2%}",
                    "null_price_ctr": f"{null_price_ctr:.3%}",
                    "non_null_price_ctr": f"{non_null_price_ctr:.3%}",
                },
                "root_cause": "Upstream price feed broken on 2024-01-15 00:00"
            }

    elif hypothesis["type"] == "training_serving_skew":
        # Hypothesis: Features computed differently online vs offline
        # Run shadow evaluation
        skew_results = run_shadow_evaluation(sample_size=1000)

        skewed_features = [f for f in skew_results if f["rel_diff"] > 0.05]

        if len(skewed_features) > 0:
            return {
                "hypothesis": "Training-serving skew",
                "validated": True,
                "evidence": {
                    "skewed_features": skewed_features
                },
                "root_cause": "Feature computation bug in online serving"
            }

    elif hypothesis["type"] == "model_staleness":
        # Hypothesis: Model too old, behavior changed
        model_age_days = (datetime.now() - get_model_training_time()).days

        if model_age_days > 30:  # >30 days
            # Check: Did CTR drop correlate with behavior changes?
            # (e.g., seasonal event, new product launch)
            return {
                "hypothesis": "Model staleness",
                "validated": True,
                "evidence": {
                    "model_age_days": model_age_days,
                },
                "root_cause": "Model trained 30+ days ago, user behavior shifted"
            }

    return {
        "hypothesis": hypothesis["type"],
        "validated": False
    }
```

---

## Worked Example: Debugging 10% CTR Drop

**Scenario**: CTR dropped 10% overnight (2.5% → 2.25%)

### Step 1: Quantify
```
Symptom: CTR dropped 10%
Timing: 2024-01-15 00:00 AM (sudden overnight)
Scope: All users, all devices
Duration: Ongoing for 3 days (Jan 15-18)
```

### Step 2: System Health
```python
health = check_system_health()
# Result:
# - Error rate: 0.05% ✅ (normal)
# - Latency p99: 85ms ✅ (normal)
# - Feature store: OK ✅
# - QPS: 10.2k (baseline 10k) ✅

# Conclusion: System health OK (not infrastructure issue)
```

### Step 3: Data Quality
```python
data_issues = check_data_quality()
# Result:
# - item_price: Null rate 20% ❌ (baseline 0.5%)
# - user_age: Null rate 0.2% ✅
# - item_category: KL divergence 0.03 ✅

# Finding: item_price null rate spiked from 0.5% → 20%!
```

### Step 4: Model Performance (Segment Analysis)
```python
segments = check_model_performance()
# Result:
# - Electronics: CTR -25% ❌
# - Appliances: CTR -20% ❌
# - Books: CTR -2% ✅
# - Clothing: CTR +1% ✅

# Finding: Only price-heavy categories affected
```

### Step 5: Timeline Correlation
```python
changes = correlate_timeline(symptom_start_time="2024-01-15 00:00")
# Result:
# - 2024-01-14 23:30: Feature pipeline deployed
# - 2024-01-15 00:00: Upstream price feed updated ❌
# - 2024-01-15 02:00: Model v123 deployed

# Finding: Upstream price feed updated exactly when CTR dropped!
```

### Step 6: Root Cause Hypothesis
```
Hypothesis: Upstream price feed broken → item_price has 20% nulls → model performs poorly for items with null price

Validation:
- CTR for items with null price: 0.5% (terrible!)
- CTR for items with non-null price: 2.6% (normal)

ROOT CAUSE CONFIRMED: Upstream price feed broken on 2024-01-15 00:00
```

### Mitigation
```python
# Immediate (restore CTR now):
fill_null_prices_with_median()
# Result: CTR recovered to 2.4% (96% of baseline)

# Short-term (fix data source):
notify_data_platform_team()
# They fixed price feed on 2024-01-18

# Long-term (prevent recurrence):
add_data_quality_alert(
    feature="item_price",
    threshold_null_rate=0.01,  # Alert if >1% nulls
    severity="high"
)
```

**Time to resolution**:
- Systematic approach: 2 hours (30 min per step)
- Without framework: 2 days (wasted time investigating model staleness, training-serving skew)

---

## Principal-Level Perspective

At organizational scale, debugging efficiency becomes a training and tooling problem. Do teams learn debugging ad-hoc (inconsistent, slow) or adopt centralized incident management with standardized runbooks?

**Real example - Company X (40 ML engineers, 20 ML services)**:

**Before standardization**:
- No debugging framework (each engineer uses own approach)
- Avg time to root cause: 8 hours
- 30 critical incidents/year × 8 hours = 240 hours of engineering time
- Cost: 240 hours × $200/hour = $48K/year direct cost
- Opportunity cost: Delayed fixes → $500K/year revenue loss

**After centralized incident management**:
- Standardized 6-step debugging framework (training + runbooks)
- Incident commander rotation (2-week rotations, 20 engineers)
- Shared incident postmortems (knowledge base)
- Avg time to root cause: 2 hours (4× faster)
- 30 incidents/year × 2 hours = 60 hours
- Cost: 60 hours × $200/hour = $12K/year + $200K/year SRE team overhead = $212K/year
- Revenue loss: $100K/year (faster resolution)

**ROI**: ($48K + $500K) - ($212K + $100K) = $236K/year savings

**When to centralize**: >10 ML services. Centralized incident management provides:
1. Standardized debugging runbooks (6-step framework)
2. Incident commander rotation (distributed knowledge)
3. Postmortem database (learn from past incidents)
4. On-call playbooks (common issues + resolutions)

**Alternative**: Distributed on-call without standardization. Works for <10 services, but time-to-resolution 4× slower (costly at scale).

---

## Related Notes

1. [[ml-failure-modes|ML Failure Modes]] - What can go wrong (guides hypothesis generation)
2. [[monitoring-alerting|Monitoring & Alerting]] - How incidents are detected
3. [[slo-sli-design|SLI/SLO Design]] - Metrics to check during debugging
4. [[../03-features/training-serving-skew|Training-Serving Skew]] - Common root cause
5. [[../02-data-layer/data-quality-validation|Data Quality]] - Most common issue layer

---

## Key Takeaways

1. **Be systematic, don't guess**: 6-step framework (symptoms → system → data → model → timeline → hypothesis)
2. **Quantify first**: "Bad recs" → "CTR -10%, started Jan 15, electronics only"
3. **Most issues are data issues**: Check data quality before blaming model
4. **Timeline correlation is critical**: Find what changed when symptoms started
5. **Segment analysis narrows scope**: Which users/items affected reveals root cause layer
6. **Validate hypotheses with data**: Don't assume—test with metrics

**Staff principle**: ML debugging requires systematic approach because failures span multiple layers (system → data → model) and lack obvious signals (no stack trace). 6-step framework: (1) Quantify symptoms (which metric, how much, when, who), (2) Check system health (rule out infrastructure), (3) Check data quality (most common cause), (4) Segment analysis (narrow scope), (5) Timeline correlation (find what changed), (6) Test hypotheses (validate with data). Skipping steps wastes time—engineers who jump to "model issue" waste 2 days on wrong layer.

**Principal principle**: At scale (>10 services), centralized incident management with standardized runbooks reduces time-to-resolution 4× (8 hours → 2 hours). Systematic debugging is teachable—shared framework + postmortem database distributes knowledge across team. Cost: $212K/year (SRE team + training) saves $236K/year (faster resolution + reduced revenue loss). Alternative (ad-hoc debugging) works <10 services, inefficient at scale. Key decision: Centralize when incident volume high (>20/year) or complexity high (multi-layer ML systems).

---

← [[../10-reliability/README|Back to Reliability]]
