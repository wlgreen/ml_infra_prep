# ML-Specific Failure Modes
#reliability #failure-modes #debugging #monitoring

← [[../10-reliability/README|Back to Reliability]]

---

## What This Covers

ML systems fail differently than traditional software: failures are silent (bad predictions, not error codes), gradual (data drift over weeks), and hard to detect (no stack trace). This covers the 10 most common ML failure modes in production, how they manifest, how to detect them, and how to mitigate them before user impact.

**Why it matters**: Traditional monitoring (error rate, latency) misses 80% of ML failures. At Company X, model performance degraded 25% over 3 months without triggering a single alert—users complained but monitoring showed "all green."

**When to apply**: Design ML-specific monitoring from day 1. Budget 30% of reliability engineering time on detecting silent failures (data quality, model drift, training-serving skew).

---

## Staff-Level Considerations

### Silent vs Explicit Failures

**Traditional software** (explicit failures):
```
Code bug → Exception → Error code 500 → Alert → Page
Simple detection: if (error_rate > 0.01) { alert() }
```

**ML systems** (silent failures):
```
Data drift → Model predictions degrade → Users see worse results → No error code
Complex detection: Monitor feature distributions, online metrics, model calibration
```

**Core insight**: ML failures are **continuous** (quality degrades 5% → 10% → 25%), not binary (works/breaks). Monitoring must track gradual degradation, not just threshold violations.

---

## The 10 Common ML Failure Modes

### 1. Data Quality Degradation 🔥

**What happens**: Upstream data source changes format, adds nulls, or shifts distribution

**Example**:
```
Week 1: item_price has 0.5% null rate (normal)
Week 2: item_price has 25% null rate (data pipeline broken!)

Impact:
- Model trained on clean data, now serving with 25% missing features
- Predictions degrade for items with null price
- CTR drops 15% for affected items
```

**Detection strategy**:
```python
class DataQualityMonitor:
    def check_feature_quality(self, features, baseline_stats):
        """Monitor feature distributions vs baseline"""
        alerts = []

        for feature_name, current_values in features.items():
            baseline = baseline_stats[feature_name]

            # Check 1: Null rate
            null_rate = np.mean(pd.isnull(current_values))
            if null_rate > baseline["null_rate"] * 2:  # 2× increase
                alerts.append({
                    "severity": "high",
                    "message": f"{feature_name} null rate increased from {baseline['null_rate']:.2%} to {null_rate:.2%}"
                })

            # Check 2: Distribution shift (KL divergence)
            if not pd.isnull(current_values).all():
                kl_div = self.kl_divergence(current_values, baseline["distribution"])
                if kl_div > 0.10:  # Threshold
                    alerts.append({
                        "severity": "medium",
                        "message": f"{feature_name} distribution shifted (KL={kl_div:.3f})"
                    })

            # Check 3: Out-of-range values
            current_min = np.nanmin(current_values)
            current_max = np.nanmax(current_values)

            if current_min < baseline["min"] * 0.5 or current_max > baseline["max"] * 2:
                alerts.append({
                    "severity": "medium",
                    "message": f"{feature_name} out of expected range [{baseline['min']}, {baseline['max']}]"
                })

        return alerts
```

**Mitigation**:
- Real-time data validation before training/serving
- Fallback to default values for null features
- Auto-pause training pipeline if data quality drops
- Alert data platform team to fix upstream

---

### 2. Training-Serving Skew 🔥

**What happens**: Features computed differently in training (offline) vs serving (online)

**Example**:
```python
# Training (offline): Use 7-day click rate
def compute_features_offline(user_id, timestamp):
    clicks = get_clicks(user_id, start=timestamp - 7*86400, end=timestamp)
    impressions = get_impressions(user_id, start=timestamp - 7*86400, end=timestamp)
    return {"user_ctr_7d": clicks / impressions}

# Serving (online): Bug! Use 8-day window
def compute_features_online(user_id):
    clicks = get_clicks(user_id, days=8)  # WRONG! Should be 7
    impressions = get_impressions(user_id, days=8)
    return {"user_ctr_7d": clicks / impressions}

# Result: Offline AUC = 0.75, Online AUC = 0.68 (7% drop due to skew!)
```

