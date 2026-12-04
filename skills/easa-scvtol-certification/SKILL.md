---
name: "easa-scvtol-certification"
description: >
  EASA SC-VTOL Issue 2 (2023) certification specification for eVTOL and
  powered-lift aircraft. Use when (a) evaluating REDACTED against international
  eVTOL airworthiness standards beyond CCAR, (b) determining Enhanced vs Basic
  category requirements, (c) assessing redundancy/failure-condition compliance
  for manned flight, or (d) mapping NN controller to SC-VTOL MOC software
  assurance levels. Complements REDACTED-china-certification (Source 1 for
  Chinese jurisdiction). NOT for RL training, physics modeling, or SITL bugs.
---

# EASA SC-VTOL Certification Specification

## When to use
- Evaluating REDACTED against international eVTOL airworthiness standards.
- Determining whether REDACTED falls under Basic or Enhanced category.
- Assessing failure-condition classification (Catastrophic/Hazardous/Major).
- Mapping NN flight-critical controller to software assurance (EASA AI/ML ConOps).
- Planning certification evidence for commercial/passenger operations.

## When NOT to use
- Chinese domestic ultralight operations (use `REDACTED-china-certification`).
- Flight control tuning, physics modeling, RL training.
- SITL/Gazebo debugging.

## SC-VTOL Category Classification

| Category | Applicability | Key Requirements |
|----------|--------------|------------------|
| **Basic** | Non-commercial, ≤2 seats, VFR day only | Single-point-of-failure tolerance NOT required; simplified MOC |
| **Enhanced** | Commercial OR IFR OR night OR >2 seats | No single catastrophic failure mode; redundant propulsion + control; DAL-A/B software |

**REDACTED assessment:** MTOM REDACTED25 kg, 1 seat, electric/hybrid powertrain, NN flight-critical control. Currently targeting CCAR-91 ultralight exemption (Path 1). If pursuing commercial or international operations → **Enhanced category applies**.

## Failure Condition Classification (SC-VTOL.2510)

| Severity | Probability | Example for REDACTED |
|----------|------------|---------------------|
| Catastrophic | Extremely Improbable (<10⁻⁹/FH) | Loss of all lift in cruise; uncontrolled descent |
| Hazardous | Extremely Remote (<10⁻⁷/FH) | Single motor failure with degraded but safe landing |
| Major | Remote (<10⁻⁵/FH) | Reduced performance envelope; increased pilot workload |
| Minor | Probable | Nuisance warning; minor handling degradation |

## Propulsion Redundancy (SC-VTOL.2600)

For Enhanced category:
- **No single failure** shall result in loss of controlled flight.
- Distributed Electric Propulsion (DEP) architectures must demonstrate continued safe flight after any single motor/ESC/battery pack failure.
- REDACTED's 5-rotor layout: main rotor = single point of lift → **requires autorotation fallback demonstration** (already designed per concept.txt §4).
- Front rotors (4×): loss of one front rotor → B⁺ reallocation possible if remaining 3 can provide sufficient yaw authority (check: 3×159N×0.28m = 133.5 N·m vs 133.4 N·m cap → marginal).

## Software Assurance (SC-VTOL.2510 + AMC)

NN controller classification:
- If NN is **flight-critical** (directly commands motors, no independent backup) → DAL-A equivalent.
- If NN has **independent backup** (§8.4 Auto-Mode PID) → DAL-B for NN, DAL-C for backup.
- REDACTED's §8.4 Hybrid Architecture maps to: NN = primary (DAL-B), PID = backup (DAL-C), bumpless handoff <0.1s.

## Means of Compliance (MOC) Summary

| MOC | Description | REDACTED Status |
|-----|-------------|----------------|
| MOC-1 | Design review | In progress (concept.txt, AGENTS.md) |
| MOC-2 | Calculation/analysis | Partial (Gate-0 authority budget) |
| MOC-3 | Safety assessment | Not started (FTA/FMEA pending) |
| MOC-4 | Laboratory tests | Not started |
| MOC-5 | Ground tests | Not started |
| MOC-6 | Flight tests | Not started (G2 pending) |
| MOC-7 | Equipment qualification | Not applicable (COTS) |
| MOC-8 | Manufacturing process | Not started |

## Cross-references
- `REDACTED-china-certification` — Source 1 for Chinese jurisdiction (CCAR-91/21/27)
- `certification-gating` — Stage-gate evaluator (REDACTED-native implementation)
- `easa-ai-ml-conops` — AI/ML-specific assurance lifecycle
- `dep-distributed-electric-propulsion` — DEP redundancy analysis
- AGENTS.md §8.4 — Hybrid Control Architecture (NN-primary / PID-backup)
- docs/certification/MANNED_RL_CHECKLIST.md — Binding Go/No-Go sequence

## Primary sources
- EASA SC-VTOL Issue 2 (2023): https://www.easa.europa.eu/en/document-library/certification-specifications/sc-vtol
- EASA AMC/GM to SC-VTOL: https://www.easa.europa.eu/en/document-library/acceptable-means-compliance-and-guidance-material
- EASA Special Condition VTOL (precursor): https://www.easa.europa.eu/en/document-library/special-conditions
- FAA AC 20-193 (eVTOL airworthiness, harmonization reference): https://www.faa.gov/regulations_policies/advisory_circulars
