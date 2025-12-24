# Platform Evolution Patterns
## From Single-Use to Multi-Team Platform 🎯

**The journey**: You built an ML system for your team. It works great. Now 5 other teams want to use it. How do you evolve from single-use to platform?

**The trap**: Build platform too early (before patterns clear) or too late (teams build duplicates).

---

## Evolution Stages

### Stage 1: Single-Use System (Team 1)

**Characteristics**:
- Built for one use case
- Hardcoded assumptions
- Team 1 owns and operates

**Example**: Recommendation system for homepage

### Stage 2: Second User (Team 2)

**Characteristics**:
- Team 2 wants similar system
- Fork the code or share?

**Decision point**: If Team 2's needs are >80% similar → share. If <50% similar → fork.

**Pattern**: Shared library, not yet platform

### Stage 3: Multi-User Library (Teams 1-3)

**Characteristics**:
- 3 teams using shared code
- Some customization via configs
- Still coupled (changes affect all teams)

**Pattern**: Extract common abstractions

**Example**:
```python
# Each team configures their model
config = {
    "model_type": "transformer",
    "features": ["user_history", "item_embedding"],
    "retrieval_k": 1000
}

pipeline = RecommendationPipeline(config)
```

### Stage 4: Platform (Teams 1-10+)

**Characteristics**:
- Self-service deployment
- Multi-tenancy
- Standardized interfaces
- SLA guarantees
- Dedicated platform team

**Pattern**: Platform APIs, SDKs, self-service tooling

---

## Abstraction Patterns

### Pattern 1: Configuration Over Code

**Single-use**: Hardcoded logic
```python
def train_model():
    data = load_data("/path/to/data")
    model = TransformerModel(layers=12, hidden=768)
    model.train(data, epochs=10)
```

**Platform**: Configurable
```python
def train_model(config):
    data = load_data(config.data_path)
    model = create_model(config.model_type, config.model_params)
    model.train(data, epochs=config.epochs)
```

### Pattern 2: Plugin Architecture

**Single-use**: Fixed components
**Platform**: Pluggable components

**Example**: Retrieval stage
```python
class RetrievalPipeline:
    def __init__(self, retrieval_plugin):
        self.retrieval = retrieval_plugin  # Teams provide their own

    def retrieve(self, query):
        return self.retrieval.get_candidates(query)

# Team A: Collaborative filtering
team_a_retrieval = CollaborativeFilteringRetrieval()

# Team B: Content-based
team_b_retrieval = ContentBasedRetrieval()
```

---

## Backward Compatibility

### Challenge: Breaking Changes

**Problem**: Platform update breaks Team A's model

**Solution strategies**:

**1. Versioned APIs**
```python
# Old API (v1)
def train_model(data_path, model_type):
    ...

# New API (v2)
def train_model_v2(config):
    ...

# Support both for 6 months
```

**2. Feature Flags**
```python
if team_config.use_new_feature_store:
    features = new_feature_store.get(user_id)
else:
    features = old_feature_store.get(user_id)
```

**3. Deprecation Process**
```
Month 1: Announce deprecation, provide migration guide
Month 3: Mark API as deprecated (warnings in logs)
Month 6: Disable for new users
Month 9: Disable for all users
```

---

## Platform Adoption Patterns

### The Bridge Pattern

**Problem**: Teams have existing systems, won't migrate to platform overnight

**Solution**: Build bridges (adapters) from old systems to platform

**Example**:
```python
# Bridge: Make old system look like platform
class LegacyModelAdapter(PlatformModel):
    def __init__(self, legacy_model_path):
        self.model = load_legacy_model(legacy_model_path)
    
    def predict(self, features):
        # Translate platform format → legacy format
        legacy_input = convert_to_legacy_format(features)
        legacy_output = self.model.predict(legacy_input)
        # Translate legacy format → platform format
        return convert_from_legacy_format(legacy_output)
```

**Benefits**: Teams get platform benefits (monitoring, deployment) without rewriting models

---

## When to Build Platform

### Too Early Signals

- Only 1-2 use cases
- Use cases are very different
- Requirements still changing rapidly

**Risk**: Build abstractions that don't fit, teams forced to work around platform

### Too Late Signals

- 5+ teams building duplicate systems
- Competing standards (each team has different feature store)
- Oncall burden distributed across teams

**Risk**: Too much divergence, hard to consolidate

### Just Right

- 3-4 use cases with 70%+ overlap
- Patterns have emerged
- Teams asking for shared infrastructure
- Dedicated team to build/maintain platform

---

## Platform Team Responsibilities

**Build**:
- APIs, SDKs, self-service tools
- Monitoring, alerting, SLAs
- Documentation, onboarding

**Support**:
- Office hours for new users
- Migration tooling
- Example notebooks, templates

**Operate**:
- Platform reliability (SRE)
- Performance optimization
- Cost monitoring

**Avoid**: Becoming bottleneck for every model deployment

---

## Key Takeaways

1. **Start single-use**: Build for one team, extract patterns after 3-4 use cases
2. **Configuration > code**: Make platform configurable, not hardcoded
3. **Backward compatibility**: Versioned APIs, 6-month deprecation windows
4. **Bridges for adoption**: Adapt old systems to platform, don't force rewrites
5. **Dedicated team**: Platform needs full-time team for multi-team adoption

**Staff-level principle**: Platform is an outcome, not a starting point. Build for one use case, extract common patterns, generalize incrementally. Premature platform engineering wastes effort on abstractions nobody needs.
