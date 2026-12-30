# Creative Strategies Cards

A small deck of cards for when you need a creative push. Tap the deck and it deals you a card: either a short typed prompt or a hand-drawn doodle.

### [Try the cards →](https://cbramall.github.io/creative-strategies-cards/)

[<img src="docs/card-words.png" width="400" alt="A paper card on a stack, typed with the words: Use the light from the wrong window.">](https://cbramall.github.io/creative-strategies-cards/)
[<img src="docs/card-doodle.png" width="400" alt="A paper card on a stack with a small ink doodle of a flower.">](https://cbramall.github.io/creative-strategies-cards/)

The idea is inspired by [Oblique Strategies](https://en.wikipedia.org/wiki/Oblique_Strategies), the card deck by Brian Eno and Peter Schmidt. The prompts here are original, and this project is not affiliated with theirs.

## How to use it

1. Open the page. A random card is dealt straight away.
2. Click or tap the deck to draw another. On a keyboard, focus the deck and press Enter or Space.
3. To keep a card, use the small brown icon in its corner to copy it.

There is nothing to install and no account to create.

## What's in the deck

- **465 prompts**, typed onto the card like a typewriter. A few examples: "Let it stay strange.", "Steal a moment of silence.", "What would you hide in its pocket?"
- **500 doodles** across 90 subjects, from everyday objects to abstract marks, drawn stroke by stroke.

Each draw has an even chance of being a prompt or a doodle. The two sets are shuffled separately, and nothing repeats until every card in its set has come up. The order is remembered for that browser tab, so refreshing the page carries on where you left off.

## Small details

- **Every card is a little different.** The toss, the typing rhythm and the angle a card lands at all vary slightly.
- **Rare surprises.** Now and then a card has a faint doodle in the corner, lands crooked, or is a slightly different shade of paper.
- **Copying.** Cards copy as a 1200 × 720 picture. Prompts also carry their plain text, so they paste into a text box as words. Some embeds block copying pictures; there, prompts copy as text only and doodles download instead.
- **Reduced motion.** If your device is set to reduce motion, cards appear at once, without tossing or typing.

## How it's built

Everything is in one file, [`index.html`](index.html), written in plain HTML, CSS and JavaScript. There is no build step and there are no code libraries. The only outside request is for the Courier Prime font from Google Fonts; if it can't load, the cards use Courier New or another typewriter-style font.

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: page, styles, prompts, doodles and animation |
| `docs/` | Pictures used in this README |

### Run it on your computer

Download the repository and open `index.html` in a browser.

### Add or change prompts

Edit the `PROMPTS` list in `index.html`, one prompt per line. The deck size updates by itself.

### Add or change doodles

Each subject is a small drawing function in the `subjects` list inside `makeDoodle`. If you add or remove a subject, update `DOODLE_SUBJECTS` to the new total. It keeps look-alike doodles spaced apart, and the browser console warns if the numbers differ.

Every doodle has a number and always draws the same way. Doodle *n* uses subject `(n - 1) % subjects.length`, with its own variation. `DOODLE_COUNT` sets how many doodles are in the deck.

### Preview links

Add one of these to the end of the page address to see something specific:

| Add this | What it shows |
| --- | --- |
| `?card=yours` | Starts with the "Working sketches." card |
| `?surprise=tiny` | A faint corner doodle on every card |
| `?surprise=crooked` | Every card lands crooked |
| `?surprise=tint` | Every card has a tinted paper shade |

## Publishing

GitHub Pages serves the site from the `main` branch, so a change merged into `main` goes live by itself. Browsers can hold on to the old version for about 10 minutes, so do a hard refresh if you don't see it.

## Embedding

To put the deck in Notion or a Super site, add an Embed block and paste in:

```
https://cbramall.github.io/creative-strategies-cards/
```
