# Krillion Mods

A pixel-art guessing game with separate Unlimited and Elimination pages.

- **Unlimited:** seven randomly selected prompts per dive, with accepted answers grouped into synonym clusters and scored from real respondent counts.
- **Elimination:** a shuffled question deck, simulated arena opponents sampled using the same survey weights, ten-second answers, and a reveal after the round timer.

## Files

- `index.html` — mode menu
- `unlimited.html` — Unlimited subsite
- `elimination.html` — Elimination subsite
- `main.js` — game logic
- `questions.js` / `questions.json` — 50 crowdsourced questions and answer clusters
- `style.css` — game styling and animation easing
- the four hashed CSS files — captured Krillion stylesheets
- `DATA_ATTRIBUTION.md` — dataset credit and license
- `CLOUDFLARE_MULTIPLAYER.md` — how to replace simulated opponents with real players

## Run locally

Open `index.html` in a browser or serve the folder with a static web server. There is no build step.

## About the weights

Answer weights come from respondent counts in the ProtoQA crowdsourced set. Answers in each synonym cluster share that cluster's recorded count. Rarity thresholds and points are this project's rules; they are not Krillion's private scoring data. See `DATA_ATTRIBUTION.md`.

Elimination is currently playable with simulated opponents. Live cross-device rooms need the Worker and Durable Object backend described in `CLOUDFLARE_MULTIPLAYER.md`.
