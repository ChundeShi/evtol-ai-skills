---
name: "offline-rl-pretrain"
description: "Offline RL pretraining from QGC/ULOG flight logs using d3rlpy. Invoke when training crashes early, reward is slow to converge, or manual flight data is available."
---

# Offline RL Pretraining from QGC Logs

## Source
d3rlpy: https://github.com/takuseno/d3rlpy
CQL (Conservative Q-Learning): Kumar et al., NeurIPS 2020

## The Problem
REDACTED training starts from random weights. The first 500K steps are pure exploration — crashes, negative rewards, no useful behavior. Manual flight data from QGC contains expert demonstrations that could bootstrap the NN.

## The Solution
1. Extract (observation, action, reward, next_obs) transitions from ULOG files
2. Pretrain SAC with CQL on offline data
3. Fine-tune online with the standard curriculum

This skips the early crash phase entirely.

## Implementation

### Step 1: Extract transitions from ULOG
```python
# extract_ulog_buffer.py
from pyulog import ULog
import numpy as np

def extract_buffer(ulog_path, output_path):
    ulog = ULog(ulog_path)
    # Read neural_control and vehicle_attitude topics
    # Build (obs, action, reward, next_obs) transitions
    # Save as MDPDataset for d3rlpy
    ...
```

### Step 2: Pretrain with CQL
```python
from d3rlpy.algos import CQL, SAC
from d3rlpy.datasets import MDPDataset

dataset = MDPDataset.load("buffer.h5")
cql = CQL(actor_learning_rate=3e-4, critic_learning_rate=3e-4)
cql.fit(dataset, n_steps=100000, n_steps_per_epoch=1000)
cql.save("pretrained.d3")
```

### Step 3: Fine-tune online
```python
# Load pretrained policy into SB3 SAC
from stable_baselines3 import SAC
model = SAC.load("pretrained.zip")  # or load weights manually
model.learn(total_timesteps=2_000_000, callback=curriculum_callback)
```

## Key Parameters
| Parameter | Value | Reason |
|-----------|-------|--------|
| Conservative weight | 5.0 | Prevent overestimation on unseen states |
| Buffer size | 50K transitions | Typical from 10 min manual flight |
| Pretrain steps | 100K | Enough to learn basic hover behavior |
| Action noise | 0.1 | Add exploration noise during fine-tuning |

## When to Use
- Training consistently crashes in first 500K steps
- Manual flight data exists (QGC logs with `neural_control` topic)
- Want to demonstrate basic hover at step 0 of online training
