# Vance — Credit Repair Party CRM handoff (2026-10-01)

## Project
- Path: `C:\Users\Ana Dias\Documents\ChatGPT\Vance`
- Repo: `https://github.com/vancedotson/BadCredittoCash.git`, branch `main`, latest commit `4dcd39e` (pushed and deployed)
- Live: https://creditrepairparty.com — Cloudflare Worker `vance-dotson`
- Stack: Next.js (breaking-changes version; read `node_modules/next/dist/docs/` before coding) on Cloudflare Workers via OpenNext, Supabase (ref `gulidnxltrgomjyctjlp`), Resend email, Cloudflare Stream, Turnstile, Authorize.net payments.
- Read `AGENTS.md` first. Rules: work on `main`, never force-push, keep secrets, uploads and `.local/` out of commits.

## How we work
- Plan first (strongest model), then code, then a separate QA pass on every deliverable. Ana runs all deploys.
- Keep instructions to Ana short and numbered. She is on Windows PowerShell: use `npx.cmd` / `npm.cmd` (plain `npx` is blocked by execution policy).

## Commands
- Deploy (Ana runs it): `npm.cmd run deploy`
- Checks: `npm test`, `npx tsc --noEmit`, `npm run lint` (0 errors expected; 2 harmless warnings in `worker-configuration.d.ts`), `npm run cf-typecheck`, `npm run cf:dry-run`
- GitHub CLI for this repo only: set `GH_CONFIG_DIR` to `<repo>\.git\gh-funnelsgeniusgit`. Logged in as `funnelsgeniusgit`; the repo-local git credential helper is already configured, so `git push origin main` works.
- Worker secrets: `npx.cmd wrangler secret put NAME`. Set already: RESEND_API_KEY, SUPABASE_SECRET_KEY, TURNSTILE_SECRET, CRON_SECRET, EMAIL_SIGNING_SECRET, RESEND_WEBHOOK_SECRET, GOOGLE_*, CLOUDFLARE_STREAM_*, AUTHNET_API_LOGIN_ID, AUTHNET_TRANSACTION_KEY, AUTHNET_SIGNATURE_KEY, AUTHNET_PUBLIC_CLIENT_KEY.
- Migrations are applied by pasting the SQL files from `supabase/migrations` into the Supabase dashboard SQL Editor, in order.

## What is live
- Domain creditrepairparty.com, 48-hour credit-report follow-up queue, credit report opt-in, View Reports button, uptime monitoring (GitHub Actions), Resend sender `Vance Dotson <updates@updates.creditrepairparty.com>` (new Resend key with sending access for that domain), Supabase password-reset redirect, Turnstile hostname.
- **Payments (Authorize.net SANDBOX), tested end to end:**
  - Manual "Charge card" in the CRM contact page, using Authorize.net's hosted AcceptUI popup (card data never touches our servers).
  - "New payment request": emailed pay link that opens Authorize.net's hosted page.
  - Webhook at `/api/payments/authorize-net/webhook`, signature-verified, registered and Active in the sandbox account.
  - Double-charge guard: an open charge with no recorded failure blocks new charges for that contact until staff use Check status or Cancel.
  - Migrations applied: `20260929120000_payment_requests.sql`, `20260929130000_payment_request_charge.sql`, `20260929140000_payment_charge_unresolved_guard.sql`.
  - Config: `wrangler.jsonc` vars `PAYMENTS_ENABLED="true"`, `AUTHNET_ENV="sandbox"`. Env names: `AUTHNET_ENV`, `AUTHNET_API_LOGIN_ID`, `AUTHNET_TRANSACTION_KEY`, `AUTHNET_SIGNATURE_KEY`, `AUTHNET_PUBLIC_CLIENT_KEY`.
  - Runbook section: `docs/operations-runbook.md` ("Authorize.net").
- **Vance's copy changes (live):** the word "free" and his phone/email removed from all public pages, links, metadata and outbound emails. Business name and the physical address in footers stay; sender/reply-to config and unsubscribe links are untouched. Test: `src/config/public-copy.test.ts`.
- CI (GitHub Actions) is green on `main`. `package.json` has `overrides: { undici: "7.30.0" }` to fix an audit finding; drop it when wrangler is bumped.

## Waiting on other people
1. **Pedro's live webinar test.** Not ready yet: `LIVE_WEBINAR_ENABLED` and `CLOUDFLARE_STREAM_ENABLED` are `false` in production. Before Pedro tests, check that the webinar migrations are applied and Cloudflare Stream is set up, then give him a short list of steps.
2. **Vance's live Authorize.net keys** (a message for him was drafted: API Login ID, Transaction Key, Signature Key, Public Client Key from his real account). Then:
   1. `npx.cmd wrangler secret put` the four AUTHNET_* secrets with his production values.
   2. Set `AUTHNET_ENV` to `"production"` in `wrangler.jsonc`, commit, deploy.
   3. Create the production webhook in his Authorize.net account (Account and API Settings → Webhooks): URL `https://creditrepairparty.com/api/payments/authorize-net/webhook`, events authcapture.created, fraud approved/declined/held, void.created, refund.created, status Active.
   4. Run one real $1 charge and verify, then void or refund it.
   5. Before building for production, make sure no production values sit in any `.env*` file (OpenNext bundles `.env*` into the Worker).
3. **Legal:** Vance should confirm CROA / FTC TSR rules on when he can charge (advance fees) with his attorney before charging real clients. No guardrail was built, by his instruction.

## Open items (not urgent)
- Marketing email flags (`MARKETING_EMAILS_ENABLED`, `EMAIL_MODE`) are still off/test in production. Turn on when Ana decides.
- Evergreen webinars deferred until Vance records content (`EVERGREEN_TRAINING_ENABLED=false`).
- The guide PDF `public/guides/annual-credit-report-guide-vance-dotson.pdf` still says "free" in about 4 places. Vance will supply a revised file.
- Privacy and Terms now give only the mailing address as a contact method (per Vance's request). Worth a lawyer's look.
- The pay page footer has no "questions" contact line (removed with the phone/email).
- Sandbox only: Authorize.net AcceptUI CSP hosts were best guesses and worked in testing; watch the browser console if the popup ever fails.
- Test data: a "Test Client" contact and two $5 test payments exist in the CRM (QA data only).
