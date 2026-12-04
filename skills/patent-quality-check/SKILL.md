# Skill: patent-quality-check

## When to use
Pre-submission quality review of Chinese patent application documents.

## Check items (CNIPA Examination Guidelines)

### 1. Subject matter eligibility (客体适格性)
- [ ] Claims describe a **technical solution** (技术方案), not a pure algorithm
- [ ] Algorithm claims are tied to a **physical system** (sensor → controller → actuator → flight state change)
- [ ] No "mathematical formula" or "mental process" standalone claims
- [ ] AI-related claims describe the **technical effect** on the physical system

### 2. Novelty (新颖性, Art. 22(2))
- [ ] No identical prior art in the search report
- [ ] No public disclosure (GitHub, papers, displays) before filing date
- [ ] UM has at least one structural feature not in any single prior-art document

### 3. Inventiveness (创造性, Art. 22(3))
- [ ] Three-step test: closest prior art → distinguishing features → non-obviousness
- [ ] Distinguishing features are tied to the **specific airframe** (not generic control)
- [ ] Prepare rebuttal for "combination of known elements" rejection
- [ ] Document **synergistic effects** (e.g. heterogeneous actuation + dual-mode control)

### 4. Enablement (充分公开, Art. 26(3))
- [ ] Specification enables a person skilled in the art to **carry out** the invention
- [ ] Structural claims have sufficient **geometric description** (positions, orientations, connections)
- [ ] Method claims have sufficient **step-by-step** description
- [ ] No "black box" without any implementation guidance
- [ ] Claims that reference features NOT in the implementation = **enablement failure risk**

### 5. Claim clarity and support (Art. 26(4))
- [ ] Each claim is **clear and concise**
- [ ] Claims are **supported by the specification** (no broader than disclosed)
- [ ] Independent claims have a **preamble + characterizing portion**
- [ ] Dependent claims properly reference parent claims
- [ ] No dimensions/sizes in independent claims (structure only)

### 6. Form defects
- [ ] Abstract ≤ 300 Chinese characters
- [ ] Drawings labeled (图1, 图2...)
- [ ] Reference numerals consistent between description and drawings
- [ ] No trade names, brand names, or project codenames
- [ ] Dual filing declaration included (if applicable)

### 7. Common rejection grounds prepared
- A22.2 (novelty): prior-art differentiation table ready
- A22.3 (inventiveness): technical prejudice / synergistic effect arguments ready
- A25 (excluded subject): algorithm-physical integration argument ready
- A26.3 (enablement): embodiments for each claim group ready
