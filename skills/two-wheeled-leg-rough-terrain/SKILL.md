---
name: "two-wheeled-leg-rough-terrain"
description: "Two-wheeled-leg robot (Ollie/Tron1/Micro-WL) technology stack for rough terrain: hybrid LQR-inner + RL-outer control, 3-layer architecture, terrain adaptation. Invoke when redesigning REDACTED control stack or justifying inner-loop safety net."
---

# Two-Wheeled-Leg Rough-Terrain Technology Stack

## Source
`~/REDACTED/docs/roughtterrain.txt` — technology stack for two-wheeled-leg robots (Ollie, Tron1, Micro-WL, Sherpa, SJTU Dual-Wheel-Foot) on rough terrain.

## Core Insight for REDACTED

> **Two-wheeled-leg robots succeed because they have a high-bandwidth inner-loop (LQR at 1000 Hz) that guarantees the robot won't fall, plus a slower outer-loop (RL at 50 Hz) for terrain adaptation. REDACTED's NN at 50 Hz is like having ONLY the outer loop with no inner safety net.**

This is the same conclusion as `mpc-wbc-nn-hybrid-control`, derived independently from a different robot domain. Two reinforcing arguments from different fields (fighting robots, wheeled-leg robots) point to the same architectural fix: **NN-only is insufficient; a guaranteed inner loop is required.**

## Why Two-Wheeled-Legs Are Harder Than REDACTED (Strategic Framing)

| Property | Two-Wheeled-Leg | REDACTED |
|----------|-----------------|----------|
| Support polygon | **Line** (only 2 contact points) | N/A (flying — full 3D freedom) |
| Static stability | **None** — must always be adjusting | Neutral (COM on rotor axis) |
| Lateral stability margin | `d/2 - COM_offset` (10-30 cm) | Continuous (no lateral "edge") |
| Terrain sensing required | Yes (look-ahead camera/LiDAR mandatory) | No (air has no terrain) |
| Recovery from tilt | Active (wheel+leg torque, 10 ms) | Passive (autorotation, slow) — see `backdrivable-actuation-bandwidth` |
| Fall recovery | Possible (step, catch) | Impossible (flip = crash) |

**Both** systems are underactuated, unstable, and require continuous active control. But the two-wheeled-leg has *worse* static stability and *worse* recovery options — and yet it succeeds on rough terrain. The reason is the **control architecture**, not the physics.

## The 3-Layer Control Architecture (The Transferable Pattern)

```
LAYER 3: HIGH-LEVEL PLANNING (10-50 Hz)
  • Path planning, terrain assessment, gait selection, speed command
  • Implementation: FSM / behavior tree / RL policy
                │
                ▼
LAYER 2: BALANCE + MOTION CONTROL (200-1000 Hz)
  Option A: LQR (linearize inverted pendulum, gain-scheduled)
  Option B: MPC (200-500 ms horizon, constraint-enforcing)
  Option C: RL (end-to-end, but unsafe alone)
  Option D: HYBRID ← what 2025-2026 robots actually use
            • LQR/MPC inner loop (1000 Hz) — guarantees "won't fall if |tilt|<30°"
            • RL outer loop (50 Hz) — decides step height, wheel speed, leg pose
                │
                ▼
LAYER 1: JOINT-LEVEL SERVO (10-40 kHz)
  • FOC (Field-Oriented Control) for each BLDC
  • Current/torque loop (innermost), position/velocity loop (from Layer 2)
```

### Why Hybrid (Option D) Is Universal in 2025-2026

| Approach Alone | Failure Mode |
|----------------|--------------|
| RL alone | Might output dangerous torques — no safety guarantee |
| LQR alone | Can't handle unknown terrain — linear, local, no adaptation |
| MPC alone | Computationally heavy; model mismatch on rough terrain |
| **Hybrid** | **RL adapts to terrain, LQR guarantees stability. If RL fails → LQR keeps robot upright (fail-safe).** |

## Balance Mechanisms (3 Distinct Strategies)

### Mechanism 1: Pitch Balance — Inverted Pendulum
```
I·θ̈ = m·g·l·sin(θ) − τ_wheel − τ_leg
```
- Wheel torque shifts contact point under COM.
- Leg torque shifts COM over contact point.
- On bump: wheel decelerates → body pitches forward → IMU detects θ̇ spike in 5 ms → controller accelerates wheel + extends leg backward.

### Mechanism 2: Lateral Balance — Narrow Base
- Stability margin = `d/2 − COM_offset` (d = wheel track, 10-30 cm).
- One wheel on rock → body rolls → controller: differential wheel speed, leg splay, body shift, emergency step.
- **If COM shifts > d/2 → FALL (no recovery without stepping).**

