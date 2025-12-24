# Offline vs Online Metrics Alignment
## The Evaluation Gap Problem ⚡🔥

**The fundamental problem**: Your model has 95% offline accuracy but tanks online engagement by 20%.

**Why this happens**: Offline evaluation makes assumptions (static data, perfect labels, no feedback loops) that break in production (shifting distributions, noisy labels, user adaptation).

**Staff-level insight**: The correlation between offline and online metrics is measurable, varies by domain, and should inform how much to trust offline evaluation.

---

## The Offline-Online Gap

### Offline Evaluation Assumptions

```
Training set (historical data)
    ↓
Model training
    ↓
Holdout set evaluation (offline metrics)
    ↓
Prediction: "This model is 5% better"
```

**What's assumed**:
- Training and production distributions are identical
- Labels are perfect ground truth
- User behavior is static
- No feedback loops or second-order effects
- Metrics measured offline == metrics that matter online

**What actually happens**:
- Distribution shift (user behavior changes, seasonality, world events)
- Label noise (implicit signals, delayed feedback, selection bias)
- User adaptation (users respond to model changes)
- Feedback loops (model predictions influence future labels)
- Offline proxies don't capture business value

---

## Common Divergence Patterns 🔥

### 1. Distribution Shift
**Example**: Recommendation model trained on 2023 data, deployed in 2024
- **Offline**: 0.85 AUC on 2023 holdout set
- **Online**: 0.72 AUC on live 2024 traffic
- **Cause**: User preferences shifted, new content types, competitor behavior

### 2. Label Noise
**Example**: Predicting "user will click ad"
- **Offline labels**: Historical clicks (binary)
- **Reality**: Accidental clicks, bot traffic, position bias
- **Result**: Model optimizes for clicks, not revenue (many clicks, low conversions)

### 3. Feedback Loops
**Example**: Content recommendation system
- **Offline**: Model trained on historical user-item interactions
- **Online**: Model predictions change what users see, which changes future interactions
- **Result**: Filter bubbles, popularity bias amplification, diversity collapse

### 4. Metric Proxy Mismatch
**Example**: News ranking system
- **Offline metric**: Click-through rate (CTR)
- **Business metric**: Long-term engagement, subscriptions
- **Result**: Clickbait performs well offline, destroys brand trust online

---

## Measuring Offline-Online Correlation

### Method 1: Historical Backtesting

Deploy multiple models historically, measure both offline and online metrics:

```
Model A: Offline AUC 0.80 → Online CTR 2.1%
Model B: Offline AUC 0.82 → Online CTR 2.3%
Model C: Offline AUC 0.85 → Online CTR 2.2%
Model D: Offline AUC 0.83 → Online CTR 2.5%

Pearson correlation: r = 0.65 (moderate)
→ Offline AUC somewhat predictive but noisy
```

**When correlation is strong (r > 0.8)**:
- Trust offline metrics for iteration
- Use online experimentation for final validation
- Offline evaluation accelerates development

**When correlation is weak (r < 0.5)**:
- Offline metrics misleading
- Need more online experimentation
- Consider better proxy metrics or direct online RL

### Method 2: Offline Metric Audit

For each offline metric, ask:
1. **What user behavior does this measure?** (clicks, watch time, purchases)
2. **How noisy are the labels?** (implicit signals, delayed feedback)
3. **Does this correlate with business outcomes?** (revenue, retention, satisfaction)

**Example: Recommendation System**

| Offline Metric | Label Source | Noise Level | Business Correlation | Use Case |
|---|---|---|---|---|
| AUC | Historical clicks | High (position bias) | Low (clicks ≠ satisfaction) | Debugging only |
| NDCG@10 | Historical clicks | Medium | Medium | Model comparison |
| Diversity@10 | Computed | Low | High (retention) | Quality gate |
| Expected watch time | Historical | Medium | High (engagement) | Primary metric |

---

## Bridging the Gap: Strategies

### 1. Better Proxy Metrics

**Bad proxy**: CTR (optimizes for clickbait)
**Better proxy**: CTR × dwell time (requires engagement)
**Best proxy**: CTR × dwell time × return rate (long-term value)

**Implementation**:
```
Offline label = click × min(dwell_time / expected_time, 1.0) × (1 if user returns in 7d else 0)

→ Requires delayed labels, longer experiment times
→ But correlates much better with business metrics
```

### 2. Counterfactual Evaluation

**Problem**: Offline data is biased by previous model's decisions

**Solution**: Inverse propensity scoring (IPS)

