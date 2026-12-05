---
name: fault-tolerant-rl
trigger: rotor failure, fault tolerance, actuator loss, emergency control, redundancy
priority: medium
---

## Context

Fault-tolerant RL (arXiv 2206.08912 "Fault-Tolerant Control with RL" + DRL
fault-diagnosis line): when a rotor fails, RL learns to re-allocate the
remaining rotors' thrust to maintain control (roll/pitch/yaw recovery).

table) can partially compensate. A main-rotor power loss = autorotation
emergency (autorotation-rl skill).


### 1. Rotor-failure curriculum (training-only)
Add a failure-injection mode to the env (TensorAeroSpace fault-injection
pattern, already in fixed-wing-rl-autorotation-ref):
- Randomly zero one front rotor's thrust mid-episode (e.g., 10% of episodes,
  random rotor, random time ≥ 10s)
- The NN must re-learn allocation for the 3-rotor configuration
- Verify: the NN keeps the vehicle upright + stable with one front rotor out

### 2. Main-rotor power loss (autorotation emergency)
Pair with autorotation-rl: mid-cruise main-rotor loss → the NN must manage
the autorotation descent (energy management, fixed-wing-rl-autorotation-ref).

### 3. B^+ allocation redundancy check
control with 3 front rotors. If the allocation saturates (roll authority
lost with R1/R3 pair out), document the envelope.

## Safety-layer interaction (AGENTS.md)

Fault tolerance must be TRAINED-IN (reward shaping: survival + stability
during failure episodes), NOT a post-hoc controller. This is compliant with
the 100%-NN rule — the NN learns the fault response, no PID fallback.

## NOT applicable

- Fault DIAGNOSIS classifiers (we don't need to detect the fault; the
  sensor-conditioned NN adapts from the obs change — the rotor tach obs
  [19:24] already reflects a dead rotor)
  fundamentally different from the 4 front rotors)

## Cross-references

- `autorotation-rl` — main-rotor power-loss descent
- `fixed-wing-rl-autorotation-ref` — energy management + fault injection
- `constrained-rl-safety` — trained-in safety constraints (fault envelope)
