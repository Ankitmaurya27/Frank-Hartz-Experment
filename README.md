# Virtual Physics Lab — Franck–Hertz Experiment

A Virtual Labs-inspired, responsive learning website for the Franck–Hertz experiment with inert gases.

## Included features
- Virtual Labs-style sidebar: Aim, Theory, Pretest, Procedure, Simulation, Posttest, References and Feedback.
- Existing interactive 3D Franck–Hertz tube and live collector-current graph.
- Gas selector for He, Ne, Ar, Kr, Xe and Hg.
- Add a custom gas by entering its name, symbol and first excitation energy (session-only).
- Numerical voltage and pressure inputs in addition to sliders.
- Apparatus element guide for the cathode, accelerating grid, collector, gas atoms and electrons.
- Editable observation table with average dip-spacing calculation.
- Pretest and posttest quizzes with automatic scoring.
- Responsive layout for desktop and mobile browsers.

## Run locally
1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. Internet access is required for the Three.js CDN and Google Fonts. If the 3D view is unavailable, the learning sections and graph controls remain usable.

For local hosting, run:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Deploy
Upload the extracted folder to GitHub Pages, Netlify or Cloudflare Pages. HTTPS hosting is required for WebXR.

## Notes on the model
This is a simplified educational simulation, not a calibrated laboratory instrument. Custom gas entries use the user-entered excitation energy in the simplified model; they do not add validated atomic data. The measured spacing between successive minima is more reliable than the absolute position of the first minimum because contact potential can shift the curve.
