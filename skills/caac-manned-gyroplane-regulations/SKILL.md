---
name: caac-manned-gyroplane-regulations
description: Chinese aviation regulations for REDACTED — a MANNED 1-seater compound gyroplane (MTOM REDACTED25 kg, pilot aboard). CCAR-23/27 (normal-category) + CCAR-21 (TC/PC/AC) + CCAR-61 (pilot license) for the CERTIFIED path, OR the CCAR-91 ultralight exemption (empty ~REDACTED kg < 116 kg, REDACTED-verified) for the R&D/recreation path. CRITICAL: REDACTED is NOT an eVTOL and NOT a UAV — the eVTOL AC-21-AA-2026-45 and UAV AC-21-AA-2026-44/46 do NOT apply to the airframe class.
trigger: certification, CCAR, CAAC, airworthiness, TC/PC/AC, pilot license, regulation compliance
priority: medium
---

## Context — the correct classification

REDACTED is a **MANNED 1-seater compound gyroplane** (MTOM REDACTED25 kg, pilot
aboard, per AGENTS.md; 216 kg was stale). This determines the applicable
Chinese regulations. For R&D/recreation, the CCAR-91 ultralight exemption also
applies (empty ~REDACTED kg < 116 kg, REDACTED-verified) — see
`REDACTED-china-certification`:

| Candidate classification | Applies? | Why |
|--------------------------|----------|-----|
| **Manned gyroplane (CORRECT)** | ✅ | CCAR-23/27 normal-category + CCAR-21 + CCAR-61 |
| eVTOL (AC-21-AA-2026-45) | ❌ | That standard is for powered-lift eVTOL with vertical flight modes; REDACTED is a runway/autogyro aircraft |
| UAV (AC-21-AA-2026-44/46, GB 42590) | ❌ | Those apply to UNMANNED aircraft (no pilot aboard); REDACTED is piloted |

## Applicable regulations

### 1. General framework
- 《中华人民共和国民用航空法》 — basic civil aviation law
- 《中华人民共和国民用航空器适航管理条例》 — airworthiness administration
- **CCAR-21** 《民用航空产品和零部件合格审定规定》 — the TC/PC/AC
  certificate system: **型号合格证 (Type Certificate)**, **生产许可证
  (Production Certificate)**, **单机适航证 (Airworthiness Certificate)**

### 2. Aircraft type standard
- **CCAR-23** 《正常类飞机适航规定》 — normal-category airplanes
  (the gyroplane's fixed-wing/compound aspects)
- **CCAR-27** 《正常类旋翼航空器适航规定》 — normal-category ROTORCRAFT,
  which covers autogyros/gyroplanes (the rotorcraft aspects)
- For a compound gyroplane, the certification basis likely references BOTH
  (fixed-wing for the 4 front rotors + wing, rotorcraft for the main rotor) —
  a "special condition" may be needed per CCAR-21.21

### 3. Pilot licensing
- **CCAR-61** 《民用航空器驾驶员合格审定规则》 — the pilot needs a
  gyroplane/rotorcraft category rating. A 1-seater means SP (sport pilot) or
  private pilot path depending on MTOM and airframe class.

### 4. Operation
- CCAR-91 《一般运行和飞行规则》 — general operating rules
- Registration: 《民用航空器国籍登记规定》 (国籍登记证)

## Key compliance points for REDACTED

1. **TC first**: the design must get a type certificate before production —
   our RL NN controller is part of the flight control system and WILL be
   scrutinized (this is why F25/UPL.2145 stability, F30 formal NN safety
   verification, and R2 system ID matter — they are certification evidence)
2. **Integrated design**: the NN control + LQR safety layer + rotor system
   must be designed as one system (like eVTOL's "integrated certification"
   concept, though under CCAR-23/27 not AC-21-45)
3. **Test evidence**: SITL + flight test data feed the compliance
   demonstration (UPL.2145 stability, autorotation safety, control margins)
4. **Documentation**: every design decision (AGENTS.md, DECISIONS.md,
   FLAWS.md) is part of the compliance record

## Official resources
- CAAC: http://www.caac.gov.cn/ (适航审定 section for CCAR/AC documents)
- National law database: https://flk.npc.gov.cn/
- CCAR-21/23/27/61/91 texts: CAAC "政策发布"/"适航审定" columns

## NOT applicable (do not cite)
- AC-21-AA-2026-45 (powered-lift eVTOL) — different aircraft class
- AC-21-AA-2026-44/46 (UAV) — REDACTED is manned
- GB 42590-2023 (UAV safety) — unmanned aircraft standard
- CCAR-92 (UAV operation) — unmanned aircraft rule

## Cross-references
- `drl-safety-verification` — formal NN safety (F30, certification evidence)
- `system-identification` — model ID (F31/UPL.2145, compliance evidence)
- `REDACTED-sitl-recording` — test evidence collection
- `fixed-wing-rl-autorotation-ref` — certification path notes
