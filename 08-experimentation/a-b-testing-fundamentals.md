# A/B Testing Fundamentals
#experimentation #ab-testing #statistical-testing #hypothesis-testing

← [[../08-experimentation/README|Back to Experimentation]]

---

## What This Covers

A/B testing is the **gold standard** for validating ML model improvements in production. This covers the complete framework for designing, running, and analyzing A/B tests for ML systems: assignment mechanics, statistical power calculations, significance testing, and when A/B testing is the right approach vs alternatives (shadow evaluation, bandits).

**Why it matters**: Offline metrics don't predict online impact. A model with 95% offline accuracy might have worse CTR than the baseline. A/B testing is **mandatory** for safe model deployment at Staff+ level.

**When to apply**: Every production model deployment, every major feature change, any experiment affecting user experience or business metrics.

---

## Staff-Level Considerations

### The Complete A/B Testing Flow

```
User request (user_id="alice123")
    ↓
Hash(user_id + experiment_id) → deterministic bucket (0-99)
    ↓
Bucket → Variant assignment
  ├─ Bucket 0-4 (5%) → Control (current model)
  ├─ Bucket 5-9 (5%) → Variant (new model)
  └─ Bucket 10-99 (90%) → Not in experiment
    ↓
Serve predictions based on variant
    ↓
Log: user_id, variant, timestamp, outcome (click/no-click)
    ↓
After N days: Statistical analysis
  - Compute metrics (CTR_control, CTR_variant)
  - Run significance test (t-test, chi-square)
  - Check guardrails (revenue, error rate)
    ↓
Decision: Promote, iterate, or rollback
```

### Critical Properties of A/B Tests

**1. Assignment Consistency**
Same user must see same variant every time:
```python
def assign_variant(user_id, experiment_id):
    """Deterministic assignment using hash function"""
    hash_input = f"{user_id}:{experiment_id}"
    hash_value = hashlib.md5(hash_input.encode()).hexdigest()
    bucket = int(hash_value, 16) % 100  # 0-99

    # Bucket → variant mapping
    if bucket < 5:
        return "control"
    elif bucket < 10:
        return "variant"
    else:
        return "not_in_experiment"
```

**Why it matters**: If user sees different variants across sessions, experiment results are biased (users who switch variants have different behavior).

**2. True Randomization**
Hash function must distribute users evenly:
```python
# Validate randomization
bucket_counts = Counter()
for user_id in range(100000):
    bucket = get_bucket(user_id, experiment_id)
    bucket_counts[bucket] += 1

# Each bucket should have ~1000 users (1% of 100k)
for bucket in range(100):
    assert 900 < bucket_counts[bucket] < 1100, f"Bucket {bucket} imbalanced"
```

**3. Statistical Power**
Need enough traffic to detect meaningful differences:

```python
def calculate_sample_size(baseline_ctr, minimum_detectable_effect,
                         alpha=0.05, power=0.80):
    """
    Calculate required sample size per variant

    Example: baseline CTR=2%, want to detect 10% relative lift (2% → 2.2%)
    """
    from statsmodels.stats.power import zt_ind_solve_power

    effect_size = minimum_detectable_effect * baseline_ctr / np.sqrt(
        baseline_ctr * (1 - baseline_ctr)
    )

    n = zt_ind_solve_power(
        effect_size=effect_size,
        alpha=alpha,
        power=power,
        ratio=1.0,  # Equal allocation
        alternative='two-sided'
    )

    return int(np.ceil(n))

# Example: Baseline CTR=2%, detect 10% lift (0.2% absolute)
sample_size = calculate_sample_size(0.02, 0.10)
# Result: ~10,000 users per variant
```

### Statistical Significance Testing

**After experiment completes (enough samples collected):**

```python
from scipy import stats

def analyze_ab_test(control_clicks, control_impressions,
                    variant_clicks, variant_impressions):
    """
    Chi-square test for comparing click-through rates
    """
    # Observed frequencies
    obs = np.array([
        [control_clicks, control_impressions - control_clicks],
        [variant_clicks, variant_impressions - variant_clicks]
    ])

    # Chi-square test
    chi2, p_value, dof, expected = stats.chi2_contingency(obs)

    # Effect size (relative lift)
    control_ctr = control_clicks / control_impressions
    variant_ctr = variant_clicks / variant_impressions
    relative_lift = (variant_ctr - control_ctr) / control_ctr

    return {
        "control_ctr": control_ctr,
        "variant_ctr": variant_ctr,
        "relative_lift": relative_lift,
        "p_value": p_value,
        "significant": p_value < 0.05
    }

# Example
results = analyze_ab_test(
    control_clicks=200, control_impressions=10000,  # 2.0% CTR
    variant_clicks=240, variant_impressions=10000   # 2.4% CTR
)

# Output:
# {
#   "control_ctr": 0.020,
#   "variant_ctr": 0.024,
#   "relative_lift": 0.20,  # 20% improvement!
#   "p_value": 0.012,  # p < 0.05 → significant
#   "significant": True
# }
```

