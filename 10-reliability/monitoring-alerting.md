# Monitoring & Alerting for ML Systems
#reliability #monitoring #alerting #observability

← [[../10-reliability/README|Back to Reliability]]

---

## What This Covers

Effective monitoring catches issues before users complain. For ML systems, this requires 3 layers: system health (real-time), data quality (hourly), and model performance (daily). Poor alerting causes either alert fatigue (too many false positives) or missed incidents (too few alerts). This covers how to design tiered monitoring with actionable alerts that balance coverage and noise.

**Why it matters**: Company X had 200 alerts/day, engineers ignored 95%. Missed critical model degradation (-20% CTR) for 3 days because alert was buried in noise. Cost: $300K revenue loss.

**When to apply**: Design monitoring before launch. Budget 20% of reliability engineering time on alert tuning (reduce false positives).

---

## Staff-Level Considerations

### The Three-Layer Monitoring Strategy

**Layer 1: System Health** (real-time, 1-minute intervals)
- **What**: Infrastructure metrics (QPS, latency, errors, CPU/memory)
- **Why**: Catch immediate failures (crashes, timeouts)
- **Alert latency**: <5 minutes from failure to alert

**Layer 2: Data Quality** (hourly)
- **What**: Feature distributions, null rates, schema validation
- **Why**: Catch silent data degradation (upstream pipeline failures)
- **Alert latency**: <1 hour from data quality drop

**Layer 3: Model Performance** (daily)
- **What**: Online metrics (CTR, conversion), calibration, drift
- **Why**: Catch gradual model degradation (staleness, concept drift)
- **Alert latency**: <24 hours from performance drop

---

## Layer 1: System Health Monitoring (Real-Time)

**Critical metrics**:

```python
class SystemHealthMonitor:
    def __init__(self):
        self.alert_thresholds = {
            "error_rate": {
                "critical": 0.01,  # >1% errors
                "high": 0.005,     # >0.5% errors
                "medium": 0.001,   # >0.1% errors
            },
            "latency_p99_ms": {
                "critical": 500,   # >500ms
                "high": 200,       # >200ms
                "medium": 150,     # >150ms
            },
            "cpu_utilization": {
                "high": 0.90,      # >90%
                "medium": 0.80,    # >80%
            },
            "memory_utilization": {
                "high": 0.90,      # >90%
                "medium": 0.80,    # >80%
            },
        }

    def check_system_health(self):
        """Monitor system metrics every minute"""
        metrics = self.collect_metrics()
        alerts = []

        # Check error rate
        if metrics["error_rate"] > self.alert_thresholds["error_rate"]["critical"]:
            alerts.append({
                "severity": "critical",
                "metric": "error_rate",
                "value": f"{metrics['error_rate']:.2%}",
                "threshold": f"{self.alert_thresholds['error_rate']['critical']:.2%}",
                "action": "Auto-rollback triggered. Investigate immediately.",
                "runbook": "https://wiki/runbooks/high-error-rate"
            })
        elif metrics["error_rate"] > self.alert_thresholds["error_rate"]["high"]:
            alerts.append({
                "severity": "high",
                "metric": "error_rate",
                "value": f"{metrics['error_rate']:.2%}",
                "action": "Check recent deployments, review error logs",
            })

        # Check latency
        if metrics["latency_p99"] > self.alert_thresholds["latency_p99_ms"]["critical"]:
            alerts.append({
                "severity": "critical",
                "metric": "latency_p99",
                "value": f"{metrics['latency_p99']:.0f}ms",
                "threshold": f"{self.alert_thresholds['latency_p99_ms']['critical']}ms",
                "action": "Users timing out. Check feature store latency, model inference time.",
                "runbook": "https://wiki/runbooks/high-latency"
            })

        # Check CPU/memory
        if metrics["cpu_utilization"] > self.alert_thresholds["cpu_utilization"]["high"]:
            alerts.append({
                "severity": "high",
                "metric": "cpu_utilization",
                "value": f"{metrics['cpu_utilization']:.0%}",
                "action": "Scale up instances (CPU bottleneck). Check for traffic spike.",
            })

        # Send alerts
        for alert in alerts:
            self.send_alert(alert)

        return alerts

    def collect_metrics(self):
        """Collect current system metrics"""
        total_requests = count_requests(last_minutes=1)
        errors = count_errors(last_minutes=1)
        latencies = get_latencies(last_minutes=1)

        return {
            "qps": total_requests / 60,
            "error_rate": errors / total_requests if total_requests > 0 else 0,
            "latency_p50": np.percentile(latencies, 50),
            "latency_p99": np.percentile(latencies, 99),
            "cpu_utilization": get_cpu_utilization(),
            "memory_utilization": get_memory_utilization(),
        }
```

