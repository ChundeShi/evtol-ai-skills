---
name: raptor-px4
---
# RAPTOR — PX4 Adaptive NN Control

## Reference
RAPTOR: a 2084-parameter micro NN for PX4 quadrotor control, trained with
meta-imitation learning, zero-shot deployable across quadrotors, weights
loadable from SD card.

## Key features
- **Tiny NN** (2084 params) — runs on-flight with minimal compute
- **Meta-imitation training** — learns to adapt to new aircraft
- **Zero-shot transfer** — deploy on new airframe without retraining
- **SD-card weight loading** — swap policies without rebuild

  (≈200k params, larger than RAPTOR due to the harder gyroscopic dynamics)
  (currently a source rebuild is needed)
- Meta-imitation is a future path for the down-sized→full-size prototype
  transfer (Track 1)

## Status
- ManualInference deployment works (parity verified vs torch SAC)
- Weight swap requires rebuild (SD-card loading is a future enhancement)
