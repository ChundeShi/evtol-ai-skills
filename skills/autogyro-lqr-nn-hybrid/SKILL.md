---
name: "autogyro-lqr-nn-hybrid"
description: "Reference for LQR+NN hybrid flight control architecture for autogyros. Invoke when designing control architecture, evaluating pure-NN vs hybrid, or facing NN-only instability on autogyro/gyroplane."
---

# Autogyro LQR+NN Hybrid Control Reference

Distilled reference for autogyro/gyroplane flight controller architecture decisions. Source: external `autogyro.md` (LQR vs NN comparison for rotor/autogyro flight control).

## Core Recommendation (CRITICAL)

> **For real hardware flight: avoid pure-NN controller. Use LQR baseline + NN compensation.**

This is the **single most important takeaway**. Pattern B (hybrid) is "highly recommended for real flight" because:
- LQR gives baseline stable control with formal stability guarantees
- NN only adds a correction term for nonlinearity (autorotation transition, aerodynamic coupling)
- If NN misbehaves, LQR still maintains basic stability (graceful degradation)

## Three Control Patterns

### Pattern A: Pure NN (end-to-end) — NOT RECOMMENDED for flight
- Input: state error → Output: direct actuator commands
- Trained via RL or supervised imitation from LQR
- ❌ No formal stability guarantee
- ❌ Needs large training dataset
- ❌ Risk of out-of-distribution crash
- ❌ Performance degrades outside training distribution

### Pattern B: LQR + NN Compensation (Hybrid) — RECOMMENDED
```
u_total = u_lqr + u_nn(x)
```
- LQR keeps safety baseline
- NN only adds correction term (residual for model error, nonlinearity, autorotation effects)
- If NN misbehaves, LQR still maintains basic stability
- ✅ Adapts to nonlinear effects (autogyro transition between powered/autorotation flight)
- ✅ Formal stability baseline from LQR

### Pattern C: Pure LQR (model-based)
- Requires linearized state-space: `dx = Ax + Bu`
- Cost: `J = ∫(x'Qx + u'Ru)dt`, optimal gain `K` via algebraic Riccati
- ✅ Stable for linear model, easy Q/R tuning, no training data
- ❌ Performance degrades far from linearization point (large angles, aerodynamic nonlinearity, autorotation mode)

## State Vector (6-state attitude)

`x = [φ, φ̇, θ, θ̇, ψ, ψ̇]ᵀ` — roll, roll rate, pitch, pitch rate, yaw, yaw rate

Control output `u`: rotor actuator commands (normalized thrust/torque).

## REDACTED Compliance Note

Per `AGENTS.md`, REDACTED mandates **100% NN Control** with LQR permitted only as a **low-authority safety layer** (concept.txt §8.5):
- LQR activates only at tilt > 35° or NN confidence < 0.5
- Weighted blending: `motor_cmd = 0.85 * nn_output + 0.15 * lqr_output`
- LQR does NOT bypass the NN

**Tension with autogyro.md recommendation**: autogyro.md recommends LQR as the **baseline** (primary) with NN as compensation. REDACTED inverts this — NN is primary, LQR is fallback. This is a deliberate architectural choice documented in `docs/team/DECISIONS.md` and `AGENTS.md`. The autogyro.md pattern becomes relevant when:
1. The pure-NN approach repeatedly fails to stabilize (current state — flipping forward)
2. Considering architecture redesign (would require team consensus per AGENTS.md)
3. Designing the LQR safety layer — the LQR baseline pattern informs how to design a meaningful fallback

## Practical Notes for Autogyro/Tilt-Rotor

1. **LQR plant matrices A, B must be linearized around specific flight point** (hover/cruise/autorotation). Performance drops outside this operating point → gain scheduling needed.
2. **NN can learn residuals** between real plant and linear LQR model.
3. **Always add saturation limits** on control output.
4. **Hardware deployment**: quantize NN; safety fallback = disable NN compensation, revert to pure LQR when anomaly detected.

## When This Skill Matters for REDACTED

Invoke this skill when:
- Diagnosing repeated NN-only instability (e.g., flipping forward, yaw runaway)
- Designing the LQR safety layer (concept.txt §8.5) — informs baseline LQR design
- Evaluating whether architecture should pivot to LQR-primary (requires team consensus)
- Comparing control strategies for autorotation transition
- Reading `rl/lqr_k_matrix.json` or designing gain scheduling

## Pseudocode Reference

```python
# Hybrid LQR + NN compensation
def hybrid_lqr_nn_control(state, state_err):
    u_lqr = lqr_control(state)              # baseline (from K matrix)
    u_nn_compensate = nn_compensator(state_err)  # residual correction
    u_total = u_lqr + u_nn_compensate
    return np.clip(u_total, -1.0, 1.0)      # actuator saturation
```

```python
# LQR gain computation
import control as ct
Q = np.diag([10, 1.0, 10, 1.0, 2, 0.5])   # penalize angle > rate
R = np.diag([0.1, 0.1, 0.1, 0.1])          # penalize control effort
K, S, E = ct.lqr(A, B, Q, R)
# u = -K @ x
```

## Reference

- Source: `~/Downloads/autogyro.md` (external reference document)
- REDACTED architecture: `docs/concept.txt` §2.1, §8.1, §8.5
- REDACTED LQR design: `skills/rotorcraft-lqr-design/SKILL.md`, `rl/lqr_k_matrix.json`
- Architecture decisions: `docs/team/DECISIONS.md`
