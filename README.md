# Malaysia GDP (DOSM) — Mini Dashboard + Forecast

Single-file HTML dashboard that fetches Malaysia real GDP (2015 prices) from data.gov.my and runs a few time‑series models client‑side (Holt–Winters, seasonal‑naïve, LASSO‑lags, ARIMA/SARIMA, plus optional TF‑based LSTM/Transformer).

## One‑click deploy on GitHub Pages

1. Create a new repo (any name, e.g. `malaysia-gdp-dashboard`).
2. Upload `index.html` (this file) to the repo root.
3. In **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **root**
   - Save. Wait ~30s.
4. Your URL will be: `https://<username>.github.io/<repo>/`

> If you want it at the root of your user site (`https://<username>.github.io/`), name the repo exactly `<username>.github.io` and keep `index.html` at the repo root.

## Local preview

- With VS Code Live Server, or any static server:
  ```bash
  python -m http.server 5500
  # open http://localhost:5500/index.html
  ```

## Notes

- If the API is unreachable, the app falls back to an embedded synthetic sample. You can also upload your own CSV/JSON (buttons in the UI).
- Charting is via **Chart.js (CDN)**; models are pure JS; optional LSTM/Transformer use **TensorFlow.js (CDN)**.
- Source: Department of Statistics Malaysia (DOSM) via data.gov.my — **CC BY 4.0**.

## Attribution / License

- Data: © DOSM, CC BY 4.0.
- App code: MIT License (see `LICENSE.txt`).

