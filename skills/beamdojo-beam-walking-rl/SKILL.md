---
name: "beamdojo-beam-walking-rl"
description: "BeamDojo (RSS 2025) two-stage RL for humanoid beam-walking: imagination-phase training + double-critic + sampling-based foothold reward. Invoke when redesigning REDACTED training, since beam-walking is HARDER than flying (REDACTED has default balance from autorotation)."
---

# BeamDojo: Beam-Walking RL for Humanoids

## Source
- Paper: Wang et al., "BeamDojo: Learning Agile Humanoid Locomotion on Sparse Footholds", RSS 2025
- arXiv: 2502.10363 — https://why618188.github.io/beamdojo/
- Code (Isaac Lab recreation): https://github.com/navinash47/BeamDojo
- Local clone: `/tmp/BeamDojo/` (key configs: `h1_cfg/beamdojo_stage1_cfg.py`, `beamdojo_double_critic_ppo.py`)

## Why This Matters for REDACTED (The Strategic Insight)

> **Robot walking on a beam is much harder than flying REDACTED.** REDACTED has default balance and autorotation; a beam-walking humanoid has neither.

| Property | Beam-Walking Humanoid | REDACTED |
|----------|----------------------|----------|
| Default balance | **None** — must actively balance every step | **Yes** — main rotor gyroscopic stability + autorotation lift |
| Lift source | None (gravity-only, must step to avoid fall) | Continuous main-rotor lift (even unpowered: autorotation) |
| Recovery authority | Limited (must place next foot on sparse foothold) | Continuous (5 rotors, always producing thrust) |
| "Foothold" sparsity | Discrete (must hit 20cm beam) | Continuous (any air state is "safe") |
| Static stability | Unstable inverted pendulum | Neutral (COM on rotor axis) |
| Episode difficulty at start | Catastrophic — immediate fall | Mild — sits on ground, rotor spins up |

**Implication**: If BeamDojo solved the harder beam-walking problem, REDACTED should be solvable with **simpler or analogous techniques**. The REDACTED NN-only training failures (saturated outputs, tumbling) are not evidence that the problem is unsolvable — they are evidence that the training methodology is weaker than BeamDojo's.

## BeamDojo's Five Key Techniques

### 1. Two-Stage RL with "Imagination" (THE core innovation)

```
Stage 1 (Imagination):
  - Physics: FLAT GROUND (no fall, no risk)
  - Observation: elevation map of TARGET BEAM (the robot "imagines" the beam)
  - Termination: TIME-OUT ONLY (no fall termination → full exploration)
  - Reward: dense locomotion (from flat physics) + sparse foothold (from imagined beam)
  - Result: robot learns "where to place feet" without dying for placing them wrong

Stage 2 (Fine-tune):
  - Physics: REAL BEAM terrain (falls terminate)
  - Deep-copy Stage 1 critic weights as initialization
  - Policy already knows foothold strategy; just adapts to real consequences
```

**Why it works**: Sparse-reward tasks (beam) fail with naive RL because the agent dies before discovering good footholds. Imagination decouples *learning where to step* (safe, flat) from *learning to survive stepping wrong* (risky, beam).

**Source**: `beamdojo_stage1_cfg.py` lines 64-110 — `terrain_type="plane"` for physics, `height_scanner` scans target beam, terminations reduced to `time_out` only.

### 2. Double-Critic PPO

```
Single Critic (standard PPO):
  V(s) = E[Σ γ^t (r_dense + r_sparse)]
  Problem: dense rewards dominate gradient, sparse rewards get washed out

Double Critic (BeamDojo):
  V₁(s) = E[Σ γ^t r_dense]        # learns dense locomotion value
  V₂(s) = E[Σ γ^t r_sparse]       # learns sparse foothold value
  Advantage: A = w₁·normalize(A₁) + w₂·normalize(A₂)
             w₁ = 1.0, w₂ = 0.25  # BeamDojo hyperparameters
  Policy update uses combined A; each critic learns its reward scale cleanly
```

**Why it works**: Normalization per-critic prevents the dense reward (always non-zero, O(1)/step) from drowning the sparse reward (non-zero only on contact, O(1)/episode). The 0.25 weight on sparse is empirical — sparse rewards have high variance and need lower weight for stable training.

