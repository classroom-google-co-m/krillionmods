# Adding real-time Elimination rooms on Cloudflare

The current Elimination page runs opponents in the browser. A custom domain gives the site a clean address, but a multiplayer match also needs a server that owns each room's state.

## Recommended setup

Use a Cloudflare Worker with a Durable Object per room and WebSockets between the browser and that room:

1. Serve the static site from Cloudflare Workers Static Assets (or Cloudflare Pages).
2. Route `/api/rooms/:code` to the Worker and upgrade the request to a WebSocket.
3. Give each room code a Durable Object ID. That object keeps the shared prompt, player names, hearts, answer lock state, and round deadline.
4. When a round starts, broadcast one prompt and a ten-second deadline. Each socket submits one private answer. Keep answers server-side until every player locks or the deadline fires.
5. On the deadline, match answers against the prompt's surveyed answer clusters, compute the common answer, apply heart losses and bonus charge, then broadcast the full reveal to everyone.
6. After the reveal pause, the Durable Object selects the next prompt from its shuffled bank and starts the next timer.

Durable Objects provide the single coordination point needed for a room, and their WebSocket hibernation API is designed to keep idle connections open without keeping the object continuously active. See [Cloudflare's WebSocket guidance](https://developers.cloudflare.com/durable-objects/best-practices/websockets/) and [Worker static asset configuration](https://developers.cloudflare.com/workers/static-assets/binding/).

## Domain and deploy steps

- Keep the domain's DNS on Cloudflare.
- Add the Worker and Durable Object binding/migration in `wrangler.jsonc`.
- Sign in with `npx wrangler login`, develop locally with `npx wrangler dev`, and deploy with `npx wrangler deploy`.
- Attach a custom domain or route such as `play.your-domain.com` to the Worker. The static pages and `/api/rooms/*` can share that hostname.

The room server must be authoritative: the browser should never decide whether an answer is correct, whether the timer ended, or how many hearts a player has. The Worker can read `questions.json` through the static asset binding to share a randomized, non-repeating prompt sequence.
