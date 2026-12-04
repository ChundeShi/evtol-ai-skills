---
name: px4-autogyro-airframe
description: Canonical reference for PX4 autogyro airframes — ThunderFly Auto-G2 (17002) and TF-G2 (17003), output mapping, mixer, FW params, flight modes, simulation
trigger: editing 5230_gz_pentacopter airframe config, autogyro parameter tuning, evaluating PX4's autogyro approach, output mapping, mixer design, autorotation physics validation
priority: medium
---

## Context

PX4 ships two canonical autogyro airframes, maintained by ThunderFly s.r.o. (Roman Dvorak). These are the **only official PX4 autogyro configurations** — a working reference for how autogyros are wired, mixed, and tuned inside PX4. REDACTED's 5230 is a compound gyroplane (hybrid), but patterns from these configs apply directly.

**Critical difference**: PX4 autogyros use the **fixed-wing control stack** (`rc.fw_defaults`), NOT the multicopter stack. Rotor head tilt servos provide control, not differential thrust.

## Airframes

| `SYS_AUTOSTART` | Name | Rotor | Rotor Head | Outputs | Based on |
|---|---|---|---|---|---|
| 17002 | ThunderFly Auto-G2 | 3-blade, CLARK-Y, 400mm | ROLL only | Motor1 + Servo1-6 | Durafly Auto-G2 RC model (discontinued) |
| 17003 | ThunderFly TF-G2 | 2-blade | PITCH + ROLL (two-axis) | Motor1 + Servo1-3 | 3D-printed kit (active) |

## Output Mapping

### Auto-G2 (17002)
| Channel | Function | Notes |
|---|---|---|
| Motor1 / MAIN1 | throttle | ESC throttle |
| Servo1 / MAIN2 | rotor_head_L | Left cyclic/tilt servo |
| Servo2 / MAIN3 | rotor_head_R | Right cyclic/tilt servo |
| Servo3 / MAIN4 | elevator | Horizontal stabilator |
| Servo4 / MAIN5 | rudder | Primary rudder |
| Servo5 / MAIN6 | rudder (2nd) | Dual-rudder airframes |
| Servo6 / MAIN7 | wheel | Nose/tail-wheel steering |

### TF-G2 (17003) — simplified
| Channel | Function |
|---|---|
| Motor1 / MAIN1 | throttle |
| Servo1 / MAIN2 | rotor_head_L |
| Servo2 / MAIN3 | rotor_head_R |
| Servo3 / MAIN4 | rudder |

The rotor head is driven by two cyclic servos. Roll and pitch commands are mixed into Servo1/2 with correct phasing. Yaw → rudder. Throttle is its own channel.

**AUX passthrough**: AUX1 = prerotator (RC switch), AUX2 = release device (bypass attitude controller).

## Key Parameters

```
param set-default FW_AIRSPD_MIN  7    # m/s — autogyros tolerate slow flight
param set-default FW_AIRSPD_MAX  20
param set-default FW_AIRSPD_TRIM 13
param set-default FW_THR_TRIM    0.8
param set-default FW_MAN_P_MAX   25   # deg — manual pitch limit
param set-default FW_MAN_R_MAX   25   # deg — manual roll limit
param set-default FW_PR_I        0.02 # pitch rate I gain
param set-default FW_R_LIM       40   # deg — rudder limit
param set-default FW_P_LIM_MAX   25   # deg — max pitch in auto modes
param set-default FW_P_LIM_MIN  -5    # deg — min pitch (too negative unloads rotor)
param set-default FW_P_RMAX_NEG 20    # deg/s — max negative pitch rate
param set-default CA_ROTOR_COUNT 1
param set-default CA_ROTOR0_PX   0.3  # rotor position X
param set-default PWM_MAIN_TIM0  50   # Hz
param set-default PWM_MAIN_TIM1  50
param set-default PWM_MAIN_TIM2  50
```

**Tuning notes**:
- `FW_P_LIM_MIN=-5°` is critical — excessive nose-down pitch unloads the rotor, causing RPM decay. REDACTED's NN should respect this even without explicit limits.
- `FW_AIRSPD_MIN=7 m/s` is aggressive for the Auto-G2. REDACTED is heavier (216 kg vs ~5 kg) — expect higher stall speed.
- `FW_PR_I=0.02` is the starting pitch rate I gain. Tune in STABILIZED before AUTO.
- Rotor head servos at 50 Hz (standard for RC servos).

## Flight Modes

Uses **fixed-wing flight mode set**, shaped by autogyro physics:

| Mode | Behavior |
|---|---|
| MANUAL | Raw stick → control allocation (rotor head + rudder + throttle). Use for hand-launch / rotor spin-up. |
| STABILIZED | Pitch/roll = angle commands, yaw = direct. Sticks centered → level. |
| POSITION | Stabilized + altitude/airspeed hold + GPS ground-track. Safest cruise mode. |
| AUTO / MISSION | Via FW navigator. Takeoff needs prerotator + ground roll or hand launch. |

## Borrowing for REDACTED (ADR-065, Oct 13 2026)

User directive: traditional control as the certifiable BASELINE, NN as
fault-tolerance supplement. TF-G2 is the canonical autorotation reference.

**What REDACTED borrows from TF-G2 / Auto-G2:**
- Autorotation equilibrium model (inflow ratio λ, induced velocity, rotor as
  free-state aero — the CONST/CONST/CONST AutorotationMotorPlugin params)
- Teeter hinge dynamics (spring/damper, flap response — passive, driven by
  body rates via precession; REDACTED's gimbal is fixed-pitch, ±10°)
- Auto-Mode PID cascade pattern (ADR-065 A-01): airspeed→attitude→thrust,
  gated on vx>8 m/s, pitch ref clamped [-5°, +15°] (TF-G2 lesson: excessive
  nose-down unloads the rotor → RPM decay)
- `FW_AIRSPD_MIN`-style airspeed floors — REDACTED is heavier, expect higher
  stall speed; re-derive, don't copy the 7 m/s value

**What REDACTED does NOT borrow:**
- Fixed-wing control surfaces (aileron/elevator/rudder) — REDACTED has NONE
  (AGENTS.md §4 rotor-role separation; control is front-rotor RPM differential)
- Rotor head tilt servos — TF-G2 tilts the whole head for control; REDACTED's
  gimbal is PASSIVE (no commanded disc-tilt channel)
- Forward propulsion propeller — REDACTED uses 4 front rotors along body X
- PX4 fixed-wing airframe mixer (`rc.fw_defaults`) — Powered-Mode NN path has
  no mixer (AGENTS.md §2.1)

**Integration point:** libAutorotationMotorPlugin.so parameters validated
against TF-G2 FlightGear FDM ONLY as post-A5 cross-validation (ADR-064 —
Gazebo is the sole gating twin; FG never gates; no FG code enters the control
loop or training env).

Compliance: ADR-065 + AGENTS.md "Fixed-Pitch Gimbal Rotor" (no collective/
cyclic), "Rotor Role Separation" (rotor0 lift-only), "Hybrid Control
Architecture" (§8.4 scoping — the borrowed PID lives in the Auto-Mode path
only). Full text: concept.txt §8.6, DECISIONS.md ADR-065.
| ...[TRUNCATED]
