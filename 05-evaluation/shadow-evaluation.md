# Shadow Evaluation Infrastructure
## Testing in Production Without User Impact 🎯

**The problem**: Your new model looks great offline (92% accuracy), but you're terrified to deploy it because offline evaluation missed something critical last time.

**The solution**: Shadow mode—run the new model on live traffic alongside the production model, log predictions, compare results, catch issues before users see them.

**Staff-level insight**: Shadow mode is the bridge between offline evaluation and online A/B testing. It catches production-specific issues (latency, feature staleness, edge cases) without user risk.

---

## What is Shadow Mode?

**Definition**: Running a new model (or system) on production traffic, logging its predictions, but **not serving those predictions to users**.

```
User request
    ↓
Feature fetch
    ├─→ Production model → Serve to user
    └─→ Shadow model → Log only (no user impact)
```

**What you measure**:
- Prediction latency (is new model faster/slower?)
- Prediction differences (how often does new model disagree?)
- Feature availability (does new model use features that don't exist yet?)
- Error rates (does new model crash on edge cases?)
- Early metric signals (if you have labels, compute offline metrics on live data)

**What you don't measure**:
- User behavior (users never see shadow predictions)
- Business metrics (no impact on CTR, revenue, retention)
- Second-order effects (no feedback loops)

---

## When Shadow Mode Catches Issues

### Issue 1: Latency Regressions

**Offline**: Model inference is 20ms in test environment
**Shadow**: Model inference is 200ms in production

**Why the difference**:
- Production feature fetching is slower (cross-datacenter latency)
- Production traffic has larger batch sizes
- Production model runs on CPU (offline testing used GPU)
- Concurrent requests cause resource contention

**Caught by shadow mode**: Yes, immediately visible in latency metrics

### Issue 2: Feature Staleness

**Offline**: Model uses features computed on historical data (assumed fresh)
**Shadow**: 30% of features are >1 hour stale in production

**Why the difference**:
- Offline data pipeline is batch (runs nightly)
- Online feature store has caching with TTL
- Some features aren't available in real-time yet

**Caught by shadow mode**: Yes, can log feature timestamps and measure staleness

### Issue 3: Missing Features / Edge Cases

**Offline**: Model assumes all features always available
**Shadow**: 5% of requests have missing features (new users, cold-start items)

**Why the difference**:
- Test data is clean (missing values imputed)
- Production has genuinely missing data (new entities, upstream failures)

**Caught by shadow mode**: Yes, error logs show missing feature exceptions

### Issue 4: Prediction Distribution Shift

**Offline**: Model predictions range from 0.1 to 0.9, nicely calibrated
**Shadow**: Model predictions cluster at 0.05 and 0.95 (overconfident)

**Why the difference**:
- Production traffic has more extreme cases (bot traffic, spam, outliers)
- Online features have different distributions than offline features

**Caught by shadow mode**: Yes, can compare prediction histograms

---

## When Shadow Mode Lies

### Limitation 1: No User Behavior

**Example**: Recommendation model

**Shadow prediction**: "User will click on item A (0.8 probability)"
**Production model**: Shows item B
**User clicks**: Item B (never saw item A)

**Can't measure**: Would the user have clicked on item A?

**Workaround**: If production model randomizes a bit (epsilon-greedy), shadow model can evaluate on the randomized traffic. Otherwise, need A/B test.

### Limitation 2: No State Changes

**Example**: Chatbot conversation

**Shadow model**: Predicts next response based on current conversation state
**Production model**: Serves different response, which changes conversation flow
**Next turn**: Shadow model's context is now invalid (user responded to production model's answer)

**Can't measure**: Multi-turn quality

**Workaround**: Limited shadow evaluation (single-turn predictions only), need A/B test for full conversation quality.

### Limitation 3: No Timing Dependencies

**Example**: Real-time bidding

**Shadow model**: Computes bid in 150ms
**Production model**: Computes bid in 50ms, gets to auction first
**Result**: Production wins auction, shadow model's bid is irrelevant

