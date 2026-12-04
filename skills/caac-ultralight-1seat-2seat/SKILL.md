---
name: caac-ultralight-1seat-2seat
description: China ultralight aircraft regulations — CCAR-91 ultralight definition (1-seater, empty weight <116kg powered, no airworthiness cert/pilot license/registration) vs AC-21-06 Primary Category (2-seater, TC/PC/AC required). KEY for REDACTED: MTOM REDACTED25 kg with pilot baked into base (empty ~REDACTED kg, REDACTED-verified) → ultralight exemption VIABLE for R&D/recreation (Path 1).
trigger: ultralight, CCAR-91, AC-21-06, 116kg, primary category, 1-seater, 2-seater, light aircraft certification, China
priority: medium
---

## Context — two distinct compliance paths

China splits light aircraft into two very different regulatory tracks:

| Dimension | 1-SEATER ULTRALIGHT | 2-SEATER / PRIMARY CATEGORY |
|-----------|--------------------|------------------------------|
| Regulation | CCAR-91 Part I (《一般运行和飞行规则》第I章) | AC-21-06 (《初级类航空器适航标准—超轻型飞机》) |
| Category | 超轻型飞行器 (Ultralight Vehicle) | 初级类航空器 (Primary Category Aircraft) |
| Airworthiness cert | **NOT required** | **REQUIRED** (TC + PC + AC) |
| Pilot license | **NOT required** (no 执照/体检) | **REQUIRED** (相应等级执照) |
| Registration | **NOT required** (no 国籍登记/标志) | **REQUIRED** |
| Typical weight | empty < 116 kg (powered), < 71 kg (unpowered) | MTOW 480 kg (e.g. A2C-L) |

## CCAR-91 ultralight definition (1-seater exemption)

Per CCAR-91 Part I, an "ultralight vehicle" must be **single-occupant,
recreation/sport only**, AND satisfy ALL of:

- **Empty weight**: < 116 kg (powered) OR < 71 kg (unpowered)
- **Fuel capacity**: ≤ 20 L
- **Speed**: CAS < 100 km/h at full-throttle level flight; stall speed ≤ 45
  km/h with power off
- **Operation limits**: no people-dense areas, no controlled airspace,
  daylight only (sunrise to sunset)

The vehicle needs **NO airworthiness certificate, NO pilot license, NO
nationality registration** — the closest thing to a "regulatory free zone"
in Chinese aviation.

## AC-21-06 primary category (2-seater path)

Once a design is 2-seater (or exceeds the 116kg ultralight limit), it enters
formal airworthiness management:

- **AC-21-06** 《初级类航空器适航标准—超轻型飞机》 (1997 advisory circular —
  CHECK for updated version) provides the certification basis
- Requires the full **TC (型号合格证) → PC (生产许可证) → AC (单机适航证)**
  chain under CCAR-21, plus pilot licensing under CCAR-61
- Example certified type: **A2C-L** (2-seat, MTOW 480 kg)

## ⚠️ KEY COMPLIANCE QUESTION FOR HELIGYRO

REDACTED: **MTOM REDACTED25 kg (incl. 85 kg pilot), 1-seater**. Does it qualify
as an ultralight?

**YES — per REDACTED (internal-check, Aug 30 2026).** The ultralight
exemption requires **empty weight < 116 kg** (powered). The pilot mass is baked
into the 146.0 kg base_link (MTOM REDACTED25 = 146.0 base incl pilot + 36.4 other
links), so empty weight ≈ **REDACTED kg < 116 kg** → **Path 1 (CCAR-91 ultralight
exemption) is VIABLE** for R&D / recreation flight with NO TC/PC/AC/license.

> NOTE: an EARLIER version of this skill used MTOM 216 kg (stale per AGENTS.md)
> and concluded "not ultralight / certified path". That is SUPERSEDED by the
> REDACTED-verified REDACTED25 kg MTOM with pilot-included base. The authoritative
> Source-1 reference is now `REDACTED-china-certification`.

**Implication — BOTH paths remain on the table:**
- **Path 1 (fly now, R&D/recreation):** CCAR-91 ultralight exemption — no
  TC/PC/AC/license. Hard caps: empty <116 kg, level speed <100 km/h (27.7 m/s),
  fuel ≤20 L, single-seat sport-only. Commercial passenger ops STRICTLY
  PROHIBITED.
- **Path 2/3 (sell / commercial):** if REDACTED is sold to owners/flight
  schools (LSA / Primary) or used commercially (powered-lift eVTOL under
  AC-21-AA-2026-45), it needs the certified chain. For a MANNED gyroplane the
  applicable track is primary-category (AC-21-06) or normal-category (CCAR-27
  rotorcraft for the rotor aspects, CCAR-23 for the fixed-wing aspects) — see
  the `caac-manned-gyroplane-regulations` skill.

## Official URLs

- CCAR-91 (2022 revision) — 中国政府网:
  https://www.gov.cn/zhengce/2022-01/29/content_5717890.htm
- AC-21-06 初级类航空器适航标准—超轻型飞机 — 民航局官网:
  https://www.caac.gov.cn/XXGK/XXGK/GFXWJ/201511/t20151102_8399.html
- CAAC 适航审定栏目: http://www.caac.gov.cn/
- 国家法律法规数据库: https://flk.npc.gov.cn/

## Cross-references

- `caac-manned-gyroplane-regulations` — REDACTED's actual certification path
  (primary/normal category, NOT ultralight exemption)
- `computational-engineering-leap71` / `picogk-geometry-kernel` — the
  <116 kg downsized prototype (Track-1) is where the ultralight exemption
  applies
- `rl-domain-randomization-at-scale` — the downsized prototype's DR needs

## NOT applicable

- The ultralight exemption DOES apply to the full-size REDACTED (empty ~REDACTED kg
  < 116 kg, REDACTED-verified) for R&D/recreation — but NOT for commercial ops
- UAV rules (AC-21-AA-2026-44/46) — REDACTED is manned
- eVTOL rules (AC-21-AA-2026-45) — REDACTED is a runway/autogyro aircraft;
  commercial air-taxi would escalate to this track
