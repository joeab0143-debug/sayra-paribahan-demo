# CLAUDE.md

## Overview

Public demo of a multi-company (multi-tenant) bus ticketing platform for Bangladesh, branded around
"Sayra Paribahan" plus two fictional companies. One web page shows every role: passenger marketplace
(all companies), agent, platform admin, and per company a booking site, counter, supervisor and
company admin. The demo runs entirely in the browser — no server, database or build.

Separately, `backend/` + `client/` hold a real, low-cost **live bus location API** (Cloudflare Worker
+ D1, polling) and the browser-side code that talks to it. The demo page itself does not use it; live
locations in the demo are simulated.

This repository is **public**. Never commit secrets, real tokens, real database IDs or `.dev.vars`.
Related private repos `time-travel` and `timetravel` grew out of this backend into a full product.

## Tech stack

- Demo: a single static `index.html` (vanilla HTML/CSS/JS, inline). External CDN assets only:
  Google Fonts (Hind Siliguri, Tiro Bangla, IBM Plex Mono) and qrcodejs from cdnjs.
- Backend: Cloudflare Workers (ES modules) + D1 (SQLite), managed with `wrangler` (pinned devDependency).
  Cron trigger for daily clean-up. No framework, no runtime dependencies.
- Client libs: plain ES modules (`client/*.js`), runtime-agnostic (PWA / React Native).
- Tests: Node's built-in `node:test` + `node:assert`.

## Project structure

- `index.html` — the whole demo (UI, state, seed data, translations, all roles).
- `README.md` — Bengali user-facing description, demo limits and hosting options.
- `backend/src/index.js` — Worker: routes `/api/trip-token`, `/api/loc`, `/api/loc/share`,
  `/api/live`, `/api/track/:trip_id`, plus `scheduled()` clean-up.
- `backend/src/token.js` — HMAC-SHA256 signed tokens (`v1.<payload>.<sig>`), verified without DB.
- `backend/migrations/` — D1 SQL migrations (numbered `000N_*.sql`).
- `backend/scripts/new-device.mjs` — mints a device token and prints the SQL to register it.
- `backend/scripts/smoke.mjs` — end-to-end checks against a running API.
- `backend/test/` — unit tests for Worker helpers.
- `backend/README.md` — Bengali design notes, API table, setup steps, capacity and cost estimates.
- `client/location-sender.js` (supervisor GPS sender with offline queue), `client/live-poller.js`
  (counter polling with ETag/backoff), `client/eta.js` (route projection + ETA); tests in `client/test/`.

## Commands

Demo: open `index.html` directly in a browser (or any static server). No build step.

Backend (run inside `backend/`):

```bash
npm install
npm run dev                 # wrangler dev
npm test                    # node --test test/*.test.mjs
node --test ../client/test/*.test.mjs   # client library tests
npm run db:migrate:local    # apply D1 migrations locally
npm run db:migrate          # apply D1 migrations to remote
npm run deploy              # wrangler deploy
node scripts/smoke.mjs <base_url> <supervisor_token> <counter_token> <other_counter_token> <trip_id> <other_trip_id>
```

No lint configuration exists.

Deploy:
- Demo: GitHub Pages serves `main` branch, root folder — pushing `main` publishes `index.html`.
  README also documents Cloudflare Pages / Netlify Drop as alternatives.
- Backend: `wrangler deploy`. `backend/wrangler.toml` intentionally keeps a placeholder
  `database_id`; fill it locally only, do not commit a real one here.

Environment / secrets (names only): `TOKEN_SECRET` (Worker secret via `wrangler secret put`,
≥ 32 chars; local copy in `backend/.dev.vars`, template `backend/.dev.vars.example`).
Plain vars in `wrangler.toml`: `HISTORY_DAYS`, `LIVE_CACHE_SECONDS`, `TRACK_CACHE_SECONDS`.

## Conventions & key decisions

- UI text is written in Bengali in the source; English comes from the `EN` dictionary in
  `index.html` via `_t()` / `translateStatic()`. Every new Bengali string needs an `EN` entry.
  Language is chosen with the header toggle or `#en` / `#bn` URL hash. Place names have hand-written
  spellings in both languages (no transliteration).
- Demo state lives in `localStorage`, keyed per language and tenant
  (`sayra-paribahan-demo-v1-<lang>-<tenant>`), plus a platform key. Stored data carries a version
  (`v`) and is re-seeded daily; bump the version when the state shape changes.
- Demo PINs, coupons and pricing rules are described in `README.md`; they are demo-only values.
- Monthly platform bill = floor(trips in month / 30) × ৳200 (always divide by 30). SMS and payment
  gateway costs are borne by the company.
- Backend is designed to minimise D1 queries (D1 runs one query at a time):
  signed tokens (no DB auth lookup), a per-trip token so pings need no trip check, one row per trip
  in `live_positions`, history at most one row per minute (app marks `h: 1`, server enforces 55 s gap),
  per-company Workers cache + ETag/304 for polling, suspended/revoked lists refreshed once a minute.
- Tenant isolation: `company_id` always comes from the signed token, never from the URL/body.
- Durable Objects / WebSockets deliberately avoided for cost; polling instead.
- GPS points outside Bangladesh bounds, > 100 m accuracy, in the future or > 24 h old are dropped.
- Keep the backend dependency-free; Node built-ins only for tests and scripts.
- Commit messages in this repo are written in Bengali.
