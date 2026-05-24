# my_portfolio — GitHub Pages deploy

Clean, deployable build of the portfolio. Static snapshot of the source
files, packaged so it can be served as-is from GitHub Pages (or any static
file server).

## What's inside
- `index.html` — copy of `Landing.html`, the entry point.
- `Landing.html`, `Wafer.html`, `Kerfur.html`, `ZMK-PointAccel.html`,
  `Tactical-Flashlight.html`, `Design System.html` — project pages.
- `landing/`, `project/`, `system/` — JSX (Babel-standalone) + CSS.
- `models/` — GLB assets (not yet optimized).
- `.nojekyll` — disables Jekyll so files/folders starting with `_` are served.

## Run locally
```
python -m http.server 8000
```
Then open http://localhost:8000/

## Deploy
GitHub → Settings → Pages → Branch: `main`, Folder: `/` (root).
Live at https://oleksandrmaslov.github.io/my_portfolio/.
