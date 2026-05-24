# site/ — GitHub Pages deploy

This folder is the clean, deployable build of the portfolio. It is a static
snapshot of the source files in the repo root, packaged so it can be served
as-is from GitHub Pages (or any static file server).

## What's inside
- `index.html` — copy of `Landing.html`, the entry point.
- `Landing.html`, `Wafer.html`, `Kerfur.html`, `ZMK-PointAccel.html`,
  `Tactical-Flashlight.html`, `Design System.html` — project pages linked
  from the universe and in-page nav.
- `landing/`, `project/`, `system/` — JSX (Babel-standalone) + CSS.
- `models/` — GLB assets (not yet optimized).
- `.nojekyll` — disables Jekyll so files/folders starting with `_` are served.

## Run locally
```
cd site
python -m http.server 8000
```
Then open http://localhost:8000/

## Deploy
Push this folder as the root of a separate repo (e.g. `portfolio` on
github.com/oleksandrmaslov) and enable GitHub Pages on the `main` branch,
root path. The site will be available at
`https://oleksandrmaslov.github.io/portfolio/`.
