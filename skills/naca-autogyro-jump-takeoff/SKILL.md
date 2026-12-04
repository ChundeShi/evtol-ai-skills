---
name: "naca-autogyro-jump-takeoff"
description: >
  NACA autogyro jump-takeoff theory and ground-effect rotor dynamics from
  NACA-TN-582, NACA-TN-2685, and related reports. **SCOPE GUARD (AGENTS.md):
  REDACTED is FIXED-PITCH (no collective/cyclic) — a literal collective-based
  jump takeoff is architecturally impossible. This skill applies only the
  ENERGY / GROUND-EFFECT / 2:1-RESONANCE theory, mapped to the F254 vertical-lift
  arc (motor hover-restore lift), NOT a collective jump.** Use when (a) analyzing
  REDACTED's vertical-lift spin-up/liftoff physics (F254-F268 arc), (b) sizing
  pre-rotation energy storage for jump takeoff, (c) modeling ground effect on
  rotor thrust during liftoff transition, or (d) understanding the Ω≈16-19
  chaotic bifurcation regime (F234-F237). Complements autogyro-rotor-aero
  (cruise autorotation) and REDACTED-ground-dyn (wheel friction). NOT for
  cruise-phase aerodynamics or RL training.
---

# NACA Autogyro Jump-Takeoff Theory

## When to use
- Analyzing vertical-lift spin-up dynamics (pre-rotation → release → liftoff).
- Sizing pre-rotation energy: how much Ω is needed for a clean jump?
- Modeling ground effect on rotor thrust during the liftoff transition.
- Understanding F234-F237 Ω≈16-19 pitch impulse / chaotic bifurcation.
- Designing the GS ramp rate vs yaw-authority tradeoff.

## When NOT to use
- Cruise-phase autorotation (use `autogyro-rotor-aero`).
- Wheel friction / contact dynamics (use `REDACTED-ground-dyn`).
- RL reward shaping or curriculum design.

## Jump Takeoff Physics (NACA-TN-582)

A jump takeoff stores kinetic energy in the rotor during ground pre-rotation,
then releases it as instantaneous lift when the clutch disengages (or in
REDACTED's case, when the motor transitions from velocity-command to
thrust-producing mode).

### Energy balance

```
E_rotor = ½ Izz Ω²_pre                          [stored kinetic energy]
E_lift  = ∫ T(h) dh  from h=0 to h=h_jump       [work against gravity]
T(h)    = ct · Ω(h)² · f_ground_effect(h)        [thrust with ground effect]
```

For REDACTED (Izz=241.2 kg·m², ct=3.3, MTOM=REDACTED25 kg):
- At Ω=23.29 rad/s (hover): E_rotor = ½ × 241.2 × 23.29² = 65,340 J
- Weight = 1790 N; hover thrust = 1790 N at Ω=23.29
- Jump height from energy alone (no ground effect, no drag): h = E_rotor / W ≈ 36 m
- **In practice:** ground effect increases thrust ~10-30% near ground; drag and teeter losses reduce available energy; actual jump height is much less.

### Ground effect on rotor thrust (NACA-TN-582 §IV)

Ground effect increases rotor thrust at low altitude:

```
T_ground / T_free_air = 1 / (1 - (R/4h)²)     [simplified image theory]
```

Where R = rotor radius (6 m for REDACTED), h = height above ground.

| h (m) | T_ground/T_free | Effect |
|-------|----------------|--------|
| 0.34 (spawn) | 1.08 | +8% thrust |
| 0.50 | 1.04 | +4% thrust |
| 1.00 | 1.01 | +1% thrust |
| 2.00 | 1.00 | negligible |

**Implication for F254-F268:** During the vertical-lift linger (actual Ω ≈ 21-22, T/W < 1.0 per F263 telemetry), ground effect provides ~4-8% additional thrust. This partially compensates the joint-tracking lag deficit but is insufficient to close the gap.

### Pre-rotation speed selection

NACA-TN-582 recommends pre-rotation to **80-90% of hover RPM** before release:
- Too low: insufficient energy for clean liftoff → prolonged ground contact → yaw drift.
- Too high: excessive gyroscopic coupling during release → pitch/roll transient.

