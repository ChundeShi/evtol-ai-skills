---
name: indi-lqr-hybrid
description: INDI + LQR hybrid low-level control — LQR as the base attitude stabilizer (ADR-010), INDI increment term for unmodeled disturbance compensation. Reference: Paparazzi stabilization_attitude_heli_indi.c. Complement to the direct-command NN outer loop.
---

# INDI + LQR Hybrid

## Architecture
```
NN (outer) → [motor refs or direct cmds]
              ↓
LQR (base attitude stabilizer, ADR-010 8-state)
              ↓
INDI increment: delta_u = B⁻¹ · (k_att·(cmd_att - meas_att) - k_rate·meas_rate)
              ↓
5 rotor RPM commands
```

## INDI principle (Paparazzi)
- Compensates angular acceleration directly (not a model)
- Robust to unmodeled dynamics (gyroscopic, autorotation)
- Only needs B⁻¹ (control effectiveness)

## Application to REDACTED
- **Current (iter185)**: direct-command NN, LQR bypassed (MC_NN_DIRECT=1)
- **Complement**: when the direct-command NN needs robustness, re-enable LQR
  (MC_NN_DIRECT=0) and add INDI increment
- The LQR is kept as a complement per user guidance ("keep LQR option as
  complement, does not hurt unless it conflicts with heli-gym pattern")

## Status
- LQR kept (MC_NN_DIRECT param, hybrid mode available)
- INDI increment NOT implemented (P3, future robustness)
