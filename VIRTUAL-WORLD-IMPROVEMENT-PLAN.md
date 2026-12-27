# Virtual World — Real-World Readiness Improvement Plan

_Audience: the implementing AI agent (GPT or similar). Written 2026-12-28 after a read-only review of the code and live deployment._

This file is a complete, priority-ordered work plan. Read it fully before changing anything. Every task has: **Why**, **Evidence**, **What to change** (files and concrete approach), **Acceptance criteria**, and **Risks/notes**. Do the tasks in order unless the owner reprioritizes. Each task should land as its own reviewed, tested commit/PR.

---

## 1. Project identity (do not confuse with other repos)

| Thing | Value |
| --- | --- |
| Private source repo | `gamesiteonline/VIRTUAL-WORD-2` (default branch `main`) |
| Public showcase repo | `gamesiteonline/virtual-world` (GitHub Pages: `https://gamesiteonline.github.io/virtual-world/`) |
| Advertised live URL | `https://virtual-world-live.pages.dev/` (Cloudflare Pages project, static client + `pages/_worker.js` API proxy) |
| Working Worker URL | `https://felix-virtual.12345678demox.workers.dev/` (`wrangler.jsonc` `name: felix-virtual`) |
| Starter spec | `AGENT.md`, `README.md` (Large parts of `README.md` are now stale — see P1-5) |
| Stack | Node.js ≥ 22.5 (Node 22/24, built-in `node:sqlite`), Express 5, Vite 7, Three.js 0.180, Cloudflare Workers + Durable Objects (SQLite storage) + `cloudflare:node` HTTP bridge |
| Tests | `node --test tests/*.test.js` (23 tests), `tests/cloud.integration.mjs` (runs `wrangler dev --local`), local `npm run build` |

**Not** `gamesiteonline/FALIZ-WORLD` — ignore that repo entirely for this work.

### Current verified state (2026-12-28, read-only audit)

- `npm ci`, `npm test` (23/23 pass, ~97 s locally), `npm run typecheck`, `npm run build` all pass.
- `npm run test:cloud` passes: scheduled tick, Durable Object persistence across restart, player gate, GLB asset serving.
- `npm audit --omit=dev`: 0 vulnerabilities.
- Build output: `dist/assets/index-*.js` 664 KB (177 KB gzip), `GLTFLoader` chunk 45 KB, CSS 16 KB. Founder GLBs in `client/public`: `founder1.glb` 666 KB, `founder2.glb` 2.23 MB.
- Live Worker (`felix-virtual…workers.dev`) responds and **matches HEAD's build hash** (`index-DYrE4hR4.js`): `/api/health` → `{"ok":true,"devMode":false,"authProvider":"none","authConfigured":false,"guestMode":true,"authenticationRequired":false}`; `X-Virtual-World-Engine: guest-world-v6`; `POST /api/auth/register` → `410 AUTH_DISABLED`; `/api/dev/outbox` → `404`; `/api/state` 139 KB raw / 15.2 KB gzip.
- Live world snapshot from `/api/state`: population **100**, Year 55 Month 6 Day 7 10:30, 6 districts inhabited (founders 4/12, river 5/21, east 5/15, north 5/20, south 5/13, west 5/19), **29 homes, 9 farms, 44 completed buildings**, era "Modern town", cemetery 0, `accessUnlocked: true`, `populationMilestoneComplete: true`, `scheduledOpeningDone: true`, 0 player characters yet.
- **Critical:** the latest GitHub Actions run (`52173734084`, commit `83f2b3b`) shows deploy step output: **“Cloudflare credentials not configured. Build and tests completed.”** — i.e. CI is green because the deploy step exits 0 without deploying. The repo has **no Actions secrets** (`gh secret list` empty). The live Worker was deployed out-of-band.
- `https://virtual-world-live.pages.dev/` could not be reached from the review sandbox (all `*.pages.dev` hosts timed out there, so do not treat that alone as proof it is down). The repo README itself warns the live site may still display the previous registration flow, while the API is now guest-mode. Verify from a normal network.
- Showcase claims (100 residents, 6 districts, 28 homes, 9 farms, 43 finished buildings) already drift from live data (29 homes, 44 buildings).
- Security headers are present on `/api/*` (from Express: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, plus Worker `Cache-Control: no-store`), but **absent on Worker-served static HTML/JS**; no CSP, HSTS or Permissions-Policy anywhere.
- `CREDITS.md` and `README.md` say all built-in assets are original procedural geometry / no third-party meshes are committed, but `client/public/founder1.glb` and `founder2.glb` are third-party CC BY 4.0 models (listed under "Founder walking models" in `CREDITS.md` and `client/public/credits.html`). Contradiction.

---

## 2. Hard rules / guardrails for the implementing agent