```
Offline metric = Σ (label × 1{new_model_would_show} / P(shown | old_model))

→ Reweights examples by probability they'd appear under new model
→ Reduces distribution shift bias
```

**When it works**: Exploration in production (randomization, epsilon-greedy)
**When it fails**: No exploration, deterministic policies, extreme propensity scores

### 3. Simulation Environments

**Approach**: Build user simulator from historical data, run online eval offline

**Example: Recommendation Simulator**
```
User state: [watched items, preferences, time of day]
    ↓
Model predicts: [recommended items]
    ↓
Simulator predicts: [clicks, watch time, satisfaction] based on historical patterns
    ↓
Measure: long-term engagement over simulated sessions
```

**Challenges**:
- Simulator accuracy (garbage in, garbage out)
- Capturing user adaptation (users change behavior in response to model)
- Computational cost (running full simulations is expensive)

### 4. Shadow Mode + Online Pre-Testing

**Staged approach**:
1. **Offline eval**: Fast iteration, rough signal (r = 0.5-0.7 correlation)
2. **Shadow mode**: Run new model on 10% traffic, measure predictions vs current model (no user impact)
3. **A/B test**: Canary 5% traffic, measure business metrics
4. **Full rollout**: If metrics hold, deploy to 100%

**Shadow mode catches**:
- Latency regressions (predictions too slow)
- Feature staleness (offline assumes fresh features, online has delays)
- Edge cases (unexpected inputs, missing data)

---

## Interview Deep-Dive Questions

### Q: "Your offline AUC improved 2% but online CTR dropped 1%. What do you investigate?"

**Weak answer**: "Maybe there's a bug in the deployment or data pipeline."

**Strong answer**:
> "First, I'd verify it's not a measurement or deployment issue—check feature distributions in shadow mode match offline, verify model version deployed correctly, ensure logging is accurate.
>
> Assuming deployment is correct, likely causes:
> 1. **Distribution shift**: Offline holdout is stale (3 months old), online traffic has different user behavior. Check metric by user cohort (new vs returning).
> 2. **Label bias**: Offline labels are historical clicks (position-biased), new model ranks items differently so position bias manifests differently. Compute position-debiased metrics.
> 3. **Second-order effects**: New model changes first item shown, which affects user engagement with entire page (not captured offline). Measure beyond-first-item metrics.
> 4. **Proxy mismatch**: AUC measures ranking quality, but CTR depends on presentation (thumbnails, titles). New model ranks content users don't click despite being higher quality. Check dwell time, return rate.
>
> Action: Run slice-based analysis (new/return users, content types), check alternative metrics (dwell time, satisfaction), measure position bias difference, consider running counterfactual evaluation."

---

## Quantitative Framework

### How Much to Trust Offline Metrics?

**Decision matrix**:

| Offline-Online Correlation | Offline Improvement | Recommended Action |
|---|---|---|
| r > 0.9 | +2% | Deploy with light A/B test (5%, 3 days) |
| r = 0.7-0.9 | +2% | Standard A/B test (10%, 1 week) |
| r = 0.5-0.7 | +2% | Extended A/B test (10%, 2 weeks) + shadow mode |
| r < 0.5 | +2% | Don't trust offline; iterate online with bandits |
| r > 0.9 | +10% | Still A/B test (large changes are risky) |
| r < 0.5 | +10% | Offline metric likely broken or misaligned |

**Staff-level principle**: The weaker the offline-online correlation, the more you need online experimentation infrastructure (bandits, multi-armed bandits, contextual bandits).

---

## Common Mistakes 🔥

1. **Assuming offline metrics generalize**: "It works on the holdout set" ≠ "it works in production"
2. **Ignoring feedback loops**: Today's model predictions become tomorrow's training labels
3. **Not measuring correlation**: Teams don't know if their offline metrics are predictive
4. **Over-indexing on statistical significance**: "p < 0.05 offline" doesn't mean online impact
5. **Treating metrics as truth**: All metrics are proxies; question what they incentivize

---

## Key Takeaways

1. **Offline ≠ Online**: Expect divergence due to distribution shift, label noise, feedback loops
2. **Measure correlation**: Track historical offline vs online metric correlation to calibrate trust
3. **Better proxies**: Design offline metrics that align with long-term business value
4. **Staged rollouts**: Shadow → canary → full deployment catches offline-online gaps
5. **When in doubt, test online**: If offline-online correlation is weak, iterate with online experimentation

**Staff-level insight**: The goal isn't perfect offline-online alignment (impossible), but quantifying the gap and designing evaluation systems accordingly.
