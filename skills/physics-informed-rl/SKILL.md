---
name: physics-informed-rl
description: SINDy-RL — sparse identification of nonlinear dynamics (SINDy) combined with RL to generate lightweight, interpretable controllers. Deployable on NVIDIA Jetson. Future direction for REDACTED controller interpretability and verification.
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

## Application to REDACTED
- The 26-D SAC policy is a black box — SINDy-RL could extract an
  interpretable surrogate for certification (manned aircraft requirement)
- Identify the effective REDACTED dynamics from SITL data (which terms
  dominate: gyroscopic, autorotation, flap)
- Lightweight policy for the down-sized prototype (Track 1, resource-limited)

## Status
- Future direction (P3): controller interpretability for certification
- The current SAC policy + LQR safety layer is the working baseline
