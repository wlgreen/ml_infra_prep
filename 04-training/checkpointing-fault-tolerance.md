# Checkpointing & Fault Tolerance

**The problem**: 7-day training run crashes on day 6. Do you start over?

**Solution**: Checkpoint every N hours. Resume from last checkpoint.

**Checkpoint strategy**:
```python
# Save every 4 hours + final model
if global_step % CHECKPOINT_INTERVAL == 0:
    checkpoint = {
        'model_state': model.state_dict(),
        'optimizer_state': optimizer.state_dict(),
        'global_step': global_step,
        'epoch': epoch,
        'loss': loss
    }
    torch.save(checkpoint, f'checkpoint_step_{global_step}.pt')
```

**Resume training**:
```python
checkpoint = torch.load('checkpoint_step_50000.pt')
model.load_state_dict(checkpoint['model_state'])
optimizer.load_state_dict(checkpoint['optimizer_state'])
start_step = checkpoint['global_step'] + 1
```

**Distributed training checkpoints**:
- Save from rank 0 only (avoid redundant writes)
- Or use sharded checkpoints (each rank saves its shard)

**Storage**:
- Checkpoints are large (100GB+ for large models)
- Keep last 3 checkpoints, delete older
- Store in object storage (S3) for durability

**Fault tolerance patterns**:
1. **Automatic retry**: Cluster manager restarts job from last checkpoint
2. **Spot instances**: Use cheap preemptible VMs, checkpoint frequently (every 1hr)
3. **Redundant storage**: Checkpoint to both local disk and S3

**Staff-level principle**: Checkpoint frequently enough that restart cost < checkpoint overhead. For 7-day training, checkpoint every 4-6 hours.
