# Statistical Pitfalls in A/B Testing
#experimentation #statistics #hypothesis-testing #pitfalls

← [[../08-experimentation/README|Back to Experimentation]]

---

## What This Covers

Statistical pitfalls are **silent errors** that invalidate A/B test results. This covers the four most common pitfalls: peeking (checking p-values early), multiple testing (running many experiments), novelty effects (temporary behavior changes), and selection bias (non-representative samples). Each pitfall inflates false positive rates or biases conclusions.

**Why it matters**: Peeking can inflate false positive rate from 5% → 20%. Company Y deployed a model based on "significant" result (p=0.04) that turned out to be false positive, costing $2M in lost revenue before rollback.

**When to apply**: Every A/B test design, every statistical analysis, any experiment with hypothesis testing.

---

## Staff-Level Considerations

### Pitfall 1: Peeking (Early Stopping)

**The Problem**: Checking p-value every day and stopping when p < 0.05.

```python
# ❌ WRONG: Check daily, stop when significant
def run_experiment_with_peeking():
    """This inflates false positive rate from 5% → 20%!"""
    for day in range(1, 15):
        # Collect data
        data = collect_daily_data()

        # Run statistical test
        p_value = run_t_test(data)

        # Stop if significant
        if p_value < 0.05:
            print(f"Significant on day {day}! p={p_value}")
            return "STOP_EARLY"  # WRONG!

    return "NOT_SIGNIFICANT"
```

**Why it's wrong**:
- Each test has 5% false positive rate
- Testing 14 times → 14 chances for false positive
- Probability of at least one false positive: 1 - (0.95)^14 = **51%**!

**Correct approach**: Pre-specify sample size, collect data, test once.

```python
# ✅ CORRECT: Pre-specify sample size, test once
def run_experiment_correctly():
    """Maintains 5% false positive rate"""
    # Calculate required sample size upfront
    required_n = calculate_sample_size(
        baseline=0.02,  # 2% CTR
        mde=0.10,       # Detect 10% relative lift
        alpha=0.05,
        power=0.80
    )  # Result: 10,000 users per variant

    # Collect data until sample size reached
    while get_sample_size() < required_n:
        collect_data()
        time.sleep(3600)  # Wait 1 hour

    # Test ONCE after sample size reached
    p_value = run_t_test(get_all_data())

    if p_value < 0.05:
        return "SIGNIFICANT"
    else:
        return "NOT_SIGNIFICANT"
```

