# Evaluation & Validation
## Why This Matters for Staff+ Interviews

**What interviewers test**: Understanding that offline metrics ≠ online impact

The evaluation domain is where most ML systems reveal their real-world limitations. A model with 95% offline accuracy might have 70% online precision. A system that looks great in backtests might fail A/B tests. Staff-level engineers understand this gap and design evaluation systems that catch problems before production.

**Staff-level perspective**: Evaluation is about measuring the gap between offline metrics and online impact. Staff engineers design evaluation systems that quantify offline-online correlation, implement slice-based analysis for critical segments, and use statistical rigor for regression detection.

**Principal-level perspective**: Evaluation at organizational scale is about metric strategy and platform infrastructure. A Principal engineer decides: Do we build centralized evaluation platform (5-person team, $1M/year, consistent metrics across 40 teams) or let each team own evaluation (inconsistent, hard to compare models across teams)? At Company X with 100+ models, centralized metrics platform saved $5M/year vs each team building their own, but required org-wide metric standardization. Key decision: evaluation rigor vs experimentation velocity—over-testing slows iteration, under-testing risks production failures.

**Red flag**: Treating offline metrics as ground truth for production behavior
**Staff signal**: Designing evaluation systems that predict online impact, with explicit measurement of correlation

---

## Core Topics

### 1. [[offline-vs-online-metrics|Offline vs Online Metrics Alignment]] 🔥
**Why critical**: Offline metrics optimize for the wrong thing 70% of the time
- When offline AUC/accuracy predicts online CTR/revenue
- Measuring offline-online metric correlation
- Proxy metrics vs business metrics
- Common divergence causes (distribution shift, user behavior, feedback loops)

### 2. [[slice-analysis|Slice-Based Analysis & Fairness]] 🎯
**Why critical**: Aggregate metrics hide segment-specific failures
- Identifying critical slices (power users, new users, geographies)
- Detecting performance degradation in minority groups
- Fairness metrics (demographic parity, equalized odds)
- Trade-offs between overall vs slice-specific performance

### 3. [[regression-detection|Regression Detection Systems]] ⚡
**Why critical**: Catching model quality degradation before user impact
- Statistical tests for metric changes (t-tests, Mann-Whitney, bootstrap)
- Setting regression thresholds (absolute vs relative)
- Automated vs manual review workflows
- Handling metric noise and variance

### 4. [[shadow-evaluation|Shadow Evaluation Infrastructure]] 🎯
**Why critical**: Testing in production without user impact
- Shadow traffic vs replay vs synthetic traffic
- When shadow mode lies (user state, timing dependencies)
- Cost-performance trade-offs (100% shadow vs sampled)
- Transitioning shadow → canary → full rollout

### 5. [[model-comparability|Model Comparability Challenges]]
**Why critical**: Comparing models fairly is harder than it looks
- Training/test set leakage across experiments
- Controlling for data recency and quality
- Handling different feature sets and preprocessing
- Reproducibility and environment drift

---

## Interview Anti-Patterns

❌ **Signals junior/mid-level thinking**:
- "We'll measure AUC and accuracy on a holdout set"
- "If offline metrics improve, deploy to production"
- "Monitor aggregate metrics like p50 latency"
- "Run A/B tests for 1 week and check if metrics improve"

✅ **Signals Staff+ thinking**:
- "Let's quantify offline-online correlation historically before trusting offline metrics"
- "We need slice-based analysis for [specific user segments] because..."
- "Regression detection with multiple statistical tests and adjustable thresholds"
- "Shadow mode with 10% traffic to measure divergence before canary"

---

## Staff-Level Interview Framework

When asked about evaluation:

1. **Clarify business metrics** (revenue, engagement, retention) vs ML metrics (AUC, NDCG)
2. **Discuss offline-online gap** and historical correlation
3. **Identify critical slices** where failures matter most
4. **Design regression detection** with statistical rigor
5. **Plan staged rollout** (shadow → canary → production)

