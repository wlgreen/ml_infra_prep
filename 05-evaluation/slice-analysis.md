# Slice-Based Analysis & Fairness
## Beyond Aggregate Metrics 🎯

**The problem**: Your model has 90% overall accuracy, but 60% accuracy for users in India, 45% for users over 65, and 95% for power users in San Francisco.

**Why aggregate metrics lie**: Averages hide systematic failures in important user segments. A model can improve aggregate metrics while making critical slices worse.

**Staff-level insight**: Slice-based analysis isn't just about fairness—it's about understanding which user segments drive business value and ensuring quality where it matters.

---

## What is Slice-Based Analysis?

**Definition**: Evaluating model performance on specific data subsets (slices) rather than aggregate metrics.

**Slices can be**:
- Demographics: age, gender, location, language
- User behavior: new vs returning, engagement level, device type
- Content attributes: category, recency, popularity
- Intersections: "new mobile users in Brazil viewing sports content"

---

## Why Slices Matter

### 1. Business Impact is Not Uniform

**Example: E-commerce Recommendation**

| User Segment | % of Users | Revenue per User | Total Revenue Impact |
|---|---|---|---|
| Power users (10+ orders/month) | 5% | $200/month | 40% of revenue |
| Regular users (2-10 orders/month) | 25% | $50/month | 50% of revenue |
| Casual users (< 2 orders/month) | 70% | $5/month | 10% of revenue |

**Aggregate metrics hide this**:
- Model A: 80% overall accuracy, 85% accuracy for power users → Better for business
- Model B: 82% overall accuracy, 75% accuracy for power users → Worse for business

**Staff-level decision**: Optimize for revenue-weighted metrics, not uniform accuracy.

### 2. Failures Concentrate in Slices

**Example: Speech Recognition System**

| Slice | Accuracy |
|---|---|
| Overall | 92% |
| Native English speakers | 96% |
| Non-native speakers | 82% |
| Heavy accents (Indian English) | 68% |
| Background noise | 75% |

**Problem**: Aggregate 92% looks good, but system is unusable for 30% of users.

### 3. Regulatory and Fairness Requirements

**Legal constraints** (EU AI Act, GDPR, US anti-discrimination law):
- Cannot discriminate on protected attributes (race, gender, age, disability)
- Must provide equal service quality across demographic groups
- Need documented fairness testing

---

## Identifying Critical Slices

### Strategy 1: Business-Driven Slices

**Ask**: "Which user segments drive retention/revenue/growth?"

**Example: Video Streaming**
- New users (first 7 days) → retention critical
- Subscribers vs free tier → revenue critical
- Power users (>10 hrs/week) → advocacy/churn critical

**Implementation**:
```
Critical slices = [
    "new_user_first_week",
    "paying_subscribers",
    "power_users_high_engagement",
    "at_risk_users_low_recent_activity"
]

For each model evaluation:
    Report aggregate metrics
    Report per-slice metrics for critical slices
    Require: no slice degrades > 2% vs baseline
```

### Strategy 2: Data-Driven Slice Discovery

**Automated approach**: Find slices where model underperforms

**Algorithm**:
```python
def find_underperforming_slices(predictions, labels, features):
    """
    Use decision trees to find feature combinations
    where error rate is high
    """
    errors = (predictions != labels)
    tree = DecisionTreeClassifier(max_depth=3)
    tree.fit(features, errors)

    # Extract leaves with high error rate
    slices = []
    for leaf in tree.leaves:
        if leaf.error_rate > overall_error_rate * 1.5:
            slices.append(leaf.conditions)  # e.g., "age > 65 AND device=mobile"

    return slices
```

