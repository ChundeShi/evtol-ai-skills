# evtol-ai-skills

A curated collection of AI-agent skills for eVTOL / rotorcraft / advanced
air-mobility engineering work. Skills distill public external references —
papers, open-source tooling, and public certification standards — into
invocable working notes (source, key results, pitfalls, usage triggers).

## What is inside

- **Aircraft design & sizing** — conceptual design methodology, distributed
  electric propulsion, computational (code-driven) engineering.
- **Rotorcraft aerodynamics & dynamics** — rotor aero effects, ground
  resonance, system identification, autogyro references.
- **Flight control** — PX4 / ArduPilot / Rotorflight / dRonin / Paparazzi
  references, INDI and LQR control allocation, transmitter/RC bindings.
- **Learning-based control** — DRL flight control, curriculum learning,
  SAC training, offline RL, safety/constrained RL, sim-to-real patterns,
  humanoid/fighting-robot balance research transferred to aerial platforms.
- **Certification & operations** — EASA SC-VTOL / AI-ML Conops summaries,
  CAAC ultralight & gyroplane regulation summaries, rotorcraft operating
  procedure notes.
- **Office & workflow** — document/spreadsheet/slide handling, spec and
  task document management skills.

## Layout

Each skill lives in `skills/<name>/SKILL.md` (plus optional `references/`).
Skills are self-contained; load them by name when a task matches their
trigger description.

## Licensing note

Skill content summarizes publicly available third-party material (papers,
upstream project docs, public regulations) with attribution to the source.
It carries no proprietary design data; original engineering records stay in
the owning programme's private repositories.
