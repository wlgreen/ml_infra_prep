# Assignment Consistency
#experimentation #assignment #hashing #consistency

← [[../08-experimentation/README|Back to Experimentation]]

---

## What This Covers

Assignment consistency is the **#1 failure mode** in A/B testing. This covers why users must see the same variant every time, how to implement deterministic hash-based assignment, common pitfalls that break consistency (config changes, hash collisions, timestamp-based assignment), and how to validate assignment correctness.

**Why it matters**: If users see different variants across sessions, experiment results are biased and invalid. A user who switches from control → variant has different behavior than a user consistently in one variant. This is a **silent failure** that invalidates your entire experiment.

**When to apply**: Every A/B test, every experiment with user assignment, any system that requires stable grouping.

---

## Staff-Level Considerations

### The Problem: Users Must See Same Variant

**Scenario**: User visits your site multiple times:
- Session 1: User sees variant A (new ranking algorithm)
- Session 2: User sees variant B (old ranking algorithm) ← **WRONG!**
- Session 3: User sees variant A again

**Why this breaks experiments**:
- User behavior changes based on variant switching (confusion, learning effects)
- Metrics are contaminated (can't attribute outcomes to specific variant)
- Statistical tests assume stable group membership

**Correct behavior**:
- Session 1, 2, 3, ... ∞: User **always** sees variant A

### Wrong Approach: Random Assignment

```python
# ❌ WRONG: Non-deterministic assignment
def assign_variant_wrong(user_id):
    """This is broken! User sees different variant each request"""
    return random.choice(["control", "variant"])

# User makes 3 requests:
# Request 1: assign_variant_wrong("alice") → "control"
# Request 2: assign_variant_wrong("alice") → "variant"  # DIFFERENT!
# Request 3: assign_variant_wrong("alice") → "control"  # DIFFERENT!
```

**Problem**: `random.choice()` is non-deterministic. Same input (user_id) produces different outputs.

### Correct Approach: Deterministic Hashing

```python
import hashlib

def assign_variant_correct(user_id, experiment_id):
    """
    Deterministic assignment using hash function

    Same (user_id, experiment_id) → same hash → same bucket → same variant
    """
    # 1. Create unique hash input
    hash_input = f"{user_id}:{experiment_id}"

    # 2. Compute hash (MD5, SHA256, etc.)
    hash_value = hashlib.md5(hash_input.encode()).hexdigest()

    # 3. Convert hash to bucket (0-99)
    bucket = int(hash_value, 16) % 100

    # 4. Map bucket to variant
    if bucket < 5:
        return "control"
    elif bucket < 10:
        return "variant"
    else:
        return "not_in_experiment"

# User makes 3 requests:
# Request 1: assign_variant_correct("alice", "exp_123") → "control"
# Request 2: assign_variant_correct("alice", "exp_123") → "control"  # SAME!
# Request 3: assign_variant_correct("alice", "exp_123") → "control"  # SAME!

# Different user:
# assign_variant_correct("bob", "exp_123") → "variant"  # Different user → different bucket
```

**Why this works**:
- Hash function is deterministic: same input → same output
- Including `experiment_id` ensures independent assignment across experiments
- Modulo 100 converts hash to bucket (0-99)
- Bucket → variant mapping is stable

### Hash Function Properties

**Required properties for assignment**:
1. **Deterministic**: Same input → same output (always)
2. **Uniform distribution**: Each bucket has equal probability (~1%)
3. **Independent**: Different experiments assign independently

```python
def validate_hash_distribution(num_users=100000):
    """Verify hash function distributes evenly"""
    from collections import Counter

    bucket_counts = Counter()

    for user_id in range(num_users):
        bucket = get_bucket(f"user_{user_id}", "exp_123")
        bucket_counts[bucket] += 1

    # Each bucket should have ~1000 users (1% of 100k)
    for bucket in range(100):
        count = bucket_counts[bucket]
        assert 900 < count < 1100, f"Bucket {bucket} has {count} users (expected ~1000)"

    print("✅ Hash distribution is uniform")

validate_hash_distribution()
```

### Common Failure Mode: Config Changes Breaking Consistency

**Scenario**: You want to increase experiment traffic from 10% → 20%.

**❌ Wrong approach** (reuses buckets):
```python
# Day 1: 5% control, 5% variant
if bucket < 5:
    return "control"
elif bucket < 10:
    return "variant"

# Day 3: Increase to 10% control, 10% variant
if bucket < 10:  # ← WRONG! Users in buckets 5-9 switch from variant → control!
    return "control"
elif bucket < 20:
    return "variant"
```

**Problem**: Users in buckets 5-9 were in "variant" on Day 1, now switched to "control" on Day 3. Assignment consistency broken!

**✅ Correct approach** (add new buckets):
```python
# Day 1: 5% control (buckets 0-4), 5% variant (buckets 5-9)
control_buckets = set(range(0, 5))
variant_buckets = set(range(5, 10))

# Day 3: Add new buckets (don't reuse!)
control_buckets = set(range(0, 5)) | set(range(10, 15))  # Added 10-14
variant_buckets = set(range(5, 10)) | set(range(15, 20)) # Added 15-19

if bucket in control_buckets:
    return "control"
elif bucket in variant_buckets:
    return "variant"
else:
    return "not_in_experiment"
```

**Rule**: **Never reuse buckets**. Always add new buckets when increasing traffic.

---

## Principal-Level Perspective

At organizational scale, assignment consistency becomes an **infrastructure problem**. Every team shouldn't implement their own hash-based assignment (high error rate, duplicate work).

**Centralized Assignment Service Decision**:

**Option A**: Let each team implement assignment
- Cost: 40 teams × 10% engineer time × $200K = **$800K/year**
- Problems:
  - Hash function inconsistency (MD5 vs SHA256 vs custom)
  - Config change bugs (60% of teams break consistency within 3 months)
  - No validation tooling
  - Duplicate work

**Option B**: Build centralized assignment service
- Cost: 2-person team = **$400K/year**
- Benefits:
  - Standardized hash function (consistent across org)
  - Built-in consistency validation
  - Config versioning prevents breaking changes
  - Self-service API for all teams

**ROI**: Save $400K/year + prevent bad experiments from consistency bugs.

**Real example**: Company X built centralized assignment service (2 eng, $400K/year) serving 30 teams. Before: 40% of experiments had assignment consistency bugs (detected in post-analysis). After: <5% bugs (caught in validation stage). Prevented $2M/year in bad decisions from invalid experiments.

**When to build**: >10 teams running experiments. Assignment is a solved problem—build once, use everywhere.

---

## Interview Application

### Common Question: "How do you ensure users see the same variant every time?"

#### ❌ Weak Answer (L5)
"Store user assignments in a database. Look up user_id in database to get their variant."

**What's missing**: Doesn't scale (database lookup on every request), doesn't handle new users, storage overhead.

#### ✅ Strong Answer (L6 - Staff)
"Use deterministic hash-based assignment to ensure consistency without storage:

**Implementation**:
```python
def assign_variant(user_id, experiment_id):
    # Hash user_id + experiment_id for deterministic assignment
    hash_input = f\"{user_id}:{experiment_id}\"
    hash_value = hashlib.md5(hash_input.encode()).hexdigest()
    bucket = int(hash_value, 16) % 100  # 0-99

    # Map bucket → variant (stable mapping)
    if bucket < 5:
        return \"control\"
    elif bucket < 10:
        return \"variant\"
    else:
        return \"not_in_experiment\"
```

**Why this ensures consistency**:
- Same (user_id, experiment_id) → same hash → same bucket → same variant
- No storage required (stateless, scales to billions of users)
- Hash function is deterministic (MD5, SHA256)

**Validation**:
- Log first 1000 user assignments
- Re-compute assignments offline, verify 100% match
- Catch consistency bugs before experiment starts

**Avoiding pitfalls**:
- Never reuse buckets when increasing traffic (add new buckets)
- Include experiment_id in hash (different experiments assign independently)
- Validate hash distribution (each bucket ~1% of users)

This approach is standard at Netflix, Meta, Google for assignment consistency."

**Why Staff-level**: Demonstrates production patterns, explains why it works, proactive validation, mentions pitfalls.

#### 🎯 Principal-Level Extension (L7)
"At organizational scale (20+ teams), assignment consistency should be a **centralized service**, not implemented by each team:

**Centralized Assignment Service**:
```python
# Team calls assignment service API
response = assignment_service.get_variant(
    user_id=\"alice123\",
    experiment_id=\"ranking_v2\"
)
# Returns: {\"variant\": \"control\", \"bucket\": 3}
```

**Why centralized**:
- **Consistency**: All teams use same hash function, same validation
- **Error prevention**: 40% of teams break assignment consistency when implementing themselves
- **Cost**: $400K/year (2-person team) vs $800K/year (10% of 40 teams' time)
- **Velocity**: Teams integrate in 1 day (API call) vs 1 week (custom implementation)

**Build vs Buy**:
- Internal service: $400K/year, full control, 2-person team
- Vendor (LaunchDarkly, Optimizely): $200K/year, zero ops, less customization
- **Decision**: Build if >20 teams (amortize cost). Buy if <10 teams.

**Organizational Impact**:
At Company X, centralized assignment service (2 eng, $400K/year) served 30 teams. Prevented $2M/year in bad decisions from assignment bugs. Teams ship experiments 3× faster (no custom implementation, just API integration).

This is a **build once, use everywhere** pattern. Assignment consistency is a solved problem—don't let each team solve it again."

---

## Implementation Strategies

### Strategy 1: Hash Function Selection

**Common hash functions**:

```python
import hashlib
import xxhash  # Fast non-cryptographic hash

def assign_with_md5(user_id, experiment_id):
    """Standard approach: MD5 (sufficient for assignment)"""
    hash_input = f"{user_id}:{experiment_id}"
    hash_value = hashlib.md5(hash_input.encode()).hexdigest()
    bucket = int(hash_value, 16) % 100
    return bucket

def assign_with_sha256(user_id, experiment_id):
    """More bits, same distribution for assignment"""
    hash_input = f"{user_id}:{experiment_id}"
    hash_value = hashlib.sha256(hash_input.encode()).hexdigest()
    bucket = int(hash_value, 16) % 100
    return bucket

def assign_with_xxhash(user_id, experiment_id):
    """Fastest option (10× faster than MD5)"""
    hash_input = f"{user_id}:{experiment_id}"
    hash_value = xxhash.xxh64(hash_input.encode()).intdigest()
    bucket = hash_value % 100
    return bucket
```

**Recommendation**: MD5 is sufficient and standard. Use xxhash if assignment is in hot path (millions of QPS).

### Strategy 2: Config Versioning for Safe Changes

```python
class ExperimentConfig:
    """
    Config versioning ensures assignment consistency across changes
    """
    def __init__(self, experiment_id, version):
        self.experiment_id = experiment_id
        self.version = version
        self.allocation = self._get_allocation(version)

    def _get_allocation(self, version):
        """
        Each version adds new buckets, never reuses
        """
        if version == 1:
            # Initial: 5% control, 5% variant
            return {
                "control": set(range(0, 5)),
                "variant": set(range(5, 10))
            }
        elif version == 2:
            # Increase: Add new buckets (don't reuse!)
            return {
                "control": set(range(0, 5)) | set(range(10, 15)),
                "variant": set(range(5, 10)) | set(range(15, 20))
            }
        else:
            raise ValueError(f"Unknown version: {version}")

    def assign(self, user_id):
        bucket = get_bucket(user_id, self.experiment_id)

        if bucket in self.allocation["control"]:
            return "control"
        elif bucket in self.allocation["variant"]:
            return "variant"
        else:
            return "not_in_experiment"

# Usage
config_v1 = ExperimentConfig("exp_123", version=1)
config_v2 = ExperimentConfig("exp_123", version=2)

# Same user in both versions (consistency check)
user_id = "alice"
v1_variant = config_v1.assign(user_id)  # "control"
v2_variant = config_v2.assign(user_id)  # "control" (same!)
```

### Strategy 3: Assignment Validation

**Validate consistency before launching experiment**:

```python
def validate_assignment_consistency(experiment_id, num_users=10000):
    """
    Test assignment consistency by computing assignments twice
    """
    # First assignment
    assignments_1 = {}
    for user_id in range(num_users):
        variant = assign_variant(f"user_{user_id}", experiment_id)
        assignments_1[user_id] = variant

    # Second assignment (should be identical)
    assignments_2 = {}
    for user_id in range(num_users):
        variant = assign_variant(f"user_{user_id}", experiment_id)
        assignments_2[user_id] = variant

    # Compare
    mismatches = []
    for user_id in range(num_users):
        if assignments_1[user_id] != assignments_2[user_id]:
            mismatches.append({
                "user_id": user_id,
                "first": assignments_1[user_id],
                "second": assignments_2[user_id]
            })

    if mismatches:
        raise AssertionError(f"Assignment inconsistency: {len(mismatches)} users")
    else:
        print(f"✅ Assignment is consistent for {num_users} users")

# Run before launching experiment
validate_assignment_consistency("exp_123")
```

### Strategy 4: Cross-Experiment Independence

**Ensure different experiments assign independently**:

```python
def validate_independence(experiment_id_1, experiment_id_2, num_users=10000):
    """
    Verify two experiments have independent assignments
    """
    from collections import Counter

    # Count co-occurrence of variants
    co_occurrence = Counter()

    for user_id in range(num_users):
        variant_1 = assign_variant(f"user_{user_id}", experiment_id_1)
        variant_2 = assign_variant(f"user_{user_id}", experiment_id_2)
        co_occurrence[(variant_1, variant_2)] += 1

    # If independent, expect:
    # - P(control_1 AND control_2) = 0.05 × 0.05 = 0.0025
    # - Count = 10000 × 0.0025 = 25

    expected_both_control = 10000 * 0.05 * 0.05  # 25
    actual_both_control = co_occurrence[("control", "control")]

    # Allow 20% deviation
    assert 20 < actual_both_control < 30, f"Expected ~25, got {actual_both_control}"

    print("✅ Experiments are independent")

validate_independence("exp_123", "exp_456")
```

---

## Common Pitfalls

### ❌ Pitfall 1: Using Timestamps in Hash
```python
# WRONG: Including timestamp makes assignment non-deterministic
hash_input = f"{user_id}:{experiment_id}:{current_timestamp}"
# Same user at different times → different hash → different variant!
```

**Fix**: Only hash stable identifiers (user_id, experiment_id).

### ❌ Pitfall 2: Reusing Buckets When Increasing Traffic
```python
# Day 1: buckets 0-4 → control
# Day 3: buckets 0-9 → control  # WRONG! Users in 5-9 switched!
```

**Fix**: Add new buckets, don't reuse existing buckets.

### ❌ Pitfall 3: Different Hash Functions Across Teams
```python
# Team A uses MD5
# Team B uses SHA256
# Same user_id → different buckets → inconsistent assignment if experiment transfers between teams
```

**Fix**: Standardize hash function org-wide (MD5 is sufficient).

### ❌ Pitfall 4: Forgetting Experiment ID in Hash
```python
# WRONG: Only hash user_id
bucket = hash(user_id) % 100
# Problem: User always in same bucket across ALL experiments (not independent)
```

**Fix**: Include experiment_id in hash for independence.

### ❌ Pitfall 5: Not Validating Consistency
```python
# Launch experiment without testing assignment consistency
# Discover consistency bug after 2 weeks of data collection (experiment invalid!)
```

**Fix**: Validate consistency before launching (recompute assignments, verify 100% match).

---

## Related Notes

- [[a-b-testing-fundamentals|A/B Testing Fundamentals]] - Complete A/B test framework
- [[guardrails-safety|Guardrails & Safety]] - Automated rollback mechanisms
- [[statistical-pitfalls|Statistical Pitfalls]] - Why consistency matters for valid statistics
- [[../10-reliability/monitoring-alerting|Monitoring & Alerting]] - Detecting assignment bugs in production
- [[../03-features/feature-versioning|Feature Versioning]] - Similar consistency requirements

---

## Key Takeaways

1. **Deterministic hashing is mandatory**: Hash(user_id + experiment_id) → bucket → variant
2. **Never reuse buckets**: Add new buckets when increasing traffic, don't modify existing mappings
3. **Validate before launching**: Recompute assignments offline, verify 100% consistency
4. **Include experiment_id in hash**: Ensures different experiments assign independently
5. **Standardize hash function org-wide**: MD5 or SHA256, consistent across all teams
6. **Hash distribution must be uniform**: Each bucket ~1% of users (validate with 100k users)

**Staff-level principle**: Assignment consistency is the #1 failure mode in A/B testing. Silent failures (users switching variants) invalidate entire experiments. Implement deterministic hash-based assignment, validate consistency before launching, never reuse buckets when increasing traffic. Most consistency bugs happen during config changes—version configs and add new buckets rather than modifying existing allocations.

**Principal-level principle**: At organizational scale (>10 teams), assignment consistency should be a centralized service, not implemented by each team. Centralized assignment service ($400K/year, 2-person team) prevents 40% of teams from breaking consistency, saves $400K/year in duplicate work, enables 3× faster experiment launch (API integration vs custom implementation). This is a "build once, use everywhere" pattern—assignment is a solved problem. Build centralized service at 10+ teams, buy vendor solution (<10 teams).

---

← [[../08-experimentation/README|Back to Experimentation]]
