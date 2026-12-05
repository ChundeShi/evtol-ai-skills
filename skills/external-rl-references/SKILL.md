---
name: external-rl-references
description: External RL training patterns — residual RL, PPO quadrotor, C++ RL libs
trigger: editing heli_1seat_env.py reward/init, train_sac.py, curriculum phases, action mapping design
priority: medium
---

## Context

## Catalogs

### ProxFly (ICRA 2025) — Residual RL
**URL**: `git@github.com:RuiqiZhang99/ProxFly.git`

- **Safety guard**: residual clipped to ±max_delta — exactly what `constrain(trim+a*30, ±250)` does
- **Curriculum**: starts with baseline only, gradually introduces residual — model for P1-P9 phases

### LearningToFly — PPO Quadrotor
**URL**: `git@github.com:eanswer/LearningToFly.git`

PPO-based quadrotor hovering with domain randomization. Useful for:
- Observation normalization strategy
- Reward shaping for attitude stabilization

### rl-tools/px4 — Modern C++ RL Library
**URL**: `git@github.com:rl-tools/px4.git`

Modern C++ RL library integrated with PX4. Could replace ManualInference:
- Supports ONNX and custom format deployment
- Used by mc_raptor internally
- May be more maintainable than hand-rolled ManualInference

## References
- Ruiqi Zhang et al., \"ProxFly: Residual RL for Quadrotor Control\", ICRA 2025
- eanswer/LearningToFly, GitHub
- rl-tools/px4, GitHub
