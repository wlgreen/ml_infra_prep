# SLI/SLO Design for ML Systems
#reliability #slo #sli #metrics #availability

← [[../10-reliability/README|Back to Reliability]]

---

## What This Covers

SLIs (Service Level Indicators) define what you measure; SLOs (Service Level Objectives) define targets. For ML systems, traditional SLIs (availability, latency, error rate) are necessary but insufficient—you need ML-specific SLIs (model freshness, feature staleness, online metric performance) to catch silent failures. This covers how to design comprehensive SLIs/SLOs for ML systems and set appropriate targets based on service tier.

**Why it matters**: Company X had 99.9% availability SLO but users complained about "bad recommendations." System was up, but model was stale (30 days old). Missing ML-specific SLOs cost $2M in lost engagement.

**When to apply**: Define SLIs/SLOs before launch. Budget 10-15% of system capacity for SLO headroom (not 100% utilization).

---

## Staff-Level Considerations

### Traditional SLIs (Still Critical)

**1. Availability**
```
SLI Definition: % of requests that succeed (return 2xx response)
SLO Target: 99.9% of requests succeed over 30-day window
Measurement: success_count / total_requests

Example:
Month: 100M requests total
Failures: 50K (error 5xx, timeouts)
Availability: (100M - 50K) / 100M = 99.95% ✅ (meets 99.9% SLO)

Error budget: 100M × (1 - 0.999) = 100K failures allowed
Used: 50K failures (50% of budget remaining)
```

**2. Latency**
```
SLI Definition: p99 latency (99th percentile response time)
SLO Target: p99 latency < 150ms over 30-day window
Measurement: 99th percentile of all request latencies

Example:
Latencies (sorted): [10ms, 15ms, ..., 120ms (p99), 200ms (p99.9)]
p99 = 120ms ✅ (meets 150ms SLO)

Why p99, not average?
- Average hides outliers: avg=50ms but p99=500ms (bad UX for 1% users)
- p99 captures worst-case experience
```

**3. Error Rate**
```
SLI Definition: % of requests that return 5xx errors
SLO Target: <0.1% error rate over 7-day window
Measurement: error_count / total_requests

Example:
Week: 10M requests
Errors: 5K (5xx errors)
Error rate: 5K / 10M = 0.05% ✅ (meets 0.1% SLO)
```

**Implementation**:
```python
class TraditionalSLIMonitor:
    def __init__(self, slo_window_days=30):
        self.slo_window_days = slo_window_days

    def compute_availability(self):
        """Compute availability SLI"""
        window_start = datetime.now() - timedelta(days=self.slo_window_days)

        total_requests = count_requests(since=window_start)
        successful_requests = count_requests(since=window_start, status_code_2xx=True)

        availability = successful_requests / total_requests

        slo_target = 0.999  # 99.9%
        meets_slo = availability >= slo_target

        error_budget = total_requests * (1 - slo_target)
        error_budget_used = total_requests - successful_requests
        error_budget_remaining_pct = 1 - (error_budget_used / error_budget)

        return {
            "availability": availability,
            "meets_slo": meets_slo,
            "error_budget_remaining_pct": error_budget_remaining_pct,
        }

    def compute_latency_sli(self):
        """Compute latency SLI (p99)"""
        window_start = datetime.now() - timedelta(days=self.slo_window_days)

        latencies = get_request_latencies(since=window_start)
        p99_latency = np.percentile(latencies, 99)

        slo_target = 150  # ms
        meets_slo = p99_latency <= slo_target

        return {
            "p99_latency_ms": p99_latency,
            "meets_slo": meets_slo,
            "slo_target_ms": slo_target
        }
```

---

### ML-Specific SLIs (Critical for ML)

**4. Model Freshness**
```
SLI Definition: Time since model was last trained
SLO Target: Model trained within last 7 days
Measurement: now() - model_training_timestamp

Example:
Model trained: 2024-01-10
Current date: 2024-01-15
Model age: 5 days ✅ (meets 7-day SLO)

Why it matters:
- User behavior changes (new trends, seasonality)
- Stale model doesn't capture recent patterns
- Model age 7 days → 14 days: CTR drops 5%
- Model age 14 days → 30 days: CTR drops 15%
```

**5. Feature Freshness**
```
SLI Definition: Time since feature was last updated
SLO Target: Features updated within last 1 hour
Measurement: now() - feature_update_timestamp

Example:
Feature: user_last_purchase_time
Last update: 45 minutes ago ✅ (meets 1-hour SLO)

Why it matters:
- Stale features → bad predictions
- User bought item → feature shows "no recent purchase" → bad rec
- Real-time features (last click, current cart) need <5 min freshness
- Batch features (demographics) tolerate 24h staleness
```

