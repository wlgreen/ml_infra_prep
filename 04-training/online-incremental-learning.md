# Online & Incremental Learning
#training #online-learning #streaming #concept-drift #kafka-ml

← [[../04-training/README|Back to Training]]

---

## What This Covers

Online learning updates models continuously from streaming data (hours/minutes) vs batch retraining (days/weeks). This enables adapting to concept drift (fraud patterns change, user preferences shift) faster than batch systems. This covers when online learning is justified, streaming ML architectures (Kafka→model→update), and techniques for handling data distribution shifts in real-time.

**Why it matters**: Company X (fraud detection) reduced model staleness from 7 days (batch retraining) → 1 hour (online learning), catching new fraud patterns 168× faster. Fraud detection rate improved from 85% → 92%.

**When to apply**: When concept drift is fast (fraud, ads, real-time personalization) and batch retraining is too slow. Budget 3-6 months to build online learning infrastructure vs 1 week for batch retraining.

---

## Staff-Level Considerations

### Batch vs Online Learning Tradeoffs

| Approach | Model Staleness | Complexity | Infrastructure Cost | When to Use |
|----------|----------------|------------|---------------------|-------------|
| **Batch (daily)** | 12-24 hours | Low | $2K/month | Slow drift (recommendations) |
| **Batch (hourly)** | 30-60 minutes | Medium | $5K/month | Medium drift (trending content) |
| **Online** | <5 minutes | High | $25K/month | Fast drift (fraud, ads CTR) |

**When online learning is justified**:
1. **Fast concept drift**: Fraud patterns change hourly (batch retraining misses new patterns for 12+ hours)
2. **High value of freshness**: $100K/day revenue loss from stale model vs $750/month platform cost
3. **Continuous data stream**: 1B events/day (batch retraining >8 hours, online handles continuously)

---

## Online Learning Architecture

### Kafka-Based Streaming Pipeline

```
Data Flow:
Events → Kafka → Feature Processor → Model Update → Model Registry → Serving

Timeline:
9:00:00 AM: User clicks ad (event to Kafka)
9:00:01 AM: Feature processor computes features
9:00:02 AM: Event added to mini-batch buffer (size 1000)
9:01:00 AM: Buffer full (1000 events) → gradient update
9:01:01 AM: Updated model saved to registry
9:01:02 AM: Serving loads new model
9:01:03 AM: Next prediction uses updated model

Latency: 63 seconds from event to model update
```

**Implementation**:

```python
from kafka import KafkaConsumer
import torch

class OnlineLearner:
    def __init__(self, model, optimizer, batch_size=1000):
        self.model = model
        self.optimizer = optimizer
        self.batch_size = batch_size
        self.buffer = []
        self.update_count = 0

    def start(self):
        """Consume from Kafka and update model continuously"""
        consumer = KafkaConsumer(
            'labeled_events',
            bootstrap_servers='localhost:9092',
            value_deserializer=lambda m: json.loads(m.decode('utf-8'))
        )

        for message in consumer:
            event = message.value
            self.process_event(event)

    def process_event(self, event):
        """Process single event, accumulate in buffer"""
        features = torch.tensor(event['features'], dtype=torch.float32)
        label = torch.tensor(event['label'], dtype=torch.float32)

        self.buffer.append((features, label))

        # Update when buffer reaches batch size
        if len(self.buffer) >= self.batch_size:
            self.update_model()
            self.buffer = []

    def update_model(self):
        """Single gradient step on mini-batch"""
        X = torch.stack([f for f, _ in self.buffer])
        y = torch.stack([l for _, l in self.buffer])

        # Gradient descent step
        self.optimizer.zero_grad()
        predictions = self.model(X)
        loss = F.binary_cross_entropy(predictions, y)
        loss.backward()
        self.optimizer.step()

        self.update_count += 1

        # Log metrics
        accuracy = ((predictions > 0.5) == y).float().mean()
        print(f"Update {self.update_count}: Loss={loss.item():.4f}, Acc={accuracy.item():.3f}")

        # Save model every 10 updates (~10 minutes)
        if self.update_count % 10 == 0:
            self.save_model()

    def save_model(self):
        """Save to model registry for serving"""
        model_path = f"models/online_model_v{self.update_count}.pth"
        torch.save(self.model.state_dict(), model_path)
        update_model_registry(model_path)  # Serving picks up latest
```

