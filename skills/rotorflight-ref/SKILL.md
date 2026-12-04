---
name: rotorflight-ref
description: Rotorflight — single-rotor helicopter flight controller (Betaflight 4.3 fork). Reference for rotor-head mixing, no-flybar (FBL) control, 3D aerobatics. REDACTED's main rotor is single-rotor autogyro-style.
---

# Rotorflight Reference

## Overview
- Dedicated single-rotor helicopter FC, based on Betaflight 4.3
- Focus: 3D aerobatics, flybarless (FBL) control

## Key features
- Rotor-head mixing (swashplate servos → rotor pitch)
- FBL (flybarless) rate/attitude control
- No cyclic input for REDACTED (fixed-pitch gimbal) — but the mixing and
  FBL stability concepts apply

## Relevance to REDACTED
- REDACTED main rotor: single rotor, fixed-pitch, gimbal (NOT swashplate)
- The FBL attitude stabilization concept maps to the LQR flap observer
- Autorotation support concepts

## Status
- Reference only. REDACTED uses NN + LQR (ADR-010), not Betaflight-style PID
