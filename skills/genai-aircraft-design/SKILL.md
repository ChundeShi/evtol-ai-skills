---
name: "genai-aircraft-design"
description: "Maps VAE/GAN/diffusion/transformers to REDACTED NN problems. Invoke when redesigning OOD detection, sim-to-real, curriculum trajectories, replacing the memoryless MLP, or fighting covariate shift in BC/DAgger."
---

# Generative AI for Aircraft Design → REDACTED Mappings

Distilled from Du, X. "Generative Artificial Intelligence in Aircraft Design Optimization,"
*Processes* 2026, 14(4), 719 (DOI 10.3390/pr14040719). Maps the review's 4 methods × 4
application areas onto concrete REDACTED NN-controller problems.

## The 4 GenAI Methods (quick reference)

| Method | Mechanism | Strengths | Weaknesses |
|--------|-----------|-----------|------------|
| **VAE** | Encoder→latent→decoder, probabilistic (ELBO) | Smooth latent space, implicit dim-reduction, anomaly score via recon error | Blurry samples, posterior collapse |
| **GAN** | Generator vs discriminator adversarial | Sharp realistic samples, implicit density | Mode collapse, training instability, no explicit likelihood |
| **Diffusion** | Forward noise + reverse denoising (score matching) | High quality, diverse, stable training, handles constraints well | Slow sampling (many steps), compute-heavy |
| **Transformer** | Self-attention over sequences | Long-range dependencies, scalable, in-context learning | Data-hungry, O(n²) attention, positional design |

## The 4 Application Areas (Du 2026 §4)
1. **Intelligent parameterization** — generate only realistic shapes/states (implicit dim reduction; filters unrealistic candidates automatically).
2. **Predictive modeling** — surrogate models replacing expensive simulation (faster optimization/training).
3. **Training facilitation** — data augmentation, physics-informed losses, curriculum bootstrapping.
4. **Constraints handling** — differentiable/learned feasibility filters; keep optimization in the realistic manifold.

## Mappings to REDACTED Problems (the useful part)

### 1. OOD detection → VAE reconstruction error (LOWEST-HANGING FRUIT)
Current `mc_nn_control.cpp` §8.1 OOD layer uses a heuristic: count saturated obs channels
(5/19 → 0.2 authority, 7/19 → 0.0). This is brittle and dimension-blind.
**Replacement:** train a small VAE on nominal-flight observations (the 19-element obs from
BC/teacher demonstrations). At runtime, recon error / negative log-likelihood → principled OOD
score. High NLL ⇒ NN is in unfamiliar state ⇒ reduce authority (same clamp interface, better signal).
- Effort: small (3-layer encoder/decoder, ~10k params). Drop-in for the saturation counter.
- Risk: must run at 50 Hz in C++ alongside ManualInference — keep latent dim ≤ 8.
- See `REDACTED-nn-protective-layers` for the layer interface this replaces.

### 2. Covariate shift (current DAgger work) → GAN discriminator / diffusion augmentation
`dagger_train.py` fights covariate shift by collecting NN-visited states + teacher relabel.
Du §4 "training facilitation" offers two complements:
- **GAN discriminator** as a distribution-shift detector: train D on teacher-state distribution;
  low D(x) at deployment ⇒ off-distribution ⇒ trigger teacher fallback or DAgger round.
- **Diffusion** to *generate* diverse recovery trajectories from the teacher's distribution,
  augmenting rare-regime coverage without crashing real envs (the failure mode that poisoned
  DAgger r4 with 24620 crash states).
- Use these to *augment* DAgger, not replace it — DAgger's on-policy state collection is still needed.

### 3. Sim-to-real → GAN domain adaptation (replaces brute domain randomization)
Current env does ±10% mass/inertia/COM randomization (`heli_1seat_env.py`). Du §4 "constraints
handling" + GAN literature: a **cycle-consistent GAN** can learn sim↔real state translation,
giving targeted adaptation instead of blanket randomization. Relevant only once real flight data
exists — premature now (no real flights yet). Park for post-first-flight.

### 4. Curriculum trajectories → diffusion / VAE latent interpolation (P1-P9 phases)
`REDACTED_trajectories.py` currently hand-codes 8 segments. For richer curriculum:
- **Diffusion** model over feasible (state, action) trajectories conditioned on phase → generates
  many valid 55s profiles with natural variation, expanding curriculum coverage.
- **VAE** on trajectory space → interpolate between takeoff/cruise/land in a smooth latent,
  generating intermediate-difficulty episodes (matches `curriculum-learning-robotics` phase-gating).
- Effort: medium. Only worth it once the single hand-coded trajectory is mastered (current focus).

### 5. Memoryless MLP → Transformer policy (HIGHEST-EFFORT, HIGHEST-PAYOFF)
The current NN is a 19→256→256→256→5 MLP: **single observation, no memory**. This is the root
cause of covariate-shift sensitivity — the NN can't use recent history to disambiguate states.
A **transformer policy** (causal attention over a window of last-K observations) gives temporal
context, directly addressing the same problem DAgger works around.
- Du §3 transformers: handle long-range dependencies in sequence data (aircraft trajectory data
  is explicitly called out).
- Deployment constraint: ManualInference in C++ must support the attention window. Non-trivial but
  feasible (KV-cache or fixed-window attention). TFLite Micro is broken (AGENTS.md) — ManualInference
  path must be extended.
- **Compliance:** still "NN between sticks and motors" (AGENTS.md §2.1). A transformer is still an
  NN — no PID, no modes, no bypass. But the obs window must be added to the 19-element spec
  carefully (concept.txt §3) — review before adopting.

## Concrete Recommendations (priority order)
1. **VAE-OOD** (small, replaces saturation heuristic, immediate §8.1 improvement).
2. **Diffusion trajectory augmentation** (medium, curriculum enrichment once single trajectory mastered).
3. **Transformer policy** (large, addresses root cause of covariate shift; requires C++ attention support).
4. **GAN sim-to-real** (park until real flight data exists).

## When NOT to use
- Do not replace the working BC+DAgger pipeline (`supervised_pretrain_pp1.py`, `dagger_train.py`)
  with genAI until the current 55s trajectory passes SITL. GenAI enhances a working baseline; it
  does not substitute for one.
- Do not introduce genAI "modes" — a VAE-OOD layer is a *safety layer* (threshold clamp), NOT a
  mode switch (AGENTS.md §8.1, "The NN Has No Phases, Modes, or States").

## Compliance checklist
- [ ] GenAI component is a safety/aux layer OR an NN architecture change — never a bypass or PID.
- [ ] If replacing OOD layer: same clamp interface, threshold-activated, one-directional (§8.1).
- [ ] If changing obs space (transformer window): update concept.txt §3 + env + C++ in lockstep.
- [ ] C++ ManualInference feasibility verified before training (TFLite Micro is broken).

## Cross-references
- `REDACTED-nn-protective-layers` — the OOD layer this replaces/augments
- `dagger_train.py`, `supervised_pretrain_pp1.py` — covariate-shift context
- `curriculum-learning-robotics` — phase-gating for trajectory generation
- `REDACTED-model-deploy` — ManualInference C++ constraints
- `sac-training-deep-dive` — current NN architecture baseline
