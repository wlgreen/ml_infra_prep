# Recommendation System Design: Worked Example
## Complete Interview Answer with Staff-Level Depth

**Question**: "Design a recommendation system for a video streaming platform with 100M videos and 500M users. Users should see 20 personalized recommendations in <100ms."

---

## 1. Clarifying Questions (5 minutes)

**Ask interviewer**:

**Scale**: 
- QPS? (assume 10K QPS peak)
- Video catalog size? (100M videos)
- User base? (500M users)

**Requirements**:
- Latency SLA? (<100ms p99)
- Personalization depth? (user history, preferences)
- Cold start? (new users, new videos)

**Constraints**:
- Real-time? (Yes, incorporate current session)
- Diversity? (No more than 2 from same creator)

---

## 2. High-Level Architecture (10 minutes)

**3-stage funnel approach**:

```
Stage 1: CANDIDATE RETRIEVAL (100M → 2K candidates, 20ms)
  - Retrieve from multiple sources in parallel
  - High recall, simple models

Stage 2: RANKING (2K → 100 candidates, 50ms)
  - Neural network scoring
  - High precision

Stage 3: RE-RANKING (100 → 20 final, 15ms)
  - Business logic (diversity, freshness)
  - Final presentation order

Total latency: 85ms (within 100ms SLA)
```

**Why 3 stages?**
- Can't run complex model on 100M videos (<20ms budget)
- Can't use simple model for final ranking (poor quality)
- Progressive filtering: fast+simple → slow+complex

---

## 3. Deep Dive: Retrieval Stage (10 minutes)

**Goal**: Retrieve 2K candidates from 100M videos in 20ms

**Retrieval sources** (run in parallel):

**1. Collaborative filtering** (500 candidates):
- User-user similarity (users who liked same videos as you)
- Item-item similarity (videos similar to your history)
- Method: Precomputed similarity matrix, ANN search

**2. Content-based** (500 candidates):
- Video embedding similarity (titles, descriptions, thumbnails)
- User embedding (learned from history)
- Method: Two-tower model, HNSW index on GPU

**3. Trending/Popular** (500 candidates):
- Top videos in user's preferred categories
- Recency bias (recent uploads ranked higher)
- Method: Precomputed daily, cached in Redis

**4. Creator-based** (500 candidates):
- Videos from creators user follows
- Method: Lookup in creator-user graph

**Deduplication**: Merge 2000 → ~1500 unique candidates

**Infrastructure**:
- HNSW indexes on GPU (2× A10, <10ms per ANN search)
- Redis for trending/popular (1ms lookups)
- Parallel retrieval (4 sources simultaneously)

**Latency breakdown**:
- Feature fetch (user embedding): 5ms
- ANN search (4 sources in parallel): 12ms
- Deduplication: 3ms
- **Total**: 20ms

**Metrics to monitor**:
- Recall@2000 (are we retrieving relevant videos?)
- Latency p99 per retrieval source
- Cache hit rate for trending/popular

---

## 4. Deep Dive: Ranking Stage (10 minutes)

**Goal**: Score 2K candidates, return top 100 in 50ms

**Model architecture**: Two-tower → cross-attention

**Features**:
- **User features** (50 dims):
  - user_id embedding (learned)
  - watch_history_embedding (last 50 videos)
  - user_age, location, device_type
  - session_context (current session clicks, watch time)

- **Video features** (50 dims):
  - video_id embedding (learned)
  - video_category, duration, upload_date
  - creator_id embedding
  - video_popularity (views, likes, watch time)

- **User-video cross features** (20 dims):
  - user_category_affinity (how much user likes this category)
  - user_creator_affinity (has user watched this creator before?)
  - time_match (is video duration appropriate for time of day?)

**Model**: Transformer encoder (100M params)
- Input: Concatenated user + video + cross features (120 dims)
- Output: Predicted watch time (regression target)

**Training**:
- Positive: Videos user watched
- Negative: Shown but not clicked (hard negatives) + random (easy negatives)
- Ratio: 1 positive : 20 negatives
- Loss: MSE on watch time
- Daily retraining on last 7 days of data

**Inference**:
- CPU-based (32 vCPU instances)
- Batching: Dynamic batching (max 32, max wait 10ms)
- Latency: 40ms for 2K candidates (batching reduces per-request latency)

**Metrics**:
- NDCG@100 (are top 100 well-ordered?)
- Model latency p99
- Prediction distribution (detect model degradation)

---