**Dashboard layout**:
```
System Health Dashboard (1-min refresh)
┌─────────────────────────────────────────────┐
│ QPS: 10,234 ▲ 12%                           │
│ Error Rate: 0.05% ✅ (threshold: 0.1%)      │
│ Latency p99: 87ms ✅ (threshold: 150ms)     │
│ CPU: 65% ✅ (threshold: 80%)                │
│ Memory: 72% ✅ (threshold: 80%)             │
└─────────────────────────────────────────────┘

Recent Alerts:
• [CRITICAL] 10:23 AM - Error rate 1.2% (threshold 1.0%)
  → Auto-rollback triggered
• [HIGH] 09:15 AM - Latency p99 220ms (threshold 200ms)
  → Resolved: Scaled to 10 instances
```

---

## Layer 2: Data Quality Monitoring (Hourly)

**Critical metrics**:

```python
class DataQualityMonitor:
    def __init__(self):
        self.baseline_stats = self.load_baseline_stats()  # From training data

    def check_data_quality(self):
        """Monitor feature quality every hour"""
        recent_data = self.get_recent_serving_data(hours=1)
        alerts = []

        for feature_name in self.get_critical_features():
            # Check 1: Null rate
            current_null_rate = recent_data[feature_name].isnull().mean()
            baseline_null_rate = self.baseline_stats[feature_name]["null_rate"]

            if current_null_rate > baseline_null_rate * 3:  # 3× increase
                alerts.append({
                    "severity": "high",
                    "metric": "null_rate",
                    "feature": feature_name,
                    "current": f"{current_null_rate:.2%}",
                    "baseline": f"{baseline_null_rate:.2%}",
                    "action": "Data pipeline broken. Check upstream data source.",
                    "runbook": "https://wiki/runbooks/data-quality"
                })

            # Check 2: Distribution shift (KL divergence)
            if not recent_data[feature_name].isnull().all():
                current_dist = recent_data[feature_name].dropna()
                baseline_dist = self.baseline_stats[feature_name]["distribution"]

                kl_div = self.compute_kl_divergence(current_dist, baseline_dist)

                if kl_div > 0.10:  # Significant shift
                    alerts.append({
                        "severity": "medium",
                        "metric": "distribution_shift",
                        "feature": feature_name,
                        "kl_divergence": f"{kl_div:.3f}",
                        "action": "Feature distribution changed. Check for new traffic source or upstream changes.",
                    })

            # Check 3: Out-of-range values
            if len(recent_data[feature_name].dropna()) > 0:
                current_min = recent_data[feature_name].min()
                current_max = recent_data[feature_name].max()
                baseline_min = self.baseline_stats[feature_name]["min"]
                baseline_max = self.baseline_stats[feature_name]["max"]

                if current_min < baseline_min * 0.5 or current_max > baseline_max * 2:
                    alerts.append({
                        "severity": "medium",
                        "metric": "out_of_range",
                        "feature": feature_name,
                        "current_range": f"[{current_min}, {current_max}]",
                        "baseline_range": f"[{baseline_min}, {baseline_max}]",
                        "action": "Values outside expected range. Validate data source.",
                    })

        for alert in alerts:
            self.send_alert(alert)

        return alerts

    def compute_kl_divergence(self, p, q):
        """Compute KL divergence between two distributions"""
        # Discretize into bins
        bins = np.linspace(min(p.min(), q.min()), max(p.max(), q.max()), 20)
        p_hist, _ = np.histogram(p, bins=bins, density=True)
        q_hist, _ = np.histogram(q, bins=bins, density=True)

        # Add small epsilon to avoid log(0)
        p_hist = p_hist + 1e-10
        q_hist = q_hist + 1e-10

        # Normalize
        p_hist = p_hist / p_hist.sum()
        q_hist = q_hist / q_hist.sum()

        # KL divergence
        kl = np.sum(p_hist * np.log(p_hist / q_hist))

        return kl
```

**Dashboard layout**:
```
Data Quality Dashboard (hourly refresh)
┌──────────────────────────────────────────────┐
│ Feature Quality (last hour)                  │
├──────────────────────────────────────────────┤
│ user_age                                     │
│   Null rate: 0.2% ✅ (baseline: 0.1%)       │
│   KL divergence: 0.02 ✅ (threshold: 0.10)  │
│                                              │
│ item_price                                   │
│   Null rate: 15.3% ❌ (baseline: 0.5%)      │
│   KL divergence: 0.35 ❌                     │
│   → ALERT: Data pipeline broken             │
│                                              │
│ user_country                                 │
│   Null rate: 0.1% ✅                         │
│   KL divergence: 0.08 ✅                     │
└──────────────────────────────────────────────┘
```

---

