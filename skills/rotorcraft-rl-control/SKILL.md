---
name: rotorcraft-rl-control
---

# Rotorcraft (Gyrocopter) RL Control

## Reference
NCKU (National Cheng Kung University) Liu Yan-Chen lab, IEEE Transactions on
Cybernetics 2022: decoupled control architecture + DDPG RL for gyrocopter.

## Key techniques
- **Decoupled control**: separate the rotor dynamics from the body dynamics
  LQR inner loop)
- **DDPG** (Deterministic Policy Gradient): continuous action RL suited to
  rotorcraft attitude/velocity control
- Model the autorotation rotor as a gyroscopic system with flap dynamics

  exploration that DDPG lacks, which has been essential for learning the
  gyroscopic coupling
- The decoupled architecture (flap observer + LQR + NN refs) mirrors the
  NCKU approach: NN outputs high-level refs, LQR executes
  dynamics NCKU models

## Status
- SAC training with 26-D full Markov state (rotor_speeds + flap_angle)
- Gyroscopic coupling in env (iter165) — matches the NCKU modeling
