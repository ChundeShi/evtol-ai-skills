---
name: "mpc-wbc-nn-hybrid-control"
description: "Three-paradigm control stack (MPC strategist + WBC coordinator + DRL instinct) from fighting robots. Invoke when re-evaluating REDACTED's NN-only architecture, designing hybrid control, or going back to drawing board for control architecture."
---

# MPC + WBC + NN Hybrid Control Stack

## Source
Fighting-robot decision layer (Unitree G1, 2025-2026). Distilled from `~/Downloads/robot.txt`.

## Core Idea
Fighting robots do NOT use a single controller. They run **three paradigms in parallel**, each with a different role and timescale:

```
Perception (30-60 Hz)
        │
        ▼
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│  RL Policy       │   │  MPC             │   │  WBC             │
│  "Instinct"      │   │  "Strategist"    │   │  "Coordinator"   │
│  50-100 Hz       │──▶│  100-500 Hz      │──▶│  500-1000 Hz     │
│  Jetson/Orin NX  │   │  Real-time Linux │   │  RTOS            │
└──────────────────┘   └──────────────────┘   └──────────────────┘
                                                        │
                                                        ▼
                                        Joint-level FOC servo (20-40 kHz)
```

## The Three Paradigms

### A. DRL Policy — "The Instinct" (50-100 Hz)
- **Role**: Handles situations too complex for MPC/WBC to model analytically.
- **Input**: current state (joint angles, IMU, target).
- **Output**: joint position targets or high-level task parameters.
- **Training**: millions of episodes in Isaac Gym/MuJoCo with random external forces + domain randomization.
- **Why it exists**: Push recovery from all directions, fall-and-get-up, balance during single-leg stance — these are non-linear, contact-rich, and defy analytic modeling.

### B. MPC — "The Strategist" (100-500 Hz, horizon 500 ms)
- **Role**: Rolling-horizon optimization. Predicts future state, optimizes joint torques to minimize fall risk *while continuing the task*.
- **Cycle**: Every 2-10 ms: predict → optimize → apply first action → repeat.
- **Key property**: **MPC trades off competing objectives**. When hit mid-punch, MPC decides:
  - Abort punch + step back (large hit)
  - Lean into hit + redirect punch (small hit)
  - Use hit momentum for counter-attack (advanced)
- **Why it exists**: DRL alone is reactive; MPC adds forward planning and explicit constraint satisfaction.

### C. WBC — "The Coordinator" (500-1000 Hz, QP-based)
- **Role**: Simultaneously coordinates ALL joints (23-43 DOF) under a strict priority hierarchy.
- **Method**: Quadratic Programming (QP) solved at 1000 Hz.
- **Priority hierarchy**:
  1. Don't fall (COM over support polygon) — *hard constraint*
  2. Don't exceed joint limits — *hard constraint*
  3. Continue task (punch, dodge, block) — *soft objective*
  4. Minimize energy — *soft objective*
- **Why it exists**: When hit from the side, the response must be simultaneous (ankle roll + knee bend + hip rotate + arm swing + head counter-rotate). Sequential commands would be 100× too slow.

## Why This Beats Single-Paradigm Control

| Failure Mode | Pure NN | Pure MPC | Pure WBC | NN+MPC+WBC |
|--------------|---------|----------|----------|------------|
| Novel disturbance | ✅ generalizes | ❌ model mismatch | ❌ no prediction | ✅ NN covers, MPC plans |
| Hard constraint violation | ❌ no guarantees | ✅ explicit | ✅ QP-enforced | ✅ WBC enforces |
| Multi-objective trade-off | ⚠️ implicit | ✅ explicit | ❌ single solve | ✅ MPC sets, WBC executes |
| Contact-rich recovery | ✅ learned | ❌ can't model | ❌ no learning | ✅ NN provides |
| Real-time (1 kHz) | ❌ too slow | ⚠️ marginal | ✅ QP is fast | ✅ layered rates |

## Mapping to REDACTED — Why NN-Only Is Insufficient

REDACTED's current architecture is **NN-only**: the 5-element RPM vector is the sole output, with safety layers (P3-S1, P3-S8, P3-S12) acting as clamps. This is equivalent to a fighting robot with only the DRL layer and no MPC or WBC.

### What REDACTED is missing