**Can't measure**: Actual win rate (shadow model never participates)

**Workaround**: Log "would have won" if shadow bid > winning bid, but doesn't capture competitive dynamics.

### Limitation 4: No Feedback Loops

**Example**: Content ranking

**Shadow model**: Ranks content differently
**User engagement**: Based on production rankings (users click/watch production results)
**Future labels**: Generated from production model's choices

**Can't measure**: Long-term impact on user behavior or content ecosystem

**Workaround**: Need A/B test to measure feedback loop effects.

---

## Implementation Patterns

### Pattern 1: Traffic Sampling

**Full shadow (100% traffic)**:
- **Pros**: Maximum signal, catches rare edge cases
- **Cons**: 2× inference cost, potential resource contention

**Sampled shadow (10% traffic)**:
- **Pros**: 1.1× inference cost, reduces load
- **Cons**: Slower to detect issues, might miss rare bugs

**Staff-level decision**: Sample by risk tolerance

```
High-risk deployment (major model architecture change):
  → 100% shadow for 3 days (catch everything)

Low-risk deployment (hyperparameter tweak):
  → 10% shadow for 1 day (reduce cost)
```

### Pattern 2: Prediction Logging

**What to log**:
```json
{
  "request_id": "abc123",
  "timestamp": "2024-01-15T10:30:00Z",
  "model_version": "v2.1.0",
  "production_prediction": 0.75,
  "shadow_prediction": 0.82,
  "prediction_latency_ms": 45,
  "features": {
    "user_id": "user789",
    "item_id": "item456",
    "feature_freshness_sec": 120
  },
  "feature_availability": {
    "user_history": true,
    "item_embedding": true,
    "realtime_context": false  # Missing!
  }
}
```

**Storage**:
- **Short-term** (24-48 hours): Full logs in fast storage (ElasticSearch, BigQuery streaming)
- **Long-term** (30 days): Sampled logs (1%) for trend analysis

### Pattern 3: Shadow Metrics Dashboard

**Real-time dashboard** (updated every 5 minutes):

