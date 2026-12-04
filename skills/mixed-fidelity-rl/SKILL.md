---
name: mixed-fidelity-rl
description: Mixed-fidelity RL (MiFi RL, SESAR 2025) — pretrain in a cheap low-fidelity (LoFi) environment, then fine-tune in high-fidelity (HiFi) sim. KEY FINDING: off-policy methods (SAC/DDPG/TD3) get 24-37% higher HiFi reward and 16-20% less wall-clock vs pure-HiFi; on-policy (PPO) degrades. Replay-buffer transfer is the decisive mechanism. USE FOR: reducing REDACTED's expensive SITL-adjacent training cost.
trigger: training cost reduction, LoFi pretraining, fidelity curriculum, replay buffer transfer, SAC warm-start from simplified env
priority: medium
---

## Context

Mixed-fidelity RL: pretrain in a computationally-light LoFi simulator, then
fine-tune in HiFi. Verified on aircraft conflict-resolution (SESAR SIDs 2025
paper, arXiv 2503.05696 multi-fidelity PG variant).

Key paper: SESAR 2025 "Mixed-Fidelity Reinforcement Learning for Aircraft"
(+ MiFi concept: https://arxiv.org/abs/2310.08394,
 multifidelity control variates: https://arxiv.org/abs/2206.05165)

## Core findings (verified)

| Method | HiFi reward gain | Wall-clock saving | Notes |
|--------|-----------------|-------------------|-------|
| SAC | +24.4% | -20% | Most stable across seeds |
| DDPG | +36.9% | -15.9% | Best raw gain |
| TD3 | +26.1% | -17.7% | |
| PPO (on-policy) | 0 to NEGATIVE | — | Degrades as LoFi fraction rises |

**The decisive mechanism = replay-buffer transfer.** Off-policy SAC/DDPG/TD3
carry the LoFi replay buffer into HiFi, giving a BLENDED distribution of LoFi
+ early-HiFi transitions that smooths the domain shift — the critic refines
rather than relearns. On-policy methods discard past trajectories → cold start
in the new reward landscape → worse.

## Apply to REDACTED

### 1. LoFi = simplified env, HiFi = full env
Our current training IS already a form of this: truncated taxi (35s) is
"LoFi" and full 85s is "HiFi". But we can go further:
- **LoFi**: reduce physics fidelity (coarser dt_sub, drop flap dynamics,
  simpler ground model) → 5-10× faster steps
- **HiFi**: full 26-D obs physics (current env)
- Pretrain SAC in LoFi for the full phase structure, then fine-tune in HiFi
  WITH the replay buffer carried over (our SAC resume already does this)

### 2. Replay-buffer transfer (the key lesson)
When switching fidelity (or curriculum stage), KEEP the replay buffer — do
NOT flush it. Our stage transitions (35s→61s→85s) keep the buffer (SAC resume
preserves it), which is the right behavior per MiFi.

### 3. Curriculum stage = fidelity ladder
taxi(35s) is LoFi → takeoff(61s) mid-fidelity → full(85s) HiFi. The
intermediate stages act as the fidelity ladder, matching MiFi's curriculum
insight.

## NOT applicable

- On-policy (PPO) — MiFi degrades it; we use SAC (off-policy, the best
  MiFi beneficiary)
- Exact LoFi env design (they used simplified conflict-resolution dynamics;
  our LoFi = simplified physics of the SAME REDACTED)

## Cross-references

- `curriculum-heli` — stage decomposition (our fidelity ladder)
- `sac-training-deep-dive` — replay buffer management
- `flycraft-vvcgym` — long-horizon + demonstrations
- `rl-domain-randomization-at-scale` — DR for the HiFi stage
- `REDACTED-parity-table` — LoFi must keep env↔C++ parity for deployment