**Detection strategy**:
```python
def shadow_evaluation(user_id, timestamp):
    """Compare online features to offline features for same (user, timestamp)"""

    # Compute features both ways
    online_features = compute_features_online(user_id)
    offline_features = compute_features_offline(user_id, timestamp)

    # Compare
    skew_detected = []
    for feature_name in online_features:
        online_val = online_features[feature_name]
        offline_val = offline_features[feature_name]

        # Check relative difference
        if offline_val != 0:
            rel_diff = abs(online_val - offline_val) / abs(offline_val)
            if rel_diff > 0.05:  # >5% difference
                skew_detected.append({
                    "feature": feature_name,
                    "online": online_val,
                    "offline": offline_val,
                    "rel_diff": rel_diff
                })

    if skew_detected:
        alert(
            severity="high",
            message=f"Training-serving skew detected: {skew_detected}"
        )

    return skew_detected
```

**Mitigation**:
- Share feature code between training and serving (single source of truth)
- Automated shadow evaluation (sample 1% of traffic, compare features)
- Integration tests (generate features offline + online, assert equal)

---

### 3. Model Staleness

**What happens**: Model trained on old data, user behavior changed

**Example**:
```
Model trained: January 2020 (pre-pandemic)
Current date: May 2020 (pandemic behavior shift)

Training data:
- 70% in-store purchases
- 30% online purchases

Current user behavior:
- 10% in-store (closed due to pandemic)
- 90% online

Result: Model optimizes for in-store (outdated), CTR drops 40%
```

**Detection strategy**:
```python
def check_model_staleness():
    """Monitor model age and online performance"""

    # Check 1: Model age
    model_age_days = (datetime.now() - model.training_date).days

    if model_age_days > 30:  # >30 days old
        alert(
            severity="medium",
            message=f"Model is {model_age_days} days old, consider retraining"
        )

    # Check 2: Online metric degradation
    current_ctr = get_online_ctr(days=7)
    baseline_ctr = model.baseline_ctr  # CTR when model was deployed

    rel_change = (current_ctr - baseline_ctr) / baseline_ctr

    if rel_change < -0.10:  # >10% drop
        alert(
            severity="high",
            message=f"Model performance degraded {rel_change:.1%} (staleness suspected)"
        )

    # Check 3: Calibration drift
    predicted_ctr = np.mean(model.predict_proba(recent_data))
    observed_ctr = np.mean(recent_data["clicked"])

    calibration_error = abs(predicted_ctr - observed_ctr)

    if calibration_error > 0.05:  # >5% calibration error
        alert(
            severity="medium",
            message=f"Model calibration error {calibration_error:.2%} (concept drift suspected)"
        )
```

**Mitigation**:
- Automated retraining schedule (weekly, daily for fast-changing domains)
- Online metric monitoring with degradation alerts
- A/B test: New model vs old model (retrain if new wins)

---

### 4. Label Leakage 🔥

**What happens**: Training data includes future information not available at serving time

**Example**:
```python
# ❌ WRONG: Using clicks that happened AFTER impression
def create_training_data(impressions_table, clicks_table):
    # Join impressions with ALL clicks (including future clicks!)
    df = impressions_table.merge(
        clicks_table,
        on="user_id",  # No time filter!
        how="left"
    )
    df["clicked"] = df["click_timestamp"].notnull()
    return df

# Problem: Impression at 10:00 AM, click at 11:00 AM
# Training: Feature includes 11:00 AM click (leaked!)
# Serving: At 10:00 AM, click hasn't happened yet (missing feature)

# Result: Offline AUC = 0.85, Online AUC = 0.65 (20% drop!)
```

**Detection strategy**:
```python
def validate_point_in_time_correctness(training_data):
    """Ensure features only use data available at impression time"""

    violations = []

    for row in training_data.sample(1000):  # Sample check
        impression_time = row["impression_timestamp"]

        # Check: All feature timestamps <= impression_time
        for feature_name in row.keys():
            if "timestamp" in feature_name:
                feature_time = row[feature_name]

                if feature_time > impression_time:
                    violations.append({
                        "feature": feature_name,
                        "feature_time": feature_time,
                        "impression_time": impression_time,
                        "leakage": (feature_time - impression_time).total_seconds()
                    })

    if violations:
        alert(
            severity="critical",
            message=f"Label leakage detected: {len(violations)} violations in sample"
        )

    return violations
```

**Mitigation**:
- Point-in-time joins (only use data before impression)
- Time-travel validation (reconstruct features as of impression time)
- Integration tests (assert feature_timestamp <= impression_timestamp)

