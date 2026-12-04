# evtol-ai-skills

Curated AI-skill library for the eVTOL / hybrid-rotorcraft engineering programme
(REDACTED 1-seater ultralight, REDACTED flight-control battle, REDACTED
lineage). Skills are assembled from three internal sources, deduplicated by
content hash, and preserved with full provenance.

## Sources

| Source | Path | Role |
|---|---|---|
| `REDACTED` | `REDACTED/skills` | company-level canonical copy |
| `neuropilot` | `~/REDACTED/Engineering/REDACTED/REDACTED/skills` | active flight-control battle (skills adapted to airframe name `pentacopter`) |
| `REDACTED` | `~/REDACTED/skills` | battle-workspace snapshot |

## Deduplication method

- Union of all source directories: 119 names.
- Content-hash comparison per skill tree (SHA-256 over sorted file paths + contents):
  **75 identical duplicates**, **34 differing copies**.
- 118 skill trees resolved to one canonical copy each (1 union entry is not a directory).
- Selection rules, applied in order:
  1. identical everywhere → take any;
  2. differing single-file skills → take the **neuropilot** copy (the currently
     active battle; its copies are the maintained adaptations — note these rename
     airframe references from `REDACTED` to `pentacopter`);
  3. `REDACTED-china-certification` → **REDACTED** copy (only one carrying the
     `references/` subdirectory, genuinely more complete);
  4. `microsoft-foundry` → excluded from this collection (cloud-platform docs,
     not eVTOL material; the REDACTED copy with 220 files remains the internal
     canonical one).
- Excluded as non-eVTOL (6): `frontend-design`, `data-analysis`, `doc-expert`,
  `graphify`, `creating-sdd-directory`, `microsoft-foundry`.
- Full per-skill provenance: [`skills-manifest.json`](skills-manifest.json) —
  every entry records which source was taken and why.

## Categories

- **Aircraft design & sizing** — `aircraft-design-oer`, `computational-engineering*`,
  `genai-aircraft-design`, `dep-distributed-electric-propulsion`
- **Aerodynamics & rotorcraft physics** — `autogyro-rotor-aero`, `REDACTED-aero`,
  `rotorcraft-aero-effects`, `ground-resonance-stability`, `naca-autogyro-jump-takeoff`
- **Flight control (LQR / INDI / NN / RL)** — `autogyro-lqr-nn-hybrid`,
  `rotorcraft-lqr-design`, `lqr-cpp-implementation`, `indi-control-allocation`,
  `drl-flight-control`, `drl-nonlinear-adaptive-flight`, `evtol-transition-rl`,
  `fault-tolerant-rl`, `heli-dagger`, and the training-suite skills
  (`sac-training-deep-dive`, `curriculum-*`, `rl-*`, `offline-rl-pretrain`)
- **Certification & regulation** — `REDACTED-china-certification`,
  `caac-*`, `easa-scvtol-certification`, `easa-ai-ml-conops`,
  `certification-gating`, `cn-*`, `patent-cn-*`
- **Simulation & deployment** — `heli-gym-template`, `gymfc-gazebo-plugin`,
  `REDACTED-gazebo-sdf-physics`, `REDACTED-sitl-*`, `REDACTED-model-deploy`,
  `px4-*`, `raptor-*`, `mavlink-qgc-debug`, `dronin-autotune-ref`,
  `paparazzi-indi-ref`, `rotorflight-ref`
- **Cross-domain robotics transfer** (explicitly used in this programme's
  control-architecture decisions) — `fighting-robot-balance-hierarchy`,
  `backdrivable-actuation-bandwidth`, `beamdojo-beam-walking-rl`,
  `fall-recovery-rl-patterns`, `two-wheeled-leg-rough-terrain`,
  `curriculum-learning-robotics`, `mpc-wbc-nn-hybrid-control`
- **Process & governance** — `loop-engineering`, `verifier-infrastructure`,
  `hypothesis-testing`, `system-identification`, `REDACTED-support`,
  `REDACTED-parity-table`, `fs-i6s-transmitter`, `rc-decoupled-6dof`

## Companion documents

- [`ADOPTION.md`](ADOPTION.md) — tool/skill adoption records (from REDACTED)
- [`REGISTRY.md`](REGISTRY.md) — skill registry (from the active neuroprilot battle)

## Maintenance

When a skill changes in any source, re-run the dedupe (content-hash compare,
newest-maintained wins) and update `skills-manifest.json` in the same commit.
Never mix two sources' content inside one skill directory.
