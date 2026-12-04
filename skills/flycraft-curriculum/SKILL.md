---
name: flycraft-curriculum
description: Goal-conditioned curriculum RL for fixed-wing UAV (ICLR 2025)
trigger: designing P1-P9 phases, editing heli_1seat_env.py reset/reward/termination
priority: high
---
## Context
fly-craft provides a goal-conditioned, staged curriculum for fixed-wing flight control — the same structure REDACTED needs for P1-P9. Its `attitude tracking + gate` mechanism is directly homologous to our \"each phase has a gate before advancing\" design. Published at ICLR 2025.

## Local Path
`~/REDACTED/skills/flycraft-curriculum/repo/`  
Installed via `pip install flycraft` for direct env import.

## Key Patterns to Extract

| Pattern | fly-craft impl | REDACTED application |
|---|---|---|
| Phase progression | `total_env_steps`-based gradual init randomization | P1→P2→...→P9 gate mechanism |
| Reward decomposition | `r_level + r_alive + r_smooth` | `r_rpm + r_tilt + r_sustained + r_alive` in P1 |
| Attitude tracking gate | Angular error threshold for stage advance | `|roll_cmd - roll| < 5°` for P5 gate |
| Velocity vector control | Goal-conditioned: target → action mapping | Forward speed targets in P2-P4 |

## Actionable Patterns
1. **Stage progression logic**: fly-craft uses `total_env_steps` thresholds to gradually increase init randomization. Adapt this for REDACTED's phase gates.
2. **Reward shaping**: Their `r_smooth` (action rate penalty) can be ported directly — REDACTED P1 already has `r_sustained` as analogous concept.
3. **Observation normalization**: fly-craft's approach to normalizing velocity vector observations may inform VecNormalize improvements.

## References
- ICLR 2025: \"An Efficient Goal-Conditioned RL Environment for Fixed-Wing UAV Velocity Vector Control\"
- PyPI: `pip install flycraft`