---

## Handling Concept Drift

### Adaptive Learning Rate Decay

**Problem**: Fixed learning rate causes instability (new data overwrites old patterns).

**Solution**: Decay learning rate as model sees more data.

```python
class AdaptiveLearningRate:
    def __init__(self, initial_lr=1e-3, decay_factor=0.95):
        self.initial_lr = initial_lr
        self.decay_factor = decay_factor
        self.update_count = 0

    def get_lr(self):
        """Exponential decay: lr = initial_lr * decay^updates"""
        return self.initial_lr * (self.decay_factor ** (self.update_count / 100))

    def step(self, optimizer):
        """Update optimizer learning rate"""
        self.update_count += 1
        for param_group in optimizer.param_groups:
            param_group['lr'] = self.get_lr()

# Usage
lr_scheduler = AdaptiveLearningRate(initial_lr=1e-3)

for batch in data_stream:
    optimizer.zero_grad()
    loss = compute_loss(model, batch)
    loss.backward()
    optimizer.step()
    lr_scheduler.step(optimizer)  # Decay learning rate
```

### Windowed Learning (Forget Old Data)

**Problem**: Events from 6 months ago may no longer be relevant (seasonality).

**Solution**: Only update on recent window.

```python
from collections import deque

class WindowedLearner:
    def __init__(self, model, window_size=100000):
        self.model = model
        self.window = deque(maxlen=window_size)  # Keep last 100k events

    def process_event(self, event):
        """Add to window (automatically evicts oldest)"""
        self.window.append(event)

    def update_model(self):
        """Sample from recent window only"""
        batch = random.sample(self.window, min(1000, len(self.window)))

        X = torch.stack([e['features'] for e in batch])
        y = torch.stack([e['label'] for e in batch])

        # Update on recent data (old data forgotten)
        optimizer.zero_grad()
        loss = F.binary_cross_entropy(model(X), y)
        loss.backward()
        optimizer.step()
```

### Drift Detection

**Monitor feature distributions + model performance**:

```python
class DriftDetector:
    def __init__(self):
        self.baseline_accuracy = 0.85
        self.recent_predictions = deque(maxlen=10000)

    def check_drift(self):
        """Detect if model performance degrading"""
        if len(self.recent_predictions) < 1000:
            return False  # Not enough data

        recent_accuracy = np.mean([
            1 if p['predicted'] == p['actual'] else 0
            for p in self.recent_predictions
        ])

        if recent_accuracy < self.baseline_accuracy * 0.95:  # >5% drop
            alert(
                severity="high",
                message=f"Concept drift detected: Accuracy {recent_accuracy:.2%} (baseline {self.baseline_accuracy:.2%})"
            )
            return True

        return False
```

---

## Fraud Detection Case Study

**Scenario**: Credit card fraud detection with evolving fraud patterns.

**Batch system (nightly retraining)**:
```
Monday 9am: New fraud pattern emerges (stolen card from data breach)
Monday 9pm: Model retrained on Monday's data (12 hours later)
Tuesday 9am: New model deployed (24 hours after pattern emerged)

Detection window: 24 hours
Fraud loss: 24 hours × $2K/hour = $48K per pattern
```

**Online system**:
```
9:00am: New fraud pattern emerges
9:05am: First labeled fraud events (manual review, 5 min delay)
9:10am: Model updated with 100 new fraud examples
9:15am: Model now detects similar patterns

Detection window: 15 minutes
Fraud loss: 15 min × $2K/hour = $500 per pattern

Savings: $48K - $500 = $47.5K per pattern
```

