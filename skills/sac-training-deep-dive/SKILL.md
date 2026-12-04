---
name: sac-training-deep-dive
description: SAC (stable-baselines3) training deep knowledge for REDACTED — VecNormalize management, replay buffer, entropy tuning, reward scaling, hyperparameter sensitivity, ep_len_mean diagnostics, observation normalization. Invoke when training fails to converge, diagnosing ep_len_mean trends, or tuning SAC hyperparameters.
trigger: editing train_sac.py, heli_1seat_env.py reward/init, VecNormalize issues, ep_len_mean flat/declining, reward scaling, entropy collapse, training convergence diagnosis
priority: high
---

# SAC Training Deep Dive for REDACTED

## Current SAC Configuration

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Algorithm | SAC | Sample-efficient off-policy, handles continuous action |
| Framework | stable-baselines3 | Well-tested, VecNormalize support |
| Learning rate | 3e-4 (Adam) | Standard SAC default |
| Network | [256, 256, 128] | Actor & critic, separate |
| Batch size | 256 | Standard |
| Buffer size | 1e6 | Large for 50Hz × 8 envs |
| Environments | 8 (SubprocVecEnv) | Parallel sample collection |
| Entropy coef | 0.2 fixed | Auto entropy collapsed to local min in Runs 1-7 |
| Discount γ | 0.999 | τ=20s planning horizon at dt=0.02 |
| dt | 0.02s (50 Hz) | Must match C++ ScheduleOnInterval 20ms |

## VecNormalize Management (CRITICAL)

VecNormalize wraps the training env to normalize observations and optionally rewards.

| Setting | Value | Notes |
|---------|-------|-------|
| clip_obs | 10.0 | Clips normalized observations to [-10, 10] |
| clip_reward | disabled | No reward clipping — let SAC learn value scale |
| norm_obs | True | Running mean/std normalization |
| norm_reward | False | Reward normalization disabled |

**VecNormalize pitfalls:**
1. **Stale stats**: VecNormalize stats from a previous run can corrupt new training. Always use fresh VecNormalize or explicitly load from matching checkpoint.
2. **C++ mismatch**: VecNormalize clips obs to ±10, but C++ `QUAT_INV_STD_CAP=5.0`. Quaternion elements are capped at ±5 in C++ but ±10 in training. This is a known parity gap.
3. **Angular velocity**: Unclipped in training env, ±20 rad/s clip in C++ before normalization. Another parity gap.

## ep_len_mean Diagnostics

| Symptom | Likely Cause | Action |
|---------|-------------|--------|
| Flat (no improvement) | Reward signal too sparse or zero | Check reward function — are any terms non-zero? |
| Declining after 50K steps | Reward collapse or entropy collapse | Check `ent_coef` trend; verify reward scale |
| Oscillating | Learning rate too high or reward noisy | Reduce lr to 1e-4; smooth reward |
| Very low (<100 = 2s) | Vehicle crashes immediately | Check physics params, init conditions |
| Stuck at ~65-80 (1.2-1.6s) | Myopia (γ=0.99, τ=2s) | Increase γ to 0.999 (τ=20s) |

## Reward Design Patterns

### Additive Decomposition (REDACTED convention)
```python
r_total = r_name1 + r_name2 + r_name3  # Each documented as r_<name> = <formula> # <purpose>
```

### Common Reward Terms
| Term | Formula | Purpose |
|------|---------|---------|
| r_alive | +1 per step | Survival bonus — encourages staying alive |
| r_rpm_near_target | -|omega - target| / target | Rotor speed tracking |
| r_tilt | -max(|roll|, |pitch|) | Penalize excessive tilt |
| r_sustained | +1 if omega > threshold for N steps | Sustained performance gate |
| r_forward | +vx if vx > 0 | Encourage forward motion |
| r_altitude | -|z - target_z| | Altitude tracking |

### Reward Scaling Rules
1. Each term should be O(1) per step — no term dominates
2. Total reward per step should be roughly [-5, +5] range
3. Survival bonus (r_alive) should be small (+0.1 to +1.0) — not the primary driver
4. Penalty terms should be bounded — no -infinity

## Entropy Management

**Problem**: Auto-entropy (ent_coef='auto') collapsed to near-zero in Runs 1-7, reducing exploration.

**Fix**: Fixed ent_coef=0.2. This maintains exploration but may reduce exploitation in later training.

**When to switch to auto**: After P3 (vehicle can fly), switch to auto entropy for fine-tuning. The initial exploration from fixed entropy helps discover the coupling; auto helps refine.

## Training Run Protocol

1. Verify env↔C++ parity (`python loop/REDACTED_loop.py parity-check`)
2. Read concept-note.txt and phases.txt for current phase spec
3. Modify only `heli_1seat_env.py` for phase-specific init/reward/termination
4. Run `python scripts/train_sac.py` (or `python loop/REDACTED_loop.py train --phase P1`)
5. Check `ep_len_mean` trend — if flat or declining after 50K steps, STOP and diagnose
6. If converged, convert checkpoint → TFLite → C++ (3-step pipeline)
7. Test in SITL

## 22-Run Training History Lessons

| Lesson | Run | Symptom | Root Cause |
|--------|-----|---------|------------|
| Verify parity before training | S1 (8 runs) | Yaw torque = 0 | Env↔C++ mapping drift |
| Validate foundation first | Runs 10-15 | Reward tuning on broken physics | Physics/timing bugs |
| γ must match planning horizon | Runs 1-9 | Myopia (1.2s episodes) | γ=0.99 → τ=2s, need γ=0.999 → τ=20s |
| Auto entropy can collapse | Runs 1-7 | No exploration | ent_coef='auto' → 0.0 |
| Action mapping redesign needs cold start | Post-Jul 4 | Old checkpoints incompatible | clip(31+a0*9) → clip(a0*40) |

## Key Files
- Training script: `rl/scripts/train_sac.py`
- Training env: `rl/REDACTED_env/heli_1seat_env.py`
- VecNormalize: stored alongside checkpoint as `*_vecnormalize.pkl`
- Convert: `rl/scripts/convert_surgery.py`
- Generate C++: `rl/scripts/gen_control_net.py`
- Manual weights: `rl/scripts/gen_manual_weights.py`