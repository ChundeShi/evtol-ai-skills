---
name: hrl-hierarchical-deployment
description: Hierarchical RL for adaptive skill deployment (ICRA 2023) — high-level policy selects among diverse low-level skills. Invoke when designing autorotation↔powered transition, multi-policy blending, or hierarchical control for REDACTED.
trigger: designing autorotation↔powered transition, multi-policy blending, hierarchical control architecture, evaluating cc-DRL convex combination, skill selection mechanism
priority: medium
---

# Hierarchical RL for Adaptive Skill Deployment

## Source
**Paper**: Lee, Kim, Choi, "Adaptive and Explainable Deployment of Navigation Skills via Hierarchical Deep Reinforcement Learning", ICRA 2023
**Repo**: https://github.com/leekwoon/hrl-nav (Python, MIT license, 139 stars)
**Algorithm**: Hierarchical RL — low-level policies trained with diverse reward functions, high-level policy selects which skill to deploy

## Key Architecture

```
High-level policy (manager)
  → Selects which low-level skill to activate
  → Input: current state + goal
  → Output: skill index

Low-level policies (workers)
  → Each trained with different reward function → different behavior
  → Input: current state
  → Output: action
  → Trained simultaneously with diverse rewards
```

## Core Innovation
Instead of one policy with a fixed reward function, train a **family of policies** with a **wide range of reward functions**. Each policy exhibits different behavior (cautious, aggressive, smooth, fast). A high-level policy learns to **adaptively deploy** the most suitable skill for the current situation.

## Explainability
The high-level policy's skill selection provides semantic meaning:
- "The agent chose the cautious skill because obstacles are nearby"
- "The agent chose the fast skill because the path is clear"
This is more explainable than a monolithic policy's opaque decisions.

## Relevance to REDACTED

| Dimension | hrl-nav | REDACTED | Match |
|-----------|---------|----------|-------|
| Hierarchy | High-level selects low-level | Single monolithic policy | Different |
| Skill diversity | Different reward → different behavior | Different curriculum phase → different behavior | Similar concept |
| Deployment | Adaptive skill selection | Fixed NN always-on | Different |
| Explainability | Skill selection is interpretable | NN output is opaque | hrl-nav advantage |
| Vehicle | Ground navigation | Compound gyroplane | Different domain |

## What REDACTED Can Borrow

### 1. Autorotation ↔ Powered Transition (Post-P9)
REDACTED has two natural "modes":
- **Autorotation mode**: rotor0 unpowered, front rotors provide forward thrust, lift from autorotation
- **Powered mode**: rotor0 at hover RPM, front rotors provide differential control

Current approach: single policy handles both modes (concept-note §5 says "no discrete mode switches in the NN").

**HRL alternative**: Train two low-level policies (autorotation, powered) + one high-level policy that selects between them. The high-level policy could learn the transition timing.

**Risk**: Concept-note §5 explicitly says "no discrete mode switches in the NN." The high-level policy IS a mode switch. This conflicts with the canonical spec.

**Mitigation**: The high-level policy could output a continuous blending weight α ∈ [0,1] instead of a discrete switch: `action = α * Policy_auto(obs) + (1-α) * Policy_powered(obs)`. This is the cc-DRL convex combination approach (see `drl-flight-control` skill, Reference 1).

### 2. Explainability via Skill Attribution
If REDACTED logs which "behavior pattern" the NN is exhibiting (e.g., "climbing", "cruising", "turning"), this provides pilot-readable telemetry. Not a separate policy — just a classifier on top of the NN's observation-action mapping.

### 3. Diverse Reward Training
hrl-nav trains multiple policies with diverse rewards simultaneously. For REDACTED, this could mean:
- Train P1-P9 policies in parallel (instead of sequentially)
- Use the best-performing policy for each phase
- Blend policies at phase transitions

**Risk**: More computationally expensive. Sequential curriculum is simpler and already designed.

## When to Use This Approach

| Scenario | Use HRL? | Reason |
|----------|----------|--------|
| P1-P9 sequential curriculum | No | Sequential is simpler and matches physics |
| Autorotation↔powered transition | Maybe post-P9 | If single policy can't handle both modes |
| Multi-condition robustness | Maybe post-P9 | If NN fails in wind/rain/payload variations |
| Explainability requirement | Yes (classifier only) | Add skill classifier on top of existing NN |
| Certification | Maybe | Hierarchical policies may be easier to verify than monolithic |

## Related Skills
- `drl-flight-control`: cc-DRL convex combination (Reference 1) — similar multi-policy blending
- `curriculum-learning-robotics`: Sequential curriculum (REDACTED's current approach)
- `flycraft-curriculum`: Goal-conditioned curriculum for fixed-wing