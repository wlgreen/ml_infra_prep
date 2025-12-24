# Rollout Strategies for ML Models
#reliability #deployment #canary #blue-green #shadow

← [[../10-reliability/README|Back to Reliability]]

---

## What This Covers

Never deploy models straight to 100% traffic—gradual rollout catches failures early and limits blast radius. This covers three core strategies (canary, shadow, blue-green), when to use each, automated rollback criteria, and rollout timelines. The key tradeoff: Speed vs safety vs infrastructure cost.

**Why it matters**: Company X deployed model directly to 100% → error rate spiked to 5% → $200K revenue lost in 10 minutes before manual rollback. Canary deployment (5% first) would have caught issue with $10K impact, 95% less damage.

**When to apply**: Every model deployment. Budget 2-5 days for gradual rollout (canary: Day 1-2, expand: Day 3-5) vs instant 100% deployment.

---

## Staff-Level Considerations

### The Three Core Strategies

| Strategy | Traffic Exposure | Detection Method | Rollback Speed | Infrastructure Cost | When to Use |
|----------|-----------------|------------------|----------------|---------------------|-------------|
| **Shadow** | 0% (no user impact) | Offline comparison | N/A (not serving) | 2× (both models run) | Pre-deployment validation |
| **Canary** | 5% → 25% → 50% → 100% | Real user metrics | Fast (traffic shift) | 1× (one model at a time) | Standard deployments |
| **Blue-Green** | 0% → 100% (instant switch) | Health checks first | Instant (flip switch) | 2× (both versions deployed) | Critical updates, need instant rollback |

---

## Strategy 1: Canary Deployment

**Concept**: Gradually increase traffic to new model, monitor metrics, rollback if issues.

### Rollout Timeline

```
Day 0: Pre-deployment checks
  - Shadow mode validation (offline comparison)
  - Load testing (can it handle traffic?)
  - Automated tests pass

Day 1: 5% canary
  - Purpose: Detect obvious failures (crashes, high error rate)
  - Duration: 24 hours
  - Automated rollback if: error_rate >1%, latency_p99 >200ms
  - Manual review: Check metrics hourly

Day 2-3: 25% canary
  - Purpose: Measure medium-term impact (CTR, conversion)
  - Duration: 48 hours
  - Statistical significance: Need N>10k samples per variant
  - Manual review: Compare metrics (CTR, revenue) vs control

Day 4-5: 50% canary
  - Purpose: Final validation before full rollout
  - Duration: 48 hours
  - Check: No metric degradation, guardrails pass

Day 6: 100% rollout
  - Full deployment
  - Continue monitoring for 7 days (ensure no delayed effects)
```

### Implementation

```python
class CanaryDeployment:
    def __init__(self, model_id_new, model_id_control):
        self.model_new = model_id_new
        self.model_control = model_id_control
        self.canary_percentage = 0  # Start at 0%

    def assign_model(self, user_id):
        """Assign user to canary or control model"""
        # Deterministic hash-based assignment
        hash_value = int(hashlib.md5(user_id.encode()).hexdigest(), 16)
        bucket = hash_value % 100  # 0-99

        if bucket < self.canary_percentage:
            return self.model_new
        else:
            return self.model_control

    def increase_canary_traffic(self, target_percentage):
        """Gradually increase canary traffic"""
        if self.check_canary_health():
            self.canary_percentage = target_percentage
            log(f"Increased canary to {target_percentage}%")
        else:
            self.rollback()
            alert(severity="critical", message="Canary health check failed, rolled back")

    def check_canary_health(self):
        """Automated health checks for canary"""
        canary_metrics = self.get_metrics(variant="canary")
        control_metrics = self.get_metrics(variant="control")

        # Check 1: Error rate
        if canary_metrics["error_rate"] > 0.01:  # >1%
            alert(severity="critical", message=f"Canary error rate {canary_metrics['error_rate']:.2%}")
            return False

        # Check 2: Latency p99
        if canary_metrics["latency_p99"] > 200:  # >200ms
            alert(severity="high", message=f"Canary latency p99 {canary_metrics['latency_p99']:.0f}ms")
            return False

        # Check 3: CTR degradation
        ctr_relative = canary_metrics["ctr"] / control_metrics["ctr"]
        if ctr_relative < 0.95:  # >5% drop
            alert(severity="high", message=f"Canary CTR {ctr_relative:.1%} of control")
            return False

        # All checks passed
        return True

    def rollback(self):
        """Rollback canary to 0%"""
        self.canary_percentage = 0
        log("Rolled back canary to 0%")
```

