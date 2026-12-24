# Audit: Stated Principles and Docs vs. Actual Code

- **Repository:** `spinrag/node-clearlightsauna`
- **Audited `origin/main` HEAD:** `5bb9687` (2026-12-23, PR `#17`)
- **Audit date:** 2026-12-23
- **Scope & applicability note:**
  - **No dedicated principles/ADR/roadmap docs:** This repository has no `AGENTS.md`, no `docs/adr/` directory, no `CONTRIBUTING.md` policy file, and no written roadmap document. Stated principles, architecture rules, security invariants, and operational contracts are therefore extracted from the repository's canonical docs (`README.md`, `DEPLOY.md`, `docs/CLOUDFLARE-ACCESS.md`, `docs/cloudflare-socket-troubleshooting-prompt.md`, `grafana/README.md`, `frontend/README.md`, `CHANGELOG.md`) and configuration/source invariants (`backend/.env.example`, `frontend/.env.example`, `package.json`, `pnpm-workspace.yaml`, `.github/workflows/ci.yml`, `scripts/changelog.mjs`).
  - **Minimal PR history in git:** Local git history (`145` commits: `143` non-merge, `2` merge) records only three PR references on `main`: merge commit `0dd7d71` (`Merge pull request #8`, 2024-11-27) and squash commits `63c1011` (`#16`, 2026-12-23) and `5bb9687` (`#17`, 2026-12-23). All other commits between `2024-11-27` and `2026-09-24` form a linear parent chain on `main`.
  - **Local-only verification boundary:** This audit has no GitHub API access and `lib/node-gizwits` (`ad64f1c`) is uninitialized in the checkout. Any GitHub-only state (branch protection, open PRs, CI run logs, issue bodies) or live deployment configuration is listed under [Unverified](#unverified) as not available to this audit.
  - **Report-only scope:** This PR adds only `docs/audits/2026-12-principles-drift.md` with no code, test, CI, or config changes.

---

## Executive Summary

Across `2,606` lines of non-test backend, frontend, and build-script source (`1,218` backend, `1,388` frontend/scripts) and `145` commits on `main`, the repository's recent operational docs (`DEPLOY.md`, `docs/CLOUDFLARE-ACCESS.md`) articulate clear, hard-won production invariants — **same-origin API routing, per-package `.env` separation, no real secrets in client bundles, hardware-safe single-command execution, automated SW cache stamping, and 70% backend coverage**. In practice, **four systemic drift patterns contradict those stated principles**:

1. **Unimportable monoliths undermine testing and layering:** `backend/server.js` (`709` lines, `58.2%` of backend JS) starts listeners and connects to hardware at module load (`backend/server.js:704`), forcing 6 of 10 backend test files to maintain copy-pasted fake servers while `c8` without `--all` reports `86.78%` line coverage instead of the real `33.41%` (`0%` on `backend/server.js`). On the frontend, `frontend/src/routes/+page.svelte` (`525` lines) mixes socket wiring, domain validation bounds, and pre-heat state machines with zero frontend tests and `svelte-check` unwired in CI.
2. **Direct security & secret contradictions:** `frontend/.env.example:3` explicitly warns *"do not put real secrets here"*, yet `frontend/.env.example:14` instructs embedding backend `API_TOKEN` into `VITE_API_TOKEN` (compiled into client JS and cached by the Service Worker). Meanwhile, mutating `/device/*` routes accept `GET` (`app.all`), `?token=` auth extends to `/push/*`, token comparisons use `!==`, `convertWildcardToRegex()` fails to match documented `https://*.example.com` origins, and push `endpoint` URLs are accepted unvalidated.
3. **Canonical docs contradict both code and themselves:** `README.md` contradicts itself on root `.env` (`README.md:58-61` vs. `:325`), prescribes `pm2 start "pnpm dev:backend"` (`:353`), ships a broken nginx symlink name (`:193` vs. `:303`), and documents the retired cross-origin architecture (`:83,:191-306,:333`). `docs/CLOUDFLARE-ACCESS.md:190-198` still prescribes `Response.redirect` navigation interception directly above its own warning (`:224-243`) explaining why that broke login. `grafana/README.md:83` and `grafana/sauna-dashboard.json:507` still describe removed `0.3 °F/min` and `median` rate logic, and `117` of `123` commit links in `CHANGELOG.md` point to non-existent SHAs.
4. **Incomplete disposal, silent failures, and broken `pnpm` compatibility:** Shutdown (`backend/server.js:686-693`) flushes InfluxDB (`writeApi.flush()`, not `close()`) and calls `process.exit(0)` without closing HTTP, Socket.IO, SQLite WAL, or timers; `backend/influx.js:46-58` swallows all errors silently; `backend/test/` runs `DELETE FROM push_subscriptions` against the live on-disk SQLite DB; `pnpm-workspace.yaml:5` fails under `pnpm 12.30.1` despite `engines.pnpm >= 9.0.0`; and `17` of `18` `pnpm.overrides` remain unbounded.

---

## Stated Principles Scorecard

| # | Stated Principle / Invariant | Stated Source (`file:line`, SHA, date) | Verdict | Actual Code / Evidence (`file:line`, SHA, date) |
|---|---|---|---|---|
| 1 | **Same-origin production API & socket routing** | `DEPLOY.md:62-68` (`68d173a`, 2026-09-11); `docs/CLOUDFLARE-ACCESS.md:28-36` (`68d173a`, 2026-09-11); `frontend/.env.example:5-12` (`68d173a`, 2026-09-11) | **PARTIAL** | Frontend `frontend/src/lib/endpoints.ts:10-21` and `frontend/vite.config.ts:41-52` default to same-origin, but `README.md:83,191-306,333` (`aa33b9a`, 2025-06-23; `278b535`, 2026-06-25) still prescribes cross-origin `sauna-api.example.com`, and `backend/public/index.html:69` (`58a7236`, 2026-03-10) hardcodes `fetch('/health')`, hitting frontend `/health` if reached under `/api/`. |
| 2 | **Per-package `.env` separation (no root `.env`)** | `DEPLOY.md:44-50` (`0a8d94a`, 2026-06-25); `README.md:58-61` (`278b535`, 2026-06-25) | **FAIL** | `README.md:325` (`aa33b9a`, 2025-06-23) tells production operators *"Create a production `.env` file in the root directory"*; `README.md:416` (`c6e5838`, 2026-03-16) and `backend/generate-vapid-keys.js:4,10` (`eee926a`, 2026-03-15) cite an unqualified `.env`. |
| 3 | **No real secrets in client-embedded `VITE_*` vars** | `frontend/.env.example:2-3` (`278b535`, 2026-06-25) | **FAIL** | `frontend/.env.example:14` (`278b535`, 2026-06-25) and `README.md:84` (`278b535`, 2026-06-25) set `VITE_API_TOKEN` to backend `API_TOKEN`; `frontend/src/lib/socket.ts:6` (`affdc95`, 2026-03-10) and `frontend/src/lib/pushSubscription.ts:5` (`eee926a`, 2026-03-15) inline it into client JS chunks cached by `frontend/static/service-worker.js:128-140` (`7a455cb`, 2026-03-10). |
| 4 | **Authenticated, validated device & push boundaries** | `backend/validation.js:1-75` (`99cc6e4`, 2026-03-06); `backend/server.js:138-188` (`4ba9678`, `f62ffbf`, 2026-03-06; `b294308`, 2026-03-18) | **FAIL** | `/device/start`, `/device/stop`, `/device/preheat`, `/device/preheat/cancel` accept `GET` via `app.all` (`backend/server.js:534,556,583,595`); `?token=` auth applies to `/push/*` (`:146-158,219-264`); `!==` token checks (`:149,156,179`); `Number()` coerces booleans/empty strings (`:477-482,537-545`); push `endpoint` is unvalidated (`:231-243`); `threshold_temp` allows floats (`:250`). |
| 5 | **Wildcard subdomain CORS & tight production origins** | `README.md:76,93-94` (`aa33b9a`, 2025-06-23); `backend/server.js:69,93-98` (`cc1ddc9`, 2025-06-23; `833a58e`, 2026-03-10) | **FAIL** | `convertWildcardToRegex('https://*.example.com')` (`backend/server.js:69-75`, `cc1ddc9`, 2025-06-23) builds `/^https?:\/\/([a-zA-Z0-9-]+\.)?https:\/\/example\.com$/`, matching nothing; `*.example.com` matches `http://`; `pushCors` (`:113-128`, `eee926a`, 2026-03-15) lacks `Vary: Origin` and still advertises `DELETE`. |
| 6 | **Hardware-safe single in-flight command & diff-only pacing** | `backend/server.js:347-402` (`f6616d9`, 2026-03-10; `d758143`, 2026-06-27); `backend/preheat-decisions.js:31-63` (`cbdbe77`, 2026-06-27) | **PARTIAL** | Drop-on-overlap and 150ms diff-only pacing work in `handleControl`, but `cancelPreheat()` (`backend/server.js:500-508`, `386f34e`, 2026-06-25) clears DB state even when dropped and callers ignore `{ ok }`; `!connected` socket handlers omit `ack` (`:635,652,664`), stranding `preheatPending`; 4 files retain stale `~900ms` / "six settings" comments. |
| 7 | **SW never intercepts navigations; auto-stamps & activates** | `docs/CLOUDFLARE-ACCESS.md:202-260` (`3468b95`, 2026-09-11; `e86b20c`, 2026-09-12; `99f182b`, 2026-09-23); `frontend/static/service-worker.js:5-125` | **PARTIAL** | Active SW implements `stamp-sw.mjs`, `skipWaiting()`, and early return on `mode === 'navigate'`, but `docs/CLOUDFLARE-ACCESS.md:190-198` (`3468b95`, 2026-09-11) still documents obsolete `Response.redirect` interception, and `frontend/static/service-worker.js:29,97` comments are stale. |
| 8 | **70% backend coverage & automated CI verification** | `backend/package.json:9` (`f53779a`, 2026-03-17); `.github/workflows/ci.yml:10-62` (`62902bf`, 2026-03-10); `frontend/package.json:9` (`cc81bad`, 2024-11-02) | **FAIL** | `c8` without `--all` reports `86.78%` while real coverage is `33.41%` and `backend/server.js` (`709` lines) is `0%`; 6 of 10 test files run copy-pasted fake servers; tests wipe `backend/data/sauna.db` (`backend/test/notifications.test.js:45`, `backend/test/push-endpoints.test.js:123`); `svelte-check` is unwired in CI; `0` frontend tests; no backend linter. |
| 9 | **Structured Winston logging & honest error surfacing** | `backend/server.js:17-57` (`7a9738b`, 2025-06-23; `cf0ea51`, 2025-12-04); `DEPLOY.md:100-124` (`a6764fc`, 2026-06-25) | **FAIL** | `backend/influx.js:46-48,56-58` (`52818a1`, 2026-06-25) swallows all write/flush errors with empty `catch` blocks; `backend/server.js:51-57` (`cf0ea51`, 2025-12-04) suppresses `unhandledRejection` exit; `backend/server.js:38-47` (`7a9738b`, 2025-06-23) writes unrotated `logs/*.log` unless `NODE_ENV=production`; `X-Forwarded-For` is trusted unvalidated (`:173,608`). |
| 10 | **Clean resource disposal & listener cleanup** | `backend/server.js:670-675,685-693` (`cf0ea51`, 2025-12-04; `52818a1`, 2026-06-25); `frontend/src/routes/+layout.svelte:52` (`e86b20c`, 2026-09-12) | **FAIL** | `SIGINT`/`SIGTERM` (`backend/server.js:686-693`) only runs `writeApi.flush()` (not `close()`) before `process.exit(0)` — never closing HTTP, Socket.IO, SQLite WAL, `preheatTimer`, or device; `frontend/src/routes/+layout.svelte:46-52` leaks `serviceWorker` `message` listener; `backend/server.js:626-632` registers N per-socket `device.on('data')` listeners. |
| 11 | **Workspace & package-manager compatibility (`pnpm >= 9`)** | `package.json:41-44` (`a1e1e29`, 2025-06-23); `DEPLOY.md:20,34-37` (`a6764fc`, 2026-06-25); `fd2f71a` (2026-09-11) | **FAIL** | `pnpm-workspace.yaml:5` (`eee926a`, 2026-03-15) sets `onlyBuiltDependencies: '["better-sqlite3"]'` as a string, failing on `pnpm 12.30.1` (`ERR_PNPM_INVALID_SETTING`); no `packageManager` field; `17` of `18` `pnpm.overrides` in `package.json:20-39` lack upper major bounds despite `fd2f71a` documenting the `cookie@2` SSR breakage. |
| 12 | **Pure decision modules separated from I/O & UI** | `backend/preheat-decisions.js:1-3` (`386f34e`, 2026-06-25); `backend/validation.js:1` (`99cc6e4`, 2026-03-06); `frontend/src/lib/endpoints.ts:1` (`68d173a`, 2026-09-11) | **PARTIAL** | Good extraction in `preheat-decisions.js`, `validation.js`, and `endpoints.ts`, but `backend/server.js` (`709` lines) and `frontend/src/routes/+page.svelte` (`525` lines) remain monoliths, build-commit resolution is triplicated (`backend/build-info.js`, `frontend/vite.config.ts`, `frontend/scripts/stamp-sw.mjs`), and `socket.ts`/`reauth.ts` hard-import `$app/environment`. |
| 13 | **Grafana & InfluxDB telemetry alignment** | `grafana/README.md:1-85` (`612a4d6`, 2026-06-25; `8c0891d`, 2026-07-01); `backend/.env.example:26-32` (`278b535`, 2026-06-25) | **PARTIAL** | InfluxDB logging and effective-rate Flux work for default measurement `sauna`, but `grafana/README.md:83` (`25c11a5`, 2026-06-25) cites a removed `0.3 °F/min` threshold, Panel 8 description (`grafana/sauna-dashboard.json:507`, `25c11a5`, 2026-06-25) still says *"median"*, and all 11 queries hardcode `r._measurement == "sauna"` ignoring `INFLUX_MEASUREMENT`. |
| 14 | **Signed releases & verifiable changelog provenance** | `scripts/changelog.mjs:10-15,72` (`201d555`, 2026-03-10; `487cfb9`, 2026-09-11); `CHANGELOG.md` | **PARTIAL** | Signing is default since `487cfb9`, but `scripts/changelog.mjs:10-15` usage text says `scripts/changelog.js` (missing `m`), `v2.3.0` is skipped, and `117` of `123` commit links in `CHANGELOG.md` (`v2.0.0`–`v2.5.0`) reference SHAs absent from `main`. |

---

## 1. Architecture & Layer Drift

### [High] `backend/server.js` is an unimportable 709-line monolith, forcing 6 of 10 test files to test copy-pasted fake servers and leaving `server.js` at 0% coverage
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - `backend/server.js:1-709` (`cc81bad`, 2024-11-02 through `ef3b65f`, 2026-09-11; `33` commits, `8` `fix` commits) accounts for `709` of `1,218` non-test backend lines (`58.2%`) and combines logging setup, CORS regex parsing, HTTP/Socket auth, Express routes, SQLite queries, gizwits device lifecycle, command pacing/retry, pre-heat watchdog orchestration, InfluxDB/notification wiring, Socket.IO handlers, and unconditional module-load startup (`startServer()` at `backend/server.js:704`, `cc81bad`, 2024-11-02).
  - Because `backend/server.js` exports nothing and executes `startServer()` on import, six test files construct standalone copy-pasted Express/Socket.IO servers instead of importing `server.js`: `backend/test/auth-http.test.js` (`4ba9678`, 2026-03-06), `backend/test/push-endpoints.test.js` (`1353824`, 2026-03-17), `backend/test/socket-handlers.test.js` (`0330291`, 2026-03-17), `backend/test/device-lifecycle.test.js` (`2335b98`, 2026-03-17), `backend/test/start-stop.test.js` (`8c091e8`, 2026-03-18), and `backend/test/preheat.test.js` (`386f34e`, 2026-06-25).
  - `backend/package.json:9` (`f53779a`, 2026-03-17) runs `c8` without `--all`, reporting `86.78%` line coverage across only the 7 imported files; running `c8 --all` measures `33.41%` overall and `0%` across `backend/server.js:1-709` (see [Measurement Log](#measurement-log)).
- **Impact:** If any regression breaks auth, CORS, route status codes, Socket.IO handling, or pre-heat orchestration in `backend/server.js`, then CI still passes 201 tests at `86.78%` coverage and ships the defect.
- **Proposed follow-up:** Extract an injectable app/server factory from `backend/server.js`, migrate the six fake-server tests to it, and enable `c8 --all`.

### [Medium] Competing `device.on('data')` listeners mutate shared `deviceSettings` inconsistently and scale listeners linearly per Socket.IO client
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - Top-level `device.on('data')` at `backend/server.js:306-337` (`d8b34e6`, 2025-06-23; updated `eee926a`, 2026-03-15; `52818a1`, 2026-06-25) replaces `deviceSettings = data` wholesale at `:324`.
  - Inside `io.on('connection')`, `backend/server.js:626-632` (`cf0ea51`, 2025-12-04) attaches a *second* per-socket `device.on('data', dataListener)` that shallow-merges `deviceSettings = { ...deviceSettings, ...status }` and calls `socket.emit('attributes', deviceSettings)` once per client, requiring a manual `device.setMaxListeners(20)` workaround at `backend/server.js:279` (`cf0ea51`, 2025-12-04).
- **Impact:** If a device frame carries partial attributes, then top-level replacement (`:324`) and per-socket merge (`:627`) compete on shared state; if more than 19 clients connect simultaneously, then Node emits `MaxListenersExceededWarning` and executes redundant object copies on every telemetry tick.
- **Proposed follow-up:** Emit `io.emit('attributes', deviceSettings)` once from the single top-level `device.on('data')` listener and remove per-socket `dataListener` registration.

### [Medium] `frontend/src/routes/+page.svelte` (525 lines) is a growing UI/domain monolith with duplicated validation rules and tight framework coupling in `$lib`
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - `frontend/src/routes/+page.svelte:1-525` (`cc81bad`, 2024-11-02 through `1869fc9`, 2026-09-12; `20` commits, `8` `fix` commits) accounts for `525` of `1,161` lines under `frontend/src/` (`45.2%`), combining Socket.IO lifecycle wiring (`:189-250`), link-state grace timer (`:58-68,229-241`), pre-heat editing/confirmation state machine (`:70-183`), and full page layout.
  - Hardware bounds (`MIN_TEMP = 60`, `MAX_TEMP = 180` at `:91-92`, `0–60` minutes at `:111`, `23:59` pre-heat max at `:118`, and `MIN_THRESHOLD = 80`/`MAX_THRESHOLD = 180` in `frontend/src/lib/components/notificationPanel.svelte:18-19`) are duplicated across frontend components and backend (`backend/validation.js:13-22`, `backend/server.js:250,479-482,540-545`) with no shared contract module.
  - `frontend/src/lib/socket.ts:2,21-31` (`68d173a`, 2026-09-11; `e016f6a`, 2026-09-12) and `frontend/src/lib/reauth.ts:10,41,57` (`68d173a`, 2026-09-11) directly import SvelteKit's virtual `$app/environment` and instantiate a module-level Socket.IO singleton, preventing pure headless unit testing without a SvelteKit bundler/mock harness.
- **Impact:** If hardware bounds or socket/pre-heat state transitions change, then frontend and backend rules drift independently and remain unverified because `frontend/` has zero automated tests.
- **Proposed follow-up:** Extract headless frontend state/validation helpers decoupled from `$app/environment` and add a frontend test runner covering `endpoints.ts`, `reauth.ts`, `socket.ts`, and pre-heat state transitions.

### [Medium] Competing transport, auth, CORS, and status-page patterns across backend routes
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - **Dual CORS setup:** Socket.IO uses `io` CORS (`backend/server.js:103-108`), while HTTP uses a separate hand-rolled `pushCors` middleware (`backend/server.js:113-128`, `eee926a`, 2026-03-15) applied *only* to `/push` (omitting `/device/*` and `/health`), omitting `Vary: Origin`, and still advertising `DELETE` in `Access-Control-Allow-Methods` (`:121`) even though `DELETE /push/subscribe` was removed in `1353824` (2026-03-17).
  - **Inconsistent HTTP verbs & status codes:** `/device/control` is `app.post` (`:566`), `/device/start`, `/device/stop`, `/device/preheat`, and `/device/preheat/cancel` are `app.all` (`:534,556,583,595`), and `app.all('/device/preheat')` returns `400` (`:590`, `386f34e`, 2026-06-25) even when `armPreheat()` failed because the device was busy (`429` on `/device/start`, `/device/stop`, `/device/control` at `:550,561,576`).
  - **Legacy status page broken under same-origin `/api/`:** `backend/server.js:131` (`cc81bad`, 2024-11-02) serves `backend/public/index.html` (`58a7236`, 2026-03-10), whose inline script hardcodes `fetch('/health')` (`backend/public/index.html:69`). When accessed through the documented same-origin nginx proxy (`https://sauna.example.com/api/`), `/health` resolves to the **SvelteKit frontend's** `/health` (`frontend/src/routes/health/+server.ts:8-15`), which omits `device`, rather than `/api/health`. The page also omits `version`, `commit`, and `logging`.
- **Impact:** If an operator opens the backend status page through the same-origin `/api/` proxy, then it polls frontend `/health` and displays `undefined` for `Device`; if automation callers handle `429` for device-busy retries, then `/device/preheat` misclassifies busy responses as `400` client errors.
- **Proposed follow-up:** Unify HTTP CORS and error-code mapping across `/device/*` and `/push/*`, and make `backend/public/index.html` use a relative `./health` fetch (or retire it).

### [Low] Triplicated build-commit resolution logic across backend, Vite config, and SW stamper
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:** Identical `GIT_COMMIT` -> `execSync('git rev-parse --short HEAD')` -> `'unknown'` functions are copy-pasted across `backend/build-info.js:12-25` (`ef3b65f`, 2026-09-11), `frontend/vite.config.ts:12-25` (`ef3b65f`, 2026-09-11), and `frontend/scripts/stamp-sw.mjs:18-31` (`3468b95`, 2026-09-11). Additionally, `frontend/src/app.d.ts:12` (`ef3b65f`, 2026-09-11) cites `vite.config.js` instead of `vite.config.ts`.
- **Impact:** If build-metadata resolution changes (e.g., dirty-tree indicator or CI SHA env vars), then three copies drift independently.
- **Proposed follow-up:** Consolidate commit resolution into one shared helper module imported by backend and frontend build scripts.

### [Low] Dead, unwired, and boilerplate files, dependencies, CSS plugins, and CI steps remain across the repo
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - **Unused frontend dependencies:** `frontend/package.json:16` (`2ff370e`, 2026-06-30) retains `@sveltejs/adapter-auto` (commented out in `frontend/svelte.config.js:1`), and `frontend/package.json:41` (`36a3a0a`, 2026-06-30) retains `dotenv` (`0` imports in `frontend/`). Both received major dependency bumps on 2026-06-30 despite being unused.
  - **Unused Tailwind plugins & competing styling:** `frontend/src/app.css:3-5` (`336101f`, 2025-06-23) loads `@tailwindcss/typography`, `@tailwindcss/forms`, and `@tailwindcss/container-queries` even though `frontend/src/` contains zero `prose`, `@container`, `<form>`, `<input>`, `<select>`, or `<textarea>` usages; meanwhile `frontend/src/lib/components/toggleButton.svelte:18-53` uses raw scoped CSS (`#007bff`/`#333`) while all other components use Tailwind utilities.
  - **Dead code & template leftovers:** `backend/server.js:616-618` (`203f6f6`, 2025-06-23) registers an unused `socket.on('connected', ...)` listener (never emitted by the frontend); `frontend/src/lib/index.ts:1` (`cc81bad`, 2024-11-02) is an empty template comment; `frontend/README.md:1-38` (`cc81bad`, 2024-11-02) is unmodified `sv create` boilerplate instructing `npm run dev`.
  - **Broken/redundant HTML icon paths:** `frontend/src/app.html:77` (`affdc95`, 2026-03-10) references `/ms-icon-144x144.png`, which does not exist at the static root (the asset is `frontend/static/icons/ms-icon-144x144.png`); `frontend/src/app.html:9-73` (`affdc95`, 2026-03-10) writes `href="/%sveltekit.assets%/icons/..."` (compiled to `"/" + assets + "/icons/..."` in `frontend/build/server/chunks/chunks/internal2.js-*.js`, producing a leading `/./icons/...` or `//icons/...` path) instead of `%sveltekit.assets%/icons/...` as on line 82.
  - **Unwired CI checks & unnecessary submodule installs:** `frontend/package.json:9` (`check` / `svelte-check`) is omitted from `.github/workflows/ci.yml:37-62` (`62902bf`, 2026-03-10); conversely, `.github/workflows/ci.yml:14,30,41` (`62902bf`, `1296b31`, 2026-03-10) checks out `lib/node-gizwits` in both jobs and runs uncached `npm install` inside it even though neither `frontend-lint` nor any backend test imports `lib/node-gizwits` (verified locally with submodule uninitialized).
- **Impact:** If unused packages and dead code stay wired into manifests and CI, then dependency upgrades incur avoidable churn and advisories, broken tile/icon paths return 404s, and CI spends runner time installing an unused submodule while skipping TypeScript/Svelte type-checking.
- **Proposed follow-up:** Remove unused frontend packages/plugins/boilerplate, fix `frontend/src/app.html` icon paths, wire `pnpm check` into CI, and drop unused submodule checkout/install steps until `server.js` tests require them.

---

## 2. Policy & Doc Violations

### [High] `frontend/.env.example` contradicts its own secret policy by embedding backend `API_TOKEN` into `VITE_API_TOKEN`
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - `frontend/.env.example:2-3` (`278b535`, 2026-06-25) explicitly states: *"VITE_* vars are embedded into the client bundle at build time (do not put real secrets here)."*
  - Eleven lines later, `frontend/.env.example:14` (`278b535`, 2026-06-25) and `README.md:84` (`278b535`, 2026-06-25) instruct operators to set `VITE_API_TOKEN` to *"Must match the backend API_TOKEN"*.
  - `frontend/src/lib/socket.ts:6` (`affdc95`, 2026-03-10) and `frontend/src/lib/pushSubscription.ts:5` (`eee926a`, 2026-03-15) inline `import.meta.env.VITE_API_TOKEN` directly into compiled client JS bundles, which `frontend/static/service-worker.js:128-140` (`7a455cb`, 2026-03-10) caches in Cache Storage.
- **Impact:** If any authenticated browser, LAN client, or reader of cached static JS bundles inspects the frontend assets, then they extract the backend's shared `API_TOKEN` and gain full HTTP/Socket.IO control over `/device/*` and `/push/*`.
- **Proposed follow-up:** Remove `VITE_API_TOKEN` from the client bundle and authenticate browser traffic via Cloudflare Access JWT verification or a SvelteKit server-side proxy.

### [High] Backend tests execute `DELETE FROM push_subscriptions` against the live on-disk SQLite database
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:** `backend/db.js:6-12` (`eee926a`, 2026-03-15) hardcodes `DB_PATH = path.join(DATA_DIR, 'sauna.db')` with no test/env override. Both `backend/test/notifications.test.js:45` (`c6e5838`, 2026-03-16) and `backend/test/push-endpoints.test.js:123` (`1353824`, 2026-03-17) execute `db.exec('DELETE FROM push_subscriptions')` in `beforeEach`.
- **Impact:** If an operator runs `pnpm --filter backend test` on a checkout that holds production subscriptions in `backend/data/sauna.db`, then all registered Web Push subscriptions are permanently deleted.
- **Proposed follow-up:** Support an injectable or env-configured `DB_PATH` in `backend/db.js` and default test runs to `:memory:`.

### [High] `pnpm-workspace.yaml:5` violates `engines.pnpm >= 9.0.0`, and 17 of 18 `pnpm.overrides` remain unbounded
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - `package.json:42-43` (`a1e1e29`, 2025-06-23) declares `"pnpm": ">=9.0.0"` with no `packageManager` pin, while `pnpm-workspace.yaml:5` (`eee926a`, 2026-03-15) sets `onlyBuiltDependencies: '["better-sqlite3"]'` as a single-quoted string duplicating `package.json:17-19`. Under local `pnpm 12.30.1`, every `pnpm` command exits non-zero with `ERR_PNPM_INVALID_SETTING: expected sequence start` (see [Measurement Log](#measurement-log)); CI avoids this only by pinning `version: 9` in `.github/workflows/ci.yml:17-19,44-46`.
  - `package.json:20-39` (`e64f151`, 2026-03-10; `3d2d051`, `aa43763`, 2026-06-25; `fd2f71a`, 2026-09-11) has `18` `pnpm.overrides`, of which `17` have no upper major bound even though commit `fd2f71a` (2026-09-11) explicitly documented how unbounded `"cookie": ">=0.7.0"` pulled `cookie@2.0.1` and broke the SSR build.
- **Impact:** If a developer or automation tool runs a current `pnpm` version (e.g., `12.x`), then all workspace commands fail immediately; if any of the 17 unbounded overridden packages releases a breaking major version, then dependency refreshes can break builds or runtime imports.
- **Proposed follow-up:** Fix `pnpm-workspace.yaml:5` to a YAML sequence (or remove the duplicate key), pin `packageManager`, and prune/upper-bound `pnpm.overrides` in `package.json`.

### [Medium] `README.md` contradicts itself, `DEPLOY.md`, and `docs/CLOUDFLARE-ACCESS.md` on `.env` location, PM2 command, nginx config, and same-origin routing
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - **Root `.env` contradiction:** `README.md:58-61` (`278b535`, 2026-06-25) and `DEPLOY.md:44-50` (`0a8d94a`, 2026-06-25) warn that *"a root `.env` is **not** used"* and is *"silently ignored"*, yet `README.md:325` (`aa33b9a`, 2025-06-23) instructs *"Create a production `.env` file in the root directory:"*. `README.md:416` (`c6e5838`, 2026-03-16) and `backend/generate-vapid-keys.js:4,10` (`eee926a`, 2026-03-15) also refer to an unqualified `.env` file.
  - **Dev watcher in production PM2:** `README.md:353` (`aa33b9a`, 2025-06-23) prescribes `pm2 start "pnpm dev:backend" --name sauna-backend`, which launches `nodemon` (`backend/package.json:6`), contradicting `DEPLOY.md:78` (`a6764fc`, 2026-06-25, *"The backend (`pnpm start`)"*).
  - **Broken nginx symlink & retired cross-origin topology:** `README.md:193` (`aa33b9a`, 2025-06-23) creates `/etc/nginx/sites-available/clearlight-sauna`, while `README.md:303` (`aa33b9a`, 2025-06-23) symlinks `/etc/nginx/sites-available/clearlight-controls`. `README.md:83,191-298,333` still prescribes cross-origin `VITE_SOCKET_HOST=http://localhost:3000` and separate `sauna-api.example.com` without `/api/` or `/socket.io/` blocks on `sauna.example.com`, contradicting `DEPLOY.md:62-68` and `docs/CLOUDFLARE-ACCESS.md:28-71` (`68d173a`, 2026-09-11).
  - **Incomplete variable & structure docs:** `README.md:88-98` omits `API_KEY` (even though `:75` sets it) and all `INFLUX_*` variables; `README.md:364-386` omits `backend/preheat-decisions.js`, `backend/influx.js`, `backend/build-info.js`, `DEPLOY.md`, `docs/`, `grafana/`, and `scripts/changelog.mjs`.
- **Impact:** If an operator sets up a fresh production host from `README.md`, then the backend ignores the root `.env` (rejecting all requests with `503`), runs `nodemon` in production, fails `nginx -t` on a broken symlink, and re-creates the dual-origin Cloudflare Access outage.
- **Proposed follow-up:** Reconcile `README.md` (and `backend/generate-vapid-keys.js`) with `DEPLOY.md` and `docs/CLOUDFLARE-ACCESS.md` as one consistent setup guide.

### [Medium] `docs/CLOUDFLARE-ACCESS.md` contradicts itself on Service Worker navigation handling, and `service-worker.js` carries stale comments
- **Status on `main`:** Code fixed in `99f182b` (2026-09-23); contradictory documentation and stale comments still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - `docs/CLOUDFLARE-ACCESS.md:190-198` (`3468b95`, 2026-09-11) states: *"Navigation is network-first with a cache fallback for offline... It now hands the redirect back to the browser (`Response.redirect`...) so the login can actually run."*
  - Twenty-six lines later, `docs/CLOUDFLARE-ACCESS.md:224-243` (`99f182b`, 2026-09-23) states: *"The fetch handler returns early for `event.request.mode === 'navigate'`, leaving navigations entirely to the browser... An earlier version did exactly that via `Response.redirect(response.url, 302)`"* (which spent Access's single-use login token).
  - `frontend/static/service-worker.js:29` (`e86b20c`, 2026-09-12) still reads `// Install: pre-cache the app shell` (even though `PRECACHE_URLS` at `:10` is `['/manifest.json']`), and `:97` (`7a455cb`, 2026-03-10) still reads `// Fetch: network-first for pages, cache-first for static assets` despite `:123` skipping navigations.
- **Impact:** If an engineer or agent follows `docs/CLOUDFLARE-ACCESS.md:190-198`, then they re-introduce navigation interception and `Response.redirect`, breaking Cloudflare Access logins.
- **Proposed follow-up:** Delete the obsolete `Response.redirect` paragraph in `docs/CLOUDFLARE-ACCESS.md` and update the two stale comments in `frontend/static/service-worker.js`.

### [Medium] `convertWildcardToRegex()` contradicts documented `https://*.example.com` CORS syntax and permissively matches `http://`
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:** `README.md:76,94` (`aa33b9a`, 2025-06-23) and `backend/server.js:69` (`cc1ddc9`, 2025-06-23) explicitly document `https://*.example.com`. However, `convertWildcardToRegex()` (`backend/server.js:69-75`) calls `origin.replace('*.', '')` and prepends `^https?:\/\/([a-zA-Z0-9-]+\.)?`, producing `/^https?:\/\/([a-zA-Z0-9-]+\.)?https:\/\/example\.com$/`, which returns `false` for `https://sauna.example.com`; conversely, a scheme-less `*.example.com` compiles to accept `http://sauna.example.com` (verified via Node; see [Measurement Log](#measurement-log)).
- **Impact:** If an operator configures `ALLOWED_ORIGINS=https://*.example.com` as documented, then every cross-origin Socket.IO and `/push/*` request is rejected; if configured as `*.example.com`, then cleartext `http://` origins are accepted alongside `https://`.
- **Proposed follow-up:** Fix `convertWildcardToRegex()` to parse and preserve the configured scheme and add unit tests for CORS origin matching.

### [Medium] Auth and input-validation gaps on mutating `/device/*` and `/push/*` routes weaken documented security boundaries
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - `backend/server.js:534,556,583,595` (`8c091e8`, 2026-03-18; `386f34e`, 2026-06-25) use `app.all`, allowing `GET` requests to power on/off the heater or arm/cancel pre-heat.
  - `backend/server.js:146-158` (`b294308`, 2026-03-18) accepts `?token=<API_KEY>` in shared `requireAuth`, extending URL-query auth to all `/push/*` routes (`:219-264`), and compares `API_TOKEN`/`API_KEY` with non-constant-time `!==` (`:149,156,179`).
  - `backend/server.js:477-482` (`386f34e`, 2026-06-25) and `:537-545` (`8c091e8`, 2026-03-18) coerce inputs via `Number(...)`, allowing JSON booleans/empty strings (`true` -> `1`, `false`/`""`/`null` -> `0`) to pass integer checks (`{ hours: true, minutes: "", temp: 120 }` in `armPreheat`; `time: true` in `/device/start`).
  - `backend/server.js:231-262` (`eee926a`, 2026-03-15) stores any truthy `endpoint` without checking `typeof endpoint === 'string'` or validating URL scheme/host (non-string numbers persist to SQLite and then throw unhandled `TypeError` at `endpoint.slice(-20)` on `:241,260,270`; arbitrary HTTPS URLs are passed to `webpush.sendNotification` at `backend/push.js:32` when a threshold triggers), and `:250` allows non-integer floats for `threshold_temp`.
- **Impact:** If a `?token=` automation URL is logged or prefetched, then `API_KEY` leaks and a `GET` request can change physical heater state; if an authenticated caller submits an arbitrary HTTPS `endpoint` with valid Web Push keys while VAPID is configured, then a threshold event causes the backend to send an outbound HTTPS `POST` to that target; if non-string `endpoint` values are submitted, then handlers throw unhandled 500s.
- **Proposed follow-up:** Restrict mutating `/device/*` endpoints to `POST`, scope automation keys off query strings, compare secrets with `crypto.timingSafeEqual`, reject non-numeric types before coercion, and validate push `endpoint` URLs and integer `threshold_temp`.

### [Medium] Incomplete shutdown disposal, silent error swallowing, and non-exiting `unhandledRejection` violate reliability and logging expectations
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - **Incomplete shutdown disposal:** `backend/server.js:686-693` (`52818a1`, 2026-06-25) handles `SIGINT`/`SIGTERM` by calling `closeInflux().finally(() => process.exit(0))`. `backend/influx.js:52-60` (`52818a1`, 2026-06-25) calls only `writeApi.flush()` (not `writeApi.close()`), and `server.js` never calls `server.close()`, `io.close()`, `db.close()` (SQLite WAL checkpoint), `clearTimeout(preheatTimer)`, or device disconnect.
  - **Leaked frontend listener:** `frontend/src/routes/+layout.svelte:46-52` (`7a455cb`, 2026-03-10; `e86b20c`, 2026-09-12) registers `navigator.serviceWorker.addEventListener('message', ...)` inside `onMount` without removing it in the cleanup callback (`return () => clearInterval(poll)` at `:52`).
  - **Silent failure paths:** `backend/influx.js:46-48,56-58` (`52818a1`, 2026-06-25) catches and discards all `writePoint()` and `flush()` errors with zero log output; `backend/server.js:500-508,595-599,663-668` (`386f34e`, 2026-06-25) clears the pre-heat schedule and returns `200`/`{ status: 'ok' }` even when `cancelPreheat()` is dropped; `backend/server.js:635,652,664` returns without calling `ack` when `!connected` (leaving `preheatPending = true` indefinitely in `frontend/src/routes/+page.svelte:146,165-176`); `frontend/src/lib/pushSubscription.ts:75-86` (`eee926a`, 2026-03-15) and `frontend/src/lib/components/notificationPanel.svelte:83-92` (`eee926a`, 2026-03-15) ignore HTTP failure on unsubscribe/disable.
  - **Unrotated file logs & crash suppression:** `backend/server.js:38-47` (`7a9738b`, 2025-06-23) writes unrotated `logs/error.log` and `logs/combined.log` whenever `NODE_ENV !== 'production'` (`backend/.env.example:6` defaults to `development`); `backend/server.js:51-57` (`cf0ea51`, 2025-12-04) catches `unhandledRejection` and keeps running indefinitely instead of exiting under `pm2`.
- **Impact:** If the backend restarts under `pm2`, then SQLite WAL checkpoints and in-flight HTTP/Socket connections terminate abruptly; if InfluxDB fails or a pre-heat cancel is dropped while busy, then failures are invisible while state diverges; if an unexpected rejection wedges `commandInFlight`, then the process never restarts cleanly.
- **Proposed follow-up:** Implement full `SIGINT`/`SIGTERM` resource teardown (including `writeApi.close()` and `db.close()`), log caught InfluxDB errors, propagate `cancelPreheat()`/`!connected` errors, remove `+layout.svelte`'s `message` listener on cleanup, and exit cleanly on unexpected rejections.

### [Low] `grafana/README.md` and `grafana/sauna-dashboard.json` contradict each other and `INFLUX_MEASUREMENT` configurability
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - `grafana/README.md:83` (`25c11a5`, 2026-06-25) tells operators *"The rate window (30d) and the 0.3 °F/min threshold are in the panel's Flux if you want to tune them"*, even though `8c0891d` (2026-07-01) replaced the threshold filter with `< 15.0` and `< 0.0 -> 0.0` clipping in `grafana/sauna-dashboard.json:562,651`.
  - Panel 8's embedded `description` at `grafana/sauna-dashboard.json:507` (`25c11a5`, 2026-06-25) still says *"÷ median heating rate (positive °F/min over the last 30d)"*, contradicting both `grafana/README.md:57-65` (*"deliberately not the median rate-while-rising"*) and its own Flux query (`|> mean()` at `:562`, `8c0891d`, 2026-07-01).
  - `backend/.env.example:31` (`278b535`, 2026-06-25) and `DEPLOY.md:72` (`a6764fc`, 2026-06-25) advertise configurable `INFLUX_MEASUREMENT`, but all 11 queries in `grafana/sauna-dashboard.json` hardcode `r._measurement == "sauna"` (e.g., `:132,:562,:651,:698`).
- **Impact:** If an operator changes `INFLUX_MEASUREMENT` from `sauna`, then the imported Grafana dashboard renders no data; if they tune the panel using `grafana/README.md:83` or Panel 8's tooltip, then the documented `0.3 °F/min` and `median` logic does not exist in the Flux query.
- **Proposed follow-up:** Update `grafana/README.md:83` and Panel 8's description to match the effective-mean Flux query and parameterize measurement name via a dashboard variable.

### [Low] Deployment docs prescribe `noTLSVerify: true`, Socket.IO trusts unvalidated `X-Forwarded-For`, and stale operational comments persist
- **Status on `main`:** Still present on `main` (`5bb9687`, 2026-12-23).
- **Evidence:**
  - `docs/CLOUDFLARE-ACCESS.md:92-97` (`8a5ae8c`, 2026-09-12) and `docs/cloudflare-socket-troubleshooting-prompt.md:60-64` (`8ec2d91`, 2026-09-16) configure `cloudflared` with `noTLSVerify: true`.
  - `backend/server.js:173` (`049b9d4`, 2026-03-15) and `:608` log `socket.handshake.headers['x-forwarded-for']` without verifying a trusted proxy peer.
  - Stale comments remain in `backend/server.js:487` (`cbdbe77`, 2026-06-27, *"~900ms"*), `backend/server.js:581-582` (`386f34e`, 2026-06-25, *"time = session length"* — removed in favor of fixed 60m), `backend/preheat-decisions.js:36,49` (`cbdbe77`, 2026-06-27, *"~900ms"*), `frontend/src/routes/+page.svelte:155` (`89e392f`, 2026-06-27, *"six settings... ~900ms"*), and `scripts/changelog.mjs:10-15` (`201d555`, 2026-03-10, `node scripts/changelog.js` instead of `.mjs`).
- **Impact:** If `noTLSVerify: true` is copied onto a non-loopback origin hop, then TLS certificate verification is disabled; if a LAN client spoofs `X-Forwarded-For`, then audit logs record a forged IP; if developers rely on stale pre-heat/script comments, then they run broken commands or misjudge timing.
- **Proposed follow-up:** Replace `noTLSVerify: true` guidance with origin cert/CA pinning, restrict `X-Forwarded-For` trust to loopback/proxy IPs, and clean up the stale comments.

### [Info] `117` of `123` commit links in `CHANGELOG.md` (`v2.0.0`–`v2.5.0`) reference non-existent SHAs, and `v2.3.0` is skipped
- **Status on `main`:** Historical release artifact observation on `5bb9687` (2026-12-23).
- **Evidence:** Verifying every `[sha](.../commit/...)` link in `CHANGELOG.md` via `git cat-file -e <sha>^{commit}` shows `0/6` missing in `v2.5.1`–`v2.5.2`, `117/117` missing across `v2.0.0`–`v2.5.0` (e.g., `b741f4f`, `900393b`, `b4d9626`, `5b12aa6`), and `git tag` jumps directly from `v2.2.0` to `v2.4.0` (`CHANGELOG.md:57` compares `v2.2.0...v2.4.0`). The historical operation that rewrote those SHAs is not available to this audit ([Unverified](#unverified)).
- **Impact:** If an operator clicks any pre-`v2.5.1` commit link in `CHANGELOG.md`, then the target SHA does not match any commit on `main`.
- **Proposed follow-up:** Leave historical tags intact or regenerate pre-`v2.5.1` changelog links if release traceability is needed.

---

## 3. North-Star Alignment

**Inferred north star (from `README.md`, `DEPLOY.md`, `docs/CLOUDFLARE-ACCESS.md`, and `CHANGELOG.md`):** A reliable, secure, zero-drama personal PWA and automation API for controlling a Clearlight sauna over LAN and Cloudflare Zero Trust, with accurate heat-up telemetry and low-friction deploys.

**Quantitative trajectory on `main` (`5bb9687`, `143` non-merge commits across `2024-11-02` to `2026-12-23`):**
- **Three burst windows account for `109` of `143` non-merge commits (`76.2%`):**
  1. `2026-03-06` to `2026-03-18` (`57` commits: `16` `fix`, `15` `feat`, `8` `release`, `8` `chore`, `6` `ci`, `2` `test`, `2` `refactor`) — built core security/validation/push/CI/automation capabilities (`v2.0.0`–`v2.2.0`), genuinely advancing the north star, **but** established the structural debt still hurting the repo today (`backend/server.js` monolith, 6 copy-pasted fake-server test files, `c8` without `--all`, live-DB test wiping, `pnpm-workspace.yaml:5` string bug, unbounded `pnpm.overrides`, `VITE_API_TOKEN` in client bundle).
  2. `2026-06-25` to `2026-07-01` (`25` commits: `7` `feat`, `7` `chore`, `5` `fix`, `4` `docs`, `2` `perf`) — delivered meaningful product features (working pre-heat with pure `preheat-decisions.js`, InfluxDB logging, Grafana dashboard, `DEPLOY.md`, split `.env.example`), paired with major toolchain upgrades (`typescript 6`, `vite 8`, `eslint 10`, `dotenv 17`, `FontAwesome 7`) that still upgraded unused frontend packages (`@sveltejs/adapter-auto`, `dotenv`) and left `svelte-check` unwired in CI.
  3. `2026-09-11` to `2026-09-24` (`27` commits: `9` `fix`, `7` `release`, `4` `docs`, `4` `chore`, `2` `feat`, `1` `build`) — only **2 `feat` commits** (`ef3b65f` `/health` build info, `1869fc9` status-bar build label) vs. **9 `fix` commits and 7 releases in 13 days** (`v2.4.0`–`v2.5.2`). While `68d173a` (same-origin Access) was a genuine architectural step forward, the subsequent 2 weeks were predominantly **symptom-chasing and fix-on-fix patches** (`3468b95` -> `e86b20c` -> `99f182b` on Service Worker; `68d173a` -> `e016f6a` on Socket.IO transport; `8a5ae8c` -> `572b6fb` on verification DNS; `fd2f71a` bounding only 1 of 18 overrides) caused directly by zero frontend/PWA tests, untested `backend/server.js`, and direct-to-`main` release bursts.
  4. `2026-12-23` (`2` commits: PR `#16` `63c1011`, PR `#17` `5bb9687`) — audit-only PRs beginning to surface and catalog this accumulated debt.

### [Medium] Recent development (September 2026 burst) spent most effort patching symptoms of untested monoliths and doc/config drift rather than paying down structural debt
- **Status on `main`:** Observed across `ef3b65f` (2026-09-11) through `663cc17` (2026-09-24), with no structural remediation landed yet on `5bb9687` (2026-12-23).
- **Evidence:** In the `2026-09-11`–`2026-09-24` window (`27` non-merge commits), `fix` + `release` + corrective `docs` commits account for `20/27` (`74.1%`) of all commits; every major defect in that cascade (SW navigation token consumption, missing `skipWaiting()`, `websocket`-first timeout loops, unbounded `cookie` override, stale `pm2` names) traced back to gaps already open since March 2026 (`0` frontend tests, `0%` `server.js` coverage, manual doc duplication across `README.md`/`DEPLOY.md`/`CLOUDFLARE-ACCESS.md`, unbounded overrides). Meanwhile, ceremony around version bumps and `CHANGELOG.md` (`7` releases in `13` days) produced `117` orphaned commit links (`v2.0.0`–`v2.5.0`) and skipped `v2.3.0`.
- **Impact:** If future feature work continues landing directly on top of untested monoliths and contradictory docs without fixing testability, `pnpm` config, and auth boundaries first, then each production deployment risks repeating multi-release hotfix cascades.
- **Proposed follow-up:** Pause new feature additions until the Safe Quick Wins (CI `svelte-check`, `pnpm-workspace.yaml` + overrides, isolated test DB, doc reconciliation) and `backend/server.js` factory extraction are completed.

---

## 4. Top 10 Ranked Fixes

### Safe Quick Wins (low-risk, non-breaking follow-up issues)

1. **Isolate backend test SQLite storage:** Add a `DB_PATH` override to `backend/db.js` and run backend tests against `:memory:` so tests never wipe `backend/data/sauna.db`.
2. **Repair `pnpm` workspace config & dependency overrides:** Fix `pnpm-workspace.yaml:5` (valid YAML sequence or remove duplicate), add `packageManager` in `package.json`, and prune/upper-bound the 17 unbounded `pnpm.overrides`.
3. **Wire `svelte-check` into CI and trim dead CI/frontend config:** Run `pnpm --filter frontend check` in `.github/workflows/ci.yml`, remove unused `@sveltejs/adapter-auto`, `dotenv`, unused Tailwind plugins, and dead `lib/node-gizwits` CI steps until tested.
4. **Reconcile contradictory canonical docs:** Fix `README.md` (remove root `.env`, fix `pm2 start`, fix nginx symlink and cross-origin drift), delete the obsolete `Response.redirect` paragraph in `docs/CLOUDFLARE-ACCESS.md:190-198`, update `grafana/README.md:83` + Panel 8 description, and clean up stale comments (`service-worker.js`, `scripts/changelog.mjs`, `generate-vapid-keys.js`, `preheat-decisions.js`, `server.js`).
5. **Fix broken CORS wildcard regex & `pushCors` headers:** Repair `convertWildcardToRegex()` in `backend/server.js:69-75` to preserve configured scheme, add `Vary: Origin`, drop unused `DELETE`, and add CORS unit tests.
6. **Close silent error & disposal gaps:** Log caught errors in `backend/influx.js`, call `writeApi.close()`, `db.close()`, `server.close()`, and `io.close()` on `SIGINT`/`SIGTERM`, propagate `cancelPreheat()`/`!connected` acks, remove `+layout.svelte`'s `serviceWorker` `message` listener on cleanup, and fix `frontend/src/app.html` icon paths.

### Major-Version Refactors (architectural / breaking-contract follow-up issues)

7. **Decompose `backend/server.js` into an injectable factory and eliminate fake-server tests:** Split routes, auth, CORS, device controller, and pre-heat orchestration out of `backend/server.js`, migrate all 6 fake-server test files to test the real app, replace per-socket `device.on('data')` listeners with one `io.emit`, and enable `c8 --all`.
8. **Remove `VITE_API_TOKEN` from the client bundle:** Replace client-embedded `API_TOKEN` with Cloudflare Access JWT verification (`Cf-Access-Jwt-Assertion`) or a SvelteKit server-side proxy so browser assets contain zero shared secrets.
9. **Harden HTTP auth & mutation contract (breaking for `GET` / `?token=` callers):** Restrict `/device/start`, `/device/stop`, `/device/preheat`, and `/device/preheat/cancel` to `POST`, move automation credentials out of URL query strings, adopt `crypto.timingSafeEqual`, reject non-numeric coercion, and strictly validate Web Push `endpoint` URLs and integer `threshold_temp`.
10. **Modularize frontend state & add automated frontend/PWA tests:** Extract headless connection/pre-heat/validation logic out of `frontend/src/routes/+page.svelte` and decouple `$lib/socket.ts` & `$lib/reauth.ts` from `$app/environment` so a frontend test suite can guard auth recovery, SW navigation rules, and UI state machines in CI.

---

## 5. Measurement Log

Local environment on `2026-12-23`: Node `v26.15.1`, system `pnpm 12.30.1`, `npx --yes pnpm@9` -> `pnpm 9.15.9`, `lib/node-gizwits` uninitialized (`-ad64f1c9ef8c1d54927530712a33d3b7e5b14749`).

| Measurement | Revision | Command | Result |
|---|---|---|---|
| System `pnpm 12` config parse | `5bb9687` | `pnpm --filter backend test` | `Error: ERR_PNPM_INVALID_SETTING ... pnpm-workspace.yaml: error: line 5 column 24: expected sequence start` |
| Workspace install (`pnpm 9`) | `5bb9687` | `npx --yes pnpm@9 install --frozen-lockfile` | `Done in 2.2s using pnpm v9.15.9` (exit 0) |
| Configured backend coverage | `5bb9687` | `npx --yes pnpm@9 --filter backend test:coverage` | `201 passing (308ms)` / `All files \| 86.78% lines` (`server.js` absent) |
| All-files backend coverage | `5bb9687` | `npx --yes pnpm@9 --filter backend exec c8 --all --include="*.js" --exclude="test/**" mocha "test/**/*.test.js" --timeout 5000` | `201 passing (301ms)` / `All files \| 33.41% lines` / `server.js \| 0% (1-709)` |
| Frontend lint | `5bb9687` | `npx --yes pnpm@9 --filter frontend lint` | `eslint . && prettier --check .` / `All matched files use Prettier code style!` (exit 0) |
| Frontend type-check | `5bb9687` | `npx --yes pnpm@9 --filter frontend check` | `svelte-check found 0 errors and 0 warnings` (exit 0) |
| Frontend build | `5bb9687` | `npx --yes pnpm@9 --filter frontend build` | `✓ built in 3.25s` / `stamp-sw: cache version 2.5.2-5bb9687` (exit 0) |
| CORS regex behavior | `5bb9687` | `node -e` reproducing `backend/server.js:63-75` | `https://*.example.com` -> `matches https://sauna.example.com? false`; `*.example.com` -> `matches http://sauna.example.com? true` |
| `CHANGELOG.md` SHA verification | `5bb9687` | `git cat-file -e <sha>^{commit}` across all `123` links | `6/6` valid in `v2.5.1`–`v2.5.2`; `117/117` missing across `v2.0.0`–`v2.5.0` |
| Source line counts | `5bb9687` | `wc -l backend/*.js frontend/src/...` | `2,606` total (`709` `backend/server.js`, `525` `frontend/src/routes/+page.svelte`) |

---

## 6. Unverified

- **GitHub repository state & PR metadata:** Because this audit has no GitHub API access, current GitHub branch protection / rulesets, open or closed PR numbers/dates/states not recorded in local git commit messages (including any Dependabot PRs or workflow runs), and closed issue descriptions (e.g., `#1`, `#6`, `#7`, `#10`) are not available to this audit.
- **Live deployment & Zero Trust configuration:** Production `nginx` vhosts, `/etc/cloudflared/config.yml`, live `pm2` process list, live `backend/.env` and `frontend/.env` values, whether built frontend assets are cached or reachable outside Cloudflare Access, and actual Grafana/InfluxDB instances are not available to this audit.
- **Submodule `lib/node-gizwits` (`ad64f1c9ef8c1d54927530712a33d3b7e5b14749`):** The submodule is uninitialized in this checkout, so its source code, dependencies, and device-driver disposal/error-handling behavior are not available to this audit.
- **Historical git rewrite provenance:** Why `117` commit links in `CHANGELOG.md` (`v2.0.0`–`v2.5.0`) reference SHAs absent from `main` and why `v2.3.0` was skipped is not available to this audit from local git objects alone.
