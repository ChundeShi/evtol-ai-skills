---
name: "ground-resonance-stability"
description: >
  Ground resonance theory for rotorcraft on elastic landing gear, from
  NACA TR 3353 (Coleman & Feingold), Mil-H-8501A, and related reports. Use
  when (a) diagnosing F212 grounded-yaw singularity or F237 Ω≈16-19 pitch
  impulse as potential ground resonance variants, (b) analyzing rotor-body
  coupling stability via the Coleman diagram, (c) sizing landing gear
  stiffness/damping to avoid resonance, or (d) evaluating teeter/hinge
  parameters against known instability boundaries. Complements
  REDACTED-ground-dyn (friction/contact) and naca-autogyro-jump-takeoff
  (jump takeoff physics). NOT for airborne dynamics or RL training.
---

# Ground Resonance Stability Analysis

## When to use
- Diagnosing F212 grounded-yaw divergence as a ground resonance variant.
- Analyzing F237 Ω≈16-19 pitch impulse through the Coleman stability diagram.
- Sizing teeter spring/damping to avoid rotor-body coupling instabilities.
- Evaluating whether bullet_featherstone solver artifacts are masking real physical instabilities.
- Designing landing gear stiffness/damping for the full-scale prototype.

## When NOT to use
- Airborne flight dynamics (use `rotorcraft-aero-effects`).
- Wheel friction tuning (use `REDACTED-ground-dyn`).
- RL training or NN architecture.

## What is Ground Resonance?

Ground resonance is a **self-excited oscillation** that occurs when a rotorcraft is on the ground and the rotor's in-plane (lead-lag) motion couples with the fuselage's lateral/yaw motion through the landing gear elasticity. The energy source is the rotor's rotation; the instability grows exponentially until structural failure or liftoff.

**Classical mechanism (Coleman & Feingold, NACA TR 3353):**
1. Rotor blades have lead-lag freedom (hinged or elastomeric).
2. Fuselage has lateral/yaw compliance through landing gear.
3. At certain rotor speeds, the regressive lead-lag mode frequency coincides with the fuselage body mode frequency → **coalescence instability**.
4. Damping in either the lead-lag damper or the landing gear can stabilize; insufficient damping → divergence.

## Coleman Diagram

The Coleman diagram plots modal frequencies vs rotor speed Ω:

```
Frequency (rad/s)
    │
    │  ╱ blade progressive (Ω + ω_β)
    │ ╱
    │╱─────────────────── body yaw mode (ω_yaw)
    │╲
    │ ╲ blade regressive (Ω − ω_β)
    │  ╲
    └──────────────────── Rotor Speed Ω (rad/s)
```

**Instability occurs where the regressive blade mode crosses the body mode.** The crossing region is unstable unless sufficient damping exists in both modes.

### Application to REDACTED

REDACTED does NOT have classical lead-lag hinges. However, the **teeter/gimbal** provides a similar degree of freedom:

| Classical helicopter | REDACTED equivalent |
|---------------------|-------------------|
| Lead-lag hinge | Teeter X/Y gimbal (spring-centered, k=10000, d=1540) |
| Lead-lag damper | Teeter damping (1540 N·m·s/rad) |
| Fuselage lateral mode | Body yaw on wheel contact (stiffness from mu2×N×arm) |
| Fuselage yaw mode | Body yaw DOF (Izz_body ≈ 113.9 kg·m²) |

**Teeter natural frequency:** ω_n = √(k/I_flap) = √(10000/120.6) = 9.1 rad/s

**Body yaw frequency on wheels:** ω_yaw ≈ √(mu2·N·arm / Izz_body) — depends on contact stiffness.

**Potential resonance crossings:**
- Regressive teeter: Ω − ω_n = 0 → Ω = 9.1 rad/s (low speed, below F212 trigger at Ω≈5)
- Progressive teeter: Ω + ω_n = body mode → possible at higher Ω

### F212 Connection

F212 triggers at Ω≈5 rad/s (FLAWS FL-L2006–L2008), which is **below** the teeter natural frequency (9.1 rad/s). This suggests F212 is NOT classical ground resonance but may be a **solver-artifact variant**:

- Bullet_featherstone's velocity-motor constraint creates an artificial stiffness at low Ω.
- The grounded front yaw differential ([+,−,−,+]) excites a constraint mode that the solver cannot resolve.
- Increasing solver iterations (50→200) made it WORSE (FL-L2141–L2145), consistent with converging onto an unstable constraint state rather than a physical instability.

