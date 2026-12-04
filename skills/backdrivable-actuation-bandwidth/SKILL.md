---
name: "backdrivable-actuation-bandwidth"
description: "Why fighting robots can yield-and-recover (backdrivable joints, 10 ms response) while REDACTED cannot (rigid rotors, REDACTED·m² inertia, ~10 Hz bandwidth). Invoke when evaluating recovery-behavior feasibility, actuator limits, or why prevention>reaction for REDACTED."
---

# Backdrivable Actuation vs. Rigid Rotor Bandwidth

## Source
Fighting-robot actuation layer (Unitree G1, 2025-2026). Distilled from `~/Downloads/robot.txt` Layer 4 and the REDACTED comparison table.

## Core Idea
Fighting robots recover from impacts because their actuators are **backdrivable** — they can yield to a hit (absorbing energy), then explosively push back. REDACTED's rotors are **rigid** — they cannot yield, and their high inertia prevents fast RPM changes. This single physical difference determines what control architectures are feasible.

## The Backdrivability Property

A backdrivable actuator allows external force to move the joint (the motor "gives"), then re-applies torque. This is achieved by:

| Design Choice | Fighting Robot | Why It Enables Recovery |
|---------------|----------------|-------------------------|
| Gear ratio | Low (6:1 to 9:1) or direct drive | Reflected inertia is low; external force can back-drive the motor |
| Motor type | Low-inertia PMSM, 120-200 N·m peak | Rotor inertia is small relative to load |
| Driver | FOC at 20-40 kHz | Smooth torque at any speed, including zero |
| Inner loop | Torque control at 1000 Hz | Can command "0 N·m" (yield) then "200 N·m" (push) within 1 ms |

> "Fighting robots use low gear ratio + high torque density motors. This makes joints backdrivable — when hit, the joint can yield slightly (absorbing energy like a human muscle), then explosively push back. High-ratio gearboxes would lock up and transmit the full shock to the structure."

## Why REDACTED's Rotors Are NOT Backdrivable

| Property | REDACTED Main Rotor | REDACTED Front Rotors | Fighting Robot Joint |
|----------|---------------------|----------------------|----------------------|
| Inertia (reflected) | **241.2 kg·m²** (Izz, 12 m blade) | Small but thrust ∝ ω² | Low (PMSM + 6:1) |
| Time constant (RPM change) | 0.0125 s (up) / 0.025 s (down) | Similar first-order | <1 ms (torque-mode) |
| Effective bandwidth | **~10 Hz** (RPM modulation) | ~10 Hz | **100+ Hz** |
| Yield mechanism | **None** — rotor is rigid | None | Motor back-drives |
| Energy absorption | **None** — rotor transmits full load to hub | None | Joint yields, absorbs impact |
| Thrust/torque direction | Fixed by blade pitch (collective only) | Fixed by body orientation (rotates with body) | Arbitrary (joint can push any direction) |

### The killer number: REDACTED·m²
The main rotor's Izz = 241.2 kg·m² (set in `heli_1seat_env.py:241`, matched to SDF). This is the moment of inertia of a 12 m-diameter, 13.4 kg thin disc. Consequences:
- To change rotor RPM by Δω in time Δt requires torque `τ = I·Δω/Δt`.
- For Δω=5 rad/s in Δt=0.1 s: τ = 241 × 50 = **12,050 N·m** — far beyond what the motor (k_auto=11.24) can deliver.
- The rotor's RPM is effectively **frozen** on the timescale of a disturbance. You cannot "speed up the rotor to recover."

### The second killer: thrust direction rotates with the body
Front-rotor thrust is in the **body frame**. When the body pitches up 45°, the "forward" thrust now points 45° up — *worsening* the pitch-up. A backdrivable joint can push in any direction; a rigid rotor's thrust vector is locked to body attitude. At tilt >30°, differential thrust actively *amplifies* the divergence (observed in SITL 2026-07-21: tilt reached 156°).

## The Fundamental Asymmetry

```
FIGHTING ROBOT (backdrivable):
  Impact → joint yields (absorbs energy) → MPC plans recovery → joint pushes back
  Response time: 10 ms (yield) + 100 ms (push) = 0.3 s total recovery
  Works because actuator bandwidth >> disturbance bandwidth

HELIGYRO (rigid rotor):
  Impact → rotor cannot yield → angular momentum transferred to body →
    body rotates → thrust vector rotates with it → divergence amplifies →
    no recovery possible
  Response time: N/A — cannot start recovery
  Fails because actuator bandwidth (~10 Hz) << disturbance bandwidth (10+ Hz tumble)
```

