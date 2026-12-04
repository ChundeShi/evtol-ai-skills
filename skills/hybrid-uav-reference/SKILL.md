---
name: hybrid-uav-reference
---

## Context
LearningToFly tackles the same core challenge as REDACTED: controlling a hybrid UAV that operates in both rotor-borne (hover/VTOL) and wing-borne (forward flight) regimes. Published at SIGGRAPH 2019, it provides a complete sim-to-real pipeline from C++ simulation through ArduPilot firmware deployment.

## Local Path
`~/REDACTED/skills/hybrid-uav-reference/repo/`

## Key Files

| File | Relevance |
|---|---|
| `Training/` | RL training scripts using openai_baselines (legacy — concepts apply, not code) |
| `SimulationUI/` | C++ flight simulator with Phoenix RC interface — architecture reference |
| `Firmware/` | ArduPilot-based NN controller deployment — comparable to mc_nn_control |

## Actionable Patterns
1. **Transition control**: Hybrid UAVs must switch between rotor hover and wing-borne flight. REDACTED's compound gyroplane faces the same transition (autorotation → powered → forward flight). Study how they handle mode mixing.
2. **Sim-to-hardware pipeline**: Their C++ sim → ArduPilot firmware pipeline is the predecessor to REDACTED's Python env → PX4 mc_nn_control pipeline. Architectural patterns are transferable.
3. **Controller architecture**: Since the NN directly outputs motor commands (no PID wrapper), the controller architecture is directly comparable to mc_nn_control's approach.

## Limitations
- Uses `openai_baselines` (TensorFlow 1.x) — code is not directly reusable. Extract architectural patterns only.
- Fixed-wing + quadrotor hybrid, not gyroplane. Autorotation physics differs fundamentally.

## References
- SIGGRAPH 2019: "Learning to Fly: Computational Controller Design for Hybrid UAVs with Reinforcement Learning"
- https://github.com/eanswer/LearningToFly