**6. Online Metric Performance**
```
SLI Definition: CTR relative to baseline
SLO Target: CTR within 95% of baseline (no more than 5% drop)
Measurement: current_ctr / baseline_ctr

Example:
Baseline CTR (30-day avg): 2.5%
Current CTR (7-day avg): 2.4%
Relative performance: 2.4% / 2.5% = 96% ✅ (meets 95% SLO)

If current CTR drops to 2.3%:
Relative performance: 2.3% / 2.5% = 92% ❌ (violates 95% SLO)
→ Alert: "Model performance degraded"
```

**7. Prediction Quality (Calibration)**
```
SLI Definition: Calibration error (predicted probability vs observed rate)
SLO Target: Calibration error < 5%
Measurement: |predicted_prob - observed_rate|

Example:
Model predicts: 10% click probability
Observed rate: 11% actual clicks
Calibration error: |10% - 11%| = 1% ✅ (meets 5% SLO)

Why it matters:
- Poor calibration → bad ranking decisions
- Predicted 10%, observed 30% → model underestimates (ranks too low)
- Predicted 20%, observed 5% → model overestimates (ranks too high)
```

**8. Data Quality**
```
SLI Definition: % of features with null values
SLO Target: <1% null rate for critical features
Measurement: null_count / total_count per feature

Example:
Feature: item_price
Null rate: 0.5% ✅ (meets 1% SLO)

If null rate jumps to 15%:
Null rate: 15% ❌ (violates 1% SLO)
→ Alert: "Data quality degradation"
→ Mitigation: Pause training, investigate data pipeline
```

**Implementation**:
```python
class MLSpecificSLIMonitor:
    def compute_model_freshness(self):
        """Check model age"""
        model_training_time = get_current_model_training_time()
        model_age_hours = (datetime.now() - model_training_time).total_seconds() / 3600

        slo_target_hours = 7 * 24  # 7 days
        meets_slo = model_age_hours <= slo_target_hours

        if not meets_slo:
            alert(
                severity="medium",
                message=f"Model stale: {model_age_hours/24:.1f} days old (SLO: {slo_target_hours/24} days)"
            )

        return {
            "model_age_hours": model_age_hours,
            "meets_slo": meets_slo,
            "slo_target_hours": slo_target_hours
        }

    def compute_feature_freshness(self):
        """Check feature staleness"""
        feature_freshness = {}

        for feature_name in get_critical_features():
            last_update = get_feature_last_update_time(feature_name)
            staleness_hours = (datetime.now() - last_update).total_seconds() / 3600

            slo_target_hours = get_feature_slo(feature_name)  # Different SLO per feature
            meets_slo = staleness_hours <= slo_target_hours

            feature_freshness[feature_name] = {
                "staleness_hours": staleness_hours,
                "meets_slo": meets_slo,
                "slo_target_hours": slo_target_hours
            }

            if not meets_slo:
                alert(
                    severity="high",
                    message=f"Feature {feature_name} stale: {staleness_hours:.1f}h (SLO: {slo_target_hours}h)"
                )

        return feature_freshness

    def compute_online_performance_sli(self):
        """Monitor online CTR relative to baseline"""
        current_ctr = get_online_ctr(days=7)  # 7-day average
        baseline_ctr = get_baseline_ctr()  # Baseline when model deployed

        relative_performance = current_ctr / baseline_ctr

        slo_target = 0.95  # No more than 5% drop
        meets_slo = relative_performance >= slo_target

        if not meets_slo:
            alert(
                severity="high",
                message=f"Online performance degraded: {relative_performance:.1%} of baseline (SLO: {slo_target:.1%})"
            )

        return {
            "current_ctr": current_ctr,
            "baseline_ctr": baseline_ctr,
            "relative_performance": relative_performance,
            "meets_slo": meets_slo
        }

    def compute_calibration_sli(self):
        """Monitor model calibration"""
        recent_predictions = get_recent_predictions(days=7)

        predicted_ctr = np.mean([p["predicted_prob"] for p in recent_predictions])
        observed_ctr = np.mean([p["clicked"] for p in recent_predictions])

        calibration_error = abs(predicted_ctr - observed_ctr)

        slo_target = 0.05  # 5% max error
        meets_slo = calibration_error <= slo_target

        if not meets_slo:
            alert(
                severity="medium",
                message=f"Calibration error {calibration_error:.2%} (SLO: {slo_target:.2%})"
            )

        return {
            "predicted_ctr": predicted_ctr,
            "observed_ctr": observed_ctr,
            "calibration_error": calibration_error,
            "meets_slo": meets_slo
        }

    def compute_data_quality_sli(self):
        """Monitor feature null rates"""
        data_quality = {}

        recent_data = get_recent_serving_data(hours=24)

        for feature_name in get_critical_features():
            null_rate = recent_data[feature_name].isnull().mean()

            slo_target = 0.01  # 1% max null rate
            meets_slo = null_rate <= slo_target

            data_quality[feature_name] = {
                "null_rate": null_rate,
                "meets_slo": meets_slo,
                "slo_target": slo_target
            }

            if not meets_slo:
                alert(
                    severity="high",
                    message=f"Data quality issue: {feature_name} null rate {null_rate:.2%} (SLO: {slo_target:.2%})"
                )

        return data_quality
```