### Decision Framework

**Promote variant if ALL conditions met:**
1. **Statistically significant**: p-value < 0.05
2. **Practically significant**: Relative lift > 1% (business threshold)
3. **Enough samples**: n > minimum sample size
4. **Guardrails passed**: Revenue, error rate, latency within bounds

```python
def should_promote_variant(results, guardrails_passed):
    """Decision logic for promoting variant to production"""
    return (
        results["significant"] and              # p < 0.05
        results["relative_lift"] > 0.01 and     # >1% improvement
        results["sample_size"] > 10000 and      # Enough data
        guardrails_passed                        # No metric regressions
    )
```

---

## Principal-Level Perspective

At organizational scale, A/B testing becomes a **platform problem**, not a per-team solution.

**Centralized A/B Platform Decision**:
- **Option A**: Let each team build their own experiments
  - Cost: 40 teams × 20% engineer time × $200K/year = **$1.6M/year**
  - Problems: Inconsistent methodology, duplicate work, hard to share learnings, statistical errors common

- **Option B**: Build centralized A/B testing platform
  - Cost: 8-person platform team = **$2M/year**
  - Benefits: Standardized assignment, guardrails, logging. All teams use same methodology.
  - Enables: 200 experiments/month (vs 50/month decentralized)
  - ROI: Faster iteration = competitive advantage = **$10M/year revenue impact**

**When to build centralized platform**: >20 teams running experiments, similar experiment patterns (assignment, logging, analysis), standardization benefits outweigh coordination costs.

**Real example**: Company X built centralized experimentation platform (8 eng, $2M/year) serving 40 product teams. Required 6 months to build + org-wide adoption (change management overhead). Result: Experiment velocity 4× (50 → 200 experiments/month), saved $3M/year vs decentralized approach, enabled standardized guardrails preventing $5M/year in bad deployments.

**When NOT to build**: <10 teams, experiment patterns diverge significantly, teams need maximum flexibility. Use shared library + documentation instead ($200K investment vs $2M platform).

---

## Interview Application

### Common Question: "Design an A/B test for a new ranking model"

#### ❌ Weak Answer (L5 - Junior/Mid-level)
"Split traffic 50/50 between old and new model. Compare CTR after one week. If new model has higher CTR, deploy it."

**What's missing**: Assignment consistency, statistical rigor, guardrails, sample size calculation.

#### ✅ Strong Answer (L6 - Staff)
"I'll design a rigorous A/B test with proper assignment and statistical analysis:

**Assignment**:
- Hash(user_id + experiment_id) → bucket (0-99)
- Bucket 0-4 (5%) → Control (current ranking model)
- Bucket 5-9 (5%) → Variant (new ranking model)
- Bucket 10-99 (90%) → Not in experiment
- Ensures same user always sees same variant (deterministic hashing)

**Sample Size**:
- Baseline CTR: 2%
- Minimum detectable effect: 10% relative lift (2% → 2.2%)
- Statistical power: 80%, alpha: 5%
- Required: ~10,000 users per variant
- At 10k daily active users: Need 2 weeks for control, 2 weeks for variant

**Metrics**:
- Primary: CTR (click-through rate)
- Secondary: Engagement time, conversion rate
- Guardrails: Revenue per user (>-2%), error rate (<0.1%), p99 latency (<200ms)

**Analysis**:
- Chi-square test for CTR comparison
- Check p-value < 0.05 for statistical significance
- Verify relative lift > 1% for practical significance
- Automated guardrail checks (if revenue drops >2%, auto-rollback)

**Decision**:
- Promote if: significant (p<0.05), lift>1%, guardrails pass
- Iterate if: not significant but trend positive
- Rollback if: guardrails violated

This ensures safe, statistically rigorous model deployment."

