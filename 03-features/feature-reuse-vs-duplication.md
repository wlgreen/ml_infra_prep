# Feature Reuse vs Duplication
## The Feature Sprawl Problem

**The problem**: Team A computes user_age. Team B computes user_age slightly differently. Team C computes user_age again. Now there are 3 versions, all subtly wrong.

**Feature sprawl**: 500 features, 50% duplicates, unclear ownership, impossible to maintain.

---

## Why Duplication Happens

**Reason 1: Don't know feature exists**
- No feature catalog
- Teams reinvent rather than search

**Reason 2: Slightly different requirements**
- Team A needs user_age as int
- Team B needs user_age as float
- "Easier to recompute than customize"

**Reason 3: Ownership unclear**
- Feature exists but unmaintained
- Don't want to depend on abandoned code

**Reason 4: Performance**
- Existing feature is slow
- Recompute with faster method

---

## Cost of Duplication

**Computational**:
- 5 teams compute user_age → 5× compute cost
- Redundant data storage
- Wasted pipeline resources

**Maintenance**:
- Bug in user_age requires fixing in 5 places
- Schema changes break 5 pipelines
- Oncall burden distributed

**Consistency**:
- user_age_v1 ≠ user_age_v2 ≠ user_age_v3
- Models trained on different versions, not comparable

---

## When to Reuse

**Reuse if**:
- Feature is >80% similar to existing
- Existing feature is well-maintained
- Clear ownership and SLA
- Can tolerate minor differences

**Example**: user_age exists, you need it
- Use existing feature (reuse)
- Don't recompute

---

## When to Duplicate

**Duplicate if**:
- Requirements significantly different (<50% overlap)
- Existing feature is deprecated/unmaintained
- Performance critical (existing is too slow)
- Risk of breaking others (high-stakes change)

**Example**: Need user_age_precise (float) but only user_age_int exists
- Create new feature (duplicate)
- Document difference

**Better**: Extend existing feature with version

---

## Preventing Sprawl

### 1. Feature Catalog

**Centralized registry**: All features documented

**Example entry**:
```yaml
feature_name: user_age
owner: team-growth
description: User age in years (integer)
source_table: users
computation: floor((today - birth_date).days / 365)
version: v2
created_at: 2023-01-15
deprecated: false
```

**Before creating new feature**: Search catalog first

### 2. Ownership Model

**Every feature has**:
- Owner team
- Oncall contact
- SLA (freshness, uptime)
- Deprecation policy

**Clear ownership → teams trust and reuse**

### 3. Parameterized Features

**Instead of**: user_age_int, user_age_float, user_age_precise

**Use**: user_age(precision="int" | "float" | "precise")

**Single implementation, multiple configurations**

### 4. Periodic Deduplication

**Quarterly audit**:
- Find duplicate features (similar names, similar logic)
- Consolidate where possible
- Deprecate redundant versions

---

## Migration from Duplication to Reuse

**Scenario**: 5 teams each compute user_age

**Steps**:
1. **Pick canonical version**: Choose best implementation
2. **Migrate teams one-by-one**: 1 team per week
3. **Validate**: Check offline metrics unchanged
4. **Deprecate others**: Remove duplicates after all teams migrated

**Timeline**: 5-8 weeks

---

## Key Takeaways

1. **Feature catalog prevents duplication**: Searchable registry of all features
2. **Clear ownership enables reuse**: Teams reuse when ownership is clear
3. **Parameterize instead of duplicate**: user_age(precision) not user_age_v1/v2/v3
4. **Audit periodically**: Find and consolidate duplicates quarterly
5. **Default to reuse**: Only duplicate if truly necessary (<50% overlap)

**Staff-level principle**: Feature sprawl is organizational debt. Preventing it requires cultural shift: catalog, ownership, and active deduplication.
