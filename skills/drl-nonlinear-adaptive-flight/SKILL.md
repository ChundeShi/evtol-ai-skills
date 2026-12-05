---
name: drl-nonlinear-adaptive-flight
trigger: evaluating adaptive flight control, model-based RL, MRAC+NN hybrid, comparing SAC alternatives, uncertain dynamics handling
priority: medium
---

# DRL-based Nonlinear Adaptive Flight Control

## Source
**Paper**: Beňo, "Deep RL based Nonlinear Adaptive Flight Control", Honours Programme Bachelor Thesis, 2023
**Repo**: https://github.com/AdrianBeno/DRL-based-Nonlinear-Adaptive-Flight-Control
**Note**: Repo contains only CITATION.cff — code not yet published. Reference is conceptual.

## Key Concept: Adaptive NN Flight Control
Combines Model Reference Adaptive Control (MRAC) with DRL to handle uncertain flight dynamics:
- Traditional MRAC: adapts controller parameters online to match a reference model
- DRL enhancement: NN learns the adaptation law instead of hand-designed update rules
- Handles nonlinear uncertainties that linear MRAC cannot


|-----------|-------------|----------|-------|
| Uncertainty | Parametric uncertainty in dynamics | Full coupling uncertainty (5→6 underactuation) | Both face unknown dynamics |
| Vehicle | Generic fixed-wing | Compound gyroplane | Different vehicle class |


2. **Reference model design**: Even without MRAC, defining a reference model (desired closed-loop dynamics) could improve reward shaping — the reward penalizes deviation from reference model behavior.


- The 5→6 underactuation prevents clean separation into baseline + adaptive
- Online adaptation at 50Hz in C++ is computationally risky for a manned aircraft
- The curriculum approach (P1-P9) handles uncertainty through progressive training, not online adaptation

**Consider post-P9**: If the trained NN fails to handle wind gusts or payload changes, an adaptive outer loop could be added.

## Related Skills
- `drl-flight-control`: SAC fault-tolerant Cessna Citation (primary reference)
- `sac-training-deep-dive`: SAC training diagnostics
- `drl-safety-verification`: Formal verification for DRL controllers