---
name: "picogk-geometry-kernel"
description: "PicoGK open-source C# geometry kernel (Leap71, Apache-2.0) for generating 3D-printable rotorcraft parts from code. Invoke when implementing computational engineering for REDACTED hardware — blade/hub/housing generation, SDF mesh export."
---

# PicoGK Geometry Kernel for REDACTED Hardware

PicoGK ("peacock") — **Pico Geometry Kernel** — is LEAP 71's open-source (Apache-2.0) compact
computational-geometry library, the concrete tool behind the `computational-engineering-leap71`
methodology. Repo: github.com/leap71/PicoGK (C#, OpenVDB-based volumetric geometry).

This is a **tooling skill for the future hardware phase.** Not for the current SITL/control work.

## What It Is
- Compact, deliberately-reduced geometry instruction set for engineering applications.
- **Volumetric (OpenVDB)** representation: robust boolean operations (union/subtract/intersect)
  without mesh-cleanup hell — ideal for complex 3D-printable parts.
- Used at Leap71 for electric motors, heat exchangers, 3D-printed rocket engines, bio-inspired
  structures.
- Languages: 100% C#. Latest release v2.2 (Jun 2026).

## Library Structure (from repo)
| Folder | Purpose |
|--------|---------|
| `Base` | Core runtime / voxel field primitives |
| `Shapes` / `Contours` | 2D contour + 3D shape construction |
| `Numerics` | Vector math, transforms, mirroring |
| `IO` | CLI + file I/O (STL/OBJ mesh export) |
| `Library` | Higher-level reusable building blocks |
| `Utils` | Helpers |
| `Viewer` | Interactive viewer |
| `Internals` | Overhang warnings, runtime API |

## Why Volumetric (OpenVDB) for REDACTED Parts
- Rotor blades (twisted, tapered, with root fittings) and gimbal hubs (complex joint geometry)
  produce messy meshes if modeled as B-rep. Volumetric booleans stay robust.
- Direct path to 3D-printable solids (the representation is already a voxel field → slicer-friendly).

## REDACTED Use Cases (future hardware phase)
1. **Main rotor blade (12m, ct=1.987)** — parametric airfoil sections + twist + chord distribution
   → lofted solid → STL for printing AND Gazebo SDF `<visual>`/`<collision>` mesh.
2. **Front rotors (1m, ct=0.15)** — prop geometry, bidirectional-thrust symmetric profile
   (matches Option A — AGENTS.md Lesson 24).
3. **±10° 2-axis gimbal hub** — joint kinematics + structural geometry from range/stiffness params
   (env `gimbal_stiffness`, teeter saturation p=0.022 rad/s).
4. **Motor housings** — with cooling channels (volumetric booleans excel at internal channels).
5. **Airframe ribs/spars** — parametric structural geometry respecting COM z=0.59, Izz=241.2.

## Integration Caveat (IMPORTANT)
PicoGK is **C#**; the REDACTED stack is **Python/C++**. Three integration options, in order of
pragmatism:
1. **Offline CLI bridge (RECOMMENDED):** small C# program reads JSON param spec → writes STL/OBJ.
   REDACTED Python tooling calls the CLI. PicoGK stays in C#; REDACTED stays in Python. Clean,
   no runtime dependency.
2. **Port critical ops to Python:** use `trimesh` + `pyopenvdb` for the subset of operations
   REDACTED needs. Loses PicoGK's curated instruction set; gains native Python.
3. **Runtime embedding:** NOT recommended — adds C# runtime to the deploy stack, no benefit for
   design-time geometry generation.

## Concrete Workflow
```
param_spec.json  →  PicoGK C# script  →  blade.stl / blade.obj
                                    ├──→ 3D printer (physical part)
                                    └──→ Gazebo SDF mesh (sim parity)
```
- Param spec includes aero constraints (ct, km, CONST from `REDACTED-aero`) so generated geometry
  is validated against the same params the SDF/env/C++ use (`REDACTED-parity-table`).
- Regenerating the SDF mesh from the same param spec keeps sim↔hardware parity automatically.

## When to Invoke
- **NOW: DO NOT.** REDACTED is in SITL/control phase. No physical parts are being designed.
- **Hardware phase: YES**, alongside `computational-engineering-leap71`. Invoke when generating the
  first physical rotor blade, gimbal hub, or airframe component from a parametric spec.

## Compliance with AGENTS.md
- PicoGK is a **design-time** tool. It does not touch control architecture, the NN, the obs/action
  spec, or runtime. No conflict with "100% NN control" or any safety-layer rule.
- Generated aero params (ct/km/CONST) MUST match `REDACTED-aero` and `REDACTED-parity-table` —
  same values in env, C++, and SDF.

## Risks / caveats
- C#/.NET dependency (use option 1 — offline CLI — to isolate).
- Windows-native runtime assets exist (`/native` updated Jun 2026); Linux/macOS support should be
  verified before relying on it (project is aarch64 Linux).
- Volumetric meshes are heavy — simplify before putting in SDF `<collision>` (use low-poly for
  collision, hi-fi for `<visual>` only).

## Cross-references
- `computational-engineering-leap71` — the methodology this tool implements
- `REDACTED-aero` — aero params generated parts must satisfy
- `REDACTED-parity-table` — env/C++/SDF parity the generated SDF meshes must preserve
- `REDACTED-autorotation-plugin` — rotor plugin the generated blades plug into
