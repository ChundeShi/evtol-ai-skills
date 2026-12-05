---
name: drl-flight-control
trigger: editing train_sac.py, heli_1seat_env.py reward/init, curriculum phase design, algorithm selection, inner/outer loop architecture
priority: medium
---

# DRL Flight Control References (10 papers)


## Relevance Ranking

| # | Paper | Topic | Relevance | When Useful |
|---|-------|-------|-----------|-------------|
| 7 | Fault-tolerant SAC Citation | SAC + inner/outer + fault tolerance | **HIGH** | Immediately (read training code) |
| 5 | PPO+attention+residual+curriculum | Curriculum + residual + imitation | **MEDIUM-HIGH** | P1-P9 curriculum design |
| 2 | Safe DRL aerospace | Neural Lyapunov, k-induction | **MEDIUM** | P4+ (safety verification) |
| 4 | TD3 Lat-Dir UAV | PID-inspired NN + LQG reward | **MEDIUM** | P5/P7 (lateral-directional) |
| 1 | cc-DRL morphing quadrotor | Convex-combined multi-mode | **LOW** | Far future (post-P9 multi-policy) |
| 3 | DRL-RNP navigation | RNP approach procedures | **LOW** | Not applicable (navigation, not control) |
| 8-10 | Not accessible | — | ? | — |

## Reference 7 (BEST MATCH): Fault-Tolerant DRL for Cessna Citation 500
**URL**: https://github.com/killian-3180/fault-tolerant-flight-control-drl
**Paper**: Dally, "Deep Reinforcement Learning for Flight Control", AIAA SciTech 2022, doi:10.2514/6.2022-2078, arXiv:2202.09262

### Stack Alignment
|-----------|-------------|----------|-------|
| Algorithm | SAC | SAC | ✅ Same |
| Framework | stable-baselines | stable-baselines3 | ✅ Same lineage |
| Vehicle | Manned jet | Manned compound gyroplane | ✅ Both manned |
| Safety | Fault-tolerant control | NEVER disarm while airborne | ✅ Both need failsafe |
| Architecture | Inner(attitude) + Outer(position) | Single NN 5D output | ⚠️ Different — see below |
| Deploy | Python sim | C++ ManualInference SITL | ⚠️ Different |

### Architecture: Inner/Outer Loop Decomposition
- **Inner loop**: attitude controller (roll/pitch/yaw rates → control surface deflections)
- **Outer loop**: position/velocity controller (position error → desired attitude rates)
- Trained separately, then composed


However, the layered concept is worth revisiting post-P9: a verified inner-loop (attitude stabilization) with an outer-loop (navigation) could be more certifiable than a single monolithic policy.

### What We Can Borrow
- SAC hyperparameters: lr=3e-4, batch=256, buffer=1M (matches our config)
- Training pipeline: separate training scripts for inner/outer → model for P1-P9 phase scripts
- Fault tolerance: train with random actuator failures → model for motor-out scenarios (P8/P9 engine-out autorotation)
- GUI test interface for rapid evaluation

### Code Structure
```
fault_tolerant_flight_control_drl/
├── fault_tolerant_flight_control_drl/   # Main package
│   ├── inner_loop_controller.py         # SAC attitude controller
│   ├── outer_loop_controller.py         # SAC position controller
│   └── environment.py                   # CitAST high-fidelity sim
├── tests/
│   ├── train_inner_loop.py
│   ├── train_outer_loop.py
│   └── test_all.py                      # GUI test interface
└── environment.yml                      # Conda env
```

## Reference 5: PPO + Attention + Residual + Imitation + Curriculum
**Paper**: ScienceDirect, doi:10.1016/j.ast.2025.1015838 (S1270963825005838)
**Algorithm**: PPO with multiple enhancements

### Key Techniques
- **Curriculum learning**: progressive difficulty increase — directly applicable to P1-P9
- **Imitation learning**: pre-train from expert demonstrations — could bootstrap from PID baseline
- **Attention mechanism**: focus on relevant observation dimensions — may help with 19-dim obs

- P1-P9 curriculum = progressive difficulty (already designed)
- front_trim + action*30 = residual policy (already implemented)
- The paper formalizes this pattern and may have better reward shaping strategies

**When to use**: When designing P1-P9 reward functions and curriculum transitions.

## Reference 4: TD3 Lat-Dir UAV Control
**Paper**: ICAS 2022, paper ICAS2022_0065
**Algorithm**: TD3 with PID-inspired network structure

### Key Technique: PID-Inspired Network Architecture
Instead of a generic MLP, the network architecture mimics PID structure:
- Proportional branch: direct state → action mapping
- Integral branch: accumulated error → action correction
- Derivative branch: rate of change → damping


### LQG-Weight Reward Design
Uses Linear Quadratic Gaussian optimal control weights to shape the reward function:
- Weight states by their control importance (from LQG solution)
- Provides principled reward scaling instead of manual tuning


## Reference 2: Safe and Reliable Training of Aerospace Controllers
**Paper**: Mandal et al., arXiv:2407.07088
**Topic**: Formal verification for DRL aerospace controllers

### Key Techniques
- **k-induction**: Prove safety properties hold for all reachable states
- **Neural Lyapunov Barrier certificates**: Prove stability + safety simultaneously
- **Reachability analysis**: Compute set of all reachable states

**When to use**: Post-P9, for manned aircraft certification. See `drl-safety-verification` skill for details.

## Reference 6: DRL for Nonlinear Fixed-Wing Control
**Paper**: Springer Nonlinear Dynamics, doi:10.1007/s11071-023-08725-y
**Topic**: NN replaces gain scheduling for nonlinear flight dynamics

### Relevance

## Reference 1: cc-DRL for Morphing Quadrotor
**Paper**: Yang, Wu, Wang, arXiv:2408.13054
**Algorithm**: PPO (per mode) + convex combination

### Potential Application (Far Future)
`action = α * Policy_A(obs) + (1-α) * Policy_P(obs)` where α depends on rotor0 command.

**Defer** — current single-policy + curriculum approach should be tried first.

## Reference 3: DRL-RNP Navigation
**Paper**: MDPI Sensors, doi:10.3390/s22176475
**Topic**: DRL for Required Navigation Performance approach procedures

**Not applicable** — this is about navigation procedure compliance, not flight control.


|----------|---------------------|--------|
| Single SAC policy (current) | **Yes** | Learns full 5→6 coupling, curriculum guides learning |
| Inner/outer loop decomposition | **No** | 5→6 underactuation prevents axis decoupling |
| Convex-combined policies | **Maybe later** | Could blend autorotation + powered policies, but premature |
| PPO instead of SAC | **No** | Sample efficiency too low for 22+ failed runs |
| TD3 instead of SAC | **Backup only** | Less exploration, similar sample efficiency |
| PID-inspired NN (Ref 4) | **Maybe P5/P7** | Inductive bias for lateral-directional, but adds complexity |

## Actionable Takeaways
1. **Stay with SAC** — validated by fault-tolerant Cessna work (same hyperparams)
3. **Clone #7 Citation repo** — read `train_inner_loop.py` and `train_outer_loop.py` for SAC config comparison
5. **PID-inspired NN** (Ref 4) — consider for P5/P7 lateral-directional if standard MLP struggles
6. **Fault tolerance** — borrow from Citation for motor-out scenarios (P8/P9 engine-out autorotation)
7. **cc-DRL blending** — consider for autorotation↔powered transition if single policy fails
