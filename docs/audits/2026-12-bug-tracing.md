# Audit: Bug Tracing, Reversals, and High-Churn Defect Clusters

- **Repository:** `spinrag/node-clearlightsauna`
- **Audited `origin/main` HEAD:** `63c1011` (2026-12-23, PR `#16`)
- **Audit date:** 2026-12-23
- **History analyzed:** Full 144-commit git history (`bd11a0c` on 2024-11-02 through `63c1011` on 2026-12-23: 142 non-merge commits, 2 merge commits `2d81cff` and `0dd7d71`, 16 release tags `v1.0.0`–`v2.5.2`).
- **Scope & applicability note:**
  - **Minimal PR history:** Only four GitHub PRs exist for this repository: `#8` (`Diverged main`, merged 2024-11-27 as `0dd7d71`), `#11` and `#12` (open Dependabot bumps), and `#16` (merged 2026-12-23 as `63c1011`, the earlier agent-engineering audit). Every production feature, hotfix, and behavioral reversal landed directly on `main` without a PR.
  - **Author / agent lane provenance:** Git metadata records a single author (`ChrisOgden` / `Christopher Ogden`) with zero `Co-Authored-By` or agent/model trailers. Whether individual commits were human- or AI-authored, and exact dates of any agent or model rollouts, are **not available to this audit** (listed in [Unverified](#unverified)). Commit messages shift into multi-paragraph operational rationales starting `2026-03-06` (`99cc6e4`), coinciding with CI introduction (`62902bf`, 2026-03-10) and automated release notes (`201d555`, 2026-03-10).
  - **No `git revert` commits:** Zero commits use `git revert`; instead, defects surface as same-day or follow-up **behavioral reversals** (e.g., `8252d3d` → `f6616d9`, `3a5cb4b` → `ad9353a`, `68d173a` → `e016f6a`, `3468b95` → `99f182b`) and multi-release patch cascades (`v2.1.0`–`v2.1.5` and `v2.4.0`–`v2.5.2`).
  - **Report-only scope:** This PR adds only `docs/audits/2026-12-bug-tracing.md` with no code, test, CI, or config changes. Every finding cites repo artifacts verified on `63c1011`; anything outside git history and the known PR list is recorded under [Unverified](#unverified).

---

## Executive Summary

Across 142 non-merge commits on `main`, **38 commits carry an explicit `fix` prefix**, and another **15 commits typed as `feat`, `perf`, `docs`, `chore`, `build`, or `ci` repair broken production, build, or operational behavior**. Tracing those defects to their introducing commits exposes four recurring structural patterns:

1. **Direct-to-`main` burst cascades produce the majority of defects:** Four short bursts (`2026-03-10`, `2026-03-15`–`18`, `2026-06-25`–`07-01`, and `2026-09-11`–`24`) account for **74.6% of all non-merge commits (106/142)**, **78.9% of all `fix` commits (30/38)**, and **all 15 post-v1.0 releases (`v2.0.0`–`v2.5.2`)**. Two feature pushes (`eee926a` Web Push on 2026-03-15 and `68d173a`/`3468b95` same-origin Access + SW on 2026-09-11) each triggered 3–7 follow-up releases within days.
2. **Untested monoliths concentrate churn:** `backend/server.js` (33 commits, 8 `fix`, +1,030/−321 lines; 0% backend coverage because tests run against copy-pasted fake servers), `frontend/src/routes/+page.svelte` (21 commits, 8 `fix`, +1,080/−550 lines; 0 frontend tests), and `frontend/static/service-worker.js` (9 commits, 5 `fix`) carry most runtime defects.
3. **Unverified platform and protocol assumptions drive reversals:** Repeat defects stem from assuming library/runtime semantics without exercising the real boundary—Socket.IO `transports: ['websocket', 'polling']` fallback (`68d173a` → `e016f6a`), Service Worker `Response.redirect` with single-use Cloudflare Access tokens (`3468b95` → `99f182b`), Express 5 ignoring `DELETE` bodies (`eee926a` → `1353824`), Gizwits hardware dropping back-to-back writes/acks (`cc81bad`/`386f34e` → `d758143`), and split-horizon DNS hiding a broken public tunnel (`8a5ae8c` → `572b6fb`).
4. **Residual defects from traced introducing commits remain active on `main` (`63c1011`):** Specifically, 17 of 18 `pnpm.overrides` in `package.json:20-39` remain unbounded after `cookie` broke the SSR build (`fd2f71a`), `pnpm-workspace.yaml:5` remains malformed (`eee926a`), `convertWildcardToRegex()` in `backend/server.js:69-75` still fails on `https://*.domain` (`cc1ddc9`), `docs/CLOUDFLARE-ACCESS.md:190-198` still contradicts `:224-243` (`3468b95` vs `99f182b`), `svelte-check` remains unwired in `.github/workflows/ci.yml:37-62`, and `cancelPreheat()` / `!connected` ack handling in `backend/server.js:500-508,651-668` still mask failures (`386f34e`).

---

## Defect Timeline Table

All production commits landed directly on `main` except PR `#8` (`0dd7d71`, 2024-11-27). Agent/tool lane provenance is unverified from git metadata (`ChrisOgden` on all code commits).

| Date | Bug/Fix PR | Introducing Commit/Date | Author/Lane | Root Cause | Pattern |
|---|---|---|---|---|---|
| 2024-11-05 | `6827490`, `e1c7fad`, `5e3f64d`, `67372d2` (direct to `main`; merged in PR `#8` `0dd7d71`) | `e6ca8d3` / `1ea48da` (2024-11-05) | ChrisOgden (direct; lane unverified) | Broken config (PWA viewport, status bar, theme colors) | Same-hour follow-up hotfixes + duplicated commits across `diverged-main` |
| 2024-11-27 | `9979eea` (direct to `main`) | `7769407` (2024-11-27) | ChrisOgden (direct; lane unverified) | Edge-case blindness (mobile text selection during press-and-hold) | Post-merge hotfix (8 min after PR `#8`) |
| 2024-11-27 | `343d2d8` (direct to `main`) | `cc81bad` (2024-11-02) | ChrisOgden (direct; lane unverified) | Hardware/protocol mismatch (`SET_HOUR` unsupported on sauna) | Incomplete fix introducing `>= 60` + `SET_HOUR: 0` regression |
| 2024-11-27 | `bd097b2` (direct to `main`) | `343d2d8` (2024-11-27) | ChrisOgden (direct; lane unverified) | Edge-case blindness (`SET_MINUTE >= 60` & `SET_HOUR: 0` emit) | Fix-on-fix (8 min after `343d2d8`) |
| 2025-06-23 | *(unfixed on `main`)* | `cc1ddc9` (2025-06-23) | ChrisOgden (direct; lane unverified) | Broken regex (`convertWildcardToRegex` fails `https://*.domain`) | Untested regex in monolith `backend/server.js` |
| 2025-12-04 | `cf0ea51` (direct to `main`) | `cc81bad` (2024-11-02) | ChrisOgden (direct; lane unverified) | Missing cleanup (leaked per-socket device listeners; non-`Error` rejections) | Latent 13-month leak; workaround added non-exiting `unhandledRejection` |
| 2026-03-10 | `e494e2f` (direct to `main`) | `cc81bad` (2024-11-02), `343d2d8` (2024-11-27), `99cc6e4` (2026-03-06) | ChrisOgden (direct; lane unverified) | Copy-paste/state drift & leftover debug (`PRE_TIME_FLAG \|\| true`, store vs local `SET_MINUTE`) | Latent 16-month prototype bugs cleared in hardening sprint |
| 2026-03-10 | `8252d3d` → reversed by `f6616d9` (direct to `main`) | `cc81bad` (2024-11-02) → `8252d3d` (2026-03-10) | ChrisOgden (direct; lane unverified) | Race/deadlock (rapid writes lock physical sauna; queuing worsened overlap) | Same-day behavioral reversal (2h 11m after `8252d3d`) |
| 2026-03-10 | `cf95b84` (direct to `main`) | `cc81bad` (2024-11-02) | ChrisOgden (direct; lane unverified) | Missing cleanup (unremoved `socket.on` listeners on destroy) | Latent 16-month frontend listener leak |
| 2026-03-10 | `1296b31` (direct to `main`) | `62902bf` (2026-03-10) | ChrisOgden (direct; lane unverified) | Broken config (CI ran `npm ci` in pnpm monorepo, skipped submodule deps) | Same-hour CI hotfix (25 min after `62902bf`) |
| 2026-03-10 | `1f9005d` (direct to `main`) | `a3699ac` (2026-03-10) | ChrisOgden (direct; lane unverified) | Missing cleanup & runtime contract (passive `touchstart`, mismatched handler ref) | Fix-on-fix regression (2h 05m after Svelte 5 migration `a3699ac`) |
| 2026-03-15 | *(unfixed on `main`)* | `eee926a` (2026-03-15) | ChrisOgden (direct; lane unverified) | Broken config (`pnpm-workspace.yaml:5` quoted string instead of YAML sequence) | Latent config bug masked by CI pinning `pnpm@9` |
| 2026-03-15 | `5b63a41` (`v2.1.1`, direct to `main`) | `7a455cb` (2026-03-10), `eee926a` (2026-03-15) | ChrisOgden (direct; lane unverified) | Broken config (manual `CACHE_VERSION` forgotten on deploy) | Post-release patch (3 min after `v2.1.0`) |
| 2026-03-15 | `4a1f7bb` (`v2.1.2`, direct to `main`) | `cc81bad` (2024-11-02), `eee926a` (2026-03-15) | ChrisOgden (direct; lane unverified) | Edge-case blindness (Socket.IO auto-connected during SvelteKit SSR) | Post-release patch (11 min after `v2.1.1`) |
| 2026-03-15 | `15975c1` (`v2.1.3`, direct to `main`) | `eee926a` (2026-03-15) | ChrisOgden (direct; lane unverified) | Schema/query logic error (bulk `rearmByHysteresis` re-armed eagerly) | Post-release patch (3 min after `v2.1.2`) |
| 2026-03-17 | `fe198b0` (`v2.2.0`, direct to `main`) | `cc81bad` (2024-11-02) | ChrisOgden (direct; lane unverified) | Hardware/API mismatch (`device.on('control')` dead echo; nonexistent `start/stop/reset`) | Latent 16-month dead code in monolith `backend/server.js` |
| 2026-03-17 | `1353824` (`v2.2.0`, direct to `main`) | `eee926a` (2026-03-15) | ChrisOgden (direct; lane unverified) | Framework contract mismatch (Express 5 ignores `DELETE` body on `/push/subscribe`) | Untested HTTP route in `backend/server.js` |
| 2026-03-17 | `ad9353a` → `426b33f` (direct to `main`) | `3a5cb4b` (2026-03-17), `62902bf` (2026-03-10) | ChrisOgden (direct; lane unverified) | Broken config (nonexistent `pnpm/action-setup@v4.1` tag; misattributed Node 20 warning) | Same-hour CI revert (11 min) + 5-commit trial-and-error burst |
| 2026-06-25 | `386f34e` → `cbdbe77` → `d758143` (direct to `main`) | `cc81bad` (2024-11-02) → `386f34e` (2026-06-25) | ChrisOgden (direct; lane unverified) | Hardware/protocol mismatch (flag-only pre-heat; back-to-back drops; batch abort on lost ack) | Multi-commit hardware calibration + residual ignored `cancelPreheat` return |
| 2026-06-25 | `0a8d94a`, `278b535` (direct to `main`) | `b1fc305` (2026-03-10) | ChrisOgden (direct; lane unverified) | Config/doc drift (root `.env.example` invited ignored root `.env`) | Operational footgun fixed via docs split |
| 2026-06-25 – 07-01 | `87c01c9`, `147c0e5`, `77dfed5`, `8c0891d` (direct to `main`) | `612a4d6` (2026-06-25), `25c11a5` (2026-06-25) | ChrisOgden (direct; lane unverified) | Schema/query logic error (Grafana boolean reduction; off/pre-heat/plateau samples skewed rate) | 4-commit iterative Flux query fix chain over 6 days |
| 2026-06-29 | `a1d4874` (direct to `main`, fixes `#10`) | `eee926a` (2026-03-15) | ChrisOgden (direct; lane unverified) | Edge-case blindness (power-off re-arm fired alert on still-hot off cabin) | Latent 3-month notification state-machine defect |
| 2026-06-30 | `3b383b7`, `2ff370e` (direct to `main`) | `cc81bad` (2024-11-02), `336101f` (2025-06-23), `eee926a` (2026-03-15) | ChrisOgden (direct; lane unverified) | Unwired CI check (`svelte-check` absent) & toolchain break (TS6 generics, Vite 8 + PostCSS) | Major dependency upgrade cluster surfacing 19-month-old type bug |
| 2026-09-11 | `68d173a`, `3468b95` (`v2.4.0`, direct to `main`) | `cc81bad` (2024-11-02), `7a455cb` (2026-03-10) | ChrisOgden (direct; lane unverified) | Architecture/config mismatch (split Access origins; hand-bumped SW cache; cached login redirects) | Big-bang production fix introducing 4 downstream regressions |
| 2026-09-11 | `487cfb9` (`v2.4.1`, direct to `main`) | `201d555` (2026-03-10) | ChrisOgden (direct; lane unverified) | Broken config (`scripts/changelog.mjs` left GPG signing opt-in) | Unsigned `v2.4.0` release discovered immediately after cut |
| 2026-09-11 | `fd2f71a` (`v2.4.2`, direct to `main`) | `e64f151` (2026-03-10) | ChrisOgden (direct; lane unverified) | Broken config (unbounded `pnpm.overrides` `"cookie": ">=0.7.0"` pulled `cookie@2.0.1`) | Latent 6-month build landmine; 17 sibling overrides remain unbounded |
| 2026-09-12 | `fff2011` (`v2.4.3`, direct to `main`) | `e81fe15` (2026-03-10), `cc81bad` (2024-11-02) | ChrisOgden (direct; lane unverified) | Edge-case blindness (two-boolean connect state + zeroed defaults showed false outage & `0°F`) | Surfaced during slow/failing Access reconnects |
| 2026-09-12 | `e016f6a` (`v2.4.3`, direct to `main`) | `68d173a` (2026-09-11; preceded by `eee926a` 2026-03-15) | ChrisOgden (direct; lane unverified) | Library contract mismatch (`['websocket', 'polling']` retries websocket every 21s, never falls back) | Follow-up reversal (10h 17m after `68d173a`) |
| 2026-09-12 | `e86b20c` (`v2.5.0`, direct to `main`) | `7a455cb` (2026-03-10), missed in `3468b95` (2026-09-11) | ChrisOgden (direct; lane unverified) | Missing lifecycle step (no `self.skipWaiting()` stranded installed iOS PWAs) | Post-release fix (10h 23m after `3468b95`) |
| 2026-09-12 | `8a5ae8c` → `572b6fb` (direct to `main`) | `68d173a` (2026-09-11) → `8a5ae8c` (2026-09-12) | ChrisOgden (direct; lane unverified) | Infra/verification gap (tunnel pointed at `:8099` bypassing nginx; plain `dig` hit split-horizon LAN DNS) | Verification command reintroduced the exact false-pass trap (fixed 68 min later) |
| 2026-09-23 | `99f182b` (`v2.5.1`, direct to `main`) | `3468b95` (2026-09-11), `7a455cb` (2026-03-10) | ChrisOgden (direct; lane unverified) | Auth/protocol mismatch (SW `fetch()` + `Response.redirect` spent single-use Access login token) | Full reversal of `3468b95`'s navigation handler; contradictory doc paragraph remains |
| 2026-09-24 | `f501c56` (`v2.5.2`, direct to `main`) | `a6764fc` (2026-06-25), `68d173a` (2026-09-11) | ChrisOgden (direct; lane unverified) | Copy-paste/doc drift (`clearlight-*` instead of live `sauna-*` `pm2` names) | Doc error copied across two runbooks |
| 2026-09-24 | `df6583b` (`v2.5.2`, direct to `main`) | `cc81bad` (2024-11-02) | ChrisOgden (direct; lane unverified) | Missing CSS dependency (`@fortawesome/fontawesome-svg-core` never installed; Safari rendered ~512px) | Latent 22-month cross-browser rendering bug |

---

## Chronological & Subsystem Cluster Findings

Findings are grouped chronologically by date window (newest cluster first) and ordered from most to least severe within each cluster.

## 1. 2026-09-11 to 2026-09-24 — Cloudflare Access, PWA Service Worker & Socket.IO Cascade (`v2.4.0`–`v2.5.2`)

**Window profile:** 27 non-merge commits, 9 `fix` commits, and **7 releases in 13 days** (`v2.4.0` through `v2.5.2`). **Subsystems:** Frontend PWA/Service Worker (`frontend/static/service-worker.js`, `frontend/src/routes/+layout.svelte`), Socket.IO client (`frontend/src/lib/socket.ts`), reverse-proxy/deploy docs (`docs/CLOUDFLARE-ACCESS.md`, `DEPLOY.md`), and root dependency overrides (`package.json`).

### [High] Service worker navigation interception spent Cloudflare Access's single-use login token and previously masked logins with stale cache
- **Status on `main`:** Code fixed in `99f182b` (`v2.5.1`, 2026-09-23); **contradictory documentation still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `7a455cb` (2026-03-10, initial navigation cache-fallback handler) → `3468b95` (2026-09-11, added `Response.redirect(response.url, 302)`) → reversed by `99f182b` (2026-09-23, removed navigation interception entirely). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Auth/protocol mismatch (`fetch(event.request)` inside the SW followed the Access redirect chain and consumed the single-use callback token before redirecting the browser to the spent URL).
- **Evidence:** `frontend/static/service-worker.js:10-18,109-125` (`99f182b`, 2026-09-23) now drops `'/'` from `PRECACHE_URLS`, marks `'/cdn-cgi/'` network-only, and returns early for `event.request.mode === 'navigate'`. However, `docs/CLOUDFLARE-ACCESS.md:190-198` (left over from `3468b95`, 2026-09-11) still claims navigation is network-first and uses `Response.redirect`, directly contradicting `docs/CLOUDFLARE-ACCESS.md:224-243` (`99f182b`).
- **Impact:** When active, if a user's Cloudflare Access session expired, then login failed with `"token has already been used"` and locked the user out; on `main` today, if an operator or agent follows `docs/CLOUDFLARE-ACCESS.md:190-198`, then they re-introduce the login-breaking navigation handler.
- **Proposed follow-up:** Remove the obsolete `Response.redirect` paragraph at `docs/CLOUDFLARE-ACCESS.md:190-198` and add a unit test asserting `service-worker.js` does not intercept `mode === 'navigate'`.

### [High] Unbounded `pnpm.overrides` (`cookie`) broke the SSR build, and 17 of 18 overrides remain unbounded on `main`
- **Status on `main`:** `cookie` fixed in `fd2f71a` (`v2.4.2`, 2026-09-11); **17 remaining unbounded overrides still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `e64f151` (2026-03-10, added `"cookie": ">=0.7.0"` plus 6 other unbounded overrides), expanded by `3d2d051` and `aa43763` (2026-06-25) → `cookie` bounded to `">=0.7.0 <1"` in `fd2f71a` (2026-09-11). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Broken dependency configuration (unbounded `>=` overrides outrank dependency caret ranges and silently pull breaking major releases during lockfile refreshes).
- **Evidence:** Commit `fd2f71a` (2026-09-11) documents that `"cookie": ">=0.7.0"` pulled `cookie@2.0.1` over `@sveltejs/kit`'s `^0.6.0` range, failing the SSR build with `MISSING_EXPORT`, and explicitly notes the remaining overrides carry the same risk. On `main`, `package.json:20-39` retains 18 `pnpm.overrides` entries of which 17 (`rollup`, `minimatch`, `serialize-javascript`, `qs`, `js-yaml`, `diff`, `socket.io-parser`, `ws`, `path-to-regexp`, `picomatch` ×2, `postcss`, `handlebars`, `flatted`, `brace-expansion` ×2, `yaml`) lack an upper major bound.
- **Impact:** If any of those 17 overridden packages publishes a breaking major release during a dependency refresh or Dependabot bump, then `pnpm install` resolves an incompatible major and breaks the build or runtime.
- **Proposed follow-up:** Audit, prune obsolete entries from, and add upper major bounds (`<next-major`) to every remaining entry in `package.json:20-39`.

### [High] Same-origin migration broke Cloudflare public traffic (404s) while split-horizon DNS and `/etc/hosts` masked the outage
- **Status on `main`:** Runbook and verification command fixed in `8a5ae8c` and `572b6fb` (2026-09-12); live tunnel ingress is external to git ([Unverified](#unverified)).
- **Introducing → Fixing:** `68d173a` (`v2.4.0`, 2026-09-11, moved API to same-origin `/api/` and `/socket.io/`) → `8a5ae8c` (2026-09-12 12:04, documented tunnel-to-nginx ingress and added verification `curl`) → `572b6fb` (2026-09-12 13:12, pinned `dig` to `@1.1.1.1`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Infrastructure/verification mismatch (the existing `cloudflared` tunnel bypassed nginx directly to `:8099`, returning SvelteKit 404s for `/api/` and `/socket.io/`, and `8a5ae8c`'s own verification command used plain `dig`, which resolved the LAN IP via split-horizon DNS and produced a false 200 pass).
- **Evidence:** `docs/CLOUDFLARE-ACCESS.md:74-127` (`8a5ae8c` and `572b6fb`, 2026-09-12) and `docs/cloudflare-socket-troubleshooting-prompt.md:1-64` (`8ec2d91`, 2026-09-16) record both the public-path 404 outage and the false pass from unpinned `dig`.
- **Impact:** If a deploy changes reverse-proxy routes and verification resolves against internal DNS or `/etc/hosts`, then every external Cloudflare user hits a dead UI (`404` on `/socket.io/` and `/api/`) while local verification reports `200 OK`.
- **Proposed follow-up:** Script the `@1.1.1.1`-pinned public-path health/socket probe as a post-deploy check in `scripts/` and reference it from `DEPLOY.md`.

### [High] Missing `self.skipWaiting()` and manual `CACHE_VERSION` stranded installed iOS PWAs on stale bundles
- **Status on `main`:** Fixed in `3468b95` (`v2.4.0`, 2026-09-11) and `e86b20c` (`v2.5.0`, 2026-09-12).
- **Introducing → Fixing:** `7a455cb` (2026-03-10, added service worker with manual `CACHE_VERSION = 'v1'` and no `skipWaiting()`) → partially fixed by `3468b95` (2026-09-11, added `frontend/scripts/stamp-sw.mjs` build stamping) → completed by `e86b20c` (2026-09-12, added `self.skipWaiting()` and `registration.waiting` detection) and `1869fc9` (2026-09-12, surfaced build version/commit in status bar). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Missing lifecycle step and manual release step (without byte changes the browser never installed a new SW; without `skipWaiting()` installed PWAs kept the new worker parked in `waiting` forever so `activate` never posted `SW_UPDATED`).
- **Evidence:** `frontend/static/service-worker.js:5,37-44`, `frontend/scripts/stamp-sw.mjs:1-44`, and `frontend/src/routes/+layout.svelte:25-37` (`3468b95` and `e86b20c`). As `e86b20c` documents, an iPhone stayed on the pre-`v2.4.3` bundle even after `v2.4.3` deployed, compounding three symptoms at once.
- **Impact:** If a service worker ships without byte-level build stamping or `skipWaiting()`, then installed iOS PWAs silently stay pinned to obsolete bundles across deploys with no update banner.
- **Proposed follow-up:** None for the SW lifecycle (resolved in `3468b95`/`e86b20c`); add a regression check verifying `stamp-sw.mjs` output and `skipWaiting()` in a frontend test suite.

### [Medium] `transports: ['websocket', 'polling']` caused 21-second connect timeout loops instead of falling back to polling
- **Status on `main`:** Fixed in `e016f6a` (`v2.4.3`, 2026-09-12).
- **Introducing → Fixing:** `eee926a` (2026-03-15, forced `transports: ['websocket']`) → `68d173a` (2026-09-11, changed to `transports: ['websocket', 'polling']` assuming fallback) → reversed by `e016f6a` (2026-09-12, removed `transports` option to restore polling-first default). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Library contract mismatch (Socket.IO retries the first listed transport indefinitely rather than stepping down to the second entry).
- **Evidence:** `frontend/src/lib/socket.ts:8-19` and `docs/CLOUDFLARE-ACCESS.md:164-184` (`e016f6a`, 2026-09-12) record measurements against a non-upgrading edge: `['websocket', 'polling']` failed with `connect_error: timeout` at 21s/42s/67s indefinitely, while default order connected in 27ms on polling (and 15ms upgrading to WebSocket when supported).
- **Impact:** If Socket.IO lists `websocket` first behind an edge or proxy that blocks upgrades, then clients loop on 21-second timeouts and never connect.
- **Proposed follow-up:** None — resolved in `e016f6a`; guard default transport config in a frontend unit test for `socket.ts`.

### [Medium] Two-boolean connection state and zeroed defaults reported false backend outages and `0°F` on first paint
- **Status on `main`:** Fixed in `fff2011` (`v2.4.3`, 2026-09-12).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, zeroed `CURRENT_TEMP`/`SET_TEMP` defaults) and `e81fe15` (2026-03-10, `serverConnected = false` initial boolean) → `fff2011` (2026-09-12, tri-state `link: 'connecting' | 'online' | 'offline'` with 6s grace timer and `statusReceived` guard). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Edge-case blindness (initial loading state conflated with failure state, and backend emits empty `{}` `attributes` while the sauna is offline).
- **Evidence:** `frontend/src/routes/+page.svelte:55-68,207-214,452-478` (`fff2011`, 2026-09-12).
- **Impact:** If first paint occurred before the socket handshake completed or while the sauna was offline, then the UI falsely displayed `"Cannot reach backend — controls unavailable"` and `"0°F"`.
- **Proposed follow-up:** None — resolved in `fff2011`.

### [Medium] Unsized FontAwesome SVGs rendered near 512px on Safari/iOS due to missing `@fortawesome/fontawesome-svg-core` CSS
- **Status on `main`:** Fixed in `df6583b` (`v2.5.2`, 2026-09-24).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, introduced `@fortawesome/svelte-fontawesome` without installing `@fortawesome/fontawesome-svg-core` styles) → `df6583b` (2026-09-24, added `.svg-inline--fa` rules in `frontend/src/app.css`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Missing runtime styling dependency (SVGs emitted `<svg class="svg-inline--fa" viewBox="0 0 512 512">` with no width/height; Chrome/Firefox fell back reasonably while Safari rendered near 512px).
- **Evidence:** `frontend/src/app.css:15-35` (`df6583b`, 2026-09-24) and `frontend/src/routes/+page.svelte:8` (`cc81bad`, 2024-11-02).
- **Impact:** If users opened the app on iOS/Safari, then button icons overflowed at near-512px scale and broke layout usability.
- **Proposed follow-up:** None — resolved in `df6583b`.

### [Low] Deploy runbook listed nonexistent `pm2` process names (`clearlight-*` instead of `sauna-*`)
- **Status on `main`:** Fixed in `f501c56` (`v2.5.2`, 2026-09-24).
- **Introducing → Fixing:** `a6764fc` (2026-06-25, added `DEPLOY.md` with `clearlight-backend`/`clearlight-frontend`) and `68d173a` (2026-09-11, copied `clearlight-frontend` into `docs/CLOUDFLARE-ACCESS.md`) → `f501c56` (2026-09-24, corrected to `sauna-backend`/`sauna-frontend` and warned against `pm2 restart all`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Copy-paste/doc drift (assumed names from Winston's `service: 'clearlight-backend'` label at `backend/server.js:24` rather than verifying `pm2 list`).
- **Evidence:** `DEPLOY.md:84-94` and `docs/CLOUDFLARE-ACCESS.md:144` (`f501c56`, 2026-09-24).
- **Impact:** If an operator ran the documented restart command verbatim, then `pm2` errored out—and if they fell back to `pm2 restart all`, then unrelated pool-control services on the same host would bounce.
- **Proposed follow-up:** None — resolved in `f501c56`.

### [Low] Release script produced unsigned release commits by default
- **Status on `main`:** Fixed in `487cfb9` (`v2.4.1`, 2026-09-11).
- **Introducing → Fixing:** `201d555` (2026-03-10, defaulted `sign: false` in `scripts/changelog.mjs`) → `487cfb9` (2026-09-11, defaulted `sign: !args['no-sign']`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Broken default config (opt-in signing diverged from the repo's signed-commit policy, producing an unsigned `v2.4.0` release that had to be redone).
- **Evidence:** `scripts/changelog.mjs:33,71-73` (`487cfb9`, 2026-09-11).
- **Impact:** If a release was cut with `pnpm changelog`, then unsigned commits and tags landed on `main` until caught manually.
- **Proposed follow-up:** None — resolved in `487cfb9`.

### [Info] Three 2026-09-11/12 commit messages cite short SHAs absent from `main`, and tags `v2.1.0`–`v2.5.0` share one creator date
- **Status on `main`:** Historical metadata observation on `63c1011`; no code fix needed.
- **Evidence:** Commit bodies of `a7c2c8f` (2026-09-11), `e016f6a` (2026-09-12), and `e86b20c` (2026-09-12) cite `0042478`, `bbbbbec`, and `0c6e5f9` respectively; `git cat-file -t` returns `Not a valid object name` for all three (their descriptions match `487cfb9`, `68d173a`, and `e016f6a` on `main`), and `git tag --format="%(refname:short) %(creatordate:short)"` shows every annotated tag from `v2.1.0` through `v2.5.0` shares `2026-09-12`. The exact operation that rewrote those objects is not available to this audit ([Unverified](#unverified)).
- **Impact:** If an engineer traces bug history via SHAs quoted in those commit bodies, then `git show` fails unless matched by subject/diff.
- **Proposed follow-up:** None — informational only.

---

## 2. 2026-06-25 to 2026-07-01 — Pre-Heat Hardware Protocol, Notifications, Grafana & Toolchain Upgrades

**Window profile:** 25 non-merge commits and 5 `fix` commits in 7 days (plus 4 `feat`/`perf` bug-fixing commits and 6 major dependency bumps on 2026-06-30). **Subsystems:** Backend pre-heat & notifications (`backend/server.js`, `backend/notifications.js`, `backend/preheat-decisions.js`), Grafana/InfluxDB (`grafana/sauna-dashboard.json`, `backend/influx.js`), frontend build/types (`frontend/vite.config.ts`, `frontend/src/lib/pushSubscription.ts`), deploy docs (`DEPLOY.md`).

### [High] Pre-heat never started the sauna, then dropped back-to-back writes and left pre-heat half-armed on lost acks (with residual error-masking on `main`)
- **Status on `main`:** Hardware arming/lost-ack handling fixed in `386f34e` (2026-06-25), `cbdbe77` (2026-06-27), and `d758143` (2026-06-27); **ignored `cancelPreheat()` `{ ok }` return, missing `!connected` acks, and revert-immune `preheat.test.js` still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `cc81bad` (2024-11-02, UI sent only `PRE_TIME_FLAG` without `power_flag`) → `386f34e` (2026-06-25, added ordered multi-key writes, SQLite schedule, watchdog, and 900ms pacing, but aborted the batch on any write error) → `cbdbe77` and `d758143` (2026-06-27, diff-only writes, 150ms pacing, `responseTimeout: 2500`, continue-on-lost-ack). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Hardware/protocol assumption mismatch & missing error propagation (the Gizwits controller ignores `PRE_TIME_FLAG` without `power_flag`, drops back-to-back writes, and intermittently drops acks after applying values).
- **Evidence:** `backend/server.js:196,356-399,476-508` (`386f34e`, `cbdbe77`, `d758143`). Residuals still active on `main`: `backend/server.js:500-508,595-599,663-668` (`386f34e`) clear the DB schedule and return `200`/`{ status: 'ok' }` even when `cancelPreheat()`'s command is `{ dropped: true }`; `backend/server.js:651-653` returns without calling `ack` on `!connected` while `frontend/src/routes/+page.svelte:146,158-176` (`89e392f`, 2026-06-27) only clears `preheatPending` inside the `ack` callback; `backend/test/preheat.test.js:58-63` (`d758143`) duplicates the `try/catch` into a fake server instead of importing `backend/server.js`.
- **Impact:** Previously, if a user armed pre-heat, then the sauna counted down and never heated (or left pre-heat half-armed on a lost ack); on `main` today, if `cancelPreheat` hits a busy device, then the UI and DB report cancelled while the physical heater stays armed, and if `armPreheat` is clicked while disconnected, then the UI stays stuck on `"Arming…"`.
- **Proposed follow-up:** Propagate `{ ok: false }` from `cancelPreheat()`, invoke socket `ack` on `!connected`, and test `backend/server.js` directly instead of the fake server in `backend/test/preheat.test.js`.

### [Medium] Web Push threshold alerts re-fired "Sauna Ready" after power-off while the cabin was still hot (Issue `#10`)
- **Status on `main`:** Fixed in `a1d4874` (2026-06-29).
- **Introducing → Fixing:** `eee926a` (2026-03-15, re-armed `notified = 0` on `powerOff` without gating notifications on `powerOn`), preserved through `15975c1` (2026-03-15) → `a1d4874` (2026-06-29, passed `powerOn: !!data.power_flag` and skipped sending when `!powerOn`, plus 2 regression tests). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Edge-case blindness in state machine (power-off transition cleared `notified = 0` while `CURRENT_TEMP >= threshold_temp`, causing the very next telemetry frame with `power_flag = false` to re-fire the alert).
- **Evidence:** `backend/notifications.js:27-57` and `backend/server.js:331-335` (`a1d4874`, 2026-06-29); regression tests at `backend/test/notifications.test.js:70-100`.
- **Impact:** If a sauna session ended while cabin temperature remained at or above the configured threshold, then users received a spurious `"Sauna Ready"` notification immediately after turning the sauna off.
- **Proposed follow-up:** None — resolved in `a1d4874`.

### [Medium] Grafana dashboard panels showed "No data" for booleans and miscalculated heat-up time across 4 consecutive query commits
- **Status on `main`:** Fixed across `87c01c9` (2026-06-25), `147c0e5` (2026-06-27), `77dfed5` (2026-07-01), and `8c0891d` (2026-07-01).
- **Introducing → Fixing:** `612a4d6` (2026-06-25, raw boolean Flux fields in stat/timeline panels) and `25c11a5` (2026-06-25, heat-up rate over all `current_temp` samples) → `87c01c9` (2026-06-25, mapped booleans to `1`/`0`), `147c0e5` (2026-06-27, filtered `power_flag == true`), `77dfed5` (2026-07-01, excluded `pre_time_flag == true`), and `8c0891d` (2026-07-01, switched from rising-only median to effective mean including duty-cycle plateaus). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Schema/query logic errors (Grafana stat panels only reduce numerics; idle off periods, pre-heat countdowns, and heater duty-cycle plateaus sequentially skewed estimates from ~2h to ~17 min vs ~32 min actual).
- **Evidence:** `grafana/sauna-dashboard.json:242,301,448,562,651,698` (`87c01c9`–`8c0891d`, 2026-06-25 to 2026-07-01).
- **Impact:** If operators relied on the dashboard before `8c0891d`, then Heating/Pre-Heat panels showed `"No data"` and heat-up estimates erred by 2×–4×.
- **Proposed follow-up:** None — resolved in `8c0891d`.

### [Medium] Unwired `svelte-check` hid a 19-month-old `vite.config.ts` type error until a manual TypeScript 6 upgrade, while Vite 8 broke Tailwind PostCSS
- **Status on `main`:** Type errors and Vite 8 Tailwind plugin fixed in `3b383b7` and `2ff370e` (2026-06-30); **missing `svelte-check` CI step still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `port: process.env.PORT || 8099` string/number mismatch in `frontend/vite.config.ts`), `eee926a` (2026-03-15, `Uint8Array` return type in `frontend/src/lib/pushSubscription.ts`), and `336101f` (2025-06-23, `@tailwindcss/postcss`) → `3b383b7` and `2ff370e` (2026-06-30, coerced `Number(process.env.PORT)`, annotated `Uint8Array<ArrayBuffer>`, and migrated to `@tailwindcss/vite`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Missing CI gate (`.github/workflows/ci.yml:37-62` runs `pnpm lint` and `pnpm build` but never runs `pnpm check`, letting `vite.config.ts`'s type error sit undetected from 2024-11-02 to 2026-06-30).
- **Evidence:** `frontend/vite.config.ts:34-40`, `frontend/src/lib/pushSubscription.ts:26`, `frontend/package.json:9`, and `.github/workflows/ci.yml:37-62` (`62902bf`, 2026-03-10).
- **Impact:** If any commit introduces a Svelte or TypeScript type error, then CI passes and ships broken types to `main`.
- **Proposed follow-up:** Add `pnpm check` to the `frontend-lint` job in `.github/workflows/ci.yml`.

### [Low] Misleading root `.env.example` invited operators to place backend config in an ignored root `.env`
- **Status on `main`:** Fixed in `0a8d94a` and `278b535` (2026-06-25).
- **Introducing → Fixing:** `b1fc305` (2026-03-10, added a single root `.env.example` mixing backend and frontend vars) → `0a8d94a` and `278b535` (2026-06-25, removed root `.env.example`, added `frontend/.env.example`, and documented that `dotenv` only loads `backend/.env`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Config/doc drift (mixed root example conflicted with per-package `dotenv` working directory).
- **Evidence:** `DEPLOY.md:43-50` (`0a8d94a`) and `frontend/.env.example:1-14` (`278b535`, 2026-06-25).
- **Impact:** If an operator copied root `.env.example` to root `.env`, then the backend silently started without `API_TOKEN` or `CLEARLIGHT_IP` and rejected all requests with `503`.
- **Proposed follow-up:** None — resolved in `278b535`.

---

## 3. 2026-03-15 to 2026-03-18 — Web Push Launch & Rapid Post-Release Patch Cascade (`v2.1.0`–`v2.2.0`)

**Window profile:** 26 non-merge commits, 6 `fix` commits, and **7 releases in 3 days** (`v2.1.0`, `v2.1.1`, `v2.1.2`, `v2.1.3` within 19 minutes on 2026-03-15; `v2.1.4`, `v2.1.5` on 2026-03-16; `v2.2.0` on 2026-03-17). **Subsystems:** Backend push/SQLite/Express 5 (`backend/server.js`, `backend/db.js`, `backend/notifications.js`), workspace config (`pnpm-workspace.yaml`), frontend SSR/SW (`frontend/src/lib/socket.ts`, `frontend/static/service-worker.js`), CI (`.github/workflows/ci.yml`).

### [High] Malformed `pnpm-workspace.yaml` introduced during Web Push feature breaks modern `pnpm` locally (still present on `main`)
- **Status on `main`:** **Still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `eee926a` (2026-03-15, added `onlyBuiltDependencies: '["better-sqlite3"]'` as a quoted string to `pnpm-workspace.yaml`) → unfixed. Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Broken YAML config (string literal instead of YAML sequence, duplicating `package.json:17-19`, and masked in CI by pinning `pnpm/action-setup` `version: 9` at `.github/workflows/ci.yml:17-19,44-46`).
- **Evidence:** `pnpm-workspace.yaml:5` (`eee926a`, 2026-03-15) contains `onlyBuiltDependencies: '["better-sqlite3"]'`. Running system `pnpm` (v12.30.1 in this environment; see [Measurement Log](#measurement-log)) fails immediately with `ERR_PNPM_INVALID_SETTING ... expected sequence start`.
- **Impact:** If a developer or tool runs a current `pnpm` release without manually pinning `pnpm@9`, then every workspace install, lint, and test command fails immediately.
- **Proposed follow-up:** Replace `pnpm-workspace.yaml:5` with a YAML sequence (or remove the duplicate key) and pin `packageManager` in `package.json`.

### [High] Express 5 `DELETE /push/subscribe` silently failed to parse request bodies, breaking push unsubscribe
- **Status on `main`:** Fixed in `1353824` (`v2.2.0`, 2026-03-17).
- **Introducing → Fixing:** `eee926a` (`v2.1.0`, 2026-03-15, registered `app.delete('/push/subscribe')` reading `req.body.endpoint`) → `1353824` (2026-03-17, switched to `POST /push/unsubscribe` in backend and frontend). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Framework contract mismatch (Express 5 did not populate `req.body` on `DELETE`, and no integration test exercised the route on initial launch).
- **Evidence:** `backend/server.js:264-271` and `frontend/src/lib/pushSubscription.ts:75-86` (`1353824`, 2026-03-17). Note: `1353824` added `backend/test/push-endpoints.test.js` against a copy-pasted Express app rather than `backend/server.js`.
- **Impact:** While active between `v2.1.0` and `v2.2.0`, if a user disabled push notifications, then the backend rejected the unsubscribe call with `400` and retained the stale subscription in SQLite.
- **Proposed follow-up:** Point `backend/test/push-endpoints.test.js` at an exported `backend/server.js` factory so Express route behavior is tested on the real server.

### [High] Socket.IO connected during SvelteKit SSR under `pm2`, causing continuous WebSocket errors in production
- **Status on `main`:** Fixed in `4a1f7bb` (`v2.1.2`, 2026-03-15).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, top-level `io(...)` in `frontend/src/lib/socket.ts` without a browser guard), exacerbated by `eee926a` (`v2.1.0`, 2026-03-15, switching to WebSocket-only transport) → `4a1f7bb` (2026-03-15, 23 minutes after `eee926a`, gated `autoConnect: browser` and `if (browser)` using `$app/environment`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Edge-case blindness (module-scope browser client executed during Node SSR).
- **Evidence:** `frontend/src/lib/socket.ts:2,19,23` (`4a1f7bb`, 2026-03-15).
- **Impact:** If the frontend SSR server rendered requests before `4a1f7bb`, then the Node process opened failing outbound WebSocket connections on every SSR load and spammed `pm2` logs.
- **Proposed follow-up:** None — resolved in `4a1f7bb`; add an SSR smoke test to frontend CI.

### [Medium] Bulk SQLite hysteresis re-arm query caused duplicate "Sauna Ready" push notifications
- **Status on `main`:** Fixed in `15975c1` (`v2.1.3`, 2026-03-15).
- **Introducing → Fixing:** `eee926a` (`v2.1.0`, 2026-03-15, bulk `stmts.rearmByHysteresis` executed before the subscription loop) → `15975c1` (2026-03-15, 27 minutes after `eee926a`, replaced with per-subscription `stmts.rearmOne` inside the loop). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Schema/query logic error (running a global `UPDATE` on every telemetry frame re-armed subscriptions too eagerly near threshold fluctuations).
- **Evidence:** `backend/db.js:78-81` and `backend/notifications.js:35-48` (`15975c1`, 2026-03-15).
- **Impact:** If cabin temperature fluctuated near the threshold, then users received repeated duplicate push notifications in the same session.
- **Proposed follow-up:** None — resolved in `15975c1`.

### [Medium] Unverified `pnpm/action-setup@v4.1` CI bump broke GitHub Actions and required a 5-commit trial-and-error chain
- **Status on `main`:** Fixed in `ad9353a` and `426b33f` (2026-03-17).
- **Introducing → Fixing:** `3a5cb4b` (2026-03-17 18:42, referenced nonexistent `@v4.1` tag) → reverted in `ad9353a` (2026-03-17 18:54, 11 min later), followed by `444fe08` (`v4.4.0`), `8e420f7` (`v5`), and `426b33f` (2026-03-17 20:03, bumping `actions/checkout` and `actions/setup-node` to `v5`, the actual source of the Node 20 deprecation warnings from `62902bf`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Broken CI config & untested direct-to-`main` edits (guessed action tag without validating against upstream releases or testing on a PR branch).
- **Evidence:** `.github/workflows/ci.yml:13-48` (`3a5cb4b`–`426b33f`, 2026-03-17).
- **Impact:** If CI workflow changes are pushed directly to `main` without PR validation, then broken tags break CI on `main` and require multi-commit live debugging.
- **Proposed follow-up:** Require pull requests for `.github/workflows/*` changes via branch protection on `main`.

### [Medium] Dead `device.on('control')` echo listener and nonexistent `device.start()/stop()/reset()` endpoints sat in `backend/server.js` for 16 months
- **Status on `main`:** Fixed in `fe198b0` (`v2.2.0`, 2026-03-17); working attribute-based `/device/start` and `/device/stop` added in `8c091e8` (2026-03-18).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, called `device.start()/stop()/reset()` and listened for `device.on('control')`, none of which exist on `ClearlightDevice`; noted as pre-existing in `4ba9678`, 2026-03-06) → `fe198b0` (2026-03-17). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Hardware/library API mismatch & zero server integration tests.
- **Evidence:** Commit `fe198b0` removed 55 dead lines from `backend/server.js`; attribute-based replacements now sit at `backend/server.js:534-565` (`8c091e8`, 2026-03-18).
- **Impact:** If any HTTP or Socket.IO caller invoked `/device/start`, `/device/stop`, or `/device/reset` before `fe198b0`, then Express threw a `TypeError` (`device.start is not a function`).
- **Proposed follow-up:** None — resolved in `fe198b0` / `8c091e8`.

### [Low] `v2.1.0` deploy forgot to bump `CACHE_VERSION` and lacked persisted threshold fetch on reload
- **Status on `main`:** Fixed in `5b63a41` (`v2.1.1`, 2026-03-15), `c6e5838` (`v2.1.4`, 2026-03-16), and automated in `3468b95` (`v2.4.0`, 2026-09-11).
- **Introducing → Fixing:** `7a455cb` (2026-03-10, manual `CACHE_VERSION`) and `eee926a` (2026-03-15, no `POST /push/status` lookup on mount) → `5b63a41` (3 min after `v2.1.0`) and `c6e5838` (next morning). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Manual release step & missing state persistence read path.
- **Evidence:** `frontend/static/service-worker.js:5`, `backend/server.js:219-229`, and `frontend/src/lib/pushSubscription.ts:89-103`.
- **Impact:** If a user reloaded the app after setting a push threshold in `v2.1.0`–`v2.1.3`, then the UI lost the displayed threshold despite SQLite keeping it active.
- **Proposed follow-up:** None — resolved in `5b63a41`, `c6e5838`, and `3468b95`.

---

## 4. 2025-06-23 to 2026-03-10 — Backend Hardening Sprint, Command Queuing Reversal & Frontend Cleanup (`v2.0.0`)

**Window profile:** 41 non-merge commits across 2025-06-23 (9 commits), 2025-12-04 (1 commit), 2026-03-06 (3 commits), and a **28-commit single-day burst on 2026-03-10** containing **10 `fix` commits** and release `v2.0.0`. **Subsystems:** Backend control & CORS (`backend/server.js`), frontend listeners/reactivity (`frontend/src/routes/+page.svelte`, `frontend/src/lib/pressHold.ts`), CI (`.github/workflows/ci.yml`).

### [High] Command-queuing fix risked locking up the physical sauna and was reversed to drop-on-busy 2 hours later
- **Status on `main`:** Fixed/reversed in `f6616d9` (`v2.0.0`, 2026-03-10).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, allowed overlapping `setAttribute` calls) → `8252d3d` (2026-03-10 09:56, queued per-key commands via `pendingAttributes`/`inflightAttributes`) → reversed by `f6616d9` (2026-03-10 12:07, 2h 11m later, replaced queuing with a global `commandInFlight` drop guard returning HTTP `429` / socket error). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Race/deadlock & hardware protocol mismatch (all Gizwits control writes share response type `0x94`; per-key concurrency still sent overlapping writes across keys and risked locking up the physical controller).
- **Evidence:** `backend/server.js:349-364` (`f6616d9`, 2026-03-10).
- **Impact:** If rapid multi-key commands overlapped before `f6616d9`, then the physical sauna controller could lock up until power-cycled.
- **Proposed follow-up:** None for drop-on-busy (resolved in `f6616d9`); cover `commandInFlight` concurrency directly against `backend/server.js`.

### [High] Per-socket device listeners leaked on disconnect and non-`Error` timeouts crashed handlers (with residual listener & `unhandledRejection` workarounds on `main`)
- **Status on `main`:** Disconnect leak and non-`Error` logging fixed in `cf0ea51` (2025-12-04); **non-exiting `unhandledRejection` handler and per-socket `device.on('data')` listener pattern still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `cc81bad` (2024-11-02, attached anonymous `device.on('data')` and `device.on('control')` inside `io.on('connection')` with no cleanup) → `cf0ea51` (2025-12-04, added `removeListener` on disconnect, raised `setMaxListeners(20)`, normalized non-`Error` rejections, and added non-exiting `process.on('unhandledRejection')`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Missing cleanup & global error suppression.
- **Evidence:** `backend/server.js:50-57` (non-exiting `unhandledRejection`), `backend/server.js:279` (`device.setMaxListeners(20)`), and `backend/server.js:626-632,670-674` (per-socket `dataListener` mutating shared `deviceSettings` once per client despite a single `device.on('data')` listener already existing at `backend/server.js:306`).
- **Impact:** If more than 19 clients connect simultaneously, then Node emits `MaxListenersExceededWarning` and mutates `deviceSettings` redundantly per client; if an unexpected unhandled rejection wedges `commandInFlight`, then the non-exiting handler keeps the backend alive in a broken state instead of letting `pm2` restart it.
- **Proposed follow-up:** Replace per-socket `device.on('data')` listeners with one `io.emit('attributes', deviceSettings)` in `backend/server.js:306` and let unexpected unhandled rejections exit cleanly under `pm2`.

### [Medium] Wildcard subdomain CORS regex `convertWildcardToRegex()` fails to match `https://*.domain` patterns (still present on `main`)
- **Status on `main`:** **Still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `cc1ddc9` (2025-06-23, added `convertWildcardToRegex()`) → unfixed. Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Broken regex (`origin.replace('*.', '')` leaves `https://` inside `domain`, producing `^https?:\/\/([a-zA-Z0-9-]+\.)?https:\/\/example\.com$`, which matches nothing for the exact `https://*.example.com` syntax in its own comment; for scheme-less `*.example.com`, `https?` also permits `http://`).
- **Evidence:** `backend/server.js:63-86` (`cc1ddc9`, 2025-06-23) and `backend/server.js:113-127` (`eee926a`, `pushCors` also omits `Vary: Origin`).
- **Impact:** If an operator configures `ALLOWED_ORIGINS=https://*.example.com` as documented at `backend/server.js:69`, then CORS blocks every cross-origin browser request; if configured without a scheme (`*.example.com`), then cleartext `http://` origins are also allowed.
- **Proposed follow-up:** Rewrite `convertWildcardToRegex()` to preserve the configured scheme, add `Vary: Origin` in `pushCors`, and unit-test CORS matching.

### [Medium] Svelte 5 migration in `pressHold.ts` introduced a passive-listener violation and broken `removeEventListener` cleanup
- **Status on `main`:** Fixed in `1f9005d` (2026-03-10).
- **Introducing → Fixing:** `a3699ac` (2026-03-10 12:58, replaced `on:touchstart|preventDefault` with an anonymous `(e) => { e.preventDefault(); startHold(e); }` listener while leaving `removeEventListener('touchstart', startHold)` unchanged) → `1f9005d` (2026-03-10 15:03, 2h 05m later, stored `touchStartHandler` and passed `{ passive: false }`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Missing cleanup & DOM event contract mismatch during rapid single-day refactor burst.
- **Evidence:** `frontend/src/lib/pressHold.ts:51-67` (`1f9005d`, 2026-03-10).
- **Impact:** While active between `a3699ac` and `1f9005d`, if a button component unmounted on touch devices, then the anonymous `touchstart` listener leaked and Chrome/Brave logged passive-listener violations.
- **Proposed follow-up:** None — resolved in `1f9005d`.

### [Medium] Initial CI workflow broke `backend-tests` by running `npm ci` without `pnpm` or submodule dependencies
- **Status on `main`:** Fixed in `1296b31` (2026-03-10).
- **Introducing → Fixing:** `62902bf` (2026-03-10 11:15, ran `npm ci` / `npm test` in `backend-tests` despite the repo using `pnpm` and a git submodule) → `1296b31` (2026-03-10 11:40, 25 min later, switched to `pnpm` and added `lib/node-gizwits` `npm install`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Broken CI configuration pushed directly to `main`.
- **Evidence:** `.github/workflows/ci.yml:17-35` (`1296b31`, 2026-03-10).
- **Impact:** If `backend-tests` ran before `1296b31`, then `npm ci` failed without a `package-lock.json` in `backend/`.
- **Proposed follow-up:** None — resolved in `1296b31`.

### [Medium] Time-adjustment store/local mismatch, `PRE_TIME_FLAG || true` debug leftover, and missing `onDestroy` socket cleanup persisted for 16 months
- **Status on `main`:** Fixed in `e494e2f` and `cf95b84` (`v2.0.0`, 2026-03-10).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `PRE_TIME_FLAG || true`, uncleaned `socket.on`, and `$saunaStatus.SET_MINUTE < 0` mixed with local `SET_MINUTE`), `343d2d8`/`bd097b2` (2024-11-27, left hour-wrapping and negative wrap-to-59 logic), and `99cc6e4` (2026-03-06, `SET_MINUTE` validated as `[0, 59]` instead of `[0, 60]`) → `e494e2f` and `cf95b84` (2026-03-10). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Copy-paste/state drift, leftover debug code, and missing cleanup.
- **Evidence:** `frontend/src/routes/+page.svelte:109-112,243-250` (`e494e2f`, `cf95b84`, `c7e659a`) and `backend/validation.js:17` (`e494e2f`, 2026-03-10).
- **Impact:** Before `e494e2f` and `cf95b84`, if a user stepped session time past `0` or to `60` minutes, then the UI wrapped improperly or failed backend validation, the pre-heat controls always rendered due to `|| true`, and route remounts duplicated socket listeners.
- **Proposed follow-up:** None — resolved in `e494e2f` and `cf95b84`.

---

## 5. 2024-11-02 to 2024-11-27 — Initial Prototype, PWA Meta Churn & `diverged-main` Merge (PR `#8`)

**Window profile:** 24 commits (22 non-merge + 2 merge commits `2d81cff` and `0dd7d71` for PR `#8`) with 7 `fix` commits across two days (`2024-11-05` and `2024-11-27`). **Subsystems:** Frontend PWA metadata (`frontend/src/app.html`, `frontend/static/manifest.json`) and initial sauna controls (`frontend/src/routes/+page.svelte`).

### [Medium] `SET_MINUTE` boundary wrap bug and touch-selection interference required 3 hotfixes within 14 minutes of PR `#8`
- **Status on `main`:** Fixed in `9979eea`, `343d2d8`, `bd097b2` (2024-11-27), and finalized in `e494e2f` (2026-03-10).
- **Introducing → Fixing:** `7769407` (2024-11-27, press/hold buttons without `select-none`) and `cc81bad` (2024-11-02, `SET_MINUTE >= 60` wrapped to `0` and emitted `SET_HOUR`) → `9979eea` (17:48), `343d2d8` (17:54, changed reset to `60` but kept `>= 60` and emitted `SET_HOUR: 0`), and `bd097b2` (18:02, 8 min later, changed to `> 60` and commented out `SET_HOUR: 0`). Author: `ChrisOgden` (direct to `main`; agent lane unverified).
- **Root cause:** Edge-case blindness & hardware protocol mismatch.
- **Evidence:** `frontend/src/routes/+page.svelte:109-112` (current clamped implementation after `e494e2f` and `c7e659a`, 2026-03-10) and commit diffs `9979eea`, `343d2d8`, `bd097b2` (2024-11-27).
- **Impact:** Before `bd097b2`, if a user pressed and held session-time buttons on mobile, then browser text selection interrupted the hold and setting 60 minutes sent `SET_HOUR: 0` or wrapped unexpectedly.
- **Proposed follow-up:** None — resolved in `bd097b2` and `e494e2f`.

### [Low] Initial PWA setup produced 3 same-hour theme/zoom hotfixes and duplicated 5 commits across `diverged-main` (PR `#8`)
- **Status on `main`:** Fixed in `6827490`–`67372d2` (2024-11-05) and reconciled via PR `#8` (`0dd7d71`, 2024-11-27).
- **Introducing → Fixing:** `e6ca8d3` / `1ea48da` (2024-11-05, initial PWA manifest/head tags with `#ffffff` theme and unbounded zoom) → `6827490`, `e1c7fad`, `5e3f64d` (20:55–21:06) and rebased duplicates `1ea48da`–`67372d2` (committed 21:19–21:20), later merged back via `2d81cff` and PR `#8` (`0dd7d71`, 2024-11-27). Author: `ChrisOgden` / `Christopher Ogden`.
- **Root cause:** Branch divergence + manual mobile visual iteration without a preview/test gate.
- **Evidence:** `frontend/src/app.html:72-89`, `frontend/static/manifest.json:2-8`, and merge commit `0dd7d71` (PR `#8`, 2024-11-27).
- **Impact:** If history is inspected via `git log`, then 5 pairs of duplicate commits from 2024-11-05 appear on both sides of PR `#8`, complicating blame attribution.
- **Proposed follow-up:** None — historical branch merge only.

---

## High-Churn Files, Burst Cadence & Subsystem Clustering

### Top Churn Files (Excluding `pnpm-lock.yaml`, `CHANGELOG.md`, and `package.json` Version Bumps)

Measured via `git log --no-merges --numstat` across all 142 non-merge commits (`bd11a0c`..`63c1011`):

| File | Commits | `fix` Commits | `+Add` / `-Del` | Dominant Defect Classes |
|---|---:|---:|---:|---|
| `backend/server.js` | 33 | 8 | +1,030 / −321 | Hardware protocol races/lost acks, leaked listeners, dead endpoints, Express 5 `DELETE`, broken CORS regex, 0% real coverage |
| `frontend/src/routes/+page.svelte` | 21 | 8 | +1,080 / −550 | Time boundary/debug leftovers, uncleaned socket listeners, pre-heat UX/pending acks, false offline/`0°F` paint |
| `frontend/src/app.html` | 10 | 5 | +158 / −35 | PWA viewport/theme/status-bar iteration (`2024-11-05` + duplicate branch merge) |
| `frontend/static/service-worker.js` | 9 | 5 | +181 / −36 | Manual `CACHE_VERSION`, missing `skipWaiting()`, navigation caching masking logins, `Response.redirect` spending single-use Access tokens |
| `docs/CLOUDFLARE-ACCESS.md` | 8 | 5 | +289 / −10 | Transport-order reversal, tunnel-to-nginx 404s, split-horizon `dig` false pass, wrong `pm2` names, residual contradictory SW paragraph |
| `.github/workflows/ci.yml` | 8 | 2 | +80 / −18 | `npm ci` in pnpm repo, nonexistent `pnpm/action-setup@v4.1` tag, unwired `svelte-check` |
| `frontend/src/lib/socket.ts` | 8 | 4 | +50 / −19 | SSR auto-connect errors, WebSocket-only → `['websocket','polling']` 21s timeout loop → default polling-first |
| `grafana/sauna-dashboard.json` | 6 | 2 | +782 / −79 | Boolean stat-panel rendering and 3 sequential Flux heating-rate formula corrections |
| `frontend/src/routes/+layout.svelte` | 6 | 2 | +100 / −21 | Stale PWA update detection (`registration.waiting` / `SW_UPDATED`) |
| `frontend/vite.config.ts` | 6 | 2 | +61 / −7 | 19-month-old `PORT` type error hidden by missing CI `svelte-check`; Vite 8 Tailwind plugin break |
| `package.json` *(root)* | 25 | 3 | +79 / −36 | Unbounded `pnpm.overrides` (`cookie` SSR break; 17 still unbounded) + 15 release bumps |

### Rapid Direct-to-`main` Burst Windows

| Date Window | Non-Merge Commits | `fix` Commits | Releases Cut | Key Failure / Reversal Cluster |
|---|---:|---:|---:|---|
| `2026-03-10` (1 day) | 28 | 10 | 1 (`v2.0.0`) | Queue→drop reversal (`8252d3d`→`f6616d9`), CI `npm ci` fix (`62902bf`→`1296b31`), `pressHold` regression (`a3699ac`→`1f9005d`) |
| `2026-03-15`–`03-18` (4 days) | 26 | 6 | 7 (`v2.1.0`–`v2.2.0`) | Web Push launch → SW cache bump, SSR crash, hysteresis spam, Express 5 `DELETE` body, CI `@v4.1` revert |
| `2026-06-25`–`07-01` (7 days) | 25 | 5 | 0 | Pre-heat hardware pacing/lost-ack fixes, Grafana 4-commit query chain, Notification `#10`, TS6/Vite 8 upgrades |
| `2026-09-11`–`09-24` (14 days) | 27 | 9 | 7 (`v2.4.0`–`v2.5.2`) | Same-origin Access + SW → unsigned release, `cookie` override break, 21s transport loop, missing `skipWaiting()`, tunnel 404 + split-horizon `dig`, spent login token, Safari SVG sizing |
| **4 bursts combined** | **106 / 142 (74.6%)** | **30 / 38 (78.9%)** | **15 / 15 (100%)** | **Nearly four-fifths of all `fix` commits cluster in four unreviewed direct-to-`main` bursts** |

### Subsystem & Tooling Rollout Observations

- **Auth / PWA / Edge boundary** (`service-worker.js`, `socket.ts`, `reauth.ts`, `CLOUDFLARE-ACCESS.md`) has the highest fix-to-commit ratio (**55.6%** on `service-worker.js`, **50.0%** on `socket.ts`, **62.5%** on `CLOUDFLARE-ACCESS.md`), because changes interact with iOS PWA lifecycles, Cloudflare Access single-use tokens, and split-horizon DNS that no local or CI test exercises.
- **Backend monolith** (`backend/server.js`, 709 lines) concentrates HTTP auth, CORS, Web Push, SQLite, Socket.IO, Gizwits command serialization, and pre-heat scheduling in one untestable `startServer()` closure, forcing tests (`auth-http`, `push-endpoints`, `socket-handlers`, `device-lifecycle`, `start-stop`, `preheat`) to re-implement copy-pasted servers.
- **Tooling inflection:** Starting `2026-03-06`, commit granularity, test volume (0 → 201 tests), and multi-paragraph rationale prose increase abruptly alongside CI (`62902bf`) and release automation (`201d555`), yet zero branch protection, PR reviews, frontend tests, or real-server backend coverage were added—allowing high-speed bursts to ship untested runtime contracts directly to `main`.

---

## Top 5 Systemic Guardrails

1. **Enforce PRs and complete CI checks on `main` (`svelte-check`, frontend tests, and `c8 --all` on real `backend/server.js`):** Stops unreviewed direct-to-`main` burst cascades (`v2.1.0`–`v2.1.5`, `v2.4.0`–`v2.5.2`), prevents unverified workflow tag guesses (`3a5cb4b`), and catches type, Express 5, CORS, and SSR regressions before merge.
2. **Export an injectable `createApp()`/`createServer()` factory from `backend/server.js` and migrate the six copy-pasted test files to it:** Eliminates 0% real coverage of the repo's highest-churn code file (`backend/server.js`, 33 commits / 8 fixes) and catches route, auth, `cancelPreheat`, and command-serialization regressions in CI.
3. **Add an automated post-build public-path & PWA smoke test pinned to `@1.1.1.1`:** Exercises `/health`, `/api/health`, `/socket.io/` polling handshake, non-intercepted navigation (`service-worker.js`), and SSR boot against the real built bundle so split-horizon DNS (`8a5ae8c`/`572b6fb`), transport misordering (`e016f6a`), and SW auth regressions (`3468b95`/`99f182b`) cannot silently ship.
4. **Fix `pnpm-workspace.yaml`, pin `packageManager`, and upper-bound every `pnpm.overrides` entry:** Prevents silent breaking-major resolution (`fd2f71a`) across the 17 still-unbounded overrides in `package.json:20-39` and unblocks local modern `pnpm` and Dependabot PRs (`#11`, `#12`).
5. **Single-source operational invariants and add a lightweight doc/config drift check:** Eliminates contradictory runbook guidance (`docs/CLOUDFLARE-ACCESS.md:190-198` vs `:224-243`), stale comments (`backend/server.js:487`, `frontend/src/routes/+page.svelte:155`), and mismatched host service names (`DEPLOY.md`).

---

## Measurement Log

Local environment on `issue-14` branched from `origin/main` (`63c1011`): Node `v26.15.1`, system `pnpm 12.30.1`, `npx --yes pnpm@9` (`pnpm 9.15.9`), `lib/node-gizwits` uninitialized (`-ad64f1c9...`).

| Check / Measurement | Command | Result |
|---|---|---|
| Commit & merge inventory | `git rev-list --count HEAD` / `git log --no-merges --format="%ad\|%s"` | `144` total commits (`142` non-merge, `2` merge: `2d81cff`, `0dd7d71`); `38` explicit `fix` commits; `106/142` (`74.6%`) non-merge commits and `30/38` (`78.9%`) `fix` commits in 4 bursts |
| File churn aggregation | `git log --no-merges --numstat --format="COMMIT:%h\|%s"` | Top non-lockfile code churn: `backend/server.js` (33 commits, 8 fix, +1030/−321), `frontend/src/routes/+page.svelte` (21, 8 fix, +1080/−550), `frontend/static/service-worker.js` (9, 5 fix, +181/−36) |
| Tag creator dates & missing SHAs | `git tag -l --format="%(refname:short) %(creatordate:short)"` / `git cat-file -t` | `v2.1.0`–`v2.5.0` all created `2026-09-12`; `bbbbbec`, `0c6e5f9`, `0042478` return `Not a valid object name` |
| System `pnpm 12` config check | `pnpm --filter backend test:coverage` | `Error: ERR_PNPM_INVALID_SETTING ... Failed to parse pnpm-workspace.yaml ... line 5 column 24: expected sequence start` (exit 1) |
| Workspace install (`pnpm 9`) | `npx --yes pnpm@9 install --frozen-lockfile` | `Done in 5.1s using pnpm v9.15.9` (exit 0) |
| Backend tests & coverage (`pnpm 9`) | `npx --yes pnpm@9 --filter backend test:coverage` | `201 passing (679ms)` / `All files \| 86.78 \| 84.81 \| 90 \| 86.78` (exit 0) |
| Frontend lint (`pnpm 9`) | `npx --yes pnpm@9 --filter frontend lint` | `eslint . && prettier --check .` / `All matched files use Prettier code style!` (exit 0) |
| Frontend type-check (`pnpm 9`) | `npx --yes pnpm@9 --filter frontend check` | `svelte-check found 0 errors and 0 warnings` (exit 0) |
| Frontend build (`pnpm 9`) | `npx --yes pnpm@9 --filter frontend build` | `✓ built in 8.41s` / `stamp-sw: cache version 2.5.2-63c1011` (exit 0) |

---

## Unverified

- **Human vs. AI-agent authorship lane and model/tooling rollout dates:** Git metadata attributes all code commits to one author (`ChrisOgden` / `Christopher Ogden`) with zero agent or tool trailers; whether specific bursts or commits were human-written or agent-generated is not available to this audit.
- **GitHub PR/issue bodies, review comments, and CI run logs:** Only local git history and the supervisor's PR list summary (`#8` merged 2024-11-27, `#11` and `#12` open Dependabot bumps, `#16` merged 2026-12-23) are available; issue `#10` description, PR `#11`/`#12` diffs, and historical GitHub Actions failure logs are not available to this audit.
- **Live deployment host state and production outage telemetry:** Production `nginx` vhosts, `/etc/cloudflared/config.yml`, live `pm2` process list, live `.env` files, Cloudflare Access policies, and production server/error logs are not available to this audit.
- **Cause of the three unresolvable SHAs in commit bodies:** Why `bbbbbec` (`e016f6a`), `0c6e5f9` (`e86b20c`), and `0042478` (`a7c2c8f`) are absent from `main`'s object database while tags `v2.1.0`–`v2.5.0` share a `2026-09-12` creator date is not available to this audit.
- **Internal history of `lib/node-gizwits` submodule:** The submodule is uninitialized in this checkout, so commits behind the 4 submodule pointer bumps (`b1fc305`, `0123080`, `bcf7bcd`, `0469f32`) are not available to this audit.
