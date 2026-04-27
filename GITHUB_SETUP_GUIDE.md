# GitHub Setup & Maximization Guide
# BoltSpec GD&T Pro

---

## PART 1 — CREATE YOUR REPOSITORY (One-time setup)

### Step 1: Create a GitHub Account (if you don't have one)
1. Go to https://github.com/signup
2. Choose a username — use your real name or a professional handle.
   Recommendation: `HerbertWeigelt` or `hweigelt-eng`
3. Verify your email address.

---

### Step 2: Create the Repository
1. Click the **+** button top-right → **New repository**
2. Fill in:
   - **Repository name:** `boltspec-gdtpro`
   - **Description:** `Professional bolt tolerance & GD&T calculator — ISO 965-1, ISO 286-1, ASME B1.1/Y14.5 — pure HTML, zero dependencies`
   - **Visibility:** Public (required for GitHub Pages hosting)
   - ✅ Check **Add a README file** — you will replace it immediately
3. Click **Create repository**

---

### Step 3: Upload Your Files
On the repository page:
1. Click **Add file** → **Upload files**
2. Upload all of the following:
   - `BoltSpec_GDT_Pro.html`
   - `boltspec_gdt_pro_tutorial.html`
   - `README.md` (replace the placeholder one)
   - `CHANGELOG.md`
   - `CONTRIBUTING.md`
   - `LICENSE`
3. Commit message: `Initial release v1.0.0 — BoltSpec GD&T Pro`
4. Click **Commit changes**

For the issue templates (`.github/ISSUE_TEMPLATE/`), use the **Create new file** option
and type the path manually: `.github/ISSUE_TEMPLATE/bug_report.md`

---

### Step 4: Enable GitHub Pages (Free Hosting)
This makes your calculator available as a live URL anyone can open.

1. Go to your repository → **Settings** tab
2. Left sidebar → **Pages**
3. Source: **Deploy from a branch**
4. Branch: **main** | Folder: **/ (root)**
5. Click **Save**
6. Wait 2–3 minutes. Your calculator will be live at:
   `https://YOUR_USERNAME.github.io/boltspec-gdtpro/BoltSpec_GDT_Pro.html`
   Tutorial at:
   `https://YOUR_USERNAME.github.io/boltspec-gdtpro/boltspec_gdt_pro_tutorial.html`

Update the README.md with these live URLs after they are confirmed working.

---

### Step 5: Add Repository Topics (Tags)
On the repository main page, click the ⚙️ gear next to **About** (top right of the code view).

Add these topics:
```
gdt  bolt-tolerance  fastener  mechanical-engineering  iso-965
asme-y145  thread-calculator  tolerance-analysis  automotive-engineering
html5  zero-dependency  engineering-tools
```

Topics make your repo discoverable in GitHub search.

---

### Step 6: Add a Repository Description & Links
In the same **About** panel:
- **Description:** `Browser-based bolt tolerance & GD&T calculator. ISO 965-1, ISO 286-1, ASME B1.1/Y14.5. No install required.`
- **Website:** Paste your GitHub Pages URL from Step 4

---

## PART 2 — MAXIMIZE YOUR VISIBILITY & IMPACT

### A. README Quality (Done — you have it)
Your README already has:
- Badges (standards, license)
- Feature tables
- Formula reference
- Quickstart instructions
- Browser compatibility table
These are the signals that tell engineers "this is serious work."

---

### B. Add a Screenshot or Demo GIF
This is the single highest-impact thing you can do after the initial upload.

1. Open `BoltSpec_GDT_Pro.html` in Chrome
2. Set up an M6, 2A, H7, φt=0.200 calculation (the worked example)
3. Take a screenshot of the Summary tab result (Windows: Win+Shift+S, Mac: Cmd+Shift+4)
4. Save as `docs/screenshot.png` and upload to the repo
5. Add this line to your README just below the title badges:

```markdown
![BoltSpec GD&T Pro — M6 2A H7 Summary](docs/screenshot.png)
```

Engineers decide in 3 seconds whether to investigate further. A screenshot of real results does this better than any paragraph.

---

### C. Pin the Repository to Your Profile
1. Go to your GitHub profile (`github.com/YOUR_USERNAME`)
2. Click **Customize your profile** → **Pin a repository**
3. Select `boltspec-gdtpro`

This ensures anyone viewing your profile sees it immediately.

---

### D. Create a GitHub Profile README
This is a special repository named exactly the same as your username.

1. Create repo: `YOUR_USERNAME/YOUR_USERNAME` (e.g. `hweigelt-eng/hweigelt-eng`)
2. Add `README.md` with content like:

