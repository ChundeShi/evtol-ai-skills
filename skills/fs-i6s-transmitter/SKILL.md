---
name: fs-i6s-transmitter
description: FlySky FS-i6S RC transmitter hardware channel-to-stick binding reference (Mode 1/2/3/4). Verified against official manual page 19. Invoke when editing RC_MAP_* PX4 params, debugging joystick calibration, or questioning channel-vs-stick axis assumptions.
trigger: editing RC_MAP_THROTTLE, RC_MAP_YAW, RC_MAP_ROLL, RC_MAP_PITCH params; debugging joystick mapping in QGC; questioning whether CH3=LeftX or LeftY; proposing to swap default PX4 RC channel assignments
priority: high
---

# FlySky FS-i6S Transmitter — Hardware Reference

## Source of Truth

Verified against:
- **FlySky official manual** (manualslib.com page 19, "Sticks Mode" section)
- **FlySky official product page**: https://www.flysky-cn.com/i6s-jiemian

## Mode 2 (factory default, what REDACTED uses)

Per FS-i6S manual page 19, Mode 2 binds sticks as:

| Stick motion | Function | Output channel |
|--------------|----------|----------------|
| Left stick **Left/Right** (horizontal X) | Rudder → **yaw** | **CH4** |
| Left stick **Up/Down** (vertical Y, ratchet) | Throttle → **heave** | **CH3** |
| Right stick Left/Right (horizontal X) | Aileron → roll | **CH1** |
| Right stick Up/Down (vertical Y) | Elevator → pitch | **CH2** |

So the hardware channel-to-stick binding is fixed:
- **CH3 = Left Y** (vertical, throttle)
- **CH4 = Left X** (horizontal, rudder/yaw)
- **CH1 = Right X** (aileron/roll)
- **CH2 = Right Y** (elevator/pitch)

AUX knobs (CH5, CH6) are assigned via the FS-i6S "Functions" menu and are not fixed by Mode 2.

### Back buttons (BC, BD)

FS-i6S has two momentary push buttons on the back face:
- **BC** (left back, near left middle/ring finger) → **CH7**
- **BD** (right back, near right middle/ring finger) → **CH8**

These are momentary: value = 1.0 while pressed, 0.0 otherwise. Suitable
for mode toggles, momentary actions (e.g., reset, trigger), or modifier
(Shift) keys. REDACTED does NOT currently use BC/BD — pitch_att is on
the AUX1 knob (see REDACTED function assignment below). An earlier
design used BC as a surge↔pitch_att modifier but it was reverted because
latching surge prevented simultaneous surge + pitch_att control.

## Mode 1 / 3 / 4 differences (reference only — REDACTED uses Mode 2)

| Mode | Left X | Left Y | Right X | Right Y |
|------|--------|--------|---------|---------|
| 1    | Aileron (roll)    | Elevator (pitch) | Rudder (yaw)   | Throttle |
| 2    | Rudder (yaw)      | Throttle         | Aileron (roll) | Elevator (pitch) |
| 3    | Aileron (roll)    | Elevator (pitch) | Rudder (yaw)   | Throttle |
| 4    | Rudder (yaw)      | Throttle         | Aileron (roll) | Elevator (pitch) |

Note: Mode 1 = Mode 3, Mode 2 = Mode 4 (in FS-i6S firmware). The 4-option menu
exists for historical compatibility but only 2 distinct mappings are real.

## Why this matters for PX4

PX4's `RC_MAP_*` parameters tell PX4 which input channel carries which function.
With FS-i6S Mode 2, **PX4 defaults match the hardware binding directly**:

```bash
# PX4 defaults — match FS-i6S Mode 2 hardware binding:
param set RC_MAP_THROTTLE 3   # reads CH3 = Left Y (vertical F/B)
param set RC_MAP_YAW 4         # reads CH4 = Left X (horizontal L/R)
param set RC_MAP_ROLL 1        # reads CH1 = Right X
param set RC_MAP_PITCH 2       # reads CH2 = Right Y
```

### Two important distinctions

