# BoltSpec GD&T Pro

> **Professional bolt tolerance and GD&T analysis — runs entirely in the browser. No install. No server. No dependencies.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-Pure%20Vanilla-orange.svg)]()
[![Standards](https://img.shields.io/badge/Standards-ISO%20965--1%20%7C%20ISO%20286--1%20%7C%20ASME%20B1.1-blue.svg)]()
[![GD&T](https://img.shields.io/badge/GD%26T-ASME%20Y14.5-green.svg)]()

---

## What It Is

**BoltSpec GD&T Pro** is a single-file, zero-dependency engineering calculator for mechanical designers, quality engineers, and anyone who needs accurate fastener tolerance and GD&T analysis at their fingertips. Open the HTML file in any modern browser and start calculating — nothing to install, no account required.

It implements the full computational logic of **ISO 965-1**, **ISO 286-1**, **ASME B1.1**, and **ASME Y14.5** for metric, UNC, and UNF thread systems — covering everything from basic thread limits through to statistical tolerance stack-ups and thermal expansion correction.

---

## Feature Overview

### Thread Standards Supported
| Standard | Governing Document | Sizes |
|---|---|---|
| Metric | ISO 965-1 / ISO 286-1 | M2 – M24 |
| UNC | ASME B1.1 (Coarse) | #4 – 1 in |
| UNF | ASME B1.1 (Fine) | #4 – 1 in |

### Tolerance Classes
- **External (bolt):** 1A · 2A · 3A  
- **Internal (nut):** 1B · 2B · 3B  
- All classes computed from first principles using ISO 286-1 IT grade formulae

### Clearance Hole Analysis (ISO 286-1)
- H6 · H7 · H8 · H11 tolerance grades  
- Automatic medium-clearance pre-population on size change  
- Virtual Condition and Resultant Condition boundaries  
- Minimum / maximum assembly clearance

### GD&T Position Analysis (ASME Y14.5)
- **Cylindrical** (⌀ zone) and **Rectangular** (W × L zone) tolerance zones  
- **Floating fastener** and **fixed fastener** formulae  
- Material Condition modifiers: RFS · MMC · LMC  
- Bonus tolerance calculation at MMC / LMC  
- **Projected Tolerance Zone** with lever-arm perpendicularity contribution

### Full GD&T Controls
| Control | Description |
|---|---|
| True Position (⌖) | Cylindrical or rectangular zone from basic position |
| Perpendicularity (⊥) | Orientation deviation at 90° to datum plane |
| Profile of Surface (⌓) | 3D bilateral zone around theoretically exact surface |
| Profile of Line (⌢) | 2D cross-section zone |
| Circular Runout (↻) | FIM per cross-section about datum axis |
| Total Runout (⟳) | Full-surface FIM over axial traverse |
| Cylindricity (⌭) | Form deviation of cylindrical feature |
| Flatness (⏥) | Form deviation of planar feature |

### Statistical Stack-Up
- **Worst-Case (WC):** Conservative arithmetic sum  
- **RSS (σ-based):** Root-Sum-of-Squares, adjustable sigma level (1σ – 6σ)  
- Production yield percentage with standard normal CDF  
- Real-time σ violation warnings below 3σ

### Thermal & Finish Analysis
- 10 built-in materials with CTE values (steel grades, aluminium alloys, titanium, etc.)  
- Clearance-at-temperature calculation for dissimilar metal assemblies  
- Surface finish derating for interference fits (Ra crush depth model)

### Result Tabs
1. **Summary** — key limits and pass/fail status at a glance  
2. **GD&T Details** — virtual conditions, material condition tables, bonus tolerance  
3. **Thread Tables** — all three classes for the active size in one view  
4. **Stack-Up** — WC vs RSS comparison with yield table  
5. **Thermal & Finish** — clearance change at temperature, derating output  
6. **Export** — printable report with all results

---

## Files in This Repository

```
boltspec-gdtpro/
├── BoltSpec_GDT_Pro.html          # The calculator application (open this)
├── boltspec_gdt_pro_tutorial.html # Full interactive user tutorial
├── README.md                      # This file
├── CHANGELOG.md                   # Version history
├── CONTRIBUTING.md                # How to contribute
└── LICENSE                        # MIT License
```

---

## Quickstart

1. **Download** `BoltSpec_GDT_Pro.html` (or clone this repo)  
2. **Open** the file in Chrome, Firefox, Edge, or Safari  
3. **Select** your thread standard, size, and tolerance class  
4. **Enter** hole parameters and GD&T controls  
5. **Review** results across the six result tabs  
6. **Export** a printable report from the Export tab

No internet connection required after the initial font load.

---

## Tutorial

A complete 10-chapter interactive tutorial is included as `boltspec_gdt_pro_tutorial.html`. Open it alongside the calculator to follow worked examples:

- **Example A** — M6 Structural Bolt, General Purpose (floating fastener)  
- **Example B** — Aluminium Housing / Steel Bolt, Elevated Temperature (thermal verification)  
- **Example C** — UNC Fastener, Rectangular Zone, Statistical Stack-Up (production analysis)

The tutorial covers every input, every formula, and every result field with reference to the governing standard.

---

## Key Formulas Implemented

### Thread Geometry (ISO 965-1 / ASME B1.1)
```
d2 = D − 0.64952 × P      (pitch diameter)
d3 = D − 1.22687 × P      (external minor)
D1 = D − 1.08253 × P      (internal minor)
i  = 0.45 × Dm^(1/3) + 0.001 × Dm   (ISO 286-1 tolerance unit)
```

### Clearance & Virtual Condition
```
C_min   = D_min − d_max           (minimum assembly clearance)
VC_bolt = d_max + φt              (virtual condition, external)
VC_hole = D_min − φt              (virtual condition, internal)
ff_tol  = C_min / 2               (floating fastener position budget)
fix_tol = C_min                   (fixed fastener position budget)
```

### Statistical Stack-Up
```
T_wc  = Σ|tᵢ|                    (worst-case)
T_rss = √(Σtᵢ²)                  (1-sigma RSS)
T_stat = k × T_rss               (at sigma level k)
Yield  = 100 × (2Φ(k) − 1)       (standard normal CDF)
```

### Thermal Expansion
```
ΔC_thermal = (α_hole − α_bolt) × D_hole × ΔT
C_at_temp  = C_min + ΔC_thermal
```

---

## Browser Compatibility

| Browser | Status |
|---|---|
| Chrome 90+ | ✅ Full support |
| Firefox 88+ | ✅ Full support |
| Edge 90+ | ✅ Full support |
| Safari 14+ | ✅ Full support |
| IE 11 | ❌ Not supported |

---

## Standards Compliance Reference

| Domain | Standard |
|---|---|
| Metric thread limits | ISO 965-1:1998 |
| ISO tolerance system | ISO 286-1:2010 |
| Unified thread limits | ASME B1.1-2003 |
| GD&T definitions | ASME Y14.5-2018 |
| Clearance hole series | ISO 273:1979 |

---

## Contributing

Bug reports, feature requests, and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting.

Areas of particular interest:
- Additional thread standards (BSP / BSPP, Tr trapezoidal, MJ aerospace)
- Additional material CTE entries
- Localization (German, Japanese, Chinese)
- Accessibility improvements

---

## License

MIT License — see [LICENSE](LICENSE). Free for personal, academic, and commercial use. Attribution appreciated but not required.

---

## Author

**Herbert Weigelt**  
Automotive & Mechanical Engineering | Munich, Germany  
Development Engineering · GD&T · ISO/ASME Standards · VDI 2230 / VDA 2862 / IATF 16949

---

*Built for engineers, by an engineer. No frameworks were harmed in the making of this calculator.*
