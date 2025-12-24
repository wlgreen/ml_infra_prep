# Experimentation & Online Learning
#experimentation #ab-testing #bandits #guardrails

← [[../00-index|Index]]

---

## Why Experimentation Infrastructure Matters

**Core insight**: You can't deploy new models blindly. Offline metrics don't predict online impact. A/B testing is **mandatory** for production ML.

**Reality**:
- Offline AUC ↑ but online CTR ↓ (happens 20-30% of the time!)
- Small model changes can have huge business impact (±millions in revenue)
- Experimentation infrastructure determines deployment velocity (1 week vs 1 day to validate models)

**Staff-level perspective**: Experimentation is where **statistical rigor** meets **systems infrastructure**. Assignment consistency, guardrails, and logging correctness are all critical. Staff engineers design A/B testing platforms that enable fast, safe model deployment.

**Principal-level perspective**: At organizational scale, experimentation becomes a self-service platform problem. Do we build centralized A/B testing platform (8-person team, $2M/year, serves 40 product teams) or let each team own experiments (inconsistent methodology, hard to share learnings, 60 engineers spending 20% time on experiments = $3M/year)? At Company X, centralized experimentation platform saved $1M/year and enabled standardized guardrails, but required org-wide adoption (6 months, change management overhead). Key decision: when teams have similar experiment patterns (assignment, logging, analysis), build platform. When patterns diverge (ML vs UI vs backend experiments), provide libraries + documentation.

**What interviewers test**:
- A/B test design and statistical significance
- Assignment consistency (same user sees same variant)
- Guardrails and safety mechanisms
- Logging completeness and bias
- Bandit algorithms and online learning
- Experiment analysis pitfalls

---

## Core Topics

### 1. A/B Testing Fundamentals 🔥

**The basic flow**:
```
User request → Hash(user_id) → Bucket assignment (0-99) → Variant selection
  ├─ Bucket 0-4 (5%) → Model A (control)
  ├─ Bucket 5-9 (5%) → Model B (variant)
  └─ Bucket 10-99 (90%) → Existing production model

After N days:
  Measure metrics (CTR, revenue, etc.)
  Statistical test (t-test, chi-square)
  If significant improvement + passes guardrails → promote to 100%
```

**Critical properties**:

**1. Assignment consistency**:
- Same user must see same variant across sessions
- Hash(user_id) must be deterministic
- Config changes must not affect existing assignments

**2. Randomization**:
- Assignments must be truly random (no bias)
- Hash function must distribute evenly

**3. Statistical power**:
- Need enough traffic to detect meaningful differences
- Example: Detect 2% CTR change with 95% confidence → need 10k users per variant

---

### 2. Assignment Consistency 🔥

**The problem**: User must see same variant every time

**Wrong approach** (non-deterministic):
```python
# BAD: Random assignment each request
variant = random.choice(["A", "B"])  # User sees different variant each session!
```

**Correct approach** (deterministic hashing):
```python
def assign_variant(user_id, experiment_id):
    # Deterministic hash
    hash_input = f"{user_id}:{experiment_id}"
    hash_value = hashlib.md5(hash_input.encode()).hexdigest()
    bucket = int(hash_value, 16) % 100  # 0-99

    # Assign based on bucket
    if bucket < 5:
        return "control"
    elif bucket < 10:
        return "variant"
    else:
        return "production"  # Not in experiment
```

**Why this works**:
- Same user_id + experiment_id → same hash → same bucket → same variant
- Different experiments use different experiment_id → independent assignments

**Failure mode**: Config change breaks consistency
```python
# Day 1: 5% control, 5% variant
# Day 2: Increase to 10% control, 10% variant
# Problem: Users in buckets 5-9 switch from variant → control!
```

**Fix**: Use separate config for new users vs existing users

---

### 3. Guardrails & Safety 🔥

**Why guardrails**: New models can have catastrophic failures (revenue -50%!)

**Multi-layer guardrails**:

**Layer 1: Automated metric guardrails**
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
if revenue_change < -0.02:
    auto_rollback(experiment)
    alert(severity="critical")
```

**Layer 2: Statistical significance gates**
```python
# Only promote if:
# 1. Statistically significant (p < 0.05)
# 2. Practical significance (>1% improvement)
# 3. Enough samples (n > 10k per variant)

if p_value < 0.05 and improvement > 0.01 and sample_size > 10000:
    promote_to_production()
