# CB-TA34 Torque-Accumulator Compound Bow

A physics-honest digital twin of a variable-cycle torque-accumulator compound
bow -- a true compound bow (riser, carbon limbs, eccentric multi-pulley cams,
Dyneema string) that carries a modular maraging-steel torsion accumulator
inside the riser. One-way ratchets let the archer bank energy over a small
number of dry draws; a final fire-mode draw releases the banked torque plus
the limb draw onto the arrow.

Every number on screen is computed live from real equations -- including the
numbers that show a claim does NOT hold. That is the point of building this
as an engineering tool instead of a brochure: the model surfaces what the
physics says, honestly, rather than dressing concept art up as a datasheet.

**Two configurations, one file.** The same code models the handheld bow
(CB-TA34, 1-6 dry draws, 40-70 lbf felt draw) and the braced launcher
(CB-TA34-B, up to 30 draws, mandatory ground brace) -- the two machines the
spec describes before and after it "turns into a ballistic braced launcher."

## Quick start

```
python CB.py                    # interactive 3D viewer (needs pygame)
python CB.py --selftest         # headless build + physics + interlock checks
python CB.py --energy           # torsion accumulator report
python CB.py --launch           # draw curve + launch/trajectory report
python CB.py --grouping [N]     # N-shot accuracy Monte-Carlo
python CB.py --specs            # full derived engineering datasheet, both bows
python CB.py --safety           # stress margins + interlock report
python CB.py --feasibility      # the honest engineering verdict
python CB.py --blueprint        # 3-view + manufacturing traveller
python CB.py --cost             # learning-curve cost model
python CB.py --export-obj [bow|braced]   # write OBJ/MTL to ./export/
```

Headless works without pygame: all reports and the selftest run on pure
Python + NumPy.

## Requirements

- Python 3.12+ (developed on 3.12 and 3.14)
- `numpy` (required)
- `pygame` (interactive viewer only -- on Python 3.14 use `pygame-ce`, a
  drop-in `pygame` package; the base pygame release has no cp314 wheels)

A `.venv` with both is already set up in this folder:

```
.venv\Scripts\python.exe CB.py
```

## Verified performance (`--selftest`, computed live)

| | CB-TA34 (handheld) | CB-TA34-B (braced) |
|---|---|---|
| ATA / stroke | 0.864 m (34") / 0.521 m | 0.560 m / 0.470 m |
| Peak draw / hold | 311 N (69.9 lbf) / 64 N @ 80% let-off | 534 N / 107 N |
| Energy per draw | 100.3 J | ~155 J |
| Torsion pack | 4x2 bars, d8 x L80 mm | 6x2 bars, d12 x L160 mm |
| Wind per draw | 2.0 deg | 1.0 deg |
| Cycle cap | 6 (fatigue-rated) | 30 spec / trips at 22 (proof) |
| Banked @ cap | 64.4 J | 476 J @ fatigue cap |
| Projectile | 27 g carbon arrow (417 gr) | 230 g Ti dart, W insert, 24% FOC |
| Shot | 99.6 m/s, 134.0 J (eta 81%) | 71.1 m/s, 581 J (eta 92%) |
| Recoil | 15 lbf peak -- handheld OK | 1,313 N sustained -- BRACE REQUIRED |
| Grouping CEP | 1.3 / 4.9 cm @ 20/60 m | computed live |
| String safety factor | 54.3x | 54x-class |

## The honest verdicts

The model does not hide its own findings:

- **The 1.5-3x handheld energy claim holds** at ~1.64x single-draw KE,
  inside the bars' fatigue rating. The concept is real.
- **The braced "3200 J" claim is NOT reachable** in the envelope: it needs
  ~1.5 L of maraging bar volume vs the 0.22 L pack. Torsion-bar energy
  density (tau^2/4G) is the hard ceiling; the feasibility report prints
  the shortfall instead of hiding it.
- **The 30-cycle braced claim over-stresses the pack**: the proof trip
  fires at cycle 22. The model trips, logs, and locks out -- it does not
  quietly accept the brochure number.
- **The "52.3 FT-LB" display reading** in the concept art is consistent
  with a ~70 J banked pack -- the model reproduces that class of number.

## Interactive viewer

Two model tabs (one bow per tab) plus seven mode tabs:

| Tab | What it shows |
|-----|---------------|
| CB-TA34 / CB-TA34-B | the model selector -- handheld bow vs braced rig |
| BOW | the live 3D model: draw/fire/de-cock animations, interlock panel |
| BLUEPRINT | 3-view engineering drawing |
| ENERGY | accumulator state: theta, torque, banked J, stress margins |
| LAUNCH | draw-force curve with live position marker |
| GROUPING | Monte-Carlo impact plot + CEP/P(vitals) panel |
| SAFETY | stress margins, S-N life, shear-pin state |
| VERDICT | the honest feasibility summary |

### Controls

```
mouse L .... orbit          mouse R/M .. pan           wheel .. zoom
SPACE ...... dry-draw cycle (banks energy)   F ....... fire-mode draw + release
A .......... nock / clear arrow              D ....... damped de-cock
M .......... gear ratio select (1.00-2.00x)  B ....... model tab toggle
N .......... module enable (graceful degr.)  G ....... arrow mass preset
[ / ] ...... recoil limit -/+ 25 lbf         P ....... electronics power on/off
T .......... run grouping sim                E ....... exploded view
X .......... section cut   L . labels  Z ... wireframe
R .......... reset view    H . help    ESC/Q . quit
```

Everything a key does is real physics, not a display prop: the gear ratio
trades felt draw force against banked twist per draw (work conservation);
disabling modules removes live bars (energy and, on the launcher, the cycle
cap scale); arrow mass changes velocity, range and grouping; powering off
the electronics kills the sensor-derived interlocks and leaves only the
mechanical protections (shear pin, ratchet stop, damped de-cock).

## Files

| File | Purpose |
|------|---------|
| `CB.py` | the entire digital twin (~4,300 lines, single file) |
| `Infornmational.md` | the design spec this twin implements |
| `goal.md` | the original task statement |
| `Overview.md` | engineering overview -- what's modelled and how |
| `About.md` | project context, provenance, and the disclaimers |
| `image*.png` | reference concept art (riser, pack, dart, display) |
| `referencecode/` | the architecture this follows (ASF.py et al.) |
| `export/` | OBJ/MTL output from `--export-obj` |

## A necessary word

This is a **conceptual engineering model, not a construction guide**. Real
devices at these energy levels require professional structural analysis,
FEA, materials testing, and compliance with local laws on projectile
launchers. The interlocks, fatigue margins and stress numbers are modelled,
not certified.