**Source**: `beamdojo_double_critic_ppo.py` — two `ValueEstimator` instances, advantage combination in `update()`.

### 3. Sampling-Based Foothold Reward (for polygonal feet)

```python
# BeamDojo paper Eq. (2), implemented in foothold_reward_stage1()
r_foothold = -Σᵢ Cᵢ · Σⱼ 1{d_ij < ε}

Where:
  i      indexes feet (left, right)
  Cᵢ     = 1 if foot i is in contact, else 0
  j      indexes sample points on foot sole (n=15, 5×5 grid)
  d_ij   = height of terrain at sample point j (relative to foot)
  ε      = -0.1m (sample is "off beam" if terrain more than 10cm below foot)
```

**Why it works**: Point-foot rewards (used for quadrupeds) don't capture that a humanoid foot is a polygon — half the foot can be on the beam while half is off. Sampling N points on the sole and counting unsafe ones gives a *gradient* of badness (1 sample off = small penalty, 14 off = large penalty), which is far more informative than a binary "foot on/off" signal.

**Source**: `beamdojo_stage1_cfg.py:foothold_reward_stage1()` — samples 15 points per foot (5×5 grid on 15cm×8cm sole), counts points where terrain height < -0.1m, weighted by contact state.

### 4. No-Fall-Termination in Stage 1 + Strong Height Penalty

```python
# Stage 1 terminations (from beamdojo_stage1_cfg.py):
self.terminations.time_out = DoneTerm(func=mdp.time_out, time_out=True)
# base_height, base_orientation, base_contact ALL REMOVED

# Replacement: strong penalty for being low (lying down)
self.rewards.base_height_penalty = RewTerm(
    func=mdp.base_height_l2,
    weight=-10.0,  # target_height=1.05m (standing pelvis)
)
self.rewards.termination_penalty = RewTerm(
    func=mdp.is_terminated, weight=-200.0,
)
```

**Why it works**: Termination is a binary signal that wastes exploration — every fall ends the episode and the agent learns "don't fall" but not "how to recover from near-fall." Removing termination lets the agent experience near-fall states and learn recovery. The strong height penalty (-10×height_error²) replaces termination as the "don't lie down" pressure without ending the episode.

### 5. GPU-Parallel Training (4096 envs) + Elevation-Map Domain Randomization

```python
self.scene.num_envs = 4096  # BeamDojo spec
# Elevation map noise (from README "Advanced" section):
#   - vertical offset ±3cm
#   - per-point vertical noise ±3cm
#   - yaw rotation ±0.2 rad
#   - foothold dilation (60% prob, +1 grid cell)
#   - map delay (20% prob, return previous frame)
```

**Why it works**: 4096 parallel envs → ~100M env-steps in hours, not weeks (see `rl-domain-randomization-at-scale` skill). Elevation-map randomization closes the sim-to-real gap on the *perception* side (real LiDAR maps are noisy, delayed, rotated).

## REDACTED Mapping (Drawing-Board Actions)

### Mapping 1: Two-Stage Imagination → REDACTED

BeamDojo decouples "learn the task" (Stage 1, flat) from "survive the task" (Stage 2, beam). REDACTED's analog:

| BeamDojo | REDACTED Analog | Concrete Implementation |
|----------|-----------------|------------------------|
| Flat terrain (physics) | Simplified physics (no flapping, no gust, no teeter) | `heli_1seat_env.py` with `teeter_damping=∞`, `gust_scale=0`, flap disabled |
| Beam elevation map (observation) | Full-physics observation (flap angle, gust estimate, full state) | Show NN the real 19D obs including flap, but compute physics on simplified model |
| No fall termination | No tilt termination in Stage 1 | Remove P3-S1 tilt>30° termination; replace with strong tilt penalty |
| Stage 2 fine-tune on real beam | Stage 2 fine-tune on full physics | Re-enable flapping, gust, tilt termination; warm-start from Stage 1 weights |

