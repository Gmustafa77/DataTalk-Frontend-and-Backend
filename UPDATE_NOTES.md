# DataTalk.AI frontend: updated `src/` (React-native visualizations)

Replace your `frontend/src` folder with this one. Nothing else changes:
- no `npm install`
- no edits to `package.json`, `vite.config.js` or `index.html`

Run the app the same way as before (`npm run dev`).

## What is in this folder
- **Unchanged (your files, byte for byte):** `App.jsx`, `context/`, `hooks/`, `services/`, `utils/`, `styles/`,
  and every component except `Renderer.jsx`.
- **`components/Renderer.jsx`:** registers the new visualization nodes (`...NATIVE_REGISTRY`).
- **`main.jsx`:** imports `./viz/viz.css`.
- **`viz/` (new):** the React-native visualization layer.
  - `VizCard`: charts with a type switcher, Format (sort / Top-N / labels / measure), Filter, drill-down,
    PNG/SVG/CSV export and expand.
  - `KpiCards`, `DataTable`, `MatrixTable`, `InsightPanel` and `Findings`.
  - The styles use your `tokens.css` and follow light/dark mode.
- **`viz/vendor/echarts.js`:** Apache ECharts 5 (Apache-2.0), vendored and tree-shaken, so no new dependency.

## Requires the matching backend
The new components draw the `dt_viz`, `dt_kpis`, `dt_table`, `dt_insight` and `dt_findings` nodes that the
updated backend (previous package, `DataTalk_react_native_viz.zip`) emits. With an older backend, the app
behaves exactly as before.
