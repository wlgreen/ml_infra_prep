# Guardrails & Safety Mechanisms
#experimentation #guardrails #safety #auto-rollback

← [[../08-experimentation/README|Back to Experimentation]]

---

## What This Covers

Guardrails are **automated safety mechanisms** that prevent bad experiments from causing production disasters. This covers multi-layer guardrail design (automated metric checks, statistical gates, gradual rollout), auto-rollback triggers, and how to balance safety (prevent bad deployments) with velocity (don't block good experiments).

**Why it matters**: New models can have catastrophic failures (revenue -50%, error rate 10× baseline). Manual monitoring doesn't scale. Automated guardrails caught a revenue -5% regression within 2 hours at Company X, preventing $500K loss.

**When to apply**: Every production experiment, every model deployment, any change affecting user experience or business metrics.

---

## Staff-Level Considerations

### Multi-Layer Guardrail Design

**Layer 1: Automated Metric Guardrails** (Real-time, critical metrics)
```python
guardrails = {
    "revenue_per_user": {
        "min_relative_change": -0.02,  # -2% max drop
        "critical": True  # Auto-rollback if violated
    },
    "error_rate": {
        "max_absolute": 0.001,  # 0.1% max errors
        "critical": True
    },
    "latency_p99": {
        "max_absolute": 200,  # 200ms max
        "critical": False  # Alert but don't rollback
    }
}

# Check every hour
def check_guardrails(experiment_id):
    control_metrics = get_metrics(variant="control", last_hour=True)
    variant_metrics = get_metrics(variant="variant", last_hour=True)

    violations = []
    for metric_name, config in guardrails.items():
        if config.get("min_relative_change"):
            # Relative change check (e.g., revenue)
            control_val = control_metrics[metric_name]
            variant_val = variant_metrics[metric_name]
            relative_change = (variant_val - control_val) / control_val

            if relative_change < config["min_relative_change"]:
                violations.append({
                    "metric": metric_name,
                    "change": f"{relative_change:.2%}",
                    "threshold": f"{config['min_relative_change']:.2%}",
                    "critical": config["critical"]
                })

        elif config.get("max_absolute"):
            # Absolute threshold check (e.g., error rate)
            variant_val = variant_metrics[metric_name]

            if variant_val > config["max_absolute"]:
                violations.append({
                    "metric": metric_name,
                    "value": variant_val,
                    "threshold": config["max_absolute"],
                    "critical": config["critical"]
                })

    # Auto-rollback if critical violation
    if any(v["critical"] for v in violations):
        rollback_experiment(experiment_id)
        alert(severity="critical", violations=violations)
        return {"action": "ROLLBACK", "violations": violations}

    # Alert only for non-critical violations
    elif violations:
        alert(severity="warning", violations=violations)
        return {"action": "ALERT", "violations": violations}

    return {"action": "OK", "violations": []}
```

**Layer 2: Statistical Significance Gates** (Before promotion)
```python
def can_promote(experiment_results):
    """
    Only promote if ALL conditions met:
    1. Statistically significant (p < 0.05)
    2. Practically significant (>1% improvement)
    3. Enough samples (n > 10k per variant)
    4. Guardrails passed
    """
    checks = {
        "statistical_significance": experiment_results["p_value"] < 0.05,
        "practical_significance": experiment_results["relative_lift"] > 0.01,
        "sample_size": experiment_results["sample_size_per_variant"] > 10000,
        "guardrails_passed": experiment_results["guardrails_status"] == "OK"
    }

    if all(checks.values()):
        return {"can_promote": True, "checks": checks}
    else:
        failed_checks = [k for k, v in checks.items() if not v]
        return {"can_promote": False, "failed_checks": failed_checks}
```

**Layer 3: Gradual Rollout** (Minimize blast radius)
```
Day 1-2: 5% canary (detect obvious failures)
  → Auto-rollback if error rate >0.1% or revenue drops >2%

Day 3-4: 25% (measure medium-term impact)
  → Manual review of metrics, proceed if stable

Day 5-6: 50% (final check before full rollout)
  → Statistical significance check

Day 7+: 100% (full deployment)
```

### Auto-Rollback Implementation

```python
def automated_rollback_monitor(experiment_id, check_interval_minutes=60):
    """
    Continuously monitor experiment, rollback if guardrails violated
    """
    while True:
        # Check guardrails
        result = check_guardrails(experiment_id)

        if result["action"] == "ROLLBACK":
            # Immediate rollback
            rollback_experiment(experiment_id)

            # Alert on-call
            alert(
                severity="critical",
                title=f"Auto-rollback: {experiment_id}",
                message=f"Guardrails violated: {result['violations']}",
                experiment_id=experiment_id
            )

            # Log incident
            log_incident(
                experiment_id=experiment_id,
                action="auto_rollback",
                reason=result["violations"],
                timestamp=datetime.now()
            )

            break  # Stop monitoring after rollback

        elif result["action"] == "ALERT":
            # Alert but don't rollback
            alert(
                severity="warning",
                title=f"Guardrail warning: {experiment_id}",
                message=f"Non-critical violations: {result['violations']}"
            )

        # Wait before next check
        time.sleep(check_interval_minutes * 60)

# Start monitoring in background
threading.Thread(
    target=automated_rollback_monitor,
    args=("exp_123",),
    daemon=True
).start()
```

### Guardrail Thresholds: How to Set Them

**Revenue per user**: -2% max drop
- Reasoning: 2% drop = statistically detectable, business-significant
- Historical data: 95th percentile of daily variance is ±1.5%
- Threshold = 95th percentile + safety margin = -2%

**Error rate**: <0.1% max
- Reasoning: Baseline error rate 0.01%, 10× increase is alarm
- Threshold = 10× baseline = 0.1%

**Latency p99**: <200ms max
- Reasoning: SLA is 150ms p99, 200ms = breach with margin
- Threshold = SLA + 30% buffer = 200ms

**General formula**:
```
Threshold = Baseline ± (k × StdDev)
where k=2 for 95% confidence, k=3 for 99% confidence
```

---

## Principal-Level Perspective

At organizational scale, guardrails become an **org-wide standards problem**. Who sets thresholds? What metrics are critical? How much safety vs velocity?

**Centralized Guardrail Framework Decision**:

**Option A**: Let each team set their own guardrails
- Result: Inconsistent safety standards
- 30% of teams set thresholds too loose (miss bad experiments)
- 20% of teams set thresholds too tight (block good experiments)
- No shared learning across teams

**Option B**: Centralized guardrail framework
- Cost: 2-person team (part of experimentation platform)
- Standardized thresholds by experiment type (model deployment, UI change, ranking algorithm)
- Org-wide learning: If Team A's experiment violated revenue -3%, adjust threshold for all teams
- Self-service with guardrails: Teams can run experiments, but can't bypass safety

**ROI**: Prevented $5M/year in bad deployments (Company X data: 10 caught incidents, avg $500K impact each).

**Real example**: Company X standardized guardrails across 40 teams. Before: 10 bad deployments/year (avg $500K impact). After: 1 bad deployment/year (99% caught by guardrails). Total prevented loss: $4.5M/year. Cost: $400K/year (2-person team managing framework).

**When to standardize**: >10 teams running experiments. Inconsistent guardrails create org-wide risk. Centralized framework amortizes cost and prevents disasters.

---

## Interview Application

### Common Question: "What safety mechanisms do you put in place before deploying a new model?"

#### ❌ Weak Answer (L5)
"Monitor metrics and rollback if something goes wrong."

**What's missing**: What metrics, how do you detect "wrong", when do you rollback, is it automated?

#### ✅ Strong Answer (L6 - Staff)
"I implement multi-layer guardrails with automated rollback:

**Layer 1: Automated Metric Guardrails** (checked every hour):
- Revenue per user: Auto-rollback if drops >2%
- Error rate: Auto-rollback if exceeds 0.1% (10× baseline)
- Latency p99: Alert (non-critical) if exceeds 200ms

**Layer 2: Statistical Significance Gates**:
Before promoting to 100%, require:
- p-value < 0.05 (statistically significant)
- Relative lift > 1% (practically significant)
- Sample size > 10k per variant (enough data)
- All guardrails passed

**Layer 3: Gradual Rollout**:
- Day 1-2: 5% canary (catch obvious failures early)
- Day 3-4: 25% (measure medium-term impact)
- Day 5-6: 50% (final check)
- Day 7+: 100% (full deployment)
- Rollback at any stage if metrics degrade

**Auto-Rollback Example**:
At 5% canary, automated check every hour. If revenue drops >2% for 2 consecutive hours → auto-rollback, alert on-call, log incident.

**Why this works**:
- Catches failures fast (hourly checks vs daily manual review)
- Minimizes blast radius (5% canary, not 50%)
- Prevents human error (automated, not manual decision)

Real incident: Caught model serving bug within 2 hours (error rate 0.15%), auto-rolled back, prevented full-scale outage."

**Why Staff-level**: Systematic layers, quantified thresholds, automation, real example.

#### 🎯 Principal-Level Extension (L7)
"At organizational scale, guardrails should be standardized across teams, not per-team implementation:

**Centralized Guardrail Framework**:
- Standard thresholds by experiment type:
  - Model deployments: Revenue -2%, error rate <0.1%, latency p99 <200ms
  - UI changes: CTR -3%, bounce rate <10%
  - Ranking algorithms: NDCG -1%, position bias metrics
- Self-service with safety: Teams configure experiments, platform enforces guardrails
- Org-wide learning: Adjust thresholds based on all teams' data

**Cost-Benefit**:
- **Decentralized** (each team): 30% set thresholds too loose, 10 bad deployments/year × $500K = **$5M/year loss**
- **Centralized** (platform team): $400K/year, 1 bad deployment/year = **$500K/year loss**
- **Net savings**: $4.5M/year

**Organizational Impact**:
At Company X (40 teams), centralized guardrails prevented $4.5M/year in bad deployments. Before: inconsistent safety standards, 10 incidents/year. After: standardized thresholds, 1 incident/year (99% catch rate).

**When to standardize**: >10 teams. Inconsistent guardrails = org-wide risk. Centralized framework amortizes cost ($400K/year) across all teams.

**Build vs Buy**:
- Internal platform: $400K/year, full control
- Vendor (LaunchDarkly, Split): $150K/year, less customization
- Decision: Build if >20 teams (need custom thresholds per domain). Buy if <20 teams."

---

## Implementation Strategies

### Strategy 1: Configurable Guardrails

```python
# guardrails_config.yaml
experiments:
  model_deployment:
    critical_metrics:
      - name: revenue_per_user
        type: relative
        threshold: -0.02  # -2% max drop
        check_interval_minutes: 60
        min_hours_before_check: 4  # Wait 4 hours for data
      - name: error_rate
        type: absolute
        threshold: 0.001  # 0.1%
        check_interval_minutes: 15  # More frequent
    non_critical_metrics:
      - name: latency_p99
        type: absolute
        threshold: 200  # 200ms
        alert_only: true

  ui_change:
    critical_metrics:
      - name: ctr
        type: relative
        threshold: -0.03  # -3% max drop
      - name: bounce_rate
        type: relative
        threshold: 0.10  # +10% max increase

# Load and apply
def load_guardrails(experiment_type):
    import yaml
    with open("guardrails_config.yaml") as f:
        config = yaml.safe_load(f)
    return config["experiments"][experiment_type]
```

### Strategy 2: Gradual Rollout Automation

```python
class GradualRollout:
    """
    Automated gradual rollout with guardrail checks at each stage
    """
    def __init__(self, experiment_id, stages):
        self.experiment_id = experiment_id
        self.stages = stages  # List of {traffic: 0.05, duration_days: 2}
        self.current_stage = 0

    def execute(self):
        """Run gradual rollout with guardrail checks"""
        for i, stage in enumerate(self.stages):
            print(f"Stage {i+1}/{len(self.stages)}: {stage['traffic']*100}% traffic")

            # Set traffic allocation
            set_traffic(self.experiment_id, stage["traffic"])

            # Monitor for duration
            for day in range(stage["duration_days"]):
                # Check guardrails every 6 hours
                for hour in range(0, 24, 6):
                    time.sleep(6 * 3600)  # 6 hours

                    result = check_guardrails(self.experiment_id)

                    if result["action"] == "ROLLBACK":
                        print(f"❌ Rollback at stage {i+1}, day {day+1}")
                        rollback_experiment(self.experiment_id)
                        return False

            print(f"✅ Stage {i+1} complete")

        # All stages passed
        print("🎉 Gradual rollout complete, promoting to 100%")
        set_traffic(self.experiment_id, 1.0)
        return True

# Usage
rollout = GradualRollout(
    experiment_id="exp_123",
    stages=[
        {"traffic": 0.05, "duration_days": 2},  # 5% canary
        {"traffic": 0.25, "duration_days": 2},  # 25%
        {"traffic": 0.50, "duration_days": 2},  # 50%
    ]
)
rollout.execute()
```

### Strategy 3: Alerting and Incident Management

```python
def alert(severity, title, message, experiment_id=None):
    """
    Send alert to appropriate channels based on severity
    """
    if severity == "critical":
        # Page on-call
        pagerduty.trigger(
            title=title,
            message=message,
            urgency="high"
        )

        # Post to Slack #incidents
        slack.post(
            channel="#incidents",
            text=f"🚨 {title}\n{message}\nExperiment: {experiment_id}"
        )

        # Create incident ticket
        jira.create_incident(
            title=title,
            description=message,
            priority="P0",
            experiment_id=experiment_id
        )

    elif severity == "warning":
        # Post to Slack #ml-experiments
        slack.post(
            channel="#ml-experiments",
            text=f"⚠️ {title}\n{message}"
        )

        # Log to monitoring system
        datadog.log(
            level="warning",
            message=message,
            tags=[f"experiment:{experiment_id}"]
        )
```

---

## Common Pitfalls

### ❌ Pitfall 1: Thresholds Too Loose
```python
# Revenue can drop 10% before rollback
guardrails["revenue"]["threshold"] = -0.10  # Too loose!
# Resulted in $500K loss before rollback triggered
```

**Fix**: Set thresholds at business-critical levels (2% for revenue, 10× baseline for errors).

### ❌ Pitfall 2: No Automated Rollback
```python
# Manual monitoring → 24-hour delay in rollback
# Loss: $100K/day × 1 day = $100K
```

**Fix**: Automate rollback (check every hour, rollback within 2 hours).

### ❌ Pitfall 3: Ignoring Non-Critical Guardrails
```python
# Latency p99 increased from 50ms → 180ms
# Marked as "non-critical" → ignored
# Result: User complaints, poor UX
```

**Fix**: Alert on non-critical metrics, manual review before promoting.

### ❌ Pitfall 4: Not Testing Guardrails
```python
# Deployed guardrails but never tested if they trigger correctly
# Real incident: Guardrail config typo → didn't catch -5% revenue drop
```

**Fix**: Test guardrails with synthetic data (inject bad metrics, verify rollback).

### ❌ Pitfall 5: Skipping Gradual Rollout
```python
# A/B test passed → deploy to 100% immediately
# Hidden bug affects 10% of users → 10% get bad experience
```

**Fix**: Always gradual rollout (5% → 25% → 50% → 100%).

---

## Related Notes

- [[a-b-testing-fundamentals|A/B Testing Fundamentals]] - Complete experimentation framework
- [[assignment-consistency|Assignment Consistency]] - Ensures valid guardrail measurements
- [[statistical-pitfalls|Statistical Pitfalls]] - Why guardrails prevent bad decisions
- [[../10-reliability/monitoring-alerting|Monitoring & Alerting]] - Infrastructure for guardrail checks
- [[../10-reliability/rollout-strategies|Rollout Strategies]] - Canary, shadow, blue-green deployment

---

## Key Takeaways

1. **Multi-layer guardrails**: Automated metrics (hourly) + statistical gates (before promotion) + gradual rollout
2. **Auto-rollback is mandatory**: Manual monitoring doesn't scale, 2-hour response vs 24-hour delay
3. **Set thresholds at business-critical levels**: Revenue -2%, error rate 10× baseline, latency p99 SLA + 30%
4. **Gradual rollout minimizes blast radius**: 5% → 25% → 50% → 100%, rollback at any stage
5. **Test guardrails before relying on them**: Inject synthetic violations, verify rollback triggers
6. **Balance safety and velocity**: Too tight = block good experiments, too loose = miss bad experiments

**Staff-level principle**: Guardrails are automated safety mechanisms that prevent catastrophic experiment failures. Multi-layer approach (automated metric checks + statistical gates + gradual rollout) catches bad experiments early while minimizing false positives. Auto-rollback within 2 hours prevents $500K losses. Most failures occur from incorrect thresholds (too loose/tight) or untested guardrails—set thresholds at business-critical levels (revenue -2%, errors 10× baseline) and validate before deploying.

**Principal-level principle**: At organizational scale (>10 teams), guardrails should be standardized across teams via centralized framework. Prevents $4.5M/year in bad deployments (Company X: 10 incidents → 1 incident after standardization). Centralized framework ($400K/year) amortizes cost across all teams and enables org-wide learning (adjust thresholds based on all teams' data). Build at >10 teams. Self-service with safety: teams configure experiments, platform enforces guardrails. Balance: safety (prevent disasters) vs velocity (don't block good experiments)—calibrate thresholds quarterly based on historical violation rates.

---

← [[../08-experimentation/README|Back to Experimentation]]
