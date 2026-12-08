# Creative Strategies Cards

A tiny, single-page web app that deals inspiration cards from a realistic paper stack.

Click or tap the deck (or focus it and press Enter or Space) to draw a card. Each draw is randomly either one of 464 original prompts, typed out like a typewriter, or one of 500 simple ink doodles across 90 subjects, drawn stroke by stroke.

A small brown icon on the card copies it: prompts as text, doodles as a PNG picture (where an embed blocks the clipboard, text falls back to an older copy method and pictures download instead).

Small touches keep it from feeling mechanical: each card lands slightly off straight, the toss and typing rhythm vary a little, and now and then a card has a faint corner doodle, lands crooked, or is a slightly different paper shade. Add `?surprise=tiny`, `?surprise=crooked` or `?surprise=tint` to the URL to preview those.

The deck is shuffled so nothing repeats until every card has been seen, and the order survives a page refresh. People who prefer reduced motion get cards that appear at once, without tossing or typing.

Everything lives in `index.html`: no build step, no dependencies. Only the fonts load from Google Fonts.

## Editing

- **Prompts:** edit the `PROMPTS` list in `index.html`, one prompt per line.
- **Doodles:** each subject is a small drawing function in `makeDoodle`. Doodle *n* uses subject `(n - 1) % subjects.length` with its own seeded variation. If you add or remove a subject, update `DOODLE_SUBJECTS` to match (the browser console warns if they differ); it keeps look-alike doodles spaced apart.

## Hosting

The site is served by GitHub Pages from the `main` branch. It can be embedded in Notion or Super with an Embed block that points at the Pages URL.