```

**Layer 3: Gradual rollout**
```
Day 1: 5% canary (detect obvious failures)
Day 3: 25% (measure medium-term impact)
Day 7: 50% (final check before full rollout)
Day 10: 100% (full deployment)

Rollback at any stage if guardrails violated
```

---

### 4. Logging & Bias Prevention ⚡

**The problem**: Missing or biased logs → invalid experiment results

**Common logging failures**:

**1. Incomplete logging**
```python
# Only log when user clicks (WRONG!)
if user_clicked:
    log_event(user_id, experiment_variant, clicked=True)

# Problem: Never log non-clicks → can't compute CTR!

# Correct: Log all impressions
log_event(user_id, experiment_variant, clicked=user_clicked)
```

**2. Late logging (after user left page)**
```python
# User closes tab before log fires → missing data
# Solution: Log synchronously before response
```

**3. Selection bias**
```python
# Only log for logged-in users → biased sample
# Solution: Log for all users (with anonymous IDs)
```

**Validation**:
```python
# Check logging completeness
impressions_logged = count_impressions()
requests_served = count_requests()

if impressions_logged / requests_served < 0.95:
    alert("Missing >5% of impressions!")
```

---

### 5. Bandits & Online Learning 🎯

**Problem with A/B tests**: Waste traffic on inferior variants

**Example**:
```
A/B test: 50% control (CTR=2%), 50% variant (CTR=1%)
Result after 2 weeks: Variant is worse
Problem: Wasted 50% of traffic for 2 weeks on inferior variant!
```

**Solution**: Bandits (adaptive allocation)

**Multi-Armed Bandit**:
```python
# Epsilon-greedy bandit
def select_variant(epsilon=0.1):
    if random.random() < epsilon:
        # Explore: Random variant (10%)
        return random.choice(variants)
    else:
        # Exploit: Best variant so far (90%)
        return best_variant_so_far()

# Updates based on observed rewards
def update(variant, reward):
    variant.total_reward += reward
    variant.num_trials += 1
    variant.avg_reward = variant.total_reward / variant.num_trials
```

**Thompson Sampling** (better exploration):
```python
# Model each variant as Beta distribution
for variant in variants:
    # Sample from posterior
    sample = beta.sample(variant.successes + 1, variant.failures + 1)
    scores[variant] = sample

# Select variant with highest sample
return max(scores, key=scores.get)
```

**Tradeoffs**:
| Approach | Traffic waste | Statistical rigor | Complexity |
|----------|---------------|-------------------|------------|
| A/B test | High (50% on worse variant) | High (clear significance) | Low |
| Epsilon-greedy | Medium (10% explore) | Medium | Medium |
| Thompson Sampling | Low (adapts quickly) | Medium (harder to analyze) | High |

**When to use bandits**: High-frequency decisions (content ranking, ad selection), OK with less rigor

**When to use A/B tests**: Model deployments (need clear statistical evidence), low-frequency

---

### 6. Common Statistical Pitfalls 🔥

**Pitfall 1: Peeking** (stopping early when significant)
```python
# WRONG: Check p-value every day, stop when p < 0.05
# Problem: Inflates false positive rate (p < 0.05 → p < 0.20!)

# Correct: Pre-specify sample size, wait until reached
```

**Pitfall 2: Multiple testing** (running many experiments)
```python
# WRONG: Run 20 experiments, claim success if any has p < 0.05
# Problem: Expected 1 false positive (20 × 0.05 = 1)

# Correct: Bonferroni correction (p < 0.05 / 20 = 0.0025)
```

**Pitfall 3: Novelty effect**
```python
# Variant shows +10% CTR in week 1
# But +0% CTR in week 4 (users got used to it)

# Solution: Run experiments for 2-4 weeks to capture novelty decay
```

**Pitfall 4: Selection bias**
```python
# Only analyze users who saw both variants (WRONG!)
# Problem: These are power users (not representative)

