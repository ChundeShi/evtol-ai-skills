---
name: drl-safety-verification
description: Formal verification and safety assurance for DRL aerospace controllers — neural Lyapunov certificates, k-induction, reachability analysis. Invoke when designing safety layers, tilt limiter, OOD detection, or planning certification path for REDACTED.
trigger: editing mc_nn_control.cpp safety layers, tilt limiter, OOD detection, rate-unsafe, failsafe design, certification planning
priority: low
---

# DRL Safety Verification for Aerospace

## Context
REDACTED is a **manned aircraft** (MTOM=216 kg, 1-seater). DRL controllers are inherently opaque — no formal guarantee that the NN won't produce dangerous commands in unseen states. Current safety layers (tilt limiter, OOD detection, rate-unsafe) are **ad-hoc heuristics** with no formal verification. This skill documents the path to certification-grade safety.

## Reference: Safe and Reliable Training of Learning-Based Aerospace Controllers
**Paper**: Mandal et al., "Safe and Reliable Training of Learning-Based Aerospace Controllers", arXiv:2407.07088
**Authors**: Stanford, AFRL, MIT — major aerospace DRL verification effort

### Key Techniques

#### 1. k-Induction for Liveness Verification
Proves that a property holds for all reachable states:
- **Base case**: verify property holds for first k steps
- **Inductive step**: if property holds for steps n..n+k-1, it holds for step n+k
- Applied to DRL controllers: prove the NN never commands actions that violate safety constraints

**REDACTED application**: Prove that for any valid observation (within training distribution), the NN never commands:
- Rotor0 > 40 rad/s (structural limit)
- Tilt > 45° (crash risk)
- Simultaneous main rotor + front rotor saturation (loss of control authority)

#### 2. Neural Lyapunov Barrier Certificates
A Lyapunov function V(x) that proves stability + a barrier function B(x) that proves safety:
- **Lyapunov**: V(x) > 0 and V̇(x) < 0 → system converges to equilibrium
- **Barrier**: B(x) ≥ 0 for all safe states, B(x) < 0 for unsafe states → system never enters unsafe region
- **Neural**: learn V and B as neural networks, then verify them formally

**REDACTED application**: 
- Lyapunov certificate for hover stability (proves NN-controlled hover converges)
- Barrier certificate for tilt limits (proves NN never exceeds 25° soft limit)
- Combined: prove both stability AND safety simultaneously

#### 3. Reachability-Based Approaches
Compute the set of all reachable states from a given initial condition:
- Forward reachability: "What states can the system reach?"
- Backward reachability: "From what states can the system reach a target?"
- Used to verify no reachable state violates safety constraints

**REDACTED application**: Compute reachable set from hover equilibrium — verify no reachable state has tilt > 45° or altitude < 0.

### Design-for-Verification Approach
The paper advocates designing the controller AND the verification together:
1. Train NN controller with safety constraints embedded in reward
2. Train Lyapunov/Barrier certificates alongside the controller
3. Verify certificates formally (SMT solver or k-induction)
4. If verification fails, add constraints and retrain

**This is the opposite of REDACTED's current approach** — we add safety layers (tilt limiter, OOD) as post-hoc patches. The design-for-verification approach would embed safety in the training objective from P1.

## Current REDACTED Safety Layers vs. Formal Verification

| Layer | Current (Ad-hoc) | Formal (Target) |
|-------|-------------------|-----------------|
| Tilt limiter | SOFT=25°, HARD=45°, K_TILT=1.0 | Barrier certificate B(x) ≥ 0 for tilt < 25° |
| OOD detection | 5/19 saturated → 0.2 auth | Reachability analysis: is obs in training distribution? |
| Rate-unsafe | 30 rad/s threshold, 3s grace | Lyapunov certificate: prove angular rates bounded |
| Auto-rotation failsafe | cmd < 0.5 → freewheel | Verified: for any NN output, rotor0 enters autorotation safely |
| Ground-idle | {0,0,0,0,0} when disarmed | Verified: no torque during pre-arm free-fall |

## Certification Path (Long-Term)

### Tier 5: Formal Verification (post-P9)
1. Train Lyapunov barrier certificate alongside P9 policy
2. Verify with k-induction that tilt never exceeds 45° for any valid observation
3. Verify that autorotation entry is safe for any NN output in [0,1]⁵
4. Document verification results for regulatory review

### Tier 6: Sim-to-Real Transfer Verification
1. Domain randomization in training (mass ±10%, inertia ±10%, ct ±5%)
2. Verify barrier certificate holds across randomized parameters
3. Hardware-in-the-loop testing with real sensor noise
4. Flight test with safety pilot override

### Tier 7: Certification Documentation
1. DO-178C (software) / DO-254 (hardware) compliance evidence
2. Neural network verification report (k-induction results)
3. Safety assessment (FHA, FTA, FMEA)
4. Operational safety case

## Resource Links
- Mandal et al., arXiv:2407.07088: https://arxiv.org/abs/2407.07088
- k-induction for NN verification: Dutta et al., "Output Range Analysis for Deep Neural Networks", 2018
- Neural Lyapunov: Chang et al., "Neural Lyapunov Control", NeurIPS 2019
- Neural Barrier: Qin et al., "Neural Barrier Certificate for Safe Control", 2022
- DO-178C: RTCA SC-205, "Software Considerations in Airborne Systems and Equipment"