### Automated Rollback Criteria

```python
ROLLBACK_CRITERIA = {
    "critical_immediate": [
        {"metric": "error_rate", "threshold": 0.01, "comparison": ">"},  # >1%
        {"metric": "latency_p99", "threshold": 500, "comparison": ">"},  # >500ms
        {"metric": "crashes", "threshold": 1, "comparison": ">"},  # Any crash
    ],
    "high_within_1hour": [
        {"metric": "latency_p99", "threshold": 200, "comparison": ">"},  # >200ms
        {"metric": "ctr_relative", "threshold": 0.95, "comparison": "<"},  # <95% of control
        {"metric": "revenue_per_user_relative", "threshold": 0.98, "comparison": "<"},  # <98% of control
    ],
    "medium_review_required": [
        {"metric": "ctr_relative", "threshold": 0.97, "comparison": "<"},  # <97% of control
        {"metric": "null_feature_rate", "threshold": 0.05, "comparison": ">"},  # >5% nulls
    ]
}

def check_rollback_criteria(canary_metrics, control_metrics):
    """Check if rollback required"""
    for criterion in ROLLBACK_CRITERIA["critical_immediate"]:
        if evaluate_criterion(canary_metrics, criterion):
            rollback_immediately()
            return

    for criterion in ROLLBACK_CRITERIA["high_within_1hour"]:
        if evaluate_criterion(canary_metrics, criterion):
            alert(severity="high", message="Canary may need rollback, reviewing")
            # Human reviews within 1 hour, decides to rollback or continue
            return
```

**Pros**:
- Low blast radius (5% exposure first)
- Fast detection (24-48 hours per stage)
- Low infrastructure cost (1 model version at a time)

**Cons**:
- Slow (5-6 days for full rollout)
- Requires traffic splitting logic

---

## Strategy 2: Shadow Deployment

**Concept**: Run new model in parallel with production model, but don't serve new model's predictions to users. Compare offline.

### Implementation

```python
class ShadowDeployment:
    def __init__(self, production_model, shadow_model):
        self.production_model = production_model
        self.shadow_model = shadow_model

    def serve_request(self, user_id, context):
        """Serve production model, log shadow model predictions"""

        # Get predictions from both models (parallel)
        production_pred = self.production_model.predict(user_id, context)
        shadow_pred = self.shadow_model.predict(user_id, context)  # Not served!

        # Log shadow prediction for offline comparison
        log_shadow_prediction(
            user_id=user_id,
            production_pred=production_pred,
            shadow_pred=shadow_pred,
            timestamp=now()
        )

        # Serve production model only (zero user impact)
        return production_pred

    def evaluate_shadow(self):
        """Offline comparison of shadow vs production"""
        shadow_logs = get_shadow_logs(last_days=7)

        metrics = {
            "prediction_agreement": 0,
            "shadow_latency_p99": 0,
            "shadow_error_rate": 0,
        }

        # Check 1: Prediction agreement
        agreements = [
            1 if abs(log["production_pred"] - log["shadow_pred"]) < 0.01 else 0
            for log in shadow_logs
        ]
        metrics["prediction_agreement"] = np.mean(agreements)

        # Check 2: Shadow model latency
        latencies = [log["shadow_latency"] for log in shadow_logs]
        metrics["shadow_latency_p99"] = np.percentile(latencies, 99)

        # Check 3: Shadow model error rate
        errors = [1 if log.get("shadow_error") else 0 for log in shadow_logs]
        metrics["shadow_error_rate"] = np.mean(errors)

        # Decision: Proceed to canary?
        if metrics["shadow_error_rate"] < 0.001 and metrics["shadow_latency_p99"] < 150:
            return {
                "decision": "PROCEED_TO_CANARY",
                "metrics": metrics
            }
        else:
            return {
                "decision": "FIX_SHADOW_ISSUES",
                "metrics": metrics
            }
```

