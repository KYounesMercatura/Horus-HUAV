# HORUS HUAV — Hybrid Underwater-Air Vehicle

**HORUS** is a fixed-wing Hybrid Underwater-Air Vehicle (HUAV) designed for Mediterranean maritime operations. It transitions between aerial fixed-wing cruise and underwater transit using a folding wing mechanism, T200 thrusters, and a variable buoyancy system (VBS).

---

## Vehicle Overview

| Parameter | Value |
|-----------|-------|
| AUW | 13.50 kg |
| Wingspan | 2,455 mm |
| Wing profile | NACA 4415 |
| Aspect ratio | 7.5 |
| Air cruise speed | 20 m/s |
| Air L/D | 11.3 |
| Hover power | 2,013 W |
| UW drag (folded) | 11.24 N @ 1 m/s |
| UW cruise speed | 1.11 m/s |
| UW power budget | 42 W |
| Max depth | 10 m |
| VBS | Syringe pump, 800 mL, 0.8 W |

---

## UW Operating Modes

| Mode | Wing State | Drag @ 1 m/s |
|------|-----------|-------------|
| Transit / folded | Outer panels swept aft | **11.24 N** |
| EagleRay / diving | Wings fully deployed | **25.1 N** |

---

## Transit Drag Breakdown (V4 Validated Baseline)

| Component | Drag (N) | % of Total |
|-----------|----------|-----------|
| Fuselage | 1.09 | 9.7% |
| Inner wing stub (400 mm each side) | 1.61 | 14.4% |
| Outer wing (folded aft) | 2.45 | 21.9% |
| V-tail (dorsal fold) | 1.00 | 8.9% |
| Motor cowlings (×4 cylinders) | **3.44** | **30.7%** |
| Arms + props (folded) | 0.35 | 3.1% |
| Junctions / interference | 0.27 | 2.4% |
| Misc 10% | 1.03 | 9.2% |
| **Total** | **11.24 N** | |

The motor cowlings are the **dominant UW drag source at 31% of total** — the primary target for enhancement.

---

## Enhancement Analysis (Validated — March 2026)

Three enhancements were computed and validated against the 11.24 N baseline.
Full derivation: [`HORUS_ENHANCEMENT_ANALYSIS.md`](validation/HORUS_ENHANCEMENT_ANALYSIS.md)

### Enhancement 1 — Conformal Aft Wing Fold

**Concept:** Outer panel (761 mm) sweeps fully aft so chord lies parallel to flow.
Eliminates face drag from blunt-folded leading edge.

| Check | Result |
|-------|--------|
| Fold tip at X=1339 mm (fuse ends 1120 mm) | 219 mm overhang → 135° sweep recommended |
| Aft arm conflict at X=750 mm | ✓ Resolved by sequential interlock (arms fold first) |
| Inner spar SF at 3.5g | SF = 1.86× (passes SF2, fails SF3) → keep 400 mm stub |

**Drag saved:** ~0.85 N (outer wing) + 0.31 N (root fairing) = **~1.2 N**

### Enhancement 2 — Teardrop Motor Cowlings

**Concept:** Replace cylindrical cowlings (Cd = 0.60) with NACA 0030-profile teardrop fairings (Cd = 0.08).

| Parameter | Cylinder | Teardrop |
|-----------|---------|---------|
| Cd (effective) | 0.60 | 0.08 |
| Re @ 1 m/s | 64,338 | 110,294 |
| Drag per cowling | 0.864 N | 0.115 N |
| Total (×4) | **3.46 N** | **0.46 N** |
| **Saved** | | **3.00 N (87%)** |

Reference: Abbott & von Doenhoff, NACA 0030 at Re~10⁵.
Mass penalty: +40 g (negligible at 0.3% AUW).

### Enhancement 3 — T200 Thruster Repositioning

**Concept:** Move T200 from X=1130 mm to X=650 mm to reduce pitch-surge control coupling.

```
Pitch coupling arm: |X_T200 − X_CG|
Current (X=1130): arm = 640 mm → 14.6° pitch/s² at 10% thrust error
Proposed (X=650): arm = 160 mm → 3.7° pitch/s²
Reduction: 75% less coupling — near-SISO control behaviour
```

Drag change: **zero** (same pod, same Re). Pure control benefit.

### Combined Results

| Component | Baseline (N) | Enhanced (N) | Saved (N) |
|-----------|-------------|-------------|----------|
| Fuselage | 1.09 | 1.09 | 0.00 |
| Inner wing | 1.61 | 1.30 | 0.31 |
| Outer wing | 2.45 | 1.60 | 0.85 |
| V-tail | 1.00 | 1.00 | 0.00 |
| **Motor cowlings** | **3.44** | **0.46** | **2.98** |
| Arms | 0.35 | 0.35 | 0.00 |
| Junctions | 0.27 | 0.20 | 0.07 |
| Misc | 1.03 | 0.87 | 0.16 |
| **Total** | **11.24 N** | **6.87 N** | **4.37 N** |
| **Reduction** | | | **38.9%** |

