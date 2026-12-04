---
name: "dep-distributed-electric-propulsion"
description: >
  Distributed Electric Propulsion (DEP) design, analysis, and redundancy
  management from NASA X-57 Maxwell papers, AIAA DEP surveys, and Borer et al.
  Use when (a) analyzing REDACTED's 5-rotor layout as a DEP architecture,
  (b) evaluating motor-failure redundancy and reconfiguration strategies,
  (c) sizing individual motors for cruise vs hover vs failure-mitigated flight,
  (d) assessing aero-propulsive coupling in multi-rotor configurations, or
  (e) planning certification evidence for DEP-specific requirements (SC-VTOL).
  Complements indi-control-allocation (allocation under failure) and
  easa-scvtol-certification (redundancy requirements). NOT for RL training
  or single-motor physics modeling.
---

# Distributed Electric Propulsion (DEP) for Compound Rotorcraft

## When to use
- Analyzing REDACTED's 5-rotor layout through the DEP lens.
- Evaluating single-motor-failure redundancy (which motors can be lost safely?).
- Sizing motors for multi-point design (hover + cruise + failure-mitigated).
- Assessing aero-propulsive coupling (rotor-rotor interaction, rotor-airframe).
- Planning SC-VTOL Enhanced category redundancy evidence.
- Designing reconfiguration logic for post-failure flight.

## When NOT to use
- Single-motor aerodynamics (use `REDACTED-aero` or `autogyro-rotor-aero`).
- Control allocation math (use `indi-control-allocation`).
- RL training or reward shaping.
- Ground dynamics (use `REDACTED-ground-dyn`).

## What is DEP?

Distributed Electric Propulsion uses **multiple small electric motors** instead of one or two large engines. Key characteristics:

| Feature | Traditional | DEP |
|---------|------------|-----|
| Motor count | 1-2 | 4-30+ |
| Individual motor size | Large | Small |
| Failure tolerance | Engine-out = emergency | Motor-out = degraded but safe |
| Aero integration | Separate nacelles | Integrated with airframe |
| Control authority | Limited | High (differential thrust) |
| Noise | Concentrated | Distributed (lower per-source) |

**REDACTED IS a DEP aircraft:** 1 main rotor + 4 front rotors = 5 distributed propulsion units with differential control authority for 6DOF.

## NASA X-57 Maxwell Lessons

X-57 Mod IV: 14 high-lift cruise motors + 2 wingtip cruise motors.

### Key Findings Applicable to REDACTED

1. **Motor sizing for multiple design points:**
   - Cruise motors sized for efficient cruise (not takeoff).
   - High-lift motors sized for climb/approach (folded in cruise).
   - **REDACTED parallel:** Main rotor sized for hover/lift; front rotors sized for attitude control + forward thrust. Different sizing drivers.

2. **Redundancy through distribution:**
   - Loss of any single high-lift motor → remaining motors compensate via increased RPM.
   - Loss of a wingtip motor → asymmetric thrust requires rudder/aileron compensation.
   - **REDACTED parallel:** Loss of one front rotor → B⁺ reallocation with 3 remaining (see §Failure Analysis below).

3. **Aero-propulsive coupling:**
   - Prop wash over wing increases local lift (beneficial).
   - Prop-prop interaction can cause vibration/noise.
   - **REDACTED parallel:** Front rotor wash interacts with main rotor inflow during transition; currently NOT modeled in env/SDF.

4. **Thermal management:**
   - Multiple small motors = distributed heat rejection.
   - Battery pack thermal management is the bottleneck.
   - **REDACTED parallel:** 5 ESCs + 5 motors + battery pack all need thermal margins for sustained hover.

## DEP Redundancy Analysis for REDACTED

### Motor Criticality Matrix

| Motor | Function | Loss Consequence | Recoverable? |
|-------|----------|-----------------|-------------|
| R0 (main) | Lift (sole source) | Autorotation descent | ✅ By design (concept.txt §4) |
| R1 (CCW, lower-right) | Roll + yaw + forward | Degraded authority | ⚠️ Marginal (see below) |
| R2 (CCW, upper-left) | Roll + yaw + forward | Degraded authority | ⚠️ Marginal |
| R3 (CW, lower-left) | Roll + yaw + forward | Degraded authority | ⚠️ Marginal |
| R4 (CW, upper-right) | Roll + yaw + forward | Degraded authority | ⚠️ Marginal |

### Single Front Rotor Loss Analysis

**Case: R1 loss (CCW, y=−0.28)**

Remaining front rotors: R2 (CCW, y=+0.28), R3 (CW, y=+0.28), R4 (CW, y=−0.28)

