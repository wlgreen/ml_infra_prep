# Reliability & Observability
#reliability #monitoring #slo #incidents

← [[../00-index|Index]]

---

## Why Reliability Matters for ML Systems

**Core insight**: ML systems fail differently than traditional software. Model failures are **silent** (bad predictions, not error codes). Observability must capture both system health AND model quality.

**Reality**:
- Traditional monitoring (error rate, latency) misses most ML failures
- Model performance degrades gradually (data drift, concept drift)
- Root causing ML incidents requires ML-specific observability
- Downtime costs millions (Amazon: $220k/minute)

**Staff-level perspective**: Reliability is **proactive** (SLOs, monitoring, automated mitigation), not reactive (waiting for user complaints). Staff engineers design ML-specific observability that catches silent failures (data drift, model staleness) before user impact.

**Principal-level perspective**: At organizational scale, reliability becomes a standards and tooling problem. Do we mandate 99.9% SLO across all ML services (consistent UX, may over-invest in low-risk services) or let teams self-define (flexibility, inconsistent reliability)? At Company X with 50 ML services, standardized SLO framework (99.9% for user-facing, 99% for batch) enabled capacity planning and on-call rotation sizing. Key decision: centralized incident management (5-person SRE team, $1.2M/year) vs distributed on-call (40 ML engineers spending 10% time = $2M/year). Most companies should start distributed, centralize at 20+ services when on-call burden becomes unsustainable.

**What interviewers test**:
- ML-specific failure modes (data quality, model drift, training-serving skew)
- SLI/SLO design for ML systems
- Debugging production ML issues
- Rollout strategies (canary, shadow, blue-green)
- Incident response and mitigation

---

## ML-Specific Failure Modes 🔥

**Different from traditional software**:

| Traditional Software | ML Systems |
|---------------------|------------|
| Crashes → error code | Degraded performance → silent |
| Code bug → consistent failure | Data drift → gradual degradation |
| Binary (works / doesn't work) | Continuous (quality varies) |
| Deterministic (same input → same output) | Probabilistic (same input → different output) |

**10 Common ML Failure Modes**:

**1. Data quality degradation** 🔥
- Upstream data source changed format
- Missing features (database unavailable)
- Distribution shift (new traffic source)
- **Detection**: Monitor feature distributions, null rates, schema validation failures

**2. Training-serving skew** 🔥
- Features computed differently offline vs online
- **Example**: Offline uses 7-day window, online uses 8-day window
- **Detection**: Shadow evaluation (compare offline vs online feature values)

**3. Model staleness**
- Model trained on old data, user behavior changed
- **Example**: Model trained pre-pandemic, behavior shifted during pandemic
- **Detection**: Monitor online metrics (CTR, conversion) vs baseline

**4. Label leakage** 🔥
- Training data includes future information
- **Example**: Using clicks that happened after impression
- **Detection**: Time-travel tests, point-in-time correctness validation

**5. Feature store outage**
- Feature fetch timeout or failure
- **Impact**: Serving returns errors or uses stale/default features
- **Mitigation**: Cached features, fallback to defaults

**6. Concept drift**
- Relationship between features and label changes
- **Example**: "iPhone 13" was premium phone, now it's mid-range
- **Detection**: Monitor model calibration, retrain frequently

**7. Serving infrastructure failure**
- Model server down, OOM, slow
- **Detection**: Latency p99, error rate, health checks
- **Mitigation**: Auto-scaling, circuit breakers, fallback models

**8. Experiment assignment drift**
- User sees different variant across sessions (hash collision, config bug)
- **Impact**: Biased experiment results
- **Detection**: Assignment consistency validation

**9. Logging incompleteness**
- Events not logged (user left page, network failure)
- **Impact**: Training data biased (missing negative examples)
- **Detection**: Compare logged events vs served requests

**10. Cascading failures**
- Feature store slow → serving timeout → retry storm → full outage
- **Mitigation**: Circuit breakers, timeouts, load shedding

---

## SLIs and SLOs for ML Systems 🔥

**SLI** (Service Level Indicator): Metric you measure
**SLO** (Service Level Objective): Target for SLI
**SLA** (Service Level Agreement): Contract with customers (penalties if violated)

### Traditional SLIs (still important)

**1. Availability**
```
SLI: % of requests that succeed (non-error)
SLO: 99.9% of requests succeed
Measurement: success_count / total_requests
```

**2. Latency**
```
SLI: p99 latency
SLO: p99 latency < 150ms
Measurement: 99th percentile of request latencies
```

**3. Error rate**
```
SLI: % of requests that return 5xx errors
SLO: <0.1% error rate
Measurement: error_count / total_requests
```

### ML-Specific SLIs (critical for ML)

**4. Model freshness**
```
SLI: Time since model was last trained
SLO: Model trained within last 7 days
Measurement: now() - model_training_timestamp
```

**5. Feature freshness**
```
SLI: Time since feature was last updated
SLO: Features updated within last 1 hour
Measurement: now() - feature_update_timestamp
```

**6. Online metric performance**
```
SLI: CTR relative to baseline
SLO: CTR within 5% of baseline
Measurement: current_ctr / baseline_ctr
```

**7. Prediction quality**
```
SLI: Model calibration (predicted probability vs observed rate)
SLO: Calibration error < 5%
Measurement: |predicted_prob - observed_rate|
```

**8. Data quality**
```
SLI: % of features with null values
SLO: <1% null rate for critical features
Measurement: null_count / total_count per feature
```

---

## Monitoring & Alerting Strategy 🔥

**Three layers of monitoring**:

### Layer 1: System Health (Real-time)
```python
# Monitor every minute
system_metrics = {
    "request_rate": 1000,  # QPS
    "error_rate": 0.001,  # 0.1%
    "latency_p50": 30,  # ms
    "latency_p99": 150,  # ms
    "cpu_utilization": 60,  # %
    "memory_utilization": 70,  # %
}

# Alert if:
if error_rate > 0.01:  # >1%
    alert(severity="high", message="High error rate")

if latency_p99 > 200:  # >200ms
    alert(severity="medium", message="High p99 latency")
```

### Layer 2: Data Quality (Hourly)
```python
# Monitor every hour
data_metrics = {
    "null_rate_per_feature": {
        "user_age": 0.002,  # 0.2%
        "user_country": 0.001,  # 0.1%
        "item_price": 0.05,  # 5% (HIGH!)
    },
    "feature_distribution_shift": {
        "user_age": 0.02,  # KL divergence vs baseline
        "item_price": 0.15,  # High shift!
    },
}

# Alert if:
if null_rate > 0.10:  # >10% nulls
    alert(severity="high", message=f"High null rate for {feature}")

if distribution_shift > 0.10:  # KL divergence >0.1
    alert(severity="medium", message=f"Distribution shift for {feature}")
```

### Layer 3: Model Performance (Daily)
```python
# Monitor every day
model_metrics = {
    "online_ctr": 0.025,  # 2.5%
    "baseline_ctr": 0.026,  # 2.6%
    "relative_change": -3.8%,  # -3.8% drop!

    "model_age_days": 14,  # 2 weeks old
    "feature_staleness_hours": 2,  # 2 hours since last update
}

# Alert if:
if relative_change < -0.05:  # >5% drop
    alert(severity="critical", message="Model performance degraded")

if model_age_days > 30:  # >30 days old
    alert(severity="medium", message="Model is stale, retrain")
```

**Alert fatigue prevention**:
- Tiered severity (low/medium/high/critical)
- Actionable alerts only (each alert has clear mitigation)
- Alert aggregation (1 alert for 100 identical issues)
- Suppress low-priority alerts during incidents

---

## Debugging Production ML Issues 🔥

**Systematic approach**:

### Step 1: Identify Symptoms
```
User report: "Recommendations are bad"

Quantify:
- Which users? (all, or specific segment?)
- Which metrics? (CTR down? Engagement down?)
- When did it start? (gradual or sudden?)
- How bad? (-5% CTR vs -50% CTR)
```

### Step 2: Check System Health
```python
# Check system metrics (is the system even working?)
if error_rate > 0.01:
    return "System errors, not ML issue"

if latency_p99 > 500:
    return "Latency timeout, users leaving before seeing recs"

# Check data pipeline
if feature_freshness > 24_hours:
    return "Stale features, feature pipeline broken"
```

### Step 3: Check Data Quality
```python
# Compare current data to historical baseline
current_data = get_recent_data(hours=24)
baseline_data = get_baseline_data()

for feature in features:
    shift = kl_divergence(current_data[feature], baseline_data[feature])
    if shift > 0.10:
        print(f"Distribution shift detected: {feature} (KL={shift})")
        # Drill down: What changed? New traffic source? Upstream data bug?
```

### Step 4: Check Model Performance
```python
# Compare current online metrics to baseline
current_ctr = get_online_ctr(days=1)
baseline_ctr = get_baseline_ctr(days=30)

if current_ctr / baseline_ctr < 0.95:  # >5% drop
    # Model degraded. Why?
    # - Stale model (retrain)
    # - Training-serving skew (validate features)
    # - Concept drift (retrain on fresh data)
```

### Step 5: Shadow Evaluation
```python
# Compare online features to offline (training) features
online_features = get_online_features(user_id, timestamp)
offline_features = get_offline_features(user_id, timestamp)  # Point-in-time

for feature_name in online_features:
    online_val = online_features[feature_name]
    offline_val = offline_features[feature_name]

    if abs(online_val - offline_val) / offline_val > 0.05:  # >5% difference
        print(f"Training-serving skew: {feature_name}")
        print(f"  Online: {online_val}, Offline: {offline_val}")
```

### Step 6: Root Cause Analysis
```
Symptom: CTR dropped 10% starting 2024-01-15

Findings:
- System health: Normal (error rate, latency OK)
- Data quality: item_price has 20% nulls (was <1%)
- Model performance: CTR down specifically for items with null price
- Root cause: Upstream price feed broken on 2024-01-15

Mitigation:
- Short-term: Fill null prices with median price (restore CTR)
- Long-term: Add data quality alert for price nulls (prevent recurrence)
```

---

## Rollout Strategies (Minimizing Blast Radius) ⚡

**Principle**: **Never deploy straight to 100%**. Gradual rollout catches failures early.

### Strategy 1: Canary Deployment
```
Step 1: 5% canary (1 day)
  - Detect obvious failures (crashes, high error rate)
  - Automated guardrails (rollback if error rate >0.1%)

Step 2: 25% (2 days)
  - Measure medium-term impact (CTR, conversion)
  - Manual review of metrics

Step 3: 50% (2 days)
  - Final check before full deployment
  - Statistical significance reached

Step 4: 100%
  - Full deployment
```

**Automated rollback**:
```python
def check_canary_health(canary_variant, control_variant):
    canary_error_rate = get_error_rate(canary_variant)
    control_error_rate = get_error_rate(control_variant)

    if canary_error_rate > 0.01:  # >1% errors
        rollback(canary_variant)
        alert(severity="critical", message="Canary rollback: high errors")

    canary_ctr = get_ctr(canary_variant)
    control_ctr = get_ctr(control_variant)

    if canary_ctr / control_ctr < 0.95:  # >5% CTR drop
        rollback(canary_variant)
        alert(severity="high", message="Canary rollback: CTR degraded")
```

### Strategy 2: Shadow Deployment
```
Deploy new model in "shadow mode":
- Serve with old model (production traffic)
- Run new model in parallel (log predictions, don't serve)
- Compare predictions offline

Benefits:
- Zero user impact (shadow model not served)
- Measure model performance on real traffic
- Validate latency, feature parity

If shadow evaluation passes → proceed to canary
```

### Strategy 3: Blue-Green Deployment
```
Blue: Current production model (100% traffic)
Green: New model (0% traffic, fully deployed)

Step 1: Deploy green (0% traffic)
Step 2: Run health checks on green
Step 3: Shift traffic: Blue 90% → 50% → 10% → 0%
                       Green 10% → 50% → 90% → 100%
Step 4: If issues, instant rollback (shift back to blue)

Benefits:
- Fast rollback (just shift traffic)
- Both versions fully deployed (no partial state)

Cons:
- 2x resources (both blue and green running)
```

---

## Interview Application

### Question: "Your model's CTR dropped 10% overnight. How do you debug this?"

#### Weak Answer (Senior-level)
"I'd check the logs and see if there are errors. Maybe retrain the model."

**What's missing**: Systematic debugging, data quality checks, root cause analysis

#### Strong Answer (Staff-level)
"I'd approach this systematically, checking each layer:

**1. System health** (is the system working?):
- Error rate: Normal or elevated?
- Latency p99: Within SLA or timeout?
- Feature store availability: Up or down?

**2. Data quality** (is data corrupted?):
- Feature null rates: Compare current vs baseline
- Feature distributions: KL divergence vs baseline
- Example: If item_price has 20% nulls (was <1%) → data pipeline bug

**3. Model performance** (where is CTR dropping?):
- Which user segments affected? (all users or specific geography/device?)
- Which items affected? (all items or specific categories?)
- Helps narrow down root cause

**4. Training-serving skew** (feature parity?):
- Shadow evaluation: Compare online vs offline feature values for same (user, timestamp)
- If >5% difference → feature computation bug

**5. Timeline correlation**:
- When did CTR drop start? (2024-01-15 00:00)
- What deployments happened around that time?
  - New model deployed 2024-01-14 23:00 → likely cause!
  - Feature pipeline updated 2024-01-15 00:00 → likely cause!
  - Upstream data source changed → likely cause!

**Root cause example**:
- CTR dropped 10% starting 2024-01-15 00:00
- item_price null rate jumped from <1% to 20%
- Correlated with upstream price feed failure
- Model performs poorly when price is missing

**Mitigation**:
- **Immediate**: Fill null prices with median (restore CTR to normal)
- **Short-term**: Rollback to previous model (if recent deployment)
- **Long-term**: Add data quality alert for price nulls (SLO: <1% null rate)

**Prevention**:
- Automated data quality checks before training
- Canary deployment (5% first, catch issue early)
- Rollback if metrics drop >5%

This is a data quality issue, not a model issue. The systematic approach helps identify the root cause quickly."

**Why this is Staff-level**:
- Systematic debugging (system → data → model)
- Quantifies everything (20% nulls, 10% CTR drop, 5% threshold)
- Multiple hypotheses tested (not jumping to conclusions)
- Connects symptoms to root cause (null prices → poor predictions)
- Proposes short-term and long-term fixes
- Discusses prevention (automated checks, canary deployment)

---

## Interview Anti-Patterns

❌ **Signals junior/mid-level thinking**:
- "I'd check the logs and restart the service"
- "Monitor average latency and error rate"
- "If metrics look bad, rollback immediately"
- "Set alerts for any metric change"

✅ **Signals Staff+ thinking**:
- "Systematic debugging: system health → data quality → model performance → training-serving skew"
- "Monitor p99 latency, feature null rates, KL divergence, online CTR relative to baseline"
- "Gradual rollout: shadow mode (0% user impact) → canary (5%) → full deployment (100%)"
- "Tiered alerts with actionable severity (critical = auto-rollback, medium = investigate within 1 hour)"

✅ **Signals Principal (L7) thinking**:
- "SLO framework affects org-wide capacity planning. Standardized SLOs (99.9% user-facing, 99% batch) enabled rightsizing 50 services, saved $3M/year in over-provisioning"
- "Centralized incident management decision: 5-person SRE team ($1.2M/year) vs distributed on-call (40 ML engineers × 10% time = $2M/year). Start distributed, centralize at 20+ services when on-call burden unsustainable"
- "Reliability investment follows power law: 99% → 99.9% costs 3×, 99.9% → 99.99% costs 10×. Most ML services don't justify 99.99% (batch jobs, internal tools). Reserve for revenue-critical paths (checkout, ads serving)"

---

## What Distinguishes Levels

**Senior (L5)**:
- Knows standard monitoring metrics (error rate, latency, CPU/memory)
- Can debug production issues with guidance
- Understands basic rollout strategies (canary, blue-green)
- Responds to incidents reactively

**Staff (L6)**:
- Designs ML-specific SLOs (model freshness, feature staleness, online metric performance)
- Debugs production issues systematically (system → data → model)
- Implements automated guardrails with statistical rigor (t-tests, distribution shift detection)
- Quantifies rollout risk (blast radius, rollback criteria)
- Proactive monitoring catches issues before user impact
- **Example**: "Designed 3-layer monitoring: Layer 1 (system health, 1-min intervals), Layer 2 (data quality, hourly KL divergence), Layer 3 (model performance, daily online CTR). Caught data quality regression within 1 hour (price feed failure), prevented $50K revenue loss."

**Principal (L7)**:
- Sets SLO standards across organization (standardized vs tiered)
- Designs incident management org structure (centralized vs distributed on-call)
- Decides when to invest in reliability tooling vs manual processes (cost-benefit analysis)
- Connects reliability levels to business risk and cost (99.9% vs 99.99% = 10× cost)
- Optimizes org-wide reliability spending (which services need what SLOs)
- **Example - SLO Framework Decision at Company X**:
  - **Context**: 50 ML services, no SLO standards, inconsistent reliability
  - **Problem**: Over-investing in batch jobs (99.99% SLO, wasted $2M/year), under-investing in user-facing (frequent outages)
  - **Solution**: Tiered SLO framework
    - Tier 1 (user-facing): 99.9% SLO, auto-rollback, 24/7 on-call
    - Tier 2 (internal tools): 99% SLO, business hours support
    - Tier 3 (batch jobs): 95% SLO, best-effort
  - **Impact**: Saved $3M/year by rightsizing batch job infrastructure. Improved user-facing reliability (99.5% → 99.9%). Reduced on-call burden 40% by removing low-risk services from 24/7 rotation.
  - **Organizational change**: 6 months to implement, required standardized monitoring platform and SRE team (5 people, $1.2M/year). Break-even at 12 months.
- **When NOT to over-invest in reliability**: "Most internal ML tools don't need 99.9% SLO. A/B test analysis dashboard can tolerate 95% uptime (batch job, business hours only). Over-investing wastes engineering time. Reserve high reliability for revenue-critical paths."

---

## Key Takeaways

1. **ML failures are silent**: No error codes, just bad predictions
2. **Monitor data quality**: Feature distributions, null rates, schema drift
3. **SLOs must include ML metrics**: Model freshness, online performance, feature staleness
4. **Debugging is systematic**: System health → data quality → model performance
5. **Gradual rollout is mandatory**: Canary → shadow → blue-green (catch failures early)
6. **Automated guardrails prevent disasters**: Auto-rollback on metric violations

**Staff-level principle**: Reliability for ML systems requires ML-specific observability (data quality monitoring, model performance tracking, training-serving skew detection) that traditional system monitoring misses. Silent failures (bad predictions, not error codes) require proactive monitoring with automated guardrails. Most failures occur at boundaries (data pipeline → feature store, feature store → serving, model → production).

**Principal-level principle**: At organizational scale, reliability is a resource allocation problem. Tiered SLO framework (99.9% for user-facing, 99% for internal tools, 95% for batch jobs) optimizes org-wide reliability spending—saves $3M/year by rightsizing infrastructure while maintaining UX. Centralized incident management (5-person SRE team, $1.2M/year) vs distributed on-call (40 engineers × 10% time = $2M/year) depends on service count and maturity. Start distributed (<20 services), centralize when on-call burden unsustainable. Key insight: reliability investment follows power law (99% → 99.9% = 3× cost, 99.9% → 99.99% = 10× cost). Most ML services don't justify 99.99% reliability. Reserve for revenue-critical paths.

**Interview relevance**: Reliability questions test **operational maturity** and **production experience**. High-frequency for Staff ML roles.

---

## How Reliability Connects to Other Components

### Reliability → [[../06-serving/README|Serving]]
**Connection**: SLOs for serving infrastructure determine capacity planning and rollout strategies

**Example**: Serving SLO (p99 <100ms, 99.9% availability) requires 3× capacity headroom for peak traffic. Gradual rollout (canary 5% → 25% → 100%) catches serving failures before full blast radius.

### Reliability ↔ [[../03-features/README|Features]]
**Connection**: Feature store availability directly affects serving reliability; monitoring feature staleness prevents silent failures

**Example**: Feature store outage → serving falls back to cached features (24h stale) → model performance degrades 15% → automated guardrails detect CTR drop → rollback. Prevented full outage by caching.

### Reliability ↔ [[../08-experimentation/README|Experimentation]]
**Connection**: Guardrails from experimentation infrastructure prevent bad models from causing production incidents

**Example**: A/B test guardrails (auto-rollback if revenue drops >2%) caught model regression within 2 hours, prevented $100K revenue loss. Same monitoring infrastructure used for experiments and production.

### Reliability → [[../02-data-layer/README|Data Layer]]
**Connection**: Data quality monitoring is the first layer of ML reliability; upstream data failures cascade to model failures

**Example**: Data pipeline monitoring detected schema drift (new null values) 30 minutes after upstream change. Auto-paused training pipeline, prevented training on corrupt data. Without data layer monitoring, would have deployed bad model 12 hours later.

---

← [[../00-index|Index]]
