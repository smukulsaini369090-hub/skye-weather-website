# Skye — Spatial Weather & Atmospheric Intelligence

Zero-backend spatial weather, live Doppler radar, and air-quality intelligence web app combining Open-Meteo telemetry, RainViewer precipitation overlays, Esri imagery, interactive Chart.js splines, and a living sky canvas inside a single portable HTML5 deployment.

[![Live App](https://img.shields.io/badge/Live_App-skye--weather--website.vercel.app-0284C7?style=for-the-badge&logo=vercel&logoColor=white)](https://skye-weather-website.vercel.app)

---

## Project Overview

**Skye** eliminates heavyweight backend proxies and mandatory API subscriptions by orchestrating client-side telemetry cascades and fallback handling directly in the browser:
- **Interactive Doppler Radar (`Leaflet 1.9.4` + `RainViewer`):** Combines Esri Satellite, Dark Gray Canvas, Street, and Google HD Hybrid base maps with animated RainViewer Doppler precipitation radar frames.
- **Zero-Key Weather & AQI Cascade:** Queries Open-Meteo Forecast & CAMS Air Quality APIs by default, with optional Google Cloud Air Quality API (BYOK) support persisted only in browser `localStorage`.
- **Resilient Geolocation Pipeline:** Chains Browser Geolocation -> BigDataCloud reverse geocoding -> GeoJS IP geolocation -> synthetic latitude fallback (`buildFallbackTelemetry`) so initial telemetry never stalls on denied location permissions.
- **Living Sky & Bilingual Audio:** Dynamically renders weather/solar-phase CSS gradients, lightning/precipitation Canvas particle layers (`initLivingSkyCanvas`), ambient sound filtering (`toggleAmbientSound`), and English/Hindi spoken briefings (`speakWeather`) via Web Speech API.

---

## Architecture & Directory Tree

```text
skye-weather-website/
├── index.html      # Complete HTML5/CSS/ES6+ app: telemetry cascade, Chart.js 4.4.1 splines, Leaflet 1.9.4 Doppler map & canvas sky engine
├── vercel.json     # Production HTTP security headers (strict CSP allowlisting Esri/RainViewer/Open-Meteo/Chart.js/Leaflet, HSTS, X-Frame-Options)
├── README.md       # Human and AI documentation, setup instructions & troubleshooting
├── llms.txt        # llmstxt.org structured specification and function index for AI agents
└── .gitignore      # Excludes local environment secrets, Node artifacts, and OS temporary files
```

### Data & Rendering Pipeline (`index.html`)
1. **Location Discovery (`detectLocation`):** Requests `navigator.geolocation` -> resolves city name via `reverseGeocode` (`api.bigdatacloud.net`) -> falls back to IP lookup (`get.geojs.io`) if blocked.
2. **Telemetry Aggregation (`fetchAllWeather`):** Fetches hourly/10-day forecast (`api.open-meteo.com/v1/forecast`), Air Quality (`air-quality-api.open-meteo.com/v1/air-quality`), and optionally `airquality.googleapis.com` when a BYOK key is configured.
3. **Atmospheric & Radar Rendering (`renderEverything`, `initRadarMap`):** Drives `updateSkyAtmosphere`, `initLivingSkyCanvas` (forked lightning & rain loops), `render24HourSection` (`Chart.js 4.4.1`), `render10DayForecast`, and animated RainViewer frame layers (`renderRadarFrame`, `toggleRadarPlayback`).

---

## Prerequisites

- **Browser:** Modern Chromium, Firefox, or Safari with JavaScript enabled.
- **Local Server (Recommended for Geolocation):** **Node.js 18+** or **Python 3.9+** (`http://localhost` avoids `file://` secure-context restrictions on `navigator.geolocation`).
- **API Keys Required:** **None** for default operation (Open-Meteo, RainViewer, Esri, BigDataCloud, and GeoJS require zero keys). Optional: Google Cloud Air Quality API key (BYOK in Settings modal).

---

## Step-by-Step OS Setup Guide

### Windows (PowerShell)
```powershell
git clone https://github.com/smukulsaini369090-hub/skye-weather-website.git
cd skye-weather-website

# Option A: Node.js static server
npx serve .

# Option B: Python HTTP server
python -m http.server 8080
```
Open `http://localhost:3000` (Node) or `http://localhost:8080` (Python).

### Linux / macOS (Bash / Zsh)
```bash
git clone https://github.com/smukulsaini369090-hub/skye-weather-website.git
cd skye-weather-website

# Option A: Node.js static server
npx serve .

# Option B: Python 3 HTTP server
python3 -m http.server 8080
```
Open `http://localhost:3000` (Node) or `http://localhost:8080` (Python).

---

## Configuration & Usage

- **Environment Files:** No `.env` file is used because everything runs client-side.
- **Security Headers (`vercel.json`):** Configures strict `Content-Security-Policy` allowlisting Tailwind/Leaflet/Chart.js CDNs and weather/map endpoints (`arcgisonline.com`, `rainviewer.com`, `open-meteo.com`, `bigdatacloud.net`, `api-bdc.io`, `geojs.io`, `airquality.googleapis.com`), alongside `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Permissions-Policy: geolocation=(self), camera=(), microphone=()`.
- **Optional Google Cloud Air Quality Key (BYOK):** Click Settings (`toggleSettingsModal`), enter your key, and save (`saveApiKey` writes only to local browser `localStorage`). Never commit personal keys into `index.html`.
- **Saved Cities & Exports:** Pin cities to `localStorage` (`saveCurrentCity`), export full telemetry snapshots (`exportWeatherJSON`), or toggle English/Hindi audio summaries (`speakWeather('en' | 'hi')`).

---

## Troubleshooting

- **Browser Geolocation returns "Denied" or defaults to IP location:** Serve the app from `http://localhost` (or `https://`) rather than opening `index.html` directly over `file://`, and allow Location permission in browser settings.
- **Radar overlay appears static or missing:** RainViewer public frames (`api.rainviewer.com/public/weather-maps.json`) require outbound internet access. Click Play (`toggleRadarPlayback`) or check network/ad-blocker rules for `rainviewer.com` and `arcgisonline.com`.
- **Ambient sound or voice briefing plays no audio:** Browsers block Web Audio / SpeechSynthesis until after a click or tap interaction; click the audio/voice button directly inside the page.
