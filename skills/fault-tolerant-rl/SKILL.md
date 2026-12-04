---
name: fault-tolerant-rl
description: Fault-tolerant RL for single-rotor failure in multirotor aircraft — RL learns to compensate a lost rotor by re-allocating remaining thrust. REDACTED has 5 rotors (1 main + 4 front); a front-rotor failure or main-rotor power loss is a real emergency case (pairs with autorotation-rl). USE FOR: emergency-training curriculum, rotor-failure robustness, redundancy exploitation.
trigger: rotor failure, fault tolerance, actuator loss, emergency control, redundancy
priority: medium
---

## Context

Fault-tolerant RL (arXiv 2206.08912 "Fault-Tolerant Control with RL" + DRL
fault-diagnosis line): when a rotor fails, RL learns to re-allocate the
remaining rotors' thrust to maintain control (roll/pitch/yaw recovery).

REDACTED redundancy: 1 main rotor (autorotates) + 4 reversible front rotors.
A front-rotor failure leaves 3/4 authority; the B^+ allocation (REDACTED-parity
table) can partially compensate. A main-rotor power loss = autorotation
emergency (autorotation-rl skill).

## Apply to REDACTED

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
Verify the B^+ pseudoinverse (REDACTED-parity-table) still yields bounded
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
- Multi-rotor with symmetric redundancy (REDACTED's main rotor is
  fundamentally different from the 4 front rotors)

## Cross-references

- `autorotation-rl` — main-rotor power-loss descent
- `fixed-wing-rl-autorotation-ref` — energy management + fault injection
- `REDACTED-parity-table` — B^+ allocation, rotor tach obs
- `constrained-rl-safety` — trained-in safety constraints (fault envelope)
- `REDACTED-nn-protective-layers` — rate-unsafe layer (autorotation command)
