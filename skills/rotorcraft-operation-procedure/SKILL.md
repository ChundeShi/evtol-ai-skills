
**Synthesis (2026-10-30)** of the FAA Helicopter Flying Handbook (FAA-H-8083-21,
Ch08 Ground Procedures and Flight Preparations, Ch09 Basic Flight Maneuvers) and

## Sources
- FAA Helicopter Flying Handbook, FAA-H-8083-21 (Ch08, Ch09, Ch11)
- Autogyro/gyroplane flight-training practice (pre-rotation, runway takeoff roll)
- 10021_gz_pentacopter control law (the hybrID: S1 climb → S2 build → S3 cut+land)

## The Operational Phases (mimic these)

### 1. Pre-flight / read-only
- Confirm the plant, the controls, the params (never fly blind).

### 2. Engine/Rotor start — ROTOR ENGAGEMENT IS CONTROLLED, NOT INSTANT
- Helicopter: start the engine, engage the rotor via the clutch, bring the
  RPM up SLOWLY (the governor spools over tens of seconds). The rotor does NOT
  jump to flight RPM.
- Gyroplane: the pre-rotator spins the rotor up on the ground.
  the craft must STAY ON THE GROUND during the spin-up (armed = READY ONLY).
  **The engagement must not move or rotate the craft** (see Ground circling).

### 3. Ground checks — the heading must hold
- The rotor spin-up reaction torque must NOT yaw the craft on the wheels.
  If it does (the wheel contacts cannot hold it), the controller holds the
  heading with the front rotors (the ground yaw hold), or the spool is
  slowed so the reaction stays within the wheel friction.

### 4. Takeoff — COMMANDED, NOT AUTOMATIC
- The pilot raises the collective (helicopter) / advances the throttle + rolls
  (gyroplane) TO COMMAND the takeoff. Arming alone never lifts the craft.
  (the throttle ref above a deadband — the "raise the collective" equivalent).
  Armed = the rotors engaged + ready; lifted = the pilot commands.

### 5. Cruise / 6DOF — pilot in the loop
- The pilot flies the attitude/heading with the sticks (roll/pitch/yaw).

### 6. Approach / Landing — the autorotation descent
- The gyroplane autorotates; the flare (pitch up) arrests the descent.

### 7. Shutdown — disarm AFTER landing, never airborne
- Never disarm while airborne (the manned-aircraft failsafe).


1. **Armed ≠ flying.** On arming, the craft is READY-ONLY: the rotors may
   engage (spool) but the craft stays on the ground until the pilot commands
   the takeoff.
2. **Rotor engagement is controlled** (rate-limited spool), and during it the
   craft holds its heading (no ground circling).
3. **Takeoff is a pilot command** (the throttle ref above a deadband), not an
   automatic consequence of arming.
4. **Disarm only on the ground.**
5. The autonomous hybrid mission (S1→S2→S3) models the maneuver SEQUENCE
   (climb→build→cut→land) but the START and the CRUISE are pilot-gated.

## Enforcement (see the code)

- pentacopter_control PC_NN_EN branch: stage 0 = STANDBY (armed-only, rotor
  idle) → S1 (climb) on the pilot-throttle gate.
- The ground yaw hold (tuned) counters the spool reaction on the ground.
- Reversible: PC_NN_EN 0 = pure PID; the gates are params/defaults.
