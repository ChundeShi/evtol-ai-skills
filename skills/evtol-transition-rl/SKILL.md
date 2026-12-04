---
name: evtol-transition-rl
description: RL + adaptive control for eVTOL transition flight (rotor→wing lift), addressing strong aero coupling and disturbances during takeoff/climb transition. Directly applicable to REDACTED's ground-taxi→airborne-climb pitch/roll transition problem.
---

# eVTOL Transition Flight RL Control

## Reference (Aug 2026 research survey)

Transition flight (rotor lift → wing/autorotation lift) has strong aerodynamic
coupling and disturbances. RL (high-level decisions) + adaptive control
(real-time parameter adjustment) is a proven architecture.

## Key problems transition RL addresses
1. **Strong aero coupling** during takeoff — attitude channels couple (our
   current issue: vehicle rolls to 44° during climb transition)
2. **Time-varying trim points** — the optimal attitude changes continuously
   through transition
3. **Strong unsteady disturbances** — ground effect, autorotation lift growth

## Architectures that work
- **RL (high-level) + adaptive control (low-level real-time)**: RL decides the
  transition plan, adaptive control executes with disturbance rejection
- **Residual RL**: RL learns the residual correction on top of a nominal
  (trim) controller — good for time-varying trim points
- **Multi-agent SAC**: independent SAC modules per control channel with
  custom rewards

## Application to REDACTED (iter183+)
Our takeoff transition: ground taxi (pitch -35°) → level pitch → lift-off →
climb. The vehicle lifts off (alt 1m) but rolls to 44° during the climb.

**Key insight from transition RL**: the transition is a TIME-VARYING TRIM
problem. The NN must learn the trim trajectory (pitch: -35°→0°→climb), not
just a fixed attitude. This suggests:
1. **Phase-index observation** (audit P1) — let the NN know which transition
   stage it's in
2. **Residual RL** — add RL residual to a nominal transition schedule
3. **Roll decoupling during climb** — the climb needs level-roll hold while
   pitch transitions

## Implementation status
- iter183: takeoff-commitment reward (level pitch + altitude in 35-45s window)
  → vehicle now lifts off ✓
- Next: roll-hold during climb transition (the current roll-to-44° defect)