**Sequential testing (advanced)**: If you must peek, use sequential testing methods:
- **Alpha spending functions** (Lan-DeMets, O'Brien-Fleming)
- Adjust significance threshold based on number of looks
- Example: 3 interim analyses → use α=0.01, 0.02, 0.05 instead of 0.05 each time

### Pitfall 2: Multiple Testing (Running Many Experiments)

**The Problem**: Running 20 experiments, claiming success if any has p < 0.05.

```python
# ❌ WRONG: Run 20 experiments, claim success if any p < 0.05
experiments = []
for i in range(20):
    p_value = run_experiment(f"variant_{i}")
    experiments.append({"variant": i, "p_value": p_value})

# Find "significant" results
significant = [e for e in experiments if e["p_value"] < 0.05]

if significant:
    print(f"Success! {len(significant)} variants are significant!")
    # WRONG! Expected 1 false positive (20 × 0.05 = 1)
```

**Why it's wrong**:
- Each test has 5% false positive rate
- 20 tests → expected 1 false positive (20 × 0.05 = 1)
- High probability of finding "significant" result by chance

**Correct approach**: Apply multiple testing correction.

```python
# ✅ CORRECT: Bonferroni correction
def run_multiple_experiments_correctly(num_experiments=20):
    """Adjust significance threshold for multiple comparisons"""
    # Bonferroni correction
    adjusted_alpha = 0.05 / num_experiments  # 0.05 / 20 = 0.0025

    experiments = []
    for i in range(num_experiments):
        p_value = run_experiment(f"variant_{i}")
        experiments.append({
            "variant": i,
            "p_value": p_value,
            "significant": p_value < adjusted_alpha  # Stricter threshold
        })

    # Only variants with p < 0.0025 are significant
    significant = [e for e in experiments if e["significant"]]

    return significant

# Alternative: False Discovery Rate (FDR) control
from statsmodels.stats.multitest import multipletests

def fdr_correction(p_values):
    """Less conservative than Bonferroni, controls false discovery rate"""
    reject, adjusted_p, _, _ = multipletests(
        p_values,
        alpha=0.05,
        method='fdr_bh'  # Benjamini-Hochberg
    )
    return reject, adjusted_p
```

**When to use**:
- **Bonferroni**: Few tests (<10), need strict control
- **FDR (Benjamini-Hochberg)**: Many tests (>10), OK with some false positives

### Pitfall 3: Novelty Effect

**The Problem**: Variant shows improvement in week 1, but effect disappears by week 4.

```python
# Week 1: New ranking algorithm
week_1_ctr = {
    "control": 0.020,  # 2.0%
    "variant": 0.024   # 2.4% (+20% lift!)
}

# Week 4: Users got used to new ranking
week_4_ctr = {
    "control": 0.020,  # 2.0%
    "variant": 0.020   # 2.0% (no lift)
}

# Novelty effect decayed
```

**Why it happens**:
- Users explore new UI/features initially (curiosity)
- Behavior returns to baseline after novelty wears off
- Short experiments miss this decay

**Correct approach**: Run experiments for 2-4 weeks to capture novelty decay.

```python
def detect_novelty_effect(experiment_id, weeks=4):
    """
    Compare early vs late period metrics to detect novelty
    """
    weekly_lift = []

    for week in range(1, weeks+1):
        control_ctr = get_ctr(variant="control", week=week)
        variant_ctr = get_ctr(variant="variant", week=week)

        relative_lift = (variant_ctr - control_ctr) / control_ctr
        weekly_lift.append(relative_lift)

    # Check if lift is declining over time
    from scipy.stats import linregress
    slope, _, _, p_value, _ = linregress(range(weeks), weekly_lift)

    if slope < -0.01 and p_value < 0.05:
        print(f"⚠️ Novelty effect detected: lift declining {slope:.2%} per week")
        return True
    else:
        print(f"✅ No novelty effect: stable lift")
        return False
```

### Pitfall 4: Selection Bias (Non-Representative Samples)

**The Problem**: Only analyzing users who engaged with both variants.

```python
# ❌ WRONG: Intention-to-treat violation
def analyze_experiment_wrong():
    """Only analyze users who clicked in both control and variant"""
    # These are power users (not representative!)
    engaged_users = get_users_who_clicked_in_both_variants()

    control_ctr = calculate_ctr(engaged_users, variant="control")
    variant_ctr = calculate_ctr(engaged_users, variant="variant")

    # Results are biased! Power users behave differently
    return compare(control_ctr, variant_ctr)
```

**Why it's wrong**:
- Users who engaged with both variants are power users (higher engagement)
- Not representative of overall population
- Results don't generalize

**Correct approach**: Intention-to-treat analysis (analyze all assigned users).

```python
# ✅ CORRECT: Intention-to-treat analysis
def analyze_experiment_correctly():
    """Analyze ALL users assigned to each variant"""
    # All users assigned to control (whether they clicked or not)
    control_users = get_all_users_assigned_to("control")
    control_ctr = calculate_ctr(control_users)

    # All users assigned to variant (whether they clicked or not)
    variant_users = get_all_users_assigned_to("variant")
    variant_ctr = calculate_ctr(variant_users)

    # Compare based on assigned variant (not observed behavior)
    return compare(control_ctr, variant_ctr)
```

---

## Principal-Level Perspective

At organizational scale, statistical errors compound: 40 teams × 10 experiments/year = 400 experiments. Without statistical rigor, expect 20 false positives/year (5% × 400).

**Centralized Statistical Review**:
- **Option A**: Let each team run their own stats (40% make errors)
  - Result: 400 × 0.40 = **160 invalid experiments/year**
  - Cost: Wasted engineering time, bad decisions

- **Option B**: Centralized statistical review by data science team
  - Cost: 2-person team = $400K/year
  - Result: <5% error rate = **20 invalid experiments/year**
  - Catches: Peeking (50% of teams), multiple testing (30%), novelty effects (20%)

**Real example**: Company X implemented centralized statistical review (2 data scientists, $400K/year). Before: 40% of experiments had statistical errors (peeking, multiple testing). After: 5% error rate. Prevented $3M/year in bad decisions from false positives.

**When to centralize**: >10 teams running experiments. Most teams lack statistical training—centralized review ensures rigor.

---

## Interview Application

### Common Question: "Your A/B test showed p=0.03, but when you deployed, metrics didn't improve. What happened?"

#### ❌ Weak Answer (L5)
"Maybe there was a bug in the data collection."

**What's missing**: Doesn't identify statistical pitfalls (peeking, multiple testing, novelty effect).

#### ✅ Strong Answer (L6 - Staff)
"This is likely a **false positive** from statistical pitfalls. Let me investigate:

**1. Did we peek at results early?**
- If we checked p-value daily for 2 weeks (14 tests), false positive rate inflates from 5% → 51%
- Fix: Pre-specify sample size, test once

**2. Did we run multiple experiments?**
- If we tested 20 variants, expect 1 false positive (20 × 0.05 = 1)
- Fix: Bonferroni correction (α = 0.05/20 = 0.0025)

**3. Was there a novelty effect?**
- Check if lift declined over time: Week 1 lift = +15%, Week 4 lift = +2%
- Users got used to new variant, effect decayed
- Fix: Run experiments for 4 weeks minimum

**4. Was there selection bias?**
- Did we only analyze engaged users (not representative)?
- Fix: Intention-to-treat (analyze all assigned users)

**Most likely culprit**: Peeking. We saw p=0.03 on day 7, stopped experiment, deployed. Should have pre-specified sample size (10k users), waited until reached, then tested once. False positive from early stopping.

**Prevention**:
- Pre-register experiments (sample size, stopping criteria)
- Use sequential testing methods if must peek
- Implement statistical review before deployment"

**Why Staff-level**: Systematic diagnosis, understands statistical pitfalls, proposes prevention.

#### 🎯 Principal-Level Extension (L7)
"This false positive illustrates why we need **centralized statistical review** at organizational scale:

**Problem**: 40 teams running 10 experiments/year = 400 experiments. If 40% make statistical errors → 160 invalid experiments/year → wasted engineering time + bad decisions.

**Solution**: Centralized statistical review (2-person data science team, $400K/year):
- Pre-registration: Teams submit experiment design before running (sample size, stopping criteria, multiple testing plan)
- Review checks: Peeking (most common), multiple testing correction, novelty effect duration, selection bias
- Post-analysis validation: Verify statistical tests used correctly

**Impact at Company X**:
- Before: 40% experiments had errors (peeking, multiple testing)
- After: 5% error rate
- Prevented: $3M/year in bad decisions from false positives
- Cost: $400K/year (2-person team)
- ROI: 7.5× return

**Organizational Standards**:
- Minimum experiment duration: 2 weeks (prevent peeking + novelty effects)
- Multiple testing: Mandatory Bonferroni correction for >5 variants
- Intention-to-treat: Required for all analyses
- Sequential testing: Use alpha-spending functions if interim analyses needed

This is a **centralized expertise** pattern: Statistics is hard, most teams lack training. Centralize review to ensure rigor across org."

---

## Implementation Strategies

### Strategy 1: Pre-Registration Template

```yaml
# experiment_registration.yaml
experiment_id: "ranking_v2_test"
hypothesis: "New ranking algorithm will increase CTR by 10%"

sample_size:
  method: "power_analysis"
  baseline_metric: 0.02  # 2% CTR
  minimum_detectable_effect: 0.10  # 10% relative lift
  alpha: 0.05
  power: 0.80
  result: 10000  # users per variant

stopping_criteria:
  fixed_sample: true
  interim_analyses: 0  # No peeking
  duration_minimum_days: 14

multiple_testing:
  num_variants: 1  # Control + 1 variant
  correction: "none"  # Only 1 comparison

analysis_plan:
  primary_metric: "ctr"
  secondary_metrics: ["engagement_time", "bounce_rate"]
  method: "chi_square_test"
  intention_to_treat: true

novelty_effect:
  monitor_weekly: true
  minimum_duration_weeks: 2
```

### Strategy 2: Automated Statistical Validation

```python
class ExperimentValidator:
    """Validates experiment for statistical pitfalls"""

    def validate_before_launch(self, config):
        """Check config before experiment starts"""
        errors = []

        # Check sample size calculated
        if "sample_size" not in config or config["sample_size"] < 1000:
            errors.append("Sample size not calculated or too small")

        # Check stopping criteria
        if config.get("interim_analyses", 0) > 0:
            if "alpha_spending" not in config:
                errors.append("Interim analyses without alpha spending function")

        # Check multiple testing
        num_variants = config.get("num_variants", 1)
        if num_variants > 5 and config.get("correction") == "none":
            errors.append(f"{num_variants} variants without multiple testing correction")

        return {"valid": len(errors) == 0, "errors": errors}

    def validate_after_analysis(self, results):
        """Check analysis for common pitfalls"""
        warnings = []

        # Check for peeking
        if results["duration_days"] < results["planned_duration_days"]:
            warnings.append(f"Early stopping: ran {results['duration_days']} days, planned {results['planned_duration_days']}")

        # Check sample size reached
        if results["actual_sample_size"] < results["planned_sample_size"] * 0.9:
            warnings.append(f"Insufficient sample: {results['actual_sample_size']} < {results['planned_sample_size']}")

        # Check for novelty effect
        if results.get("week_1_lift") and results.get("week_4_lift"):
            decline = results["week_1_lift"] - results["week_4_lift"]
            if decline > 0.05:  # >5% decline
                warnings.append(f"Possible novelty effect: lift declined {decline:.1%}")

        return {"warnings": warnings}
```

### Strategy 3: Multiple Testing Correction Automation

```python
def analyze_multi_variant_experiment(variants, metric="ctr"):
    """
    Analyze experiment with multiple variants, apply correction
    """
    from statsmodels.stats.multitest import multipletests

    # Get control baseline
    control = variants["control"]
    control_ctr = control["clicks"] / control["impressions"]

    # Compare each variant to control
    p_values = []
    comparisons = []

    for variant_name, variant_data in variants.items():
        if variant_name == "control":
            continue

        variant_ctr = variant_data["clicks"] / variant_data["impressions"]

        # Chi-square test
        obs = np.array([
            [control["clicks"], control["impressions"] - control["clicks"]],
            [variant_data["clicks"], variant_data["impressions"] - variant_data["clicks"]]
        ])
        _, p_value, _, _ = stats.chi2_contingency(obs)

        p_values.append(p_value)
        comparisons.append({
            "variant": variant_name,
            "ctr": variant_ctr,
            "lift": (variant_ctr - control_ctr) / control_ctr,
            "p_value_raw": p_value
        })

    # Apply Bonferroni correction
    reject, adjusted_p, _, _ = multipletests(
        p_values,
        alpha=0.05,
        method='bonferroni'
    )

    # Add adjusted p-values
    for i, comparison in enumerate(comparisons):
        comparison["p_value_adjusted"] = adjusted_p[i]
        comparison["significant"] = reject[i]

    return comparisons

# Example
variants = {
    "control": {"clicks": 200, "impressions": 10000},
    "variant_a": {"clicks": 250, "impressions": 10000},
    "variant_b": {"clicks": 210, "impressions": 10000},
    "variant_c": {"clicks": 240, "impressions": 10000}
}

results = analyze_multi_variant_experiment(variants)
for r in results:
    print(f"{r['variant']}: lift={r['lift']:.1%}, p_raw={r['p_value_raw']:.4f}, p_adj={r['p_value_adjusted']:.4f}, sig={r['significant']}")
```

---

## Common Pitfalls

### ❌ Pitfall 1: Not Pre-Specifying Sample Size
"Let's run the experiment for a week and see what happens."
- No power analysis → can't detect meaningful effects
- Fix: Calculate sample size upfront based on MDE, alpha, power

### ❌ Pitfall 2: Checking Results Daily
"I'll peek at the dashboard each morning to see if we're significant yet."
- Inflates false positive rate 5% → 20%+
- Fix: Wait until pre-specified sample size reached

### ❌ Pitfall 3: Running Many Variants Without Correction
"Let's test 20 different ranking algorithms, pick the best one!"
- Expect 1 false positive (20 × 0.05 = 1)
- Fix: Bonferroni correction (α = 0.05/20 = 0.0025)

### ❌ Pitfall 4: Stopping After 3 Days
"We're significant after 3 days, let's deploy!"
- Novelty effect not captured
- Fix: Minimum 2 weeks, ideally 4 weeks

### ❌ Pitfall 5: Analyzing Only Engaged Users
"Let's compare users who used the feature in both variants."
- Selection bias (power users)
- Fix: Intention-to-treat (all assigned users)

---

## Related Notes

- [[a-b-testing-fundamentals|A/B Testing Fundamentals]] - Complete framework
- [[assignment-consistency|Assignment Consistency]] - Ensures valid statistical tests
- [[guardrails-safety|Guardrails & Safety]] - Prevents deploying false positives
- [[../05-evaluation/offline-vs-online-metrics|Offline vs Online Metrics]] - Why statistical rigor matters
- [[../10-reliability/debugging-ml-issues|Debugging ML Issues]] - Diagnosing experiment failures

---

## Key Takeaways

1. **Peeking inflates false positives**: 5% → 20%+ when checking daily. Pre-specify sample size, test once.
2. **Multiple testing requires correction**: 20 tests expect 1 false positive. Use Bonferroni (α/n).
3. **Novelty effects decay over time**: Week 1 lift ≠ Week 4 lift. Run minimum 2 weeks.
4. **Selection bias invalidates results**: Analyze all assigned users (intention-to-treat), not just engaged.
5. **Pre-registration prevents pitfalls**: Specify sample size, stopping criteria, correction method upfront.
6. **Statistical review catches 40% of errors**: Centralized expertise ensures rigor across org.

**Staff-level principle**: Statistical pitfalls are silent errors that invalidate A/B tests. Peeking (checking early) inflates false positives from 5% → 20%+. Multiple testing without correction guarantees false positives (20 tests = 1 expected false positive). Prevent by: pre-specifying sample size, testing once after reaching sample size, applying Bonferroni correction for multiple variants, running minimum 2 weeks to capture novelty effects, using intention-to-treat analysis. Most teams make these errors without realizing—implement validation checks before launching experiments.

**Principal-level principle**: At organizational scale (>10 teams, 100+ experiments/year), statistical errors compound. Without centralized review, expect 40% error rate (peeking, multiple testing) = 40+ invalid experiments/year. Centralized statistical review (2-person data science team, $400K/year) catches errors before deployment, prevents $3M/year in bad decisions. Implement org-wide standards: minimum 2-week duration, mandatory multiple testing correction, pre-registration required. This is centralized expertise pattern—statistics is hard, most teams lack training, centralize review to ensure rigor across org. Build at >10 teams.

---

← [[../08-experimentation/README|Back to Experimentation]]
