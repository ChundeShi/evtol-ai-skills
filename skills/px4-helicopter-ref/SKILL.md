---
name: px4-helicopter-ref
description: PX4 helicopter architecture — single main rotor + swashplate (up to 4 servos), mechanical/coupled or uncoupled tail. Autogyro support (experimental). Reference for REDACTED's PX4 integration and SITL.
---

# PX4 Helicopter Reference

## Overview
- PX4 supports single main rotor + swashplate helicopters
- Autogyro (non-powered rotor) support is EXPERIMENTAL (no dedicated maintainer)
- ThunderFly Auto-G2 is the reference autogyro (2-axis gimbal rotor head)

## Key concepts
- Swashplate mixing (collective + cyclic → 4 servos)
- REDACTED DIFFERENCE: fixed-pitch gimbal rotor, NO swashplate, 4 front
  rotors (not tail rotor)
- PX4 SITL: `PX4_SIM_MODEL=gz_autogyro_x make px4_sitl gazebo`

## Relevance to REDACTED
- PX4 is our autopilot (mc_nn_control module)
- The autogyro SITL model and 2-axis gimbal rotor head (Auto-G2) are the
  closest PX4 reference
- Confirms: autorotation phases (takeoff/landing/cruise) — non-powered rotor

## Status
- Reference. REDACTED uses custom mc_nn_control (NN), not PX4 helicopter stack

## Borrowing for REDACTED (ADR-065, Oct 13 2026)

User directive: traditional control as the certifiable BASELINE, NN as
fault-tolerance supplement. PX4 helicopter = the yaw-compensation + vertical-
control structural reference.

**What REDACTED borrows from traditional helicopter:**
- **Anti-torque compensation law STRUCTURE** (ADR-065 A-02):
  `yaw_corr = K_ff · main_rotor_torque + K_p · yaw_err + K_d · yaw_rate`,
  mapped to the front-rotor RPM differential (a1-a4 via B^+ dM_z row) instead
  of a tail rotor. REDACTED equivalent already live: equalizer yaw_d (LQR
  dM_z + F88 GS_GATE) countering main-rotor reaction torque.
- **RPM governor concept** (A-03): hold rotor-speed target through
  transitions — REDACTED's main rotor a0 is RPM-only lift control; the
  governor maps to the F103 floor / gs_prev ramp + altitude-LQR, NOT a
  collective.
- Hover/climb/descend vertical control structure (collective → thrust mapping
  shape), re-expressed as main-rotor RPM (Ω² thrust, fixed-pitch).

**What REDACTED does NOT borrow:**
- Swashplate mixing (collective + cyclic → 4 servos) — REDACTED has NO
  collective/cyclic (fixed-pitch gimbal, AGENTS.md "Fixed-Pitch Gimbal Rotor")
- Tail rotor allocation — REDACTED uses front-rotor differential for yaw
- Blade pitch control laws — REDACTED is RPM-only
- PX4 helicopter mixer — REDACTED uses the custom 5-rotor B^+ allocation
  (env + mc_nn_control; PX4 control_allocator module is STOPPED in deployment)

**Critical mapping difference:** helicopter collective → lift, cyclic →
attitude; REDACTED main-rotor RPM → lift, front-rotor DIFFERENTIAL RPM →
attitude/yaw/forward. The mathematical structure (torque allocation) is
similar; the ACTUATOR COMMAND is fundamentally different (pitch angle vs RPM).
Any borrowing that assumes variable blade pitch is NON-COMPLIANT.

Compliance: ADR-065 + AGENTS.md (no collective/cyclic in any design; Powered-
Mode NN path free of PID — the anti-torque structure lives in the LQR/
equalizer layer and the Auto-Mode path only). Full text: concept.txt §8.6,
DECISIONS.md ADR-065.
