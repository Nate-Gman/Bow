# Overview -- CB-TA34 Torque-Accumulator Compound Bow

## What this is

A physics-honest digital twin of the variable-cycle torque-accumulator
compound bow specified in `Infornmational.md`: a conventional-form compound
bow whose riser houses a modular torsion-bar accumulator. One-way ratchets
capture limb energy on each dry draw and bank it as bar twist; a final
fire-mode draw releases the banked torque plus the limb energy onto the
arrow. The same code models both machines the spec describes -- the
handheld bow (CB-TA34) and the braced launcher (CB-TA34-B) -- one model per
tab in the viewer.

**Every number is derived, not asserted.** The launch efficiency is not an
assumed constant -- it is computed from a moving-mass budget (string free
span at triangular velocity profile, cables at cam take-up speed, limb tips
derated by let-off deceleration) plus hysteresis and bearing friction.
Bar life is not a hand-wave -- it is an R=0 pulsating-torsion S-N estimate
with the Goodman mean-stress correction and a spline-fillet Kt check. The
wind ceiling is not a magic constant -- it falls out of tau = Tc/J against
the maraging fatigue and proof allowables, at the temperature-derated
shear modulus. Where the spec's claims survive this arithmetic, the model
says so; where they don't, it prints the shortfall.

## The concept in one paragraph

A normal compound bow stores ~100 J in its limbs per draw and releases it
in ~10 ms. This bow adds a second reservoir: a pack of maraging-steel
torsion bars in the riser. Each dry draw (no arrow) turns a ratchet that
twists the bars a few degrees and locks it -- the string springs forward
for the next draw while the pack holds the wind. After 1-6 draws (handheld)
the archer nocks an arrow and takes a fire-mode draw; the release dumps
pack + limbs into the arrow. The felt draw stays at 70 lbf -- the archer
did several normal-weight draws -- but the shot carries 1.64x a single
draw's kinetic energy.

## Configurations

| Parameter | CB-TA34 (handheld) | CB-TA34-B (braced) |
|---|---|---|
| Role | field bow, shot standing/kneeling/seated | crewed rig on bipod + ground monopod |
| ATA / brace / stroke | 0.864 / 0.19 / 0.521 m | 0.56 / 0.19 / 0.47 m |
| Bare mass | 2.15 kg | 16.5 kg launcher (+5.65 kg kit) |
| Felt draw | 311 N peak, 64 N hold | 534 N peak, 107 N hold |
| Modules x bars | 4 x 2 (d8 x L80 mm) | 6 x 4 (d14.5 x L300 mm, 1.19 L) |
| k per bar | 367 N.m/rad | 1,056 N.m/rad |
| Cycle cap | 6 (energy-driven) | 30 = 6 modules x 5 cycles each |
| Stress @ cap | 764 MPa (96% fatigue) | 924 MPa (88% proof, life ~316k) |
| Projectile | 27 g carbon, spine 340, 11% FOC | 230 g Ti dart, W insert, 24% FOC |
| Muzzle | 99.6 m/s / 134 J | 170.5 m/s / 3,342 J |
| Recoil outcome | 15 lbf peak -- handheld legal | ~40 N.s impulse -- brace mandatory |

## What is actually modelled

**Draw cycle.** Parameterised cam draw-force curve (rise / peak plateau /
let-off ramp / wall) integrated numerically for stored energy. Cam
rotation, limb-tip deflection and nock travel are driven by the same draw
fraction q, so the animation and the physics are the same numbers.

**Torsion accumulator.** Bar stiffness k = GJ/L with the maraging shear
modulus temperature-derated (230 ppm/K). Wind per draw = ratchet click x
teeth x the selectable gear ratio -- the ratio is real physics: more twist
per draw is traded against more felt draw force (work conservation).
Banked energy is 1/2-k-theta^2 summed over the *enabled* modules; disabling
a module removes its bars from the pack (graceful degradation), and on the
launcher lowers the cycle cap (each module accepts a fixed ~5 cycles).

**Pack sizing (the balance that made the 3200 J claim real).** Energy per
unit bar volume is capped at tau^2/4G, and twist capacity theta = tauL/Gc
scales with bar length -- so meeting a cycle-count claim at a given energy
constrains n*d^4/L. The launcher pack is the solution of that constraint:
6 bays x 4 bars at d14.5 x L300 mm (1.19 L) holds 30 draws x 1.0 deg at
924 MPa = 88% of proof, banking 3,474 J. The same arithmetic is why the
handheld pack stays small -- a riser can only carry ~0.03 L of bar.

**Launch.** eta is derived, not assumed: moving-mass equivalent (string
centre at ~v/2 mean, cables at take-up fraction, limb tips at travel-ratio
squared x let-off decel) plus hysteresis and cam/pawl friction. Heavier
projectiles book higher efficiency -- bow 81%, dart 92%. The launch force
profile is the cam curve reversed, smoothed over a 30 mm soft-release
window; peak arrow acceleration is derived from that profile (bow ~1,000 g,
dart ~230 g) and checked against shaft ratings.

**Recoil.** Arrow + moving-mass momentum gives free-recoil energy p^2/2M,
shoulder impulse, and a buffer-converted peak force checked against the
handheld limit -- which the user can adjust (100-400 lbf, `[`/`]` keys)
per the spec's "user-set or weight-based limit". The braced dart's ~40 N.s
recoil impulse (~1.65 kN buffered peak) is what makes the ground brace
mandatory -- impulse, not sustained force, is the real driver.

