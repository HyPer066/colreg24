# COLREG / 24 — 3D Bridge Simulator

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-1565b5?style=for-the-badge)](https://hyper066.github.io/colreg24/)
[![Single File](https://img.shields.io/badge/Single_File-HTML_%2B_WebGL-0c7b72?style=for-the-badge)](#offline-usage)
[![Offline](https://img.shields.io/badge/100%25_Offline-Zero_Dependencies-486073?style=for-the-badge)](#offline-usage)
[![Languages](https://img.shields.io/badge/UI-EN_%7C_TR-2d5f94?style=for-the-badge)](#)

An interactive, zero-dependency **3D WebGL bridge simulator** packed into a single standalone HTML file (~340 KB) for studying **COLREG 1972 Rule 24** (towing and pushing operations), navigation lights (Rules 20–23), day shapes (Annex I), and restricted manoeuvrability scenarios.

👉 **Launch Simulator:** [https://hyper066.github.io/colreg24/](https://hyper066.github.io/colreg24/)

---

## Key Features

### 1. Operation Scenarios (9 Scenarios)
Lights and day shapes update dynamically whenever statutory thresholds are crossed: vessel length (`≥ 50 m`), total stern-to-stern tow length (`> 200 m`), and partly submerged tow breadth (`≥ 25 m`) or length (`> 100 m`).

| # | Scenario | COLREG Rules |
| :-: | :--- | :--- |
| 1 | **Towing Astern** | `24(a) · (d) · (e)` |
| 2 | **Composite Unit** | `24(b) · 23` |
| 3 | **Pushing Ahead** | `24(c) · (d) · (f)(i)` |
| 4 | **Towing Alongside** | `24(c) · (d) · (f)(ii)` |
| 5 | **Partly Submerged Tow** | `24(a) · (d) · (g)` |
| 6 | **Impracticable / Unlit Tow** | `24(a) · (d) · (h)` |
| 7 | **Distress Assistance** | `24(i) · 36` |
| 8 | **Restricted Manoeuvrability Tow** | `24(a) · (d) · (e) + 27(b)(d)` |
| 9 | **Open Sea · Normal Underway** | `23` |

### 2. Fleet, Barge Formations & Towline Physics
* **16 Procedural 3D Vessel & Object Models:** 6 towing/pushing vessels *(Harbor Tug, Ocean Rescue Tug, Push Tug, AHTS Support Vessel, Container/Cargo Ship, Rescue Corvette)* and 10 towed/pushed vessels or objects *(Container Ship, LNG/LPG Tanker, VLCC Oil Tanker, Cruise Ship, Ro-Ro Carrier, Bulk Carrier, Flat-deck Barge, Multi-barge Group, Semi-submerged Platform, Dracone Fuel Barge)*.
* **7 Multi-Barge Formations (`24(f)`):** `2×2`, `2×3`, `3×2`, `3×3`, `1×3`, `1×4`, and staggered `2×3` configurations lit as a single vessel with sidelights at the outermost forward edges and a sternlight aft.
* **Live Scaling & Catenary Physics:** Adjustable length, breadth, and bridge height; real-time stern-to-stern tow length calculation, catenary towline tension/sag/gap, and tow sheer under helm turns.

### 3. Camera, Bridge Instruments & Tactical Overlays
* **Flexible Viewpoints:** Instant 3×3 external camera grid, onboard bridge/wing/deck stations, **Horizontal 360° Orbit**, accelerating **Free-Cam** (with automatic touch flight pad on mobile), and **Rule 22 Range Test** (`0.25–7 NM` with up to `6×` binoculars).
* **Live Observation Card (`V1 / V2`):** Displays only physically visible lights and day shapes from your current vantage point (sector arc + 3D hull raycast occlusion), along with bearing, range, active clauses, and towline/turn telemetry.
* **Tactical Overlays:** Rule 21 **Light Sector Arcs** (`225°`, `112.5°`, `135°`) and a draggable, resizable **Mini Radar** (`H↑` Head-up / `N↑` North-up) with target vectors and CPA/TCPA collision alerts.

### 4. Atmosphere, Sea State & Environment
* **Marine Weather Model:** Douglas sea state (`0–9`), ocean swell (`0–4`), Beaufort wind (`0–12`) and direction, WMO 4377 surface visibility (`< 50 m` to `≥ 50 km`), 12 precipitation/storm (`ww`) codes, and automatic **Rule 20** daytime light activation in restricted visibility.
* **24-Hour Day Cycle:** Smooth night, twilight, and daylight transitions with a live clock and play/pause toggle directly in the top bar.
* **Procedural Coastlines & Traffic:** Open sea, strait, islands, or port/starboard coastlines driven by a reproducible seed, plus LOD-optimized ambient ship traffic.

### 5. Learn, Exam & Free Practice Center
* **7 Guided 3D Tutorials (27 Steps):** Clickable step bar, *"what to watch"* indicator chips, 360° orbit inspection, and end-of-lesson mini tests (including the **50 m Threshold & Rule 22 Ranges** tutorial).
* **Exam & Quiz Modes:** 43 COLREG rule questions combined with live 3D recognition drills covering night light patterns, day shapes, and the 50 m after-masthead threshold (`24(d)`). Includes a direct viewpoint bar (`Bow · Port · Stbd · Stern · Orbit`), a timed **20-question exam** with topic breakdown, 3D mistake inspection, and local progress persistence (`localStorage`).
* **Free Practice ("What Do I See?"):** One-click **Random Night** and **Random Day Shape** drills with HUD masking and automatic scene snapshot/restore on exit.

### 6. Offline Export & Sharing
* **Compact Link & QR Code:** Encodes scenario, vessels, viewpoint, weather, time of day, land seed, and overlays into a short URL hash and scannable fullscreen/PNG QR code.
* **Offline A4 PDF Sheets:** Generates print-ready A4 lesson notes or quiz worksheets directly in the browser using embedded Liberation Sans TrueType fonts (3D snapshot, visible signals, dimensions, conditions, rule text, notes area, and QR link).
* **PNG & Standalone HTML Export:** Save instant scene/radar PNG screenshots or download a clean offline `.html` copy from the footer.

---

## Controls & Shortcuts

| Input | Action |
| :--- | :--- |
| **Drag** | Look around / orbit 360° in Orbit & Range Test modes |
| **Mouse Wheel / Pinch** | Zoom in / out |
| **Double-Click / Double-Tap** | Reset camera look offset and zoom |
| `A` / `D` or `←` / `→` | Orbit horizontally (Orbit/Range) or strafe (Free-Cam) |
| `W` / `S` or `↑` / `↓` | Move forward / backward in Free-Cam |
| `Space` / `Shift` | Ascend / descend in Free-Cam |
| `Ctrl` / `Alt` | Precision (slow) / boost (fast) speed in Free-Cam |
| `F` | Toggle fullscreen |
| `1` – `4` | Select quiz answer |
| `Enter` | Advance to next quiz question |

---

## Offline Usage

No build tools, package managers, or internet connection are required:

1. Open the hosted version directly at **[hyper066.github.io/colreg24](https://hyper066.github.io/colreg24/)**.
2. Or download **`index.html`** from this repository (or via **Download HTML** in the simulator footer) and open it locally in any modern WebGL-capable browser.

---

## Disclaimer

This simulator is intended strictly for **maritime training and visual study**. It is not an official COLREG publication and must not be used for real-world navigation or collision-avoidance decisions.