---

### 5. Feature Store Outage

**What happens**: Feature store unavailable, serving can't fetch features

**Example**:
```
10:00 AM: Feature store database goes down
10:01 AM: Serving requests timeout (waiting for features)
10:02 AM: Serving error rate 100% (can't serve without features)
10:05 AM: $50K revenue lost (5 minutes of downtime)
```

**Detection strategy**:
```python
# Monitor feature store health
def check_feature_store_health():
    try:
        start = time.time()
        features = feature_store.get(user_id="test", timeout=0.1)  # 100ms timeout
        latency = time.time() - start

        if latency > 0.050:  # >50ms (slow)
            alert(severity="medium", message=f"Feature store slow ({latency*1000:.0f}ms)")

    except TimeoutError:
        alert(severity="high", message="Feature store timeout (>100ms)")

    except Exception as e:
        alert(severity="critical", message=f"Feature store unavailable: {e}")
```

**Mitigation**:
```python
class FeatureStoreWithFallback:
    def get_features(self, user_id, timeout=0.1):
        try:
            # Try feature store (with timeout)
            return self.feature_store.get(user_id, timeout=timeout)

        except (TimeoutError, ConnectionError):
            # Fallback 1: Cached features (24h stale OK for outage)
            cached = self.cache.get(user_id)
            if cached:
                log_metric("feature_store_cache_fallback", 1)
                return cached

            # Fallback 2: Default features (demographic averages)
            log_metric("feature_store_default_fallback", 1)
            return self.get_default_features(user_id)
```

---

### 6. Concept Drift

**What happens**: Relationship between features and label changes over time

**Example**:
```
2019: "iPhone 11" = premium phone ($999) → high purchase probability
2023: "iPhone 11" = mid-range phone ($399) → medium purchase probability

Model trained on 2019 data:
- Predicts high purchase prob for "iPhone 11" (wrong in 2023!)

Result: Over-predicts demand for iPhone 11, under-predicts for iPhone 15
```

**Detection strategy**:
```python
def detect_concept_drift():
    """Monitor model calibration over time"""

    # Get recent predictions and outcomes
    recent_data = get_recent_data(days=7)

    # Compute calibration curve
    bins = np.linspace(0, 1, 11)  # [0.0, 0.1, ..., 1.0]
    calibration = []

    for i in range(len(bins) - 1):
        bin_min, bin_max = bins[i], bins[i+1]

        # Get predictions in this bin
        mask = (recent_data["predicted_prob"] >= bin_min) & (recent_data["predicted_prob"] < bin_max)
        bin_data = recent_data[mask]

        if len(bin_data) > 0:
            predicted_prob = bin_data["predicted_prob"].mean()
            observed_rate = bin_data["clicked"].mean()

            calibration.append({
                "predicted": predicted_prob,
                "observed": observed_rate,
                "error": abs(predicted_prob - observed_rate)
            })

    # Alert if calibration error high
    avg_error = np.mean([c["error"] for c in calibration])

    if avg_error > 0.05:  # >5% calibration error
        alert(
            severity="medium",
            message=f"Concept drift detected (calibration error {avg_error:.2%})"
        )
```

**Mitigation**:
- Frequent retraining (weekly/daily)
- Online learning (update model with fresh data continuously)
- Calibration monitoring + recalibration

---

### 7. Serving Infrastructure Failure

**What happens**: Model server crashes, OOM, or becomes slow

**Example**:
```
11:00 AM: Traffic spike (2× normal)
11:01 AM: Model server CPU 100%, p99 latency 500ms (was 50ms)
11:02 AM: Requests timing out, error rate 20%
11:05 AM: Auto-scaling kicks in (5 min delay)
11:10 AM: Back to normal
Lost: 10 minutes × 1000 QPS × $0.10/request = $60K revenue
```

**Detection strategy**:
```python
def monitor_serving_health():
    """Monitor serving infrastructure metrics"""

    metrics = {
        "qps": get_current_qps(),
        "latency_p50": get_latency_percentile(50),
        "latency_p99": get_latency_percentile(99),
        "error_rate": get_error_rate(),
        "cpu_utilization": get_cpu_utilization(),
        "memory_utilization": get_memory_utilization()
    }

    # Alert conditions
    if metrics["error_rate"] > 0.01:  # >1%
        alert(severity="critical", message=f"High error rate: {metrics['error_rate']:.2%}")

    if metrics["latency_p99"] > 200:  # >200ms
        alert(severity="high", message=f"High p99 latency: {metrics['latency_p99']:.0f}ms")

    if metrics["cpu_utilization"] > 80:  # >80%
        alert(severity="medium", message=f"High CPU: {metrics['cpu_utilization']:.0f}%")

    return metrics
```

