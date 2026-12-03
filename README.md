<div align="center">

# ⚓ COLREG / 24 — 3D Bridge Simulator

**A single-file, 100% offline 3D WebGL maritime simulator for mastering IMO COLREG/1972 navigation lights, day shapes, sound signals, and bridge collision-avoidance decisions.**

[![Live Demo](https://img.shields.io/badge/Launch_Live_Simulator-GitHub_Pages-1565b5?style=for-the-badge&logo=githubpages&logoColor=white)](https://hyper066.github.io/colreg24/)
[![Version](https://img.shields.io/badge/Version-v1.2.0-5fb0ff?style=for-the-badge)](https://github.com/HyPer066/colreg24)
[![Offline](https://img.shields.io/badge/100%25_Offline-Single_HTML_File-0c7b72?style=for-the-badge)](https://github.com/HyPer066/colreg24)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero_(Vanilla_WebGL)-f4c167?style=for-the-badge&logoColor=black)](https://github.com/HyPer066/colreg24)
[![Languages](https://img.shields.io/badge/UI-EN_%2F_TR-2d5f94?style=for-the-badge)](https://github.com/HyPer066/colreg24)

<p>
  <a href="#-key-features">Features</a> ·
  <a href="#-scenarios--rule-coverage-14-scenarios">14 Scenarios</a> ·
  <a href="#-training-exam--decision-module">Training & Exam</a> ·
  <a href="#-sound-signals-rules-32-34--35">Sound Signals</a> ·
  <a href="#-archive-reference--glossary">Reference Hub</a> ·
  <a href="#-keyboard-shortcuts--accessibility">Shortcuts</a> ·
  <a href="#-quick-start">Quick Start</a>
</p>

</div>

---

## 🧭 Overview

**COLREG / 24** is an interactive **3D WebGL & Web Audio bridge training simulator** built for maritime cadets, deck officer candidates, and instructors. Everything—procedural 3D ship models, custom GLSL ocean and sky shaders, catenary towline physics, synthesized ship whistles, mini radar, interactive exams, QR sharing, and an embedded A4 PDF generator—runs inside **one self-contained `index.html` file (~717 KB)** with zero external libraries, CDNs, or backend servers.

It provides full interactive coverage of **Rule 23** (power-driven vessels), **Rule 24(a)–(i)** (towing and pushing), **Rule 27(a)–(h)** (vessels not under command or restricted in their ability to manoeuvre), **Rules 20–22 & Annex I** (visibility, light arcs, luminous ranges, and placement), **Rules 32, 34 & 35** (manoeuvring and fog sound signals), and **Rules 13–19** (bridge steering and sailing decisions).

---

## ✨ Key Features

### 🌊 3D WebGL Engine & Maritime Physics
* **Custom GLSL Shaders:** Dynamic wave geometry (Douglas sea state `0–9`, ocean swell `0–4`), bow waves and propeller wash, real-time light reflections on water, continuous 24-hour sky cycle (`Night / Twilight / Day`), stars, clouds, rain/snow particles, and thunderstorm lightning.
* **Dual Visual Modes:** Switch instantaneously between **Realistic 3D** (waves, coastline geography, funnel smoke, ambient vessel traffic) and **Clean Tactical View** (flat gridded sea, uncluttered hulls, live compass rose in Top-Down `90°` view).
* **Catenary Towline & Sheer Physics:** Real-time catenary curve calculation for astern tows with live **taut/slack** status, tension (`kN`), sag (`m`), stern-to-bow gap (`m`), and spring-damped tow sheer during helm turns.
* **Live Rule Threshold Detection:** Automatically updates lights, day shapes, and alerts across `50 m` (Rule 24(d) after masthead light), `200 m` (3 vertical masthead lights + day diamonds), `25 m` / `100 m` (Rule 24(g) partly submerged tow lights), `12 m` (Rule 27(g) exemption), and `1000 m` (Rule 27(f) mineclearance danger zone).
* **WMO Meteorology & Rule 20:** WMO 4377 visibility (`90–99`, `<50 m` to `≥50 km`), 12 WMO 4677 (`ww`) precipitation states, and Beaufort wind (`0–12`). Navigation lights automatically energise by day in restricted visibility (`VIS ≤ 96` or heavy precipitation) per Rule 20(c).

### 🎥 Camera Modes & Rule 22 Luminous Range Test
* **Fixed 3×3 Viewpoints:** Instant switching between Bow `000°`, Port `270°`, Starboard `090°`, Stern `180°`, Port Bow, Starboard Bow, Port Quarter, Starboard Quarter, and Top-Down `90°`.
* **Horizontal 360° Orbit:** Smooth orbital inspection around the vessel or tow (`Drag` or `A / D`).
* **Free-Cam (6-DOF Flight):** Accelerating free flight (`W A S D`, `Space / Shift`, `Ctrl / Alt`) with an automatic on-screen **Touch Flight Pad** on mobile devices.
* **Rule 22 Range Test (`0.25 – 7 NM`):** Logarithmic observer distance slider and `6×` binoculars zoom to watch `6 NM / 5 NM / 3 NM / 2 NM / 1 NM` lights extinguish at their exact luminous or fog-limited range.
* **8 Onboard Stations:** Forward Window, Aft Window, Port/Starboard Bridge Wings, Port/Starboard Rails, Deck Forward, and Deck Aft—accessible via a quick bottom **Onboard Bar**.

### 📡 Live Observation, Light Sectors & Mini Radar
* **Live Observation Card:** Dynamically computes every light and day shape physically visible from the current camera angle (accounting for horizontal arcs, luminous range, fog, and ray-cast hull occlusion), grouped by vessel alongside towline physics and day-shape recognition range.
* **Rule 21 Sector Overlays:** Projects `225°` masthead, `112.5°` sidelight, `135°` sternlight, and yellow towing light arcs onto the sea plane.
* **Draggable Mini Radar:** Head-Up (`H↑`) / North-Up (`N↑`), Auto or manual range (`250 m – 4 km`), target velocity vectors, real-time **CPA / TCPA** readouts, and close-quarters danger alerts.
* **30-Second Interactive UI Tour:** Built-in 5-step guided spotlight tour with a live `200 m` threshold demo and Welcome Card for first-time users.

---

## 🚢 Scenarios & Rule Coverage (14 Scenarios)

| # | COLREG Rule | Scenario | Key Lights & Day Shapes |
| :-: | :--- | :--- | :--- |
| 1 | `24(a) · (d) · (e)` | **Towing Astern** | 2 or 3 vertical masthead lights (`>200 m`), yellow towing light above sternlight, day diamonds (`>200 m`) |
| 2 | `24(b) · 23` | **Composite Unit** | Rigidly connected pushing/pushed craft lit as a single power-driven vessel (Rule 23) |
| 3 | `24(c) · (d) · (f)(i)` | **Pushing Ahead** | 2 vertical masthead lights (no yellow towing light); pushed craft shows sidelights forward |
| 4 | `24(c) · (d) · (f)(ii)` | **Towing Alongside** | 2 vertical masthead lights; craft alongside shows sternlight and sidelights at its forward end |
| 5 | `24(a) · (d) · (g)` | **Partly Submerged Tow** | All-round white end lights (`≥25 m` +2 side lights, `>100 m` intermediate lights), dracone exemption, aft/fwd diamonds |
| 6 | `24(a) · (d) · (h)` | **Impracticable Tow** | Unlit towed object illuminated by searchlight to indicate its presence |
| 7 | `24(i) · 36` | **Distress Assistance** | Vessel not normally towing assisting a vessel in distress, illuminating the towline under Rule 36 |
| 8 | `24(a)(d)(e) + 27(c)` | **Restricted Manoeuvrability Tow** | Rule 24(a) towing lights/shapes plus vertical Red–White–Red / Ball–Diamond–Ball |
| 9 | `23` | **Open Sea · Normal Ship** | Standard power-driven vessel underway (`<50 m` / `≥50 m`) |
| 10 | `27(a)` | **Not Under Command (NUC)** | 2 vertical all-round red lights / 2 black balls; sidelights & sternlight only when making way (never mastheads) |
| 11 | `27(b)` | **Restricted Manoeuvrability (RAM)** | Vertical Red–White–Red / Ball–Diamond–Ball; adds Rule 23 lights when making way |
| 12 | `27(d)` | **Dredging / Underwater Ops** | Centre R–W–R + Obstructed side (2 red / 2 balls) & Passable side (2 green / 2 diamonds), reversible port/stbd |
| 13 | `27(e)` | **Diving Operations (Small Craft)** | Vertical Red–White–Red + rigid 360° International Code Flag **"A"** (`≥1 m`) |
| 14 | `27(f)` | **Mineclearance Operations** | Rule 23 lights plus 3 all-round green lights / 3 black balls in a triangle (`⚠ 1000 m` danger zone) |

<details>
<summary><b>⚓ Procedural 3D Fleet (19 Vessel Types + 7 Barge Formations)</b></summary>

* **Vessel 1 — Towing / Pushing / Special Ops (9 types):** Harbour Tug (`34 m`), Ocean Rescue Tug (`48 m`), Push Tug (`32 m`), AHTS Support Vessel (`77 m`), Container / Cargo Ship (`142 m`), Rescue Corvette (`83 m`), Dredger (`68 m`), Diving Support Craft (`14 m`), Mineclearance Vessel (`54 m`).
* **Vessel 2 — Towed / Pushed (10 types):** Container Ship (`144 m`), LNG / LPG Tanker (`132 m`), VLCC Oil Tanker (`320 m`), Cruise Ship (`184 m`), Ro-Ro Carrier (`157 m`), Bulk Carrier (`162 m`), Flat-deck Barge (`63 m`), Multi-barge Group (`100 m` — 7 formations: `2×2`, `2×3`, `3×2`, `3×3`, `1×3`, `1×4`, `Staggered 2×3`), Semi-submerged Platform (`98 m`), Dracone Fuel Barge (`75 m`).
* Length, breadth, and superstructure height are smoothly adjustable within realistic ship profiles.

</details>

---

## 🎓 Training, Exam & Decision Module

The **Learn** tab organizes four dedicated training workflows with persistent local progress:

1. **📘 Guided 3D Tutorials (10 Lessons · 40 Steps):**
   Step-by-step interactive 3D walkthroughs, each paired with a 3-question mini test:
   *Towing Astern* · *Pushing & Towing Alongside* · *Partly Submerged Objects* · *Restricted Manoeuvre & Assistance* · *Light Sectors (Rule 21)* · *Restricted Visibility (Rules 20 & 35)* · *50 m Threshold & Rule 22 Ranges* · *Rule 27: NUC & RAM* · *Rule 27: Diving, Mineclearance & Notes* · *Sound Signals (Rules 34 & 35)*.
2. **🎓 Exams & Topic Quizzes (168-Item Question Bank):**
   * **20-Question Timed Exam:** Configurable timer (`Untimed / 10 / 20 / 30 min`) and pass threshold (`50%–95%`), topic performance bars, weak-area recommendations, 1-click 3D review for missed items, and downloadable **A4 PDF Certificate / Score Report**.
   * **Quick & Topic Tests:** Mixed, Pure 3D Lights & Shapes, Rule Knowledge, Sound Signals (Listen & ID), Rule 24, Rule 27, Lights & Ranges (`20–23`), Other Vessels (`25–29`), Steering & Sound (`13–15, 34–36`), and **Review My Mistakes**.
   * **Free Practice ("What Do I See?"):** Hides the HUD title and Live Observation for open-ended night light or day-shape identification drills.
3. **🧭 Bridge Decision Mode (38 Scenarios):**
   Places you on your own bridge (`Own / Bridge / Target / Top` cameras + live decision radar) across **19 night, 12 day, and 7 restricted-visibility fog encounters** covering Rules `13`, `14`, `15`, `16–17`, `18 & 27`, `19`, and the critical `Rule 24 vs Rule 27(c)` distinction. Every answered scenario renders a **post-answer tactical vector plot** showing own course, target course, relative motion, CPA, and recommended action.
4. **📋 Custom Quiz Builder & Classroom Sharing:**
   Filter by topic and visibility (`Night / Day / Fog`), curate and reorder up to **50 questions**, toggle option shuffling and explanations, and share directly via compact **`#cq=...` links**, **QR codes**, or offline **JSON quiz templates**. Learning progress can also be exported and restored via JSON backup.

---

## 🔊 Sound Signals (Rules 32, 34 & 35)

* **Zero-Asset Web Audio Synthesis:** Generates multi-oscillator ship horn blasts whose fundamental pitch adapts automatically to vessel length (`<75 m`, `75–200 m`, `≥200 m`).
* **12 International Signals:** Full set of Rule 34 manoeuvring, warning, narrow-channel overtaking, and bend signals (`●`, `● ●`, `● ● ●`, `● ● ● ● ●`, `— — ●`, `— — ● ●`, `— ● — ●`, `—`) and Rule 35 fog signals (`—`, `— —`, `— ● ●`, `— ● ● ●`).
* **Visual Pattern HUD & Auto Fog Loop:** Works even when muted via an animated live dot/dash HUD; in restricted visibility, automatically cycles the appropriate Rule 35 signal (including a manned towed vessel sounding `35(e)` right after the tug's `35(c)`).

---

## 📖 Archive, Reference & Glossary

Press **`R`** (or click **Rules & Ref.**) to open the 3-tab reference centre:

1. **Rules 24 & 27:** All 9 paragraphs of Rule 24 and 8 paragraphs of Rule 27 (EN/TR) with colour-coded light/shape badges, live search, active-scene highlighting, and 1-click **Open 3D** jumps.
2. **Rules 21–22 · Annex I · Sound:** SVG horizontal arc diagrams for Rule 21, a dynamic Rule 22 luminous-range table highlighting your active Vessel 1 length, Annex I positioning/spacing/shape rules, and clickable playback for all 12 sound signals.
3. **Maritime Glossary (67 Terms):** Bilingual (EN/TR) searchable glossary across 6 categories (*Lights & Shapes*, *Rules 24 & 27*, *Steering & Radar*, *Sound*, *Vessel & Parts*, *Weather & Sea*), sortable by rule or alphabetically, with direct links to related clauses, sound signals, and 3D scenes.

---

## 📄 Offline Export & Sharing

* **PNG Screenshot:** Captures the 3D WebGL view, tactical HUD labels, mini radar, and timestamped metadata bar.
* **A4 Lesson Note / Quiz Sheet PDF:** Generated 100% client-side with embedded Unicode fonts—includes the 3D scene image, visible lights/shapes, vessel dimensions, environmental conditions, relevant COLREG text, lined notes space, and a scannable **QR code** that restores the exact scene.
* **A4 Exam Certificate / Score Report PDF:** Printable report with optional candidate name, score, pass/fail badge, topic breakdown, and review checklist.
* **Bit-Packed URL & QR Sharing:** Encodes the full 3D scene state (scenario, fleet, dimensions, towline, weather, clock, land seed, overlays, and viewpoint) into a compact `#2...` hash URL and built-in QR code.

---

## ⌨️ Keyboard Shortcuts & Accessibility

| Key | Action |
| :--- | :--- |
| `?` | Toggle Help, Quick Guide & Shortcuts dialog |
| `M` | Toggle sound signals ON / mute |
| `R` | Open Archive & Reference drawer |
| `F` | Toggle fullscreen |
| `Esc` | Close active dialog or UI Tour |
| `W A S D` / `↑ ← ↓ →` | Fly in Free-Cam · Orbit 360° with `A / D` |
| `Space` / `Shift` | Ascend / descend in Free-Cam |
| `Ctrl` / `Alt` | Slow / fast speed modifier in Free-Cam |
| `1` – `4` / `Enter` | Select quiz option / advance to next question |

* **Accessibility:** Full keyboard navigation (`Tab / Shift+Tab` with dialog focus trapping), Dark & Light themes, **Reduced Motion** mode, and live screen-reader scene descriptions (`aria-live`).

---

## 🚀 Quick Start

### Use Online
Open directly via GitHub Pages:
👉 **[[https://oakbulut-dev.github.io/colreg24/]](https://oakbulut-dev.github.io/colreg24/)**

### Use 100% Offline
Download `index.html` (or click **Download HTML** in the simulator footer to save `colreg24-v1_2_0.html`) and open it directly in any modern WebGL-capable browser—no build step, local server, or internet connection required.

    git clone https://github.com/oakbulut-dev/colreg24.git
    cd colreg24
    # Open index.html directly in your browser

---

## ⚠️ Disclaimer

> This simulator is built strictly for **maritime training and self-assessment**. It is **not** an official legal text of the IMO COLREG/1972 Regulations, a navigational publication, or an operational bridge instrument, and must never be used for real-world navigation.

---

<div align="center">
  Built by <a href="https://github.com/HyPer066"><strong>HyPer066</strong></a> · <a href="https://hyper066.github.io/colreg24/">Live Simulator</a>
</div>
