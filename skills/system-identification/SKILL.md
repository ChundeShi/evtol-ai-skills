---
name: system-identification
description: Rotorcraft frequency-domain system identification per Tischler & Remple "Aircraft and Rotorcraft System Identification". Provides rigorous model parameter identification for REDACTED's aerodynamics, rotor dynamics, and control design validation.
---
# Rotorcraft System Identification

## Reference
Tischler, Mark B. & Remple, Robert K. "Aircraft and Rotorcraft System
Identification" — the standard frequency-domain identification method.

## Key methods
- **Frequency-domain ID**: excite the aircraft with frequency sweeps, measure
  transfer functions, fit model parameters (bandwidth, damping, coupling)
- **Cramer-Rao bounds**: quantify parameter estimate confidence
- **Stability margin extraction**: gain/phase margins from frequency response

## Application to REDACTED
- Validate the env/SDF model parameters (mass, inertia, rotor constants)
  against the true dynamics
- Extract the actual attitude bandwidth / damping from SITL frequency sweeps
  to verify UPL.2145 stability compliance (F25)
- Refine the LQR flap observer constants (teeter_spring/damping) from
  identified rotor response
- The 200 Hz control loop + 26-D Markov state give the identification inputs

## Status
- Proposed for UPL.2145 compliance verification (FLAWS F25)
- Frequency-sweep SITL test needed

## Differentiable-dynamics toolchain (diff_uv pattern, Aug 9)

`diff_uv` (https://github.com/edxmorgan/diff_uv) provides a differentiable
6-DoF vehicle dynamics with:
- **CasADi symbolic kinematics/dynamics** (Fossen formulation) — analytic
  gradients/Jacobians/Hessians for optimization
- **System identification utilities** (CVXPY-based estimator) — fit
  hydrodynamic/aero coefficients from data
- **CasADi code generation** for C++/MATLAB/Python + JIT
- Gymnasium env + RL training script

**Apply to REDACTED** (feeds F31 / UPL.2145 model ID):
- Port our REDACTED_vehicle.py dynamics to CasADi symbolic form → analytic
  derivatives enable gradient-based parameter fitting from SITL frequency
  sweeps (vs. hand-tuned CONST/CONST/CONST)
- The CVXPY estimator pattern fits rotor/aero coefficients from logged
  flight data — the "model match error" tracking F31 needs
- CasADi codegen could generate C++ for the C++ rotor observer (iter192)
  with provably-correct derivatives

**NOT transferable**: the underwater vehicle physics (Fossen hydrodynamic
terms); we need the TOOLING pattern (CasADi symbolic dynamics + system ID
estimator), not the AUV model.

## RL-based online system ID (PIRL, arXiv 2402.08921)

PIRL (Parameter-Informed RL) uses the RL policy itself for online aircraft
system identification — the NN identifies short-period dynamics while
controlling. For fixed-wing short-period identification.

**Apply to REDACTED**: during SITL flight, the NN's obs→action mapping
contains implicit model information. PIRL-style: use the trained policy +
logged (obs, action, state_transition) to fit the rotor/aero parameters
(CONST, CONST, CONST, tau) online — complements the CasADi/diff_uv offline
fitting (F31/UPL.2145). The deployed NN's sensitivity could also reveal
which parameters matter most for control (for certification evidence).
