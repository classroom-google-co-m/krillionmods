# Krillion Mods

A Krillion-inspired guessing game with two modes:

- **Unlimited:** answer seven prompts and see how deep each valid answer sinks.
- **Elimination:** enter a name, answer the same prompt as the arena, and try to survive with three hearts. The most common correct answer loses a heart; blank and incorrect answers always lose one.

## Project layout

- `index.html` — game page
- `style.css` — page layout and Krillion-inspired styling
- `main.js` — game logic
- `05rzx4yxjp9lo.css`, `13u1qt5rrpzaw.css`, `21gcs1uxjvfow.css`, `43d2me9lbmnc5.css` — captured Krillion stylesheets
- `assets/` — artwork and asset notes

## Run it

Open `index.html` in a browser, or serve this folder with any static web server. The page has no build step or dependencies.

## Note on multiplayer

The arena currently uses simulated opponents so the elimination loop is playable as a static site. Real players sharing a live room will need a realtime service and server-side round resolution.

Tier sprites are loaded from public image paths on [krillion.io](https://krillion.io).
