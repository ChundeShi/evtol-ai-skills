---
name: external-rl-references
description: External RL training patterns — residual RL, PPO quadrotor, C++ RL libs
trigger: editing heli_1seat_env.py reward/init, train_sac.py, curriculum phases, action mapping design
priority: medium
---

## Context
External NN training reference repos not covered by dedicated skills. Most relevant: **ProxFly** (residual RL — directly maps to REDACTED's \"hover trim + action delta\" pattern).

## Catalogs

### ProxFly (ICRA 2025) — Residual RL
**URL**: `git@github.com:RuiqiZhang99/ProxFly.git`
**Local**: `~/REDACTED/skills/external-rl-references/repo/ProxFly/`

REDACTED's front_trim + action[i]*30 is a residual policy. ProxFly formalizes this pattern: baseline controller + residual RL correction. Key patterns:
- **Residual formulation**: action = baseline(state) + π_θ(state) — matches REDACTED's trim + delta
- **Safety guard**: residual clipped to ±max_delta — exactly what `constrain(trim+a*30, ±250)` does
- **Curriculum**: starts with baseline only, gradually introduces residual — model for P1-P9 phases

### LearningToFly — PPO Quadrotor
**URL**: `git@github.com:eanswer/LearningToFly.git`
**Local**: `~/REDACTED/skills/external-rl-references/repo/LearningToFly/`

PPO-based quadrotor hovering with domain randomization. Useful for:
- Observation normalization strategy
- Domain randomization ranges (REDACTED has none — borrow from here)
- Reward shaping for attitude stabilization

### rl-tools/px4 — Modern C++ RL Library
**URL**: `git@github.com:rl-tools/px4.git`
**Local**: `~/REDACTED/skills/external-rl-references/repo/rl-tools-px4/`

Modern C++ RL library integrated with PX4. Could replace ManualInference:
- Supports ONNX and custom format deployment
- Used by mc_raptor internally
- May be more maintainable than hand-rolled ManualInference

## References
- Ruiqi Zhang et al., \"ProxFly: Residual RL for Quadrotor Control\", ICRA 2025
- eanswer/LearningToFly, GitHub
- rl-tools/px4, GitHub
