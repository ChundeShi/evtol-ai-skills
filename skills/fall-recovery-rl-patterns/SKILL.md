---
name: "fall-recovery-rl-patterns"
description: "Fighting-robot fall-recovery RL (kip-up, tuck-and-roll, get-up sequences) from Unitree BeamDojo. Invoke when evaluating whether REDACTED could ever have a fall-recovery layer, or documenting the recovery gap for architecture decisions."
---

# Fall Recovery RL Patterns (and the REDACTED Gap)

## Source
Fighting-robot fall recovery (Unitree G1 "BeamDojo" framework, 2025-2026). Distilled from `~/Downloads/robot.txt`.

## Core Idea
Fighting robots explicitly train a **fall-recovery** behavior — a sequence of actions that returns the robot to standing after being knocked down. This is the hardest layer of the balance hierarchy and the one that most distinguishes fighting robots from helicopters.

## The Fighting-Robot Fall Recovery Sequence

```
t = 0 ms:    Impact → IMU detects tilt > 60° + angular velocity spike
             → "FALL DETECTED" flag set

t = 100 ms:  RL policy switches to "get-up" subroutine
             → Tuck limbs (reduce moment of inertia)
             → Roll to supine/prone position (dissipate energy)

t = 300 ms:  Arms push against ground, legs tuck under body
             → Prepare for explosive extension

t = 500 ms:  Explosive hip extension (kip-up / 鲤鱼打挺)
             → Angular momentum from legs rotates torso upright

t = 700 ms:  Stable standing, resume fighting stance
             → Total recovery: 0.7 s
```

### Key RL training elements (BeamDojo)
1. **Fall-detection classifier**: IMU-based (tilt >60° + angular-velocity spike). Triggers policy-mode switch.
2. **Get-up policy**: Separate NN head (or separate policy) trained only on fall-recovery episodes.
3. **Curriculum**: Start with small falls (30°), progress to full knockdowns (180°), then to falls while carrying attack momentum.
4. **Reward**: +1 for reaching standing pose, shaped by time-to-stand and stability-after-stand.
5. **Domain randomization**: Vary floor friction, robot mass, motor strength so get-up works on any surface.

## Why REDACTED Cannot Have This Layer

The fighting-robot fall recovery depends on **four capabilities REDACTED lacks entirely**:

| Capability | Fighting Robot | REDACTED | Consequence |
|-----------|----------------|----------|-------------|
| Limb tucking (reduce I) | Arms/legs fold → I drops 5× | Rotor blades rigid, fixed I | Cannot reduce angular inertia |
| Ground contact for leverage | Hands/feet push against floor | No limbs; fuselage contacts ground | No leverage point |
| Explosive joint torque | Hip extensor: 200 N·m in 50 ms | Rotor motor: limited by I=REDACTED·m² | Cannot generate recovery torque |
| Thrust direction independence | Joints push in any direction | Rotor thrust locked to body frame | At inverted attitude, thrust points down (worsens) |

### The inverted-attitude thrust problem
When REDACTED is inverted (roll or pitch >90°), the main rotor's thrust (body Z-axis) now points **downward** in the world frame. Spinning the rotor faster *pushes the craft into the ground*. This is the opposite of a fighting robot, where any joint can push in any direction regardless of body orientation.

The only REDACTED "recovery" mechanism would be front-rotor differential thrust at extreme tilt — but:
1. Front rotors are also body-frame-locked (thrust rotates with body).
2. At 90° tilt, front-rotor thrust is vertical (body X = world Z), so differential thrust becomes a *yaw* torque, not a roll/pitch recovery torque.
3. At 180° tilt (upside down), main rotor thrust is downward — full throttle accelerates the crash.

**Conclusion**: REDACTED fall recovery is **physically infeasible** with the current airframe. This is an airframe-design constraint, not a control-algorithm gap.

## What REDACTED CAN Train (Near-Flip Recovery)

True fall recovery (from >60° tilt) is impossible. But **near-flip recovery** (from 15-45° tilt) may be trainable and is currently abandoned:

| Tilt Range | Current REDACTED Behavior | Trainable? |
|-----------|---------------------------|-----------|
| 0-15° | NN controls, P3-S12 caps differential | ✅ Already trained (P3) |
| 15-30° | NN controls, P3-S12 cap ramps down | ⚠️ Partially trained (cap may be too restrictive) |
| 30-45° | **P3-S1 v19 zeroes differentials** — abandoned | ❌ Untrained (prevention-only) |
| 45-60° | P3-S1 active, main rotor scaled to hover | ❌ Untrained |
| >60° | (Equivalent to fall) | ❌ Physically infeasible |

### Drawing-board idea: P3.5 near-flip recovery curriculum
Train a separate policy head (or separate policy) for the 20-45° tilt regime:
- **Init**: random tilt 20-45°, random angular velocity
- **Reward**: +large for returning to <10° tilt, shaped by time-to-recover
- **Constraint**: main rotor must maintain RPM >20 (preserve lift during recovery)
- **Action space**: full 5D (the NN must discover that at 30° tilt, the *main rotor* — not front rotors — is the primary recovery actuator, because front-rotor thrust has rotated partially into the lift direction)

**Feasibility caveat**: This requires the REDACTED·m² rotor to *change direction* of thrust via body attitude change, which is slow. The recovery may take 2-5 s (vs fighting robot's 0.7 s). Whether the craft has enough altitude to survive this recovery is a separate question.

## When to Invoke This Skill
- Deciding whether to add a fall-recovery layer (answer: no, physically infeasible)
- Evaluating near-flip recovery (20-45°) as a trainable regime
- Documenting the recovery gap for architecture review
- Justifying hard termination at tilt>45° in reward shaping
- Comparing REDACTED to other VTOL/autogyro systems that claim "upset recovery"
- Reviewing whether P3-S1's 30° threshold should be a recovery trigger or a termination trigger

## The Architectural Decision

Given that true fall recovery is infeasible, the architecture must choose:

### Option A: Prevention-only (current, P3-S1 v19)
- Tilt >30° → zero differentials, scale main rotor to hover, hope for the best.
- **Pro**: Simple, no training needed for the >30° regime.
- **Con**: If the craft exceeds 30° (which SITL shows it does), it WILL crash. No mitigation.
- **Verdict**: Acceptable only if the NN *reliably* stays below 30°. Current SITL evidence says it does not.

### Option B: Prevention + near-flip recovery (P3.5 curriculum)
- Train a policy for 20-45° tilt that uses main-rotor thrust vectoring to recover.
- Tilt >45° → hard termination (acknowledge infeasibility).
- **Pro**: Covers the regime where P3-S1 currently gives up.
- **Con**: Requires significant retraining; recovery may be too slow to prevent ground impact at low altitude.
- **Verdict**: Worth exploring at the drawing board. Pair with altitude-aware termination (don't attempt recovery below 5 m AGL).

### Option C: Airframe redesign (long-term)
- Add a swashplate (collective+cyclic) to main rotor → thrust direction independent of body attitude.
- This is the aerodynamic analog of a backdrivable joint (see `backdrivable-actuation-bandwidth`).
- **Pro**: Enables true upset recovery; aligns with manned-gyro certification requirements.
- **Con**: Major airframe redesign; out of scope for current NN control work.
- **Verdict**: Document as a future-airframe requirement. Current fixed-pitch rotor is the binding constraint.

## Related Skills
- `fighting-robot-balance-hierarchy` — where fall recovery sits in the escalation (layer 3, the hardest)
- `backdrivable-actuation-bandwidth` — the physical reason recovery is infeasible
- `mpc-wbc-nn-hybrid-control` — WBC priority-1 (don't fall) is the prevention analog
- `REDACTED-nn-protective-layers` — current P3-S1..S12 layers (prevention-only)

## References
- `~/Downloads/robot.txt` — source material (fall-recovery timeline + BeamDojo)
- Unitree BeamDojo framework — explicit fall-recovery RL training
- 鲤鱼打挺 (kip-up) — biomechanical inspiration for fighting-robot get-up
- REDACTED concept.txt §5.2 — autogyro curriculum (no fall-recovery phase; this skill documents the gap)
