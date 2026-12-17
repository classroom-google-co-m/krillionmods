# Krillion Mods

A small, single-page Krillion-inspired guessing game with two modes:

- **Unlimited:** answer seven prompts and see how deep each valid answer sinks.
- **Elimination:** enter a name, answer the same prompt as the arena, and try to survive with three hearts. The most common correct answer loses a heart; blank and incorrect answers always lose one.

## Project layout

- `index.html` — GitHub Pages entry point
- `site/index.html` — game page
- `site/css/style.css` — site styles
- `site/js/main.js` — game logic
- `site/assets/` — site artwork and asset notes

## Run it

Open `index.html` in a browser, or serve this folder with any static web server. The page has no build step or dependencies.

## Note on multiplayer

The arena currently uses simulated opponents so the elimination loop is playable as a static site. Real players sharing a live room will need a realtime service and server-side round resolution.

The tier artwork is loaded from the public image paths on [krillion.io](https://krillion.io).
