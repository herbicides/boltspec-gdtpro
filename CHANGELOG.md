# Changelog

All notable changes to BoltSpec GD&T Pro are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] — 2026-04-27

### Added
- Initial public release
- Metric (ISO 965-1), UNC, and UNF thread standard support
- Tolerance classes 1A/1B, 2A/2B, 3A/3B computed from first principles (ISO 286-1)
- Clearance hole analysis with H6, H7, H8, H11 tolerance grades
- GD&T position analysis: cylindrical and rectangular tolerance zones
- Floating and fixed fastener position budget formulae
- Material condition modifiers: RFS, MMC, LMC with bonus tolerance
- Projected tolerance zone with perpendicularity lever-arm calculation
- Full GD&T control set: position, perpendicularity, profile, runout, cylindricity, flatness
- Statistical stack-up: Worst-Case and RSS methods with adjustable sigma level
- Production yield calculation using standard normal CDF
- Thermal expansion analysis for dissimilar metal assemblies
- Surface finish derating model for interference fits (Ra crush depth)
- Six result tabs: Summary, GD&T Details, Thread Tables, Stack-Up, Thermal & Finish, Export
- Real-time input validation with error and advisory warning system
- Auto-recalculation on all input events
- Printable export report
- Interactive 10-chapter tutorial with three worked examples
- Full symbols and formulas reference appendix
- Print-optimised CSS for both calculator and tutorial
- Responsive layout for tablet and mobile viewports

---

## Roadmap

### Planned for v1.1.0
- BSP / BSPP pipe thread standard
- MJ aerospace thread standard (AS8879)
- Additional material CTE database entries (Inconel, PEEK, Cast Iron)
- CSV export of calculation results

### Planned for v1.2.0
- Trapezoidal thread standard (DIN 103 / ISO 2901 — Tr)
- Multi-fastener bolt pattern analysis
- German language (DE) localisation

### Under Consideration
- ASME Y14.5-2009 compatibility mode
- VDI 2230 bolt joint design integration
- Datum reference frame visualisation