1. **Hardware binding** (fixed by FS-i6S Mode 2): which physical stick motion
   produces which channel's signal. This CANNOT be changed by PX4 params.
   - CH1 = Right X, CH2 = Right Y, CH3 = Left Y, CH4 = Left X

2. **Function assignment** (PX4 params): which channel carries which *function*
   (yaw, roll, throttle, pitch, aux1, aux2). This is fully configurable.

### REDACTED's custom function assignment (Jul 21)

REDACTED uses a NON-STANDARD function assignment that diverges from drone/heli
Mode 2 conventions. The hardware binding stays the same (FS-i6S Mode 2), but
the function-to-channel mapping is customized:

```bash
# REDACTED custom (see concept.txt §4.1 and rc-decoupled-6dof skill):
param set RC_MAP_THROTTLE 3   # CH3 = Left Y   → heave (matches default)
param set RC_MAP_YAW 1         # CH1 = Right X  → yaw (NON-DEFAULT: was 4)
param set RC_MAP_PITCH 2       # CH2 = Right Y  → surge (X translation)
param set RC_MAP_ROLL 6        # CH6 = AUX2 knob → roll (NON-DEFAULT: was 1)
param set RC_MAP_AUX1 5        # CH5 = AUX1 knob → pitch attitude (nose up/down)
param set RC_MAP_AUX2 4        # CH4 = Left X   → sway (NON-DEFAULT: was 6)
```

**Pilot rationale**: Right stick = heading (surge + yaw, like driving);
Left stick = translation (heave + sway); Knobs = sustained trim
(pitch_att + roll).

Pitch_att is on the AUX1 knob (not a stick) so that surge and pitch_att
can be commanded SIMULTANEOUSLY — required for P3 rotation while
accelerating, climb gradient changes, and flare. An earlier design used
the BC button as a surge↔pitch_att modifier on right Y, but it was
reverted because latching surge freezes it (can't dynamically adjust
surge while pitching up).

This is decoupled 6DOF — drone/heli conventions don't apply. See the
`rc-decoupled-6dof` skill for the full rationale and mixing formula.

### Historical mistakes to avoid

1. **Jul 20 swap** (RC_MAP_THROTTLE=4, RC_MAP_YAW=3): based on misreading
   channel-vs-stick axes. Wrong — produces opposite of intent. Reverted Jul 21.

2. **Confusing "swap params" with "swap sticks"**: swapping RC_MAP_THROTTLE
   and RC_MAP_YAW does NOT move the throttle/yaw functions to different
   sticks. It assigns throttle/yaw to whatever channels CH3/CH4 happen to
   carry — which under Mode 2 hardware binding is still Left Y / Left X.
   To move a function to a different STICK, change the RC_MAP_* param to
   point at a different CHANNEL (e.g., RC_MAP_YAW=1 puts yaw on Right X).

## Common confusion: channel vs. stick axis

The FlySky manual labels sticks by **function** (Rudder/Throttle/Aileron/Elevator),
not by axis (X/Y). The function-to-channel mapping is fixed by Mode 2:

- Rudder = yaw → CH4
- Throttle = heave → CH3
- Aileron = roll → CH1
- Elevator = pitch → CH2

**Mistake to avoid**: assuming "Mode 2 means CH3 = Left X" (horizontal).
That's incorrect — CH3 = Left Y (vertical) for throttle, CH4 = Left X
(horizontal) for yaw.

## When to invoke this skill

- Before changing any `RC_MAP_*` parameter
- When debugging unexpected control coupling (e.g., yaw stick also produces
  throttle command — usually indicates wrong channel mapping)
- When questioning whether the FS-i6S uses standard or custom binding
- When writing/updating concept.txt §4.1 channel assignment table
- When writing/updating `5230_gz_pentacopter` airframe RC_MAP_* params

## Cross-references

- `rc-decoupled-6dof` skill: REDACTED's 6DOF channel-to-function mapping
  (CH3→heave, CH1→yaw, CH2→surge, CH4→sway, CH5→pitch_att, CH6→roll)
- `concept.txt §4.1`: Project-level decoupled mapping spec
- `5230_gz_pentacopter`: Airframe init script that sets `RC_MAP_*` params
