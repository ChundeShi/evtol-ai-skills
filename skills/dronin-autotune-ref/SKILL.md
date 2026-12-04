---
name: dronin-autotune-ref
description: dRonin open-source flight controller — helicopter support with auto-tune (autotune) algorithm and state estimation. Reference for REDACTED's LQR fallback auto-tuning and state estimation.
---

# dRonin Autotune Reference

## URLs
- GitHub: https://github.com/d-ronin/dRonin
- Official: http://dronin.org/

## Value for REDACTED
- **Autotune**: automatically tunes control gains from flight data — could
  auto-tune the LQR fallback (MC_NN_DIRECT=0) gains
- **State estimation**: mature complementary/Kalman filtering

## Key files
- Autotune module: `src/modules/autotune/`
- Attitude control: `src/modules/attitude_control/`

## Status
- Reference only (P2). Not implemented.
- The LQR gains are currently fixed (design_lqr.py, iter115h).