**Mitigation**:
- Auto-scaling (scale up at 60% CPU, not 80%)
- Circuit breakers (fail fast if downstream slow)
- Fallback models (simple model if main model slow/down)
- Load shedding (drop low-priority requests under load)

---

### 8. Experiment Assignment Drift

**What happens**: User sees different variant across sessions (breaks A/B test validity)

**Example**:
```python
# ❌ WRONG: Non-deterministic assignment
variant = random.choice(["control", "variant"])  # Different each session!

# User journey:
# Session 1: Sees variant A
# Session 2: Sees variant B (different!)
# Session 3: Sees variant A again

# Problem: User confused, experiment results invalid
```

**Detection strategy**:
```python
def validate_assignment_consistency():
    """Check if users see same variant across sessions"""

    # Sample 10K users
    user_sample = sample_users(n=10000)

    consistency_violations = 0

    for user_id in user_sample:
        # Get all assignments for this user
        assignments = get_user_assignments(user_id, experiment_id="exp_123")

        # Check: All assignments same variant?
        variants_seen = set(a["variant"] for a in assignments)

        if len(variants_seen) > 1:
            consistency_violations += 1

    violation_rate = consistency_violations / len(user_sample)

    if violation_rate > 0.01:  # >1% inconsistency
        alert(
            severity="critical",
            message=f"Assignment inconsistency: {violation_rate:.2%} of users see multiple variants"
        )
```

