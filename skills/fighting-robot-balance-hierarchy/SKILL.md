---
name: "fighting-robot-balance-hierarchy"
---

# Fighting-Robot Balance Recovery Hierarchy

## Source
Unitree G1 (2025-2026 CMG Robot Combat, WAIC 2025). Distilled from `~/Downloads/robot.txt`.

## Core Idea
Fighting robots don't use one balance trick — they **escalate** through strategies based on disturbance magnitude. Each layer has a bandwidth and authority appropriate to a disturbance class.

```
Small push (<50N)   →  ANKLE STRATEGY      (10-50 ms, no step)
       │
       ▼ too large for ankles
Medium push (50-200N) →  HIP/STEPPING STRATEGY (100-300 ms, catch step)
       │
       ▼ knocked down
Large impact (>200N) →  FALL RECOVERY / Kip-up (0.5-2 s)
```

| Strategy | Trigger | Mechanism | Response Time | Authority |
|----------|---------|-----------|---------------|-----------|
| Ankle | <50N, tilt small | Shift CoP within foot polygon, ankle torque, upper-body lean | 10-50 ms | Low — keeps CoP inside support |
| Hip/Stepping | 50-200N, COM exiting support | Hip rotation, emergency catch step, arm swing for angular momentum | 100-300 ms | Medium — repositions support polygon |
| Fall recovery | >200N or tilt>60° | Tuck limbs (reduce I), explosive joint torque, kip-up | 0.5-2 s | High — full recovery from ground |

## Key Design Principles
1. **Layered, not single-shot**: Each layer only fires when the previous is insufficient. Avoids over-reacting to small disturbances.
2. **Bandwidth matches authority**: Fast layers (10 ms) have low authority; slow layers (2 s) have high authority. Prevents actuator saturation.
3. **Detection precedes action**: IMU + joint torque sensors detect impact within 5-10 ms (faster than human reflex ~150 ms). Strategy selection is data-driven, not scheduled.
4. **Momentum conservation**: Arm swing and limb tucking actively manage angular momentum — recovery is not passive.


|----------------------|---------------------|------------------|
| Ankle (always-on stiffness) | P3-S11 continuous RPM floor | ✅ Both always-on, low authority |

The robot.txt comparison table states the key insight explicitly:


- Main rotor spin-up time constant ≈ 0.0125 s (fast) but thrust change is small per rad/s
- Front rotor thrust ∝ ω² — at high tilt, thrust direction rotates with the body, worsening the tumble


## When to Invoke This Skill
- Designing a new safety-layer hierarchy (e.g., P3-S13, P4 layers)
- Deciding whether to add a "recovery" behavior vs. strengthen a "prevention" layer
- Reviewing whether a proposed layer's bandwidth matches its authority
- Architecture review: is the prevention/recovery balance correct?

1. **Audit existing layers by bandwidth×authority**: P3-S1 (30° tilt, zero diff) has high authority but fires too late. P3-S12 (0.3 cap at level) has low authority but fires early. The hierarchy is inverted from the fighting-robot pattern — consider whether early low-authority layers should be strengthened instead of adding late high-authority ones.

## Related Skills
- `backdrivable-actuation-bandwidth` — why the recovery gap is physical, not algorithmic
- `mpc-wbc-nn-hybrid-control` — alternative architecture that could provide the missing fast detection layer

## References
- `~/Downloads/robot.txt` — source material
- Unitree G1, CMG Robot Combat 2025-2026
- Unitree BeamDojo RL training framework
