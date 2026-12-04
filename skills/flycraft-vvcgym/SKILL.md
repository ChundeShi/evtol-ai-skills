---
name: flycraft-vvcgym
description: Fly-Craft / VVC-Gym (ICLR 2025) — goal-conditioned long-horizon fixed-wing UAV RL environment with multi-quality demonstration sets. KEY INSIGHT for REDACTED: plain PPO/SAC on long-horizon multi-goal problems yields NO beneficial effect — you need HER, GCBC-pretraining, or demonstrations. Directly addresses our 80s multi-phase profile (taxi→takeoff→cruise→vertical) curriculum collapse (iter198).
trigger: long-horizon training failure, multi-phase curriculum, demonstration pretraining, HER, GCBC, goal-conditioned RL, phase jump collapse
priority: medium
---

## Context

Fly-Craft / VVC-Gym (Gong et al., ICLR 2025) is a goal-conditioned RL
environment for fixed-wing UAV velocity-vector control — a MULTI-GOAL,
LONG-HORIZON problem. This is structurally identical to REDACTED's 80s
multi-phase profile (taxi→runway→takeoff→cruise→ascend→descend→land).

Source: https://github.com/GongXudong/fly-craft + fly-craft-examples
(demo generation). Paper: ICLR 2025 (openreview 5xSRg3eYZz).

## The core finding (why we keep failing)

> "Directly applying common RL algorithms like PPO or SAC on FlyCraft, even
> with dense rewards, yields policies with virtually no beneficial effect."

This EXACTLY matches our iter198 experience: the taxi-stage policy (100k,
+43k reward) collapsed when warm-started into the takeoff-stage (200k,
-231k). The 80s profile is a long-horizon problem; the NN cannot discover
the phase transitions by exploration alone.

VVC-Gym's solution: **goal-conditioned RL + demonstrations**:
- **HER** (Hindsight Experience Replay) — relabel failed goals as achieved;
  creates a learning signal from the actual trajectory, not the intended goal
- **GCBC+PPO** (Goal-Conditioned Behaviour Cloning pretrain) — pretrain on
  demonstrations, then fine-tune with RL
- **Self-curriculum** (RIG, DISCERN) — automatically generate sub-goals

## Apply to REDACTED

### 1. Demonstration pretraining (highest value, matches our DAgger plan)
VVC-Gym shows demonstrations overcome long-horizon exploration. We have:
- `heli-dagger` skill — teacher (LQR/hand-tuned) demonstrations
- `offline-rl-pretrain` skill — d3rlpy/CQL from logs
- The trajectory itself IS a demonstration: taxi→takeoff→cruise targets are
  known a priori. GCBC-style: pretrain the NN to output the motor commands
  that track the trajectory (supervised), THEN RL fine-tune. Our P2-era
  supervised pretrain did this for trivial mappings; extend it to the full
  phase profile (train on trajectory-following supervision, not just
  throttle→RPM).

### 2. HER-style relabeling (if fine-tuning stalls)
If RL fine-tuning plateaus, add HER: when an episode fails a phase (e.g.,
doesn't take off), relabel the goal as "reached the achieved altitude" and
replay. This creates learning signal where exploration found nothing.

### 3. Self-curriculum sub-goals
RIG/DISCERN generate intermediate goals. Our `truncate_to` curriculum
(35s→61s→85s) is a manual version; automatic sub-goal generation is the
advanced variant (Track-2).

## NOT transferable

- Fixed-wing velocity-vector control specifics (REDACTED is gyroplane;
  the phase coupling differs)
- The exact VVC-Gym environment (JSBSim-style FDM, no autorotation,
  no ground contact, no teeter)

## Cross-references

- `curriculum-heli` / `curriculum-learning-robotics` — stage decomposition
- `heli-dagger` — DAgger teacher demonstrations
- `offline-rl-pretrain` — CQL/offline from logs
- `heli-phase-reward` — phase-aware reward (iter183)
- `flycraft-curriculum` — goal-conditioned curriculum (related ICLR work)
- `rl-aircraft-pitfalls` — reward hacking checklist

## Templates (cloned Aug 9)

- `~/REDACTED/template/fly-craft/` — the VVC-Gym environment (Gymnasium,
  goal-conditioned fixed-wing FDM)
- `~/REDACTED/template/fly-craft-examples/` — demo GENERATION + GCBC/HER
  training scripts, configs, demonstration sets. The `train_scripts/` and
  `demonstrations/` dirs are the reference for implementing GCBC pretraining
  on REDACTED's 80s profile (R16, HIGH).

**Reference workflow from fly-craft-examples** (for our GCBC implementation):
1. Generate demonstrations: rollout the trajectory-following teacher (LQR or
   hand-tuned) across the 80s profile, log (obs, action) pairs
2. Behavior-clone pretrain: train the NN to match teacher actions given obs
3. RL fine-tune from the BC checkpoint (warm-start), with HER-style relabeling
   if it stalls
This is the concrete implementation path for R16.
