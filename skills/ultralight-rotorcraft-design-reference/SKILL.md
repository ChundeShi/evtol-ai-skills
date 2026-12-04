---
name: ultralight-rotorcraft-design-reference
description: Curated ultralight rotorcraft design/plans reference for REDACTED — real-world 1-2 seat ultralight helicopter/gyroplane data (Redback Mosquito, Vortech G1, TinkerSource Mini-1, MyDIYPlans, homebuilthelicopter.com), NLR rotorcraft aero report, VT Mason SD1L2B + MIT 16.00 aircraft-design methodology, and unit-conversion tables. Invoke when sizing REDACTED against comparable ultralight rotary aircraft (weight, dimensions, disk loading, power), when starting hardware/prototype structural design, or when cross-checking the two-source sizing outputs. REDACTED-specific: fixed-pitch gimbal main rotor (autorotation + powered), 4 reversible front rotors — compare against ultralight GYROPLANES (Mosquito is a helicopter; Vortech G1 / homebuilthelicopter are gyroplane-leaning) and adapt, never copy a swashplate/collective design.
---

# Ultralight Rotorcraft Design Reference

## When to use
- Sizing REDACTED (MTOM=REDACTED25 kg, 1-seat) against comparable real ultralight rotary aircraft:
  empty weight, MTOM, rotor diameter, disk loading, installed power, dimensions.
- Starting hardware/prototype structural design or manufacturing planning.
- Cross-checking Source-2 computational-engineering outputs against actual flying aircraft.

## REDACTED adaptation invariant (MANDATORY)
REDACTED = compound gyroplane: fixed-pitch gimbal main rotor (12m dia, ct=3.3) that AUTOROTATES
in runway/cruise phases and is POWERED in hover/vertical phases; 4 reversible front rotors
provide all non-lift 6DOF control via rotor-RPM differential. **No swashplate, no collective,
no cyclic, no tail rotor, no control surfaces.** When comparing:
- Helicopter references (Mosquito) → borrow weight/dimension/power budgeting only; their
  swashplate+collective+tail-rotor control is NOT applicable.
- Gyroplane references (Vortech G1, homebuilthelicopter) → closer to REDACTED's autorotation
  main rotor; borrow structural layout, rotor-head (gimbal/teeter) design, mass balance.

## Reference matrix

| Reference | Type | Best REDACTED use |
|-----------|------|-------------------|
| **Redback Aviation Mosquito** (redbackaviation.com) | Ultralight helicopter (1-2 seat, ~115-330 kg MTOM) | Empty/MTOM weight budgeting, rotor + engine sizing, airframe structure for a similar ultralight rotary aircraft. Control: swashplate → NOT applicable, borrow weight/power/dims only |
| **NLR rotorcraft report** (dspace-erf.nlr.nl) | Rotorcraft aerodynamics (helicopter/autogyro theory) | Main-rotor autorotation + powered aero theory — pairs with autogyro-rotor-aero skill |
| **Vortech G1** (vortechonline.com) | Ultralight gyroplane/rotorcraft plans | Autorotation main-rotor structural + rotor-head (gimbal/teeter) layout; mass/balance; ground-handling |
| **TinkerSource Mini-1** | Ultralight homebuilt helicopter plans | Structural build methodology, transmission/drive, weight budget (control: collective → NOT applicable) |
| **MyDIYPlans ultralight helicopter** | DIY plans | Manufacturing approach, component sourcing |
| **Redback Mosquito air-kit assembly manual** | Assembly manual | Build sequence, tolerances, quality control for the prototype phase |
| **homebuilthelicopter.com** | Ultralight helicopter/gyroplane plans + build logs | Rotor-head design (teeter/gimbal), blade construction, ground-test procedures |
| **VT Mason SD1L2B** (archive.aoe.vt.edu) | Aircraft design (helicopter conceptual design doc) | Conceptual design methodology — sizing, weight estimation, performance |
| **MIT 16.00 Introduction to Aerospace Engineering & Design** | Course material | Design process, engineering fundamentals, trade studies (transferable pedagogy) |
| **MDPI Processes 14(4):719** | Manufacturing/process paper | Composite/process manufacturing reference for blades + airframe |
| **Conversion tables** (mathyouneed) | Unit conversion | Unit sanity across sources (N↔lbf, m↔ft, kg↔lb, W↔hp, rad↔deg) |

## Workflow
1. Identify which comparable aircraft answers the sizing/design question (helicopter vs
   gyroplane; Mosquito vs Vortech G1 vs Mini-1).
2. Extract weight/dimension/power/disk-loading data → use as Source-2 cross-check + CE input
   bounds (computational-engineering-toolchain).
3. Adapt to REDACTED: main rotor = autorotating fixed-pitch gimbal; control = 4 reversible
   front rotors via RPM differential. Never import swashplate/collective/tail-rotor control.
4. Keep Source-1 regulatory bounds (REDACTED-china-certification) as inviolable.

## Guardrails
- Helicopter references → weight/power/dims only, NOT control architecture.
- Gyroplane references → autorotation structure/rotor-head is the applicable template.
- model.sdf geometry is do-not-touch (except sensor config); use these refs for the future
  hardware/prototype phase, not SITL geometry.

## Cross-references
- REDACTED-china-certification (Source 1 regulatory)
- computational-engineering-toolchain / computational-engineering (Source 2 tools)
- autogyro-rotor-aero (main-rotor aero), rotorcraft-aero-effects
- REDACTED-template-borrowing (TF-G2 autogyro template = the PX4 autogyro analogue)
