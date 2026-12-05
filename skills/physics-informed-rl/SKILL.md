---
name: physics-informed-rl
---
# Physics-Informed Sparse RL (SINDy-RL)

## Reference
SINDy-RL: combine Sparse Identification of Nonlinear Dynamics (SINDy) with
RL to produce lightweight, interpretable controllers (deployed on Jetson).

## Key idea
- SINDy extracts the governing dynamics from data as sparse symbolic
  equations (interpretable)
- The RL controller is trained against the identified model, producing a
  compact, verifiable policy

- The 26-D SAC policy is a black box — SINDy-RL could extract an
  interpretable surrogate for certification (manned aircraft requirement)
  dominate: gyroscopic, autorotation, flap)
- Lightweight policy for the down-sized prototype (Track 1, resource-limited)

## Status
- Future direction (P3): controller interpretability for certification
- The current SAC policy + LQR safety layer is the working baseline
