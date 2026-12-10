# TerraGrid Zero

**Charge when the grid is cleanest. Pay less doing it.** TerraGrid Zero forecasts tomorrow's grid carbon for every mainland US state and picks the hours that cost you least and pollute least. No account, nothing uploaded.

> Prototype. Forecasts are estimates from public data, not guarantees of cost or emissions.

## Run it

This repo is the built web app: a static site with no server and no API keys. The forecasts, backtests and tariffs for 20 grid regions are cached in `demo/`, so it runs offline.

- **Live:** turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root). The site is then at `https://<owner>.github.io/terragrid-zero/`.
- **Locally:** from this folder run `python3 -m http.server 8000` and open http://localhost:8000.

## What's inside

| Path | What it is |
|---|---|
| `index.html`, `assets/` | The built React app (Vite build) |
| `demo/` | Cached forecasts, backtests, backtest days, tariffs, region list and map for 20 balancing authorities |
| `models/mobilenet_v2/` | MobileNetV2 (TensorFlow.js) used in the browser to recognise appliances from a photo |
| `assets/pdf.worker.min-*.mjs`, `assets/pdfText-*.js` | pdf.js, used in the browser to read a power bill |
| `samples/sample-bill-synthetic.pdf` | A synthetic bill to try the bill scanner (no real customer data) |

## Stack

React, React Router and Zustand in the browser, built with Vite. TensorFlow.js (MobileNetV2) for appliance photos and pdf.js for bills, both running on the device. Forecasts were produced offline in Python and saved to `demo/`.

## Data and credits

- U.S. Energy Information Administration: EIA-930 hourly grid monitor data (https://www.eia.gov/electricity/gridmonitor/)
- Open-Meteo weather forecasts
- Our World in Data energy data (https://github.com/owid/energy-data)
- US map shapes: topojson/us-atlas (https://github.com/topojson/us-atlas)
- Example tariff: PG&E published tariffs (https://www.pge.com/tariffs/)
- MobileNetV2 (Google), TensorFlow.js, pdf.js (Mozilla), React, Zustand
- Fonts: Bricolage Grotesque and IBM Plex Sans (Google Fonts)
- AI tools: built with Claude (Anthropic)