### Mechanism 3: Terrain Adaptation — Leg Compliance
- **Active suspension**: legs as active shock absorbers, body height constant, 50-200 Hz bandwidth.
- **Wheel speed modulation**: uphill torque up, downhill regen brake, loose terrain reduce torque (slip detection via current vs expected).
- **Step over obstacles**: detect (camera or wheel stall), shift weight, lift leg, place down.

## REDACTED Mapping

### Mapping 1: The 3-Layer Architecture → REDACTED
| Wheeled-Leg Layer | REDACTED Equivalent | Status |
|------------------|---------------------|--------|
| Layer 3: High-level planning (10-50 Hz, RL/FSM) | NN policy (50 Hz, 5D rotor RPM) | ✅ Present |
| Layer 2: Balance + motion control (200-1000 Hz, LQR/MPC) | **MISSING** | ❌ The gap |
| Layer 1: Joint-level servo (10-40 kHz, FOC) | PX4 actuator output + Gazebo motor plugin | ✅ Present (SDF motor model) |

REDACTED has Layers 1 and 3 but **no Layer 2**. The NN at 50 Hz is trying to do both Layer 2 (balance) and Layer 3 (planning) — and failing at Layer 2 because 50 Hz is too slow for the inverted-pendulum-like main-rotor dynamics on top of the COM.

### Mapping 2: Hybrid Inner+Outer Loop → REDACTED
The wheeled-leg pattern is:
- **Inner loop (LQR, 1000 Hz)**: guarantees "won't fall if |tilt|<30°" using local linearization.
- **Outer loop (RL, 50 Hz)**: decides *what to do* (step height, speed, gait), not *how to not fall*.

REDACTED analog:
- **Inner loop**: A high-rate (200-500 Hz) controller that guarantees tilt stays below a hard limit. Candidates:
  - LQR linearized around hover trim (state: `[pitch, pitch_rate, roll, roll_rate, yaw_rate]`, output: front-rotor differential trim).
  - MPC with 200 ms horizon and hard tilt constraint (see `mpc-wbc-nn-hybrid-control` Option 2).
  - QP-based WBC priority-1 constraint (see `mpc-wbc-nn-hybrid-control` Option 1).
- **Outer loop (NN, 50 Hz)**: decides *what maneuver* (climb, cruise, turn), outputs references that the inner loop tracks.

**The current P3-S11 RPM floor is identified in the source text as the closest existing REDACTED analog**:
> "The continuous RPM floor (P3-S11) is your equivalent of the LQR inner loop — it provides a guaranteed minimum stability that the NN cannot violate."

But P3-S11 is a *clamp* (prevents bad outputs), not a *controller* (actively generates good outputs). The wheeled-leg lesson is that the inner loop must *actively stabilize*, not just clamp.

### Mapping 3: Terrain Adaptation → REDACTED "Disturbance Adaptation"
Wheeled-leg robots use look-ahead cameras to pre-adapt to terrain. REDACTED has no terrain, but it has disturbances (gusts, turbulence). The analog:
- **Look-ahead sensing**: REDACTED has no wind-preview sensor, BUT the main rotor's flap angle and rate are *leading indicators* of body tilt (gyroscopic precession: body pitch rate → flap, 90° phase lag). Flap-angle sensing at 200 Hz could serve as the "terrain preview" that triggers pre-emptive inner-loop action.
- **Active suspension analog**: Wheeled-leg legs absorb bumps. REDACTED's main-rotor teeter hinge *is* an active suspension (spring + damper), but it's currently passive. Could the inner loop actively modulate teeter damping based on flap rate? (Speculative — drawing-board.)

### Mapping 4: Fail-Safe Guarantees → REDACTED Hard Constraints
The wheeled-leg text states the key safety property explicitly:
> "Guarantee: robot WILL NOT FALL as long as |θ| < 30°. (This is the safety net that RL alone cannot provide.)"

REDACTED needs the equivalent: an inner loop that **guarantees** tilt stays below a threshold (e.g., 20°) as long as the craft starts within a recoverable regime. This is a Lyapunov-style stability certificate, not a learned policy. See `drl-safety-verification` skill for formal methods.

## When to Invoke This Skill