```markdown
## Herbert Weigelt — Automotive & Mechanical Engineering

**Munich, Germany · Automotive OEM & Tier 1 Supplier Engineering**

- 🔩 Development Engineering · GD&T · ISO/ASME Standards
- 🚗 BMW AG · EDAG · APTIV · MAGNA Telemotive · Rolls-Royce
- 📐 CATIA V5 · Windchill · DFMEA · VDI 2230 · IATF 16949
- 🛠️ Open-source engineering tools:

| Tool | Description |
|------|-------------|
| [BoltSpec GD&T Pro](https://github.com/YOUR_USERNAME/boltspec-gdtpro) | Bolt tolerance & GD&T calculator — ISO 965-1, ASME Y14.5 |
```

---

### E. Create a Release (Versioning)
1. On the repo page, right sidebar → **Releases** → **Create a new release**
2. Tag version: `v1.0.0`
3. Release title: `BoltSpec GD&T Pro v1.0.0 — Initial Release`
4. Description: copy the v1.0.0 section from CHANGELOG.md
5. Attach both HTML files as release assets
6. Click **Publish release**

Releases give users a stable download point and make your project look maintained and versioned — which it is.

---

### F. Share in Engineering Communities
These are the forums where your target audience actually is:

| Community | Where to post | What to say |
|---|---|---|
| Reddit r/engineering | New post | "I built a zero-install bolt tolerance + GD&T calculator" |
| Reddit r/mechanicalengineering | New post | Same — different audience |
| Reddit r/cad | New post | Focus on GD&T analysis angle |
| LinkedIn | Post with screenshot | Tag: #GDT #MechanicalEngineering #Fasteners #ISO #ASME |
| Engineering Stack Exchange | Don't post — answer questions and link as a resource | "For the ISO 965-1 calculation, I also built a calculator that..." |
| GrabCAD Community | Blog post | Automotive/CAD-heavy audience |
| XING (German) | Post in engineering groups | Relevant for DACH region |

**Key message to lead with:** "No install. No account. Open the HTML file and it works. ISO 965-1, ISO 286-1, ASME B1.1 and Y14.5 — all in one page."

The zero-dependency angle is genuinely unusual and valuable — most engineers are tired of tools that need accounts, servers, or Python environments.

---

### G. LinkedIn Post Template

```
I built a free, browser-based bolt tolerance and GD&T calculator.

✅ Zero install — open the HTML file and it works
✅ ISO 965-1 · ISO 286-1 · ASME B1.1 · ASME Y14.5
✅ Metric, UNC, UNF thread standards
✅ Full GD&T analysis: position, perpendicularity, profile, runout
✅ Statistical stack-up (Worst-Case + RSS, adjustable sigma)
✅ Thermal expansion correction for dissimilar metals
✅ Includes a complete 10-chapter interactive tutorial

Free and open-source: [YOUR GITHUB PAGES URL]

Useful for mechanical/structural design review, GD&T tolerance budgeting,
or anyone who doesn't want to spin up a spreadsheet every time.

#MechanicalEngineering #GDT #Fasteners #ISO9651 #ASMEY145 #AutomotiveEngineering
```

---

### H. Keep the Repository Active
GitHub's activity graph is visible to anyone — including recruiters.

- Fix bugs promptly (even small ones = commits = activity)
- Add new thread standards in minor versions (1.1.0, 1.2.0)
- Respond to Issues within 48 hours
- Update CHANGELOG.md with every change

A well-maintained open-source tool is a portfolio piece that works continuously, unlike a PDF resume.

---

## PART 3 — PROFESSIONAL POSITIONING

### Why This Matters for Your Career
This repository demonstrates:
1. **Deep standards knowledge** — ISO 965-1, ISO 286-1, ASME Y14.5, VDI 2230 understanding
2. **Engineering rigour** — formulas cited to source, verified results, proper error handling
3. **Execution** — a finished, usable tool (not a prototype or half-built demo)
4. **Communication** — the tutorial shows you can explain complex topics clearly

For roles at TRATON, MAN, ZF, Schaeffler, or similar Tier 1/OEM employers, this is the kind of initiative that differentiates a candidate. Link it from your CV under a "Projects" or "Tools" section.

### CV Entry (German format)
```
Eigenprojekte / Open-Source
BoltSpec GD&T Pro (2026) — github.com/YOUR_USERNAME/boltspec-gdtpro
  Browserbasierter Schraubentoleranz- und GD&T-Rechner (HTML5, Vanilla JS)
  Standards: ISO 965-1, ISO 286-1, ASME B1.1, ASME Y14.5
  Funktionen: Toleranzklassenberechnung, Lage- und Formtoleranzanalyse,
              statistische Toleranzrechnung (WC/RSS), Thermalanalyse
```

---

*Last updated: April 2026*