---

## Tiered SLO Framework

Different services need different reliability levels. Over-investing in low-risk services wastes money.

**Tier 1: User-Facing (Revenue-Critical)**
```
Services: Product recommendations, search ranking, ads serving
SLO Targets:
- Availability: 99.9% (43 min downtime/month)
- Latency p99: <100ms
- Model freshness: <7 days
- Feature freshness: <1 hour
- Online CTR: >95% of baseline

Cost: 3× infrastructure (redundancy, multi-region)
On-call: 24/7 with <15 min response time
```

**Tier 2: Internal Tools**
```
Services: A/B test analysis, feature engineering pipelines
SLO Targets:
- Availability: 99% (7 hours downtime/month)
- Latency p99: <500ms
- Model freshness: <30 days
- Feature freshness: <24 hours

Cost: 1× infrastructure (single region)
On-call: Business hours (9am-5pm)
```

**Tier 3: Batch Jobs**
```
Services: Offline training, data pipelines, nightly reports
SLO Targets:
- Availability: 95% (36 hours downtime/month)
- Completion time: <12 hours
- Data freshness: <48 hours

Cost: Spot instances (70% cheaper)
On-call: Best effort, no SLA
```

**Cost comparison**:
```
50 ML services, equal distribution across tiers:

Without tiers (all 99.9%):
- 50 services × $120K/year = $6M/year

With tiered SLOs:
- 17 Tier 1 × $120K = $2M
- 17 Tier 2 × $40K = $680K
- 16 Tier 3 × $10K = $160K
- Total: $2.84M/year

Savings: $6M - $2.84M = $3.16M/year (53% cost reduction)
```

---

## Principal-Level Perspective

At organizational scale, SLO framework affects capacity planning, on-call sizing, and incident prioritization.

**Real example - Company X (50 ML services)**:

**Before standardization**:
- No SLO standards
- Teams self-define reliability (inconsistent)
- Over-investment: Batch jobs running on 99.99% infra ($2M waste/year)
- Under-investment: User-facing services at 99.5% (frequent outages)
- On-call: 40 engineers × 10% time = $2M/year

**After tiered SLO framework**:
- Standardized tiers (99.9% / 99% / 95%)
- Right-sized infrastructure: Saved $3M/year
- Improved user-facing reliability: 99.5% → 99.9%
- Centralized SRE team: 5 people ($1.2M/year) for Tier 1 services
- Distributed on-call: Only Tier 2/3 (20 engineers × 5% time = $500K/year)

**Total cost**:
- Before: $6M infra + $2M on-call = $8M/year
- After: $2.84M infra + $1.2M SRE + $500K on-call = $4.54M/year
- **Savings: $3.46M/year (43% reduction)**

**When to standardize**: >20 ML services. Tiered SLO framework provides:
1. Capacity planning (right-size infra per tier)
2. On-call rotation sizing (concentrate on Tier 1)
3. Incident prioritization (Tier 1 = critical, Tier 3 = best-effort)
4. Build vs buy decisions (Tier 1 needs redundancy, Tier 3 uses cheap spot instances)

**Key insight**: Reliability follows power law. 99% → 99.9% costs 3×. 99.9% → 99.99% costs 10×. Most ML services don't justify 99.99%. Reserve for revenue-critical paths (checkout, ads). Over-investing wastes $3M/year. Under-investing causes outages.

---

## Interview Application

### Question: "What SLOs would you set for a recommendation system serving 10k QPS?"

#### ❌ Weak Answer (L5)
"I'd set 99.9% uptime and make sure latency is low."

**What's missing**: Specific SLIs beyond availability, ML-specific metrics, tiered approach, quantified targets

#### ✅ Strong Answer (L6)
"I'd design SLOs across multiple dimensions:

**Traditional SLIs**:
1. Availability: 99.9% (43 min downtime/month)
   - Measurement: successful_requests / total_requests
   - Error budget: 10k QPS × 43 min = 26M requests can fail/month
2. Latency: p99 < 100ms
   - Why p99: Captures worst-case UX (1% of users)
   - Measurement: 99th percentile of request latencies
3. Error rate: <0.1%
   - Measurement: 5xx_errors / total_requests

**ML-Specific SLIs**:
4. Model freshness: <7 days
   - User behavior changes weekly (trends, seasonality)
   - Stale model (30 days) loses 15% CTR
5. Feature freshness: <1 hour for real-time, <24h for batch
   - Real-time: user_last_click, current_cart
   - Batch: demographics, historical_preferences
6. Online CTR: >95% of baseline
   - Baseline = CTR when model deployed
   - <95% indicates model degradation (staleness, drift, data quality)
7. Calibration: <5% error
   - |predicted_ctr - observed_ctr| < 5%
   - Poor calibration → bad ranking
8. Data quality: <1% null rate for critical features
   - Critical features: item_price, item_category
   - High null rate → pipeline broken

**Capacity planning**:
- 10k QPS target + 3× headroom for spikes = 30k QPS capacity
- 99.9% SLO requires multi-AZ deployment (2 regions minimum)
- Cost: ~$150K/year for serving infrastructure

**Monitoring**:
- Traditional: Real-time (1-min intervals)
- ML-specific: Hourly (data quality), daily (model performance)

This ensures both system health AND model quality."

**Why this is Staff-level**:
- Comprehensive SLIs (traditional + ML-specific)
- Quantified targets with reasoning (why 7 days, why 95%)
- Connects SLOs to capacity planning (3× headroom)
- Different freshness requirements per feature type
- Measurement methodology specified

#### 🎯 Principal Extension (L7)
"At organizational scale, I'd implement tiered SLO framework:
- **Tier 1** (user-facing recs): 99.9% availability, <100ms p99, 24/7 on-call
- **Tier 2** (internal tools): 99%, <500ms, business hours support
- **Tier 3** (batch training): 95%, spot instances

Company X (50 ML services) saved $3M/year by right-sizing infrastructure per tier vs uniform 99.9% SLO. Centralized SRE (5 eng, $1.2M/year) handles Tier 1, distributed on-call for Tier 2/3. ROI: 43% cost reduction while improving user-facing reliability 99.5% → 99.9%."

---

## Related Notes

1. [[ml-failure-modes|ML Failure Modes]] - What to measure (SLIs) for each failure mode
2. [[monitoring-alerting|Monitoring & Alerting]] - How to alert on SLI violations
3. [[debugging-ml-issues|Debugging ML Issues]] - Use SLIs to narrow down root cause
4. [[../06-serving/latency-optimization|Latency Optimization]] - Techniques to meet latency SLO
5. [[../03-features/feature-freshness|Feature Freshness]] - Feature update latency SLI

---

## Key Takeaways

1. **Traditional SLIs insufficient**: Availability/latency miss silent ML failures (stale model, data drift)
2. **ML-specific SLIs required**: Model freshness, feature staleness, online metrics, calibration, data quality
3. **Tiered SLOs optimize cost**: 99.9% for user-facing, 99% for internal, 95% for batch (saves 50% cost)
4. **Error budgets enable iteration**: If SLO met, use error budget for experiments (safe to take risks)
5. **SLOs drive capacity planning**: 99.9% requires 3× headroom, multi-region, 24/7 on-call

**Staff principle**: ML systems need comprehensive SLI/SLO framework covering both traditional (availability, latency, error rate) and ML-specific dimensions (model freshness, feature staleness, online performance, calibration, data quality). Traditional monitoring catches system failures (crashes, timeouts), ML monitoring catches silent failures (stale model, data drift, training-serving skew). Most production ML failures violate ML-specific SLOs while meeting traditional SLOs (99.9% uptime but model 30 days stale).

**Principal principle**: At scale (>20 services), tiered SLO framework optimizes org-wide reliability spending. Different services justify different reliability levels—user-facing recommendations need 99.9% (3× cost), batch training jobs tolerate 95% (spot instances, 70% cheaper). Uniform 99.9% SLO wastes $3M/year on low-risk services. Tiered approach (99.9% / 99% / 95%) saves 50% infrastructure cost while improving critical service reliability. Centralized SRE team ($1.2M/year) for Tier 1 services more efficient than distributed on-call ($2M/year). Key decision: Centralize when on-call burden unsustainable (>10% eng time).

---

← [[../10-reliability/README|Back to Reliability]]