**Ballistics.** Point-mass trajectory, quadratic drag at ISA sea level,
semi-implicit Euler, validated against the drag-free v^2/g limit within
3%. Early-exit at the target distance keeps the grouping report fast.
Drop, time of flight, best-angle still-air range.

**Grouping.** Monte-Carlo impact distribution from release jitter, wind
drift, spine variance and muzzle-velocity SD (through drop sensitivity) --
mean radius, CEP, extreme spread, P(vitals), all printed with the true
quadrature sigma and a per-term breakdown.

**Hand shock.** Residual limb + string kinetic energy at brace return (the
energy the arrow can never take) minus damper/silencer absorption, compared
against a stiff-hunting-bow reference (6 J). Scales with shot energy
honestly: bow 3.5 J single-draw, 5.7 J at max bank; the braced rig carries
~12.5 J felt -- flagged honestly above the bow reference, where the spec's
"comparable or lower" wording applies to the handheld machine.

## Interlocks and failsafes -- all live, all tested

| Interlock | Basis | Behaviour |
|---|---|---|
| Arrow present | optical detector (+ mech nock fallback) | fire refused without a projectile |
| Cycle cap | ratchet count (mechanical stop) | 6 bow / 5 per enabled module braced |
| Stress < proof | strain-gauge trip | trips, locks out, requires de-cock |
| Shear pin | hardware fuse | shears past pin rating, dumps pack, needs service |
| Recoil / mode | forecast vs user-set limit | demands the brace when exceeded |
| Temperature | service envelope -20..+55 C | flags out-of-envelope operation |
| De-cock | damped mechanical path | drains pack without launching |
| Electronics power | P key | kills sensor trips; mechanical protections remain |

The last row is the spec's "usable if electronics are off or removed" made
literal: power off and the strain-gauge trip and recoil lockout die, the
wind ceiling extends to the shear pin, and the mechanical suite -- pin,
ratchet stop, de-cock, nock fallback -- is all that protects you. It is
the honest demonstration of why the sensor suite exists.

## Interactive engineering controls

`M` gear-ratio detents (1.00-2.00x: felt draw 224->311 N, wind 2.0->4.0
deg/draw), `N` module enable (bow 4 bays, launcher 6), `G` arrow-mass
presets (320/417/500 gr, 180/230/300 g dart -- velocity and range update),
`[`/`]` user recoil limit, `P` electronics power, `B` / model tabs to swap
machines. The OLED readout carries every spec'd field: cycles/max, banked
J and ft-lb, equivalent release force, est. velocity and still-air range
from the entered arrow mass, projected recoil, battery, temperature,
module count, op mode (single-draw / multi-cycle) and a diagnostics line.

## The honest verdicts (the point of the exercise)

- **Handheld claim: holds.** ~1.64x single-draw KE at the 6-draw fatigue
  cap, inside "roughly 1.5-3x" -- with a conventional 70-lbf draw feel.
- **Braced 3200 J claim: MET -- after engineering the pack.** tau^2/4G is
  a hard ceiling and the concept-art pack (12 x d12 x 160 mm, 0.22 L)
  could never reach it. The balanced pack -- 6 bays x 4 bars, d14.5 x
  300 mm, 1.19 L -- banks 3,474 J (109% of claim) with the 30-draw cap
  landing at 924 MPa = 88% of proof, no trip. The spring was sized to the
  claim; the allowables were not touched.
- **The cap is honestly life-limited.** 924 MPa exceeds the 800 MPa
  fatigue rating, so bar life at the 30-draw cap is ~316k cycles -- long,
  inspectable, and reported. Five live modules (25 draws, ~770 MPa) is
  fully fatigue-rated; the modularity trade is real.
- **"52.3 FT-LB" display reading: consistent** with ~70 J banked -- the
  model reproduces the concept art's own number class.

## Model organisation

`CB.py` is a single file in the reference architecture (DIMS true-scale
spec dict, MATERIALS table, numpy painter's-algorithm renderer, per-part
builders with spec cards + collision capsules, `Accumulator` state machine,
CLI reports, pygame viewer). Geometry is config-correct per model tab --
limbs, cams, string and pack all rebuild from the active cfg, so the
braced rig's 0.56 m ATA is real geometry, not a rescaled bow.

## Verification

`--selftest` builds the model and checks: 18 parts / 6,168 faces (bow;
the balanced braced pack builds ~12.9k faces) / 9
picking capsules, the draw curve peak + hold + energy, bar stiffness
k = GJ/L, the 6-cycle spec (12.0 deg wind, 764 MPa, inside fatigue), the
fire path end-to-end through the real interlock chain, efficiency bounds,
the balanced braced pack (30 draws = 88% proof, no trip, >=3200 J claim),
trajectory vs the vacuum limit, CEP
ordering vs distance, string SF, plus regression asserts for every
interlock edge ever found: decock-cancels-fire, loaded-draw refusal,
unarmed release, shear-pin persistence, module scaling/refusal, arrow-mass
ballistics, electronics-off degradation, per-module caps, recoil-limit
clamping.
