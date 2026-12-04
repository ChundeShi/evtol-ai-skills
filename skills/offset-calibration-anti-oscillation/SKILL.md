---
name: "offset-calibration-anti-oscillation"
description: "Per-unit offset calibration pattern from StackForce wheeled-leg robots. Invoke when debugging over-control/oscillation, designing LQR reference points, or finding training/deployment mismatches where assumed-fixed offsets cause steady-state error."
---

# Offset Calibration Anti-Oscillation (StackForce Pattern)

## Source
StackForce Mini Wheeled Legged Robot (Seeed Studio wiki, `#1-modify-offset-values`).
The robot calibrates servo offsets per-unit because mechanical assembly tolerances
make each unit slightly different. Offsets are MEASURED, not assumed.

## Core Principle

> **Any control reference that is assumed-fixed but actually varies with physical
> parameters will cause a steady-state error. The controller fights this error,
> leading to over-control and oscillation.**

The StackForce robot solves this by calibrating offsets per-unit and storing them
in a header file (`bipedal_data.h` under `OFFSET`). Wrong offsets → servo
imbalance → robot cannot balance → oscillation/fall.

## The StackForce Calibration Workflow

1. **Run a calibration program** to measure the actual offset values (servo
   neutral positions, encoder zeros, pole-pair counts).
2. **Store measured offsets** in a data header (`bipedal_data.h`).
3. **Compile offsets into the control program** — the stabilizer uses the
   measured values, not assumed nominals.
4. **Re-calibrate after mechanical changes** — any disassembly/reassembly
   changes the offsets.

Key insight: the calibration is **per-physical-unit**. Two identical robots
will have different offset values because their screws, servo horns, and
encoder magnets are mounted with slightly different tolerances.

## REDACTED Application: Hover RPM Offset

### The "Offset" in REDACTED

The altitude LQR tracks around `_alt_omega_hover` (hover RPM reference).
This is REDACTED's analog of the StackForce servo offset:

```
Altitude LQR:  main_cmd = Omega_hover + dCmd
  where dCmd = -K_alt @ [vz - vz_ref, dOmega]
  and   dOmega = omega - Omega_hover
```

If `Omega_hover` is wrong, the LQR has a steady-state error: it thinks the
rotor is over/under speed when it's actually at the correct hover RPM.

### The Mismatch (Root Cause of Over-Control/Oscillation)

| Component | Mass-conditional? | Problem |
|-----------|-------------------|---------|
| Env rotor init (reset) | YES (`sqrt(mass*g/ct)`) | Correct — rotor starts at true hover |
| Env LQR reference (`_alt_omega_hover`) | **NO** (fixed 30.0) | **WRONG** — LQR tracks wrong reference |
| Env rate-limiter reset | **NO** (fixed 30.0) | **WRONG** — starts at wrong reference |
| C++ LQR reference (`ALT_OMEGA_HOVER`) | NO (fixed 30.0) | OK for SITL (fixed mass=REDACTED25) |

### Causal Chain

1. **Training** (domain randomization, mass ±10% → 164-200 kg):
   - Rotor starts at correct hover RPM (e.g., 31.4 for mass=200kg)
   - LQR tracks FIXED 30.0 → sees `dOmega = +1.4` (false overspeed)
   - LQR commands `main_cmd = 30.0 - 1.477*1.4 = 27.93` (REDUCES thrust)
   - Aircraft descends → NN learns `vz_ref > 0` bias to compensate

2. **SITL** (mass=REDACTED25kg, true hover=30.0):
   - No offset needed — LQR reference is correct
   - But NN has learned a `vz_ref > 0` bias from training
   - LQR increases RPM above hover → climbs → NN over-corrects → **oscillation**

### The Fix (Per-Unit Offset Calibration)

Make `_alt_omega_hover` **per-env and mass-conditional** in training:

```python
# On reset (per env):
self._alt_omega_hover_per_env[mask] = sqrt(per_env_mass * g / ct)

# In _alt_lqr_track:
dOmega = omega - self._alt_omega_hover_per_env  # mass-conditional
main_cmd_raw = self._alt_omega_hover_per_env + dCmd
```

C++ stays at 30.0 (correct for fixed SDF mass REDACTED25 kg → hover=30.0).

This eliminates the training/deployment mismatch — the analog of StackForce
calibrating each robot's servo offsets individually.

## Generalization: All "Offsets" Must Be Calibrated

The StackForce pattern applies to ANY control reference that's assumed-fixed
but varies with physical parameters:

| Offset Type | REDACTED Example | Varies With | Fix |
|-------------|------------------|-------------|-----|
| Hover RPM | `_alt_omega_hover` | mass | `sqrt(mass*g/ct)` per-env |
| Front rotor trim | `front_trim_rad_s` | COM x-position | Compute from per-env COM |
| Yaw compensation bias | yaw differential bias | main rotor Izz, RPM | Compute from per-env Izz |
| LQR flap observer init | `_lqr_a1s`, `_lqr_b1s` | rotor state | Reset to measured flap |
| Rate limiter init | `_alt_prev_main_cmd` | hover RPM | Reset to per-env hover RPM |

**Rule**: If a reference value is used in a control law AND it depends on a
physical parameter that's randomized/uncertain, it MUST be computed from the
actual parameter value, not assumed as a fixed nominal.

## When to Invoke This Skill

- **Debugging over-control/oscillation** — check if any LQR reference or
  control offset is assumed-fixed but varies with mass/COM/inertia.
- **Designing LQR reference points** — the reference must be computed from
  actual physical parameters, not hardcoded.
- **Training/deployment mismatch** — if the NN works in training but
  oscillates in SITL, check for fixed offsets that differ between the two.
- **Adding domain randomization** — any randomized parameter that affects
  a control reference requires the reference to be recomputed per-env.
- **Rate limiter initialization** — the rate limiter's initial state must
  match the actual initial condition, not a nominal.

## Diagnostic Checklist

When over-control/oscillation is observed:

1. **List all control references** (LQR hover points, trim values, bias
   values, rate-limiter initial states).
2. **For each reference, identify what physical parameter it depends on**
   (mass, COM, inertia, rotor constants).
3. **Check if that parameter is randomized or uncertain.**
4. **If yes, verify the reference is computed from the actual parameter
   value, not a fixed nominal.**
5. **Check training vs deployment**: does the reference match in both
   environments? If training randomizes mass but the reference is fixed,
   there's a mismatch.

## Relationship to Other Skills

- `two-wheeled-leg-rough-terrain` — the LQR inner-loop pattern; this skill
  handles the offset-calibration detail that makes the LQR track correctly.
- `REDACTED-aero` — provides the physics constants (ct, mass, g) used to
  compute the correct hover RPM offset.
- `REDACTED-parity-table` — env/C++/SDF parameter parity; offset values
  must be consistent across all three.
- `loop-engineering` — the diagnostic checklist fits into the Reflect phase
  of a debug loop when oscillation is the failure mode.

## References

- StackForce Mini Wheeled Legged Robot wiki:
  https://wiki.seeedstudio.com/stackforce_mini_wheeled_legged_robot/#1-modify-offset-values
- StackForce open-source code: https://gitee.com/StackForce/bipedal_wheeled_robot
- `~/Downloads/log4.txt` — two-wheeled-leg NN control & rate-limiting research
- REDACTED implementation: `rl/REDACTED_env.py` (`_alt_omega_hover`, `_alt_lqr_track`),
  `PX4-Autopilot/src/modules/mc_nn_control/mc_nn_control.cpp` (`ALT_OMEGA_HOVER`)
