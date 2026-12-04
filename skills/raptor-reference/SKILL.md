---
name: raptor-reference
description: PX4 first-party NN control module — meta-imitation learning + system identification
trigger: evaluating mc_nn_control alternatives, sim-to-real, zero-shot transfer
priority: medium
---
## Context
`mc_raptor` is PX4's official NN-based flight control module. Unlike `mc_nn_control` (custom), this is first-party PX4 — maintained upstream, documented, and tested. It uses meta-imitation learning + system identification for zero-shot sim-to-real transfer. If `mc_nn_control` remains blocked, this is the fallback architecture.

## Local Path
`~/REDACTED/skills/raptor-reference/repo/` (symlink to PX4-Autopilot/src/modules/mc_raptor)

## Key Files

| File | Purpose |
|---|---|
| `mc_raptor.cpp` (40KB) | Full module implementation — 4× larger than mc_nn_control |
| `mc_raptor.hpp` | Module interface |
| `trajectories/` | Predefined flight trajectories for training/evaluation |
| `blob/` | ONNX policy deployment format |
| `module.yaml` | PX4 module metadata |

## Actionable Patterns
1. **Zero-shot sim-to-real**: RAPTOR uses meta-learning to generalize from simulation to real flight without fine-tuning. If REDACTED's direct RL approach stalls, this is the alternative paradigm.
2. **Policy library**: RAPTOR maintains a library of pre-trained policies for different platform types — a model for REDACTED's eventual multi-phase policy management.
3. **rl_tools integration**: RAPTOR integrates `rl_tools` for fast C++ inference — may be more performant than ManualInference.

## Comparison with mc_nn_control
| Aspect | mc_nn_control | mc_raptor |
|---|---|---|
| Approach | Direct RL (SAC) | Meta-imitation + sysid |
| Deployment | TFLite / ManualInference | ONNX / rl_tools |
| Maturity | Custom module | First-party PX4 |
| SITL target | `make px4_sitl_neural` | `make px4_sitl_raptor` |
| Observation | 19-dim hand-crafted | Learned features |

## References
- PX4 Dev Guide: RAPTOR module docs
- `src/modules/mc_raptor/README.md`
