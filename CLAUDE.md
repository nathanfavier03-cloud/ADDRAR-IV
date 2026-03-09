# CLAUDE.md — ADDRAR-IV Repository Guide

This file provides context for AI assistants (Claude Code and others) working in this codebase.

---

## Project Overview

**ADDRAR IV** is an autonomous marine debris detection and removal robot developed at Texas A&M University–Corpus Christi (TAMUCC). The project is a catamaran-hull vessel with AI-powered debris detection, six-motor propulsion, and real-time IoT telemetry.

The repository is a **pure static frontend** — two standalone HTML files with embedded CSS and JavaScript. No build tools, no package manager, no server-side code.

---

## Repository Structure

```
ADDRAR-IV/
├── CLAUDE.md                  # This file
├── index.html                 # Public marketing/information website (1169 lines)
└── addrar-dashboard.html      # Live telemetry dashboard (1229 lines)
```

There are no subdirectories, no `node_modules`, no config files, and no test infrastructure.

---

## Files

### `index.html` — Marketing Website

A single-page website showcasing the ADDRAR IV project. Sections (by anchor):

| Anchor | Content |
|---|---|
| `#about` | Project overview and three control modes |
| `#features` | Six feature cards (AI detection, mesh collection, propulsion, etc.) |
| `#ai-detection` | SVG pipeline diagram |
| `#benefits` | Environmental/operational benefits |
| `#performance` | System performance ratings (animated bars) |
| `#gallery` | Lightbox image viewer for design drawings and CAD models |
| `#iot` | Live data monitoring features |
| `#specs` | Technical specifications table + Bill of Materials table |

**Key JS behaviors:**
- Scroll-reveal animations via `IntersectionObserver`
- Mobile hamburger menu toggle
- Lightbox for gallery images
- Animated performance bars triggered on scroll

### `addrar-dashboard.html` — Telemetry Dashboard

A real-time monitoring dashboard that polls the telemetry API every 1000ms during a mission.

**Panels:**
- 4 battery status cards (Electronics + 3 Propulsion banks)
- Mission control buttons: Start / Pause / Resume / Download Report
- Line chart: Debris Collected (items over time)
- Line chart: Boat Speed (mph over time)
- Leaflet.js satellite map showing GPS position
- Live video iframe

---

## Technology Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styles | CSS3 (embedded `<style>` blocks; CSS variables, Grid, Flexbox, keyframes) |
| Scripts | Vanilla JavaScript ES6+ (embedded `<script>` blocks) |
| Charts | [Chart.js 3.9.1](https://www.chartjs.org/) via CDN |
| Map | [Leaflet.js 1.9.4](https://leafletjs.com/) via CDN |
| Fonts | Google Fonts — Outfit, JetBrains Mono, Syne |

All dependencies are loaded from CDN. There is no local installation step.

---

## External Endpoints

| Purpose | URL |
|---|---|
| Telemetry API | `https://sim.addrarlivevideo.com/telemetry` |
| Live Video Stream | `https://live.addrarlivevideo.com/` |

The dashboard polls the telemetry API via `fetch()` with a 5-second timeout. The live video is embedded in an iframe.

---

## Telemetry Data Model

The API at `/telemetry` returns JSON:

```json
{
  "battery_electronics_percent": 85,
  "voltage_electronics": 8.2,
  "battery_propulsion1_percent": 90,
  "battery_propulsion2_percent": 88,
  "battery_propulsion3_percent": 92,
  "voltage_propulsion": 22.1,
  "speed_ms": 1.4,
  "debris_count": 3,
  "gps_lat": 27.8006,
  "gps_lon": -97.3964
}
```

The dashboard maps this to its internal state object (`telemetryData`) and converts `speed_ms` to mph for display.

---

## Design Conventions

### CSS
- **Color palette:** cyan (`#00e5ff`), teal (`#00bcd4`), sea green, and dark navy backgrounds.
- **CSS variables** defined at `:root` control theme colors — edit the variable to change the color across the whole file.
- All styles are embedded in `<style>` blocks within the HTML file they belong to.
- Animations use `@keyframes`; entrance animations use `IntersectionObserver` to add the `visible` class.

### JavaScript
- All JS is embedded in `<script>` blocks at the bottom of each HTML file.
- No external frameworks or bundlers — plain DOM APIs only.
- Async operations use `fetch()` + `async/await`.
- State is stored in plain objects and updated imperatively via `document.getElementById()` / `querySelector()`.

### HTML
- Semantic HTML5 elements (`<section>`, `<nav>`, `<header>`, `<footer>`, `<article>`).
- Anchors use lowercase kebab-case IDs (`#ai-detection`, `#specs`).
- External resources use CDN links with pinned versions.

---

## Development Workflow

### Running locally
Open either HTML file directly in a browser — no build step, no local server needed.

```bash
# Simple option using Python:
python3 -m http.server 8080
# Then open http://localhost:8080
```

The dashboard's telemetry polling requires CORS access to `https://sim.addrarlivevideo.com` — a CORS proxy or live network connection is needed for the charts and map to populate.

### Making changes
- Edit the HTML file directly.
- CSS changes go in the `<style>` block at the top of the file.
- JS changes go in the `<script>` block at the bottom of the file.
- Refresh the browser to see changes — no compilation.

### No automated tests
There are no unit tests, integration tests, or linting configurations. Verify changes visually in a browser.

### CSV Report Export
The dashboard's "Download Report" button exports collected telemetry history as:
```
ADDRAR-Mission-Report-YYYY-MM-DD-HH-MM-SS.csv
```

---

## Key Hardware Context

Understanding the hardware helps when modifying display logic or adding sensors:

| Component | Detail |
|---|---|
| Processor | Raspberry Pi 5 |
| Camera | Pi Camera 3 Wide (AI object detection) |
| Propulsion | 6× waterproof ring motors + propellers |
| Batteries | 3× 6S Li-Po (propulsion), 1× 2S Li-Po (electronics) |
| Hull | Catamaran (twin hull) for stability |
| Max Range | 150 meters |
| Debris Capacity | Up to 15 lbs |
| Institution | Texas A&M University–Corpus Christi (TAMUCC) |

---

## Git

- Default development branch: `master`
- Remote: `http://local_proxy@127.0.0.1:45343/git/nathanfavier03-cloud/ADDRAR-IV`
- Feature/AI branches follow the pattern: `claude/<task-slug>`

---

## Common Tasks for AI Assistants

| Task | Where to look |
|---|---|
| Change colors or theme | CSS variables in `<style>` `:root` block |
| Add a new dashboard panel | `addrar-dashboard.html` — duplicate an existing card or chart container |
| Add a new telemetry field | Update `telemetryData` object + `updateDashboard()` function + API mapping |
| Add a new spec to the table | `index.html` `#specs` section — add `<tr>` to the table |
| Update CDN versions | Find the CDN `<script>` or `<link>` tags and update the version number in the URL |
| Update API endpoint URL | Search for `sim.addrarlivevideo.com` or `live.addrarlivevideo.com` in the file |
