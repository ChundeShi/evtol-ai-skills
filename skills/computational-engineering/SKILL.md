---
name: computational-engineering
description: >
  Optimization-driven sizing/co-design for REDACTED ("compute, don't assign",
  PicoGK/LEAP-71-inspired, parameter-level). Use when a physical parameter must
  be FOUND, not guessed: rotor placement (y_arm), ct/km, teeter constants,
  thrust limits, authority margins. Composes with loop-engineering (campaign =
  loop) and graph-engineering (scopes bounds + blast radius). Source 2 of the
  two-source sizing rule. NOT for flight-control/physics/RL bugs, NOT for
  topology changes, NOT for do-not-touch items.
---

# Computational Engineering (parameter-level co-design)

## When to use
- A sizing decision needs an optimized value (not a manual guess).
- A parameter is coupled and manual iteration has stalled (≥3 tries).

## When NOT to use
- Topology changes (rotor count, control surfaces) → RED, needs team decision.
- One-off logic bugs → loop-engineering.
- Anything on the do-not-touch list.

## Optimizer selection (cheapest that fits)
| Problem shape | Optimizer | Tool |
|---|---|---|
| 1-D monotone-ish | golden-section / finite-diff | pure python |
| ≤5-D smooth | autograd through physics | PyTorch (in venv) |
| noisy / black-box | Bayesian | BoTorch / Optuna |
| conflicting objectives | Pareto | pymoo NSGA-II |

## Procedure (one Loop per campaign)
1. GRAPH: bounds, constraints, blast radius. Load Source-1 regulatory bounds
   from skills/REDACTED-china-certification/SKILL.md and encode as INVIOLABLE.
2. OBJECTIVE: proxy metric from an existing probe + constraint penalties.
3. MAKER: run optimizer (detached if >30 min; foreground otherwise).
4. CHECKER tier-1 (proxy): converged? constraints satisfied?
5. CHECKER tier-2 (faithful, MANDATORY): inject optimized params, run the real
   verifier (verify_teacher_pp3.py / SITL). Goodhart rule: proxy never overrides
   a Source-1 regulatory bound.
6. REFLECT + journal (computational_campaign schema in loop-state JSON).

## Guardrails
- Parity: env ×400 vs C++ ×250 MUST be reconciled before deploying any
  optimized authority value to SITL.
- One objective per campaign (the "one variable" rule).
- Foreground budget ≤40 min; longer runs detached with the poll pattern.
- REDACTED_params.py is editable (injection point); vehicle_params.yaml is not.

## Cross-references
- AGENTS.md: SIZING SOURCES (two-source rule)
- skills/REDACTED-china-certification/: Source 1 — regulatory hard bounds
- Pilot: rl/scripts/optimization/optimize_y_arm.py
