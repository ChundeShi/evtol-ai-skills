---
name: heli-mixer-survey
description: Survey of open-source helicopter mixers — PX4 control allocator, ArduPilot AP_MotorsHeli, Betaflight SINGLECOPTER/CCPM, Rotorflight. Reference for REDACTED's 5-rotor direct-command allocation.
---

# Helicopter Mixer Survey

## Projects & URLs
| Project | Mixer | URL |
|---------|-------|-----|
| PX4 | Control allocator | https://github.com/PX4/PX4-Autopilot |
| ArduPilot | AP_MotorsHeli | https://github.com/ArduPilot/ardupilot |
| Betaflight | SINGLECOPTER/CCPM | https://github.com/betaflight/betaflight |
| Cleanflight | SINGLECOPTER | https://github.com/cleanflight/cleanflight |
| Rotorflight | Rotor-head mixing | https://github.com/rotorflight/rotorflight-firmware |
| Paparazzi | INDI allocator | https://github.com/paparazzi/paparazzi |
| LibrePilot | Multi-rotor/heli | https://bitbucket.org/librepilot (GitHub: https://github.com/librepilot) |

## Key insight for REDACTED
- Most mixers map swashplate servos (collective+cyclic) → blade pitch
- REDACTED DIFFERS: fixed-pitch gimbal, 5 rotors (1 main + 4 front),
  direct motor speeds via ct·|u|·u
- The direct-command mapping (iter185) is REDACTED's "mixer":
  action[0]→main rotor, action[1:5]→front rotors (clamped)
- ArduPilot AP_MotorsHeli is the closest reference for allocation logic

## Status
- Reference only. Direct-command mapping (iter185) is the current allocator.