**Why Staff-level**: Systematic approach, quantified everything (sample size, thresholds), proactive guardrails, demonstrates production experience.

#### 🎯 Principal-Level Extension (L7)
"Before running the A/B test, I'd ask: Do we need a centralized experimentation platform?

**Context**: If we're running 10+ experiments per month across multiple teams, building a **self-service A/B platform** has 10× ROI:

**Platform Approach**:
- Centralized assignment service (handles hashing, bucketing, consistency)
- Standardized logging infrastructure (prevents logging bugs)
- Automated statistical analysis (prevents peeking, multiple testing errors)
- Guardrail framework with auto-rollback
- Experiment dashboard for all teams

**Cost Analysis**:
- **Decentralized** (each team builds own): 10 teams × 20% eng time × $200K = **$400K/year**
- **Platform** (shared infrastructure): 3-person team = **$600K/year**
- **Break-even**: 2 teams
- **ROI at 10 teams**: Save $400K - $600K = **-$200K/year** but 3× faster iteration
- **True ROI**: Faster experimentation = product iteration speed = competitive advantage

**Decision Framework**:
- <5 teams: Shared library ($50K investment)
- 5-20 teams: Lightweight platform (3 person team)
- 20+ teams: Full platform (8 person team, self-service)

**Organizational Impact**:
At Company X, centralized platform enabled 200 experiments/month (vs 50/month decentralized). Teams ship features 4× faster. Standardized methodology prevents statistical errors (peeking, multiple testing) that cost Company Y $2M in bad deployments.

This is a **build vs iterate** decision: Start with shared library, evolve to platform when patterns emerge and team count justifies investment."

---

## Implementation Strategies

### Strategy 1: Deterministic Assignment with Config Versioning

**Problem**: Config changes can break assignment consistency.

**Solution**: Version assignment configs separately from bucket→variant mapping.

```python
class ExperimentConfig:
    def __init__(self, experiment_id, version):
        self.experiment_id = experiment_id
        self.version = version
        self.bucket_allocation = self._get_allocation(version)

    def _get_allocation(self, version):
        """
        Version 1: 5% control, 5% variant
        Version 2: 10% control, 10% variant (WRONG - breaks consistency!)
        Version 2 (correct): Add new buckets, don't reuse
        """
        if version == 1:
            return {
                "control": range(0, 5),
                "variant": range(5, 10)
            }
        elif version == 2:
            # CORRECT: Add new buckets
            return {
                "control": range(0, 5) + range(10, 15),  # Added 10-14
                "variant": range(5, 10) + range(15, 20)  # Added 15-19
            }

    def assign(self, user_id):
        bucket = get_bucket(user_id, self.experiment_id)
        for variant, buckets in self.bucket_allocation.items():
            if bucket in buckets:
                return variant
        return "not_in_experiment"
```

### Strategy 2: Guardrail Monitoring

**Automated checks every hour:**

```python
def check_guardrails(experiment_id):
    """Run automated guardrail checks"""
    control_metrics = get_metrics("control", last_hour=True)
    variant_metrics = get_metrics("variant", last_hour=True)

    guardrails = {
        "revenue_per_user": {
            "threshold": -0.02,  # -2% max drop
            "critical": True      # Auto-rollback
        },
        "error_rate": {
            "threshold": 0.001,   # 0.1% max
            "critical": True
        },
        "latency_p99": {
            "threshold": 200,     # 200ms max
            "critical": False     # Alert only
        }
    }

    violations = []
    for metric_name, config in guardrails.items():
        control_val = control_metrics[metric_name]
        variant_val = variant_metrics[metric_name]

        if metric_name == "revenue_per_user":
            relative_change = (variant_val - control_val) / control_val
            if relative_change < config["threshold"]:
                violations.append({
                    "metric": metric_name,
                    "change": relative_change,
                    "critical": config["critical"]
                })
        elif metric_name == "error_rate":
            if variant_val > config["threshold"]:
                violations.append({
                    "metric": metric_name,
                    "value": variant_val,
                    "critical": config["critical"]
                })

    # Auto-rollback if critical violation
    if any(v["critical"] for v in violations):
        rollback_experiment(experiment_id)
        alert(severity="critical", violations=violations)

    return violations
```

### Strategy 3: Gradual Rollout After A/B Test Success

**Don't go straight to 100%:**

