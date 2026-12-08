# Creative Strategies Cards

A tiny, single-page web app that deals inspiration cards from a realistic paper stack.

Click or tap the deck (or focus it and press Enter or Space) to draw a card. Each draw is randomly either one of 464 original prompts, typed out like a typewriter, or one of 500 simple ink doodles across 90 subjects, drawn stroke by stroke.

Everything lives in `index.html`: no build step, no dependencies. Only the fonts load from Google Fonts.

## Editing

- **Prompts:** edit the `PROMPTS` list in `index.html`, one prompt per line.
- **Doodles:** each subject is a small drawing function in `makeDoodle`. Doodle *n* uses subject `(n - 1) % subjects.length` with its own seeded variation.

## Hosting

The site is served by GitHub Pages from the `main` branch. It can be embedded in Notion or Super with an Embed block that points at the Pages URL.