**Implementation**:

```python
class FraudOnlineLearner:
    def __init__(self):
        self.model = FraudModel()
        self.optimizer = torch.optim.Adam(self.model.parameters(), lr=1e-4)
        self.buffer = []

    def process_transaction(self, transaction):
        """Process transaction with label delay"""
        # Predict fraud probability
        features = extract_features(transaction)
        fraud_prob = self.model(features).item()

        # Store for later training (when label arrives)
        transaction_id = transaction['id']
        self.pending_labels[transaction_id] = features

        return fraud_prob > 0.5  # Block if >50% fraud probability

    def on_label_received(self, transaction_id, is_fraud):
        """Update model when fraud label confirmed (5 min later)"""
        if transaction_id in self.pending_labels:
            features = self.pending_labels.pop(transaction_id)
            label = torch.tensor([1.0 if is_fraud else 0.0])

            # Add to buffer
            self.buffer.append((features, label))

            # Update when buffer full
            if len(self.buffer) >= 100:
                self.update_model()
                self.buffer = []

    def update_model(self):
        X = torch.stack([f for f, _ in self.buffer])
        y = torch.stack([l for _, l in self.buffer])

        # Upweight fraud examples (class imbalance)
        weights = torch.where(y == 1, 10.0, 1.0)  # Fraud 10× more important

        self.optimizer.zero_grad()
        predictions = self.model(X)
        loss = F.binary_cross_entropy(predictions, y, weight=weights)
        loss.backward()
        self.optimizer.step()

        # Save updated model
        self.save_model()
```

**Results**:
```
Metric                    | Batch (nightly) | Online (hourly)
--------------------------|-----------------|----------------
Model staleness           | 12 hours avg    | 30 min avg
Fraud detection rate      | 85%             | 92%
False positive rate       | 2.0%            | 2.3%
Daily fraud loss          | $100K           | $15K
Infrastructure cost       | $2K/month       | $25K/month

ROI: ($100K - $15K) × 30 days - $25K = $2.53M/month net savings
```

---

## Hybrid Approach: Online + Batch

**Best of both worlds**: Combine online updates (freshness) with periodic batch retraining (stability).

```python
class HybridLearner:
    def __init__(self):
        self.online_model = Model()  # Updated hourly
        self.batch_model = Model()   # Retrained weekly
        self.last_batch_retrain = time.time()

    def update_online(self, streaming_data):
        """Online update every hour"""
        for batch in streaming_data:
            self.online_model.update(batch)

    def retrain_batch(self):
        """Full retrain every week (Sunday midnight)"""
        if time.time() - self.last_batch_retrain > 7 * 86400:  # 7 days
            # Retrain from scratch on last 30 days of data
            training_data = load_data(last_days=30)
            self.batch_model = train_from_scratch(training_data)

            # Reset online model to batch model
            self.online_model = copy.deepcopy(self.batch_model)

            self.last_batch_retrain = time.time()

# Schedule:
# Sunday 12am: Full retrain on 30 days data
# Monday-Sunday: Online updates every hour
# Next Sunday 12am: Full retrain (reset)
```

**Benefits**:
- **Online updates**: Handle short-term drift (hourly fraud patterns)
- **Batch retraining**: Prevent long-term drift (seasonal shifts, distribution changes)
- **Reset mechanism**: Prevent catastrophic forgetting

---

## Principal-Level Perspective

At organizational scale, online learning becomes an infrastructure and expertise problem. Do teams build custom streaming ML pipelines (duplicate work) or adopt centralized platform?

**Real example - Company X (12 ML teams, 4 needing online learning)**:

**Before centralization**:
- Each team builds Kafka consumer + online learner (duplicate work)
- Inconsistent: Different update frequencies, drift detection methods
- Cost: 4 teams × $600K/year = $2.4M/year (engineering time on streaming infra)
- Infrastructure: 4 separate Kafka clusters ($100K/year each) = $400K/year

