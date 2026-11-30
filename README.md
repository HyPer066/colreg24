<div align="center">

# ⚓ COLREG 24 — 3D Bridge Simulator

**Interactive, zero-dependency 3D WebGL maritime bridge simulator for COLREG Rule 24 towing & pushing operations.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_Simulator-0d6efd?style=for-the-badge&logo=githubpages&logoColor=white)](https://hyper066.github.io/colreg24/)
[![WebGL](https://img.shields.io/badge/Engine-Pure_WebGL_1.0-990000?style=for-the-badge&logo=webgl&logoColor=white)](#architecture)
[![Single File](https://img.shields.io/badge/Bundle-Single_HTML_File-e34f26?style=for-the-badge&logo=html5&logoColor=white)](#quick-start)
[![Offline Ready](https://img.shields.io/badge/Mode-100%25_Offline-2ea44f?style=for-the-badge)](#quick-start)
[![Languages](https://img.shields.io/badge/UI-EN_%7C_TR-5fb0ff?style=for-the-badge)](#features)
[![License: MIT](https://img.shields.io/badge/License-MIT-f4c167?style=for-the-badge)](LICENSE)

<br>

> Explore towing astern, pushing ahead, composite units, partly submerged tows, navigation light arcs, Annex I day shapes, and dynamic weather conditions directly in your browser — with zero external libraries or build steps.

</div>

---

## 📸 Visual Preview

> *Tip: Screenshots below can be captured directly inside the simulator via **Share → 📷 Save PNG**.*

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/towing-day.png" alt="Towing Astern - Daylight 3D View" width="100%"/>
      <br><sub><b>Daylight Towing Operation</b> — Procedural 3D vessels, wakes & catenary towline</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/night-radar.png" alt="Night Navigation Lights and Mini Radar" width="100%"/>
      <br><sub><b>Night Mode & Mini Radar</b> — CIE navigation lights, water reflections & CPA/TCPA tracking</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/light-sectors.png" alt="Top-Down Light Sectors Overlay" width="100%"/>
      <br><sub><b>Light Sector Visualization</b> — 225° masthead, 112.5° sidelights & 135° stern/towing arcs</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/weather-fog.png" alt="Restricted Visibility and Storm Conditions" width="100%"/>
      <br><sub><b>Dynamic Weather & Rule 20</b> — WMO visibility fog, precipitation & automatic light switching</sub>
    </td>
  </tr>
</table>

---

## 🧭 Supported COLREG Scenarios

The simulator models **9 operational scenarios** with real-time threshold detection (vessel length `≥ 50 m`, tow length `> 200 m`, submerged breadth `≥ 25 m`, submerged length `> 100 m`):

| # | Scenario | Applicable Rules | Key Visual Signals & Behavior |
| :-: | :--- | :--- | :--- |
| **1** | **Towing Astern** | `24(a) · (d) · (e)` | 2 or 3 vertical masthead lights (`> 200 m`), yellow towing light above sternlight, day diamonds, catenary towline physics |
| **2** | **Composite Unit** | `24(b) · 23` | Rigidly connected pusher + barge treated as a single power-driven vessel |
| **3** | **Pushing Ahead** | `24(c) · (d) · (f)(i)` | Vertical pair of masthead lights on pusher; forward sidelights on pushed craft |
| **4** | **Towing Alongside** | `24(c) · (d) · (f)(ii)` | Vertical pair of masthead lights; forward sidelights + sternlight on towed craft/group |
| **5** | **Partly Submerged Tow** | `24(a) · (d) · (g)` | All-round white lights based on breadth (`≥ 25 m`) & length (`> 100 m`), Dracone exception, aft/fore diamonds |
| **6** | **Impracticable Tow** | `24(a) · (d) · (h)` | Unlit towed object illuminated via towing vessel's searchlight cone |
| **7** | **Distress Assistance** | `24(i) · 36` | Non-towing vessel assisting in distress; searchlight directed onto the towline |
| **8** | **Restricted Manoeuvrability** | `24(a)(d)(e) + 27(b)(d)` | Combined towing lights/shapes with `Red–White–Red` all-round lights & `Ball–Diamond–Ball` day shapes |
| **9** | **Open Sea · Normal Ship** | `23` | Baseline power-driven vessel underway for comparison |

---

## ✨ Key Features

### 🚢 Customizable Fleet & Catenary Physics
* **16 Procedural 3D Vessel Types:**
  * *Lead Vessels (6):* Harbor Tug, Ocean Rescue Tug, Push Tug, AHTS Support Vessel, Container/Cargo Ship, Rescue Corvette.
  * *Towed / Pushed Units (10):* Container Ship, LNG/LPG Tanker, VLCC Oil Tanker, Cruise Ship, Ro-Ro Carrier, Bulk Carrier, Flat-deck Barge, Multi-barge Group (**7 formations**: 2×2, 2×3, 3×2, 3×3, 1×3 Tandem, 1×4 Line, 2×3 Staggered), Semi-submerged Platform, Dracone Fuel Barge.
* **Live Dimensions:** Adjust vessel length, breadth, bridge height, and paid-out towline (`5–380 m`) with instant recalculation of COLREG masthead heights, nominal ranges (`1–6 NM`), and threshold alerts.
* **Towline & Hydrodynamics:** Real-time catenary sag, tension (`kN`), taut/slack status, vessel speed (`0–20 kt`), and helm-induced tow sheer dynamics.

### 🌊 Dynamic Environment & Rule 20 Compliance
* **24-Hour Day/Night Cycle:** Smooth atmospheric transitions (Night, Twilight, Day) with sun/moon elevation, starfield, clouds, and adjustable time speed (`×1`, `×4`, `×12`).
* **Sea & Weather Controls:** Douglas sea states (`0–9`), ocean swell (`0–4`), Beaufort wind scale (`0–12`) with directional control, WMO 4377 surface visibility (`40 m` to `≥ 50 km`), and precipitation codes (`ww` rain, snow, thunderstorms with lightning).
* **Automatic Rule 20 Switching:** Navigation lights automatically activate during daytime whenever visibility drops into restricted conditions or heavy precipitation.
* **Traffic & Coastlines:** Configurable ambient vessel traffic and procedural environments (Open Sea, Port/Starboard Coast, Strait, Islands) with shore lights at night.

### 📡 Bridge Instruments & Learning Tools
* **Draggable & Resizable Mini Radar:** Head-Up (`H↑`) and North-Up (`N↑`) modes, `250 m – 4 km` range rings, target vectors, live **CPA / TCPA** readouts, and collision-risk alerts.
* **3D Light Sectors Overlay:** Projects exact horizontal arcs (`225°`, `112.5°`, `135°`) directly onto the sea surface.
* **Annex I Day Shapes:** True-scale (`Ø 0.6 m`) balls and diamonds with optional `×2 / ×3` didactic scaling, contrast halo, and approximate recognition range in the HUD.
* **"What Do I See?" Quiz Mode:** Hides ship hulls at night to display only light patterns, letting cadets identify the scenario before revealing the answer.
* **Rule 24 (a–i) Archive:** Built-in bilingual (EN/TR) reference drawer with one-click **Open in 3D** transitions.
* **Export & Mobile Support:** One-click **PNG screenshot** (3D scene + HUD + radar + timestamp), self-contained HTML download, fullscreen mode (`F`), Screen Wake Lock, and touch flight controls.

---

## 🎮 Controls & Shortcuts

| Mode / Action | Desktop Controls | Mobile / Touch Controls |
| :--- | :--- | :--- |
| **Look / Orbit** | Click & drag on viewport | Single-finger drag (with inertia) |
| **Zoom** | Mouse wheel | Two-finger pinch |
| **Reset View** | Double-click canvas | Double-tap canvas |
| **H-Orbit (`360°`)** | `A` / `D` or `←` / `→` | Horizontal drag |
| **Free-Cam Flight** | `W` `A` `S` `D` / Arrows · `Space` (Up) · `Shift` (Down) · `Ctrl` (Slow) · `Alt` (Fast) | Enable **Touch Flight Pad** in *Camera* tab |
| **Onboard Viewpoints** | Click floating 3D vessel/deck labels (Bridge, Wings, Rails, Fore/Aft Deck) | Tap floating 3D labels |
| **Fullscreen** | `F` key or toolbar button | Toolbar fullscreen button |

---

## 🏗️ Architecture

Everything — custom WebGL shaders, procedural 3D geometry builders, catenary physics, COLREG lighting logic, and the 2D HUD — lives inside a single self-contained `index.html` file with **zero dependencies**.

```mermaid
flowchart LR
    UI["Control Panel & HUD<br/>(HTML5 / CSS3 / 2D Canvas)"] --> State["Simulation State<br/>(Scenarios, Fleet, Weather)"]
    State --> Rules["COLREG Rule Engine<br/>(Rule 20, 23, 24, 27, Annex I)"]
    State --> Physics["Motion & Tow Physics<br/>(Catenary, Sheer, Waves)"]
    Rules --> Mesh["Procedural 3D Builder<br/>(Hulls, Cabins, Masts, Shapes)"]
    Physics --> GL["Custom WebGL 1.0 Renderer<br/>(Sky, Ocean, Ships, Lights, Smoke)"]
    Mesh --> GL
    Physics --> Radar["Mini Radar & Live HUD<br/>(CPA/TCPA, Sectors, Raycast Visibility)"]
```

---

## 🚀 Quick Start

* **Online:** Open the live app directly at **[https://hyper066.github.io/colreg24/](https://hyper066.github.io/colreg24/)**
* **Offline:** Clone the repository or download `index.html` (also available via the **Download HTML** button in the simulator footer) and open it in any modern WebGL-enabled browser.

```bash
git clone [https://github.com/HyPer066/colreg24.git](https://github.com/HyPer066/colreg24.git)
cd colreg24
# Open index.html directly in your browser — no server or npm install required
```

---

## ⚠️ Disclaimer

This project is built strictly for **maritime education, training, and visualization**. It is not certified and must not be used for real-world marine navigation.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.
