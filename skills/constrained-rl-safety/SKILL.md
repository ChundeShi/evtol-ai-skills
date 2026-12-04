---
name: "constrained-rl-safety"
description: "Constrained RL using Safety-Gymnasium / CPO / Lagrangian methods to replace post-hoc safety layers (P3-S1 through S10) with trained-in constraints. Invoke when safety layers are too many, patch-on-patch, or conflicting with NN learning."
---

# Constrained RL for Safety

## Source
Safety-Gymnasium: https://github.com/PKU-Alignment/safety-gymnasium
CPO (Constrained Policy Optimization): Achiam et al., ICML 2017
Lagrangian SAC: Ha et al., CoRL 2020

## The Problem
REDACTED has 10 post-hoc safety layers (P3-S1 through S10) that override the NN output. These are:
- Training-deficiency patches (the NN didn't learn the behavior, so C++ patches it)
- Conflicting with NN learning (the NN sees modified outputs, not its own)
- Error-prone (11 revisions of P3-S8 without fixing pitch-flip)

## The Solution
Train constraints INTO the NN via Lagrangian methods:
- Reward = forward speed + altitude
- Constraint: tilt < 25°, RPM > 20, alt > 1m
- Lagrangian multiplier λ penalizes constraint violations during training

The NN learns to never enter unsafe states — no post-hoc patches needed.

## Implementation

### Step 1: Add constraint costs to env
```python
def _get_cost(self):
    """Constraint cost: >0 means unsafe."""
    cost = 0.0
    cost += max(0, abs(self.tilt_angle) - 0.44)  # 25° = 0.44 rad
    cost += max(0, 20.0 - self.motor_rpm[0])      # RPM < 20
    cost += max(0, 1.0 - self.z_above_ground)      # Alt < 1m
    cost += max(0, abs(self.vel[2]) - 5.0)         # Vz > 5 m/s
    return cost
```

### Step 2: Lagrangian SAC training
```python
from safety_gymnasium.algos import PPOLagrangian

# Constraint: cost_limit = 0 (zero tolerance)
model = PPOLagrangian(
    "CustomEnv", 
    cost_limit=0.0,
    lagrangian_multiplier_init=0.1,
    lambda_lr=0.035  # Multiplier learning rate
)
model.learn(total_timesteps=2_000_000)
```

### Step 3: Remove safety layers from C++
Once the NN is trained with constraints, the P3-S1 through S10 safety layers become redundant. They can be removed or gated behind `MC_NN_EN != 2`.

## Key Parameters
| Parameter | Value | Reason |
|-----------|-------|--------|
| Cost limit | 0.0 | Zero tolerance for unsafe states |
| λ_init | 0.1 | Small initial penalty |
| λ_lr | 0.035 | Faster than actor LR for stability |
| Constraint dim | 4 | Tilt, RPM, altitude, Vz |

## Migration Path
1. Train with constraints + safety layers enabled (safety layers catch violations the NN hasn't learned yet)
2. Monitor constraint violation rate during training
3. When violation rate < 0.1%, disable safety layers one at a time
4. Final deployment: zero safety layers, NN is self-safe
