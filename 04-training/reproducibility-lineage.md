# Reproducibility & Lineage Tracking

**The problem**: Model in production performs differently than during training. Can't reproduce training run to debug.

**What to track for reproducibility**:

**1. Data version**
- Exact dataset used (snapshot ID, timestamp range)
- Data preprocessing pipeline version

**2. Code version**
- Git commit hash of training code
- Framework versions (torch==2.0.1)

**3. Hyperparameters**
- All model params, learning rate, batch size
- Random seeds

**4. Environment**
- Hardware (8× V100 GPUs)
- OS, CUDA version

**Example metadata**:
```yaml
training_run_id: run_20240115_v23
model_id: recommendation_transformer_v2
data:
  train_dataset: s3://data/snapshots/20240101-20240131
  features_version: v5.2
  preprocessing_commit: abc123def
code:
  git_commit: 9f8e7d6
  framework: pytorch==2.0.1
hyperparameters:
  learning_rate: 0.001
  batch_size: 256
  epochs: 10
  random_seed: 42
environment:
  gpus: 8x V100
  cuda: 11.8
trained_at: "2024-01-15T10:00:00Z"
final_metrics:
  train_loss: 0.42
  val_auc: 0.87
```

**Tools**:
- MLflow: Experiment tracking
- Weights & Biases: Metric logging, visualization
- DVC: Data versioning
- Docker: Environment reproducibility

**Lineage tracking**: "This model was trained on dataset X, with code version Y, producing metrics Z"

**Staff-level principle**: Reproducibility is non-negotiable for production ML. Track everything needed to recreate the training run.
