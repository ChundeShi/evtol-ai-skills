---
name: "easa-ai-ml-conops"
description: >
  EASA AI/ML Concept of Operations (2023) and W-shaped ML assurance lifecycle
  for flight-critical neural network controllers. Use when (a) planning NN
  certification evidence, (b) defining training-data requirements, (c) assessing
  OOD detection / runtime monitoring compliance, (d) mapping REDACTED's NN to
  EASA ML assurance levels, or (e) designing verification/validation strategy
  for learned controllers. Complements certification-gating (stage-gate flow)
  and easa-scvtol-certification (airworthiness spec). NOT for RL hyperparameter
  tuning or physics modeling.
---

# EASA AI/ML Concept of Operations for Flight-Critical NN

## When to use
- Planning certification evidence for REDACTED's NN controller.
- Defining training data quality/completeness requirements.
- Designing OOD detection and runtime monitoring per EASA guidance.
- Mapping NN development lifecycle to EASA W-shaped assurance.
- Assessing whether a specific NN defect (e.g., F273 activation mismatch) constitutes a safety-relevant ML failure mode.

## When NOT to use
- RL hyperparameter tuning, reward shaping, curriculum design.
- Physics modeling, SDF parameter changes.
- SITL debugging (use loop-engineering).

## EASA W-Shaped ML Assurance Lifecycle

The W-shape defines two parallel tracks that must converge:

```
Track A (System Engineering)     Track B (ML Engineering)
─────────────────────────        ─────────────────────────
Requirements Definition    ←→    Data Requirements
System Design              ←→    Data Collection & Curation
Integration & Verification ←→    Model Training & Verification
Validation                 ←→    Model Validation
Operation & Monitoring     ←→    Continuous Monitoring
```

**Key principle:** ML-specific activities (right track) must be traceable to system-level safety requirements (left track). Every ML artifact has a corresponding system-level justification.

## ML Assurance Levels (EASA ConOps Table 1)

| Level | Applicability | Evidence Required |
|-------|--------------|-------------------|
| **ML-A** | Safety-critical function, no independent backup | Full W-shape; formal verification; exhaustive testing |
| **ML-B** | Safety-critical with independent backup | W-shape with sampling-based verification |
| **ML-C** | Non-safety-critical advisory | Simplified assurance; functional testing |

**REDACTED mapping:**
- NN in Powered-Mode (§8.4): **ML-B** (PID backup exists per §8.4.2 heterogeneous redundancy).
- NN in Auto-Mode (hot standby): **ML-C** (advisory/observer role).
- LQR safety layer: Not ML (classical optimal control, standard DO-178C path).

## Training Data Requirements (EASA ConOps §5.3)

| Requirement | Description | REDACTED Status |
|-------------|-------------|----------------|
| **Representativeness** | Training data covers the Operational Design Domain (ODD) | ⚠️ Partial — env lacks parasitic drag, ground effect, translational lift (rotorcraft-aero-effects checklist) |
| **Completeness** | All failure modes and edge cases represented | ❌ Gap — F212 grounded-yaw singularity not in training distribution |
| **Quality** | Labels are correct, consistent, traceable | ⚠️ F273 proved deployed header had wrong activation → labels were correct but deployment corrupted them |
| **Independence** | Training and test data are independent | ✅ DAgger uses fresh env per episode (F167/F168) |
| **Bias detection** | Systematic biases identified and mitigated | ❌ Not assessed |

## OOD Detection & Runtime Monitoring (EASA ConOps §6.2)

Required for ML-B:
1. **Input monitoring:** detect observations outside training distribution.
2. **Output monitoring:** detect anomalous commands (rate limits, plausibility checks).
3. **Performance monitoring:** detect degradation vs expected behavior.
4. **Fallback activation:** switch to backup controller when OOD detected.

**REDACTED implementation status:**
- Input monitoring: P0-2 OOD guard (armed + throttle=0 + !traj_en → zero outputs). Partial.
- Output monitoring: P3 safety layers (tilt envelope, rate limiters, GS gate). Implemented.
- Performance monitoring: ❌ Not implemented (no real-time NN output quality metric).
- Fallback: §8.4 bumpless handoff to PID (<0.1s). Implemented.

## Verification & Validation Strategy

| V&V Activity | EASA Requirement | REDACTED Equivalent |
|-------------|-----------------|-------------------|
| Unit testing | Component-level correctness | Parity suites (8/8), self-check mutation |
| Integration testing | Interface correctness | test_action_pipeline_parity (needs tautology fix) |
| System testing | End-to-end behavior | SITL gate campaigns (G0-G3) |
| Robustness testing | Adversarial/perturbation | Domain randomization (±10% mass/inertia) |
| Coverage analysis | ODD completeness | Windowed DAgger collection (F167) |
| Human factors | Pilot interaction | RC integration verified |

## Known ML-Specific Failure Modes (from project history)

| Failure Mode | Example | Mitigation |
|-------------|---------|-----------|
| Activation mismatch | F273: tanh trained, linear deployed | `--self-check` mutation on parity tests |
| Distribution shift | F270: env PP2 vertical ≠ deploy | 4th-layer mirror (F271) |
| Catastrophic forgetting | F36h1: takeoff training erased taxi | Phase-aware eval cap (F171) |
| Reward hacking | F52: "cut rotor + spin on ground" | Aggregate setpoint-deviation (AGENTS.md §2.0.1) |
| Tautological verification | F273: `x == x` parity test | Static-analysis rewrite + mutation self-check |

## Cross-references
- `certification-gating` — Stage-gate evaluator (REDACTED-native)
- `easa-scvtol-certification` — Airworthiness specification
- `REDACTED-nn-protective-layers` — P3 safety layers implementation
- `swift-obs-design` — Observation space design
- AGENTS.md §2.0.1 — NN control algorithm (aggregate setpoint-deviation)
- AGENTS.md §8.4 — Hybrid Control Architecture

## Primary sources
- EASA AI/ML Concept of Operations (2023): https://www.easa.europa.eu/en/document-library/general-publications/ai-ml-concept-operations
- EASA SC-VTOL Issue 2 AMC/GM (AI/ML annex): https://www.easa.europa.eu/en/document-library/certification-specifications/sc-vtol
- RTCA DO-333 (Formal Methods supplement to DO-178C): applicable to ML verification
- FAA AC 20-193 (eVTOL airworthiness, ML considerations): https://www.faa.gov/regulations_policies/advisory_circulars
