# ML System Lifecycle Stages
## From Prototype to Platform 🎯

**The journey**: ML systems evolve through predictable stages. Each stage has different priorities, different failure modes, and different staffing needs.

---

## Stage 1: Prototype (Weeks 1-8)

**Goal**: Prove ML adds value

**Characteristics**:
- Jupyter notebooks, manual pipelines
- Single use case, single team
- No monitoring, no SLAs
- Models retrained manually
- Features computed ad-hoc

**Success criteria**: Better than heuristic baseline

**What NOT to do**: Build production infrastructure
**What to do**: Move fast, validate hypothesis

**Tech debt acceptable**: All of it (you'll rewrite anyway)

---

## Stage 2: Production v1 (Months 2-6)

**Goal**: Serve real traffic reliably

**Characteristics**:
- Automated training pipeline
- Scheduled model updates (weekly/daily)
- Basic monitoring (error rate, latency)
- One model in production
- Manual feature engineering

**Success criteria**: 99.9% uptime, meets latency SLA

**Investments**:
- CI/CD for model deployment
- Basic monitoring/alerting
- Model versioning
- Rollback capability

**Tech debt to address**: Training-serving skew, reproducibility
**Tech debt acceptable**: Manual feature pipelines, single model architecture

---

## Stage 3: Scaled Production (Months 6-18)

**Goal**: Multiple models, multiple use cases

**Characteristics**:
- 5-10 models in production
- Automated feature pipelines
- A/B testing infrastructure
- Metrics dashboard
- Multiple teams using system

**Success criteria**: Deploy new model in <1 week

**Investments**:
- Feature store (online/offline consistency)
- Experiment tracking (MLflow, Weights & Biases)
- Model registry
- Shadow mode infrastructure
- Automated regression detection

**Tech debt to address**: Feature duplication, model deployment toil
**Tech debt acceptable**: Custom infrastructure (not yet platform)

---

## Stage 4: Platform (18+ months)

**Goal**: Enable other teams to ship ML

**Characteristics**:
- 50+ models across 10+ teams
- Self-service model deployment
- Centralized feature store
- Standardized metrics/monitoring
- Multi-tenancy, resource quotas

**Success criteria**: New team can deploy model in <1 day without ML infra team help

**Investments**:
- Platform APIs and SDKs
- Self-service tooling
- Documentation and onboarding
- Cost allocation and governance
- SRE team for platform operations

**Tech debt to address**: Backward compatibility, versioning across teams
**Tech debt acceptable**: Not all use cases fit platform (allow escape hatches)

---

## Transition Challenges

### Prototype → Production
**Challenge**: Rewrite everything (notebooks → prod code)
**Common mistake**: Reuse prototype code in production
**Solution**: Budget 2-3× time to rebuild properly

### Production → Scaled
**Challenge**: Feature engineering bottleneck (every model rebuilds features)
**Common mistake**: Build feature store too early (before patterns clear)
**Solution**: Extract common features after 3-4 models, then build store

### Scaled → Platform
**Challenge**: Standardization vs flexibility
**Common mistake**: Force all use cases into rigid platform
**Solution**: Cover 80% with platform, allow escape hatches for special cases

---

## Decision Framework: When to Invest

**Prototype stage**:
- Invest in: Fast iteration, experimentation tooling
- Defer: Production infrastructure, monitoring, feature stores

**Production stage**:
- Invest in: Reliability, monitoring, deployment automation
- Defer: Multi-tenancy, self-service, platform APIs

**Scaled stage**:
- Invest in: Feature store, experiment tracking, shared infrastructure
- Defer: Complex abstractions, premature generalization

**Platform stage**:
- Invest in: Abstractions, self-service, documentation, governance
- Defer: Perfect coverage (80/20 rule)

---

## Key Takeaways

1. **Don't skip stages**: Building platform before production = premature optimization
2. **Debt is stage-dependent**: Prototype debt is fine; platform debt is catastrophic
3. **Rewrite at transitions**: Prototype → production requires rebuild; accept it
4. **Measure stage by usage**: 1 model = prototype, 10 models = scaled, 50 models = platform
5. **Invest proportionally**: Platform stage needs 10× more infra investment than prototype

**Staff-level principle**: Match infrastructure investment to system maturity. Prototype doesn't need platform; platform can't tolerate prototype-quality infrastructure.
