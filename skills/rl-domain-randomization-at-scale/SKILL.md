---
name: "rl-domain-randomization-at-scale"
description: "Fighting-robot DRL training at scale (millions of episodes, Isaac Gym/MuJoCo, aggressive domain randomization). Invoke when diagnosing REDACTED NN training failures, designing curriculum scale, or planning sim-to-real transfer."
---

# RL Domain Randomization at Scale

## Source
Fighting-robot DRL training (Unitree G1 / BeamDojo framework, 2025-2026). Distilled from `~/Downloads/robot.txt`.

## Core Idea
Fighting robots' DRL "instinct" layer works because of **two ingredients REDACTED's training lacks**: (1) training scale (millions of episodes), and (2) aggressive domain randomization (vary mass, friction, motor strength, latency).

> "Millions of episodes in simulation (Isaac Gym / MuJoCo). Random external forces applied during training. Agent learns: 'When pushed like THIS, do THAT.' Domain randomization: vary mass, friction, motor strength, latency."

## The Training Gap (REDACTED vs. Fighting Robot)

| Dimension | Fighting Robot (G1) | REDACTED (current) | Gap Factor |
|-----------|---------------------|--------------------|----|
| Training episodes | Millions | ~25K steps (22 runs total) | ~100× |
| Simulator | Isaac Gym (GPU-parallel) / MuJoCo | Custom Python env (8 SubprocVecEnv) | GPU-parallel missing |
| External forces during training | Random pushes every episode | Gust torque annealed in after 500K steps (often never reached) | Forces not in early curriculum |
| Mass randomization | Yes (domain randomization) | Yes (`_domain_randomize=True`) | ✅ Present but check ranges |
| Friction randomization | Yes | No (ground friction fixed in SDF) | ❌ Missing |
| Motor-strength randomization | Yes | Partial (tau_up/tau_down randomized) | ⚠️ Partial |
| Latency randomization | Yes | No | ❌ Missing |
| Environments in parallel | Thousands (Isaac Gym) | 8 (SubprocVecEnv) | ~100-1000× |
| Fall-recovery episodes | Explicit curriculum (BeamDojo) | None (flip = terminate) | ❌ Missing |

## Why This Matters for REDACTED's NN Failures

The SITL failures (2026-07-24: NN outputs saturated roll differential at level attitude) are consistent with **undertrained + under-randomized** policy:

1. **Undertrained**: At 25K steps × 8 envs = 200K env-steps, SAC has barely explored the action space. The saturated outputs (a1=-1, a3=+1) are characteristic of an undertrained SAC policy that has not yet learned to modulate — it has only discovered "max action in this direction is sometimes good."
2. **Under-randomized**: Without latency/motor-strength randomization, the policy overfits to the exact training-env dynamics. In SITL, the C++ inference latency (20 ms) + rotor-dynamics parity gaps act as an unmodeled distribution shift. The fighting-robot DRL layer survives deployment *because* it was trained over a distribution that includes such shifts.

## The Fighting-Robot Training Recipe (BeamDofo-style)

```
1. GPU-parallel simulation (Isaac Gym, thousands of envs)
2. Domain randomization per-episode:
   - mass ±20%
   - friction ±50%
   - motor strength ±30%
   - control latency 0-20 ms (random per episode)
   - COM offset ±5 cm
3. Random external forces:
   - Push impulses applied at random times during gait
   - Magnitude scales with training progress (curriculum)
4. Explicit recovery curriculum:
   - Phase 1: small push recovery (ankle strategy)
   - Phase 2: medium push recovery (hip/stepping)
   - Phase 3: fall + get-up (kip-up)
5. Total: millions of episodes → policy generalizes to real-world impacts
```

## Mapping to REDACTED (Drawing-Board Actions)

### 1. Simulator: Move to GPU-parallel
- **Current**: Custom Python env at 8 parallel workers. ~200K env-steps/hour.
- **Fighting-robot**: Isaac Gym at thousands of envs. ~100M env-steps/hour.
- **Action**: Evaluate Isaac Gym / Isaac Lab / Genesis for REDACTED env. The `aerial-gym-parallel` skill already references NTNU-ARL's GPU-parallel aerial simulator — investigate reuse.
- **Why critical**: 100× throughput enables 100× more training in the same wall-clock, which is the difference between "saturated outputs" and "modulated outputs."

