# ML-Specific Technical Debt
## Debt That Compounds ⚡

**ML debt is worse than code debt**: Code debt slows you down. ML debt silently degrades model quality, breaks training-serving parity, and creates cascading failures.

---

## Types of ML Technical Debt

### 1. Training-Serving Skew Debt

**What it is**: Different code paths for training vs serving

**Example**:
```python
# Training
features = preprocess_offline(data)  # Uses pandas, complex logic
model.fit(features, labels)

# Serving
features = preprocess_online(request)  # Uses different library, simpler logic
prediction = model.predict(features)

# Problem: Preprocessing differs → skew
```

**Cost**:
- Silent model quality degradation
- Hard to debug (offline metrics look good)
- Requires A/B tests to detect

**Paydown**: Shared preprocessing library, point-in-time correctness testing

---

### 2. Feature Debt

**What it is**: Undocumented features, tangled dependencies

**Example**:
```
feature_user_engagement depends on:
  - feature_user_history (owner: team A)
  - feature_item_popularity (owner: team B, deprecated 6 months ago but still used)
  - feature_time_of_day (computed differently in training vs serving)
```

**Cost**:
- Can't change upstream features without breaking downstream
- Features accumulate, never deleted
- Training time grows linearly with feature count

**Paydown**: Feature catalog, dependency tracking, automated deprecation

---

### 3. Model Debt

**What it is**: Model zoo chaos, no versioning, unclear ownership

**Example**:
```
/models/
  recommendation_v1.pkl      # Production? Deprecated?
  recommendation_v2.pkl      # Who owns this?
  recommendation_final.pkl   # Not actually final
  recommendation_FINAL_v3.pkl
  recommendation_use_this_one.pkl
```

**Cost**:
- Can't rollback (unclear which model was in prod)
- Can't reproduce (training code lost)
- Oncall doesn't know which model to debug

**Paydown**: Model registry (MLflow, DVC), versioning, ownership metadata

---

### 4. Feedback Loop Debt

**What it is**: Model predictions influence training labels

**Example**:
- Recommendation model surfaces popular items
- Users click popular items (shown more often)
- Next training iteration: popular items even more popular
- Result: Filter bubble, diversity collapse

**Cost**:
- Long-term model degradation
- Hard to detect (gradual drift)
- Requires intervention (exploration, debiasing)

**Paydown**: Exploration strategy, counterfactual eval, bias monitoring

---

### 5. Infrastructure Debt

**What it is**: Hardcoded configs, manual processes, single-use pipelines

**Example**:
```python
# Training script with hardcoded paths
train_data = pd.read_csv("/home/user/data/train_2023_01_15.csv")  # Breaks when file changes
model.save("/tmp/model.pkl")  # Unclear versioning

# Deploy: Manual SCP to production server
```

**Cost**:
- Can't reproduce training
- Can't automate deployment
- Each new model requires custom work

**Paydown**: Config management, CI/CD, versioned artifacts

---

## Measuring Technical Debt

**Quantify by impact**:

| Debt Type | Oncall Hours/Month | Velocity Drag | Revenue Impact | Priority |
|---|---|---|---|---|
| Training-serving skew | 20 hrs | High (blocks model updates) | $100K/month | P0 |
| Feature debt | 10 hrs | Medium | $20K/month | P1 |
| Model versioning | 5 hrs | Low | $5K/month | P2 |
| Infrastructure | 15 hrs | High | $50K/month | P0 |

**Prioritize by ROI**: Technical debt with high oncall cost + high velocity drag → pay down first

---

## When Debt Is Acceptable

**Prototype stage**: All debt acceptable (will rewrite)

**Production stage**: Tolerate debt if:
- Low impact (<5 oncall hours/month)
- Affects 1-2 people, not whole team
- Workaround exists
- Paydown cost > debt cost (for next 6 months)

**Platform stage**: Debt is unacceptable if:
- Affects multiple teams
- Blocks new use cases
- Causes outages
- Compounds over time

---

## Paying Down Debt

**Strategies**:

1. **20% time**: Dedicate 1 day/week to debt paydown
2. **Debt sprints**: 1 week every quarter, entire team focuses on debt
3. **Boy scout rule**: Leave code better than you found it (small improvements each PR)
4. **Deprecation process**: Mark features/models deprecated, delete after 6 months

**Antipattern**: "We'll pay down debt next quarter" (never happens)

---

## Key Takeaways

1. **ML debt compounds**: Training-serving skew, feedback loops get worse over time
2. **Quantify impact**: Measure oncall hours, velocity drag, revenue impact
3. **Prioritize by ROI**: Pay down debt with highest cost/impact first
4. **Some debt is fine**: Prototype debt acceptable; platform debt is not
5. **Continuous paydown**: 20% time, boy scout rule, not big-bang cleanups

**Staff-level principle**: Technical debt is inevitable. The question isn't "how do we eliminate debt?" but "how do we keep debt at manageable levels while shipping features?"
