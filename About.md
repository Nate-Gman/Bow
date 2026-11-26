# About -- CB-TA34 Torque-Accumulator Compound Bow

**The idea under examination:** can a compound bow bank several normal-feel
draws into a torsion-spring reservoir and release them in one shot -- staying
a safe, shoulder-fired archery tool at low energy, and becoming a
ground-braced launcher at high energy? `CB.py` is the digital twin built to
answer that with real physics instead of confidence.

## Provenance

- **Spec:** `Infornmational.md` -- a conceptual engineering refinement of a
  multi-pump torque-stored compound system, plus a follow-up section
  downscaling the concept back into a true compound bow. (Note: the file
  was accidentally emptied on 2025-11-26; it was restored from session
  history verbatim where available, and the middle launcher section was
  rebuilt from the model it originally drove -- the reconstruction is
  marked with a banner in the file.)
- **Task:** `goal.md` -- build `CB.py`, a "100% working digital twin", in
  the architecture of the reference models in `referencecode/` (ASF.py et
  al.), using the spec and the eight concept renders (`image*.png`).
- **Method:** the same discipline as the reference twins -- every part
  constructed at true scale from a single DIMS table, every on-screen
  number computed live from real equations, and honest verdicts surfaced
  instead of hidden.

## What the model is

One Python file (~4,330 lines) containing:

- a true-scale 3D model (18 parts, ~6,200 faces in the bow config and
  ~12,900 with the balanced braced pack, pure-numpy software
  renderer) with draw/fire/de-cock animation, exploded/section/blueprint
  views and click-to-inspect spec cards;
- the physics: parameterised cam draw cycle, torsion-bar accumulator with
  ratchet + selectable gear ratio, derived launch efficiency, recoil
  momentum + buffer, point-mass ballistics with drag, Monte-Carlo grouping,
  pulsating-torsion fatigue with Goodman correction;
- the full interlock state machine the spec asks for -- arrow-present
  guard, cycle cap, strain-gauge over-stress trip, shear pin, recoil/mode
  lockout, temperature envelope, damped de-cock -- with an electronics
  power switch that degrades it to mechanical-only exactly as spec'd;
- two configurations: the handheld CB-TA34 and the braced CB-TA34-B, one
  model per tab;
- nine report modes, a 78-assertion selftest, and OBJ export.

## What it found

The twin's job is to say the uncomfortable numbers out loud:

- The core idea **works**: 6 dry draws + the fire draw gives 134 J against
  a single draw's 82 J -- ~1.64x, inside the spec's 1.5-3x claim and inside
  the bars' fatigue rating.
- The launcher's **3200 J claim is reachable -- but not with the art
  pack.** Torsion-bar energy density is the hard ceiling: the concept
  art's 0.22 L pack was ~7x too small. The model was used to *balance*
  the design -- 24 bars at d14.5 x L300 (1.19 L) bank 109% of the claim
  at 88% of proof -- and the life cost is printed honestly (924 MPa at
  the cap, above the 800 MPa fatigue rating, ~316k bar life).
- Safety design is load-bearing, not decoration: de-cock cancels a pending
  fire, the shear pin dumps the pack and stays tripped, and powering off
  the electronics demonstrably removes the sensor-derived protections.

## What it is not

- **Not a construction guide.** It is a conceptual engineering model. The
  spec itself says so: real devices at these energies need professional
  structural analysis, FEA, materials testing, and legal review.
- **Not certified.** Interlocks, fatigue margins and stress numbers are
  modelled from handbook-grade formulas, not validated hardware data.
- **Not finished in the philosophic sense:** the numbers are honest, but
  honest numbers still rest on modelling assumptions (draw-curve shape,
  loss fractions, ratings). `--feasibility` and `--safety` print the
  margins so the assumptions are auditable rather than buried.

## Status

Built and hardened over repeated review/optimize/failure-hunt passes,
closing with a physics-driven pack redesign: the launcher's 3200 J claim
was first reported as infeasible (the concept-art pack was ~7x undersized),
then the model was used to balance the design -- 24 bars at d14.5 x L300
meet the claim at 88% of proof, at an honestly-reported fatigue life. The
interlock state machine, per-config geometry, gear-ratio physics, shear-pin
behaviour, module degradation, electronics-off operation and every report
path are covered by permanent selftest asserts. `--selftest` is green;

```
.venv\Scripts\python.exe CB.py --selftest
```

reproduces every number quoted in this document and in `README.md`.
