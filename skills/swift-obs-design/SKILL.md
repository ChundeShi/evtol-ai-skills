---
name: "swift-obs-design"
description: "Swift (UZH) observation design pattern: adding motor RPMs and last_action to NN observation. Invoke when modifying observation space, fixing actuator-blindness, or improving sim-to-real transfer."
---

# Swift Observation Design Pattern

## Source
UZH RPG "Swift: On-board Agile Drone Racing via Deep RL" (Science Robotics, 2023)
https://github.com/uzh-rpg/agile_flight

## The Problem
REDACTED's 19D observation is missing actuator state:
```
obs = [pos_err(3), vel(3), quat(4), ang_vel(3), target_vel(3), target_ang_vel(3)]
```
The NN is blind to:
- Actual motor RPMs (motor lag: tau_up=0.2s, tau_down=0.4s)
- What it commanded last step (cannot learn temporal dynamics)
- Rotor stall (omega0 < 12 rad/s)

## The Swift Pattern (26D)
```
obs = [pos_err(3), vel(3), quat(4), ang_vel(3),
       motor_speeds(5),      // Actual rotor RPMs
       last_action(5),       // Previous NN output
       target_vel(3), target_ang_vel(3)]
```

## Implementation

### Step 1: Add to training env (`heli_1seat_env.py`)
```python
def _get_obs(self):
    motor_rpm = self._motor_rpm  # [omega0, omega1..4]
    last_action = self._last_action if hasattr(self, '_last_action') else np.zeros(5)
    return np.concatenate([
        self.pos_err, self.vel, self.quat, self.ang_vel,
        motor_rpm, last_action,
        self.target_vel, self.target_ang_vel
    ])
```

### Step 2: Add to C++ observation (`mc_nn_control.cpp`)
```cpp
// obs[19..23] = motor_rad_s[0..4] normalized
for (int i = 0; i < 5; i++) {
    _input_data[19 + i] = motor_rad_s[i] * kObsInvStd[19 + i];
}
// obs[24..28] = _last_action[0..4] normalized
for (int i = 0; i < 5; i++) {
    _input_data[24 + i] = _last_action[i] * kObsInvStd[24 + i];
}
```

### Step 3: Latency compensation (Swift pattern)
Swift predicts state tau steps ahead to account for compute+actuator delay:
```python
# In env: add predicted state to observation
tau = int(0.02 / self.dt)  # 20ms compute delay / physics dt
predicted_state = self._predict_state(tau)
```

## Key Insight
Every successful RL-to-real drone project (Swift, ACRO, Neuroflight) includes motor RPMs and last_action in the observation. REDACTED is the only one that doesn't — this is why the NN cannot learn to compensate for motor lag.

## Impact
- NN gains awareness of actuator state (fixes "blind to own thrust" problem)
- NN can compensate for motor lag (tau_up=0.2s, tau_down=0.4s)
- NN can detect rotor stall internally (no external safety layer needed)
- First positive reward appears earlier in training