## 5. Deep Dive: Re-ranking Stage (5 minutes)

**Goal**: Apply business logic, return final 20 in 15ms

**Business rules**:
1. **Diversity**: No more than 2 videos from same creator
2. **Freshness**: Boost videos uploaded <7 days (exploration)
3. **Deduplication**: Remove videos user already watched
4. **Safety**: Filter flagged content

**Implementation**:
```python
def rerank(scored_videos, user_id):
    # Remove already watched
    videos = [v for v in scored_videos if v.id not in user.watched]
    
    # Apply diversity (max 2 per creator)
    final = []
    creator_count = defaultdict(int)
    
    for video in videos:
        if len(final) >= 20:
            break
        if creator_count[video.creator_id] < 2:
            final.append(video)
            creator_count[video.creator_id] += 1
    
    # Boost fresh content (10% of results)
    fresh = [v for v in final if v.days_since_upload < 7][:2]
    final = fresh + final[:18]
    
    return final
```

**Latency**: 10-15ms (simple logic, no ML)

---

## 6. Training-Serving Parity (5 minutes)

**Challenge**: Offline training uses batch data, online serving uses real-time features

**Training**:
- Point-in-time features (user history as of video upload time)
- Training labels: Actual watch time from logs

**Serving**:
- Real-time features (current session clicks)
- Ensure feature computation matches training

**Solution**: Feature store
- Offline store: Historical point-in-time features for training
- Online store: Real-time features for serving
- Single computation pipeline writes to both

**Validation**: Shadow mode
- Run ranking model on live traffic
- Compare predictions with production model
- Alert if distributions diverge

---

## 7. Evaluation & Metrics (5 minutes)

**Offline metrics** (model development):
- Recall@1000 (retrieval)
- NDCG@100 (ranking)
- Offline-online correlation (historical validation)

**Online metrics** (A/B testing):
- CTR (click-through rate)
- Watch time per user
- Session length
- 7-day retention

**Slice-based analysis**:
- New users vs returning
- Mobile vs desktop
- Different geographies

**Regression detection**:
- Alert if CTR drops >5% (statistically significant)
- Automatic rollback if critical metrics degrade

---

## 8. Scalability & Operations (5 minutes)

**Handling growth**:

**10× traffic (10K → 100K QPS)**:
- Retrieval: Scale GPU instances (2 → 20 A10s)
- Ranking: Scale CPU instances (20 → 200)
- Feature store: Shard by user_id

**10× catalog (100M → 1B videos)**:
- Retrieval: Larger HNSW indexes, may need distributed ANN
- Ranking: Same (still scoring 2K candidates)

**Cost optimization**:
- Use spot instances for batch jobs (model training)
- Cache popular video embeddings
- Precompute trending lists (update hourly)

**Monitoring**:
- Latency p50/p99 per stage
- Error rate, fallback rate
- Model freshness (time since last training)
- Feature staleness

---

## 9. Trade-offs & Alternative Approaches (5 minutes)

**Alternative 1: Single-stage ranking**
- Pros: Simpler
- Cons: Can't scale to 100M videos in <100ms
- When to use: Small catalog (<1M items)

**Alternative 2: Matrix factorization**
- Pros: Fast, simple
- Cons: Lower quality than neural networks
- When to use: Cold start, baseline

**Alternative 3: Online learning**
- Pros: Fresher models (incorporate today's data)
- Cons: Complex, risk of instability
- When to use: Fast-changing user preferences (news, trending)

**Key trade-offs**:
- Latency vs quality (simple model fast, complex model slow)
- Freshness vs cost (daily retraining cheap, hourly expensive)
- Coverage vs precision (retrieve many candidates vs rank accurately)

---

## Summary: Staff-Level Signals

**What this answer demonstrates**:

✅ **Systems thinking**: Multi-stage funnel, not just "use ML model"
✅ **Quantitative reasoning**: Latency budgets (20ms + 50ms + 15ms), cost analysis
✅ **Failure modes**: Training-serving skew, cold start, staleness
✅ **Scalability**: 10× traffic, 10× catalog growth
✅ **Operational maturity**: Monitoring, regression detection, rollback
✅ **Trade-offs**: Explicit cost-benefit analysis of alternatives

**What distinguishes this from Senior-level**:
- Senior: "Use collaborative filtering and neural networks"
- Staff: "3-stage funnel with latency budgets, HNSW on GPU, dynamic batching, feature store for parity"

**Key framework**: Clarify → Architecture → Deep-dive → Trade-offs → Operations