**Pros**:
- Zero user impact (safe to test)
- Validates latency, error rate, feature parity
- Catches training-serving skew before serving

**Cons**:
- 2× infrastructure cost (both models running)
- Can't measure online metrics (CTR, conversion)
- Requires offline join (predictions → labels)

**When to use**: Pre-deployment validation before canary. Run shadow for 3-7 days, validate latency/errors, then proceed to canary.

---

## Strategy 3: Blue-Green Deployment

**Concept**: Maintain two identical production environments (Blue = current, Green = new). Switch traffic instantly.

### Implementation

```python
class BlueGreenDeployment:
    def __init__(self):
        self.blue_version = "model_v1"  # Current production
        self.green_version = "model_v2"  # New version
        self.active_version = "blue"  # Currently serving blue

    def deploy_green(self):
        """Deploy green version (0% traffic)"""
        # Deploy model_v2 to green environment
        deploy_model(self.green_version, environment="green")

        # Run health checks on green (before sending traffic)
        if not self.health_check_green():
            alert(severity="high", message="Green health check failed, deployment aborted")
            return False

        log("Green version deployed and healthy (0% traffic)")
        return True

    def health_check_green(self):
        """Health checks on green before switching traffic"""
        # Send synthetic test traffic to green
        test_results = send_test_traffic(environment="green", num_requests=1000)

        checks = {
            "error_rate": test_results["error_rate"] < 0.001,  # <0.1%
            "latency_p99": test_results["latency_p99"] < 150,  # <150ms
            "model_loaded": test_results["model_loaded"],  # Model initialized
        }

        return all(checks.values())

    def switch_to_green(self):
        """Switch traffic from blue to green"""
        if not self.health_check_green():
            alert(severity="critical", message="Cannot switch to green, health check failed")
            return False

        # Gradual traffic shift (not instant, to be safe)
        self.shift_traffic(blue_pct=90, green_pct=10)  # 10% first
        time.sleep(60)  # Wait 1 min

        if self.check_green_live_traffic():
            self.shift_traffic(blue_pct=50, green_pct=50)  # 50%
            time.sleep(60)

            if self.check_green_live_traffic():
                self.shift_traffic(blue_pct=0, green_pct=100)  # Full switch
                self.active_version = "green"
                log("Switched to green (100% traffic)")
                return True

        # If any check failed, rollback
        self.rollback_to_blue()
        return False

    def rollback_to_blue(self):
        """Instant rollback to blue"""
        self.shift_traffic(blue_pct=100, green_pct=0)
        self.active_version = "blue"
        alert(severity="high", message="Rolled back to blue")

    def check_green_live_traffic(self):
        """Check green metrics with live traffic"""
        green_metrics = get_metrics(environment="green", last_minutes=5)

        return (
            green_metrics["error_rate"] < 0.01 and
            green_metrics["latency_p99"] < 200
        )
```

**Pros**:
- Instant rollback (just flip traffic switch)
- Both environments fully deployed (no partial state)
- Fast deployment (hours vs days)

**Cons**:
- 2× infrastructure cost (both blue and green running)
- Requires load balancer with traffic splitting
- Risk of instant 100% exposure (if health checks miss issues)

