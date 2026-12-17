# Multi-Shot Coverage Calculator

Single static page. All math client-side.

Live: https://tp-cal-multishot.shadow-knd-no2.workers.dev

## Deploy

```
cd dist
npx wrangler deploy
```

Edit `dist/index.html`, redeploy with the command above. `wrangler.jsonc` and
`.assetsignore` in `dist/` keep the deployed manifest to just the page itself.

Root `index.html` is the working copy — after editing it, copy into `dist/`
before deploying:

```
cp index.html dist/index.html
```

## Planning model

Enter subject size, how far you can be, the PPI you need (150 web · 300 print · 450 analysis ·
600 archival, or from a print size) and your lens. The answer card says either 'works from here'
(shots + PPI) or 'move to X m', plus the distance range that keeps the same shot count, both
orientations side by side, and which of your lenses works if you can't get closer.
**Shot options** lists, per shot count, the closest distance before the count goes up (max PPI
for those shots); click a row to plan from it. Distances are rounded down (to keep PPI) or up
(to keep the shot count) to 1 cm / 0.01 ft. Inputs autosave in localStorage; Reset restores defaults.

## Formulas

- frame coverage (cm) = sensor_mm / focal_mm × distance_mm / 10
- effective PPI = res_px / (coverage_cm / 2.54)
- step = coverage × (1 − overlap)
- shots = ceil((subject − coverage) / step) + 1  *(with 1e-9 tolerance for float noise)*
- closest distance for n frames on an axis: frame = subject / (1 + (n−1)(1−overlap))
- stitched px = subject_in × effective PPI  *(approximate — ignores stitch crop and distortion correction)*
- print-size mode: reproduction ratio = print_dim / subject_dim; required capture
  PPI at the subject = print_PPI × max(ratio_w, ratio_h) (2× enlargement needs 2× the capture PPI)
- far-field model: under 10× focal distance the app warns framing may be off by 10%+

Note: the original spec's `× 2` in the coverage line contradicts the core-engine
formula and is geometrically wrong (`sensor/focal × distance` is already the full
frame width via similar triangles). Dropped it.