| Fighting-Robot Layer | REDACTED Equivalent | Gap |
|----------------------|---------------------|-----|
| DRL instinct (50-100 Hz) | NN policy (50 Hz) | ✅ Present (but undertrained — see `rl-domain-randomization-at-scale`) |
| MPC strategist (100-500 Hz, horizon) | **NONE** | ❌ No forward planning. NN is purely reactive. Cannot trade off "abort maneuver vs. continue" explicitly. |
| WBC coordinator (QP, priority hierarchy) | **NONE** | ❌ No priority-enforced constraint satisfaction. Safety layers are sequential clamps, not a simultaneous QP. |
| Hard-constraint enforcement | Safety clamps (P3-S1 etc.) | ⚠️ Clamps are post-hoc, not priority-1 in a QP. They can fire too late (P3-S1 at 30°). |

### The specific failure this explains
SITL 2026-07-24: NN outputs saturated roll differential (a1=-1, a3=+1) at level attitude. With an MPC layer, the horizon prediction would show "this command → tumble in 500 ms" and override. With a WBC layer, priority-1 (don't fall) would hard-constrain the differential to a safe bound via QP *before* it reaches the motors. The NN-only architecture has neither — it relies on the NN itself learning the constraint, which (per 22-run training history) it does not.

## When to Invoke This Skill
- Going back to drawing board on control architecture (current task)
- Evaluating whether to add an MPC or WBC layer alongside the NN
- Designing priority hierarchies for safety layers (QP formulation vs. sequential clamps)
- Reviewing why NN-only fails to satisfy hard constraints
- Comparing REDACTED architecture to other aerospace NN-control systems

## Actionable Patterns for REDACTED (Drawing-Board Exploration)

### Option 1: Add WBC-equivalent (QP priority resolver)
Replace the chain of safety clamps (P3-S7→S8→S12→S1) with a single QP:
```
minimize   ||u_nn - u||²                              // follow NN intent
subject to priority-1: tilt dynamics stay safe        // hard
           priority-2: motor limits                   // hard
           priority-3: tracking error                 // soft
           priority-4: energy                         // soft
```
- **Pro**: Mathematically guarantees priority-1 (don't fall) is never violated for feasibility.
- **Pro**: Eliminates the "clamp fires too late" problem — QP solves simultaneously.
- **Con**: Requires a dynamics model for the constraint Jacobian. REDACTED has one (SDF + env), but it's non-trivially coupled (5→6 underactuation).
- **Reference**: PX4's `control_allocator` is already a QP — could be extended rather than built from scratch.

### Option 2: Add MPC-equivalent (rolling horizon)
Add a 200-500 ms horizon MPC that overrides NN outputs when predicted tilt exceeds a threshold:
```
if MPC predicts tilt > 15° in 500 ms with current NN command:
    override u_nn with u_mpc that minimizes tilt subject to motor limits
```
- **Pro**: Catches divergent NN commands *before* they cause tilt (the fighting-robot MPC advantage).
- **Con**: MPC at 100 Hz on a 5→6 underactuated system is computationally heavy. May need linearization around hover trim.
- **Reference**: `drl-flight-control` skill Ref 7 (Citation 500) uses inner/outer MPC-like decomposition.

### Option 3: Keep NN-only but fix training (least disruptive)
The fighting-robot DRL layer works *because* it was trained for millions of episodes with domain randomization. REDACTED's NN was trained for ~25K steps with no randomization (see `rl-domain-randomization-at-scale`). The NN-only architecture might work if training matched fighting-robot scale — but the 22-run history suggests the 5→6 coupling is too hard to learn from scratch.
- **Recommendation**: Try this *first* (cheapest), fall back to Option 1 or 2 if it fails again.

## Related Skills
- `fighting-robot-balance-hierarchy` — the disturbance-escalation pattern this stack implements
- `rl-domain-randomization-at-scale` — why the DRL layer works for fighting robots but not yet for REDACTED
- `backdrivable-actuation-bandwidth` — the actuator-bandwidth constraint that limits which paradigm can run
- `drl-flight-control` — existing aerospace DRL references (Citation 500 inner/outer loop)
- `px4-control-allocator` — existing PX4 QP that could become the WBC-equivalent

## References
- `~/Downloads/robot.txt` — source material (Layer 3: Decision)
- Unitree G1 control stack, CMG Robot Combat 2025-2026
- Whole-Body Control literature: QP-based hierarchical task prioritization
- MPC literature: real-time MPC for humanoid balance
