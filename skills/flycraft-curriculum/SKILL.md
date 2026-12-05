---
name: flycraft-curriculum
description: Goal-conditioned curriculum RL for fixed-wing UAV (ICLR 2025)
trigger: designing P1-P9 phases, editing heli_1seat_env.py reset/reward/termination
priority: high
---
## Context

## Local Path
Installed via `pip install flycraft` for direct env import.

## Key Patterns to Extract

|---|---|---|
| Phase progression | `total_env_steps`-based gradual init randomization | P1→P2→...→P9 gate mechanism |
| Reward decomposition | `r_level + r_alive + r_smooth` | `r_rpm + r_tilt + r_sustained + r_alive` in P1 |
| Attitude tracking gate | Angular error threshold for stage advance | `|roll_cmd - roll| < 5°` for P5 gate |
| Velocity vector control | Goal-conditioned: target → action mapping | Forward speed targets in P2-P4 |

## Actionable Patterns
3. **Observation normalization**: fly-craft's approach to normalizing velocity vector observations may inform VecNormalize improvements.

## References
- ICLR 2025: \"An Efficient Goal-Conditioned RL Environment for Fixed-Wing UAV Velocity Vector Control\"
- PyPI: `pip install flycraft`