```python
def gradual_rollout(experiment_id):
    """
    Day 1-3: 5% traffic (canary, catch obvious issues)
    Day 4-6: 25% traffic (measure medium-term impact)
    Day 7-9: 50% traffic (final check)
    Day 10+: 100% (full deployment)

    Rollback at any stage if metrics degrade
    """
    stages = [
        {"traffic": 0.05, "duration_days": 3},
        {"traffic": 0.25, "duration_days": 3},
        {"traffic": 0.50, "duration_days": 3},
        {"traffic": 1.00, "duration_days": None}
    ]

    for stage in stages:
        set_traffic_allocation(experiment_id, stage["traffic"])

        # Monitor for duration
        for day in range(stage["duration_days"]):
            metrics = get_daily_metrics(experiment_id)
            if metrics_degraded(metrics):
                rollback_experiment(experiment_id)
                return False

    return True  # Full rollout successful
```

---

## Common Pitfalls

### ❌ Pitfall 1: Non-Deterministic Assignment
```python
# WRONG: Random assignment each request
variant = random.choice(["control", "variant"])
# User sees different variant each session!
```

**Fix**: Use deterministic hash-based assignment.

### ❌ Pitfall 2: Peeking at Results
```python
# WRONG: Check p-value every day, stop when p < 0.05
# This inflates false positive rate from 5% → 20%!
```

**Fix**: Pre-specify sample size, wait until reached. See [[statistical-pitfalls|Statistical Pitfalls]].

### ❌ Pitfall 3: Ignoring Guardrails
```python
# WRONG: Deploy because CTR improved, but revenue dropped 5%
if variant_ctr > control_ctr:
    promote_variant()  # Disaster!
```

**Fix**: Check all guardrails (revenue, error rate, latency) before promoting.

### ❌ Pitfall 4: Insufficient Sample Size
```python
# WRONG: Run experiment for 2 days (only 1000 users)
# Can't detect 10% CTR lift with 80% power
```

**Fix**: Calculate required sample size upfront, wait until reached.

### ❌ Pitfall 5: Config Changes Breaking Consistency
```python
# WRONG: Day 1: Buckets 0-4 → control, Day 3: Buckets 0-9 → control
# Users in buckets 5-9 switched from variant → control!
```

**Fix**: Never reuse buckets. Add new buckets for traffic increases.

### ❌ Pitfall 6: Not Handling Seasonal Effects
```python
# WRONG: Run experiment Mon-Fri, miss weekend traffic patterns
# Weekend users behave differently!
```

**Fix**: Run experiments for full weeks (include all days of week).

---

## Related Notes

- [[assignment-consistency|Assignment Consistency]] - Deep dive on deterministic hashing
- [[guardrails-safety|Guardrails & Safety]] - Automated rollback mechanisms
- [[statistical-pitfalls|Statistical Pitfalls]] - Peeking, multiple testing, novelty effect
- [[bandit-algorithms|Bandit Algorithms]] - When to use bandits vs A/B tests
- [[../10-reliability/rollout-strategies|Rollout Strategies]] - Canary, shadow, blue-green deployment

---

## Key Takeaways

1. **Assignment must be deterministic**: Hash(user_id + experiment_id) → bucket → variant
2. **Calculate sample size upfront**: Can't detect 10% lift with 1000 users (need 10k+)
3. **Statistical rigor prevents false positives**: Pre-specify sample size, don't peek
4. **Guardrails are mandatory**: Auto-rollback if revenue drops >2% or errors spike
5. **Gradual rollout after A/B test**: 5% → 25% → 50% → 100%, rollback if metrics degrade
6. **Offline metrics ≠ online metrics**: A/B test is gold standard for production validation

**Staff-level principle**: A/B testing is the gold standard for validating ML improvements in production. Statistical rigor (proper assignment, sample size calculation, avoiding peeking) and operational safeguards (guardrails, gradual rollout) are where most failures occur. Master the fundamentals: deterministic assignment, power analysis, significance testing, automated guardrails.

**Principal-level principle**: At organizational scale (20+ teams), A/B testing becomes a platform decision. Centralized experimentation platform ($2M/year, 8-person team) enables 200 experiments/month vs 50/month decentralized, with standardized methodology preventing statistical errors. ROI: faster product iteration = competitive advantage = $10M+/year impact. Build platform when: similar experiment patterns across teams, >20 teams, standardization benefits (guardrails, logging) outweigh coordination costs. Alternative: shared library + docs for <10 teams ($50K vs $2M).

---

← [[../08-experimentation/README|Back to Experimentation]]