## Layer 3: Model Performance Monitoring (Daily)

**Critical metrics**:

```python
class ModelPerformanceMonitor:
    def __init__(self):
        self.baseline_metrics = self.load_baseline_metrics()

    def check_model_performance(self):
        """Monitor model performance daily"""
        alerts = []

        # Check 1: Online CTR degradation
        current_ctr = self.get_online_ctr(days=7)
        baseline_ctr = self.baseline_metrics["ctr"]

        relative_change = (current_ctr - baseline_ctr) / baseline_ctr

        if relative_change < -0.10:  # >10% drop
            alerts.append({
                "severity": "critical",
                "metric": "online_ctr",
                "current": f"{current_ctr:.3%}",
                "baseline": f"{baseline_ctr:.3%}",
                "change": f"{relative_change:.1%}",
                "action": "Model performance degraded significantly. Check data quality, model staleness, training-serving skew.",
                "runbook": "https://wiki/runbooks/ctr-drop"
            })
        elif relative_change < -0.05:  # >5% drop
            alerts.append({
                "severity": "high",
                "metric": "online_ctr",
                "current": f"{current_ctr:.3%}",
                "baseline": f"{baseline_ctr:.3%}",
                "change": f"{relative_change:.1%}",
                "action": "CTR declining. Monitor closely. Consider retraining.",
            })

        # Check 2: Model calibration
        recent_predictions = self.get_recent_predictions(days=7)
        predicted_ctr = np.mean([p["predicted_prob"] for p in recent_predictions])
        observed_ctr = np.mean([p["clicked"] for p in recent_predictions])

        calibration_error = abs(predicted_ctr - observed_ctr)

        if calibration_error > 0.10:  # >10% error
            alerts.append({
                "severity": "high",
                "metric": "calibration_error",
                "predicted": f"{predicted_ctr:.3%}",
                "observed": f"{observed_ctr:.3%}",
                "error": f"{calibration_error:.3%}",
                "action": "Model poorly calibrated (concept drift suspected). Retrain model.",
            })

        # Check 3: Model staleness
        model_age_days = (datetime.now() - self.get_model_training_time()).days

        if model_age_days > 14:  # >2 weeks old
            alerts.append({
                "severity": "medium",
                "metric": "model_staleness",
                "age_days": model_age_days,
                "action": f"Model is {model_age_days} days old. Schedule retraining.",
            })

        for alert in alerts:
            self.send_alert(alert)

        return alerts
```

---

## Alert Fatigue Prevention

**Problem**: Too many alerts → engineers ignore all alerts → miss critical incidents

**Solution**: Tiered severity + actionable alerts only

### Severity Tiers

```python
class AlertSeverityTiers:
    CRITICAL = {
        "description": "User-facing impact NOW",
        "examples": [
            "Error rate >1%",
            "Latency p99 >500ms",
            "CTR drop >10%"
        ],
        "response_time": "Immediate (<5 min)",
        "action": "Auto-rollback + page on-call",
        "frequency_limit": "No limit (always alert)"
    }

    HIGH = {
        "description": "Will impact users soon",
        "examples": [
            "Error rate 0.5-1%",
            "Latency p99 200-500ms",
            "Data quality degraded"
        ],
        "response_time": "Within 1 hour",
        "action": "Alert on-call, no auto-rollback",
        "frequency_limit": "Max 1 alert per hour (aggregate)"
    }

    MEDIUM = {
        "description": "Investigate during business hours",
        "examples": [
            "CPU >80%",
            "Model >14 days old",
            "Distribution shift detected"
        ],
        "response_time": "Within 24 hours",
        "action": "Create ticket, no page",
        "frequency_limit": "Max 1 alert per 6 hours"
    }

    LOW = {
        "description": "FYI only",
        "examples": [
            "Feature staleness 12h (threshold 24h)",
            "Minor calibration drift"
        ],
        "response_time": "Best effort",
        "action": "Dashboard only, no alert",
        "frequency_limit": "No alerts sent"
    }
```

### Actionable Alerts

Every alert must answer:
1. **What is broken?** (metric name + current value)
2. **Why does it matter?** (user impact)
3. **What should I do?** (specific action)
4. **Where can I learn more?** (runbook link)

```python
# ❌ BAD ALERT (not actionable)
alert = {
    "message": "Metric XYZ is high",
    "value": 0.123
}

# ✅ GOOD ALERT (actionable)
alert = {
    "severity": "critical",
    "metric": "error_rate",
    "current_value": "1.2%",
    "threshold": "1.0%",
    "impact": "1.2% of users seeing errors (120 errors/min at 10k QPS)",
    "action": "Auto-rollback triggered to previous version. Investigate error logs for root cause.",
    "runbook": "https://wiki/runbooks/high-error-rate",
    "dashboard": "https://grafana/system-health",
    "recent_changes": [
        "Model v123 deployed 10 min ago",
        "Feature pipeline updated 1 hour ago"
    ]
}
```