**Why this could fix the saturated-output problem**: SITL 2026-07-24 showed the NN outputs saturated roll differential at level attitude. With BeamDojo-style imagination, Stage 1 would let the NN *explore* extreme differentials on simplified physics (no tumble consequence), discover they're bad, and learn to modulate — *before* facing real flapping dynamics that punish exploration with termination.

### Mapping 2: Double-Critic → REDACTED Reward Structure

REDACTED already has dense + sparse rewards:
- **Dense** (every step): `r_tracking`, `r_alive`, `r_tilt`, `r_smooth` — O(1)/step
- **Sparse** (gate conditions): `r_sustained` (only after 50 steps >25 rad/s), phase gates — O(1)/episode

Current SAC uses a single critic, so `r_sustained` (the actual learning signal for "maintain rotor") is washed out by `r_alive` (always +5). Double-critic would:
- Critic 1 learns dense value (tracking, alive, tilt)
- Critic 2 learns sparse value (sustained, gates)
- Advantage: `A = 1.0·norm(A_dense) + 0.25·norm(A_sparse)`

**Caveat**: SAC has a single Q-function by default (not PPO's V-function). The double-critic pattern transfers to SAC as **double-Q**: `Q₁` for dense, `Q₂` for sparse, with the target Q being `min(Q₁_dense, Q₂_sparse)` or a weighted combination. This is a non-trivial algorithm modification — see `beamdojo_double_critic_ppo.py` for the PPO reference implementation.

### Mapping 3: Sampling-Based Reward → REDACTED "Safe Action Manifold"

BeamDojo samples points on the foot sole to check if the *polygon* is on the beam. REDACTED's analog: the 5D action space has a **safe manifold** (hover trim neighborhood) that is not a point but a region. Current reward (`r_tracking`, `r_tilt`) treats action as a point. A sampling-based reward would:

```python
# Pseudocode: sampling-based action-manifold reward for REDACTED
def action_manifold_reward(action, hover_trim=[0.775, 0, 0, 0, 0]):
    # Sample N points in action-space around the commanded action
    samples = action + noise(samples=N)  # N=15, like BeamDojo foot samples
    # For each sample, check if it's in the safe manifold
    # (e.g., predicted tilt < 15° if this action were applied)
    unsafe_count = sum(predict_tilt(s) > 15° for s in samples)
    return -unsafe_count  # gradient of "how many nearby actions are unsafe"
```

**Why this helps**: The current point-wise reward gives the NN no signal about the *shape* of the safe region — it only knows "this exact action is good/bad." A sampling-based reward tells the NN "this action and its neighbors are mostly safe" vs. "this action is on a cliff edge." This is exactly the information BeamDojo's foot-sampling gives about foothold safety.

### Mapping 4: No-Fall-Termination → REDACTED Stage 1

Current REDACTED terminates on tilt>30° (P3-S1). This is the BeamDojo anti-pattern — it ends exploration exactly when the NN needs to learn recovery. Stage 1 (imagination) should:
- Remove tilt termination
- Replace with `r_tilt_strong = -2.0 * tilt_deg` (20× current `-0.01`)
- Keep episode length fixed (e.g., 20s like BeamDojo)
- Let the NN experience 30°, 45°, even 60° tilt *on simplified physics* and learn it's bad — without dying

Stage 2 (real physics) re-introduces tilt termination at 30° because the NN has *already learned* to avoid tilt from Stage 1's penalty.

### Mapping 5: GPU-Parallel → REDACTED

BeamDojo uses 4096 envs. REDACTED uses 8. This is a 500× gap. See `rl-domain-randomization-at-scale` skill for the full treatment — the short version: move to Isaac Lab / Isaac Gym / Genesis with GPU-parallel REDACTED env. The `aerial-gym-parallel` skill references NTNU-ARL's GPU-parallel aerial simulator as a starting point.

## When to Invoke This Skill

- **Redesigning REDACTED training** (current drawing-board task) — this is the primary use
- **Diagnosing why saturated NN outputs occur** — BeamDojo's no-termination Stage 1 directly addresses exploration starvation
- **Designing curriculum stages** — BeamDojo's two-stage imagination is a cleaner pattern than REDACTED's 9-phase P1-P9
- **Evaluating reward structure** — double-critic pattern for dense/sparse reward imbalance
- **Justifying training-scale investment** — "beam-walking is harder, and it needed 4096 envs + imagination; REDACTED needs at least as much"
- **Comparing to other RL-for-control references** — BeamDojo is RSS 2025, more recent than most `drl-flight-control` references

## Concrete First Steps for REDACTED (Drawing Board)

If applying BeamDojo patterns to REDACTED, in priority order:

1. **Implement Stage 1 imagination** (highest leverage, lowest effort):
   - Add `stage` parameter to `heli_1seat_env.py`
   - Stage 1: disable flapping (`teeter_damping=∞`), disable gust, remove tilt termination, strong tilt penalty
   - Stage 2: full physics, tilt termination, warm-start from Stage 1 checkpoint
   - This alone may fix the saturated-output problem by enabling exploration.

2. **Add double-critic to SAC** (medium effort, high leverage for sparse rewards):
   - Modify `rl/scripts/train_sac.py` to use two Q-networks with separate reward streams
   - Dense stream: `r_tracking + r_alive + r_tilt + r_smooth`
   - Sparse stream: `r_sustained + phase_gate_bonuses`
   - Combined target: `Q_target = w₁·Q₁_dense + w₂·Q₂_sparse` (w₁=1.0, w₂=0.25)

3. **Scale to GPU-parallel** (high effort, foundational):
   - Port `heli_1seat_env.py` physics to Isaac Lab or Genesis
   - Target 1024-4096 parallel envs (see `rl-domain-randomization-at-scale`)
   - This is the precondition for any BeamDojo-scale training.

4. **Sampling-based action-manifold reward** (speculative, low priority):
   - Only after items 1-3 are done and the NN still saturates
   - Requires a fast forward model of "tilt given action" (the env itself can serve this)

## Comparison: BeamDojo vs. Current REDACTED Training

| Dimension | BeamDojo | REDACTED (current) | Gap |
|-----------|----------|-------------------|-----|
| Parallel envs | 4096 | 8 | 500× |
| Training stages | 2 (imagination + real) | 1 (P3, full physics) | Missing imagination |
| Termination in early stage | None (time-out only) | Tilt>30° | Over-terminating |
| Critics | 2 (dense + sparse) | 1 (SAC single Q) | Sparse reward washed out |
| Foothold/action reward | Sampling-based (15 points) | Point-wise | No gradient of safety |
| Domain randomization | Physics + perception | Physics only (partial) | No perception noise |
| Training time | 3-5 hours on RTX 3090 | Hours-days on CPU | 100× slower |
| Result | 95-98% beam success | Saturated outputs, tumble | Failure |

**The gap is methodology, not problem difficulty.** Beam-walking is harder than flying REDACTED. BeamDojo solved it. REDACTED has not yet adopted BeamDojo's methods.

## Related Skills

- `rl-domain-randomization-at-scale` — BeamDojo's 4096-env scale and randomization patterns
- `mpc-wbc-nn-hybrid-control` — alternative architecture if BeamDojo-style training still fails
- `fighting-robot-balance-hierarchy` — broader fighting-robot context (BeamDojo is the locomotion layer)
- `fall-recovery-rl-patterns` — BeamDojo's no-termination Stage 1 is the prevention-side analog
- `sac-training-deep-dive` — current SAC config; double-critic modification would live here
- `backdrivable-actuation-bandwidth` — why REDACTED recovery is harder than humanoid recovery (but prevention is easier due to autorotation)
- `flycraft-curriculum` — ICLR 2025 goal-conditioned curriculum (alternative to BeamDojo's two-stage)
- `curriculum-learning-robotics` — broader curriculum patterns

## References

- BeamDojo paper: arXiv:2502.10363 (RSS 2025)
- Project: https://why618188.github.io/beamdojo/
- Code (Isaac Lab recreation): https://github.com/navinash47/BeamDojo
- Local clone: `/tmp/BeamDojo/` (may be cleaned; re-clone if needed)
- Follow-up paper (Two-Stage RL for Narrow Paths): arXiv:2508.20661
- Inspired by: Robot Parkour Learning, Humanoid Parkour Learning, PIM, MineDojo
