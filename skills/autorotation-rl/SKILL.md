---
name: autorotation-rl
description: RL for helicopter/gyrocopter autorotation descent trajectory generation. Reference: SAE 2026 paper showing RL autorotation glide paths rival optimal control solutions — applicable to REDACTED's main rotor autorotation (CONST/CONST) and emergency descent.
---
# Autorotation RL

## Reference
SAE 2026: RL-generated autorotation descent trajectories comparable to
optimal control (OCP) solutions — viable real-time alternative.

## Key idea
RL can learn the autorotation glide path (rotor freewheeling, no powered
rotor) as a trajectory optimization problem, in real time.

## Application to REDACTED
- Main rotor uses AutorotationMotorModel (CONST=5.62, CONST=11.24, CONST=1.987)
- The descend/land phases are autorotation-relevant (rotor providing lift
  from descent airflow: airflow = forward_speed + descent_rate)
- The NN could learn the optimal descent glide path rather than a fixed
  vz=-1 m/s command
- Emergency autorotation (main rotor unpowered) is a future safety case

## Status
- Descend/land phases in trajectory (vz=-1/-2 m/s)
- Autorotation physics modeled in SDF + env parity (test_physics_parity)

## Cross-reference (Aug 8)
- `fixed-wing-rl-autorotation-ref` — fixed-wing RL research for autorotation:
  energy-management reward formulation (dynamic soaring isomorphism), energy-
  state observation design, difficulty-matrix curriculum, GPU-parallel FDM
  (NeuralPlane), fault-injection emergency training (TensorAeroSpace).
  KEY IDEA: descend/land reward should track TOTAL ENERGY state
  (m·g·z + ½·m·v² + ½·I·Ω²), not just vz — the rotor stores energy from the
  descent airflow; the NN should learn the optimal glide path (OCP-equivalent)
  rather than a fixed vz=-1/-2 m/s command.
