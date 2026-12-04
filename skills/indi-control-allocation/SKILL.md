---
name: "indi-control-allocation"
description: >
  Incremental Nonlinear Dynamic Inversion (INDI) and QP-based control
  allocation for over-actuated rotorcraft with reversible motors. Use when
  (a) designing or analyzing the B⁺ pseudoinverse allocation for REDACTED's
  5-rotor differential-RPM system, (b) handling asymmetric saturation
  constraints (±176.8/+250 rad/s front rotors), (c) considering INDI as an
  alternative to the current LQR+B⁺ architecture, or (d) analyzing motor
  failure reconfiguration. Complements px4-control-allocator (PX4 standard
  pipeline) and lqr-cpp-implementation (current LQR). NOT for RL training
  or physics modeling.
  **COMPLIANCE GUARD (AGENTS.md §LQR AUTHORITY + "NO classical controllers in
  the Powered-Mode NN path except the LQR"): INDI as an inner loop and a QP
  allocator REPLACING the deployed B⁺ are REJECTED for deployment — the LQR is
  always-on full-authority and B⁺ is the parity-contract allocation (ADR-010/
  ADR-019, REDACTED-parity-table). This skill is ANALYSIS / verification
  reference ONLY: B⁺ coefficient checks, asymmetric-saturation insight, and
  failure-margin computation. Do NOT implement its "Future Architecture
  Upgrade" section.**
---

# INDI & QP Control Allocation for Reversible Rotorcraft

## When to use
- Analyzing or redesigning the B⁺ pseudoinverse allocation matrix.
- Handling asymmetric actuator saturation (front rotors: −176.8/+250 rad/s).
- Evaluating INDI as a replacement or augmentation to the current LQR.
- Designing motor-failure reconfiguration (loss of one front rotor).
- Understanding why the current B⁺ dM_z row uses ±0.8929 = 1/(4×0.28).

## When NOT to use
- RL reward shaping or curriculum design.
- Physics modeling or SDF parameter changes.
- NN architecture decisions.

## Background: Why Allocation Matters for REDACTED

REDACTED is **over-actuated**: 5 motors produce 4 DOF (heave via main rotor, roll/pitch/yaw via front differentials). The allocation problem is:

```
Given desired wrench w_des = [Fz, Mx, My, Mz]ᵀ,
find motor commands u = [Ω₀, Ω₁, Ω₂, Ω₃, Ω₄]ᵀ such that:
  B · f(u) ≈ w_des
subject to: u_min ≤ u ≤ u_max
```

Where B is the effectiveness matrix and f(u) maps RPM to force/torque.

### Current Implementation (B⁺ Pseudoinverse)

The deployed allocation uses the Moore-Penrose pseudoinverse B⁺:

```
dT = B⁺ · dw
```

With coefficients (mc_nn_control.cpp):
```
dT₁ = +0.8467·dM_x − 1.5625·dM_y + 0.8929·dM_z
dT₂ = +0.8467·dM_x + 1.5625·dM_y − 0.8929·dM_z
dT₃ = −0.8467·dM_x − 1.5625·dM_y − 0.8929·dM_z
dT₄ = −0.8467·dM_x + 1.5625·dM_y + 0.8929·dM_z
```

**Properties:**
- dM_x row: ±0.8467 ≈ 1/(4×0.295) — reaction torque allocation (km-based)
- dM_y row: ±1.5625 ≈ 1/(4×0.16) — z-arm thrust differential
- dM_z row: ±0.8929 ≈ 1/(4×0.28) — y-arm thrust differential
- **No saturation handling:** B⁺ produces commands that may exceed ±176.8/+250 limits → clipped downstream.

### Limitations of Pure B⁺

1. **No saturation awareness:** When one motor saturates, the remaining motors don't compensate optimally.
2. **No priority handling:** All axes treated equally; in practice, heave > yaw > pitch > roll.
3. **Asymmetric limits ignored:** Front rotors have −176.8/+250 asymmetry; B⁺ assumes symmetric bounds.
4. **No failure reconfiguration:** Loss of one motor requires manual B⁺ recomputation.

## INDI (Incremental NDI)

### Core Idea

Instead of inverting the full nonlinear model, INDI linearizes **incrementally** around the current state:

```
Δw = B(x₀) · Δu + O(Δ²)
Δu = B⁺(x₀) · Δw_des
u_new = u_old + Δu
```

**Advantages for REDACTED:**
- Naturally handles the RPM→thrust nonlinearity (f(u) = ct·u·|u|) by working in increments.
- Sensor-based: uses measured angular acceleration feedback instead of model prediction.
- Robust to model uncertainty (the increment cancels steady-state errors).

### INDI for Reversible Motors

For bidirectional front rotors with f(u) = ct·u·|u|:

```
∂f/∂u = 2·ct·|u|    (Jacobian depends on current RPM)
ΔT_i = 2·ct·|u_i|·Δu_i
```

The incremental effectiveness matrix varies with operating point. At hover (fronts near zero): ∂f/∂u ≈ 0 → **singularity**. This is exactly the regime where REDACTED has authority problems (F266: fronts near-centered at liftoff).

**Mitigation:** Add a minimum-gain floor or switch to direct thrust allocation near zero RPM.

## QP-Based Allocation

### Formulation

```
minimize   ‖B·u − w_des‖² + λ·‖u − u_pref‖²
subject to u_min ≤ u ≤ u_max
           C·u ≤ d    (optional: rate limits, priority constraints)
```

**Advantages over B⁺:**
1. **Saturation-aware:** Constraints are explicit; solver redistributes when one motor saturates.
2. **Asymmetric bounds:** u_min = [0, −176.8, −176.8, −176.8, −176.8], u_max = [40, 250, 250, 250, 250].
3. **Priority handling:** Weight matrix W in ‖W(B·u − w_des)‖² encodes axis priorities.
4. **Failure reconfiguration:** Remove failed motor's column from B, re-solve.
5. **Rate limiting:** Add Δu constraints for motor slew rates.

### QP Solver Options

| Solver | Speed | Embedded? | License |
|--------|-------|-----------|---------|
| OSQP | ~1 μs (5 motors) | ✅ | Apache 2.0 |
| qpOASES | ~5 μs | ✅ | LGPL |
| CVXGEN | ~10 μs | ✅ | Commercial-free for academic |
| SciPy (desktop only) | ~1 ms | ❌ | BSD |

For PX4 embedded deployment: **OSQP** is the recommended choice (C codegen, no malloc, deterministic timing).

## Motor Failure Reconfiguration

### Single Front Rotor Loss

If R1 fails (CCW, lower-right, y=−0.28):
- Remaining: R2 (CCW, y=+0.28), R3 (CW, y=+0.28), R4 (CW, y=−0.28)
- Yaw authority: y-arm differential with 3 rotors = 0.28 × (T₂ + T₃ − T₄) max
- Max yaw: 0.28 × (159 + 159 + 79.5) = 111.5 N·m (vs 133.4 with 4 rotors)
- **Margin drops from 2.47× to 2.06×** (still >1.2 gate threshold)

### Main Rotor Loss

Main rotor failure → autorotation (already designed per concept.txt §4). No allocation change needed; front rotors continue providing attitude control during descent.

## Application to REDACTED

### Immediate Value (no code change)
1. **Verify B⁺ coefficients analytically** using the QP formulation as ground truth.
2. **Check asymmetric saturation:** run QP with actual bounds and compare to B⁺ output at extreme demands.
3. **Document failure margins:** compute post-failure authority for each single-motor loss case.

### Future Architecture Upgrade — **REJECTED FOR DEPLOYMENT (AGENTS.md)**
> Per AGENTS.md §LQR AUTHORITY (iter176: LQR always-on, FULL 1:1 authority,
> LQR_MAX_CORR=250) and the "NO classical controllers in the Powered-Mode NN
> path except the LQR safety layer" + "NO mixer matrix" rules (ADR-010/ADR-019,
> B⁺-parity contract), items 1-2 below MUST NOT be implemented:
> 1. ~~Replace B⁺ with OSQP-based QP allocator in mc_nn_control.cpp~~ — would
>    break the env↔C++ B⁺ parity contract (test_lqr_parity B_pinv identity) and
>    the AGENTS.md allocation spec.
> 2. ~~Add INDI inner loop for disturbance rejection (replaces or augments
>    LQR)~~ — classical controller in the Powered-Mode NN path is FORBIDDEN;
>    the sanctioned alternative is improving the LQR model via system
>    identification (F31, `system-identification` skill).
> 3. Real-time failure detection + B-matrix reconfiguration is a DESIGN-LEVEL
>    change → requires the AGENTS.md design-change review + ADR before any
>    implementation.
> **The ANALYSIS value (B⁺ verification, asymmetric-saturation insight,
> failure margins) above stands; the ACTIONS are rejected.**

## Cross-references
- `px4-control-allocator` — PX4 standard allocation pipeline
- `lqr-cpp-implementation` — Current LQR implementation
- `rotorcraft-lqr-design` — LQR gain design methodology
- `REDACTED-parity-table` — B⁺ coefficient verification
- `dep-distributed-electric-propulsion` — DEP redundancy analysis
- AGENTS.md §LQR Authority Spec — Current allocation architecture
- FLAWS F73 (FL-L105) — yaw_du sign inversion (B⁺ dM_z allocation history)

## Primary sources
- Smeur, E.J.J. "Incremental Nonlinear Dynamic Inversion Based Control Laws for Small Unmanned Aircraft." PhD thesis, TU Delft, 2017. https://repository.tudelft.nl/
- Bodson, M.A. "Control Allocation." Wiley, 2003. Excerpt via NASA NTRS.
- Durham, W.C. "Constrained Control Allocation." J. Guidance, Control, and Dynamics, 1993.
- Harkegård, O. "Efficient Active Set Algorithms for Solving Constrained Least Squares Problems in Aircraft Control Allocation." CDC 2002.
- OSQP solver: https://osqp.org/ (Apache 2.0, C codegen for embedded)