**Example strong answer**:
> "First, I'd establish which business metrics we care about—let's say 7-day retention for a recommendation system. Historically, we should measure how well our offline metrics (NDCG, diversity) correlate with online retention. If correlation is weak (r² < 0.5), we need better proxy metrics or more online experimentation.
>
> For regression detection, I'd use multiple tests: t-test for mean changes, Mann-Whitney for distribution shifts, and bootstrap for confidence intervals. Thresholds should be -2% relative for critical metrics, -5% for secondary metrics, adjusted based on historical variance.
>
> Before deploying any model, run shadow mode at 10% traffic for 3 days to measure prediction latency, feature freshness, and early metric signals. If shadow metrics look good, canary at 5% for 1 week with automatic rollback if retention drops >1%. This catches issues before full user impact."

---

## Common Failure Modes 🔥

1. **Offline-online divergence**: Offline NDCG improves but online CTR drops (user behavior ≠ labels)
2. **Slice failures**: Aggregate metrics up but new users have 30% worse experience
3. **False positives in regression detection**: Noisy metrics trigger false alerts, teams ignore real regressions
4. **Shadow mode lies**: Shadow traffic doesn't capture user state or real-time constraints
5. **Metric gaming**: Optimizing for measurable metrics at expense of unmeasured user value

---

## What Distinguishes Levels

**Senior (L5)**:
- Knows standard metrics (precision, recall, AUC, NDCG)
- Can run offline evaluation on holdout set
- Understands A/B testing basics

**Staff (L6)**:
- Quantifies offline-online correlation and designs metrics accordingly
- Implements slice-based analysis for critical segments
- Designs regression detection systems with statistical rigor
- Uses shadow mode strategically to de-risk deployments

**Principal (L7)**:
- Sets metric strategy across ML platform (which metrics to trust, standardization)
- Designs evaluation infrastructure serving multiple teams (centralized vs federated)
- Identifies when evaluation systems are bottleneck to velocity (over-testing kills iteration)
- Connects evaluation rigor to business risk and cost (high-risk products need more testing)
- **Example**: "At Company X with 50 ML teams, centralized metrics platform (5 eng, $1M/year) provided consistent evaluation across org. Enabled cross-team model comparisons (which team's ranking model is better?). ROI: saved $5M/year vs each team building own evaluation infra. Tradeoff: required org-wide metric standardization (coordination overhead)."

---

## How Evaluation Connects to Other Components

### Evaluation → [[../04-training/README|Training]]
**Connection**: Evaluation determines which trained model candidates to deploy

**Example**: Training produces 50 model variants per week. Evaluation pipeline automatically selects top 3 based on offline metrics for A/B testing.

### Evaluation ↔ [[../08-experimentation/README|Experimentation]]
**Connection**: Offline evaluation predicts online A/B test results; correlation determines trust in offline metrics

**Example**: Measured offline-online correlation: offline NDCG has r²=0.65 with online CTR. Good enough to filter 80% of bad models offline, test remaining 20% online.

### Evaluation → [[../10-reliability/README|Reliability]]
**Connection**: Regression detection systems monitor production model quality

**Example**: Automated regression detection caught 5% model quality drop within 2 hours, rolled back before user impact. Saved $100K in potential revenue loss.

---

## Key Takeaways

1. **Offline metrics are proxies**: They're useful for iteration but don't predict production impact without validation
2. **Measure the gap**: Explicitly track offline-online correlation over time
3. **Slice-based analysis**: Aggregate metrics hide critical failures
4. **Statistical rigor**: Regression detection needs proper hypothesis testing
5. **Staged rollouts**: Shadow → canary → production with automatic rollback

**Staff-level principle**: Evaluation systems should catch problems proportional to their user impact, with cost-benefit analysis of detection coverage vs experimentation velocity.

**Principal-level principle**: Evaluation at scale requires organizational metric standardization. Centralized evaluation platform makes sense at 20+ teams for consistent model comparisons, but requires coordination overhead. Balance: evaluation rigor (catch bad models) vs velocity (ship fast). Over-testing (requiring 99% confidence) kills iteration speed. Under-testing (no offline evaluation) risks production failures. Optimal: use offline metrics to filter 80% of obviously bad models, A/B test the promising 20%.
