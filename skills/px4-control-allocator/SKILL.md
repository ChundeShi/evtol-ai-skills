---
name: "px4-control-allocator"
description: "Proper PX4 Control Allocator integration to fix the uORB actuator_motors race condition. Invoke when mc_nn_control outputs are overwritten by control_allocator, or when designing the NN→motor mapping pipeline."
---

# PX4 Control Allocator Integration

## Source
PX4 Control Allocator: `PX4-Autopilot/src/modules/control_allocator/`
Actuator Effectiveness: `PX4-Autopilot/src/modules/control_allocator/matrices/`

## The Problem
REDACTED's current pipeline:
```
mc_nn_control (50 Hz) → actuator_motors ← control_allocator (250 Hz)
```
Both publish to `actuator_motors`. The `control_allocator` overwrites NN commands at 250 Hz. Current workaround: `.post` script stops `control_allocator` after boot — brittle and not a proper solution.

## The Solution
Use PX4's standard control allocation pipeline:
```
mc_nn_control (50 Hz) → vehicle_thrust_setpoint + vehicle_torque_setpoint
                              ↓
                     control_allocator (250 Hz) → actuator_motors
```
The NN publishes thrust/torque setpoints (like a PID controller would). The control allocator handles the mapping to individual motors — including saturation, prioritization, and failure handling.

## Architecture

### Current (broken)
```
NN → motor_rad_s[0..4] → PublishOutput() → actuator_motors
                                              ↑
                         control_allocator ───┘ (overwrites!)
```

### Proposed (correct)
```
NN → thrust/torque setpoints → control_allocator → actuator_motors
       [Fz, Mx, My, Mz]          (geometry-based)     (sole publisher)
```

## Implementation

### Step 1: NN outputs thrust/torque instead of RPM
```python
# In training env: action space becomes [Fz, Mx, My, Mz]
# instead of [omega0, omega1..4]
action = model.predict(obs)
thrust = action[0]  # N
torque = action[1:4]  # N·m
```

### Step 2: Publish via PX4 setpoint topics
```cpp
// mc_nn_control.cpp: publish to vehicle_thrust_setpoint + vehicle_torque_setpoint
vehicle_thrust_setpoint_s thrust_sp{};
thrust_sp.xyz[2] = nn_output[0];  // Fz
_thrust_setpoint_pub.publish(thrust_sp);

vehicle_torque_setpoint_s torque_sp{};
torque_sp.xyz[0] = nn_output[1];  // Mx
torque_sp.xyz[1] = nn_output[2];  // My
torque_sp.xyz[2] = nn_output[3];  // Mz
_torque_setpoint_pub.publish(torque_sp);
```

### Step 3: Configure control allocator
```
# In airframe: set CA_METHOD=2 (pseudo-inverse with saturation)
param set CA_METHOD 2
param set CA_AIRFRAME 2  # Custom airframe
```

## Benefits
- Eliminates uORB race condition permanently
- Leverages PX4's battle-tested saturation handling
- Automatic failure detection and reallocation
- Standard PX4 architecture — easier to maintain and certify
- Control allocator's geometry-based mixing catches the "sway = yaw" bug automatically

## Migration Path
1. Train NN with thrust/torque action space (requires env change)
2. Implement thrust/torque publishing in mc_nn_control.cpp
3. Configure control_allocator with REDACTED geometry
4. Remove `control_allocator stop` from .post script
5. Verify in SITL: NN outputs thrust/torque → allocator produces motor commands → same flight behavior
