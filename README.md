# Multi-Shot Coverage Calculator

Plan a stitched multi-shot capture in seconds: enter your subject, how far you can be, the PPI you need and your lens. The calculator tells you how many shots to take, or how close to move.

**[Open the calculator →](https://tp-cal-multishot.shadow-knd-no2.workers.dev)**

Built for conservators and heritage photographers. One web page, runs in your browser, no sign-up, nothing uploaded.

## What you get

- **A direct answer.** Either "Works from here: 16 shots at 479 PPI", or "Move to 0.64 m: 16 shots at 456 PPI".
- **Free extra detail.** The distance range that keeps the same shot count, so you can step in for more PPI at no cost.
- **Landscape vs portrait.** Both orientations side by side, with the one that needs fewer shots marked.
- **A plan when you can't get closer.** The lens from your own kit that reaches your PPI from where you stand.
- **Shot options.** For each shot count, the closest you can get before it goes up. Click a row to plan from it.
- **A shot map.** Grid diagram with aim points, CSV export and a printable map for the session.

## How to use it

1. **Subject:** enter width × height (cm or in).
2. **Plan:** enter how far you can be, pick the PPI you need, enter your lens.
3. **Read the answer card.** Click a shot option or the other orientation to compare.

Your inputs save automatically in your browser. **Reset** brings back the defaults.

### PPI targets

| PPI | Use |
| --- | --- |
| 150 | Web and screen |
| 300 | Print |
| 450 | Analysis: conservation sweet spot, sharper than 300 and lighter than 600 |
| 600 | Archival |

To work from a print size instead, open **More options → Set PPI from a print size**.

## Accuracy

- Distance runs from the subject to the camera's sensor-plane mark (⦵).
- Distances are rounded to the safe side: down when your PPI must not drop, up when the shot count must not grow (1 cm or 0.01 ft).
- The model is far-field. Under 10× the focal length (close-up and macro work), real framing can differ by 10% or more. The app warns you; measure a test frame before the full run.
- Stitched size is approximate. It ignores stitch crop, distortion correction and alignment error.

## Formulas

| Quantity | Formula |
| --- | --- |
| Frame width (cm) | sensor_mm ÷ focal_mm × distance_mm ÷ 10 |
| Effective PPI | pixels ÷ (frame_cm ÷ 2.54) |
| Step between shots | frame × (1 − overlap) |
| Shots per axis | ⌈(subject − frame) ÷ step⌉ + 1 |
| Closest distance for *n* shots | the distance where frame = subject ÷ (1 + (n − 1)(1 − overlap)) |
| Capture PPI from a print | print PPI × max(print ÷ subject, per axis) |

## Development

Everything lives in `index.html`: HTML, CSS and JavaScript, no build step. Design rules for contributors and AI agents are in [AGENTS.md](AGENTS.md).

Built-in self-checks run on page load; failures show in the browser console.

### Deploy to Cloudflare Workers

Copy the working file into `dist/`, then deploy:

```bash
cp index.html dist/index.html
```

```bash
cd dist && npx wrangler deploy
```

`dist/wrangler.jsonc` and `dist/.assetsignore` keep the deployment to the page itself.