**Real example (Google's Fairness Indicators)**:
- Automatically test 1000s of slice combinations
- Flag slices with >20% relative performance drop
- Prioritize by slice size and business impact

### Strategy 3: Intersectional Analysis

**Problem**: Intersections reveal hidden biases

**Example**: Hiring ML Model

| Slice | Success Rate |
|---|---|
| Overall | 75% |
| Women | 72% |
| Computer Science degree | 78% |
| Women + CS degree | 65% ← **Problem** |

**Insight**: Model penalizes women with CS degrees specifically (intersectional bias).

**Staff-level practice**: Always check top-k intersections, not just individual attributes.

---

## Fairness Metrics

### Metric 1: Demographic Parity

**Definition**: P(positive prediction | group A) = P(positive prediction | group B)

**Example**:
- Loan approvals: 40% of group A approved, 40% of group B approved

**When to use**: Legal requirements for equal treatment

**Limitation**: Ignores base rates (groups may have different qualification rates)

### Metric 2: Equal Opportunity

**Definition**: P(positive prediction | positive label, group A) = P(positive prediction | positive label, group B)

**Example**:
- Of qualified candidates, equal % approved in both groups

**When to use**: Outcome-focused fairness (don't discriminate against qualified individuals)

### Metric 3: Equalized Odds

**Definition**: Equal TPR and FPR across groups

**Example**:
- True positive rate: 80% for both groups
- False positive rate: 5% for both groups

**When to use**: Minimize harm from both false positives and false negatives

### Metric 4: Calibration

**Definition**: P(positive label | score=s, group A) = P(positive label | score=s, group B)

**Example**:
- If model says 70% chance of success, actual success rate is 70% in all groups

**When to use**: Scores need to be interpretable probabilities

---

## Trade-offs in Slice-Based Optimization

### 1. Overall Performance vs Slice Performance

**Scenario**: Optimizing for worst-case slice often hurts overall metrics

**Example: Fraud Detection**

| Approach | Overall Precision | Precision for "high-risk countries" slice |
|---|---|---|
| Optimize overall | 95% | 70% |
| Optimize worst-case slice | 90% | 85% |

**Decision framework**:
- If slice is 1% of traffic → probably optimize overall
- If slice is 20% of revenue → optimize slice
- If slice is legally protected → must meet fairness constraints

### 2. Multiple Slices with Conflicting Needs

**Example: Content Recommendation**

| Slice | Optimal Strategy |
|---|---|
| New users | Show popular, safe content |
| Power users | Show niche, personalized content |
| Mobile users | Optimize for load time, small assets |
| Desktop users | Rich media, longer content |

**Resolution strategies**:
1. **Multi-task learning**: Shared model with slice-specific heads
2. **Slice-specific models**: Different models per slice (operational complexity)
3. **Weighted loss**: `Loss = 0.4×L_new + 0.3×L_power + 0.2×L_mobile + 0.1×L_desktop`

---

## Implementation Patterns

### Pattern 1: Slice-Based Metrics Dashboard

```
Offline Evaluation Report:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Overall Metrics:
  Precision: 0.87 (+0.02 vs baseline)
  Recall: 0.82 (+0.01 vs baseline)

Critical Slices:
  new_users_first_week:
    Precision: 0.81 (-0.03 vs baseline) ⚠️ REGRESSION
    Recall: 0.78 (+0.00 vs baseline)

  high_value_users:
    Precision: 0.92 (+0.04 vs baseline)
    Recall: 0.88 (+0.03 vs baseline)

  mobile_low_bandwidth:
    Precision: 0.79 (+0.01 vs baseline)
    Recall: 0.75 (+0.02 vs baseline)

Fairness Metrics:
  Demographic parity (gender): 0.03 (threshold: 0.05) ✓
  Equal opportunity (age): 0.07 (threshold: 0.10) ✓

RECOMMENDATION: DO NOT DEPLOY - new user regression
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Pattern 2: Slice-Based Guardrails

```python
def evaluate_with_slice_guardrails(model, test_data, critical_slices):
    """
    Enforce: no critical slice can degrade >2% vs baseline
    """
    overall_metrics = compute_metrics(model, test_data)

    for slice_name, slice_data in critical_slices.items():
        slice_metrics = compute_metrics(model, slice_data)
        baseline_metrics = load_baseline_metrics(slice_name)

        for metric_name, metric_value in slice_metrics.items():
            baseline_value = baseline_metrics[metric_name]
            relative_change = (metric_value - baseline_value) / baseline_value

            if relative_change < -0.02:  # >2% degradation
                raise SliceRegressionError(
                    f"Slice {slice_name} degraded {metric_name} "
                    f"by {relative_change:.1%}"
                )

    return overall_metrics, slice_metrics
```

### Pattern 3: Slice-Weighted Loss

```python
def slice_weighted_loss(predictions, labels, slice_weights):
    """
    Loss = Σ w_slice × loss_slice

    Where w_slice ∝ business_value_slice
    """
    total_loss = 0
    for slice_name, weight in slice_weights.items():
        slice_mask = get_slice_mask(slice_name)
        slice_loss = compute_loss(
            predictions[slice_mask],
            labels[slice_mask]
        )
        total_loss += weight * slice_loss

    return total_loss

# Example weights
slice_weights = {
    "high_value_users": 0.5,    # 50% of loss from 5% of users
    "regular_users": 0.35,      # 35% of loss from 30% of users
    "casual_users": 0.15,       # 15% of loss from 65% of users
}
```

---

## Interview Deep-Dive Questions

### Q: "Your model has 90% overall accuracy. Is this good enough to deploy?"

**Weak answer**: "Yes, 90% is a good accuracy for most applications."

**Strong answer**:
> "It depends on slice-level performance and business impact. Questions I'd ask:
>
> 1. **What's the distribution of errors?** If 90% overall but 60% for new users who drive growth, that's a problem. I'd break down accuracy by critical segments: new vs returning, high-value vs casual, different geographies.
>
> 2. **What's the cost of errors?** In fraud detection, false negatives cost $100 each, false positives cost $1. 90% accuracy could mean terrible business outcomes if we're missing 20% of fraud. I'd look at precision/recall, not just accuracy, and weight by business cost.
>
> 3. **Are there fairness constraints?** If this affects hiring, lending, or content moderation, I need to check demographic parity and equal opportunity across protected groups. 90% overall could hide 70% for certain demographics, creating legal risk.
>
> 4. **How does this compare to baseline?** If current system is 85%, +5% is meaningful. If it's 89%, +1% might not be worth deployment risk.
>
> I'd create a slice-based dashboard showing performance for top 5-10 critical segments, set guardrails (no slice can degrade >2%), and require sign-off from business stakeholders on slice-level trade-offs before deploying."

---

## Key Takeaways

1. **Aggregate metrics hide failures**: Always evaluate critical slices, not just overall metrics
2. **Prioritize by business impact**: Weight slices by revenue, retention, growth contribution
3. **Intersectional analysis**: Check combinations of attributes, not just individual features
4. **Guardrails**: Set minimum acceptable performance for each critical slice
5. **Trade-offs are inevitable**: Optimizing one slice often hurts another; make explicit business decisions

**Staff-level principle**: Slice-based analysis is how you connect model performance to business outcomes and regulatory constraints. It's not optional—it's how you avoid shipping models that look good on paper but fail in production.