```
Shadow Evaluation: model_v2 vs production_model_v1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Latency:
  Production p50:  42ms
  Shadow p50:      48ms (+14%)
  Shadow p99:      210ms (+40%) ⚠️

Prediction Differences:
  Agreement rate:  87% (same top-1 item)
  Avg score diff:  0.08 (shadow slightly higher confidence)
  Large diff (>0.3): 5% of requests

Feature Availability:
  Production:     98% features available
  Shadow:         94% features available ⚠️
  Missing in shadow: realtime_user_context (12% of requests)

Error Rate:
  Production:     0.01%
  Shadow:         0.05% ⚠️
  Shadow errors:  KeyError on feature 'user_embedding_v2' (new feature)

Early Metrics (on labeled subset):
  Production CTR: 3.1%
  Shadow CTR:     3.3% (+6%)  [Based on 10K labeled requests]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Action items from dashboard**:
1. p99 latency too high → Investigate shadow model serving infrastructure
2. Missing features → Ensure `realtime_user_context` deployed before A/B test
3. Shadow errors → Fix `user_embedding_v2` lookup logic
4. Early CTR signal positive → Proceed to A/B test

---

## Cost-Performance Trade-offs

### Cost Analysis

**Example: Recommendation system**

| Deployment Stage | Traffic % | Inference Cost | Logging Cost | Total Cost | Risk |
|---|---|---|---|---|---|
| No shadow | 100% | $1000/day | $200/day | $1200/day | High (blind deploy) |
| 10% shadow | 110% | $1100/day | $250/day | $1350/day | Medium |
| 100% shadow | 200% | $2000/day | $500/day | $2500/day | Low |

**Staff-level decision**:
- If inference is cheap (CPU-based, <10ms): Use 100% shadow
- If inference is expensive (GPU-based, complex model): Use 10-20% shadow
- Duration: 1-3 days (balance between signal and cost)

### Shadow Duration

**Too short (< 1 day)**:
- Miss daily seasonality (weekday vs weekend)
- Insufficient sample size for rare events
- Can't detect slow degradation

**Too long (> 1 week)**:
- Expensive (extra inference cost)
- Delays deployment
- Risk aversion (over-optimization)

**Recommended**: 3-5 days
- Captures weekday + weekend traffic
- Sufficient for statistical significance
- Fast enough to maintain velocity

---

## Transitioning Shadow → Canary → Full Rollout

**Staged deployment strategy**:

### Stage 1: Shadow Mode (3 days)

**Goal**: Catch infrastructure issues, feature availability, latency regressions

**Criteria to proceed**:
- Shadow latency p99 < 1.5× production
- Shadow error rate < 2× production
- No missing critical features
- No crashes or exceptions in logs

### Stage 2: Canary (5% traffic, 1 week)

**Goal**: Measure actual user impact on business metrics

**Criteria to proceed**:
- No statistically significant degradation in critical metrics (CTR, revenue, retention)
- Latency SLA maintained (p99 < threshold)
- Error rate < baseline

### Stage 3: Full Rollout (100% traffic)

**Goal**: Ship to all users

**Rollback triggers**:
- Critical metrics drop >5%
- Error rate >2× baseline
- Latency SLA violation

**Staff-level principle**: Shadow mode de-risks Stage 1→2 transition. Without shadow mode, you go straight from offline eval to canary, which is riskier and slower (need longer canary period).

---

## Interview Deep-Dive Questions

### Q: "You've run shadow mode for 3 days. Shadow model has 10% higher latency but predictions look 5% better on early metrics. Do you proceed to A/B test?"

**Weak answer**: "Yes, better predictions are worth higher latency."

**Strong answer**:
> "It depends on whether the latency increase violates SLAs and the confidence in 'better predictions'. Here's my thought process:
>
> **Latency analysis**:
> - What's the absolute latency? If production is 50ms and shadow is 55ms, +10% is fine (both well under typical 200ms SLA).
> - If production is 500ms and shadow is 550ms, +10% might push us over p99 SLA (e.g., 600ms), causing timeouts and degraded UX.
> - Where's the latency increase? If it's inference time, can we optimize (model quantization, batching)? If it's feature fetching, can we parallelize or cache?
>
> **Metric confidence**:
> - 'Predictions look 5% better on early metrics'—what sample size? If this is based on 1K labeled requests over 3 days, confidence interval is huge (±10% at 95% CI). Not actionable.
> - If it's based on 100K requests, ±1% CI, then 5% improvement is statistically significant (p < 0.01).
>
> **Decision matrix**:
> 1. **Latency OK + metrics promising**: Proceed to A/B test
> 2. **Latency violation + metrics promising**: Optimize latency first, run shadow again
> 3. **Latency OK + metrics unclear**: Extend shadow mode or proceed to A/B test with close monitoring
> 4. **Latency violation + metrics unclear**: Do not proceed, fix latency issue
>
> I'd also check: Did shadow model have higher error rate? Any feature availability issues? Any slice-specific problems (e.g., latency regression only for mobile users)? These could indicate issues that would appear in A/B test."

---

## Key Takeaways

1. **Shadow mode bridges offline → online**: Catches production-specific issues (latency, features, edge cases) before user impact
2. **Shadow mode has limits**: Can't measure user behavior, state-dependent interactions, or feedback loops—need A/B tests for those
3. **Cost-performance trade-off**: 10% shadow for cheap inference, 100% for expensive or high-risk deployments
4. **Duration matters**: 3-5 days captures daily patterns without excessive cost
5. **Staged rollout**: Shadow (infra validation) → Canary (metric validation) → Full rollout (ship it)

**Staff-level principle**: Shadow mode is cheapest risk mitigation. Spending $500 on 3 days of shadow evaluation catches bugs that would cost $50K in bad A/B tests or $500K in bad full rollouts.
