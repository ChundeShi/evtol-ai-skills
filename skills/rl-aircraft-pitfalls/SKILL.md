---
name: "rl-aircraft-pitfalls"
description: "Checklist of RL aircraft training pitfalls (reward, obs, action, sim2real, safety, deployment). Invoke before starting new training run, when debugging SITL crashes, or when designing reward/obs/action spaces."
---

# RL Training for Aircraft: Key Pitfalls & Mitigations

Structured checklist for aircraft-RL (multirotor / fixed-wing / 6-DOF). Use as
a pre-flight checklist before every training run and when debugging SITL
crashes. Source: `~/Downloads/pitfalls.md`.

## 1. Reward function failures (most frequent root-cause)

### Pitfalls
1. **Sparse reward**: Only give big reward at goal, no intermediate shaping.
   Agent gets almost-zero feedback, learns nothing or random behavior.
2. **Reward hacking / specification gaming**: Agent exploits reward formula
   instead of your true objective — oscillate violently to minimize error,
   dive-crash to get close-position reward, hold extreme attitude to game
   numeric terms.
3. **Poor weight balancing**: One term dominates (position error too high →
   jerky; smoothness too high → sluggish).
4. **Missing penalties**: No penalty for high angular rates, actuator
   saturation, stall, excessive thrust change rate. Sim accepts infinite jerk;
   real aircraft cannot.
5. **Episode termination mis-designed**: Terminate too early (cuts useful
   trajectories) or too late (agent keeps executing catastrophic behavior).

### Mitigations
- Dense shaping reward, keep final-goal bonus small.
- **Action-smoothness penalty** (penalize delta-action) + hard-state-bound
  termination (stall, overspeed, attitude limits).
- Normalize all reward components to similar magnitude.
- Evaluate with **task-agnostic metrics** (tracking RMSE, jerk, max angular
  rate, stall count) — do NOT trust only cumulative reward.

## 2. State & observation space mistakes

### Pitfalls
1. **Bad attitude representation**: Euler angles suffer gimbal-lock; raw
   quaternion can induce learning bias.
2. **Missing critical physical observables**: omit body-frame velocities,
   angular rates, actuator states → policy cannot observe dynamics coupling.
3. **Raw sensor noise absent in training**: No IMU noise, no estimation lag,
   no EKF drift → policy brittle on real hardware.
4. **Observations not normalized**: Mix large values (position ±1000) and
   tiny values (angular rate ±2). Poor gradient conditioning.
5. **Partial observability ignored**: Agent cannot see wind, aerodynamic
   disturbances; policy overfits perfect simulation states.

### Mitigations
- Prefer rotation-matrix for attitude input; avoid naive Euler angles for
  full-envelope flight.
- Normalize every observation to roughly [-1, +1].
- Inject simulated sensor noise, estimation delay, and wind turbulence
  **during training**, not only at test-time.
- Append short history buffer (past 2-4 observations) if state estimation
  lag exists.

## 3. Action-space design & actuator realism

### Pitfalls
1. Direct output raw motor PWM / servo angles as RL actions. Simulator
   allows instant jumps; real actuators have rate-limits, latency, saturation.
   Policy learned impossible control behavior, completely fails in reality.
2. Action-range mis-scaling: RL output [-1,1] incorrectly mapped to physical
   actuator limits, clipping happens asymmetrically.
3. Mix RL with low-level feedback loops incorrectly: inner-loop PID integrator
   winds-up while RL policy is active → violent spikes on switch.

### Mitigations
- RL outputs target angular-rates / collective thrust; keep well-tuned
  low-level controller underneath (hierarchical architecture).
- Apply actuator rate-limit and first-order dynamics inside simulation step
  during training.
- Reset / zero integrators whenever RL controller engages or disengages.
- Strictly verify action-mapping gain and offset (env↔C++ parity).

## 4. Sim-to-Real gap (dominant failure source when deploying)

### Pitfalls
1. Perfect simulation: no parameter noise, no aerodynamic uncertainty, no
   wind, no mass-change, no actuator nonlinearities. Works in sim, diverges
   on first real flight.
2. Training only at one operating point (one speed, one altitude). Cannot
   generalize across flight envelope.