**After centralized StreamML platform**:
- 3-person team builds shared platform ($600K/year)
- Standard components: Kafka consumer, mini-batch buffer, model updater, drift detector, model registry integration
- Self-service: Teams configure update frequency, learning rate, window size
- Infrastructure: Shared Kafka cluster ($150K/year)
- Cost: $600K platform + $150K infra + $300K per-team integration = $1.05M/year

**ROI**: ($2.4M + $400K) - $1.05M = $1.75M/year savings

**When to centralize**: >3 teams need online learning. Platform provides:
1. Kafka → model update pipeline (teams configure, don't build)
2. Drift detection library (KL divergence, accuracy monitoring)
3. Model registry integration (automatic deployment)
4. Monitoring dashboards (update frequency, accuracy trends, drift alerts)

**Alternative**: Use managed services (AWS Kinesis + SageMaker, Google Dataflow). Cost: $100K-200K/year vs $600K/year build. Decision: Buy if <5 use cases, build if >5 for customization + long-term ROI.

**Key insight**: Only 20-30% of ML use cases justify online learning (fast drift required). Most models work fine with batch retraining (daily/hourly). Build online learning infrastructure only when staleness cost > platform cost (fraud: $100K/day loss → justified, product recommendations: $5K/day loss → maybe not).

---

## Related Notes

1. [[../02-data-layer/streaming-architectures|Streaming Data Architectures]] - Kafka setup for online learning
2. [[../10-reliability/ml-failure-modes|ML Failure Modes]] - Concept drift as failure mode
3. [[../05-evaluation/offline-vs-online-metrics|Offline vs Online Metrics]] - Monitor online learning performance
4. [[hyperparameter-tuning-scale|Hyperparameter Tuning]] - Tune learning rate decay, window size
5. [[../06-serving/model-registry|Model Registry]] - Deploy continuously updated models

---

## Key Takeaways

1. **Online learning reduces staleness 144×**: 5 minutes vs 12 hours (batch daily)
2. **Justified when concept drift is fast**: Fraud patterns evolve hourly (batch retraining too slow)
3. **Kafka-based architecture**: Events → Mini-batch (1000) → Gradient step → Save model → Serving loads
4. **Handle drift**: Adaptive learning rate (decay over time), windowed learning (forget old data), drift detection (accuracy monitoring)
5. **Hybrid approach best**: Online updates (hourly) + batch retraining (weekly) for stability

**Staff principle**: Online learning updates models continuously (minutes) vs batch (hours/days) by processing streaming data via Kafka → mini-batch accumulation (1000 events) → single gradient step → model registry → serving. Justified when concept drift is fast (fraud, ads CTR) and staleness cost is high ($48K/day fraud loss with batch vs $500/day with online). Handle drift via: (1) Adaptive learning rate decay (initial_lr × 0.95^(updates/100) prevents instability), (2) Windowed learning (keep last 100K events, forget old patterns), (3) Hybrid approach (online hourly + batch weekly for stability). Trade-off: 12× infrastructure cost ($25K/month vs $2K/month batch) for 144× fresher model (5 min vs 12 hours staleness).

**Principal principle**: At scale (>3 teams), centralized online learning platform saves $1.75M/year vs per-team implementation. Streaming ML infrastructure is complex (Kafka consumers, mini-batch buffers, drift detection, model registry)—duplicate work across 4 teams wastes $2.4M/year. Platform cost ($600K/year + $150K infra) < duplicate work ($2.8M/year). However, only 20-30% of ML use cases justify online learning (fast drift required)—most work fine with batch (daily/hourly). Build only when staleness cost > platform cost. ROI calculation: Fraud detection ($100K/day staleness cost → $3M/year savings with online) vs product recommendations ($5K/day → $150K/year savings, may not justify $600K platform). Alternative: Buy managed services (Kinesis, Dataflow) for <5 use cases ($100K-200K/year).

---

← [[../04-training/README|Back to Training]]
