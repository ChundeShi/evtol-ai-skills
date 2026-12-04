---
name: px4-nn-upstream
description: Upstream reference for mc_nn_control (NTNU-ARL, ICRA 2025 Workshop)
trigger: editing mc_nn_control.cpp, convert_surgery.py, TFLite deployment, ManualInference
priority: critical
---
## Context
`mc_nn_control.cpp` header cites @author Sindre Meyer Hegre and @author Welf Rehberg — this is the upstream repo. Every TFLite Micro crash, ManualInference workaround, and VecNormalize export issue has a peer-reviewed reference implementation here.

## Local Path
`~/REDACTED/skills/px4-nn-upstream/repo/`

## Key Files to Compare

| Project file | Upstream file | What to check |
|---|---|---|
| `mc_nn_control.cpp` | `src/modules/mc_nn_control/mc_nn_control.cpp` | ManualInference impl, OOD thresholds, TFLite arena size |
| `mc_nn_control.hpp` | `src/modules/mc_nn_control/mc_nn_control.hpp` | Observation dims, network config |
| `control_net.cpp` | *(upstream generates differently)* | TFLite arena size, model structure |
| `rl/scripts/convert_surgery.py` | *(no direct upstream equivalent)* | VecNormalize export logic — verify against upstream's TFLite pipeline |

## Actionable Patterns
1. **TFLite Micro fix**: If upstream's TFLite Micro works on this repo version, the "constant bias" bug is a regression in our fork. Diff carefully.
2. **VecNormalize export**: Upstream may have different normalization — align `convert_surgery.py` export with what upstream expects.
3. **OOD detection**: Compare thresholds (5/19, 7/19 saturated) — upstream may have different values tested in real flight.

## References
- arXiv:2505.00432 "A Neural Network Mode for PX4 on Embedded Flight Controllers"
- ICRA 2025 Workshop on Unleashing the Potential of RL for Real-World Safe Deployment