### Performance Impact

| Metric | Baseline | Enhanced | Gain |
|--------|---------|---------|------|
| UW drag @ 1 m/s | 11.24 N | 6.87 N | −38.9% |
| Max speed | 1.27 m/s | 1.50 m/s | +18% |
| Cruise speed | 1.11 m/s | 1.31 m/s | +18% |
| 2hr range | 8.0 km | 9.4 km | +18% |

---

## Structural Validation

**CF spar: ∅18 mm OD / ∅15 mm ID**

```
I = π/64 × (0.018⁴ − 0.015⁴) = 2.668×10⁻⁹ m⁴
σ_ult = 600 MPa (conservative CF, 0° fiber)
```

| Inner span | M_root at 3.5g | σ (MPa) | SF |
|-----------|---------------|---------|-----|
| 400 mm (current) | 95.9 Nm | 323 | 1.86× |
| 200 mm | 69.4 Nm | 234 | 2.57× |

Decision: **Retain 400 mm inner stub** — shortening does not achieve SF=3 and saves minimal drag.

---

## Design Comparison — HORUS vs R4

| Metric | HORUS V4 | HORUS Enhanced | R4 |
|--------|---------|---------------|-----|
| AUW (kg) | 13.5 | 13.5 | 19.0 |
| Wingspan (m) | 2.455 | 2.455 | 1.530 |
| Aspect ratio | 7.5 | 7.5 | 4.0 |
| Hover power (W) | 2,013 | 2,013 | 5,362 |
| UW drag @ 1m/s (N) | 11.24 | **6.87** | 17.5 |
| Wing % UW drag | 36% | 29% | **90%** |
| UW cruise (m/s) | 1.11 | 1.31 | 1.0 |
| Air endurance (min) | ~26 | ~26 | ~14.5 |
| Depth (m) | 10 | 10 | 25 |
| UW battery (Wh) | ~84 | ~84 | 504 |

R4's wing contributes **90% of its UW drag** — this is the critical design challenge for R4. Adopting a conformal aft fold would reduce R4's UW drag from 17.5 N to an estimated 4–6 N.

---

## Open Design Questions

1. **Plain flap integration (R3→R4)** — R4 added plain flaps to reduce wing area. What is the new wing area and target CL_max? This enables Enhancement #4 computation.
2. **T200 at 820 mm (R4) vs 650 mm (HORUS)** — R4's wing TE at ~862 mm forces 820 mm. HORUS wing TE at 807 mm allows 650 mm. Both are valid.
3. **Depth 25 m** — Hard mission requirement or margin? Impacts hull mass budget significantly.

---

## Validation Suite

All computations are fully reproducible:

```bash
# Run all 7 computations
python3 validation/horus_enhancements_v1.py

# Equation truth suite (74 tests)
python3 validation/equations_truth.py

# V-fold dihedral sweep
python3 validation/horus_vfold_analysis.py
```

Results saved automatically to JSON alongside each script.

---

## Repository Structure

```
Horus-HUAV/
├── README.md                         ← this file
├── validation/
│   ├── horus_enhancements_v1.py      ← primary: all 7 computations
│   ├── horus_enhancements_v1.json    ← results
│   ├── HORUS_ENHANCEMENT_ANALYSIS.md ← full step-by-step math report
│   ├── equations_truth.py            ← 74-test truth suite
│   ├── horus_vfold_analysis.py       ← V-fold sweep analysis
│   ├── structural_analysis.py        ← spar/beam FEA
│   └── [35+ additional scripts]
└── blender/
    ├── horus_blender_v7.py           ← V4 full VFX-quality render
    └── horus_blender_v8.py           ← Enhanced config visualisation
```

---

## Formula Reference

| Formula | Use |
|---------|-----|
| `q = ½ρV²` | Dynamic pressure (ρ=1029 kg/m³ Med) |
| `Cf = 0.075/(log₁₀Re − 2)²` | Turbulent skin friction (ITTC) |
| `k = 1 + 2(t/c) + 60(t/c)⁴` | Wing form factor (Torenbeek) |
| `D = q·Cd·A` | Pressure drag (bluff bodies) |
| `D = q·Cf·k·S_wet` | Friction drag (streamlined bodies) |
| `V_max = (Pη/D)^(1/3)` | Max speed from power budget |
| `σ = Mc/I` | Bending stress at spar root |
| `α = ΔT·arm/I_pitch` | Pitch coupling angular acceleration |

---

*All analysis performed March 2026. Computations reproducible from scripts in /validation.*