### Alert Aggregation

```python
class AlertAggregator:
    def __init__(self):
        self.recent_alerts = {}  # Track recent alerts

    def should_send_alert(self, alert):
        """Prevent alert spam via aggregation"""
        alert_key = f"{alert['metric']}_{alert['severity']}"

        # Check if we recently sent this alert
        if alert_key in self.recent_alerts:
            last_sent = self.recent_alerts[alert_key]
            time_since_last = (datetime.now() - last_sent).total_seconds()

            # Frequency limits by severity
            if alert["severity"] == "critical":
                min_interval = 0  # No limit (always send)
            elif alert["severity"] == "high":
                min_interval = 3600  # Max 1/hour
            elif alert["severity"] == "medium":
                min_interval = 6 * 3600  # Max 1/6 hours
            else:
                return False  # Don't send LOW severity

            if time_since_last < min_interval:
                return False  # Too soon, skip

        # Send alert
        self.recent_alerts[alert_key] = datetime.now()
        return True
```

---

## Principal-Level Perspective

At organizational scale, monitoring becomes a platform problem. Do teams build custom dashboards (duplicate work) or adopt centralized observability platform?

**Real example - Company X (50 ML services)**:

**Before centralization**:
- Each team builds custom monitoring
- Inconsistent: Some teams monitor data quality, others don't
- Alert fatigue: 200 alerts/day, 95% ignored
- Cost: 50 teams × $150K/year = $7.5M/year (eng time)
- Missed incidents: 15 critical incidents/year, avg $200K/incident = $3M/year

**After centralized ML observability platform**:
- 4-person team builds shared platform ($800K/year)
- Standardized 3-layer monitoring (system, data, model)
- Tiered alerts (critical/high/medium) with auto-aggregation
- Cost: $800K platform + $1.5M per-team integration = $2.3M/year
- Incidents: 3 critical incidents/year, avg $50K/incident = $150K/year (caught early)

**ROI**: ($7.5M + $3M) - ($2.3M + $0.15M) = $8.05M/year savings

**When to centralize**: >10 ML services. Standard platform provides:
1. Pre-built dashboards (system health, data quality, model performance)
2. Tiered alerting (critical/high/medium with auto-aggregation)
3. Alert routing (PagerDuty integration, on-call schedules)
4. Runbook templates (standardized debugging workflows)

**Key insight**: Monitoring failures are systematic—every team needs same 3 layers (system, data, model). Centralized platform prevents alert fatigue (200 alerts/day → 10 alerts/day via aggregation) and catches 95% of incidents vs 30% with per-team monitoring.

---

## Related Notes

1. [[slo-sli-design|SLI/SLO Design]] - What metrics to monitor
2. [[ml-failure-modes|ML Failure Modes]] - What can go wrong (guides alert design)
3. [[debugging-ml-issues|Debugging ML Issues]] - How to respond to alerts
4. [[../08-experimentation/guardrails-safety|Guardrails & Safety]] - Automated rollback on alerts
5. [[../02-data-layer/data-quality-validation|Data Quality]] - Layer 2 monitoring details

---

## Key Takeaways

1. **Three layers required**: System (real-time), data quality (hourly), model performance (daily)
2. **Tiered severity prevents alert fatigue**: Critical (page immediately), high (1-hour response), medium (24-hour)
3. **Every alert must be actionable**: What's broken, why it matters, what to do, where to learn more
4. **Alert aggregation reduces noise**: Max 1/hour for high severity, max 1/6h for medium
5. **Traditional monitoring insufficient**: System metrics (latency, errors) miss 80% of ML failures (data quality, model drift)

**Staff principle**: Effective ML monitoring requires 3 layers—system health (catch crashes), data quality (catch silent data degradation), model performance (catch gradual model drift). Traditional monitoring (error rate, latency) misses most ML failures. Tiered alerting (critical/high/medium) with aggregation prevents alert fatigue (200 alerts/day → 10/day). Every alert must be actionable (specific action + runbook), not just "metric XYZ is high."

**Principal principle**: At scale (>10 services), centralized ML observability platform saves $8M/year vs per-team monitoring. Alert fatigue is systematic—inconsistent alerting causes 95% of alerts to be ignored, missing $3M/year in incidents. Standardized 3-layer monitoring + tiered alerts + auto-aggregation reduces noise 95% while catching incidents 3× faster (2 hours vs 3 days). Platform cost ($800K/year) << duplicate work cost ($7.5M/year).

---

← [[../10-reliability/README|Back to Reliability]]
