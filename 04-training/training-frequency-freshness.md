# Training Frequency & Model Freshness

**The question**: How often should you retrain your model?

**Answer**: Depends on data drift rate and training cost.

**Retraining strategies**:

**1. Periodic (Schedule-based)**
- Retrain every day/week/month
- Pros: Simple, predictable
- Cons: Might retrain unnecessarily or miss drift

**2. Trigger-based (Performance degradation)**
- Retrain when performance drops >X%
- Pros: Responds to actual drift
- Cons: Reactive (already degraded before retraining)

**3. Continuous (Online learning)**
- Update model with every new example
- Pros: Always fresh
- Cons: Expensive, risk of instability

**Typical frequencies by domain**:
- Ads/recommendations: Daily (user behavior changes fast)
- Fraud detection: Weekly (fraud patterns evolve)
- Credit scoring: Monthly (user credit profiles stable)
- Image classification: Yearly (cat images don't change)

**Cost-benefit analysis**:
```
Daily retraining cost: $500/day
Performance without retraining: degrades 1%/week
Performance benefit of daily training: +0.5% vs weekly

ROI: Is +0.5% accuracy worth $3500/week extra cost?
```

**Incremental training**: Update existing model with new data (faster, cheaper than full retrain)

**Staff-level principle**: Retrain frequency should match data drift rate, constrained by training cost and business value.