**When to use**:
- Critical updates requiring instant rollback capability
- Database migrations (can't gradually roll out schema changes)
- Infrastructure changes (Kubernetes version upgrade)

---

## Rollout Strategy Decision Tree

```
Question 1: Can you tolerate 2× infrastructure cost?
  ├─ No → Use Canary (1× cost, slower)
  └─ Yes → Continue to Q2

Question 2: Do you need to validate before serving to users?
  ├─ Yes → Use Shadow first, then Canary
  └─ No → Continue to Q3

Question 3: Do you need instant rollback (<1 min)?
  ├─ Yes → Use Blue-Green (database migrations, critical updates)
  └─ No → Use Canary (standard deployments)

Recommended for most ML deployments: Shadow (3-7 days) → Canary (5-6 days)
```

---

## Principal-Level Perspective

At organizational scale, rollout strategy becomes a standardization and tooling problem. Do teams implement custom rollout logic (duplicate work) or adopt centralized deployment platform?

**Real example - Company X (30 ML teams, 50 models)**:

**Before standardization**:
- Each team implements own canary logic
- Inconsistent: 40% teams deploy straight to 100% (risky)
- Manual rollout (engineers manually adjust traffic)
- Cost: 30 teams × $200K/year = $6M/year (eng time on deployment infra)
- Incidents: 25 bad deployments/year × $50K/incident = $1.25M/year

**After centralized deployment platform**:
- 3-person team builds shared platform ($600K/year)
- Standardized rollout: Shadow (3 days) → Canary 5% (1 day) → 25% (2 days) → 100%
- Automated rollback (error rate, latency, CTR thresholds)
- Self-service UI (teams trigger deployments, platform handles orchestration)
- Cost: $600K platform + $1M per-team integration = $1.6M/year
- Incidents: 3 bad deployments/year × $10K/incident = $30K/year (caught early)

**ROI**: ($6M + $1.25M) - ($1.6M + $0.03M) = $5.62M/year savings

**When to centralize**: >10 ML models. Standard platform provides:
1. Automated canary orchestration (traffic shifting, health checks)
2. Standardized rollback criteria (error rate, latency, online metrics)
3. Self-service deployment UI (teams don't write canary logic)
4. Shadow mode infrastructure (parallel prediction logging)

**Key insight**: Rollout logic is 95% the same across models (traffic split, health checks, rollback). Centralized platform prevents duplicate work ($6M/year) and reduces bad deployments 8× (25 → 3 incidents/year) via standardized guardrails.

---

## Related Notes

1. [[../08-experimentation/guardrails-safety|Guardrails & Safety]] - Automated rollback criteria
2. [[monitoring-alerting|Monitoring & Alerting]] - Metrics to check during rollout
3. [[slo-sli-design|SLI/SLO Design]] - SLOs define rollback thresholds
4. [[../06-serving/load-testing|Load Testing]] - Validate before rollout
5. [[debugging-ml-issues|Debugging ML Issues]] - What to do when rollout fails

---

## Key Takeaways

1. **Never deploy straight to 100%**: Gradual rollout catches failures early (5% blast radius vs 100%)
2. **Three strategies**: Shadow (0% risk, pre-validation) → Canary (low risk, gradual) → Blue-Green (instant rollback, 2× cost)
3. **Automated rollback is critical**: Error rate >1%, latency >200ms, CTR drop >5% → auto-rollback
4. **Canary timeline: 5-6 days**: Day 1 (5%), Day 2-3 (25%), Day 4-5 (50%), Day 6 (100%)
5. **Shadow before canary for high-risk changes**: Validate latency, error rate, feature parity before user exposure

**Staff principle**: Gradual rollout (canary) minimizes blast radius—deploying to 5% first limits damage to 5% of users vs 100%. Automated rollback criteria (error rate >1%, latency >200ms, CTR <95% of baseline) catch failures within 24 hours. Shadow deployment validates new model in production environment (real traffic, real latency) with zero user impact before canary. Blue-green provides instant rollback but costs 2× infrastructure (use for critical updates only). Standard rollout: Shadow 3-7 days → Canary 5-6 days.

**Principal principle**: At scale (>10 models), centralized deployment platform saves $5.6M/year vs per-team implementation. Rollout logic is standardized (traffic split, health checks, rollback)—duplicate work across teams wastes $6M/year. Platform with automated canary orchestration + standardized guardrails reduces bad deployments 8× (25 → 3 incidents/year). Self-service UI (teams trigger, platform orchestrates) enables 50 models to deploy safely without each team building canary logic. ROI clear at >10 models.

---

← [[../10-reliability/README|Back to Reliability]]
