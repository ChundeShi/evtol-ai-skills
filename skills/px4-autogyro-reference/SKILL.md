---
name: px4-autogyro-reference
description: PX4 Autogyro reference — runway takeoff/landing and cruise are in AUTOROTATION (non-powered rotor). ThunderFly Auto-G2 (2-axis gimbal rotor head). Confirms REDACTED's main rotor autorotates during runway phases → no motor torque, teeter absorbs gyroscopic torque (M_p=L_q=0).
---

# PX4 Autogyro Reference

## Key insight (user-confirmed, Aug 7 2026)
**Runway takeoff/landing and cruise are in AUTOROTATION** — the main rotor is
NOT powered during these phases. This confirms:
- Main rotor freewheels (no motor torque) during runway takeoff/landing/cruise
- The teetering gimbal ABSORBS the gyroscopic torque (M_p=L_q=0)
- The iter165 M_gyro=-H·q in the env was WRONG (removed iter184)

## Official PX4 Autogyro resources
- PX4 User Guide Autogyro Frames: https://docs.px4.io/main/en/frames_autogyro/
- Airframes Reference (Autogyro section)
- PX4 SITL: `PX4_SIM_MODEL=gz_autogyro_x make px4_sitl gazebo` (experimental)

## Reference aircraft: ThunderFly Auto-G2
- Based on Durafly Auto-G2, open-source (github.com/ThunderFly-aerospace/TF-G2)
- **2-axis (roll/pitch) gimbal rotor head** — allows rotor to tilt for control
- 2-blade rotor (reduced vibration)
- Autopilot: Holybro pix32 / CUAV nano
- Larger landing gear

## Design relevance to REDACTED
1. **2-axis gimbal rotor head** (like REDACTED's teeter gimbal) is the control
   mechanism — the rotor tilts for attitude, blade pitch is fixed
2. **Autorotation phases**: takeoff/landing/cruise use freewheeling rotor —
   REDACTED's runway phases should be autorotation (no main-rotor motor torque)
3. **Control allocation**: how PX4 maps attitude to the gimbal tilt

## Limitations
- PX4 autogyro support is EXPERIMENTAL (no dedicated maintainer)
- REDACTED uses NN control (not PX4 PID), but the airframe/autogyro physics
  insights apply

## REDACTED status
- iter184: M_gyro removed — main rotor autorotates during runway takeoff,
  teeter absorbs gyroscopic torque (matches this reference)
- Retraining from 500k takeoff checkpoint
