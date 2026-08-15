# ecoguard-3d
# 🌍 EcoGuard 3D: Planetary Biosphere Defense & Spatial GIS

[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-emerald?style=flat-square&logo=github)](https://github.com/)
[![MapLibre GL](https://img.shields.io/badge/WebGL-MapLibre%20GL%20v5-blue?style=flat-square)](https://maplibre.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**EcoGuard 3D** is an open-source, client-side 4D spatial intelligence and biosurveillance dashboard. It integrates global biodiversity data (GBIF), photorealistic spherical 3D satellite visualization, dynamic microclimate telemetry, and automated mitigation planning to detect, track, and intercept invasive species before ecological and agricultural collapse occurs.

---

## ✨ Key Features

- **🌐 Spherical 3D Satellite Earth (WebGL Engine):** Continuous 3D globe projection powered by MapLibre GL v5+ and ESRI World Imagery with overlaid administrative boundaries and locality labels.
- **🔍 Global Taxon Indexing (GBIF API):** Live search against global occurrence records with dynamic auto-framing bounding boxes across continents.
- **🛰️ Automated Proximity Threat Radar:** Real-time GIS buffer calculations estimating distances to critical freshwater basins, agricultural croplands, and protected wildlife sanctuaries.
- **📊 Dynamic IoT Soil & Microclimate Telemetry:** Deterministic microclimate probe feeds (Soil Moisture VWC, Acidity pH, Canopy Temperature, Spore Density) calculated specifically for clicked coordinates.
- **🧪 Topographic Stress Sandbox:** Interactive *What-If* climate forcing sliders (Temperature Anomaly, Elevation Corridor) with real-time 3D vertical pillar extrusion and economic loss scaling.
- **⏳ 4D Temporal Invasion Timeline:** Historical slider (2012–2026) to visualize chronological migration and colonization velocity across biomes.
- **🚁 Autonomous UAV Patrol Simulation:** Animated 3D vector spline generating perimeter containment waypoints for targeted aerial biological and mechanical control.
- **📄 Instant Field Brief Export (.PDF):** One-click generation of field-ready incident dispatch reports via `jsPDF`.

---

## 🛠️ Tech Stack & Dependencies

The platform runs entirely in the browser without requiring a backend server or build step:

- **Frontend:** HTML5, Modern Vanilla JavaScript (ES6+ async/await)
- **Styling:** [Tailwind CSS CDN](https://tailwindcss.com/)
- **3D Geospatial Engine:** [MapLibre GL JS v5.12.0](https://maplibre.org/)
- **Satellite Baselayers:** ESRI World Imagery & ArcGIS World Boundaries/Places
- **Taxonomic Data Source:** [GBIF Occurrence & Species API](https://www.gbif.org/developer/summary)
- **Document Generation:** [jsPDF v2.5.1](https://github.com/parallax/jsPDF)
- **Icons:** [Lucide Icons](https://lucide.dev/)

---

