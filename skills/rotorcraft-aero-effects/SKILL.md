---
name: rotorcraft-aero-effects
trigger: aero effects checklist, BEMT, parasitic drag, induced drag, translational lift, blade element, simulation fidelity
priority: medium
---

## Context

env/SDF model and what is neglected. Use before changing physics fidelity
(e.g., mixed-fidelity LoFi env) or when diagnosing sim-to-real gaps.

## The aero effects checklist (RotorPy / standard rotorcraft)

|--------|-------------------|-------------------|
| Parasitic drag (airframe) | ½ρV²·Cd·A (∝ V²) | ❌ NOT in env/SDF |
| Main rotor lift | ct·Ω² | ✅ (ct=1.987) |
| Front rotor thrust | ct_f·u·|u| (∝ u²) | ✅ (ct_f=0.00254, ±159N) |
| Translational lift | lift increases with forward V | ❌ (env has no inflow model) |
| Induced drag | ∝ 1/V² (high at low speed) | ❌ |
| Blade flapping | a1s/b1s via teeter spring-damper | ✅ (k=1e5, d=200) |
| Gyroscopic precession (flap coupling) | flap ↔ body rates | ✅ (flap observer) |
| Ground effect | lift ↑ near ground | ❌ |

**Missing effects (sim-to-real gaps):** parasitic drag, translational lift,
induced drag, ground effect. These matter most at CRUISE speed (parasitic
drag limits top speed) and LOW speed (induced drag). For the current
taxi→takeoff profile (V<10 m/s), parasitic drag is small; for full cruise
(V~30-50 m/s) it's significant.

## BEMT (Blade Element Momentum Theory)

For blade/propeller-level analysis (front rotors, main rotor blade design):
- Momentum theory (hover/axial): T = 2ρA·v_i², induced velocity v_i
- Blade element: dT = ½ρ·c·C_l·U²·dr along the blade
- Combined BEMT: solve for induced velocity + thrust iteratively
- Quality factor: figure of merit for hover efficiency

Use BEMT to VALIDATE the lumped ct·Ω² approximation: does ct=1.987
correspond to a plausible blade design at 12m diameter? This is a
physics-consistency check for the parity table.

## Tool references

- **ExBEMT** (https://github.com/egekonuk/ExBEMT) — extended BEMT for small
  props/VTOL rotors, NeuralFoil airfoil coefficients, XFOIL + Viterna
  post-stall, Pitt-Peters dynamic inflow
- **FLOWUnsteady** (byuflowlab/FLOWUnsteady) — variable-fidelity unsteady
  aero + aeroacoustics (free-wake to LES)
  full effects checklist (the reference implementation)


1. **Add parasitic drag to the env** for cruise fidelity: F_drag =
   -0.5·ρ·V²·Cd·A in body X (a single scalar term, easy parity with SDF if
   the SDF adds it too). This is the highest-value missing effect for the
   cruise phase.
2. **Validate ct via BEMT** (ExBEMT): check ct=1.987 against a 12m blade
   design — a physics-consistency check before certifying the model
   (UPL.2145).
3. **Use RotorPy's effects list** as the completeness checklist when
   building a LoFi (mixed-fidelity-rl) env — decide WHICH effects to drop
   for the LoFi stage and which MUST stay for parity.

## Cross-references

- `autogyro-rotor-aero` — autorotation rotor dynamics
- `mixed-fidelity-rl` — LoFi/HiFi effect selection
- `system-identification` — model match error tracking
