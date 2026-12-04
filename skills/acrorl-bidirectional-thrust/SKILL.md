---
name: acrorl-bidirectional-thrust
description: AcroRL (RIS Lab, CoRL 2026) — RL for aggressive quadrotor inversion using bidirectional thrust, with transferable ideas for REDACTED: bidirectional-thrust sim2real modeling (reversal delay, asymmetric steady-state thrust) and per-regime policy training. USE FOR: front-rotor reversal parity (SITL), curriculum stage design, sim2real transfer of reversible rotors.
trigger: front rotor reversal, bidirectional thrust sim2real, per-phase policy, reversal delay, aggressive transition training
priority: medium
---

## Context

REDACTED's 4 front rotors are REVERSIBLE (bidirectional thrust, Option A:
force_polynomial + bidirectionalMotor=1, ±159 N). Rotor reversal has been a
recurring SITL parity issue. AcroRL (CoRL 2026) is the most recent open-source
work that explicitly models bidirectional thrust + reversal delay for
sim2real transfer. Two ideas transfer to REDACTED.

Source: https://github.com/rislab/acrorl (paper arXiv 2605.24301, CoRL 2026)

## Transferable idea 1: Bidirectional-thrust sim2real modeling

AcroRL trains RL policies on a JAX sim that explicitly models:
- **Asymmetric steady-state thrust** (thrust ≠ symmetric about zero — real
  reversible rotors have different forward/reverse efficiency)
- **Stochastic motor reversal delay** (the rotor cannot instantly reverse;
  there is a measurable latency + transient thrust dip)

**Apply to REDACTED** (F32-class parity risk):
- Our env + SDF model front-rotor reversal as INSTANT sign flip:
  `thrust = 0.00254 * u * |u|` (env) / `159 * ref² * sign(ref)` (SDF).
  Real reversible rotors have reversal delay + asymmetric efficiency.
- Check whether the env's `front_rotor_cmds` time constant (tau_up/down)
  captures reversal delay; if SITL shows reversal-related jitter (the
  c1..c4 erratic differentials seen at iter198), consider adding a
  reversal-latency model to the env AND SDF for parity.
- The C++ direct mapping `constrain(action[i]*400, -176.8, 250)` should
  stay as-is (training parity) — but the ENV should model the physical
  reversal latency that the SDF plugin enforces, so the NN learns to avoid
  rapid sign flips.

## Transferable idea 2: Per-regime policy training

AcroRL trains SEPARATE policies for nominal→inverted and inverted→nominal
transitions, each with its own reward weights, then switches via a flag.
This is the per-phase curriculum variant:

**Apply to REDACTED**:
- Our current curriculum trains ONE policy on truncated trajectories
  (taxi 35s → takeoff 61s → full 85s). AcroRL's variant: separate policies
  per phase (taxi_policy, takeoff_policy, cruise_policy) switched by
  segment label.
- Pro: each policy is simpler, learns its phase faster, no forgetting.
- Con: needs a supervisor + smooth blending at phase boundaries (our
  "NN has no phases" rule — AGENTS.md). Blending would be a safety-layer
  concern. REJECT for the final NN (100%-NN, no mode switches) but USE as
  a TRAINING-ONLY accelerator: pretrain per-phase, then distil into one NN.

## NOT transferable

- The inversion maneuver itself (REDACTED is a gentle 1-seater gyroplane).
- Hopf-fibration geometric controller (conflicts with NN-always; the LQR
  safety layer is the only classical exception, ADR-010).
- JAX simulator (we use torch; JAX would be a rewrite — see BORROWING_MATRIX
  R4 note: scale the existing batched env instead).

## Cross-references

- `REDACTED-parity-table` — front-rotor reversal parity (env↔SDF↔C++)
- `heli-mixer-survey` — bidirectional rotor allocation
- `fixed-wing-rl-autorotation-ref` — energy management (different domain)
- `curriculum-learning-robotics` — curriculum design (per-phase policy is a variant)
- `rl-aircraft-pitfalls` — reward hacking checklist
