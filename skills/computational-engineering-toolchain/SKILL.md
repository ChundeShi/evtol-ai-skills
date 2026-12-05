---
name: computational-engineering-toolchain
---

# Computational Engineering Toolchain (Source 2)

## When to use
- Before running a sizing/optimization campaign (see computational-engineering).
- Physical prototyping: generating parametric geometry, aero analysis, MDO trade studies.

+ powered), 4 reversible front rotors (1m, ct=0.00254) for ALL non-lift 6DOF control. **NO
control surfaces, NO collective/cyclic, NO blade-pitch control.** These tools assume
fixed-wing (AeroSandbox/OpenVSP/FAST-OAD/Aviary/CEASIOMpy/ADRpy) or helicopter swashplate
(autorotation/powered RPM), front rotors = rotor-RPM-differential control. Use them for
**geometry, mass/balance, aero analysis, structural sizing, optimization framework** — NOT
for control-surface layout or swashplate/collective kinematics.

## Toolchain matrix

|------|------|-------------------|---------------------|
| **AeroSandbox** (peterdsharpe) | Aircraft design optimization via autodiff (computational graph transformations); composable aero/propulsion/structures/trajectory | Blade-element / rotor aero analysis + optimization; geometric + aero gradients for sizing; full-aircraft optimization framework | Fixed-wing surfaces → replace with main-rotor BEMT + front-rotor actuator model; no control surfaces — optimize rotor RPM authority instead |
| **OpenVSP** (NASA) | Parametric vehicle geometry + VSPAERO (VLM/BEM) + VSPROTOR (rotor) | Main-rotor + 4-front-rotor geometry; VSPROTOR for rotor performance curves; parametrics for blade planform/dihedral | Use rotor analysis (not wing VLM); front rotors as 4 independent rotors; no control surfaces |
| **TiGL** (DLR) | CPACS geometry generation library (C++/Python) | Parameterized fuselage/cabin/landing-gear geometry from CPACS; mass properties | CPACS is fixed-wing/heli oriented — adapt component definitions to compound-gyroplane; front-rotor pylons |
| **CEASIOMpy** (CFS) | Aerodynamic MDO / conceptual design workflow | Conceptual sizing workflow + aero model generation | Fixed-wing aero → rotorcraft; use the workflow skeleton, substitute rotor aero |
| **ADRpy** (sobester) | Aircraft Design Recipes in Python (aero, performance, stability) | Quick design recipes: T/W, W/S, range, sizing estimates; sanity checks | Recipes are fixed-wing — translate to gyroplane parameters (disk loading, autorotation glide, powered hover) |
| **FAST-OAD** (fast-aircraft-design) | Rapid Overall Aircraft Design optimization | Fast overall design iterations + sensitivity; multi-parameter sizing trade-offs | Overall-design loop transferable; replace fixed-wing aero/mass with gyroplane + 5-rotor compound |
| **PicoGK** (leap71) | Volumetric geometry kernel (C#, OpenVDB) | 3D-printable blade/hub/housing generation — see picogk-geometry-kernel skill | Direct; geometry only, no control assumptions |

## Workflow
1. GRAPH the sizing question → pick tool from matrix (computational-engineering methodology).
   front rotors (RPM differential = control). Never import fixed-wing control surfaces or
   helicopter swashplate kinematics.
4. Run campaign (one objective per loop; tier-1 proxy → tier-2 faithful verifier, Goodhart rule).

## Design/plans references (also see ultralight-rotorcraft-design-reference)
- NLR rotorcraft report (dspace-erf.nlr.nl) — rotor aero theory (helicopter/autogyro physics).
- Redback Aviation Mosquito ultralight helicopter — MTOM/empty-weight/dimensions baseline for a
- Vortech G1, TinkerSource Mini-1, MyDIYPlans, homebuilthelicopter.com — ultralight
  helicopter/gyroplane plans: structural layouts, drive systems, weight budgets.
- VT Mason SD1L2B + MIT 16.00 — aircraft design methodology coursework.
- Conversion tables — unit sanity for CE inputs/outputs.

## Guardrails
- These are FIXED-WING/HELI-oriented tools — re-map to compound-gyroplane + RPM-differential
  control, never verbatim (AGENTS.md fixed-pitch gimbal + no-control-surfaces rules).
  config per loop80/241 precedent).
- One objective per campaign; tier-2 faithful verifier mandatory (Goodhart).

## Cross-references
- computational-engineering (methodology) / computational-engineering-leap71 (paradigm) /
  picogk-geometry-kernel (geometry tool)
- ultralight-rotorcraft-design-reference (hardware/plans baseline)