For REDACTED: hover Ω = 23.29 rad/s → recommended pre-spin (if a jump were
possible) = 18.6-20.9 rad/s. Current MC_NN_GS_A0=0.5 targets 20 rad/s (86% of
hover) — consistent with the NACA 80-90% band and with the F279.56 sub-hover
recoverable regime (drag < kinetic cap). Do NOT chase ≈100% hover pre-spin:
at Ω=23.29 the drag (17.9 N·m) exceeds the kinetic-yaw cap → unrecoverable.

## Chaotic Bifurcation at Ω≈16-19 (F234-F237 Connection)

The F237 discrete pitch impulse at Ω≈16-19 (FLAWS FL-L2466–L2471) occurs in a
regime where:
1. Rotor momentum H = Izz·Ω ≈ 241.2 × 17 ≈ 4100 kg·m²/s (significant gyroscopic coupling).
2. Teeter natural frequency ω_n = √(k/I_flap) = √(10000/120.6) ≈ 9.1 rad/s.
3. Rotor frequency Ω ≈ 17 rad/s → Ω/ω_n ≈ 1.9 (near 2:1 resonance).

**NACA connection:** NACA-TN-2685 identifies the 2:1 rotor-flap frequency ratio as a known instability boundary for teetering rotors. The F237 pitch impulse may be a manifestation of this resonance excited by the ground-contact constraint.

**Mitigation strategies from NACA literature:**
1. Increase teeter damping (currently 1540 N·m·s/rad, ζ≈0.70 at ω_n=9.1).
2. Shift pre-spin target away from the 2:1 resonance band (Ω < 16 or Ω > 22).
3. Soften the clutch/release transition (slew the GS ramp through the band faster).

## Application to REDACTED Vertical-Lift Arc

| F-entry | NACA Theory Connection |
|---------|----------------------|
| F254 (wheel-off achieved, then tumble) | Pre-spin energy sufficient for liftoff; post-liftoff instability is airborne dynamics, not energy deficit |
| F257 (pitch impulse at Ω≈18) | 2:1 rotor-flap resonance per NACA-TN-2685 |
| F257b (gate disabled → gradual Ω≈23 instability) | Without gate perturbation, the resonance is avoided but a different instability emerges |
| F263 (joint-tracking lag) | Solver transmission deficit reduces effective Ω below command → actual energy < planned |
| F266 (over-drive transmits but yaw wins) | Ground effect insufficient to compensate yaw build during linger |

## Key Formulas Reference

| Quantity | Formula | Source |
|----------|---------|--------|
| Rotor kinetic energy | E = ½ Izz Ω² | Classical mechanics |
| Ground effect factor | GE = 1/(1-(R/4h)²) | NACA-TN-582 §IV |
| Jump height (ideal) | h = E_rotor / W | Energy conservation |
| 2:1 resonance condition | Ω = 2·ω_n = 2·√(k/I_flap) | NACA-TN-2685 |
| Teeter natural frequency | ω_n = √(k_teeter / I_flap) | Leishman Ch.6 |
| Gyroscopic moment | M_gyro = H × ω_body = Izz·Ω × ω_body | Rigid body dynamics |

## Cross-references
- `autogyro-rotor-aero` — Cruise autorotation dynamics (Leishman Ch.6)
- `REDACTED-ground-dyn` — Wheel friction and contact dynamics
- `REDACTED-aero` — Project-specific aero parameters (ct, km, CONST, CONST)
- `ground-resonance-stability` — Coleman diagram and lead-lag stability
- `rotorcraft-aero-effects` — Aero effects checklist (ground effect marked ❌)
- FLAWS F234-F237 (FL-L2452–L2475) — Spin-up arc characterization
- FLAWS F254-F268 (FL-L2477–L2839) — Vertical-lift arc

## Primary sources
- NACA-TN-582 "Analysis of Ground Effect on Autogyro Jump Takeoff" (1936): https://ntrs.nasa.gov/citations/19930091613
- NACA-TN-2685 "A Simplified Method for Computing Autorotative Performance" (1952): https://ntrs.nasa.gov/citations/19930082549
- NACA-TR-493 "General Theory of the Autogiro" (1934): https://ntrs.nasa.gov/citations/19930091498
- Leishman, "Principles of Helicopter Aerodynamics" Ch.6 (autorotation): Cambridge University Press
- Hollmann, "Modern Gyroplane Design": http://www.aircraftdesigns.com/books.htm