| Axis | 4-rotor authority | 3-rotor authority | Margin drop |
|------|------------------|-------------------|-------------|
| Mx (roll) | 187.5 N·m | ~140 N·m (loss of one km pair) | 6.13× → 4.58× |
| My (pitch) | 101.6 N·m | ~76 N·m (loss of one z-arm pair) | 3.21× → 2.40× |
| Mz (yaw) | 133.4 N·m | ~100 N·m (asymmetric y-arm) | 2.47× → 1.85× |
| Forward thrust | 636 N | 477 N | 0.355× → 0.267× T/W |

**All margins remain >1.2× (Gate-0 threshold)** → single front rotor loss is survivable.

**However:** The CCW/CW balance is broken. With R1 (CCW) lost:
- Remaining CCW: R2 only
- Remaining CW: R3 + R4
- Net reaction torque bias: CW pair dominates → steady yaw disturbance
- LQR must compensate continuously → reduces available yaw authority margin

### Main Rotor Loss

Main rotor loss → autorotation (concept.txt §4, §5.2 P8/P9). This is the **designed fallback**, not a failure mode. Front rotors continue providing attitude control during descent. Certification evidence required: demonstrated autorotation landing from max altitude.

## DEP-Specific Design Considerations

### Motor Sizing Strategy

For DEP, each motor is sized for its **specific role**, not for worst-case all-motors-equal:

| Motor | Primary Role | Sizing Driver | Secondary Role |
|-------|-------------|---------------|---------------|
| R0 (main) | Lift | Hover T/W=1.0 at Ω=23.29 | Climb T/W=1.2 at Ω=25.5 |
| R1-R4 (front) | Attitude control | Yaw authority ≥54.1 N·m (Gate-0) | Forward thrust T/W≥0.3 |

**Key insight:** Front rotors are sized for **authority** (torque), not thrust. The ±159 N per rotor provides 636 N forward thrust (0.355× T/W) as a byproduct of having enough differential torque for yaw/roll/pitch control.

### Aero-Propulsive Coupling (Currently Unmodeled)

| Interaction | Effect | Modeled? | Priority |
|-------------|--------|----------|----------|
| Front rotor wash → main rotor inflow | Alters main rotor effective AoA during transition | ❌ | Medium (cruise phase) |
| Main rotor downwash → front rotors | Alters front rotor effective inflow in hover | ❌ | Low (front rotors are X-axis) |
| Front rotor → front rotor interaction | Tip vortex ingestion at close spacing | ❌ | Low (spacing 0.56 m >> 1 m dia) |
| Fuselage drag → rotor loading | Parasitic drag unmodeled | ❌ | High for cruise (rotorcraft-aero-effects) |

### Battery Architecture for DEP

| Architecture | Pros | Cons | REDACTED Fit |
|-------------|------|------|-------------|
| Single pack, common bus | Simple, light | Single point of failure | ❌ Not SC-VTOL Enhanced compliant |
| Dual pack, cross-connected | Redundant, balanced | Heavier, more complex | ✅ Recommended for manned flight |
| Per-motor battery | Maximum redundancy | Heavy, thermal challenges | ❌ Overkill for 5 motors |

## Certification Evidence (SC-VTOL Enhanced)

For Enhanced category (commercial/passenger):
1. **Demonstrate continued safe flight after any single motor failure** (flight test or validated simulation).
2. **Show that no single failure causes catastrophic outcome** (FTA/FMEA).
3. **Battery redundancy**: dual-pack or equivalent.
4. **Motor/ESC qualification**: DO-160 environmental, DO-254/DO-178 software.
5. **DEP-specific**: show that asymmetric thrust after failure is controllable within pilot workload limits.

## Cross-references
- `indi-control-allocation` — QP-based allocation with failure reconfiguration
- `easa-scvtol-certification` — Redundancy requirements for Enhanced category
- `aircraft-design-oer` — Top-level sizing framework
- `REDACTED-aero` — Individual motor aero parameters
- `rotorcraft-aero-effects` — Aero effects checklist (coupling items marked ❌)
- AGENTS.md Thrust Conventions (L85–L93) — T/W requirements
- FLAWS Gate-0 (FL-L895) — Authority budget at hover

## Primary sources
- Borer, N.K. et al. "The X-57 Maxwell Electric Research Plane." AIAA Aviation Forum, 2016. https://ntrs.nasa.gov/citations/20160006291
- Patterson, M.D. et al. "Conceptual Design of Electric Aircraft with Distributed Propulsion." J. Aircraft, 2019.
- NASA X-57 Maxwell project page: https://www.nasa.gov/x57
- AIAA DEP Technical Committee survey papers: https://arc.aiaa.org/
- EASA SC-VTOL Issue 2 §2600 (propulsion redundancy): https://www.easa.europa.eu/en/document-library/certification-specifications/sc-vtol
- Moore, M.D. & Fredericks, W.J. "Misconceptions of Electric Propulsion Aircraft." AIAA 2014-0535. https://ntrs.nasa.gov/citations/20140002584
