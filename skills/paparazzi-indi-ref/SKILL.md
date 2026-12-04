---
name: paparazzi-indi-ref
description: Paparazzi UAV Incremental Nonlinear Dynamic Inversion (INDI) attitude stabilization for helicopters — reference for REDACTED's low-level attitude control layer (complement to NN outer loop).
---

# Paparazzi INDI Reference

## Key file
- `stabilization_attitude_heli_indi.c` — INDI attitude stabilizer

## INDI principle
INDI uses the CHANGE in control (incremental) rather than absolute:
```
delta_u = B⁻¹ · (k_att · (cmd_att - meas_att) - k_rate · meas_rate)
```
- Handles aerodynamic nonlinearities by cancelling the measured angular
  acceleration, not a model
- Robust to unmodeled dynamics (gyroscopic, autorotation)
- Only needs the control effectiveness matrix B⁻¹

## Application to REDACTED
- Complement to the NN outer loop (NN outputs attitude references)
- The LQR already provides attitude stabilization; INDI could add
  incremental robustness
- Conflicts with direct-command NN (heli-gym pattern): INDI is a
  low-level stabilizer — keep as a LATER complement, not during
  direct-command training

## Status
- Reference only (not implemented). LQR is the current attitude inner loop.

## Paparazzi INDI core (extracted from cloned source Aug 7)
Local clone: ~/REDACTED/template/paparazzi
Key file: sw/airborne/firmwares/rotorcraft/stabilization/stabilization_attitude_heli_indi.c

### Control law structure
1. **Attitude error** (quaternion shortest-path):
   `att_err = quat_inv_comp(meas_quat, sp_quat)` (wrapped shortest, normalized)
2. **Rate measurement**: body rates p,q,r
3. **Acceleration**: body_accel (from NED accel via rotation) — used for thrust INDI
4. **Actuator model**: delayed first-order lowpass per DOF (roll/pitch/yaw/thrust)
   - models actuator dynamics (alpha ~ 70-900, PERIODIC_FREQUENCY)
   - notch filter + Butterworth on actuator commands
5. **Incremental output**: `cmd += delta` where delta comes from the
   attitude-error/rate-error mapping through the actuator model
6. **Steady-state offset**: non-zero roll/pitch setpoint in hover (heli drifts
   otherwise) — `sp_offset_roll/pitch`

### Key insight for REDACTED (INDI+LQR hybrid, indi-lqr-hybrid skill)
- INDI uses INCREMENTAL control (delta from actuator model), not absolute
- Complement to direct-command NN: after the NN outputs motor speeds, an
  INDI increment term could compensate unmodeled dynamics
- The LQR (ADR-010 8-state) is the current base; INDI is a future robustness
  layer (P3) per the audit

### Status
- Cloned + analyzed. Reference for indi-lqr-hybrid (P3, not implemented).