### 2. Domain randomization: Expand ranges
Current `heli_1seat_env.py` randomizes mass, inertia, COM, tau_up, tau_down, teeter_spring, teeter_damping. **Missing**:
- Ground friction (critical for P2/P3 ground-roll phases — see concept.txt §12.4 log2.txt fix where mu2=0.4 blocked yaw entirely)
- Control latency (C++ inference is 20 ms; training env assumes 0 ms)
- Rotor-motor-constant variation (sim-to-real: manufactured rotors vary ±10%)
- Sensor noise on IMU/encoder (training env has `noise_scale=0.3` but check it covers EKF2 output noise)
- **Action**: Add these to `_domain_randomize` in `heli_1seat_env.py` before any retraining.

### 3. External-force curriculum
Current env anneals gust torque in after 500K steps. With only 25K-step runs, gust is never seen.
- **Action**: Move gust introduction earlier (e.g., 50K steps) and scale magnitude with curriculum phase. This mirrors fighting-robot "random external forces applied during training."

### 4. Explicit recovery curriculum (the BeamDojo lesson)
Fighting robots explicitly train fall-and-get-up. REDACTED terminates on flip.
- **For REDACTED**: True fall recovery is physically impossible (see `backdrivable-actuation-bandwidth`). BUT the *near-flip recovery* regime (tilt 30-60°) is trainable and currently untrained — P3-S1 v19 just zeroes differentials at 30°, abandoning the regime.
- **Action (speculative)**: Add a P3.5 "near-flip recovery" curriculum phase that trains the NN to recover from 20-45° tilt using main-rotor thrust vectoring. This is the closest analog to fighting-robot fall recovery that REDACTED physics allows.

### 5. Training scale: 100× more
- **Current**: 25K steps × 8 envs = 200K env-steps per run. Fighting robots: ~100M+ env-steps.
- **Action**: Target 20M env-steps minimum for any retraining. With GPU-parallel (item 1), this is hours not weeks.

## When to Invoke This Skill
- Diagnosing why an NN policy outputs saturated/extreme actions (undertraining symptom)
- Planning a retraining run (set scale + randomization budget)
- Debugging sim-to-real gap (SITL behaves differently from training env)
- Designing curriculum phases (force-injection schedule)
- Evaluating whether to switch simulator (CPU→GPU-parallel)
- Reviewing `heli_1seat_env.py` `_domain_randomize` for missing parameters

## Actionable Diagnostic: Is a Failure Undertraining or Architecture?
Before concluding the NN-only architecture is wrong (see `mpc-wbc-nn-hybrid-control`), verify the policy was trained at fighting-robot scale:
1. Check total env-steps (not optimizer steps). If <10M, undertraining is plausible.
2. Check action-distribution histogram during eval. Saturated actions at extremes (±1) → undertrained. Modulated actions around trim → trained, architecture issue.
3. Check domain-randomization coverage. If <5 parameters randomized, sim-to-real gap is likely.
4. Only if all three pass should architecture changes be considered.

## Related Skills
- `sac-training-deep-dive` — current SAC config, 22-run history, ep_len_mean diagnostics
- `mpc-wbc-nn-hybrid-control` — alternative if training-at-scale still fails
- `aerial-gym-parallel` — NTNU-ARL GPU-parallel aerial simulator (potential Isaac Gym analog)
- `flycraft-curriculum` — ICLR 2025 goal-conditioned curriculum (reference for phase gating at scale)
- `curriculum-learning-robotics` — broader curriculum design patterns

## References
- `~/Downloads/robot.txt` — source material (Layer 3C: DRL)
- Unitree BeamDojo RL training framework
- Isaac Gym / Isaac Lab (NVIDIA) — GPU-parallel robot RL
- OpenAI "Solving Rubik's Cube with a Robot Hand" (2019) — canonical domain-randomization reference
