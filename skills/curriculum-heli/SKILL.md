---
name: curriculum-heli
description: Curriculum learning for helicopter RL — train each phase separately (hover, taxi, takeoff, cruise, vertical) then combine. References: heli-gym task envs, BeamDojo curriculum, gym-pybullet-drones.
---

# Helicopter Curriculum Learning

## Motivation
The single 80s profile forces the NN to learn ALL phases at once → it settles
into local optima (taxi-only). Curriculum decomposes the task.

## Stages
1. **Hover** (100k steps): hold alt=1m, level attitude (rotor at hover RPM)
2. **Taxi** (200k steps): forward vx=2→5 m/s, level pitch (autorotation lift)
3. **Takeoff+cruise** (300k steps): lift-off, level flight
4. **Vertical phases** (400k steps): ascend/descend/land
5. **Full profile** (warm-start): combine all stages

## Key principles
- Warm-start each stage from the previous checkpoint (preserve learned skills)
- With direct-command (iter185): stage 1 must first learn the hover trim
  (main rotor 30 rad/s, front rotors at hover thrust) — no LQR auto-trim
- Phase-aware reward (heli-phase-reward skill) within each stage

## Status
- Not yet implemented (direct-command training running from scratch)
- The direct-command NN must learn motor trims before multi-phase flight

## Catastrophic forgetting (iter198, Aug 9)

AC-MASAC (Wanhao-Liu, attention curriculum MARL) explicitly mitigates
**catastrophic forgetting**: when a warm-started policy is expanded to a new
phase, it can LOSE the previously-learned behavior. Our iter198 collapse is
exactly this: the taxi-stage policy (100k, +43k) dropped to -231k when
warm-started into the takeoff-stage — it forgot taxi while learning takeoff.

**Mitigations (in priority order):**
1. **Anchor the old phase**: keep a reward term for the PREVIOUS phase's
   target during the first N steps of new-phase training, so the policy
   retains the old behavior while acquiring the new one (AC-MASAC's
   attention weighting does this)
2. **Smaller stage steps**: 35s→61s (takeoff) was too big; 35s→45s
   (runway) then →61s would be gentler
3. **GCBC/HER pretraining** (flycraft-vvcgym skill): demonstration-pretrain
   the new phase before RL, so the policy starts near the target behavior
4. **Rehearsal**: replay a buffer of old-phase transitions during
   new-phase training (AC-MASAC's approach)

**Verification**: after expanding to a new stage, re-run the OLD stage's
rollout (vx>2 taxi at alt 0) — if taxi degrades, forgetting occurred.
