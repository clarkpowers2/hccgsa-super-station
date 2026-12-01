# HCCGSA Super Station

The backend API for a creator broadcasting platform: creators upload audio and video, set subscription and one-time prices, and keep most of the revenue, while viewers subscribe, watch and read searchable transcripts. Full spec: [docs/SPEC.md](docs/SPEC.md). The API (milestones 1 to 4) is built; the frontend and production deploy are not yet done.

## Architecture

- **Cloudflare Workers** (TypeScript, Hono) for the API.
- **D1** (SQLite) for creators, episodes, networks, billing and rate limits, managed with numbered migrations in `migrations/`.
- **R2** for media, uploaded straight from the browser with presigned URLs.
- **Stripe Connect** (Express accounts) for subscriptions and purchases. The platform fee is taken at charge time, and all money is stored as integer cents.
- **Workers AI** transcription (Whisper large-v3-turbo), run from a queue on a cron trigger. **Claude** then writes tags and summaries as structured output checked against a schema; any quote it returns that is not word-for-word in the transcript is dropped, and timestamps come from the transcript, never from the model.
- Signed outgoing webhooks, API-key rotation, and rate limits kept in D1 so they hold across Worker isolates.

## Tests

238 tests in 23 files (Vitest), covering auth, billing and fee splits, payouts, network isolation, presigned uploads, migrations and the AI pipeline. All pass with `npm test` (checked December 2026).

## Local setup
1. `npm install`
2. `cp .dev.vars.example .dev.vars` and fill in values (file is gitignored)
3. `npm run db:migrate:local`
4. `npm run dev`

Checks: `npm run typecheck` · `npm test`

## R2 upload credentials (one-time, you do this in the Cloudflare dashboard)
1. R2 → Manage API Tokens → create a token with **Object Read & Write**, limited to the `hccgsa-broadcast-media` bucket.
2. Put the Access Key ID and Secret in `.dev.vars` (local) and set them for production with
   `npx wrangler secret put R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` / `R2_ACCOUNT_ID`.
3. Add a CORS rule on the bucket allowing `PUT` from your frontend origin with header `Content-Type`.

## Stripe setup (one-time, you do this in the Stripe Dashboard — test mode first)
1. Enable **Connect** (Express accounts).
2. Developers → Webhooks → add **two** endpoints, each with its own signing secret:
   - `https://api.broadcast.hccgsa.org/api/webhooks/stripe` — events: `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `invoice.paid`, `customer.subscription.updated`, `customer.subscription.deleted`
   - `https://api.broadcast.hccgsa.org/api/webhooks/stripe-connect` (listen to **events on connected accounts**) — events: `account.updated`, `payout.paid`, `payout.failed`
3. Put the secret key and both signing secrets in `.dev.vars` (local) and set them for production with
   `npx wrangler secret put STRIPE_SECRET_KEY` / `STRIPE_WEBHOOK_SECRET` / `STRIPE_CONNECT_WEBHOOK_SECRET`.
4. Local webhook testing: `stripe listen --forward-to localhost:8787/api/webhooks/stripe` (Stripe CLI prints a temporary signing secret).

## Transcripts setup (one-time)
1. Workers AI needs no key: the `[ai]` binding in `wrangler.toml` is enough.
2. Put your Anthropic key in `.dev.vars` (local) and run `npx wrangler secret put ANTHROPIC_API_KEY` for production. Never paste it into chat or commit it.
3. The cron trigger in `wrangler.toml` (`* * * * *`) runs the queue. Transcribing a large audio file needs more CPU time than the Workers Free plan allows, so plan on the **Workers Paid plan** for this feature.
4. Local test of the queue: `npx wrangler dev --test-scheduled`, then `curl "http://localhost:8787/__scheduled"`.
