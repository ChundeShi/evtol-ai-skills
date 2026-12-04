---
name: aerial-gym-parallel
---

## Context
Same NTNU-ARL team as the upstream PX4-NN work (Kulkarni, Rehberg, Alexis). Aerial Gym provides Isaac Gym-based parallel simulation (4096 envs) that can compress 2M-step training from hours to minutes. The TFLite conversion pipeline here is the prototype for `convert_surgery.py`.

## Local Path
`~/REDACTED/skills/aerial-gym-parallel/repo/`

## Key Files

| File | Purpose |
|---|---|
| `aerial_gym/` | Core simulator: multi-rotor physics, GPU-parallel stepping |
| `aerial_gym/controllers/` | Controller wrappers (including NN policy deployment) |
| `scripts/training_scripts/` | Training launch configs |
| `conversion/` | TFLite conversion — upstream of `convert_surgery.py` |

## Actionable Patterns
1. **Parallel env API**: Study `aerial_gym`'s env interface — 4096 parallel envs is the target scale. Our current 8-env SB3 setup is 500× slower.
2. **TFLite pipeline**: Their `policy → .tflite → PX4` conversion is the prototype for `convert_surgery.py`. Compare for correctness.
3. **Underactuated/overactuated support**: Aerial Gym supports arbitrary rotor counts and configurations — directly applicable to REDACTED's 5-rotor compound layout.

## Limitations
- Requires NVIDIA GPU + Isaac Gym (verify compatibility with aarch64 + M1000)
- Not a drop-in replacement for Gazebo SITL — it's a training accelerator, not a deployment sim

## References
- ICRA 2025: "Aerial Gym — Isaac Gym Simulator for Aerial Robots"
- https://github.com/ntnu-arl/aerial_gym_simulator
