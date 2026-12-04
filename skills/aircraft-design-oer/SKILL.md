---
name: "aircraft-design-oer"
description: >
  Aircraft conceptual design methodology from HOOU Aircraft Design OER,
  TU Delft AE1110, and Raymer's sizing framework. Use when (a) performing
  top-level sizing/synthesis for REDACTED or derivative designs, (b) running
  Computational Engineering campaigns that need a requirements→sizing→analysis
  input framework, (c) evaluating design trade-offs (MTOM vs endurance vs
  authority), or (d) validating that Source-2 CE parameters are consistent
  with first-principles sizing. Complements computational-engineering
  (parameter optimization) and REDACTED-china-certification (Source-1 bounds).
  NOT for flight control, RL training, or SITL debugging.
---

# Aircraft Conceptual Design Methodology

## When to use
- Top-level sizing: given mission requirements, derive rotor size, motor power, battery mass, MTOM.
- Running CE campaigns that need a structured requirements→sizing→analysis flow.
- Evaluating design trade-offs (e.g., larger rotor vs higher RPM vs more front rotors).
- Validating that hand-picked parameters (y_arm, ct, km) are physically plausible.
- Preparing certification evidence for the design definition phase.

## When NOT to use
- Parameter optimization within an existing design (use `computational-engineering`).
- Flight control tuning, RL training, reward shaping.
- SITL/Gazebo debugging.
- Regulatory compliance checking (use `REDACTED-china-certification` or `easa-scvtol-certification`).

## Conceptual Design Flow (Raymer / HOOU)

```
Mission Requirements
        ↓
Weight Sizing (empty weight estimation)
        ↓
Constraint Analysis (thrust loading, wing/rotor loading)
        ↓
Configuration Selection
        ↓
Aerodynamic Analysis (drag buildup, lift estimation)
        ↓
Propulsion Sizing (motor/battery/engine)
        ↓
Performance Verification (does it meet requirements?)
        ↓
Optimization Loop (iterate until convergence)
```

### Step 1: Mission Requirements Definition

For REDACTED (1-seat compound gyroplane):

| Requirement | Value | Source |
|-------------|-------|--------|
| Payload | 85 kg (1 pilot) | AGENTS.md L3 |
| Endurance | TBD (battery-limited) | CE campaign needed |
| Max speed | <27.7 m/s (CCAR-91) | REDACTED-china-certification |
| Hover capability | Yes (powered mode) | concept.txt §4 |
| Autorotation landing | Yes (unpowered fallback) | concept.txt §5.2 |
| Takeoff distance | Vertical or short runway | concept.txt §5.4 |
| Service ceiling | TBD | CE campaign needed |

### Step 2: Weight Sizing

Empty weight breakdown (statistical method):

```
W_empty = W_structure + W_propulsion + W_systems + W_battery
```

For electric rotorcraft (statistical fractions from X-57 / eVTOL literature):
- Structure: 35-45% of MTOM
- Propulsion (motors + ESCs): 8-12%
- Systems (avionics, wiring, sensors): 5-8%
- Battery: 25-35% (the dominant variable)

**REDACTED check:** MTOM = REDACTED25 kg, empty ≈ REDACTED kg (FLAWS FL-L77686).
Structure fraction = REDACTED/REDACTED25 = 53.4% — reasonable for a prototype with heavy rotor hub/gimbal.

### Step 3: Constraint Analysis

#### Thrust Loading (T/W)

| Condition | Required T/W | REDACTED Actual | Margin |
|-----------|-------------|-----------------|--------|
| Hover | 1.0 | 1.0 at Ω=23.29 | Exact |
| Max climb | 1.2 | 1.2 at Ω=25.5 | Exact (AGENTS.md L91) |
| Forward flight | 0.3 | 0.355 (AGENTS.md L677) | +18% |
| Autorotation descent | N/A | Passive (rotor freewheels) | By design |

#### Rotor Disk Loading

```
DL = W / (π R²) = 1790 / (π × 6²) = 15.8 N/m²
```

Typical autogyro disk loading: 10-25 N/m² → **REDACTED is in range**.

### Step 4: Propulsion Sizing

Main rotor motor power at hover:

```
P_hover = T · v_i = W · √(W / (2ρA))
        = 1790 · √(1790 / (2 × 1.225 × π × 36))
        = 1790 · √(6.48) = 1790 × 2.55 = 4,560 W ≈ 4.6 kW
```

With figure of merit FM ≈ 0.7 (typical for fixed-pitch rotor):

```
P_shaft = P_hover / FM = 4.6 / 0.7 = 6.6 kW
```

Front rotors (4× at max forward thrust):

```
P_front = 4 × 159 N × 250 rad/s × (moment arm efficiency)
        ≈ 4 × 159 × 250 / (propeller efficiency ~0.7)
        ≈ 227 kW (peak, brief)
```

**Note:** Front rotors are small (1m dia) and operate at high RPM; their efficiency is lower than the main rotor. The 227 kW peak is for max forward thrust; cruise requires much less.

### Step 5: Performance Verification Checklist

| Check | Formula | Pass Criterion |
|-------|---------|---------------|
| Hover power < motor rating | P_shaft < P_motor_max | ✅ (verify motor spec) |
| Battery energy > mission energy | E_batt > P_avg × t_mission | CE campaign |
| Empty weight < regulatory limit | W_empty < 116 kg (CCAR-91) | ✅ (REDACTED kg) |
| Max speed < regulatory limit | V_max < 27.7 m/s | CE campaign |
| Autorotation sink rate < safe | v_sink < 5 m/s | Verify with sim |
| Yaw authority > disturbance | Mz_avail > Mz_disturb | ✅ Gate-0 (FL-L895) |

## Application to REDACTED CE Campaigns

The `computational-engineering` skill optimizes individual parameters (y_arm, ct, teeter k/d). This skill provides the **top-level framework** that CE campaigns plug into:

1. **Requirements freeze** (this skill): define mission, constraints, regulatory bounds.
2. **Initial sizing** (this skill): derive starting-point parameters from first principles.
3. **CE optimization** (`computational-engineering`): refine parameters via simulation-driven campaigns.
4. **Verification** (this skill + parity suites): confirm optimized design meets all requirements.

### y_arm Sizing Example

Current y_arm = 0.28 m (hand-selected, never CE-optimized per FLAWS FL-L2963).

First-principles sizing:
- Yaw authority requirement: Mz ≥ 54.1 N·m (Gate-0 demand, FL-L895)
- Mz = y_arm × ΔT_max = y_arm × 4 × 159 × (asymmetry factor)
- With ±176.8/+250 asymmetry: ΔT_max = 2×(159+79.5) = 477 N (differential pair)
- Required y_arm ≥ 54.1 / 477 = 0.113 m (minimum)
- Current 0.28 m provides 2.47× margin → **adequate but possibly over-sized**
- Larger y_arm increases roll coupling (Mx from yaw commands) → trade-off

This analysis provides the **bounds** for a CE campaign to optimize within.

## Cross-references
- `computational-engineering` — Parameter-level optimization (Source 2)
- `REDACTED-china-certification` — Source-1 regulatory bounds
- `easa-scvtol-certification` — International airworthiness standards
- `dep-distributed-electric-propulsion` — DEP sizing and redundancy
- `rotorcraft-aero-effects` — Aero effects checklist for fidelity assessment
- AGENTS.md Two-Source Sizing Rule (L302–L306)
- FLAWS F274 REMAINING (FL-L2961–L2963) — y_arm CE campaign pending

## Primary sources
- HOOU Aircraft Design OER (CC BY-SA 4.0): https://hoou.de/courses/aircraft-design
- TU Delft AE1110 Introduction to Aeronautical Engineering (CC BY-NC-SA): https://ocw.tudelft.nl/courses/introduction-to-aeronautical-engineering/
- Raymer, D.P. "Aircraft Design: A Conceptual Approach." AIAA Education Series, 6th ed.
- Roskam, J. "Airplane Design Part I-VIII." DARcorporation.
- Nicolai, L.M. & Carichner, G.E. "Fundamentals of Aircraft and Airship Design." AIAA, 2010.
- NASA NDARC (NASA Design and Analysis of Rotorcraft): https://ndarc.arc.nasa.gov/
