# Resource Scheduling & Multi-Tenancy

**The problem**: 10 teams want to train models. You have 32 GPUs. Who gets them and when?

**Resource allocation strategies**:

**1. First-come-first-served**
- Jobs run in queue order
- Pros: Fair, simple
- Cons: Large jobs block small jobs

**2. Fair-share scheduling**
- Each team gets quota (e.g., 25% of GPUs)
- Pros: No team can monopolize
- Cons: GPUs idle if team doesn't use quota

**3. Priority-based**
- Production > staging > dev
- Pros: Critical jobs get resources
- Cons: Low-priority jobs starve

**4. Preemption**
- High-priority job can evict low-priority
- Low-priority must checkpoint and resume
- Pros: Responsive to urgent needs
- Cons: Wasted compute (evicted jobs)

**Multi-tenancy patterns**:

**GPU sharing**:
- MPS (Multi-Process Service): Multiple jobs on same GPU
- Pros: Better utilization
- Cons: Performance interference

**Time-slicing**:
- Jobs share GPU in time slices (1 min each)
- Pros: Fairness
- Cons: Context switch overhead

**Kubernetes + GPU scheduling**:
```yaml
resources:
  requests:
    nvidia.com/gpu: 2  # Request 2 GPUs
  limits:
    nvidia.com/gpu: 2  # Max 2 GPUs
```

**Cost allocation**:
- Track GPU hours per team
- Chargeback to team budgets
- Incentivizes efficiency

**Staff-level principle**: Resource scheduling is organizational policy, not just technical. Balance fairness, utilization, and priority.