# Correct: Intention-to-treat analysis (analyze all assigned users)
```

---

## Key Metrics to Track

**Business metrics** (what you care about):
- Revenue per user
- Click-through rate (CTR)
- Conversion rate
- Engagement (time on site, pages viewed)

**System metrics** (sanity checks):
- Error rate (should be near zero)
- Latency p99 (should not regress)
- Logging completeness (should be >95%)

**Experiment metrics** (validity):
- Assignment balance (50/50 split → should be 49-51%)
- Sample ratio mismatch (SRM) detection
- AA test (control vs control → should show no difference)

---

## Interview Preparation

### High-Frequency Questions

1. **"How do you ensure assignment consistency in A/B tests?"**
   - Key: Deterministic hashing, user_id + experiment_id

2. **"What guardrails do you put in place before deploying a new model?"**
   - Key: Automated metric checks, statistical gates, gradual rollout

3. **"How do you handle missing logs in experiment analysis?"**
   - Key: Validate logging completeness, understand bias, intention-to-treat

4. **"When would you use a bandit algorithm instead of A/B testing?"**
   - Key: High-frequency decisions, OK with less rigor, want to minimize regret

5. **"What's the difference between statistical and practical significance?"**
   - Key: p-value vs effect size, need both for decision

### What Makes a Staff-Level Answer

**Senior-level**:
- "We use A/B testing to validate models"
- "We hash user IDs for assignment"

**Staff-level (L6)**:
- **Assignment mechanics** (hash function, consistency, config versioning)
- **Statistical rigor** (power analysis, multiple testing, peeking problem)
- **Operational safeguards** (guardrails, logging validation, gradual rollout)
- **Tradeoffs** (A/B vs bandits, exploration vs exploitation)
- **Real failures** (SRM, selection bias, novelty effect)

**Principal (L7)**:
- Designs self-service experimentation platform for 40+ teams
- Sets org-wide standards for statistical rigor (minimum sample size, significance thresholds)
- Decides: centralized platform vs decentralized tooling (cost $2M/year vs $3M/year, velocity tradeoff)
- Connects experiments to business ROI (experimentation velocity = product iteration speed = competitive advantage)
- **Example**: "Centralized experimentation platform at Company X (8 eng, $2M/year): standardized assignment, guardrails, logging. Enabled 200 experiments/month across 40 teams (vs 50 experiments/month with decentralized approach). ROI: faster product iteration = $10M/year revenue impact. Tradeoff: 6 months to build, change management overhead."

---

## How Experimentation Connects to Other Components

### Experimentation → [[../05-evaluation/README|Evaluation]]
**Connection**: Offline evaluation predicts which models to A/B test online; correlation determines trust

**Example**: Offline NDCG has r²=0.65 with online CTR. Use offline metrics to filter 80% of bad models, A/B test promising 20%.

### Experimentation → [[../06-serving/README|Serving]]
**Connection**: A/B testing infrastructure lives in serving layer; assignment adds <1ms latency

**Example**: Serving routes 10% traffic to model v2 based on hash(user_id). Assignment logic cached in serving instances for low latency.

### Experimentation → [[../10-reliability/README|Reliability]]
**Connection**: Guardrails prevent bad experiments from causing production incidents

**Example**: Automated guardrails caught revenue -5% within 2 hours, auto-rolled back, prevented $500K loss.

---

## Key Takeaways

1. **Assignment must be consistent**: Same user → same variant (deterministic hashing)
2. **Offline metrics ≠ online metrics**: A/B tests are mandatory
3. **Guardrails prevent disasters**: Auto-rollback on metric violations
4. **Logging must be complete**: Missing data → biased results
5. **Bandits minimize regret**: But sacrifice statistical rigor
6. **Statistical pitfalls are common**: Peeking, multiple testing, selection bias

**Staff-level principle**: Experimentation infrastructure enables safe, fast model deployment. Assignment consistency, guardrails, and logging correctness are where most failures occur. Statistical rigor (power analysis, avoiding peeking) separates good from bad experiments.

**Principal-level principle**: At scale, experimentation becomes a self-service platform. Centralized platform (8 eng, $2M/year) saves money vs decentralized ($3M/year) and enables standardized methodology, but requires org-wide adoption (6 months change management). ROI: experimentation velocity determines product iteration speed. Companies that ship 200 experiments/month beat competitors shipping 50/month. Build platform when: >20 teams, similar experiment patterns, standardization benefits outweigh coordination costs.

---

**Study Path**:
1. Understand assignment consistency (deterministic hashing)
2. Learn guardrail mechanisms (automated checks, gradual rollout)
3. Study common statistical pitfalls (peeking, multiple testing)
4. Compare A/B testing vs bandits (tradeoffs)
5. Practice experiment design questions

← [[../00-index|Index]]
