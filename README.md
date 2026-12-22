# SigmaQC — Six Sigma QC Design Calculator

A single-file web application for clinical laboratory Quality Control design based on the Six Sigma methodology and CLIA 2025 allowable error limits.

![Tabs](https://img.shields.io/badge/tabs-Calculator%20%7C%20Charts%20%7C%20Matrix%20%7C%20Database%20%7C%20Dashboard-00e4b8)

## Features

- **136 analytes** with CLIA 2025 Total Allowable Error (TEa) targets, grouped by category (General Chemistry, Lipids & Cardiac, Thyroid, Hormones, and more)
- **Real-time Sigma metric** calculation: σ = (TEa% − |Bias%|) / CV%
- **NQPI** (Normalized QC Performance Index) with a live quality-zone bar
- **ΔSEcrit** (Critical Systematic Error) and QC error-detection power table
- **Westgard multi-rule QC procedure recommendation** (1-2s, 1-3s, 2-2s, R-4s, 4-1s) with suggested N and probability of false rejection (Pfr)
- **Charts**: method decision chart (TEa normalized), power function graph, sigma distribution simulation, OPSpecs-style breakdown
- **Matrix view**: CV% × Bias% grid showing sigma zones for the selected analyte
- **Database browser**: searchable/filterable analyte table with TEa, units, decision levels
- **Dashboard**: portfolio overview of sigma levels across all analytes
- **Settings persist locally** (analyte, CV%, Bias%, tab, chart, filters) — survive app restarts; reset via the arrow icon on the analyte card
- Works fully offline after first load — no backend, no data leaves the browser

## Usage

1. Open the app (GitHub Pages link below, or open `index.html` locally).
2. Pick an analyte to load its CLIA 2025 TEa.
3. Adjust your method's CV% and Bias% with the sliders.
4. Read the sigma metric, NQPI, and recommended QC rules.

## Run locally

Just open `index.html` in any modern browser. No build step, no dependencies to install (fonts and Font Awesome load from CDN; the app itself is pure HTML/CSS/JS).

## Install as an app (Android / iOS / Desktop)

SigmaQC is a Progressive Web App (PWA). Once the site is open over HTTPS:

- **Android (Chrome):** menu **⋮ → Install app** (or *Add to Home screen*). The icon appears on the home screen and the app opens full-screen, works offline after first load.
- **iOS (Safari):** Share **⬆ → Add to Home Screen**.
- **Desktop (Chrome/Edge):** install icon in the address bar.

To package a native **Android APK/AAB** from this PWA (for sideloading or Google Play), use [PWABuilder](https://www.pwabuilder.com) with the live site URL.

## Deploy

This repository is deployed with GitHub Pages:

`https://<your-username>.github.io/<repo-name>/`


## Validation & statistics engine (v2.1)

All QC statistics are computed by a documented, reproducible engine — see
[CHANGES.md](CHANGES.md) for the full statistical model, the corrected
P(fr)/P(ed) calculations (exact single rules; seeded Monte-Carlo multirule
with classic Westgard rule definitions), the risk-based run-size model
E(Nuf) = n[(1-Ped)/2 + (1-Ped)^2/Ped] <= AR/ER, and the finding-by-finding
resolution of an independent statistical validation.

## Tech

- Pure vanilla HTML/CSS/JavaScript — one file, zero frameworks
- Canvas 2D charts (hand-rolled, no chart library)
- Dark clinical UI, mobile-first responsive layout

## License

MIT
