---
name: gymfc-gazebo-plugin
---

## Context

## Local Path

## Key Files

|---|---|
| `gymfc/env/` | Gym environment design — how they wrap Gazebo into an RL env |
| `gymfc/plugins/` | Gazebo motor plugins — reference for AutorotationMotorModel.cpp |
| `neuroflight/` | Firmware-side NN deployment — reference for mc_nn_control |

## Actionable Patterns
1. **Digital twin decoupling**: gymfc separates "aircraft model" (SDF) from "controller" (NN). Our model.sdf is already structured this way — verify we're following the same pattern.
2. **Arbitrary actuator/sensor count**: gymfc supports any number of rotors/servos. Our `OBS_DIM=19` and `num_rotors=5` follows this philosophy.
3. **Gazebo plugin patterns**: The motor plugin architecture in `gymfc/plugins/` shows how to properly handle `JointVelocityCmd`, first-order filters, and thrust computation — directly relevant to the 5 known bugs in AutorotationMotorModel.

## References
- "GymFC: A Universal Flight Control Tuning Framework" (IEEE)
- https://github.com/wil3/gymfc
