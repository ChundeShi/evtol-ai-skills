---
name: "mavsdk-sitl-test"
description: "Automated SITL regression testing using MAVSDK. Invoke when verifying SITL behavior, writing regression tests, or setting up CI for flight testing."
---

# MAVSDK Automated SITL Testing

## Source
MAVSDK: https://github.com/mavlink/MAVSDK
PX4 Integration Tests: https://github.com/PX4/PX4-Autopilot/tree/main/test

## The Problem
REDACTED has zero automated tests. Every bug (yaw inversion, land detector false positive, pitch flip, tumbling) was found through manual SITL flights. Regression testing is impossible without automation.

## The Solution
MAVSDK (Python) provides a programmatic interface to:
- Start SITL with specific parameters
- Arm, takeoff, command velocity/attitude
- Monitor telemetry streams
- Assert expected behavior
- Generate test reports

## Implementation

### Test 1: Arm and Basic Health
```python
import asyncio
from mavsdk import System
from mavsdk.action import ActionError

async def test_arm_and_health():
    drone = System()
    await drone.connect(system_address="udp://:14540")
    
    async for state in drone.core.connection_state():
        if state.is_connected:
            break
    
    # Arm
    await drone.action.arm()
    await asyncio.sleep(2)
    
    # Check telemetry
    async for telemetry in drone.telemetry.armed():
        assert telemetry, "Not armed after arm command"
        break
    
    # Check NN health
    async for nn in drone.telemetry.neural_control():
        assert nn.nn_healthy, "NN not healthy"
        assert nn.inference_time < 50000, f"Inference timeout: {nn.inference_time}"
        break
    
    await drone.action.disarm()
```

### Test 2: Hover Stability
```python
async def test_hover_stability():
    # Arm, takeoff to 10m
    await drone.action.arm()
    await drone.action.set_takeoff_altitude(10.0)
    await drone.action.takeoff()
    await asyncio.sleep(15)  # Wait for stable hover
    
    # Check attitude for 5 seconds
    for _ in range(50):
        async for attitude in drone.telemetry.attitude_euler():
            assert abs(attitude.roll_deg) < 10, f"Roll {attitude.roll_deg} > 10°"
            assert abs(attitude.pitch_deg) < 10, f"Pitch {attitude.pitch_deg} > 10°"
            break
        await asyncio.sleep(0.1)
    
    await drone.action.land()
```

### Test 3: Yaw Direction
```python
async def test_yaw_direction():
    # Right stick right → vehicle yaws RIGHT (clockwise from above)
    # This test caught the yaw inversion bug
    await drone.action.arm()
    await drone.manual_control.set_manual_control(
        x=0, y=0, z=0.5, r=500  # r=500 → yaw right
    )
    await asyncio.sleep(2)
    
    async for attitude in drone.telemetry.attitude_euler():
        assert attitude.yaw_rate > 0, f"Yaw rate {attitude.yaw_rate} should be positive"
        break
```

## Test Suite Structure
```
tests/
  test_arm.py          # Arm/disarm, health check
  test_hover.py        # Hover stability, attitude bounds
  test_yaw.py          # Yaw direction, rate
  test_takeoff.py      # Runway takeoff sequence
  test_land.py         # Vertical landing
  test_autorotation.py # Autorotation entry/exit
  conftest.py          # SITL fixture, shared setup
```

## CI Integration
```yaml
# .github/workflows/sitl_test.yml
- name: SITL Regression Tests
  run: |
    make px4_sitl gazebo-classic_REDACTED &
    sleep 30
    python -m pytest tests/ -v --timeout=120
```

## Key Parameters
| Parameter | Value | Reason |
|-----------|-------|--------|
| Connection timeout | 30s | SITL boot time |
| Hover stabilization | 15s | NN needs time to settle |
| Test timeout | 120s | Per test max duration |
| Assert tolerance | 10° | Attitude bounds for stable hover |