3. State-estimator mismatch: simulation gives perfect ground truth; real
   flight uses noisy filtered estimates.

### Mitigations
- **Domain randomization during training**: randomize mass, inertia,
  aerodynamic coefficients, wind magnitude & direction every episode.
- Curriculum-learning: gradually increase disturbance strength.
- Train using estimated states (not ground truth) as agent input.
- Validation with real-flight logged data injected into simulator.

## 5. RL algorithm & training stability pitfalls

### Pitfalls
1. Hyper-parameter sensitivity: learning-rate, gamma, clip-epsilon, replay-
  buffer size badly tuned. Training oscillates, collapses, poor local optima.
2. Wrong discount factor γ: too high → unstable gradients; too low →
   greedy short-sighted, ignores long-term safety.
3. Off-policy (SAC/TD3) with too-small replay buffer for high-frequency
   flight dynamics, or on-policy PPO too-small rollout length.
4. Reward scale too large/small → critic saturates, value estimates explode.
5. Overfitting to training-distribution: great on initial conditions seen
   in training, fails for unseen initial states.

### Mitigations
- Always run multiple random-seed ablation runs.
- Clip reward; normalize advantages.
- Curriculum learning: start simple, expand envelope.
- Hold-out validation set: sample unseen initial conditions to monitor
  over-fitting.

## 6. Safety & hard physical constraints (aircraft-specific)

### Pitfalls
1. RL agent explores physically forbidden states in simulation: stall,
   overspeed, excessive AoA, structural load limits ignored. Agent learns
   to rely on behaviors real aircraft cannot survive.
2. No safety guardrails for deployment: pure end-to-end RL without fallback
   baseline controller. When policy diverges, you lose aircraft.
3. Fixed-wing specific: RL does not intrinsically understand stall; reward
   may incentivize high AoA. Simulation stall model may be oversimplified.

### Mitigations
- Hard episode termination when physical safety bounds violated (AoA,
  angular-rate, speed).
- Always include a fallback classical controller (PID / MPC). Use RL as
  correction / outer-loop, not full end-to-end for safety-critical flight.
- Penalize approaching stall boundaries, not just after stall happens.

## 7. Deployment integration pitfalls (PX4 / Gazebo / JSBSim workflow)

### Pitfalls
1. Mismatched timestep: RL policy runs at 20 Hz, flight-control loop at
   400 Hz, no anti-aliasing / interpolation.
2. Latency not modelled in simulation; real system communication delay
   causes oscillation or divergence.
3. Observation timestamp mis-alignment, state out-of-sync with action.
4. Policy network inference latency on-board computer too high, violates
   control loop timing budget.

### Mitigations
- Match simulation timestep to real-world control frequency; model
  communication & inference delay inside sim training loop.
- Profile on-board inference latency before flight test.
- Log full state-action traces for post-flight debugging.

## Quick rule-of-thumb summary

> Do not trust high cumulative reward in simulation. Always check jerk, rate
> saturation, stall count, tracking metrics.
>
> Never train without actuator dynamics + domain randomization.
>
> Prefer hierarchical: RL outputs set-points, classical controller executes
> low-level control. Always keep safety fallback.

## REDACTED-specific application

This project has hit several of these pitfalls directly:

| Pitfall | REDACTED instance | Fix applied |
|---------|-------------------|-------------|
| 1.4 Missing action-smoothness penalty | NN outputs oscillating wildly (iter33: cmd 0.52→0.76→0.23→neg) | Need action rate limiter |
| 2.4 Observations not normalized | inv_std=995 on zero-variance channels | Cap inv_std at 10.0 (F4) |
| 3.1 Action instant jumps | Front rotors 0→69.2 rad/s step | Need rate limiter |
| 4.1 Sim-to-real gap | Env uses pre-counterweight mass; SDF has counterweights | Updated env mass/inertia (iter31) |
| 4.3 State-estimator mismatch | stick_or_mean uses training mean at neutral stick | Use x=525/z=525 to bypass deadband |
| 6.1 Physically forbidden states | NN commands extreme yaw differential (right +70, left -13) | Diagonal equalizer (iter34) |
| 7.1 Mismatched timestep | Training at 50 Hz, SITL at 250 Hz | Verified parity |