**Mitigation**:
- Deterministic hashing (hash(user_id + experiment_id) % 100)
- Config versioning (don't reuse buckets)
- Assignment validation tests

See [[../08-experimentation/assignment-consistency|Assignment Consistency]] for details.

---

### 9. Logging Incompleteness

**What happens**: Events not logged (user left page, network failure)

**Example**:
```
Reality:
- 10,000 impressions served
- 300 clicks occurred

Logged data:
- 9,000 impressions logged (1,000 lost due to page unload)
- 250 clicks logged (50 lost)

Biased training data:
- Missing 10% of impressions → underestimates traffic
- Missing 17% of negative examples → model overfits to clicks
```

**Detection strategy**:
```python
def validate_logging_completeness():
    """Compare logged events to served requests"""

    # Count requests served (from serving logs)
    served_requests = count_served_requests(last_hour=True)

    # Count impressions logged (from event logs)
    impressions_logged = count_logged_impressions(last_hour=True)

    completeness_rate = impressions_logged / served_requests

    if completeness_rate < 0.95:  # <95% logged
        alert(
            severity="high",
            message=f"Logging incomplete: Only {completeness_rate:.1%} of requests logged"
        )

    return completeness_rate
```

**Mitigation**:
- Server-side logging (before response)
- Reliable client logging (sendBeacon)
- Completeness monitoring + alerts

See [[../08-experimentation/logging-bias-prevention|Logging & Bias Prevention]] for details.

---

### 10. Cascading Failures

**What happens**: One component slow → dependent component timeout → retry storm → full outage

**Example**:
```
11:00: Feature store slow (p99 = 200ms, was 50ms)
11:01: Serving timeouts increase (waiting for features)
11:02: Serving retries (2× load on feature store)
11:03: Feature store overloaded (p99 = 1000ms)
11:04: More timeouts, more retries (exponential growth)
11:05: Full outage (both feature store and serving down)
```

**Detection + Mitigation**:
```python
class CircuitBreaker:
    """Prevent cascading failures"""

    def __init__(self, failure_threshold=0.5, timeout=0.1):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.failures = 0
        self.requests = 0
        self.state = "closed"  # closed, open, half-open

    def call(self, func, *args, **kwargs):
        if self.state == "open":
            # Circuit open: Fail fast (don't call downstream)
            raise CircuitBreakerOpen("Circuit breaker open, failing fast")

        try:
            # Call with timeout
            result = func(*args, **kwargs, timeout=self.timeout)
            self.on_success()
            return result

        except (TimeoutError, ConnectionError) as e:
            self.on_failure()
            raise e

    def on_success(self):
        self.requests += 1
        if self.state == "half-open":
            # Recovered! Close circuit
            self.state = "closed"
            self.failures = 0

    def on_failure(self):
        self.failures += 1
        self.requests += 1

        failure_rate = self.failures / self.requests

        if failure_rate > self.failure_threshold:
            # Open circuit (stop calling downstream)
            self.state = "open"
            alert(severity="high", message="Circuit breaker opened")

            # Try again after 60s (half-open)
            threading.Timer(60, self.half_open).start()

    def half_open(self):
        # Try one request (test if downstream recovered)
        self.state = "half-open"
        self.failures = 0
        self.requests = 0
```

---

## Principal-Level Perspective

At organizational scale, failure mode detection becomes a standardization problem. Do teams build custom monitoring (duplicate work) or adopt centralized ML observability platform?

**Real example - Company X (50 ML services)**:

**Before standardization**:
- Each team builds custom monitoring
- Inconsistent: 30% of teams monitor data quality, 70% don't
- Cost: 50 teams × $200K/year = $10M/year (eng time on monitoring)
- Failures: 20 silent failures/year, avg detection time 3 days, $500K/incident = $10M/year cost

**After standardization** (centralized ML observability platform):
- 5-person team builds shared platform ($1.2M/year)
- Standard monitoring: Data quality, model performance, training-serving skew, feature staleness
- Auto-alerts with severity tiers
- Cost: $1.2M/year platform + $2M/year per-team integration = $3.2M/year total
- Failures: 5 silent failures/year, avg detection time 2 hours, $10K/incident = $50K/year cost

**ROI**: ($10M + $10M) - ($3.2M + $0.05M) = $16.8M/year savings

**When to centralize**: >10 ML services. Standard observability platform provides:
1. Automated data quality monitoring (feature distributions, null rates)
2. Model performance tracking (online metrics vs baseline)
3. Training-serving skew detection (shadow evaluation)
4. Incident runbooks (systematic debugging)

**Key insight**: Silent failure modes are systematic—every team needs same monitoring (data quality, model drift, skew). Centralized platform catches 95% of failures automatically vs 30% with per-team monitoring.

---

## Related Notes

1. [[slo-sli-design|SLI/SLO Design]] - Metrics to track for each failure mode
2. [[monitoring-alerting|Monitoring & Alerting]] - Alert strategy for silent failures
3. [[debugging-ml-issues|Debugging ML Issues]] - Root cause analysis for failures
4. [[../03-features/training-serving-skew|Training-Serving Skew]] - Deep dive on skew detection
5. [[../02-data-layer/data-quality-validation|Data Quality]] - Upstream data validation

---

## Key Takeaways

1. **ML failures are silent**: No error codes, just gradual quality degradation (requires proactive monitoring)
2. **10 common failure modes**: Data quality, training-serving skew, staleness, leakage, feature store outage, concept drift, serving failure, assignment drift, logging incompleteness, cascading failures
3. **Detection requires ML-specific monitoring**: Feature distributions, online metrics, calibration, skew detection (traditional monitoring misses 80%)
4. **Mitigation strategies**: Fallbacks, circuit breakers, automated retraining, point-in-time validation, shadow evaluation
5. **Gradual degradation is hardest**: 5% → 10% → 25% drop over weeks (not sudden)

**Staff principle**: ML failure modes are fundamentally different from traditional software—silent (no stack trace), gradual (drift over weeks), and multi-layered (data → features → model → serving). Detection requires ML-specific observability: data quality monitoring (null rates, distribution shift), model performance tracking (online CTR vs baseline), training-serving skew detection (shadow evaluation), and calibration monitoring (concept drift). Most failures occur at boundaries: data pipeline → feature store (quality degradation), training → serving (skew), model → production (staleness).

**Principal principle**: At scale (>10 ML services), centralized ML observability platform saves $16.8M/year vs per-team monitoring. Silent failures are systematic—every team needs same monitoring (data quality, skew, drift, staleness). Platform with standardized monitoring catches 95% of failures automatically (vs 30% per-team), reduces detection time from 3 days → 2 hours, prevents $10M/year in incident costs. Key decision: Centralize when failure patterns are consistent across services. ROI clear at >10 services.

---

← [[../10-reliability/README|Back to Reliability]]
