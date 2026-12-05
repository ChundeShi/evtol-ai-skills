---
name: px4-helicopter-ref
---

# PX4 Helicopter Reference

## Overview
- PX4 supports single main rotor + swashplate helicopters
- Autogyro (non-powered rotor) support is EXPERIMENTAL (no dedicated maintainer)
- ThunderFly Auto-G2 is the reference autogyro (2-axis gimbal rotor head)

## Key concepts
- Swashplate mixing (collective + cyclic → 4 servos)
  rotors (not tail rotor)
- PX4 SITL: `PX4_SIM_MODEL=gz_autogyro_x make px4_sitl gazebo`

- PX4 is our autopilot (mc_nn_control module)
- The autogyro SITL model and 2-axis gimbal rotor head (Auto-G2) are the
  closest PX4 reference
- Confirms: autorotation phases (takeoff/landing/cruise) — non-powered rotor

## Status


User directive: traditional control as the certifiable BASELINE, NN as
fault-tolerance supplement. PX4 helicopter = the yaw-compensation + vertical-
control structural reference.

- **Anti-torque compensation law STRUCTURE** (ADR-065 A-02):
  `yaw_corr = K_ff · main_rotor_torque + K_p · yaw_err + K_d · yaw_rate`,
  mapped to the front-rotor RPM differential (a1-a4 via B^+ dM_z row) instead
  dM_z + F88 GS_GATE) countering main-rotor reaction torque.
- **RPM governor concept** (A-03): hold rotor-speed target through
  governor maps to the F103 floor / gs_prev ramp + altitude-LQR, NOT a
  collective.
- Hover/climb/descend vertical control structure (collective → thrust mapping
  shape), re-expressed as main-rotor RPM (Ω² thrust, fixed-pitch).

  collective/cyclic (fixed-pitch gimbal, AGENTS.md "Fixed-Pitch Gimbal Rotor")
  (env + mc_nn_control; PX4 control_allocator module is STOPPED in deployment)

**Critical mapping difference:** helicopter collective → lift, cyclic →
attitude/yaw/forward. The mathematical structure (torque allocation) is
similar; the ACTUATOR COMMAND is fundamentally different (pitch angle vs RPM).
Any borrowing that assumes variable blade pitch is NON-COMPLIANT.

Compliance: ADR-065 + AGENTS.md (no collective/cyclic in any design; Powered-
Mode NN path free of PID — the anti-torque structure lives in the LQR/
equalizer layer and the Auto-Mode path only). Full text: concept.txt §8.6,
DECISIONS.md ADR-065.
