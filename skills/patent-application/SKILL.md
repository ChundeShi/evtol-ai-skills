# Skill: patent-application

## When to use
Drafting Chinese patent application documents (发明专利 / 实用新型).

## Application structure (CNIPA standard)
1. **技术交底书** (Technical Disclosure) → input to the drafter
2. **请求书** (Request Form) → CPC electronic filing
3. **说明书** (Specification): 技术领域 / 背景技术 / 发明内容 / 附图说明 / 具体实施方式
4. **权利要求书** (Claims): independent + dependent
5. **说明书摘要** (Abstract) ≤ 300 chars
6. **附图** (Drawings): three-view, block diagrams

## Critical drafting rules (learned from first-hand audit)

### DO
- Claim **structure and topology**, NOT dimensions (sizes can be scaled)
- Use **generic terms**: "第一旋翼" (first rotor), "推进器" (thruster),
  "自适应控制模块" (adaptive control module), "传统控制基线" (traditional
  control baseline) — NOT "PX4", "PID", "NN", "LQR"
- Anchor claims to the **physical airframe**: "一种复合旋翼飞行器，包括..."
- Use **functional claiming** for safety features: describe WHAT it does,
  not HOW (no weights, no training, no code)
- Use **parameter ranges** not exact values: "倾角阈值在20°至30°范围内"
- Include **at least 5 embodiments** covering: structure, control, safety, operation, integration

### DO NOT
- Claim specific rotor diameters, masses, thrust coefficients, moments of inertia
- Reference source files, module names, or software frameworks
- Disclose NN architecture, weights, training curriculum, normalization stats
- Claim features that don't exist in the implementation (e.g. LQR if not deployed)
- Use "神经网络" (neural network) in independent claims — use "自适应控制模块"
- Include the craft name "REDACTED" or "REDACTED" in the specification

### Claim hierarchy
- **Independent claim 1 (product)**: the airframe configuration
  (compound rotorcraft + fixed-pitch gimbaled main rotor + N horizontal
  bidirectional thrusters + heterogeneous actuation)
- **Independent claim (method)**: the control method
  (dual-mode + regime arbitration + autorotation emergence)
- **Independent claim (system)**: the safety system
  (protective layers + bumpless transfer + fault handoff)
- **Dependent claims**: gimbal type, thruster pairing, bidirectional mechanism,
  ground yaw hold, autorotation ODE, staggered layout, landing gear

## Dual filing (同日申请)
- File UM + invention on SAME DAY with identical specification
- UM claims: product structure only (fast 6-12 month grant, 10-year term)
- Invention claims: product + method + system (20-year term, substantive exam)
- Declare dual filing at submission (Article 9)
- Abandon UM when invention grants

## Language
- Application is in **Chinese** (中文)
- Technical terms: use CNIPA-accepted translations
- English equivalents in parentheses for first occurrence only

## Cost (self-filing with AI, 85% fee reduction)
- Official fees: ~RMB 2,255-3,955 (both applications through Year 3)
- AI preparation: ~RMB 800-2,900
- Total: ~RMB 5,000-8,000
