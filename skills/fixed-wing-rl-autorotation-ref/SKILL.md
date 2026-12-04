---
name: fixed-wing-rl-autorotation-ref
description: Fixed-wing RL training references applicable to REDACTED autorotation — energy-management RL (dynamic soaring), GPU-accelerated FDM platforms (NeuralPlane), curriculum-guided staged training, JSBSim-based envs, and RL+classical hybrid architectures. USE FOR: autorotation descent/glide path learning, energy-state observation design, staged curriculum for autorotation phases, GPU-parallel training infrastructure.
trigger: autorotation reward/obs design, energy management terms, curriculum staging for descend/land phases, GPU-parallel training, fixed-wing RL patterns
priority: medium
---

## Context

REDACTED autorotation = UNPOWERED main rotor energy management (rotor RPM
sustained by airflow = forward_speed + descent_rate per AutorotationMotorModel).
Fixed-wing RL research is directly relevant because BOTH are energy-
management problems over a glide path. This skill catalogs the most
applicable fixed-wing RL work and how to use it.

## Priority picks for REDACTED autorotation

### 1. Dynamic soaring RL — energy management (HIGHEST VALUE)
**Paper**: "Human-in-the-loop reinforcement learning for dynamic soaring" (2025)
Integrates trajectory planning + control into a single system for sustained
unpowered flight. Dynamic soaring extracts energy from wind shear; autorotation
extracts energy from descent airflow. **Mathematically isomorphic** — same
energy-state dynamics, same "manage total energy to maintain rotor RPM" problem.

**Apply to REDACTED**:
- Rewrite descend/land reward as ENERGY-STATE tracking, not just vz tracking:
  `E_total = m·g·z + ½·m·v² + ½·I·Ω²` (gravitational + kinetic + rotor rotational)
- Reward maintaining `Ω ≈ 27.5 rad/s` (autorotation sustain) as a FUNCTION of
  descent path, not a constant — the rotor stores energy from the descent
- The NN should learn the OPTIMAL glide path (like the SAE 2026 OCP-equivalent
  trajectories in `autorotation-rl` skill) rather than a fixed vz=-1 m/s

### 2. Energy-state observation (from thermal updraft RL)
**Paper**: "Incorporating Pitching Moment Observation in RL for Enhanced Thermal
Updraft Exploitation by Fixed-Wing UAVs" (2025)
Adding an energy-related state to the observation improved updraft exploitation.

**Apply to REDACTED**: add explicit energy terms to the 26-D obs:
- `rotor_energy = ½·Izz·Ω²` (or just Ω — already in obs[19])
- `total_energy_rate = d/dt(m·g·z + ½·m·v²)` — the NN can see whether the
  descent is building or draining rotor RPM
- C++ parity: obs[26:] if added — must match env exactly (AGENTS.md parity rule)

### 3. NeuralPlane (NeurIPS 2024) — GPU-accelerated FDM
**URL**: `https://github.com/xuecy22/NeuralPlane`
Layered architecture (Control/Planning/SingleCombat/MultiCombat), GPU-parallel
flight dynamics (~0.2s per million-step sim). Cessna 172P/F16 models.

**Apply to REDACTED**:
- Our env is CPU torch batched (16 envs, ~115 fps). NeuralPlane shows GPU
  parallelization path if we need 1000+ envs for autorotation curriculum
- Layered Control + Planning architecture is the model for curriculum stages:
  Stage 1 taxi → Stage 2 takeoff → Stage 3 autorotation cruise → Stage 4
  vertical descend/land

### 4. Curriculum-guided RL for fixed-wing autopilots
**Paper**: "A curriculum-guided and explainable RL framework for fixed-wing UAV
autopilots" (Eng. Appl. Artif. Intell., 2026)
Serialized PPO + difficulty-coefficient matrix to solve sparse-reward
convergence. Validated in JSBSim.

**Apply to REDACTED**: this is the formal version of our curriculum approach
(iter189-190). The difficulty matrix idea maps directly:
- Difficulty 0: hover trim only (direct-command 500k achieved this)
- Difficulty 1: forward taxi (iter189 bonus — in progress)
- Difficulty 2: takeoff commitment (iter183 reward exists)
- Difficulty 3: autorotation cruise at vz=0
- Difficulty 4: vertical ascend/descend/land (energy management)

### 5. Gym-JSBSim — JSBSim FDM environment
**URL**: `https://github.com/anhnt2407/gym-jsbsim`
17-D continuous state (position/attitude/velocity), Cessna172P/F15/A320 tasks
(HeadingControl, TurnHeadingControl). Optional FlightGear visualization.

**Apply to REDACTED**: state space definition reference for our 26-D obs design
and for a JSBSim-based high-fidelity autorotation validation env (complementary
to Gazebo SITL).

### 6. TensorAeroSpace — PyTorch + Gymnasium aero framework
**URL**: `https://github.com/TensorAeroSpace/TensorAeroSpace`
12+ full 6-DoF aircraft models (B-747, X-15, Skywalker X8), 20+ control
algorithms (PPO/SAC/DDPG/MPC/PID/ADP), FAULT INJECTION (surface loss, engine
failure).

**Apply to REDACTED**: the fault/damage injection pattern is directly useful
for autorotation EMERGENCY training — train the NN on main-rotor power loss
mid-cruise (the future safety case in `autorotation-rl`). Pure NumPy core
matches our lightweight env philosophy.

### 7. Data-efficient attitude control (field experiments)
**Paper**: "Data-Efficient Deep RL for Attitude Control of Fixed-Wing UAVs:
Field Experiments" (IEEE TNNLS, 2023)
RL attitude controller validated in real flight; smooth actuator outputs even
for aggressive maneuvers.

**Apply to REDACTED**: reward design for smooth actuator outputs (small action
delta penalty) — relevant to autorotation where rotor RPM changes must be
gentle (transient reaction torque F27/F28).

### 8. TD3-NDI hybrid — RL + classical complement
**Paper**: "TD3 Agent-Based Nonlinear Dynamic Inverse Control for Fixed-Wing
UAV Attitudes" (2025)
TD3 RL agent + NDI inner loop for robustness under model uncertainty.

**Apply to REDACTED**: matches our RL + LQR safety-layer hybrid (ADR-010).
Confirms the hybrid pattern used in `indi-lqr-hybrid` / `two-wheeled-leg-rough-terrain`.

## Templates / local copies

- `~/REDACTED/template/rotorpy/` — Python multirotor gym env, batch dynamics,
  domain randomization (cloned earlier). Candidates for porting to autorotation
- `~/REDACTED/template/RL_CrossCountrySoaring/` — soaring RL (energy management)
- NeuralPlane / Gym-JSBSim / TensorAeroSpace — NOT cloned yet; clone on demand
  for GPU-parallel or fault-injection work

## Cross-references

- `autorotation-rl` — helicopter autorotation descent (SAE 2026)
- `rotorcraft-rl-control` — NCKU gyrocopter DDPG (IEEE TCyb 2022), the only
  direct autogyro RL baseline
- `curriculum-heli` / `curriculum-learning-robotics` — staged training
- `heli-gym-template` — direct-command env template (iter185)
- `evtol-transition-rl` — transition flight RL
