# Skye — Spatial Weather & Atmospheric Intelligence

Zero-backend spatial weather and air-quality intelligence dashboard uniting interactive Doppler radar, multi-hour spline forecasts, and condition-reactive atmospheric UI inside a portable static edge deployment.

[![Live App](https://img.shields.io/badge/Live_App-skye--weather--website.vercel.app-0284C7?style=for-the-badge&logo=vercel&logoColor=white)](https://skye-weather-website.vercel.app)

---

## Core Engineering Highlights

- **Interactive Doppler Radar (`Leaflet 1.9.4` + `RainViewer`):** Combines Esri World Imagery, dark/satellite/street layers, and live RainViewer Doppler precipitation tiles with zero-403 fallback handling.
- **Multi-Source Environmental Telemetry:** Pulls Open-Meteo high-resolution forecasts and CAMS Global Air Quality metrics alongside optional Google Cloud Air Quality API (BYOK) support.
- **Resilient Geolocation Cascade:** Chains browser Geolocation API, BigDataCloud reverse geocoding, and GeoJS IP fallback so initial telemetry loads reliably without API lock-in.
- **Living Sky Visual Engine & Spline Charts:** Dynamically shifts multi-stop atmospheric gradients (`sky-clear-day`, `sky-golden-hour`, `sky-clear-night`, `sky-cloudy-day`, `sky-rain`) and plots 24-hour curves via Chart.js `4.4.1`.
- **Ambient Zen Audio & Bilingual Voice:** Built-in procedural soundscapes and English/Hindi speech synthesis briefings.

---

## Tech Stack

- **Core:** HTML5, JavaScript (ES6+), Tailwind CSS
- **Maps & Charts:** Leaflet `1.9.4`, RainViewer Radar API, Esri Tiles, Chart.js `4.4.1`
- **Weather & Geo APIs:** Open-Meteo Forecast & Air Quality, BigDataCloud Reverse Geocoding, GeoJS
- **Hosting:** Static edge deployment on Vercel ([skye-weather-website.vercel.app](https://skye-weather-website.vercel.app))

---

## Local Preview

Open `index.html` directly in any modern browser or serve statically:

```bash
npx serve .
```
