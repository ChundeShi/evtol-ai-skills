---
name: curriculum-learning-robotics
description: Curriculum learning strategies for robotics RL — phase gating, reward shaping progression, sub-phase transitions, automatic curriculum generation. Broader than flycraft-curriculum (single paper). Invoke when designing P1-P9 phases, sub-phase transitions, reward shaping across phases, or evaluating curriculum approaches.
trigger: designing P1-P9 phases, editing heli_1seat_env.py reset/reward/termination for curriculum, sub-phase gating, phase transition logic, reward progression across phases, evaluating curriculum strategies
priority: high
---

# Curriculum Learning for Robotics RL

## Why Curriculum Learning for REDACTED

REDACTED's P1-P9 curriculum is not optional — it's required by the physics:
- An autogyro CANNOT hover (needs forward speed for lift)
- A compound gyroplane must master autorotation BEFORE powered flight
- Each phase builds on the previous phase's learned skills
- The NN must learn coupling progressively — not all 6DOF at once

## Curriculum Design Patterns

### 1. Phase Gating (REDACTED's approach)
Each phase has a **gate** — a measurable criterion that must be met before advancing.

| Phase | Gate | Metric |
|-------|------|--------|
| P1 | Rotor0 sustains >25 rad/s for 5s after release | omega0 > 25 for 250 steps |
| P2 | Forward taxi v>5 m/s, omega0>20 for 10s | vx > 5, omega0 > 20 for 500 steps |
| P3 | Climb to z>5m with positive vz | z > 5, vz > 0 |
| P4 | Level flight for 30s | |tilt| < 10° for 1500 steps |
| P5-P7 | Attitude tracking | |error| < 5° for 30s |
| P8 | Controlled descent | vz ∈ [-5, -2] for 10s |
| P9 | Safe touchdown | vz > -1 at contact |

### 2. Reward Shaping Progression
Each phase adds new reward terms while retaining previous ones:

```
P1: r_rpm_near_target + r_alive
P2: + r_forward + r_rpm_sustained
P3: + r_alt_gain + r_climb
P4: + r_level + r_speed + r_altitude
P5: + r_roll_tracking
P6: + r_pitch_tracking
P7: + r_yaw_tracking
P8: + r_descent + r_rpm
P9: + r_touchdown + r_decel
```

### 3. Init Randomization Progression
Early phases have narrow init ranges; later phases widen them:

| Phase | Position range | Velocity range | Attitude range |
|-------|---------------|----------------|----------------|
| P1 | Fixed on ground | 0 | Upright |
| P2 | ±0.5m on ground | ±1 m/s | ±5° |
| P3 | ±1m, z=0-2m | ±3 m/s | ±10° |
| P4+ | ±5m, z=5-20m | ±10 m/s | ±25° |

### 4. Sub-Phase Decomposition
Complex phases can be decomposed into sub-phases:

```
P2 → P2.1 (straight taxi) → P2.2 (left turn) → P2.3 (right turn)
```

Each sub-phase adds one new control axis:
- P2.1: Throttle + Surge (2 axes)
- P2.2: + Yaw (3 axes)
- P2.3: Same as P2.2 (consolidation)

### 5. Automatic Curriculum (Teacher-Student)
Instead of manual phase definition, a teacher policy sets goals of increasing difficulty:

| Approach | How | When to Use |
|----------|-----|-------------|
| Goal-conditioned | Target state in observation; gradually increase goal difficulty | When phase boundaries are unclear |
| Self-paced learning | Agent proposes its own goals based on competence | When manual phase design is too slow |
| Reverse curriculum | Start from goal state, gradually expand init distribution | When goal is well-defined but start is not |

**For REDACTED**: Manual phase gating (P1-P9) is preferred because the physics dictates clear phase boundaries (ground → taxi → climb → cruise → descend → land). Automatic curriculum is a backup if manual phases fail.

## Sub-Phase Transition Strategies

### Hard Transition
Stop training, load checkpoint, change env, resume training.
- Pro: Clean phase boundary
- Con: Catastrophic forgetting of previous phase skills

### Soft Transition (Recommended)
Keep all previous reward terms; add new terms with increasing weight:
```python
w_new = min(1.0, (step - transition_step) / ramp_steps)
r_total = r_previous + w_new * r_new
```
- Pro: Smooth transition, less forgetting
- Con: Reward scale changes during transition

### Warm-Start from Previous Phase
Load checkpoint from previous phase as initialization for next phase.
- Pro: Faster convergence than cold start
- Con: May overfit to previous phase's reward landscape

**REDACTED recommendation**: Soft transition with warm-start. Keep all previous reward terms, add new ones with ramp-up weight, initialize from previous phase checkpoint.

## Curriculum Anti-Patterns

| Anti-Pattern | Why It Fails | Correct Approach |
|---|---|---|
| Skip phases | NN can't learn advanced skills without foundation | Master each phase before advancing |
| Too many phases | Each transition risks catastrophic forgetting | 9 phases is reasonable for REDACTED |
| No gates | Training continues without verification | Each phase must pass eval gate |
| Reward only for current phase | Previous skills decay (catastrophic forgetting) | Retain all previous reward terms |
| Cold-start every phase | Wastes learned representations | Warm-start from previous checkpoint |
| Wide init from start | Overwhelming exploration space | Narrow init in early phases, widen progressively |

## REDACTED P1-P9 Curriculum Reference

See `docs/rl/phases.txt` for the full 9-phase specification and `docs/concept-note.txt` §5.2 for the autogyro curriculum rationale.

## Related Skills
- `flycraft-curriculum`: Goal-conditioned curriculum RL for fixed-wing (ICLR 2025)
- `drl-flight-control`: DRL algorithms and architectures
- `sac-training-deep-dive`: SAC training diagnostics

## Key Files
- Phase spec: `docs/rl/phases.txt`
- Concept note §5.2: `docs/concept-note.txt`
- Training env: `rl/REDACTED_env/heli_1seat_env.py`
- Training script: `rl/scripts/train_sac.py`