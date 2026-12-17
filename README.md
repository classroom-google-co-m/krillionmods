# Krillion Mods

A Krillion-inspired guessing game with two modes:

- **Unlimited:** answer prompts and see how deep each valid answer sinks.
- **Elimination:** join by name, answer the shared question within 10 seconds, and survive with hearts. After each round, everyone’s answer is revealed. The most common correct answer loses a heart; blank and incorrect answers always lose one.
- Correct answers charge a bonus-heart meter based on rarity: Plankton +4, Too Clever or Schooler +5, Rare +10, Deep Cut +20, and One in a Krillion +100. At 100 charge, you gain a heart.

## Project layout

- `index.html` — game page
- `style.css` — pixel styling and mode layouts
- `main.js` — game logic
- `05rzx4yxjp9lo.css`, `13u1qt5rrpzaw.css`, `21gcs1uxjvfow.css`, `43d2me9lbmnc5.css` — captured Krillion stylesheets
- `assets/` — asset notes

## Run it

Open `index.html` in a browser, or serve this folder with any static web server. The page has no build step or dependencies.

## Note on multiplayer

The arena currently uses simulated opponents so the elimination loop is playable as a static site. Real players sharing a live room will need a realtime service and server-side round resolution.

Tier sprites are loaded from public image paths on [krillion.io](https://krillion.io).
