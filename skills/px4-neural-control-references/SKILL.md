---
name: px4-neural-control-references
description: Aggregate reference for PX4 NN deployment — TFLM, ManualInference, mc_raptor patterns
trigger: debugging TFLite Micro, evaluating mc_raptor migration, SITL deploy failures, control_net.cpp edits
priority: high
---

## Context
Aggregates the two PX4 NN deployment references (px4-nn-upstream, raptor-reference) plus the Hegre for_paper TFLM fix. When mc_nn_control's ManualInference or SITL chain breaks, consult here for alternatives.

## Referenced Skills

### px4-nn-upstream (CRITICAL)
**Local**: `~/REDACTED/skills/px4-nn-upstream/`
**Source**: SindreMHegre/PX4-Autopilot-public (for_paper branch)
REDACTED's TFLite Micro is broken ("returns constant bias" per AGENTS.md). This upstream has TFLM working in SITL. Diff to find the regression.

### raptor-reference (CRITICAL)
**Local**: `~/REDACTED/skills/raptor-reference/` (symlink to PX4 tree)
**Source**: PX4 first-party mc_raptor module
If mc_nn_control stays blocked, mc_raptor is the battle-tested alternative with FTP policy upload + offboard mode + trajectory setpoint.

## Actionable Diagnosis

### TFLite Micro regression
| Symptom | Likely cause | Fix source |
|---------|-------------|------------|
| Constant bias output | Arena size mismatch or wrong alignment | Diff control_net.cpp arena vs upstream |
| NaN after conversion | VecNormalize stats don't match C++ mean/std | Check convert_surgery.py export order |
| Model loads but outputs zero | Missing OpResolver registration | Check upstream's TfLiteMicro.cpp |

### Migration trigger conditions
If any of these persist after next SITL attempt:
1. ManualInference output differs from Python SAC eval (float accuracy)
2. SITL NaN death spiral not fixed by ground-spawn + NaN guard
3. Action mapping drifts again (3rd occurrence)
→ Migrate to mc_raptor architecture

## Architecture Comparison

| Aspect | mc_nn_control (current) | mc_raptor (alternative) |
|--------|------------------------|------------------------|
| Inference | ManualInference (hand-written) | rl_tools C++ library |
| Policy format | TFLite → gen_control_net.py | ONNX blob |
| SITL target | `make px4_sitl_neural` | `make px4_sitl_raptor` |
| Observation | 19-dim hand-crafted | learned features |
| Policy update | Recompile C++ | FTP upload (no rebuild) |
| Prior art | None (novel) | Peer-reviewed + upstream |
