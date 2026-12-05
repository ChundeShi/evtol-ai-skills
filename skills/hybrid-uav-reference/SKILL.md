---
name: hybrid-uav-reference
---

## Context

## Local Path

## Key Files

| File | Relevance |
|---|---|
| `Training/` | RL training scripts using openai_baselines (legacy — concepts apply, not code) |
| `SimulationUI/` | C++ flight simulator with Phoenix RC interface — architecture reference |
| `Firmware/` | ArduPilot-based NN controller deployment — comparable to mc_nn_control |

## Actionable Patterns
3. **Controller architecture**: Since the NN directly outputs motor commands (no PID wrapper), the controller architecture is directly comparable to mc_nn_control's approach.

## Limitations
- Uses `openai_baselines` (TensorFlow 1.x) — code is not directly reusable. Extract architectural patterns only.
- Fixed-wing + quadrotor hybrid, not gyroplane. Autorotation physics differs fundamentally.

## References
- SIGGRAPH 2019: "Learning to Fly: Computational Controller Design for Hybrid UAVs with Reinforcement Learning"
- https://github.com/eanswer/LearningToFly
