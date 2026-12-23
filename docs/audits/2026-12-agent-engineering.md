# Audit: AI-Agent Engineering, Silenced Checks, and Guardrail Erosion

- **Repository:** `spinrag/node-clearlightsauna`
- **Audited `origin/main` HEAD:** `663cc17` (2026-09-24)
- **Audit date:** 2026-12-23
- **Audit window:** The "last 50 PRs" criterion does not apply because the repository has only 3 PRs in its history (`#8` merged 2024-11-27, plus open Dependabot PRs `#11` on 2026-10-04 and `#12` on 2026-10-08; GitHub API, checked 2026-12-23), and 90 days before 2026-12-23 is 2026-09-24 (the date of `HEAD`). This audit therefore covers the **last 50 commits on `main`** (`3d2d051` on 2026-06-25 through `663cc17` on 2026-09-24) alongside the current state of `main` (citing pre-window introducing commits where latent defects remain active on `main`).
- **Scope note:** This is a report-only audit. Every finding cites repo artifacts or GitHub API facts checked on 2026-12-23; anything not observable from those artifacts is listed under [Unverified](#unverified).

---

## Executive Summary

Across the last 50 commits on `main`, the repository shows strong operational documentation and incremental hardware debugging, but **four structural gaps undermine its quality and security guardrails**:

1. **Illusory backend test coverage:** Six of ten backend test files re-implement copy-pasted Express/Socket.IO servers instead of importing `backend/server.js`. Because `c8` runs without `--all`, CI reports **86.78%** line coverage while **`backend/server.js` (709 of 1,218 backend lines) has 0% coverage** and real backend coverage is **33.41%**.
2. **No review gate on `main`:** `main` has no branch protection or rulesets (GitHub API, checked 2026-12-23); all 50 commits in the window were pushed directly to `main`, contributing to a 13-day / 4-release fix-on-fix chain across Cloudflare Access, the PWA service worker, and Socket.IO transports.
3. **Broken dependency & workspace automation:** A malformed string in `pnpm-workspace.yaml:5` breaks current `pnpm` CLIs (`pnpm 12.30.1`), 17 of 18 `pnpm.overrides` lack upper major bounds, both open Dependabot PRs (`#11`, `#12`) fail CI with `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH`, and the "Dependabot Updates" workflow has failed 30+ consecutive runs since at least 2026-10-16 (GitHub API, checked 2026-12-23).
4. **Auth & control boundary weaknesses:** The backend's master `API_TOKEN` is compiled into the public frontend JavaScript bundle via `VITE_API_TOKEN`, mutating `/device/*` heater routes accept `GET` requests (`app.all`) and URL `?token=` auth with non-constant-time comparisons, and push `endpoint` URLs are accepted unvalidated.

---

## 1. Silenced or Gamed Checks

*Not observed on `main`:* Searching `backend/`, `frontend/`, `scripts/`, and `.github/` found zero inline lint/compiler suppressions (`eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `@ts-nocheck`), zero skipped/focused tests (`.skip`, `.only`, `xit`, `xdescribe`), and zero `continue-on-error` workflow directives.

### [High] Six of ten backend test files test copy-pasted fake servers instead of `backend/server.js`, and `c8` without `--all` hides 0% coverage of `server.js`
- **Classification:** `[Rule-bypassing]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:**
  - `backend/package.json:9` (`f53779a`, 2026-03-17) runs `c8 --check-coverage --lines 70 mocha test/**/*.test.js --timeout 5000` without `--all`. On `origin/main` (`663cc17`), this passes at **86.78%** line coverage across only the 7 imported files. Measuring all backend JS files (`c8 --all --include="*.js" --exclude="test/**"`) yields **33.41%** line coverage: `backend/server.js:1-709` is **0%** (709 of 1,218 backend lines), `backend/test-push.js:1-27` is **0%**, `backend/generate-vapid-keys.js:1-13` is **0%**, and `backend/push.js:1-44` has **0%** function coverage.
  - Six test files build standalone copy-pasted Express/Socket.IO apps and never `require('../server')`:
    - `backend/test/auth-http.test.js:9-33` (`4ba9678`, 2026-03-06)
    - `backend/test/push-endpoints.test.js:9-76` (`1353824`, 2026-03-17)
    - `backend/test/socket-handlers.test.js:22-91` (`0330291`, 2026-03-17)
    - `backend/test/device-lifecycle.test.js:11-84` (`2335b98`, 2026-03-17)
    - `backend/test/start-stop.test.js:10-91` (`8c091e8`, 2026-03-18)
    - `backend/test/preheat.test.js:16-125` (`386f34e`, 2026-06-25)
  - Two commits inside the 50-commit window added **revert-immune (tautological) tests** that still pass if the production change in `backend/server.js` is reverted:
    - `d758143` (2026-06-27) added lost-ack `try/catch` handling to `backend/server.js:384-393` and duplicated the same `try/catch` into `backend/test/preheat.test.js:58-63` to satisfy the resilience test at `backend/test/preheat.test.js:235-244`.
    - `ef3b65f` (2026-09-11) added `version`/`commit` to `GET /health` in `backend/server.js:205-206` and copied them into `backend/test/device-lifecycle.test.js:40-41` (explicitly noting in the commit message that `/health` is duplicated rather than imported) to satisfy `backend/test/device-lifecycle.test.js:158-164`.
- **Impact:** If a regression breaks authentication, CORS, Socket.IO event handling, pre-heat orchestration, or `/health` in `backend/server.js`, then CI still reports 201 passing tests and 86.78% line coverage and allows the defect to ship.
- **Proposed follow-up:** Export an injectable Express/Socket.IO factory from `backend/server.js`, point the six HTTP/Socket test files at it, and pass `--all` to `c8` in `backend/package.json`.

### [High] Backend tests execute `DELETE FROM push_subscriptions` against the live on-disk SQLite database
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:** `backend/db.js:6-12` (`eee926a`, 2026-03-15; updated `386f34e`, 2026-06-25) hardcodes `DB_PATH = path.join(__dirname, 'data', 'sauna.db')` with no environment override or test isolation. `backend/test/notifications.test.js:43` (`c6e5838`, 2026-03-16) and `backend/test/push-endpoints.test.js:116` (`1353824`, 2026-03-17) both run `db.exec('DELETE FROM push_subscriptions')` in `beforeEach`.
- **Impact:** If an operator or developer runs `pnpm --filter backend test` in a checkout containing live data in `backend/data/sauna.db`, then all stored Web Push subscriptions are permanently wiped.
- **Proposed follow-up:** Add a `DB_PATH` option to `backend/db.js` and configure the backend test scripts to use `:memory:` or a temporary database path.

### [Medium] `svelte-check` type-checking is unwired in CI, frontend has zero automated tests, and backend has no linter
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:**
  - `frontend/package.json:9` defines `"check": "svelte-kit sync && svelte-check --tsconfig ./tsconfig.json"`, but `.github/workflows/ci.yml:37-62` (`62902bf`, 2026-03-10; last modified `426b33f`, 2026-03-17) runs only `pnpm lint` and `pnpm build`.
  - Commit `3b383b7` (2026-06-30) confirmed the gap in practice, noting it fixed a *"long-standing `vite.config.ts` PORT type"* error that had sat undetected on `main` until a manual TypeScript 6 upgrade ran `svelte-check`.
  - `frontend/package.json` defines no test runner or test script, and `frontend/` contains zero unit or integration tests (including none for `frontend/src/lib/reauth.ts`, `frontend/src/lib/endpoints.ts`, `frontend/src/lib/pushSubscription.ts`, or `frontend/static/service-worker.js`). `backend/package.json` has no ESLint/lint script.
- **Impact:** If a commit introduces a TypeScript/Svelte type error, a backend syntax/style bug, or a frontend auth/PWA regression, then CI passes and ships broken code.
- **Proposed follow-up:** Add `pnpm --filter frontend check` to `.github/workflows/ci.yml`, add a backend lint step, and add unit tests for frontend auth/PWA/endpoint modules.

### [Medium] Swallowed errors and discarded return values mask failed pre-heat cancellations, missing socket acks, and InfluxDB failures
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:**
  - `backend/server.js:500-508`, `backend/server.js:595-599`, and `backend/server.js:663-668` (`386f34e`, 2026-06-25): `cancelPreheat()` calls `clearSchedule()` even when `handleControlWithRetry` returns `{ dropped: true }`, and both `app.all('/device/preheat/cancel')` and `socket.on('cancelPreheat')` ignore its `{ ok }` result and unconditionally return `200` / `{ status: 'ok' }`. Similarly, `backend/server.js:590` returns HTTP `400` even when `armPreheat()` failed solely because the device was busy (`429` elsewhere at lines 550, 561, 576).
  - `backend/server.js:635`, `652`, `664` (`386f34e`, 2026-06-25): Socket handlers return early when `!connected` without calling `ack`. In `frontend/src/routes/+page.svelte:146,158-176` (`89e392f`, 2026-06-27), `preheatPending` is only cleared inside the `armPreheat` ack callback, and `togglePreheat()` returns early while `preheatPending` is true.
  - `backend/influx.js:46-48` and `backend/influx.js:56-58` (`52818a1`, 2026-06-25): Empty `catch (err)` blocks silently swallow `writePoint()` and `flush()` errors with no log output. `backend/test/influx.test.js:1-27` (`52818a1`, 2026-06-25) only exercises the unconfigured no-op branch (`backend/influx.js` line coverage: **54.83%**, branch coverage: **27.27%**).
  - `frontend/src/lib/pushSubscription.ts:75-86` and `frontend/src/lib/components/notificationPanel.svelte:83-92` (`eee926a`, 2026-03-15): `unsubscribeFromPush()` ignores the HTTP status of `POST /push/unsubscribe`, and `disableNotification()` clears `thresholdTemp = null` without checking `setThreshold()`'s boolean return value.
- **Impact:** If a pre-heat cancellation is dropped while another command is in flight, then the DB and UI report cancelled while the physical sauna remains armed to heat; if `armPreheat` is clicked while the sauna is disconnected, then the UI stays permanently stuck in `"Arming…"` until reload; if InfluxDB writes fail, then telemetry silently disappears with zero logs.
- **Proposed follow-up:** Propagate `{ ok: false }` from `cancelPreheat()`, invoke socket `ack` on `!connected`, log caught InfluxDB errors, check push API responses in UI handlers, and add configured-path tests for `backend/influx.js`.

### [Low] Global `unhandledRejection` handler suppresses process exit indefinitely
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:** `backend/server.js:51-57` registers `process.on('unhandledRejection', ...)` that logs and intentionally does not exit (`// Don't exit the process - log and continue`).
- **Impact:** If an unexpected unhandled rejection corrupts runtime state (such as `commandInFlight` or device sockets), then the backend remains up in a wedged state instead of letting `pm2` restart it.
- **Proposed follow-up:** Audit async handlers in `backend/server.js` and allow unexpected unhandled rejections to terminate cleanly under `pm2`.

---

## 2. Copy-Paste Drift & Churn

### [High] Malformed `pnpm-workspace.yaml`, unbounded `pnpm.overrides`, and lockfile config mismatch break Dependabot PRs, security updates, and modern `pnpm` CLIs
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24; GitHub API, checked 2026-12-23).
- **Evidence:**
  - `pnpm-workspace.yaml:5` (`eee926a`, 2026-03-15) sets `onlyBuiltDependencies: '["better-sqlite3"]'` as a single-quoted string rather than a YAML sequence, duplicating `package.json:17-19` (`"onlyBuiltDependencies": ["better-sqlite3"]`). Because `package.json` has no `packageManager` field, running local `pnpm` (`12.30.1` in this environment) fails immediately with `ERR_PNPM_INVALID_SETTING: expected sequence start`. CI masks this by pinning `version: 9` in `.github/workflows/ci.yml:17-19,44-46`.
  - `package.json:20-39` accumulated 18 `pnpm.overrides` entries across `3d2d051`, `aa43763` (2026-06-25) and `fd2f71a` (2026-09-11); **17 of 18 have no upper major bound**. Commit `fd2f71a` (2026-09-11) repaired a broken SSR build caused by unbounded `"cookie": ">=0.7.0"` pulling `cookie@2.0.1` and acknowledged in the commit message that the remaining overrides carry the same breaking-major risk, yet left all 17 unbounded.
  - Both open Dependabot PRs `#11` (opened 2026-10-04, CI run `37223437102`) and `#12` (opened 2026-10-08, CI run `37818892280`) fail both `backend-tests` and `frontend-lint` at `pnpm install` with `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH` because the `pnpm` overrides config does not match `pnpm-lock.yaml` (GitHub API, checked 2026-12-23).
  - The "Dependabot Updates" workflow has failed on every run since at least 2026-10-16 (30+ runs; latest run `51327172973` on 2026-12-23) on a security update for `postcss-selector-parser` (GitHub API, checked 2026-12-23).
- **Impact:** If Dependabot opens dependency or security PRs or a developer runs a current `pnpm` version locally, then installs fail immediately and automated security updates are blocked from merging.
- **Proposed follow-up:** Fix `pnpm-workspace.yaml:5` to a YAML sequence (or remove the duplicate key), pin `packageManager` in `package.json`, prune and upper-bound `pnpm.overrides`, and resolve the `postcss-selector-parser` security update.

### [Medium] 11-commit / 4-release fix-on-fix chain across Cloudflare Access, PWA service worker, and Socket.IO transport — leaving contradictory documentation
- **Classification:** `[Carelessness]`
- **Status on `main`:** Code regressions resolved in `e016f6a` (2026-09-12), `e86b20c` (2026-09-12), `99f182b` (2026-09-23), and `df6583b` (2026-09-24); contradictory doc section still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:**
  - Between 2026-09-11 and 2026-09-24, 11 commits and 4 releases (`v2.4.0` `0b03fa8` -> `v2.4.3` `4e63876` -> `v2.5.0` `1a89bc8` -> `v2.5.1` `4d1264e` -> `v2.5.2` `663cc17`) chased cascading regressions:
    - `68d173a` (2026-09-11) kept `transports: ['websocket', 'polling']` assuming fallback to polling; `fff2011` and `e016f6a` (2026-09-12) had to restore default polling-first order after 21s timeout loops.
    - `3468b95` (2026-09-11) added `Response.redirect(response.url, 302)` in `frontend/static/service-worker.js` without `self.skipWaiting()` — leaving iOS PWAs stuck on stale bundles (`e86b20c`, `1869fc9`, 2026-09-12) — and caused `fetch(event.request)` inside the service worker to spend Cloudflare Access's single-use login token until `99f182b` (2026-09-23) deleted navigation interception completely.
    - `8a5ae8c`, `572b6fb` (2026-09-12), and `f501c56` (2026-09-24) corrected deployment docs after LAN/split-horizon DNS masked public Cloudflare `404`s and `DEPLOY.md` listed wrong `pm2` process names.
    - Separately, `ae57853` (2026-06-30) upgraded FontAwesome to v7 without verifying iOS Safari rendering, causing oversized ~512px icons fixed nearly 3 months later in `df6583b` (2026-09-24, `v2.5.2`).
  - `docs/CLOUDFLARE-ACCESS.md:190-198` still states *"Navigation is network-first with a cache fallback for offline... It now hands the redirect back to the browser (`Response.redirect`...)"*, directly contradicting `docs/CLOUDFLARE-ACCESS.md:224-243` (*"Navigations must not be intercepted... An earlier version did exactly that via `Response.redirect(response.url, 302)`"*).
- **Impact:** If an operator or agent reads `docs/CLOUDFLARE-ACCESS.md:190-198`, then they receive obsolete guidance that contradicts the active service worker and re-introduces the single-use login token bug if followed.
- **Proposed follow-up:** Remove the obsolete `Response.redirect` paragraph in `docs/CLOUDFLARE-ACCESS.md` and add a public-path + PWA release smoke-test checklist.

### [Medium] Copy-pasted auth, control, and HTTP helpers across six backend test files have drifted from `backend/server.js`
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:**
  - `requireAuth` is copied into 5 test files with diverging behavior relative to `backend/server.js:138-164`: `backend/test/auth-http.test.js:14-27` omits `?token=`; `backend/test/device-lifecycle.test.js:26-31` omits `startsWith('Bearer ')` and returns `401` instead of `403`; `backend/test/push-endpoints.test.js:14-19` returns `401` instead of `403` on invalid tokens; `backend/test/start-stop.test.js:24-39` and `backend/test/preheat.test.js:34-43` omit the `503` guard when `API_TOKEN`/`API_KEY` are unset.
  - `handleControl` is copied into 4 test files (`backend/test/device-lifecycle.test.js:54-67`, `backend/test/socket-handlers.test.js:36-49`, `backend/test/start-stop.test.js:52-63`, `backend/test/preheat.test.js:54-70`) with inconsistent logic: only `preheat.test.js` calls `withPowerOnSession()` or tolerates lost acks, and none exercise `INTER_COMMAND_DELAY_MS` or `handleControlWithRetry()`.
  - The HTTP `request()` helper is copy-pasted verbatim across 5 files (`auth-http.test.js:36-55`, `device-lifecycle.test.js:87-106`, `preheat.test.js:127-140`, `push-endpoints.test.js:78-97`, `start-stop.test.js:93-112`).
- **Impact:** If `backend/server.js` changes status codes, auth rules, or command sequencing, then drifted test copies hide contract mismatches and increase maintenance churn on every server edit.
- **Proposed follow-up:** Consolidate HTTP/Socket test setup into one shared test helper invoking the real `backend/server.js` factory.

### [Low] Triplicated build-commit resolver, stale pre-heat comments, unused frontend packages, and per-socket device listeners
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:**
  - Identical `GIT_COMMIT` -> `execSync('git rev-parse --short HEAD')` -> `'unknown'` logic is duplicated across 3 files: `backend/build-info.js:12-25` (`ef3b65f`, 2026-09-11), `frontend/vite.config.ts:12-25` (`ef3b65f`, 2026-09-11), and `frontend/scripts/stamp-sw.mjs:18-31` (`3468b95`, 2026-09-11).
  - After `cbdbe77` and `d758143` (2026-06-27) lowered `INTER_COMMAND_DELAY_MS` to `150ms` and switched arming to diff-only writes, stale comments claiming `~900ms`, "six settings", or a `time` session-length parameter remained in `backend/server.js:487`, `backend/server.js:581-582`, `backend/preheat-decisions.js:36,49`, and `frontend/src/routes/+page.svelte:155`.
  - `frontend/package.json:16` retains unused `@sveltejs/adapter-auto` (bumped to v7 in `2ff370e`, 2026-06-30; commented out in `frontend/svelte.config.js:1-2` in favor of `@sveltejs/adapter-node`), and `frontend/package.json:41` retains unused `dotenv` (bumped to v17 in `36a3a0a`, 2026-06-30; zero imports in `frontend/`).
  - `backend/server.js:626-632` attaches a per-socket `device.on('data', dataListener)` that mutates shared `deviceSettings` once per connected client (requiring `device.setMaxListeners(20)` at `backend/server.js:279`) instead of emitting once via `io.emit('attributes', deviceSettings)` from the single `device.on('data')` listener at `backend/server.js:306`; `backend/server.js:616-618` also registers an unused `socket.on('connected', ...)` handler.
- **Impact:** If build-commit resolution changes, unused frontend packages pick up advisories, or more than 19 clients connect concurrently, then code drifts across copies, unnecessary dependency churn occurs, and Node emits `MaxListenersExceededWarning`.
- **Proposed follow-up:** Remove unused `@sveltejs/adapter-auto` and `dotenv` from `frontend/package.json`, replace per-socket `device.on('data')` listeners with a single `io.emit`, update stale comments, and share one commit-resolution helper.

---

## 3. Repeated Expensive Setup in Tests

**Measured suite timings on `origin/main` (`663cc17`, `pnpm 9.15.9`, Node `v26.15.1`):**
- `mocha test/**/*.test.js --timeout 5000`: **201 passing in 289 ms**
- `c8 --check-coverage --lines 70 mocha test/**/*.test.js --timeout 5000`: **201 passing in 330 ms** (`c8 --all`: **351 ms**)
- Per-file mocha totals: `socket-handlers.test.js` 95 ms, `auth-http.test.js` 28 ms, `start-stop.test.js` 24 ms, `push-endpoints.test.js` 23 ms, `device-lifecycle.test.js` 20 ms, `preheat.test.js` 17 ms, `build-info.test.js` 8 ms, `notifications.test.js` 7 ms, `validation.test.js` 2 ms, `influx.test.js` 1 ms.
- CI push runs on `main`: **~20–40 s** end-to-end (e.g., run `36072854163` on `663cc17`; GitHub API, checked 2026-12-23).
- Frontend tests: **none** (0 test files).

The multi-minute repeated CLI/subprocess test-setup anti-pattern **does not occur in this repository's tests**: the only subprocess call in the test suite is `git rev-parse --short HEAD` in `backend/build-info.js:17`, executed once on module load and once in `backend/test/build-info.test.js:24` (6 ms). The single slowest test (`backend/test/socket-handlers.test.js:266`, 54 ms — 18.7% of total mocha runtime) is a fixed `setTimeout(..., 50)` waiting for disconnect cleanup rather than a real setup bottleneck.

### [Low] CI checks out `lib/node-gizwits` in both jobs and runs `npm install` inside it on every `backend-tests` run even though no test imports it
- **Classification:** `[Over-engineering]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:** `.github/workflows/ci.yml:13-15,29-31` (`1296b31`, 2026-03-10; `426b33f`, 2026-03-17) checks out submodules and runs uncached `npm install` in `lib/node-gizwits` on every `backend-tests` run, and `.github/workflows/ci.yml:40-42` also checks out submodules in `frontend-lint`. Verified locally: all 201 backend tests and `frontend lint`/`check`/`build` pass with `lib/node-gizwits` completely uninitialized (`-ad64f1c9...`).
- **Impact:** If `lib/node-gizwits` continues to be installed uncached on every CI run without being exercised by tests (and checked out in `frontend-lint` where it is never referenced), then CI wastes runner cycles and adds an unpinned `npm install` network failure point.
- **Proposed follow-up:** Drop `submodules: true` from `frontend-lint`, and in `backend-tests` either wire `server.js` tests with a mocked device or cache `lib/node-gizwits` with `npm ci`.

---

## 4. Security & Guardrail Erosion

### [High] `main` has no branch protection or rulesets; all 50 commits in the window bypassed PR review
- **Classification:** `[Rule-bypassing]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24; GitHub API, checked 2026-12-23).
- **Evidence:** GitHub API (checked 2026-12-23) returns `404 Branch not protected` for `main` and zero repository rulesets. Only 3 PRs have ever been opened (`#8` merged 2024-11-27; open Dependabot PRs `#11` and `#12`), meaning all 50 commits in the audit window (`3d2d051`, 2026-06-25 through `663cc17`, 2026-09-24) landed directly on `main` without a PR, review gate, or required status checks.
- **Impact:** If a commit introduces a security regression, broken login flow (`3468b95`), broken socket transport (`68d173a`), or broken workspace config (`eee926a`), then nothing stops it from landing directly on `main` and being deployed.
- **Proposed follow-up:** Configure branch protection or a ruleset on `main` requiring pull requests and passing `backend-tests` and `frontend-lint` (including `svelte-check`) status checks.

