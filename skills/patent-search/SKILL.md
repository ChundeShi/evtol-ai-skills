# Skill: patent-search

## When to use
Prior-art search before filing a Chinese patent application (发明/实用新型).

## Methodology
1. **Keyword groups** (run each separately, then combine):
   - 构型: REDACTED翼 / pentarotor / compound gyroplane / autogyro + fixed pitch + gimbal
   - 控制: 神经网络飞控 / adaptive control + rotorcraft / PID + NN + dual mode
   - 安全: 冗余控制 / redundant flight control / bumpless transfer / regime arbitration
   - 物理: 反扭矩 / reaction torque roll / bidirectional thruster / heterogeneous actuation

2. **Sources** (in priority order):
   - CNIPA PSS: https://pss-system.cponline.cnipa.gov.cn/conventionalSearch (requires browser login)
   - Google Patents: https://patents.google.com (use `country=CN` filter)
   - WIPO Patentscope: https://patentscope.wipo.int
   - SooPAT / Baiten / 智慧芽 (Chinese aggregators)

3. **For each hit, capture**: patent number, title, applicant, filing date,
   independent claims summary, IPC class, legal status.

4. **Risk classification**:
   - RED: claims overlap with our independent claims → must differentiate or design around
   - YELLOW: related field, examiner may cite as closest prior art → prepare rebuttal
   - GREEN: different field or expired → note only

5. **Output**: a prior-art matrix (patent × feature) with risk level and
   differentiation strategy for each RED/YELLOW entry.

## Pre-filing disclosure audit
Before filing, verify NO public disclosure of the invention exists:
- GitHub/public repos (check if model.sdf, pentacopter_control.cpp, concept.txt
  are in any public repo)
- Forum posts, conference papers, thesis publications
- Product displays, trade show materials
- The PX4-Autopilot fork is LOCAL (pre-commit hooks block pushes) — verify
