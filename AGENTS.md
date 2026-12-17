# Multi-Shot Coverage Calculator — agent notes

Single static page (`index.html`), all math client-side. Deploy steps in `README.md`.
After editing `index.html`, copy it to `dist/index.html`.

Users: conservators and heritage photographers planning stitched multi-shot captures.
House PPI targets: 150 web · 300 print · 450 analysis (conservation sweet spot) · 600 archival.

## Design and UI rules (Human Interface Guide)

Every change that affects what people see or do must follow these rules.
Full guide: the `human-interface-guide` skill.

1. **Defer to content.** The plan answer (shots, PPI, distance) is the hero; controls and decoration step back.
2. **One primary action per view**, in the accent colour. Destructive actions are never primary and always confirm.
3. **Use the tokens, never raw values.** Colours come from the `:root` CSS variables at the top of
   `index.html` (dark default + `prefers-color-scheme: light` block). Add a variable to both blocks
   instead of typing a hex code. Type sizes and spacing in `rem`. SVG colours via CSS classes, not attributes.
4. **Reuse before you create.** Use the existing `.card`, `.field`, `.seg`, `.msg`, `.answer` patterns.
5. **Same thing, same look, same name, same words.** Buttons start with a verb, 1-3 words.
   Sentence case everywhere. Terms: 'distance' (subject to sensor plane), 'capture PPI', 'shots', 'lens'.
6. **Accessible by default:** text contrast 4.5:1, targets at least 2rem tall, every input has a `<label for>`,
   segmented buttons use `aria-pressed`, colour never the only signal (warnings carry text + ⚠), works at 200% text.
7. **Design every state:** invalid input (red field + message saying what to enter, results cleared),
   no lenses entered, huge shot counts, solved vs entered values.
8. **Before finishing UI work:** render it and look at it (light, dark, 375 px and desktop width, 200% text),
   check the console for failed `console.assert` self-checks. Report anything you could not check.
9. **Unsure?** Follow the existing pattern in the page. If none fits, ask instead of inventing one.
10. **Less text, fewer buttons.** Helper text one sentence. Rare options go behind a disclosure.
