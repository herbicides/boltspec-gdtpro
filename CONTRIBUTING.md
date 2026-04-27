# Contributing to BoltSpec GD&T Pro

Thank you for taking the time to contribute. This document explains how to do it well.

---

## Ways to Contribute

### 1. Report a Bug
Open an [Issue](../../issues/new) and use the **Bug report** label. Include:
- What you did (inputs you entered)
- What you expected to happen
- What actually happened
- Browser and OS version

### 2. Request a Feature
Open an [Issue](../../issues/new) with the **Enhancement** label. Describe:
- The engineering problem you are trying to solve
- Which standard or formula you believe should be added
- A reference to the governing document if applicable (ISO, ASME, DIN, etc.)

### 3. Submit a Pull Request

**Before starting substantial work, open an Issue first** to avoid duplicated effort.

#### Setup
This is a pure-HTML / vanilla-JS project. No build tools or package managers are required.

```bash
git clone https://github.com/YOUR_USERNAME/boltspec-gdtpro.git
cd boltspec-gdtpro
# Open BoltSpec_GDT_Pro.html directly in your browser
```

#### Pull Request Checklist
- [ ] Code changes are in `BoltSpec_GDT_Pro.html` (single file — keep it that way)
- [ ] Any new formula includes a comment citing the governing standard and clause
- [ ] Numerical results have been verified against an independent source (textbook, standard table, or hand calculation)
- [ ] No external runtime dependencies added (CDN fonts are acceptable)
- [ ] The file still opens and calculates correctly when loaded as a local file (no server required)
- [ ] PR description explains what was changed and why

---

## Code Style

- Vanilla JavaScript only — no frameworks, no transpilers
- Comments in English
- Formula comments must cite the standard: `// ISO 965-1:1998, Table 3`
- Keep all logic in the single HTML file to preserve the zero-dependency guarantee

---

## Numerical Accuracy

All computed values must match the governing standard's published tables to within rounding tolerance. When adding a new thread size or standard, cross-check at least three size/class combinations against the standard's published tabular values.

---

## Standards Reference

| Domain | Standard to cite |
|---|---|
| Metric thread geometry | ISO 965-1:1998 |
| ISO tolerances | ISO 286-1:2010 |
| Unified threads | ASME B1.1-2003 |
| GD&T | ASME Y14.5-2018 |
| Clearance holes | ISO 273:1979 |

---

## License

By contributing, you agree that your contributions will be licensed under the project's MIT License.