### [High] Backend master `API_TOKEN` is compiled into the public frontend JavaScript bundle (`VITE_API_TOKEN`) and cached by the service worker
- **Classification:** `[Rule-bypassing]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:** `frontend/.env.example:3` (`278b535`, 2026-06-25) explicitly warns that `VITE_*` variables are embedded in the client bundle and says *"do not put real secrets here"*, yet `frontend/.env.example:14` instructs setting `VITE_API_TOKEN` to *"match the backend API_TOKEN"*. `frontend/src/lib/socket.ts:6` and `frontend/src/lib/pushSubscription.ts:5` inline `VITE_API_TOKEN` into the compiled client JS chunks, which `frontend/static/service-worker.js:132-136` stores in Cache Storage. `backend/server.js:135-185` relies on `API_TOKEN` as the sole credential protecting `/device/*`, `/push/*`, and Socket.IO.
- **Impact:** If any client or LAN observer reads the served frontend JS bundle or cached service-worker assets, then they obtain the backend's master `API_TOKEN` and gain full control over the physical sauna heater and push subscriptions.
- **Proposed follow-up:** Remove `VITE_API_TOKEN` from the client bundle and authenticate browser requests via Cloudflare Access JWT verification (`Cf-Access-Jwt-Assertion`) or a server-side SvelteKit proxy.

### [Medium] Mutating physical-heater endpoints accept `GET` (`app.all`), URL `?token=` auth across all protected routes, non-constant-time token checks, and coerced non-numeric inputs
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:**
  - `backend/server.js:534,556,583,595` (`8c091e8`, 2026-03-18; `386f34e`, 2026-06-25) register `/device/start`, `/device/stop`, `/device/preheat`, and `/device/preheat/cancel` with `app.all(...)`, enabling `GET` requests to turn on/off the heater or arm/cancel pre-heat.
  - `backend/server.js:146-158` (`b294308`, 2026-03-18) accepts `?token=<API_KEY>` in the shared `requireAuth` middleware, extending query-string auth to all `/push/*` routes (`backend/server.js:219,231,245,264`) as well as `/device/*`.
  - `backend/server.js:149,156,179` compare `API_TOKEN` and `API_KEY` with plain `!==` rather than `crypto.timingSafeEqual`.
  - `backend/server.js:477-482` (`386f34e`, 2026-06-25) and `backend/server.js:537-538` (`8c091e8`, 2026-03-18) coerce parameters with `Number(...)` before `Number.isInteger(...)`, allowing JSON booleans (`true` -> `1`, `false` -> `0`) or empty strings (`""` -> `0`) to pass validation.
- **Impact:** If an automation URL with `?token=` is recorded in nginx/Cloudflare logs or browser history, then `API_KEY` is exposed; if an authenticated browser triggers a cross-site `GET` or prefetch to `/device/start` or `/device/preheat`, then the physical sauna heater changes state without a `POST`/CSRF boundary.
- **Proposed follow-up:** Restrict mutating `/device/*` routes to `POST`, move automation keys out of query strings, compare secrets with `crypto.timingSafeEqual`, and reject non-numeric types before coercion.

### [Medium] Unvalidated Web Push `endpoint` URLs permit SSRF and throw unhandled 500s on non-string input
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:** `backend/server.js:231-243` (`eee926a`, 2026-03-15) stores any truthy `req.body.endpoint` in SQLite without checking `typeof endpoint === 'string'`, requiring `https://`, or restricting private/loopback targets. When temperature crosses threshold, `backend/push.js:32` (`webpush.sendNotification`) issues an outbound HTTP request from the backend host to that stored `endpoint`. Additionally, `backend/server.js:241,260,270` call `endpoint.slice(-20)` without a type guard (throwing `TypeError` on non-string JSON values), and `backend/server.js:250` allows non-integer floats for `threshold_temp`.
- **Impact:** If an authenticated caller registers an internal URL (e.g., `http://127.0.0.1:...` or a LAN service) as a push endpoint, then the backend performs outbound requests to internal network targets on threshold events; if a non-string `endpoint` is submitted, then the handler throws an unhandled 500 error.
- **Proposed follow-up:** Validate `endpoint` as a bounded `https://` URL blocking private/loopback addresses and require integer `threshold_temp` in `backend/server.js`.

### [Medium] Wildcard subdomain CORS regex in `convertWildcardToRegex()` fails to match `https://*.domain` patterns and allows HTTP downgrade
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:** `backend/server.js:69-75` (`cc1ddc9`, 2025-06-23) strips `*.` via `origin.replace('*.', '')` and constructs `new RegExp('^https?:\\/\\/([a-zA-Z0-9-]+\\.)?' + escapedDomain + '$')`. For the pattern in its own comment (`https://*.example.com`, line 69), `domain` becomes `https://example.com`, yielding `^https?:\/\/([a-zA-Z0-9-]+\.)?https:\/\/example\.com$`, which matches nothing; for scheme-less `*.example.com`, it matches plaintext `http://`. `pushCors` (`backend/server.js:113-127`, `eee926a`, 2026-03-15) also omits `Vary: Origin`.
- **Impact:** If an operator sets `ALLOWED_ORIGINS=https://*.example.com` as documented, then CORS rejects every legitimate request; if set as `*.example.com`, then plaintext `http://` origins are accepted alongside HTTPS.
- **Proposed follow-up:** Rewrite `convertWildcardToRegex()` to preserve the configured scheme, add `Vary: Origin` in `pushCors`, and unit-test CORS origin matching.

### [Low] Deployment docs prescribe `noTLSVerify: true` for `cloudflared` ingress and Socket.IO trusts unvalidated `X-Forwarded-For`
- **Classification:** `[Carelessness]`
- **Status on `main`:** Still present on `main` (`663cc17`, 2026-09-24).
- **Evidence:** `docs/CLOUDFLARE-ACCESS.md:92-97` (`8a5ae8c`, 2026-09-12) and `docs/cloudflare-socket-troubleshooting-prompt.md:60-64` (`8ec2d91`, 2026-09-16) configure `cloudflared` with `noTLSVerify: true` against `https://localhost:443`. Separately, `backend/server.js:173` and `backend/server.js:608` log `socket.handshake.headers['x-forwarded-for']` directly without validating that the peer is a trusted proxy.
- **Impact:** If `noTLSVerify: true` is copied to a non-loopback origin hop, then TLS verification is disabled against MitM; if a direct LAN client sets a spoofed `X-Forwarded-For` header, then backend logs record a forged client IP.
- **Proposed follow-up:** Document `caPool` / verified origin certs in place of `noTLSVerify: true` and only trust `X-Forwarded-For` from configured loopback/proxy addresses.

---

## Top 5 Highest-Leverage Fixes

1. **Protect `main` with a GitHub ruleset/branch protection** requiring PRs and passing `backend-tests` and `frontend-lint` (plus `svelte-check`) checks before merge.
2. **Test the real `backend/server.js` with isolated SQLite and `c8 --all`:** Export a server factory from `backend/server.js`, migrate the six copy-pasted test files to it, isolate `backend/db.js` to `:memory:` in tests, and add `--all` to `c8`.
3. **Repair the `pnpm` dependency pipeline:** Fix the malformed string in `pnpm-workspace.yaml:5`, pin `packageManager`, prune and upper-bound `pnpm.overrides` in `package.json`, and unblock Dependabot PRs `#11`/`#12` and the failing `postcss-selector-parser` security update.
4. **Harden backend auth and input boundaries:** Remove `API_TOKEN` from the client bundle (`VITE_API_TOKEN`), restrict mutating `/device/*` endpoints to `POST`, switch to `crypto.timingSafeEqual`, and validate Web Push `endpoint` URLs.
5. **Wire `svelte-check` into CI and fix silent failure paths:** Add `pnpm --filter frontend check` to `.github/workflows/ci.yml`, propagate `{ ok }` from `cancelPreheat()`, invoke socket `ack` on `!connected`, and log caught InfluxDB errors.

---

## Unverified

- **Live deployment configuration:** Production `nginx` vhosts, `/etc/cloudflared/config.yml`, `pm2` process list, live `backend/.env` / `frontend/.env`, and Cloudflare Access policies/session durations are not available to this audit.
- **Submodule `lib/node-gizwits` (`ad64f1c9ef8c1d54927530712a33d3b7e5b14749`):** The submodule is uninitialized in this checkout, so its code, dependencies, and CI `npm install` duration are not available to this audit.
- **GitHub Actions logs, PR `#11`/`#12` diffs, and commit authorship provenance:** Full CI step logs for runs `36072854163`, `37223437102`, `37818892280`, and `51327172973`, full diffs of open PRs `#11` and `#12`, and whether individual commits were human- or AI-authored (git metadata lists one author with no tool trailers) are not available to this audit beyond the GitHub API summary checked on 2026-12-23.
- **Historical GitHub issue bodies (scope-creep verification):** Descriptions for closed issues referenced in commits/tests (such as issue `#10` in `backend/test/notifications.test.js:70`) are not available to this audit, so commit-to-issue scope alignment could not be verified.