**However**, the F237 pitch impulse at Ω≈16-19 (FL-L2466–L2471) IS near the teeter resonance band:
- Ω = 17 rad/s, ω_n = 9.1 rad/s → Ω/ω_n ≈ 1.9 (near 2:1 subharmonic)
- NACA-TN-2685 identifies 2:1 rotor-flap ratio as an instability boundary.
- This may be a **parametric resonance** (distinct from classical ground resonance) excited by the periodic teeter forcing at 2Ω.

## Stability Criteria

### Coleman's Necessary Condition

Ground resonance requires:
1. A regressive in-plane mode exists (frequency < Ω).
2. The regressive mode frequency intersects a body mode frequency.
3. Combined damping is insufficient to stabilize the coalescence.

### Damping Requirements

For stability at the crossing:

```
ζ_lag · ζ_body > (coupling_coefficient)² / (4 · ω_lag · ω_body)
```

Where ζ_lag is the lead-lag (or teeter) damping ratio and ζ_body is the body-mode damping ratio.

**REDACTED teeter damping:** ζ = d/(2√(kI)) = 1540/(2√(10000×120.6)) = 0.70 → well-damped for the teeter mode alone. But the **body yaw damping on wheels** depends on mu2 and contact dynamics, which are poorly characterized.

## Diagnostic Checklist

When suspecting ground resonance in SITL:

| Check | Method | Expected if GR |
|-------|--------|---------------|
| Frequency match | FFT of body yaw rate during divergence | Peak at regressive teeter freq (Ω − ω_n) |
| Growth rate | Log-decrement of yaw amplitude | Exponential growth (not linear) |
| Ω dependence | Vary pre-spin target | Instability only in specific Ω band |
| Damping sensitivity | Increase teeter damping 2× | Growth rate decreases or instability vanishes |
| Gear stiffness sensitivity | Vary mu2 or wheel kp | Crossing frequency shifts |
| Solver iteration sensitivity | Increase iterations | Physical instability unchanged; solver artifact worsens |

**Key discriminator:** If increasing solver iterations makes the divergence WORSE (as in F217, FL-L2141), it is likely a **solver artifact**, not physical ground resonance. Physical instabilities are solver-convergent.

## Mitigation Strategies

| Strategy | Applicability to REDACTED | Effort |
|----------|--------------------------|--------|
| Increase teeter damping | ✅ Already ζ=0.70; further increase possible | Low |
| Add lead-lag damper | ❌ No lead-lag hinge; teeter serves this role | N/A |
| Stiffen landing gear | ⚠️ mu2=1.8 already high; further increase binds taxi | Medium |
| Shift operating Ω away from crossing | ✅ GS ramp rate adjustment (F236 showed non-monotonic) | Low |
| Active yaw damping while grounded | ✅ K=1000 yaw-hold (F226, FL-L2247) | Done |
| Eliminate grounded yaw differential | ✅ F221b workaround (FL-L2222–L2227) | Done |
| Fix solver (bullet_featherstone) | ⚠️ Shared infra; ADR-056 moved to 100-iter | High |

## Cross-references
- `REDACTED-ground-dyn` — Wheel friction and contact parameters
- `naca-autogyro-jump-takeoff` — Jump takeoff physics (2:1 resonance connection)
- `autogyro-rotor-aero` — Teeter/flap dynamics
- `REDACTED-aero` — Project aero parameters (teeter k=10000, d=1540)
- FLAWS F212 addendum-2 (FL-L1990–L2028) — Solver velocity-motor path
- FLAWS F217 (FL-L2135–L2145) — 200-iteration solver WORSE
- FLAWS F234-F237 (FL-L2452–L2475) — Spin-up arc characterization
- FLAWS F221b/F222 (FL-L2214–L2251) — Grounded yaw-zero workaround

## Primary sources
- Coleman, R.P. & Feingold, A.M. "Theory of Self-Excited Helicopter-Body Oscillations (Ground Resonance)." NACA TR 3353, 1957. https://ntrs.nasa.gov/citations/19930085498
- Mil-H-8501A "Ground Resonance Testing of Helicopters." US DoD, 1965.
- Bousman, W.G. "An Examination of the Mechanisms of Ground Resonance." NASA TM-84283, 1982. https://ntrs.nasa.gov/citations/19830004498
- Wachspress, D.A. et al. "Ground Resonance Analysis Using a Coupled Rotor-Fuselage Model." J. American Helicopter Society, 1986.
- Leishman, J.G. "Principles of Helicopter Aerodynamics" Ch.8 (ground resonance): Cambridge University Press.