## The Design Imperative: Prevention > Reaction

Because REDACTED cannot yield and cannot change RPM fast enough, the control philosophy must be:

| Principle | Fighting Robot | REDACTED |
|-----------|----------------|----------|
| Primary strategy | React + recover | **Prevent** (never enter unrecoverable state) |
| Safety layer emphasis | Fall recovery (hardest layer) | Ankle-equivalent (always-on prevention) |
| NN policy constraint | "Learn to recover" | "Never go where recovery is impossible" |
| Hard constraint | Joint limits (WBC priority-2) | Tilt < 30° (P3-S1) — must be enforced *before* crossing, not after |
| Continuous floor | Always-on ankle stiffness | P3-S11 continuous RPM floor |

This is stated explicitly in `~/Downloads/robot.txt`:
> "You cannot 'react' to a disturbance — you must prevent it. The continuous RPM floor (your P3-S11) is the correct approach — it's like a fighting robot's 'always-on' ankle stiffness."

## When to Invoke This Skill
- Evaluating whether a proposed "recovery" behavior is physically feasible
- Deciding between prevention vs. reaction in safety-layer design
- Explaining to stakeholders why fighting-robot recovery cannot be copied
- Reviewing reward shaping: should a near-flip be a soft penalty or hard termination?
- Justifying continuous floors (RPM floor, differential cap) against "let the NN handle it"
- Analyzing why P3-S1 (tilt>30° zeroing) fires too late — by 30°, recovery is already impossible

## Actionable Consequences for REDACTED (Drawing Board)

### 1. The 30° threshold is wrong if it's a recovery trigger
P3-S1 v19 zeroes differentials at tilt>30°. But by 30°, the rigid-rotor asymmetry means recovery is already impossible — the thrust vector has rotated enough to amplify divergence. P3-S1 is correctly a **prevention** layer (stops NN from worsening), but it should not be mistaken for a **recovery** layer. Recovery would need to fire at <10° to have any chance, and even then the REDACTED·m² inertia limits RPM response.

### 2. Reward shaping must reflect impossibility of recovery
Current P1 reward has `r_tilt = -0.01 * tilt_deg` — a soft penalty. For a rigid-rotor system, tilt >20° should be a **hard termination** (zero reward, end episode), not a soft penalty. The NN must learn that the region >20° is forbidden, not merely expensive. Fighting robots can soft-penalize falls because they can recover; REDACTED cannot.

### 3. Thrust-vector locking is the real failure mode
The REDACTED·m² inertia is one problem; the thrust-vector-rotates-with-body is the other. **Drawing-board idea**: Could the main rotor have a swashplate-like mechanism (collective+cyclic) that decouples thrust direction from body attitude? This would be the aerodynamic analog of a backdrivable joint. Currently the SDF main rotor is fixed-pitch — this is a fundamental design constraint, not a control problem.

### 4. Continuous floors are not optional
P3-S11 (RPM floor) and P3-S12 (differential cap) are the REDACTED equivalent of fighting-robot "always-on ankle stiffness." They should be **architectural**, not safety-layer add-ons. The fighting robot's ankle stiffness is in the hardware (joint impedance), not the software. For REDACTED, the equivalent would be a hardware/low-level firmware RPM floor that the NN cannot override — not a C++ clamp that can be disabled.

## Related Skills
- `fighting-robot-balance-hierarchy` — the recovery hierarchy this constraint shapes
- `mpc-wbc-nn-hybrid-control` — why the WBC layer (priority-1 hard constraint) is the right analog
- `fall-recovery-rl-patterns` — what is physically infeasible, documented for completeness
- `REDACTED-aero` — rotor aerodynamics (Izz, motorConstant, autorotation torque)
- `REDACTED-nn-protective-layers` — existing P3-S1..S12 safety layers

## References
- `~/Downloads/robot.txt` — source material (Layer 4: Actuation + comparison table)
- Unitree G1 hardware specs (CMG Robot Combat 2025-2026)
- REDACTED SDF: `PX4-Autopilot/Tools/simulation/gz/models/pentacopter/model.sdf` (rotor0 Izz=241.2)
- REDACTED env: `rl/REDACTED_env/heli_1seat_env.py:241` (main_rotor_Izz=241.2)
