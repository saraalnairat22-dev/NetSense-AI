# NetSense AI Website

A bilingual (English/Arabic), responsive dark-themed project website built from the submitted NetSense AI Phase 3 files.

## Run locally
Because the dashboard loads `assets/results.json` using `fetch`, serve this folder through a local web server (do not open `index.html` directly).

### Python
```bash
cd NetSense_AI_Website
python -m http.server 8000
```
Then open http://localhost:8000

## Included
- Bilingual English/Arabic interface and RTL layout
- Project overview, methodology, model configuration, and caveats
- Forecasting and anomaly evaluation tables sourced from the project's CSV files
- Original project result plots
- Interactive residual-threshold teaching demo

## Important scope notes
- This is a static front-end website. It does not connect to a live telecom network.
- The interactive residual demo is a simplified educational calculation; it does not run the trained TensorFlow models.
- To enable live KPI ingestion and actual model inference, add a backend/API and connect it to the `.keras` models and a permitted data source.
- Anomaly results are exploratory as documented in the project README.
- Dataset license in the project README: CC BY-NC 4.0. Dataset source: https://zenodo.org/records/8147768
