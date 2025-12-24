# Bandit Algorithms & Online Learning
#experimentation #bandits #thompson-sampling #epsilon-greedy

← [[../08-experimentation/README|Back to Experimentation]]

---

## What This Covers

Bandit algorithms minimize regret by adaptively allocating traffic to better-performing variants during experiments. Unlike A/B tests (fixed 50/50 split), bandits shift traffic toward winners automatically. This covers epsilon-greedy, Thompson sampling, UCB, and when to use bandits vs A/B tests.

**Why it matters**: A/B tests waste 50% traffic on inferior variants for weeks. Bandits reduce regret by shifting traffic dynamically. At Netflix, bandits reduced content recommendation regret by 30% compared to fixed A/B tests.

**When to apply**: High-frequency decisions (content ranking, ad selection), tolerate less statistical rigor, want to minimize regret.

---

## Staff-Level Considerations

### The Regret Problem in A/B Tests

```
A/B test (fixed allocation):
- Week 1-2: 50% control (CTR=2%), 50% variant (CTR=1%)
- Regret: 50% × 100k users × (2% - 1%) = 500 lost clicks

Bandit (adaptive allocation):
- Day 1: 50% control, 50% variant (explore)
- Day 2: 70% control, 30% variant (exploit better variant)
- Day 3: 90% control, 10% variant
- Regret: ~100 lost clicks (80% reduction!)
```

### Epsilon-Greedy Bandit

```python
class EpsilonGreedy:
    def __init__(self, epsilon=0.1):
        self.epsilon = epsilon
        self.variants = {}

    def select_variant(self):
        """Select variant: explore (ε) or exploit (1-ε)"""
        if random.random() < self.epsilon:
            # Explore: Random variant (10%)
            return random.choice(list(self.variants.keys()))
        else:
            # Exploit: Best variant so far (90%)
            return max(self.variants, key=lambda v: self.variants[v].avg_reward)

    def update(self, variant, reward):
        """Update variant statistics after observing reward"""
        self.variants[variant].total_reward += reward
        self.variants[variant].num_trials += 1
        self.variants[variant].avg_reward = (
            self.variants[variant].total_reward / self.variants[variant].num_trials
        )
```

### Thompson Sampling (Better Exploration)

```python
class ThompsonSampling:
    def __init__(self):
        self.variants = {
            "control": {"successes": 1, "failures": 1},
            "variant": {"successes": 1, "failures": 1}
        }

    def select_variant(self):
        """Sample from Beta distribution for each variant, pick highest"""
        samples = {}
        for variant_name, stats in self.variants.items():
            # Sample from Beta(successes + 1, failures + 1)
            sample = np.random.beta(stats["successes"] + 1, stats["failures"] + 1)
            samples[variant_name] = sample

        # Select variant with highest sample
        return max(samples, key=samples.get)

    def update(self, variant, reward):
        """Update Beta distribution parameters"""
        if reward == 1:
            self.variants[variant]["successes"] += 1
        else:
            self.variants[variant]["failures"] += 1
```

### A/B Test vs Bandits Tradeoffs

| Approach | Traffic Waste | Statistical Rigor | Complexity | When to Use |
|----------|---------------|-------------------|------------|-------------|
| A/B test | High (50% on worse variant) | High (clear significance) | Low | Model deployments, need rigor |
| Epsilon-greedy | Medium (10% explore) | Medium | Medium | Content ranking, ads |
| Thompson Sampling | Low (adapts quickly) | Medium (harder to analyze) | High | High-frequency decisions |

---

## Principal-Level Perspective

At organizational scale, bandits are an **infrastructure decision**. Do all teams implement their own bandits (duplicate work) or build centralized bandit platform?

**Real example**: Company X (20 product teams using bandits for content ranking). Built centralized bandit platform (3-person team, $600K/year) serving all teams. Alternative: each team builds own ($400K × 20 teams = $8M/year duplicate work). ROI: $7.4M/year savings.

**When to centralize**: >5 teams using bandits. Build platform with standard algorithms (Thompson sampling, UCB), self-service API, monitoring.

---

## Interview Application

### Question: "When would you use a bandit algorithm instead of A/B testing?"

#### ✅ Strong Answer (L6)
"Use bandits when:
1. **High-frequency decisions**: Content ranking (millions of decisions/day), ad selection
2. **OK with less rigor**: Don't need p-values for deployment decisions
3. **Minimize regret**: Want to shift traffic to winner automatically

Use A/B tests when:
1. **Model deployments**: Need clear statistical evidence before promoting
2. **Low-frequency**: Deploy once per month, not millions of times per day
3. **Regulatory requirements**: Need p-values, significance tests

**Example**: Content recommendation system with 10M users/day, testing 5 ranking algorithms. Bandit reduces regret by 40% vs A/B test (shift traffic to winners in days vs weeks)."

#### 🎯 Principal Extension (L7)
"At org scale, bandits require infrastructure: Centralized bandit platform (3-person team, $600K/year) vs per-team ($8M/year). Build at >5 teams. Platform provides: Thompson sampling, UCB, monitoring, self-service API. ROI: $7.4M/year savings + faster iteration."

---

## Key Takeaways

1. **Bandits minimize regret**: Shift traffic to winners automatically, reduce regret 30-40% vs fixed A/B tests
2. **Exploration-exploitation tradeoff**: Epsilon-greedy (10% explore), Thompson sampling (probabilistic)
3. **Use for high-frequency decisions**: Content ranking, ads. Not for model deployments (need rigor).
4. **Less statistical rigor**: Harder to compute p-values, confidence intervals
5. **Centralize at scale**: >5 teams → build platform ($600K/year vs $8M/year per-team)

**Staff principle**: Bandits reduce regret by adaptive allocation but sacrifice statistical rigor. Use for high-frequency decisions (content, ads) where regret minimization matters more than p-values.

**Principal principle**: At scale (>5 teams), centralized bandit platform saves $7M/year vs per-team implementation. Standard algorithms (Thompson sampling), self-service API, monitoring.

---

← [[../08-experimentation/README|Back to Experimentation]]