1. **Do not push or deploy unless the owner explicitly says so.** Make changes in a branch, run tests locally, report results. The owner was previously upset by an unapproved push to a different repo.
2. **Never touch `gamesiteonline/FALIZ-WORLD`.** This plan is for `VIRTUAL-WORD-2` and the public showcase `virtual-world` only.
3. **Preserve the live world.** The production Durable Object name is `founders-world-v1` (`cloud/worker.js`). Never rename/delete it or change its migration in a way that creates a fresh empty world. Never run destructive migrations against production. Never test write endpoints (guest creation, actions, deleting accounts, dev endpoints) against the live Worker; use local Node or `wrangler dev --local`.
4. **No secrets in git, logs, docs, or the browser.** No API tokens, `CLOUDFLARE_API_TOKEN`, `R2` keys, SMTP/Resend keys, or Sketchfab tokens. Use GitHub Actions secrets / `wrangler secret put` / env vars. `.env*` and `data/` are gitignored — keep it that way.
5. **Keep guest play as the production entry experience** (no email/password/verification required to play). Do not re-enable legacy login/register routes in production than `410 AUTH_DISABLED`.
6. **Do not change the core time rule** (`one game day = 6 real hours`) without explicit owner approval; it is in `AGENT.md` and covered by tests. Player-onboarding changes that affect `AGENT.md` requirements (e.g. starting players as adults) need the owner's written decision first (see P1-1).
7. **Honest reporting.** Do not claim a task done unless the acceptance check was run and passed. If something cannot be done (missing credentials, no browser, etc.), say so and record it in the handoff notes.
8. **Keep the suite green.** Every commit must pass `npm test`, `npm run typecheck`, `npm run build`, and (when Worker code changes) `npm run test:cloud`.
9. **No paid services without owner approval.** R2/Sentry/etc. recommendations below should be implemented with free-tier options or clearly marked "owner decision".
10. **Preserve backward compatibility** for existing guest sessions/cookies (`vw_session`) and stored characters; any schema change must be additive (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE ... ADD COLUMN` guarded) and tested against an existing DB.

---

## 3. Priority overview

| ID | Task | Priority | Effort |
| --- | --- | --- | --- |
| P0-1 | Truthful CI/CD: fail without secrets, deploy Worker (and Pages), post-deploy smoke test | P0 | S–M |
| P0-2 | Fix stale Pages frontend + unify hosting/domain; refresh showcase copy & stats | P0 | S–M |
| P0-3 | Remove one-time launch flags from prod config; isolate staging/prod world names | P0 | S |
| P0-4 | Backup/restore + monitoring + ops runbook | P0 | M–L |
| P0-5 | Security headers, origin checks, name moderation, guest cleanup, hardening | P0 | M |
| P0-6 | Fix credits/attribution contradiction and legal docs | P0 | S |
| P1-1 | Player onboarding/retention design (newborn → adult takes ~4.4 real years; guest cookie loss) | P1 | decision + M–L |
| P1-2 | Split/lighten `/api/state`, cache public state, load test | P1 | M |
| P1-3 | Live showcase stats + refresh public video/README | P1 | S |
| P1-4 | Real-device performance, GLB compression, accessibility, error UX | P1 | M |
| P1-5 | Update README/.env.example/AGENTS docs to match reality; remove dead legacy code | P1 | S |
| P2-1 | Browser E2E in CI, lint, full typecheck, coverage of cloud/DO edge cases | P2 | M |
| P2-2 | Cleanup dead modules/tests (`routine.js`, `construction.js`, unused branches) | P2 | S |
| P2-3 | Small code-quality refactors (config, error handling, polling, SSE/WebSocket option) | P2 | S–M |

Suggested branch/commit sequence (one PR each, tests green):
`fix/ci-deploy-guard` → `fix/prod-config-isolation` → `fix/static-security-headers` → `fix/credits-attribution` → `feat/backup-and-ops` → `fix/pages-showcase-deploy` → `feat/api-state-scaling` → `test/browser-e2e-ci` → `docs/readme-refresh`.

---

## 4. Pre-flight: reproduce the audit locally

Run from the repo root (`VIRTUAL-WORD-2`):

```bash
npm ci
npm test                 # expect 23/23 pass
npm run typecheck
npm run build            # note emitted asset hashes and sizes
npm run test:cloud       # expect 2 PASS lines
npm audit --omit=dev     # expect 0 vulnerabilities
git log --oneline -10
cat .github/workflows/cloudflare.yml
```

Optional read-only live checks (GET only; do not create characters or post actions):

```bash
curl -4 -sS https://felix-virtual.12345678demox.workers.dev/api/health
curl -4 -sS -D - -o /dev/null https://felix-virtual.12345678demox.workers.dev/ | grep -iE 'x-frame|x-content|content-security|strict-transport|referrer|permissions|cache-control'
curl -4 -sS --compressed -o /tmp/state.json -w 'raw/gzip bytes=%{size_download}\n' https://felix-virtual.12345678demox.workers.dev/api/state
```

Also test `https://virtual-world-live.pages.dev/` and `/api/health` from a normal network and record the result in the PR. If it loads the old registration screen or 404s, that confirms P0-2 is urgent.

---

## 5. P0 tasks (do these before inviting real users)

### P0-1 — Make CI/CD honest and automated

**Why:** Green CI currently means only "tests passed". The deploy step silently exits 0 when `CLOUDFLARE_API_TOKEN`/`CLOUDFLARE_ACCOUNT_ID` secrets are missing, so merges to `main` do **not** reach production; live is ahead only because of a manual deploy.

**Evidence:**
- `.github/workflows/cloudflare.yml` deploy step:
  ```yaml
  if [ -z "$CLOUDFLARE_API_TOKEN" ] || [ -z "$CLOUDFLARE_ACCOUNT_ID" ]; then
    echo 'Cloudflare credentials not configured. Build and tests completed.'
    exit 0
  fi
  npx wrangler deploy
  ```
- Actions run `52173734084` log printed that message. `gh secret list --repo gamesiteonline/VIRTUAL-WORD-2` returned empty.

**What to change:**
1. In `.github/workflows/cloudflare.yml`:
   - Add an explicit secret-presence check that **fails** on pushes to `main` (and `workflow_dispatch`) when secrets are absent. For PRs from forks, run build/tests without deploy.
   - Optionally split into two jobs: `verify` (npm ci, test, typecheck, build, cloud test, wrangler dry-run) and `deploy` (`needs: verify`, `if: github.ref == 'refs/heads/main'`, environment: `production`).
   - Capture the deployed version and smoke-test:
     ```yaml
     - name: Deploy the persistent world
       env:
         CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
         CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
       run: npx wrangler deploy
     - name: Smoke test production (read-only)
       run: |
         set -euo pipefail
         BASE="https://felix-virtual.12345678demox.workers.dev"
         curl -fsS "$BASE/api/health" | tee /tmp/health.json
         node -e 'const h=require("/tmp/health.json"); if(!h.ok||h.guestMode!==true||h.devMode!==false) process.exit(1)'
         curl -fsS -o /dev/null "$BASE/api/state"
         curl -fsSI "$BASE/" | grep -qi 'x-content-type-options: nosniff'
     ```
     (Adjust the check once P0-5 adds headers; avoid checks that depend on live mutable state such as exact population.)
   - Consider `concurrency: group: felix-virtual-production, cancel-in-progress: false` (already present; keep).
2. Owner action item (put in PR description, do not do it yourself without credentials): configure repository secrets `CLOUDFLARE_API_TOKEN` (scoped "Edit Cloudflare Workers") and `CLOUDFLARE_ACCOUNT_ID`, plus any R2/monitoring secrets. `gh secret list` must show them before the deploy job can succeed.
3. Update `README.md` deployment section to reference the workflow and required secrets.

**Acceptance criteria:**
- A push to `main` with secrets configured deploys automatically and the smoke step passes.
- Without secrets, the workflow **fails** (or the deploy job is visibly skipped with a non-green required check, per chosen policy) and clearly states what is missing. No silent green.
- `wranger deploy --dry-run` still passes in `verify`.

**Risks:** Do not rotate or print secret values. Do not accidentally deploy from a PR branch or fork.

---

### P0-2 — Fix the stale Pages frontend and unify hosting

**Why:** The public showcase links to `https://virtual-world-live.pages.dev/`. The Pages project serves static files from `pages/` + a manually deployed build and its `pages/_worker.js` proxies `/api/*` to `https://felix-virtual.12345678demox.workers.dev`. The CI workflow only runs `wrangler deploy` (the Worker + its own `dist` assets); it never deploys Pages. The README itself says the live site "may still display the previous registration flow" — if true, old UI will call `/api/auth/register` etc. and now get `410 AUTH_DISABLED`. Also the showcase is otherwise linked to a second deployment surface that can silently drift from the Worker.

**Evidence:**
- `.github/workflows/cloudflare.yml` has no `wrangler pages deploy` / `build:pages` step.
- `scripts/build-pages.mjs` only copies `pages/_worker.js` into `dist/_worker.js`.
- `pages/_worker.js` hardcodes the Worker backend origin.
- `wrangler.jsonc` already has `assets.directory: "./dist"` so the Worker itself can serve the client from the same deployment.

**What to change (pick one, recommend Option A after owner confirms):**
- **Option A (recommended): make the Worker the single production target.** Serve the app from the Worker, attach the canonical domain (e.g. `virtual-world-live` Pages domain replaced by a custom domain, or route the domain to the Worker). Keep `virtual-world-live.pages.dev` working by deploying the same `dist` there if the owner wants that URL, or have Pages 301-redirect to the canonical URL. Delete/retire `pages/_worker.js` hardcoded backend once migrated.
- **Option B: keep Pages as the frontend and automate it.** Add Pages deploy to CI:
  ```yaml
  - name: Deploy Pages frontend
    env: { CLOUDFLARE_API_TOKEN: ..., CLOUDFLARE_ACCOUNT_ID: ... }
    run: |
      npm run build:pages
      npx wrangler pages deploy dist --project-name virtual-world-live --branch=main
  ```
  (Verify the actual Pages project name and production branch via Cloudflare dashboard/`wrangler pages project list`; `virtual-world-live` is inferred from the domain, not verified from repo.) Add a smoke check that the Pages HTML references the same hashed bundle as the local build (`dist/index.html`).
  Also replace the hardcoded backend in `pages/_worker.js` with a Pages environment variable if Pages supports env bindings for Functions (`context.env.BACKEND_ORIGIN`) or document it as a required setting.
- Either way: verify the **actual live** URLs from a normal network and record HTTP status, page title, bundle hash, and `/api/health` in the PR.

**Acceptance criteria:**
- Visiting the advertised URL shows the current guest-mode UI (no legacy login/register screen, no 410 errors in the browser console).
- HTML references the same `assets/index-*.js` hash that `npm run build` produces at HEAD.
- No deployment surface can drift unnoticed: CI deploys every surface that serves users, or only one surface exists.
- `README.md` documents the real deployment flow and canonical URL.

**Risks:** Changing the canonical origin affects cookies (`Secure`, `SameSite=Lax`, same-origin API calls) and `appUrlForRequest` used only for legacy verification links. If a custom domain is added, update `wrangler.jsonc` routes/domains and test cookies over HTTPS. Do not break `virtual-world-live.pages.dev` without a redirect if the showcase/video already point to it.

---

### P0-3 — Remove one-time launch flags from production config; isolate environments

**Why:** `wrangler.jsonc` still says:
```jsonc
"vars": {"AUTH_PROVIDER": "none", "WORLD_POPULATION_MILESTONE": "98", "WORLD_OPEN_AT": "2026-12-27T17:30:00Z"}
```
- `WORLD_POPULATION_MILESTONE=98` makes `LivingWorld.fetch` for `/api/state` run `advancePopulationMilestone(98, 3000)` if not yet done. On any fresh deployment/staging database this would silently run a multi-second (in tests ~7 s) historical acceleration on the first state request and fabricate 98 residents.
- `WORLD_OPEN_AT` triggers `applyScheduledOpening()` adding travelers and unlocking access after that wall-clock time — another one-shot migration baked into repo config.
- `const WORLD_NAME = 'founders-world-v1'` is hardcoded in `cloud/worker.js`, so a staging deploy with the same Cloudflare account would target the **same production Durable Object** and mutate the live world.

**Evidence:**
- Live state confirms both one-shots already happened: `populationMilestoneComplete: true`, `scheduledOpeningDone: true`, population 100, `populationAccelerated` meta true.
- `cloud/worker.js` lines 8, 36 (`advancePopulationMilestone`), 43 (`applyScheduledOpening`), 53; `wrangler.jsonc`.

**What to change:**
1. Remove `WORLD_POPULATION_MILESTONE` and `WORLD_OPEN_AT` from `wrangler.jsonc` `vars` (production). Keep support for both env vars in code only if needed for future staged launches, and document that they are one-shot operations.
2. Make the DO instance name environment-configurable without changing production's existing identity:
   ```js
   const worldName = (env) => env.WORLD_NAME || 'founders-world-v1';
   const resolveWorld = (env) => env.WORLD.get(env.WORLD.idFromName(worldName(env)));
   ```
   Production config omits `WORLD_NAME` (or sets it to the existing `founders-world-v1` so behavior is explicit and identical). Staging/preview config sets e.g. `WORLD_NAME=founders-world-staging`. Add a test/assertion documenting that changing this value creates a new empty world.
3. Remove or bug-fix the dead one-shot branches if no longer reachable; do not leave a code path that can be re-triggered accidentally. At minimum, ensure `/api/state` does not trigger simulation on a GET when env var is unset. (Current guard is `=== '98'`; removing the var disables it.)
4. Add a staging/preview setup: `wrangler.jsonc` env block (e.g. `[env.staging]`) or documented second config with separate Worker name, `WORLD_NAME`, and no production secrets.
5. Update `README.md`/deployment docs with the one-shot history and post-launch config.

**Acceptance criteria:**
- Deploying from `main` with current config leaves live production world untouched (no re-acceleration, no new scheduled opening; verify by comparing population/clock before/after deploy; population may change only by normal simulation).
- `grep -n "WORLD_POPULATION_MILESTONE\|WORLD_OPEN_AT" wrangler.jsonc` returns nothing.
- A local/wrangler-dev test shows state request does not run historical acceleration when env var absent.
- `npm test` and `npm run test:cloud` pass; add an env-isolation test if practical.

**Risks:** If the owner wants to keep the one-shot capability in prod config for future re-open, they must say so explicitly; do not silently keep it.

---

### P0-4 — Backup/restore, monitoring, and ops runbook

**Why:** The entire persistent world lives in one Durable Object SQLite database with no backup, no export, no monitoring, no error reporting, and no documented recovery. A bad deploy, accidental delete, DO corruption, or a bug in a migration loses the whole civilization permanently.

**Evidence:** `cloud/worker.js` uses `openDurableDatabase(ctx.storage)`; no R2/KV bindings in `wrangler.jsonc`; no backup scripts; no logging/metrics beyond `console.*`; `/api/health` returns only static booleans.

**What to change:**
1. **Backups.**
   - Add a Durable Object method or scheduled task that exports all tables (`meta`, `characters`, `resident_homes`, `resident_brains`, `events`, `users`, `guest_identities`, `sessions`, `firebase_identities`) as JSON (or SQLite-compatible rows) and stores gzipped snapshots in an R2 bucket binding (e.g. `BACKUP_BUCKET`) with keys like `world/YYYY-MM-DDTHH.json.gz`. Suggested cadence: daily + before any migration deploy; retain 14–30 days.
   - Use the existing `scheduled()` cron (`* * * * *`) to trigger a backup at a fixed UTC hour (e.g. 03:00) or add a separate cron. Ensure it cannot overlap and handles failures without breaking the main tick.
   - Provide a documented restore script/tool (Node script) that reads a snapshot and writes it into a fresh/local SQLite DB, with a dry-run mode. Test restore locally with a synthetic world and compare counts/clock/characters.
   - Document local SQLite backups (`sqlite3 data/world.db ".backup 'backup-$(date +%F).db'"` or file copy while stopped) and DO backup location.
   - Owner action: create R2 bucket and bind it; secrets/config documented; if owner does not approve R2, implement export-to-download behind a documented admin token or at least a manual `wrangler`-based export runbook — do not leave the gap silently.
2. **Monitoring/status.**
   - Extend `/api/health` with non-sensitive diagnostics: `version` (build/engine version), `worldPopulation`, `lastTickAt`/`gameMinutes` (optional), `storageOk`. Do not expose secrets or user data.
   - Add uptime monitoring (external free monitor or GitHub Actions scheduled check every 5–15 min that GETs `/api/health` and asserts `ok`, `devMode:false`, `guestMode:true`, expected engine header). It should alert the owner (email/webhook).
   - Add error visibility: Cloudflare Workers Logs / Logpush if available on plan, or a small structured error event; optionally Sentry Workers SDK if owner approves. Important: never log session cookies, emails, tokens, or full request bodies.
   - Add a simple ops panel or CLI script for the owner: population, game time, recent events, backup status, version, and a **kill switch** (e.g. read-only mode via env var that rejects mutations with 503) — optional but valuable for incidents.
3. **Runbook** in `docs/RUNBOOK.md`: deploy, rollback (Cloudflare version/deployments rollback), backup/restore, staging test, what to do if world is stuck, what to do if abuse/spam, secret rotation, emergency read-only mode.

**Acceptance criteria:**
- A backup file is produced by a local/Wrangler test and can be restored into a fresh DB; restore produces equal row counts and state digest.
- Health endpoint includes version and is covered by a test; scheduled workflow/monitor exists and its check command passes against production read-only.
- Runbook is complete enough that another operator can restore a backup without reading source code.
- No secrets appear in backups repo, logs, or docs.

---

### P0-5 — Security headers, origin checks, moderation, guest cleanup, hardening

**Why:** Public real-world launch broadens the threat model. Current API headers are decent but static assets have none; there is no CSP/HSTS; no name moderation for public player names; guest accounts can accumulate; legacy auth code remains; there are a few edge-case hardening gaps.

**Evidence:**
- Worker-served `/` headers show only Cloudflare + `cache-control`; no `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, CSP, HSTS, Permissions-Policy.
- API responses (`app-core.js` middleware) set nosniff, Referrer-Policy, X-Frame-Options; no CSP/HSTS/Permissions-Policy.
- `server/app-core.js` validates names only via regex `NAME_RE`; no profanity/reserved/impersonation checks.
- `createGuest()` creates a `users` row + `guest_identities` + session; abandoned guests (no character created, or after deletion) are never purged. No account expiry.
- `server/sketchfab.js`: download size check uses `content-length` header then `.arrayBuffer()` with post-hoc length check; no stream cap and no host allowlist on the download URL returned by Sketchfab. Low risk but tighten if kept.
- Guest creation limited to 12 per 15 min per IP; no global cap/CAPTCHA/Turnstile; single `express-rate-limit` memory store inside the DO.
- CSP compatibility: Vite build emits external module JS; CSS external; `index.html` uses inline `style="..."` attributes and a data-URI favicon at runtime in `main.js`; verify CSP in report-only/browser before enforcing strict style policy.

**What to change:**
1. **Security headers on static responses.** Either add `client/public/_headers` (Vite copies `client/public` to `dist`; confirm Workers Static Assets supports `_headers` in your setup) **or** wrap `env.ASSETS.fetch(request)` in `cloud/worker.js` and set headers on the response. Recommended headers:
   ```
   Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'self'; font-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'self'
   X-Content-Type-Options: nosniff
   X-Frame-Options: DENY
   Referrer-Policy: same-origin
   Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
   Strict-Transport-Security: max-age=31536000; includeSubDomains
   ```
   Add CSP/HSTS/Permissions-Policy to Express API middleware too (CSP on JSON isn't critical but harmless; HSTS only over HTTPS). Test that the app still loads with no CSP violations (browser E2E console check).
2. **Origin check for state-changing API requests.** Add middleware in `app-core.js` for non-GET (`POST`, `DELETE`, `PUT`, `PATCH`): if `Origin` header present, it must match the configured app origin(s) (`APP_URL`, `X-Virtual-World-Origin` from Worker, and optional `ALLOWED_ORIGINS`). Requests without `Origin` (curl/server-to-server/tests) continue to work, or explicitly allow when no `Sec-Fetch-Site` is present. Reject mismatches with `403 BAD_ORIGIN`. Keep SameSite=Lax cookie as second layer. Add tests.
3. **Name moderation.** Server-side validation in `validateNamePart`/character creation (and any name suggestion path that only affects client): reject reserved/impersonation strings (`admin`, `administrator`, `moderator`, `support`, `system`, `fali[z]`, `owner`, etc. case-insensitive) and a small profanity/slur blocklist; trim/normalize Unicode; prevent control characters (regex already restricts). Keep the blocklist in a server file, add tests. Do not log rejected names beyond an aggregate count. Also consider UI note "names are visible to everyone in the world".
4. **Guest lifecycle cleanup.**
   - In DO `tick()` (e.g. once per day) and on local server startup/timer: delete expired sessions; delete guest users with **no owned characters** created more than N days ago (e.g. 7 or 30 days, make env/config constant); delete orphaned `guest_identities`. Wrap in transaction; keep legacy (non-guest) accounts untouched.
   - Add tests with an in-memory DB seeding an orphan guest and an active guest.
   - Ensure deletion does not touch characters (owned characters are deleted only by explicit user deletion; if guest row exists with character it's not orphan).
5. **Rate-limits / abuse.** Consider Cloudflare Turnstile or simple proof-of-work/captcha on guest creation if abuse appears; at minimum keep 12/15min/IP and add a global per-day guest creation cap in the DO (env-configurable) with a clear error. Document in runbook.
6. **Sketchfab (optional):** if `SKETCHFAB_API_TOKEN` is not configured in production, endpoint returns `available:false` (fallback), verify; if keeping, add host allowlist for download URL (Sketchfab CDN hosts), stream/limit size while reading, and never expose token. Do not block launch work on this optional feature.
7. **Legacy auth fence.** Production Worker hardcodes `guestMode:true`; make sure no env/config path can accidentally enable legacy auth in production, and clearly comment the code as legacy/local-contract-only. Long-term decision (P2) on removing dead code.
8. **CORS:** keep same-origin only for API. If the public showcase needs to read public stats from the Worker API (P1-3), add a single read-only `GET /api/public-summary` with explicit CORS allowlist for `https://gamesiteonline.github.io` — do not open all `/api/*` with wildcard CORS.

**Acceptance criteria:**
- `curl -I` on `/` and `/assets/index-*.js` show the headers above (or documented equivalents), and CSP produces zero console errors in browser E2E (tested in CI/local).
- Origin mismatch on POST `/api/characters` returns 403; same-origin works; tests added.
- Reserved/profane names rejected with 400 and tests.
- Orphan guest cleanup runs and has tests; active guest and legacy users unaffected.
- All existing 23 tests still pass (update expectations if needed with justification).

**Risks:** CSP can break inline styles/`data:` images — test thoroughly (use `style-src 'unsafe-inline'` initially, tighten later). Cleanup must never delete a user with a living or dead owned character. Origin checks must not break same-origin fetch or the Pages→Worker proxy (`pages/_worker.js` must forward original `Origin` header; it does via `new Headers(request.headers)`; verify).

---

### P0-6 — Fix credits/attribution contradiction and legal pages

**Why:** Legal/licensing accuracy matters for public launch. Current docs contradict the committed assets.

**Evidence:**
- `CREDITS.md` line 4–6: "All bundled 3D assets are **original procedural geometry**... No third-party meshes, textures, or models are committed to this repository." Then lines 38–39 list two CC BY 4.0 Sketchfab founder walking models committed as `client/public/founder1.glb` and `founder2.glb`.
- `README.md` "3D view & performance" says "All built-in assets are **original procedural geometry**..."
- `client/public/credits.html` has both the procedural paragraph and the founder walking models section; verify it also lists the CC BY license URLs and "changes" note (already says "scaled and positioned for walking").
- Showcase repo/credits mention procedural and Kado Assets fountain; founder models are omitted in reader-facing summaries.

**What to change:**
1. Rewrite `CREDITS.md` "Built-in 3D assets" to distinguish:
   - original procedural geometry (terrain, trees, rocks, buildings, props, most residents, fountain);
   - bundled third-party models: `founder1.glb` ("Casual Man Character" by strielecki, CC BY 4.0, source URL https://sketchfab.com/models/05d9dd5bdddd4157bd46dc179781ee6e, modified: scaled/positioned for walking) and `founder2.glb` ("Animation_ Walking_ Woman ninga" by f49283656, CC BY 4.0, source URL, modified). Keep attribution exactly as required.
2. Fix `README.md` sentence and `client/public/credits.html` intro accordingly. Ensure `/credits.html` includes license URLs and modification notes, and is linked clearly.
3. Confirm no other third-party assets exist in git (`git ls-files` assets) and add a short "Asset license inventory" table to CREDITS.md.
4. Add privacy/terms pages or sections before public launch: what is stored (guest ID placeholder, hashed session token, character data, events), retention (including guest cleanup window), deletion instructions, cookies (only session cookie), contact for takedown/moderation. Link from UI footer ("Privacy", "Credits"). Keep it accurate to the guest-mode implementation.
5. Check license headers for dependencies (`package.json` MIT etc.) — CREDITS already lists most; add any missing (e.g., three.js addons, Vite) if appropriate.

**Acceptance criteria:**
- No statement in README/CREDITS/credits.html claims "no third-party meshes are committed" while founder GLBs remain.
- All third-party assets have author, source URL, license, license URL, modification note.
- Privacy page/section matches implementation.

---

## 6. P1 tasks (needed for a sustainable real-world product)

### P1-1 — Player onboarding and retention (owner decision required)

**Why:** Current product design makes the player's own character nearly inert:
- New character is born as a `newborn` at creation (`createPlayerCharacter` sets `birthTime = now`, `lifeStage: 'newborn'`).
- Age stages: adult at 18 game years. One game day = 6 real hours, one game year = 360 game days = 2,160 real hours = 90 real days. **18 game years = 1,620 real days ≈ 4.4 real years** to become an adult.
- Needs decay per game day (every 6 real hours): satiety −20, energy −16, social −10, stimulation −10; single activity clicks move them but sessions of 5–15 minutes show very little world change (NPC brain epochs = 15 game minutes = 3.75 real minutes).
- Guest ownership is cookie-only; clearing cookies/changing browser loses the character with no recovery (`README` documents this).
- Only 6 activities; no direct social interaction between player and NPCs, no player-authored routines.

**What to change (product decisions — get owner sign-off first; write decision in AGENT.md/README):**
1. **Starting age.** Options:
   - (A) Let players choose to enter as an adult settler (age 18–30, with a short arrival event and home assignment) while keeping NPC births/newborns as-is. This conflicts with the current `AGENT.md` line "A player-created character is born into the world, ages through life stages"; only do this after the owner updates that requirement. Recommended for retention.
   - (B) Keep newborn rule; add an optional one-time "grow up" fast-forward for own character to young adult (e.g. costs nothing, UI "Begin as grown"?) — still changes the spirit of the rule, needs owner sign-off.
   - (C) Keep strict rule but make early life meaningful: newborn/child can be cared for by NPC parents, players can choose activities, see growth milestones, and receive "life story" updates. Lower retention, no rule change.
2. **Immediate feedback for short sessions.** Without changing the 6h day rule permanently, make each visit rewarding:
   - Show a compact "what changed since your last visit" summary (newborns, deaths, new buildings, partner/family changes, your own age/needs countdown) using stored `last_seen`/event timestamps in local state or event query.
   - Show countdowns in real time ("adulthood in ~1,620 days") honestly to set expectations.
   - Consider optional temporary "visit boost" per session? Only if owner approves and it doesn't corrupt world clock; default no.
   - Add NPC↔NPC and NPC↔player visible interactions (nearby residents greet; relationships list; family tree view; clickable memories).
3. **Recovery/cross-device (optional but high value).** Keep no-email entry; add optional "protect this character with an email magic link" that attaches a verified email/login recovery to the same guest account (reusing mailer/Resend or SMTP if configured). Requires privacy policy update and tests. If owner declines, at least add a "Save your guest key" export/import code (signed token) for transferring browser ownership safely — must be designed carefully (one-time code, hashed at rest, rate-limited). Get owner approval on approach.
4. **Onboarding copy:** explain guest persistence, world clock, life stages, and what to do in the first session; add a small interactive tutorial/tour highlighting click-resident, activity buttons, events, memorial.

**Acceptance criteria:** Owner-approved decision recorded; new flow covered by tests (server + browser E2E); README/AGENT.md updated; no breaking change to existing characters/guest sessions.

---

### P1-2 — Split and lighten `/api/state`; cache public data; load test

**Why:** `/api/state` is 139 KB raw (15.2 KB gzip) at 100 residents and is polled every 12 s by every open client (`client/src/main.js` line ~1068). Payload includes all alive characters with brain memory, needs, homes, partners, positions, cemetery graves (grows forever), 50 events, full world/city/buildings. At 500 residents and long history this grows to hundreds of KB–MB per call; a single Durable Object is single-threaded and serializes the response per request.

**What to change:**
1. Add endpoints and update client:
   - `GET /api/public-state` (cacheable, no cookies needed): world clock/population/city summary/buildings/districts, plus alive characters **trimmed** to fields needed for rendering/selection (id, name parts, sex, ageYearsInt, lifeStage, activity/task/location/destination, isPlayer, home location); keep detailed brain/needs in `GET /api/characters/:id` or include on selection lazily.
   - `GET /api/me` (cookie-authenticated): `me` payload only (user, character, deceasedCharacter).
   - `GET /api/events?limit=50&before=...` for pagination; `GET /api/cemetery?limit=...` separate and paginated/compressed.
   - Optionally keep `/api/state` as compatibility aggregate returning the old shape (deprecated), so existing tests/clients don't break immediately.
2. Cache public state inside the DO for a short TTL (e.g. 1–2 s) or produce ETag/`If-None-Match` (304) to cut serialization; set `Cache-Control: no-store` on authenticated `/api/me`; consider `Cache-Control: public, max-age=5` only if no personal data and served via cache-safe path. Since data changes every epoch (225 s) for NPC brains but clock advances continuously, decide acceptable staleness and document.
3. Client polling: keep 12–20 s, use `document.hidden` guard (exists), stop polling/backoff on repeated failures, show a non-blocking "reconnecting" banner instead of silently stale UI, avoid full DOM re-render when data unchanged (diff hash), and don't re-render events accordion every tick if unchanged.
4. Load/performance test: script (Node or k6 autocannon) measuring local `/api/state` and new endpoints latency and payload at population 500 and cemetery with e.g. 2,000 graves. Add results to docs. Benchmark DO CPU per request and catch-up cost; consider lowering `MAX_CATCHUP_GAME_DAYS` or chunking catch-up (resumable) to avoid a huge offline gap blocking a single request beyond Worker CPU limits (e.g. first tick after long deployment outage). Document Cloudflare Workers CPU limits relevant to the chosen plan.
5. Optionally explore WebSocket/SSE push via Durable Objects WebSockets Hibernation API for live state; do not add complexity before measuring need.

**Acceptance criteria:** public-state response ≤ ~40–50 KB raw at 500 residents (or documented target), /api/me tiny; client works with split endpoints; tests updated; load test results recorded; no change to world determinism/persistence.

---

### P1-3 — Showcase live data & video refresh

**Why:** `gamesiteonline/virtual-world` is the public face. Its README/HTML static numbers already drift from live (says 28 homes/43 buildings; live 29/44). It also still says "direct, no-email guest-entry update is awaiting deployment; the live site may still display the previous registration flow" even though the Worker is now guest-mode (`guest-world-v6`).

**What to change (in the public `virtual-world` repo):**
1. Remove the "awaiting deployment" caveat once P0-2 confirms the live URL shows guest-mode UI.
2. Replace hardcoded snapshot with either:
   - a small script fetch from a new CORS-enabled read-only `GET /api/public-summary` (P0-5/P1-2) with static fallback values, updating resident count, districts, homes, farms, finished buildings, world date; or
   - a scheduled GitHub Action in showcase repo that updates the numbers/markdown/HTML from the public summary and commits if changed. Prefer live fetch + fallback.
3. Refresh `Virtual-World-Short.mp4` / `world-map.jpg` if they show outdated UI or stats; update `world-map.jpg` caption date.
4. Ensure the public README and page link to the canonical working live URL (once P0-2 decides it) and to the credits/privacy pages.
5. Keep the public repo's `index.html` static assets GitHub-Pages friendly (no build step required if possible).

**Acceptance criteria:** Showcase shows live-updated stats (or a clearly dated "snapshot") matching API within one deploy; no stale deployment caveat; all links resolve (verify with curl from normal network).

---

### P1-4 — Real-device performance, GLB compression, accessibility, error UX

**Why:** README admits all browser checks ran on SwiftShader software WebGL (~4.5 rAF/s at 100 residents on software). No real-GPU/mobile performance was measured. `founder2.glb` is 2.23 MB; no reduced-motion support; canvas has no keyboard interaction; polling errors are silent.

**What to change:**
1. **Measure:** run Lighthouse (perf/accessibility/best practices/SEO), browser DevTools performance on a mid-range laptop and an actual phone; record FPS at 100/300/500 residents, memory, load time; add an optional dev FPS overlay toggled by `?debug=fps` or hidden key, not production noise. Document budgets (e.g. ≥30 fps mobile mid-range at pop 100).
2. **Optimize assets:** compress founder GLBs with `@gltf-transform/cli` (e.g. `npx @gltf-transform/cli optimize client/public/founder1.glb /tmp/f1.glb --compress meshopt --texture-compress webp`; verify Three.js GLTFLoader + MeshoptDecoder wiring needed for meshopt; alternatively Draco) and check visual result/license note ("modified: compressed/scaled"). Target ≤ 300–500 KB each. Lazy-load stays. Check scene geometry/draw calls (instancing already used well; 5,200 instanced woodland cones exists — profile GPU).
3. **Accessibility:** add `prefers-reduced-motion` handling (disable auto-rotate/animation speeds when set), keyboard navigation (arrow keys to rotate/focus residents, Enter/Esc for modal, focus trap + return focus in modal), visible focus styles, proper labels/live regions for status updates, color contrast audit. Canvas interactions need keyboard equivalents and a resident list accessible via buttons (resolve/select resident dropdown exists — verify keyboard works). Run axe/Lighthouse accessibility and fix critical issues.
4. **Resilience/UX:** handle WebGL context loss (`webglcontextlost` → re-init or fall back to `townMap`); if `createWorldScene` fails it already falls back to `townMap`; show non-silent error/toast on failed polls and a "reconnecting" banner; show explicit "world offline / read-only" if health fails; test slow network/offline.
5. **Mobile:** verify touch controls (OrbitControls touch, drawers, viewport); test menu stacking; consider lower pixel ratio cap on small devices (currently max 2).

**Acceptance criteria:** Measured real-device numbers recorded in README; founder GLBs reduced (or justified); reduced-motion & keyboard flows manually + E2E verified; Lighthouse accessibility ≥ 90 (or documented plan); polling error state visible.

---

### P1-5 — Update docs to match reality; remove/fence dead code

**Why:** README misleads future agents/operators:
- "npm test # 8 tests" → now 23.
- "Hosting & deployment" says Cloudflare Workers cannot run the server unmodified and recommends Fly.io — outdated: the repo now implements a full Cloudflare Durable Objects deployment (`cloud/worker.js`, `wrangler.jsonc`, `pages/_worker.js`, `test:cloud`).
- `.env.example` and README say SMTP is required in production — false in guest mode (production Worker hardcodes `guestMode:true`; SMTP/Resend used only for legacy auth or future recovery).
- README API summary lists register/login/verify routes without noting they are legacy-only when `GUEST_MODE=false` and return 410 in guest mode; `/api/characters` docs say "requires verified session" but guest mode requires only unlocked world + creates guest session.
- "Known limitations" says simulation needs update on day boundaries/activity clicks — actually live mode has 15-game-minute brain epochs (`EPOCH = 15`); stale description.
- "Data/privacy" says sessions expire after 30 days — guest sessions are created with `GUEST_TTL_MS` = 365 days and slid/extended when near 30 days remaining; documented accurately.
- README/CREDITS asset claims (see P0-6).
- `AGENT.md` mentions Codespaces not for hosting, Cloudflare evaluation outdated vs implemented architecture; update to point at current architecture and guardrails (backup, secrets, guest mode).

**What to change:**
1. Rewrite README sections: overview/features, quick start, scripts, env vars (mark legacy vs used), architecture (Node local vs Cloudflare DO diagram), API reference, deployment (automated workflow, secrets, Pages/Worker topology, canonical URL), testing (actual count + cloud test + future E2E), limitations freshly reviewed.
2. Update `.env.example` comments: SMTP/Resend/Firebase legacy-only; add new envs (`WORLD_NAME`, backup/R2 vars, read-only/kill-switch if added).
3. Add `docs/RUNBOOK.md`, `docs/ARCHITECTURE.md` (short), `docs/DECISIONS.md` (why DO, guest mode, time rule, one-shot launch history).
4. Remove dead modules or mark clearly: `server/routine.js` and `server/construction.js` are only imported by their own tests (verify with `grep -rn`); their `elderly` lifeStage check in `routine.js` is dead because constants use `elder`. Either delete both + their tests or fold into active code with real usage. Do not leave duplicated simulation logic that could confuse future maintainers.

**Acceptance criteria:** README statements checked against code (quote tests counts after adding new tests); no "8 tests"/"Fly.io recommended"/"SMTP required in production"/"no third-party meshes" outdated claims remain; dead files removed with tests green.

---

## 7. P2 tasks (quality/maintenance)

### P2-1 — Browser E2E in CI, lint, full typecheck, coverage

- Add Playwright (or similar) E2E under `tests/e2e` and run in CI against local `wrangler dev --local` or `DEV_MODE=true node server/index.js` with a temp DB. Cover: locked world UI at 2 residents; dev mode advance-until-unlock; guest create (three-part name) → cookie persists across reload; activity click updates needs; NPC list/selection; dev advance to death → memorial → create new character; delete guest data; credits page loads; no console errors; security headers present. Use deterministic `WORLD_SEED` for tests.
- Add `npm run lint` (ESLint flat config or Biome) and fix issues; extend `typecheck` to `node --check` all `server/*.js`, `cloud/*.js`, `scripts/*.mjs`, `client/src/*.js` (consider `tsc --allowJs --checkJs` gradually or JSDoc types).
- Track coverage with `node --test --experimental-test-coverage` (or c8) and publish a baseline; add tests for uncovered P0 changes: origin check, moderation, guest cleanup, static headers, env isolation, restore script.
- CI: add `npm run lint`, full `typecheck`, E2E job, and `npm audit --omit=dev`; pin action SHAs if org policy requires.

### P2-2 — Cleanup/decomposition

- Remove unused legacy modules/functions or isolate under `legacy/` if kept for contract tests; make clear in code comments.
- Split `server/app-core.js` (~726 lines) into route modules (`auth.js`, `characters.js`, `dev.js`, middleware) if helpful; split `client/src/scene.js` (~2,000 lines) into `residents.js`, `world-geometry.js`, `animation.js` only with care (avoid risky rewrite before launch).
- Centralize config parsing (env → typed config object) so Worker/local differences are visible; add startup validation for required env combos (e.g., if `GUEST_MODE=false` require auth config).
- Add standard error codes/consistent JSON error shape (mostly done).

### P2-3 — Optional product/ops enhancements after launch

- Privacy-friendly analytics (Cloudflare Web Analytics or none) and an owner feedback/contact channel.
- Admin/moderation UI or CLI for names/abuse reports, read-only mode toggle, population/world stats.
- Optional email recovery / cross-device magic link (P1-1) once approved.
- Multi-language/accessibility improvements; seasonal events etc. only after core stability.
- Evaluate whether `/api/state` polling should become SSE/WebSocket with DO hibernation at scale.

---

## 8. Verification checklist / definition of done

Before declaring the P0 work complete, paste evidence (commands + output summaries, not secrets) into the PR description / handoff note:

```bash
npm ci
npm test                      # all pass; record count
npm run typecheck
npm run build                 # record asset sizes/hashes
npm run test:cloud            # 2 PASS
npm audit --omit=dev          # 0 vulnerabilities
npx wrangler deploy --dry-run --outdir /tmp/world-worker
```

Live read-only smoke (after owner-approved deploy):

```bash
BASE=https://felix-virtual.12345678demox.workers.dev   # or canonical domain after P0-2
curl -fsS "$BASE/api/health"
curl -fsS -o /dev/null -D - "$BASE/api/state" | head -30
curl -fsS -o /dev/null -D - "$BASE/" | grep -iE 'content-security|x-frame|x-content|strict-transport|referrer|permissions'
curl -fsS -o /dev/null -w '%{http_code}\n' "$BASE/api/dev/outbox"   # 404
```

Manual/browser checks:
- Advertised URL loads current build, guest creation works, no console errors/CSP violations.
- Static asset hash from live HTML matches `npm run build` at HEAD.
- GitHub Actions deploy job is green **and actually deployed** (logs show upload/deploy, not skipped); without secrets it fails clearly.
- Production world preserved: before/after deploy population, game clock continuous, existing characters unchanged (compare snapshot; remember normal time advances population/clock slightly).
- Backup produced + restore tested.
- Guardrails respected: no secrets committed (`git grep -nE 'AIza|sk-|ghp_|Bearer '` etc. clean), no force-push/history rewrite, no edits to FALIZ-WORLD.

---

## 9. Open questions for the owner (ask before implementing dependent tasks)

1. **Canonical URL/hosting:** Use `virtual-world-live.pages.dev`, a custom domain on the Worker, or Pages + Worker both deployed automatically? (Affects P0-2, P1-3, video/showcase links.)
2. **Cloudflare secrets:** Please add `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` as GitHub Actions secrets (and R2 bucket/binding if backups approved). Are you on Workers Free or Paid? (CPU limits matter for catch-up/backup.)
3. **Backups:** Approve R2 bucket for daily snapshots (free tier available), or prefer manual export?
4. **Player starting age / onboarding:** Keep strict newborn start, or allow starting as adult settler / youth? (Requires AGENT.md update; affects retention most.)
5. **Recovery:** Is optional email magic-link recovery allowed alongside no-email guest play, or keep cookie-only with export code?
6. **One-shot launch vars:** Confirm they can be removed from `wrangler.jsonc` now that live world is at 100 residents.
7. **Moderation:** Any reserved names/profanity policy or report channel the owner wants.
8. **Budget/services:** OK to add Sentry/Logpush/uptime monitor (free tiers?) or keep to Cloudflare native + GitHub scheduled checks.

---

## 10. Reference snippets & file map

### File map (VIRTUAL-WORD-2)

| Path | Role / likely changes |
| --- | --- |
| `cloud/worker.js` | DO class `LivingWorld`, Worker entry, version header, env-based world name, static headers, backups hooks |
| `server/durable-db.js` | DO SQLite adapter (`prepare/get/all/run/transactionSync`); check backup query helpers |
| `server/app-core.js` | Express app, middleware, auth/guest/characters/dev routes, security headers, origin check, name validation |
| `server/index.js` | Local Node bootstrap, env, timers, shutdown |
| `server/simulation.js` | WorldService, persistence, day stepping, growth; avoid risky changes |
| `server/brain.js`, `settlement.js`, `life.js`, `constants.js`, `rng.js`, `names.js` | Simulation core |
| `server/routine.js`, `server/construction.js` | Dead/legacy modules only referenced by their tests (P2-2) |
| `server/schema.js` | SQLite schema; additive migrations only |
| `wrangler.jsonc` | Worker config, assets binding, DO binding/migration, cron, vars (remove one-shot vars, add env/staging/R2 bindings) |
| `pages/_worker.js` | Pages proxy to Worker (retire or env-config; P0-2) |
| `scripts/build-pages.mjs` | Copies `_worker.js` to `dist` |
| `client/src/main.js` | UI, polling, guest form, actions, events; split state endpoints & error UX |
| `client/src/scene.js` | Three.js scene, instancing, founder GLB walkers, animation |
| `client/index.html`, `client/public/credits.html`, `client/src/style.css` | UI shell, credits, accessibility/responsive styles |
| `.github/workflows/cloudflare.yml` | CI: tests/build/cloud test/deploy (make deploy real, add smoke/E2E) |
| `CREDITS.md`, `README.md`, `AGENT.md`, `.env.example` | Docs/credits/legal to correct |
| `tests/*.test.js`, `tests/cloud.integration.mjs` | Test suite; add tests for new behavior |

### Example: Worker static security headers (P0-5)

```js
// cloud/worker.js — inside default.fetch, non-API branch
const SECURITY_HEADERS = {
  'Content-Security-Policy':
    "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'self'; font-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'self'",
  'X-Content-Type-Options': 'nosniff',
  'X-Frame-Options': 'DENY',
  'Referrer-Policy': 'same-origin',
  'Permissions-Policy': 'camera=(), microphone=(), geolocation=(), payment=()',
  'Strict-Transport-Security': 'max-age=31536000; includeSubDomains',
};
// ...
const res = await env.ASSETS.fetch(request);
const headers = new Headers(res.headers);
for (const [k, v] of Object.entries(SECURITY_HEADERS)) headers.set(k, v);
return new Response(res.body, { status: res.status, statusText: res.statusText, headers });
```

(Test the CSP with the real app before enforcing; check for inline script/style usage in build output. If `_headers` in `client/public/` is supported by the Workers assets setup, it can hold the same values so Pages also gets them.)

### Example: truthful deploy guard (P0-1)

```yaml
- name: Check deploy credentials
  if: github.ref == 'refs/heads/main'
  env:
    CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
  run: |
    if [ -z "$CLOUDFLARE_API_TOKEN" ] || [ -z "$CLOUDFLARE_ACCOUNT_ID" ]; then
      echo "::error::Missing CLOUDFLARE_API_TOKEN / CLOUDFLARE_ACCOUNT_ID repository secrets; refusing to report a green deploy."
      exit 1
    fi
```

### Reference: live snapshot used for regression comparisons

Save a read-only snapshot of `/api/state` before deploying and compare after:

```bash
curl -4 -sS https://felix-virtual.12345678demox.workers.dev/api/state -o /tmp/before.json
# after deploy
curl -4 -sS https://felix-virtual.12345678demox.workers.dev/api/state -o /tmp/after.json
node -e '
for (const f of ["before","after"]) {
  const s=JSON.parse(require("fs").readFileSync(`/tmp/${f}.json`,"utf8")).world;
  console.log(f, {population:s.population, gameMinutes:Math.floor(s.gameMinutes), homes:s.city.homes, farms:s.city.farms, buildings:s.city.buildings.length, unlocked:s.accessUnlocked});
}'
```

Expected: game clock moves forward continuously, population near 100 or higher only via normal simulation/player joins, no reset to 2 residents, no duplicate buildings.

---

## 11. Final note to the implementing agent

If you cannot complete a task (missing credentials, owner decision, no browser for E2E, Cloudflare plan limits), stop at the decision point, leave the repo in a clean tested state, and write a short handoff note listing what you changed, what you verified (commands + results), and what remains blocked. Never fake deployment or test results, never push without permission, and never touch the production world while testing.
