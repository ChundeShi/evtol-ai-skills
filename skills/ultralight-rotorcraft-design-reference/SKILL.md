---
name: ultralight-rotorcraft-design-reference
---

# Ultralight Rotorcraft Design Reference

## When to use
  empty weight, MTOM, rotor diameter, disk loading, installed power, dimensions.
- Starting hardware/prototype structural design or manufacturing planning.
- Cross-checking Source-2 computational-engineering outputs against actual flying aircraft.

in runway/cruise phases and is POWERED in hover/vertical phases; 4 reversible front rotors
provide all non-lift 6DOF control via rotor-RPM differential. **No swashplate, no collective,
no cyclic, no tail rotor, no control surfaces.** When comparing:
- Helicopter references (Mosquito) → borrow weight/dimension/power budgeting only; their
  swashplate+collective+tail-rotor control is NOT applicable.
  main rotor; borrow structural layout, rotor-head (gimbal/teeter) design, mass balance.

## Reference matrix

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
   front rotors via RPM differential. Never import swashplate/collective/tail-rotor control.

## Guardrails
- Helicopter references → weight/power/dims only, NOT control architecture.
- Gyroplane references → autorotation structure/rotor-head is the applicable template.
- model.sdf geometry is do-not-touch (except sensor config); use these refs for the future
  hardware/prototype phase, not SITL geometry.

## Cross-references
- computational-engineering-toolchain / computational-engineering (Source 2 tools)
- autogyro-rotor-aero (main-rotor aero), rotorcraft-aero-effects