- **Redesigning REDACTED control architecture** (current drawing-board task) — primary use
- **Justifying inner-loop addition** — independent corroboration of `mpc-wbc-nn-hybrid-control` from a different robot domain
- **Designing hybrid inner/outer loop** — concrete LQR-at-1000-Hz + RL-at-50-Hz pattern
- **Evaluating P3-S11 RPM floor** — it's a clamp, not a controller; the wheeled-leg lesson says the inner loop must actively stabilize
- **Terrain/disturbance preview** — flap-angle as leading indicator (analog to camera look-ahead)
- **Fail-safe guarantee design** — formal "won't fall if |tilt|<X°" property

## Concrete Wheeled-Leg Lesson Applied to REDACTED (Drawing-Board Actions)

1. **Add a Layer-2 inner loop at 200-1000 Hz.** The current 50 Hz NN is provably too slow for the main-rotor-on-COM inverted-pendulum dynamics (eigenvalue ~10 rad/s at hover). Options:
   - LQR around hover trim: state `[θ_pitch, θ̇_pitch, θ_roll, θ̇_roll, ω_yaw]`, output front-rotor differential. Linearize, gain-schedule on omega0.
   - This is the cheapest option and matches the Micro-WL Robot's proven approach.

2. **Reframe the NN's role.** Currently the NN outputs 5D rotor RPM directly. In the hybrid pattern, the NN should output *references* (desired pitch, roll, yaw rate, climb rate, forward speed) that the inner loop tracks. This is a smaller, more learnable action space for the NN.

3. **P3-S11 is not enough.** The RPM floor is a clamp (prevents NN from killing the motor). The wheeled-leg lesson is that the inner loop must *actively push back* against tilt, not just prevent one specific failure mode. Replace/augment P3-S11 with an LQR that commands corrective front-rotor differentials at 200+ Hz.

4. **Use flap angle as the "terrain preview."** Wheeled-leg robots use camera look-ahead to pre-adapt. REDACTED's flap angle (and flap rate) lead body tilt by ~90° of phase. An inner loop that reacts to flap rate at 200 Hz would *pre-empt* tilt before it develops — the same way LQR reacts to θ̇ before θ grows.

5. **Document the fail-safe guarantee.** The inner loop should come with a stated guarantee: "tilt will not exceed X° as long as initial tilt < Y° and |angular velocity| < Z rad/s." This is the property the wheeled-leg LQR provides and REDACTED currently lacks.

## Comparison: Wheeled-Leg vs. REDACTED vs. Fighting Robot

Three robot domains, one architectural conclusion:

| Domain | Inner Loop | Outer Loop | Recovery | Source Skill |
|--------|-----------|-----------|----------|--------------|
| Fighting robot (G1) | WBC (QP, 1000 Hz) | DRL (50-100 Hz) + MPC | RL kip-up | `mpc-wbc-nn-hybrid-control`, `fighting-robot-balance-hierarchy` |
| Two-wheeled-leg | LQR (1000 Hz) | RL (50 Hz) | Step/catch | **this skill** |
| REDACTED (current) | **NONE** (P3-S11 clamp only) | NN (50 Hz) | None | — |
| REDACTED (proposed) | LQR/MPC (200-1000 Hz) | NN (50 Hz, outputs references) | None (impossible — see `backdrivable-actuation-bandwidth`) | — |

**The convergence is striking**: two independent robot domains, each harder than REDACTED in different ways (fighting robot: contact-rich impacts; wheeled-leg: line-support polygon + rough terrain), both use a high-bandwidth inner loop + slower RL outer loop. REDACTED uses NN-only and fails. The architectural fix is consistent across all three domains.

## Related Skills

- `mpc-wbc-nn-hybrid-control` — same conclusion from fighting-robot domain; this skill is independent corroboration
- `fighting-robot-balance-hierarchy` — balance-escalation pattern (ankle→hip→fall)
- `backdrivable-actuation-bandwidth` — why REDACTED recovery is impossible (rigid rotors)
- `rl-domain-randomization-at-scale` — training-scale gap (wheeled-leg robots also train in Isaac Lab at scale)
- `beamdojo-beam-walking-rl` — another "harder-than-REDACTED" problem solved with better methodology
- `drl-safety-verification` — formal methods for the "won't fall if |tilt|<X°" guarantee
- `REDACTED-nn-protective-layers` — current P3-S1..S12 safety layers (clamps, not controllers)

## References

- `~/REDACTED/docs/roughtterrain.txt` — source material
- Ollie (Tencent Robotics X) — jumping/backflipping wheeled-leg
- Tron1 (Level Robotics) — parallel 5-bar linkage legs
- Micro-WL Robot (open source, GitHub 3000+ ⭐) — LQR-based, $100 BOM
- SJTU Dual-Wheel-Foot — RL + classical hybrid control
- SimpleFOC library — open-source FOC for BLDC (Layer 1 reference)
