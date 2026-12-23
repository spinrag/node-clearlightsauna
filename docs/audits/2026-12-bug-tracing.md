# Audit: Bug Tracing, Reversals, and High-Churn Defect Clusters

- **Repository:** `spinrag/node-clearlightsauna`
- **Audited `origin/main` HEAD:** `63c1011` (2026-12-23, PR `#16`)
- **Audit date:** 2026-12-23
- **History analyzed:** Full 144-commit git history (`bd11a0c` on 2024-11-02 through `63c1011` on 2026-12-23: 142 non-merge commits, 2 merge commits `2d81cff` and `0dd7d71`, 16 release tags `v1.0.0`–`v2.5.2`).
- **Citation convention:** Historical file coordinates are cited as `<sha>:<path>:<line>` verified via `git show <sha>:<path>`; current-`main` coordinates are cited at `63c1011:<path>:<line>`. Runtime symptoms, hardware behavior, and causes reported only in commit messages are attributed explicitly as `"commit <sha> reports ..."`.
- **Scope & applicability note:**
  - **Minimal PR history:** Only four GitHub PRs exist for this repository: `#8` (`Diverged main`, merged 2024-11-27 as `0dd7d71`, which merged 2024-11-05 PWA fixes and 2024-11-27 changes from `ChrisOgden/diverged-main`), `#11` and `#12` (open Dependabot bumps), and `#16` (merged 2026-12-23 as `63c1011`, the earlier agent-engineering audit). All commits after `0dd7d71` through `663cc17` (2026-09-24) have a linear parent chain on `main` with no merge commits in git; whether any offline review or historical branch protection existed is not available to this audit ([Unverified](#unverified)).
  - **Author / agent lane provenance:** Git metadata records a single author (`ChrisOgden` / `Christopher Ogden`) with zero `Co-Authored-By` or agent/model trailers. Whether individual commits were human- or AI-authored, and exact dates of any agent or model rollouts, are **not available to this audit** ([Unverified](#unverified)). Commit messages shift into multi-paragraph operational rationales starting `2026-03-06` (`99cc6e4`), coinciding with CI introduction (`62902bf`, 2026-03-10) and automated release notes (`201d555`, 2026-03-10).
  - **No `git revert` commits:** Zero commits use `git revert`; instead, defects surface as same-day or follow-up **behavioral reversals** (`8252d3d` → `f6616d9`, `3a5cb4b` → `ad9353a`, `68d173a` → `e016f6a`, `3468b95` → `99f182b`) and multi-release patch cascades (`v2.1.0`–`v2.1.5` and `v2.4.0`–`v2.5.2`).
  - **Report-only scope:** This PR adds only `docs/audits/2026-12-bug-tracing.md` with no code, test, CI, or config changes.

---

## Executive Summary

Across 142 non-merge commits on `main`, **38 commits carry an explicit `fix` prefix**, and another **15 commits typed as `feat`, `perf`, `docs`, `chore`, `build`, or `ci` change or repair broken production, build, or operational behavior**. Tracing those commits to their introducing changes exposes four recurring structural patterns:

1. **Short linear-history bursts concentrate most fixes and all post-`v1.0.0` releases:** Four date windows (`2026-03-10`, `2026-03-15`–`18`, `2026-06-25`–`07-01`, and `2026-09-11`–`24`) account for **74.6% of all non-merge commits (106/142)**, **78.9% of all `fix` commits (30/38)**, and **all 15 post-`v1.0.0` releases (`v2.0.0`–`v2.5.2`)**. Two feature pushes (`eee926a` Web Push on 2026-03-15 and `68d173a`/`3468b95` same-origin Access + SW on 2026-09-11) were each followed by 3–7 releases within days.
2. **Untested monoliths concentrate churn:** `backend/server.js` (33 commits, 8 `fix`, +1,030/−321 lines; **0% line coverage** under `c8 --all` because six test files re-implement standalone Express/Socket.IO apps), `frontend/src/routes/+page.svelte` (21 commits, 8 `fix`, +1,080/−550 lines; 0 frontend tests), and `frontend/static/service-worker.js` (9 commits, 5 `fix`) carry the highest non-lockfile code fix counts.
3. **Boundary and contract reversals recur across subsystems:** Multiple changes were reversed or superseded within hours or days after hitting runtime boundaries not covered by CI—Socket.IO transport order (`68d173a` → `e016f6a`), Service Worker navigation handling (`3468b95` → `99f182b`), device command queuing vs. dropping (`8252d3d` → `f6616d9`), CI action versions (`3a5cb4b` → `ad9353a` → `426b33f`), Web Push unsubscribe method (`eee926a` → `1353824`), and split-horizon DNS in a verification command (`8a5ae8c` → `572b6fb`).
4. **Residual defects from traced introducing commits remain active on `main` (`63c1011`):** 17 of 18 `pnpm.overrides` in `63c1011:package.json:20-39` remain unbounded after `fd2f71a` bounded `cookie`; `63c1011:pnpm-workspace.yaml:5` (added in `eee926a`) fails under `pnpm 12.30.1`; `convertWildcardToRegex()` at `63c1011:backend/server.js:63-86` (added in `cc1ddc9`) fails to match `https://*.domain` patterns; `63c1011:docs/CLOUDFLARE-ACCESS.md:190-198` (`3468b95`) still contradicts `63c1011:docs/CLOUDFLARE-ACCESS.md:224-243` (`99f182b`); `svelte-check` remains unwired in `63c1011:.github/workflows/ci.yml:37-62`; and `cancelPreheat()` / `!connected` socket ack handling at `63c1011:backend/server.js:500-508,595-599,651-668` (`386f34e`) still discard dropped-cancel status and omit `ack` on disconnect.

---

## Defect Timeline Table

All commits after PR `#8` (`0dd7d71`, 2024-11-27) through `663cc17` (2026-09-24) have linear parent chains on `main` with no PR merge commits in git. Agent/tool lane provenance is unverified from git metadata (`ChrisOgden` on all code commits).

| Date | Bug/Fix Commit or PR | Introducing Commit/Date | Author/Lane | Root Cause | Pattern |
|---|---|---|---|---|---|
| 2024-11-05 | `6827490`, `e1c7fad`, `5e3f64d`, `67372d2` (later merged via PR `#8` `0dd7d71`) | `e6ca8d3` / `1ea48da` (2024-11-05) | ChrisOgden (PR `#8` / `main`; lane unverified) | Broken config (PWA viewport, status bar, theme colors) | Same-hour follow-up hotfixes + 5 duplicated commits across `diverged-main` |
| 2024-11-27 | `9979eea` (linear on `main`) | `7769407` (2024-11-27) | ChrisOgden (linear; lane unverified) | Edge-case blindness (missing `select-none` / `preventDefault` on press-hold buttons) | Hotfix ~8 min after PR `#8` (`0dd7d71`) |
| 2024-11-27 | `343d2d8` (linear on `main`) | `cc81bad` (2024-11-02) | ChrisOgden (linear; lane unverified) | Hardware/protocol mismatch (commit reports `SET_HOUR` broken in backend) | Incomplete fix (~14 min after PR `#8`): kept `>= 60` and emitted `SET_HOUR: 0` |
| 2024-11-27 | `bd097b2` (linear on `main`) | `343d2d8` (2024-11-27) | ChrisOgden (linear; lane unverified) | Edge-case blindness (`SET_MINUTE >= 60` & `SET_HOUR: 0` emit) | Fix-on-fix (8 min after `343d2d8`; ~22 min after PR `#8`) |
| 2025-06-23 | *(unfixed on `main`)* | `cc1ddc9` (2025-06-23) | ChrisOgden (linear; lane unverified) | Broken regex (`convertWildcardToRegex` fails `https://*.domain` for Socket.IO, later `/push/*`) | Untested regex in monolith `backend/server.js` |
| 2025-12-04 | `cf0ea51` (linear on `main`) | `cc81bad` (2024-11-02) | ChrisOgden (linear; lane unverified) | Missing cleanup (leaked per-socket device listeners); error normalization added | Latent 13-month leak; also added non-exiting `unhandledRejection` |
| 2026-03-10 | `e494e2f` (linear on `main`) | `cc81bad` (2024-11-02), `343d2d8` (2024-11-27), `99cc6e4` (2026-03-06, wired in `333e32f` 2026-03-10) | ChrisOgden (linear; lane unverified) | State drift & leftover debug (`PRE_TIME_FLAG \|\| true`, store vs. local `SET_MINUTE`, `[0, 59]` range) | Prototype bugs + newly activated validation mismatch fixed together |
| 2026-03-10 | `8252d3d` → reversed by `f6616d9` (linear on `main`) | `cc81bad` (2024-11-02) → `8252d3d` (2026-03-10) | ChrisOgden (linear; lane unverified) | Race/hardware contention (`f6616d9` reports overlapping writes can lock physical sauna) | Same-day behavioral reversal (2h 11m after `8252d3d`) |
| 2026-03-10 | `cf95b84` (linear on `main`) | `cc81bad` (2024-11-02) | ChrisOgden (linear; lane unverified) | Missing cleanup (unremoved `socket.on` listeners on component destroy) | Latent 16-month frontend listener leak |
| 2026-03-10 | `1296b31` (linear on `main`) | `62902bf` (2026-03-10) | ChrisOgden (linear; lane unverified) | Broken config (CI ran `npm ci` with no `backend/package-lock.json`, omitted submodule install) | Same-hour CI fix (25 min after `62902bf`) |
| 2026-03-10 | `1f9005d` (linear on `main`) | `a3699ac` (2026-03-10) | ChrisOgden (linear; lane unverified) | Missing cleanup (`removeEventListener` passed `startHold` instead of anonymous `touchstart` fn) | Fix-on-fix (2h 05m after Svelte 5 migration `a3699ac`) |
| 2026-03-15 | *(unfixed on `main`; fails on `pnpm 12.30.1` tested 2026-12-23)* | `eee926a` (2026-03-15) | ChrisOgden (linear; lane unverified) | Broken config (`eee926a:pnpm-workspace.yaml:5` quoted string instead of YAML sequence) | Masked under CI `pnpm@9`; breaks local `pnpm 12.30.1` |
| 2026-03-15 | `5b63a41` (`v2.1.1`, linear on `main`) | `7a455cb` (2026-03-10), `eee926a` (2026-03-15) | ChrisOgden (linear; lane unverified) | Manual config step (`CACHE_VERSION` stayed `'v1'` through `v2.1.0`) | Post-release patch (3 min after `v2.1.0`) |
| 2026-03-15 | `4a1f7bb` (`v2.1.2`, linear on `main`) | `cc81bad` (2024-11-02), `eee926a` (2026-03-15) | ChrisOgden (linear; lane unverified) | Edge-case blindness (top-level `io()` lacked `browser` guard during SvelteKit SSR) | Post-release patch (11 min after `v2.1.1`) |
| 2026-03-15 | `15975c1` (`v2.1.3`, linear on `main`) | `eee926a` (2026-03-15) | ChrisOgden (linear; lane unverified) | Reported duplicate notifications; root cause unverified (same 5°F threshold in SQL and JS) | Post-release patch (3 min after `v2.1.2`) |
| 2026-03-16 | `c6e5838` (`v2.1.4`, linear on `main`) | `eee926a` (2026-03-15) | ChrisOgden (linear; lane unverified) | Missing read path (no `POST /push/status` fetch on mount to restore saved threshold) | Next-morning follow-up release (`v2.1.4`) |
| 2026-03-17 | `fe198b0` (`v2.2.0`, linear on `main`) | `cc81bad` (2024-11-02) | ChrisOgden (linear; lane unverified) | Reported dead `device.on('control')` and nonexistent `start/stop/reset` methods (submodule API unverified) | Removed in `v2.2.0`; replaced with attribute-based HTTP routes in `8c091e8` |
| 2026-03-17 | `1353824` (`v2.2.0`, linear on `main`) | `eee926a` (2026-03-15) | ChrisOgden (linear; lane unverified) | Commit reports Express 5 did not parse `DELETE` body on `/push/subscribe` (actual cause unverified) | Switched to `POST /push/unsubscribe` + fake-server tests |
| 2026-03-17 | `ad9353a` → `426b33f` (linear on `main`) | `3a5cb4b` (2026-03-17), `62902bf` (2026-03-10) | ChrisOgden (linear; lane unverified) | CI action-version churn (`@v4.1` reverted after 11 min; conflicting warning attributions) | 5-commit CI trial sequence over 81 min |
| 2026-06-25 | `386f34e` → `cbdbe77` → `d758143` (linear on `main`) | `cc81bad` (2024-11-02) → `386f34e` (2026-06-25) | ChrisOgden (linear; lane unverified) | Hardware/protocol mismatch (reported flag-only pre-heat, dropped writes/acks) + error masking | Multi-commit hardware calibration + residual ignored `cancelPreheat` return |
| 2026-06-25 | `0a8d94a`, `278b535` (linear on `main`) | `b1fc305` (2026-03-10) | ChrisOgden (linear; lane unverified) | Config/doc drift (mixed root `.env.example` vs. per-package `dotenv` dir) | Operational footgun fixed via docs split |
| 2026-06-25 – 07-01 | `87c01c9`, `147c0e5`, `77dfed5`, `8c0891d` (linear on `main`) | `612a4d6` (2026-06-25), `25c11a5` (2026-06-25) | ChrisOgden (linear; lane unverified) | Schema/query logic (boolean mapping fixed in `87c01c9`; off/plateau samples skewed estimate) | 4-commit Flux dashboard iteration over 6 days |
| 2026-06-29 | `a1d4874` (linear on `main`, fixes `#10`) | `eee926a` (2026-03-15) | ChrisOgden (linear; lane unverified) | Edge-case blindness (`checkThresholds` lacked `powerOn` gate after `powerOff` re-arm) | Latent 3-month notification state-machine defect |
| 2026-06-30 | `3b383b7`, `2ff370e` (linear on `main`) | `cc81bad` (2024-11-02), `336101f` (2025-06-23), `eee926a` (2026-03-15) | ChrisOgden (linear; lane unverified) | Unwired CI `svelte-check` + TS6/Vite 8 toolchain migration | Major dependency upgrade cluster |
| 2026-09-11 | `68d173a`, `3468b95` (`v2.4.0`, linear on `main`) | `cc81bad` (2024-11-02), `7a455cb` (2026-03-10) | ChrisOgden (linear; lane unverified) | Architecture/config mismatch (split Access origins; manual SW version; cached nav shell) | Major production fix followed by 4 downstream fixes/reversals |
| 2026-09-11 | `487cfb9` (`v2.4.1`, linear on `main`) | `201d555` (2026-03-10) | ChrisOgden (linear; lane unverified) | Broken default config (`scripts/changelog.mjs` defaulted `sign: false`) | Commit reports unsigned `v2.4.0` attempt redone with `--sign` |
| 2026-09-11 | `fd2f71a` (`v2.4.2`, linear on `main`) | `e64f151` (2026-03-10) | ChrisOgden (linear; lane unverified) | Broken config (unbounded `pnpm.overrides` `"cookie": ">=0.7.0"` reported pulling `cookie@2.0.1`) | Latent 6-month override hazard; 17 sibling overrides remain unbounded |
| 2026-09-12 | `fff2011` (`v2.4.3`, linear on `main`) | `e81fe15` (2026-03-10), `cc81bad` (2024-11-02) | ChrisOgden (linear; lane unverified) | Edge-case blindness (pre-handshake `serverConnected=false` + zeroed defaults showed outage & `0°F`) | Surfaced during slow/failing Access reconnects |
| 2026-09-12 | `e016f6a` (`v2.4.3`, linear on `main`) | `68d173a` (2026-09-11; preceded by `eee926a` 2026-03-15) | ChrisOgden (linear; lane unverified) | Library contract mismatch (`e016f6a` reports `['websocket', 'polling']` loops on 21s timeouts) | Follow-up reversal (10h 17m after `68d173a`) |
| 2026-09-12 | `e86b20c` (`v2.5.0`, linear on `main`) | `7a455cb` (2026-03-10), omitted in `3468b95` (2026-09-11) | ChrisOgden (linear; lane unverified) | Missing lifecycle step (no `self.skipWaiting()` in SW `install`) | Post-release fix (10h 23m after `3468b95`) |
| 2026-09-12 | `8a5ae8c` → `572b6fb` (linear on `main`) | `68d173a` (2026-09-11) → `8a5ae8c` (2026-09-12) | ChrisOgden (linear; lane unverified) | Infra/verification gap (`8a5ae8c` reports tunnel hit `:8099`; `572b6fb` reports plain `dig` hit LAN DNS) | Verification command fixed 68 min after `8a5ae8c` |
| 2026-09-23 | `99f182b` (`v2.5.1`, linear on `main`) | `3468b95` (2026-09-11), `7a455cb` (2026-03-10) | ChrisOgden (linear; lane unverified) | Auth/protocol mismatch (`99f182b` reports SW `fetch()` + `Response.redirect` spent single-use token) | Full reversal of `3468b95`'s navigation handler; contradictory doc remains |
| 2026-09-24 | `f501c56` (`v2.5.2`, linear on `main`) | `a6764fc` (2026-06-25), `68d173a` (2026-09-11) | ChrisOgden (linear; lane unverified) | Copy-paste/doc drift (`f501c56` reports live `pm2` names are `sauna-*`, not `clearlight-*`) | Doc error copied across two runbooks |
| 2026-09-24 | `df6583b` (`v2.5.2`, linear on `main`) | `cc81bad` (2024-11-02) | ChrisOgden (linear; lane unverified) | Missing CSS dependency (`@fortawesome/fontawesome-svg-core` absent; `df6583b` reports ~512px on Safari) | Latent 22-month styling gap |

---

## Chronological & Subsystem Cluster Findings

Findings are grouped chronologically by date window (newest cluster first) and ordered from most to least severe within each cluster.

## 1. 2026-09-11 to 2026-09-24 — Cloudflare Access, PWA Service Worker & Socket.IO Cascade (`v2.4.0`–`v2.5.2`)

**Window profile:** 27 non-merge commits, 9 `fix` commits, and **7 releases in 13 days** (`v2.4.0` through `v2.5.2`). **Subsystems:** Frontend PWA/Service Worker (`frontend/static/service-worker.js`, `frontend/src/routes/+layout.svelte`), Socket.IO client (`frontend/src/lib/socket.ts`), reverse-proxy/deploy docs (`docs/CLOUDFLARE-ACCESS.md`, `DEPLOY.md`), and root dependency overrides (`package.json`).

### [High] Service worker navigation interception spent Cloudflare Access's single-use login token and previously masked logins with stale cache
- **Status on `main`:** Code fixed in `99f182b` (`v2.5.1`, 2026-09-23); **contradictory documentation still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `7a455cb` (2026-03-10, `7a455cb:frontend/static/service-worker.js:52` added navigation cache-fallback handler) → `3468b95` (2026-09-11, `3468b95:frontend/static/service-worker.js:94-104` added `Response.redirect(response.url, 302)`) → reversed by `99f182b` (2026-09-23, `99f182b:frontend/static/service-worker.js:10-16,123` removed navigation interception, dropped `'/'` from `PRECACHE_URLS`, and added `'/cdn-cgi/'` to `NETWORK_ONLY_PATTERNS`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Auth/protocol mismatch. Commit `3468b95` reports that the original cache-fallback navigation handler masked Access login redirects with a stale shell; commit `99f182b` reports that `3468b95`'s `fetch(event.request)` followed the Access redirect chain and consumed its single-use callback token before returning `Response.redirect(response.url, 302)`, causing logins to fail with `"token has already been used"`.
- **Evidence:** Fixed handler at `99f182b:frontend/static/service-worker.js:10-16,123` (unchanged at `63c1011:frontend/static/service-worker.js:10-16,123`). Documentation introduced at `3468b95:docs/CLOUDFLARE-ACCESS.md:119-127` was left in place when `99f182b:docs/CLOUDFLARE-ACCESS.md:222-243` was added, so `63c1011:docs/CLOUDFLARE-ACCESS.md:190-198` still prescribes `Response.redirect` and contradicts `63c1011:docs/CLOUDFLARE-ACCESS.md:224-243`.
- **Impact:** Commit `99f182b` reports that login failed with `"token has already been used"` while `3468b95` was deployed (real-world outage scope and recovery are [Unverified](#unverified)). On `main` today, if an operator or agent follows `63c1011:docs/CLOUDFLARE-ACCESS.md:190-198`, then they re-introduce navigation interception and `Response.redirect`.
- **Proposed follow-up:** Remove the obsolete `Response.redirect` paragraph at `63c1011:docs/CLOUDFLARE-ACCESS.md:190-198` and add a unit test asserting `service-worker.js` does not intercept `mode === 'navigate'`.

### [High] Unbounded `pnpm.overrides` (`cookie`) broke the SSR build, and 17 of 18 overrides remain unbounded on `main`
- **Status on `main`:** `cookie` bounded in `fd2f71a` (`v2.4.2`, 2026-09-11); **17 remaining unbounded overrides still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `e64f151` (2026-03-10, `e64f151:package.json:19-26` added `"cookie": ">=0.7.0"` at line 23 plus 6 other overrides), expanded by `3d2d051` and `aa43763` (2026-06-25) → `cookie` bounded to `">=0.7.0 <1"` at `fd2f71a:package.json:24` (2026-09-11). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Broken dependency configuration (unbounded `>=` overrides outrank dependency caret ranges).
- **Evidence:** Commit `fd2f71a` reports that `"cookie": ">=0.7.0"` resolved `cookie@2.0.1` over `@sveltejs/kit`'s `^0.6.0` range and failed the SSR build with `MISSING_EXPORT`, and notes that the remaining overrides carry the same risk. At `63c1011:package.json:20-39`, 17 of 18 `pnpm.overrides` entries (`rollup`, `minimatch`, `serialize-javascript`, `qs`, `js-yaml`, `diff`, `socket.io-parser`, `ws`, `path-to-regexp`, `picomatch` ×2, `postcss`, `handlebars`, `flatted`, `brace-expansion` ×2, `yaml`) lack an upper major bound.
- **Impact:** If any of those 17 overridden packages publishes a breaking major release during a dependency refresh or lockfile regeneration, then `pnpm` can resolve an incompatible major and break builds or runtime imports.
- **Proposed follow-up:** Audit, prune obsolete entries from, and add upper major bounds (`<next-major`) to every remaining entry in `63c1011:package.json:20-39`.

### [High] Same-origin migration broke Cloudflare public traffic (404s) while split-horizon DNS and `/etc/hosts` masked the check
- **Status on `main`:** Runbook and verification command updated in `8a5ae8c` and `572b6fb` (2026-09-12); live tunnel ingress is external to git ([Unverified](#unverified)).
- **Introducing → Fixing:** `68d173a` (`v2.4.0`, 2026-09-11, moved frontend API/socket defaults to same-origin `/api/` and `/socket.io/`) → `8a5ae8c` (2026-09-12 12:04, `8a5ae8c:docs/CLOUDFLARE-ACCESS.md:73-118` documented tunnel-to-nginx ingress and added a plain `dig` check at lines 113 and 248) → `572b6fb` (2026-09-12 13:12, `572b6fb:docs/CLOUDFLARE-ACCESS.md:113,120-121,253` pinned `dig` to `@1.1.1.1`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Infrastructure/verification mismatch. Commit `8a5ae8c` reports that the deployed `cloudflared` tunnel pointed directly at `:8099` (bypassing nginx) and returned SvelteKit `404` on `/api/` and `/socket.io/`; commit `572b6fb` reports that `8a5ae8c`'s plain `dig` command hit split-horizon internal DNS and returned a false `200` pass.
- **Evidence:** `8a5ae8c:docs/CLOUDFLARE-ACCESS.md:73-118`, `572b6fb:docs/CLOUDFLARE-ACCESS.md:113-121`, and `8ec2d91:docs/cloudflare-socket-troubleshooting-prompt.md:22-53` (present on `main` at `63c1011:docs/CLOUDFLARE-ACCESS.md:73-123`).
- **Impact:** If a deploy changes reverse-proxy routes and verification resolves against internal DNS or `/etc/hosts`, then verification can return `200` on the LAN path while traffic through Cloudflare hits `404` on `/api/` and `/socket.io/` (actual production outage duration and user count are [Unverified](#unverified)).
- **Proposed follow-up:** Script the `@1.1.1.1`-pinned public-path health/socket probe as a post-deploy check in `scripts/` and reference it from `DEPLOY.md`.

### [High] Missing `self.skipWaiting()` and manual `CACHE_VERSION` left installed iOS PWA on stale bundles
- **Status on `main`:** Fixed in `3468b95` (`v2.4.0`, 2026-09-11) and `e86b20c` (`v2.5.0`, 2026-09-12).
- **Introducing → Fixing:** `7a455cb` (2026-03-10, `7a455cb:frontend/static/service-worker.js:2,21-26` set manual `CACHE_VERSION = 'v1'` with no `skipWaiting()`) → `3468b95` (2026-09-11, `3468b95:frontend/static/service-worker.js:5` and `3468b95:frontend/scripts/stamp-sw.mjs:14-39` added build-time version stamping, still without `skipWaiting()`) → `e86b20c` (2026-09-12, `e86b20c:frontend/static/service-worker.js:33-38` added `self.skipWaiting()`, and `e86b20c:frontend/src/routes/+layout.svelte:20-32` added `registration.waiting` and `updatefound` checks) and `1869fc9` (2026-09-12, added status-bar build label). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Missing service-worker activation step and manual cache-version maintenance. Commits `3468b95` and `e86b20c` report that a byte-identical worker prevented installation and omitting `skipWaiting()` kept an installed iPhone PWA on an older bundle across deploys.
- **Evidence:** `7a455cb:frontend/static/service-worker.js:2,21`, `3468b95:frontend/scripts/stamp-sw.mjs:14-39`, `e86b20c:frontend/static/service-worker.js:33-38`, and `e86b20c:frontend/src/routes/+layout.svelte:20-32` (on `main`: `63c1011:frontend/static/service-worker.js:5,37-44`, `63c1011:frontend/src/routes/+layout.svelte:20-36`).
- **Impact:** If a service worker ships without byte-level changes on deploy or without `skipWaiting()`, then a long-lived installed PWA client can remain on an older cached bundle without triggering `activate`/`SW_UPDATED` (whether every installed PWA exhibited this is [Unverified](#unverified)).
- **Proposed follow-up:** None for the SW lifecycle (resolved in `3468b95`/`e86b20c`); add a regression check verifying `stamp-sw.mjs` output and `skipWaiting()` in a frontend test suite.

### [Medium] `transports: ['websocket', 'polling']` caused 21-second connect timeout loops instead of falling back to polling
- **Status on `main`:** Fixed in `e016f6a` (`v2.4.3`, 2026-09-12).
- **Introducing → Fixing:** `eee926a` (2026-03-15, `eee926a:frontend/src/lib/socket.ts:8` set `transports: ['websocket']`) → `68d173a` (2026-09-11, `68d173a:frontend/src/lib/socket.ts:10-13` changed it to `transports: ['websocket', 'polling']` with a comment describing polling as a fallback) → reversed by `e016f6a` (2026-09-12, `e016f6a:frontend/src/lib/socket.ts:8-19` removed `transports` to restore Socket.IO's polling-first default). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Library contract mismatch (Socket.IO retries the first listed transport rather than falling back down the array).
- **Evidence:** `68d173a:frontend/src/lib/socket.ts:10-13`, `e016f6a:frontend/src/lib/socket.ts:8-19`, and `e016f6a:docs/CLOUDFLARE-ACCESS.md:116-127` (on `main`: `63c1011:frontend/src/lib/socket.ts:8-19`, `63c1011:docs/CLOUDFLARE-ACCESS.md:170-181`). Commit `e016f6a` and `e016f6a:docs/CLOUDFLARE-ACCESS.md:116-127` report measurements against an edge that blocks upgrades: `['websocket', 'polling']` produced `connect_error: timeout` at 21s, 42s, and 67s without connecting, while default order connected in 27ms on polling (and 15ms upgrading to WebSocket when available).
- **Impact:** If Socket.IO lists `websocket` first behind a proxy or edge where upgrades cannot complete, then clients repeatedly time out instead of establishing a polling connection.
- **Proposed follow-up:** None — resolved in `e016f6a`; guard default transport config in a frontend unit test for `socket.ts`.

### [Medium] Initial connection state and zeroed defaults reported false backend outages and `0°F` before first handshake
- **Status on `main`:** Fixed in `fff2011` (`v2.4.3`, 2026-09-12).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `cc81bad:frontend/src/routes/+page.svelte:41,47,193,221` rendered zeroed `CURRENT_TEMP`/`SET_TEMP` store defaults as `0°F`) and `e81fe15` (2026-03-10, `e81fe15:frontend/src/routes/+page.svelte:56-57,379-386` initialized `serverConnected = false` and showed `"Cannot reach backend — controls unavailable"` immediately before the first handshake, while already distinguishing a connected backend from a disconnected sauna via `{:else if !deviceConnected}` after connect) → `fff2011` (2026-09-12, `fff2011:frontend/src/routes/+page.svelte:58-68,208-214,291-294,316-319,452-482` introduced tri-state `link: 'connecting' | 'online' | 'offline'`, a 6s `CONNECT_GRACE_MS` timer, and `statusReceived` requiring a non-empty `attributes` payload). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Edge-case blindness (initial connecting phase conflated with backend failure, and zeroed store defaults rendered before any device reading arrived).
- **Evidence:** `cc81bad:frontend/src/routes/+page.svelte:41,47`, `e81fe15:frontend/src/routes/+page.svelte:56-57,379-386`, and `fff2011:frontend/src/routes/+page.svelte:58-68,208-214,452-482` (on `main`: `63c1011:frontend/src/routes/+page.svelte:58-68,208-214,452-482`).
- **Impact:** If a user loaded the page before the initial socket handshake completed or before a non-empty `attributes` payload arrived, then the UI showed `"Cannot reach backend — controls unavailable"` and `"0°F"`.
- **Proposed follow-up:** None — resolved in `fff2011`.

### [Medium] Unsized FontAwesome SVGs rendered near 512px on Safari/iOS due to missing `.svg-inline--fa` CSS
- **Status on `main`:** Fixed in `df6583b` (`v2.5.2`, 2026-09-24).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `cc81bad:frontend/src/routes/+page.svelte:7` and `cc81bad:frontend/package.json:37-38` added `@fortawesome/svelte-fontawesome` without `@fortawesome/fontawesome-svg-core` styles) → `df6583b` (2026-09-24, `df6583b:frontend/src/app.css:15-35` added `.svg-inline--fa` sizing rules). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Missing runtime styling rules for `.svg-inline--fa`. Commit `df6583b` reports that without width/height CSS declarations, Safari/iOS rendered the SVGs near their `512px` `viewBox` while desktop Chrome/Firefox fell back to smaller sizes.
- **Evidence:** `cc81bad:frontend/src/routes/+page.svelte:7`, `cc81bad:frontend/package.json:37-38`, and `df6583b:frontend/src/app.css:15-35` (on `main`: `63c1011:frontend/src/app.css:15-35`).
- **Impact:** If the app was opened in a browser applying intrinsic `viewBox` sizing to unsized `.svg-inline--fa` SVGs (reported for Safari/iOS in `df6583b`), then icons rendered oversized and distorted button layout.
- **Proposed follow-up:** None — resolved in `df6583b`.

### [Low] Deploy runbooks listed `clearlight-*` instead of `sauna-*` `pm2` process names
- **Status on `main`:** Fixed in `f501c56` (`v2.5.2`, 2026-09-24).
- **Introducing → Fixing:** `a6764fc` (2026-06-25, `a6764fc:DEPLOY.md:70-73` used `clearlight-backend`/`clearlight-frontend`) and `68d173a` (2026-09-11, `68d173a:docs/CLOUDFLARE-ACCESS.md:92` used `clearlight-frontend`) → `f501c56` (2026-09-24, `f501c56:DEPLOY.md:84-94` and `f501c56:docs/CLOUDFLARE-ACCESS.md:144` changed them to `sauna-backend`/`sauna-frontend` and added a warning against `pm2 restart all`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Copy-paste/doc drift. Commit `f501c56` reports that the live host runs `sauna-backend` and `sauna-frontend` alongside unrelated pool-control services (`njsPC`, `dashPanel`), while `'clearlight-backend'` is only a Winston service label (`63c1011:backend/server.js:24`); the live `pm2` list is external to git ([Unverified](#unverified)).
- **Evidence:** `a6764fc:DEPLOY.md:70-73`, `68d173a:docs/CLOUDFLARE-ACCESS.md:92`, `f501c56:DEPLOY.md:84-94`, and `f501c56:docs/CLOUDFLARE-ACCESS.md:144`.
- **Impact:** If an operator ran the earlier documented `pm2 restart` commands against a host named `sauna-*` (as reported by `f501c56`), then `pm2` failed to find the processes.
- **Proposed follow-up:** None — resolved in `f501c56`.

### [Low] Release script defaulted `sign: false` until `487cfb9`
- **Status on `main`:** Fixed in `487cfb9` (`v2.4.1`, 2026-09-11).
- **Introducing → Fixing:** `201d555` (2026-03-10, `201d555:scripts/changelog.mjs:33,69` defaulted `sign: false`) → `487cfb9` (2026-09-11, `487cfb9:scripts/changelog.mjs:34,72` switched to `sign: !args['no-sign']`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Opt-in signing default. Commit `487cfb9` reports that an earlier `v2.4.0` release commit was created unsigned via `pnpm changelog` and redone with `--sign`.
- **Evidence:** `201d555:scripts/changelog.mjs:33,69` and `487cfb9:scripts/changelog.mjs:34,72` (on `main`: `63c1011:scripts/changelog.mjs:34,72`).
- **Impact:** If a release was cut with bare `pnpm changelog` before `487cfb9`, then `commit-and-tag-version` created an unsigned release commit and tag.
- **Proposed follow-up:** None — resolved in `487cfb9`.

### [Info] Three 2026-09-11/12 commit messages cite short SHAs absent from `main`, and tags `v2.1.0`–`v2.5.0` share one creator date
- **Status on `main`:** Historical metadata observation on `63c1011`; no code fix needed.
- **Evidence:** Commit bodies of `a7c2c8f` (2026-09-11), `e016f6a` (2026-09-12), and `e86b20c` (2026-09-12) cite `0042478`, `bbbbbec`, and `0c6e5f9` respectively; `git cat-file -t` returns `Not a valid object name` for all three (their surrounding descriptions correspond to `487cfb9`, `68d173a`, and `e016f6a` on `main`), and `git tag --format="%(refname:short) %(creatordate:short)"` shows every annotated tag from `v2.1.0` through `v2.5.0` carries creator date `2026-09-12`. The operation that produced these rewritten SHAs and tag dates is not available to this audit ([Unverified](#unverified)).
- **Impact:** If an engineer traces bug history via SHAs quoted in those commit bodies, then `git show` fails unless matched by subject or diff.
- **Proposed follow-up:** None — informational only.

---

## 2. 2026-06-25 to 2026-07-01 — Pre-Heat Hardware Protocol, Notifications, Grafana & Toolchain Upgrades

**Window profile:** 25 non-merge commits and 5 `fix` commits in 7 days (plus 4 `feat`/`perf` corrective commits and 6 major dependency bumps on 2026-06-30). **Subsystems:** Backend pre-heat & notifications (`backend/server.js`, `backend/notifications.js`, `backend/preheat-decisions.js`), Grafana/InfluxDB (`grafana/sauna-dashboard.json`, `backend/influx.js`), frontend build/types (`frontend/vite.config.ts`, `frontend/src/lib/pushSubscription.ts`), deploy docs (`DEPLOY.md`).

### [High] Pre-heat protocol fixes left residual `cancelPreheat()` error-masking, missing `!connected` acks, and revert-immune tests on `main`
- **Status on `main`:** Arming sequence, pacing, and lost-ack continuation landed in `386f34e` (2026-06-25), `cbdbe77` (2026-06-27), and `d758143` (2026-06-27); **discarded `cancelPreheat()` `{ ok }` return, missing `!connected` socket `ack`, and fake-server `preheat.test.js` remain on `main` (`63c1011`)**.
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `cc81bad:frontend/src/routes/+page.svelte:263` sent only `PRE_TIME_FLAG`) → `386f34e` (2026-06-25, `386f34e:backend/server.js:340-368,451-488,575-579,631-648` added ordered multi-key arming, 900ms pacing, SQLite persistence, and watchdog fallback, aborting a batch on any write error) → `cbdbe77` and `d758143` (2026-06-27, `d758143:backend/server.js:195,354-395` added diff-only writes, lowered `INTER_COMMAND_DELAY_MS` to `150` and `responseTimeout` to `2500`, and caught per-key write errors so later keys still send). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Hardware/protocol mismatch (commits `386f34e`, `cbdbe77`, and `d758143` report that the device requires `power_flag: true` at arming, drops back-to-back writes, and intermittently drops acks after applying values) and discarded error status in `cancelPreheat()` / `!connected` handlers.
- **Evidence:** At `386f34e`, `cancelPreheat()` (`386f34e:backend/server.js:480-488`) called `clearSchedule()` unconditionally even if `handleControlWithRetry` returned `{ dropped: true }`, and both `app.all('/device/preheat/cancel')` (`386f34e:backend/server.js:575-579`) and `socket.on('cancelPreheat')` (`386f34e:backend/server.js:643-648`) ignored its `{ ok }` return; `socket.on('armPreheat')` (`386f34e:backend/server.js:631-632`) returned without calling `ack` on `!connected`. All three remain unchanged on `main` (`63c1011:backend/server.js:500-508,595-599,651-668`). In the frontend (`89e392f:frontend/src/routes/+page.svelte:133-169`; on `main`: `63c1011:frontend/src/routes/+page.svelte:146-183`), `preheatPending` is only cleared inside `armPreheat`'s `ack` callback (while `cancelArmedPreheat` passes `() => {}`, ignoring the cancel ack, and `preheatActive` derives from `!!preheatSchedule || status.PRE_TIME_FLAG` at `63c1011:frontend/src/routes/+page.svelte:86`). In `d758143:backend/test/preheat.test.js:22-26,60-64,249-255`, the lost-ack `try/catch` was duplicated into a fake server instead of importing `backend/server.js`.
- **Impact:** On `main`, if `cancelPreheat` hits a busy device and is dropped, then `clearSchedule()` deletes the SQLite schedule, broadcasts `preheatSchedule: null`, and HTTP/socket callers receive `200`/`{ status: 'ok' }` even though the cancel command was not sent (resulting UI display, which also depends on `status.PRE_TIME_FLAG`, and physical heater behavior are [Unverified](#unverified)); if `armPreheat` is clicked while `!connected`, then `ack` is never invoked and `preheatPending` stays `true` until reload.
- **Proposed follow-up:** Propagate `{ ok: false }` from `cancelPreheat()`, invoke socket `ack` on `!connected`, and test `backend/server.js` directly instead of the fake server in `backend/test/preheat.test.js`.

### [Medium] Web Push threshold alerts re-fired while powered off when cabin remained hot (Issue `#10`)
- **Status on `main`:** Fixed in `a1d4874` (2026-06-29).
- **Introducing → Fixing:** `eee926a` (2026-03-15, `eee926a:backend/notifications.js:16-32` re-armed `notified = 0` on `powerOff` and sent alerts solely on `currentTemp >= sub.threshold_temp` with no `powerOn` check; preserved at `15975c1:backend/notifications.js:22-46`) → `a1d4874` (2026-06-29, `a1d4874:backend/notifications.js:27-57` and `a1d4874:backend/server.js:330` passed `powerOn: !!data.power_flag` and skipped sending when `!powerOn`, adding regression tests at `a1d4874:backend/test/notifications.test.js:72-86`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Edge-case blindness in notification state machine (`powerOff` cleared `notified = 0` while `CURRENT_TEMP >= threshold_temp`, so the next telemetry frame with `power_flag: false` satisfied the send check).
- **Evidence:** `eee926a:backend/notifications.js:16-32`, `a1d4874:backend/notifications.js:27-57`, `a1d4874:backend/server.js:330`, and `a1d4874:backend/test/notifications.test.js:72-86` (on `main`: `63c1011:backend/notifications.js:27-57`).
- **Impact:** Before `a1d4874`, if a session ended while cabin temperature was still at or above `threshold_temp`, then the next telemetry frame re-sent `"Sauna Ready"` with the sauna turned off.
- **Proposed follow-up:** None — resolved in `a1d4874`.

### [Medium] Grafana dashboard required boolean mapping and three sequential Flux rate/estimate revisions
- **Status on `main`:** Updated across `87c01c9` (2026-06-25), `147c0e5` (2026-06-27), `77dfed5` (2026-07-01), and `8c0891d` (2026-07-01).
- **Introducing → Fixing:** `612a4d6` (2026-06-25, `612a4d6:grafana/sauna-dashboard.json:90,106,138` queried raw boolean `power_flag`/`pre_time_flag` fields) → fixed 36 minutes later by `87c01c9` (2026-06-25, `87c01c9:grafana/sauna-dashboard.json:90,106,138` mapped booleans to `1`/`0`). Separately, `25c11a5` (2026-06-25, `25c11a5:grafana/sauna-dashboard.json:178,210` computed heating rate over all `current_temp` samples) → `147c0e5` (2026-06-27, `147c0e5:grafana/sauna-dashboard.json:178,210` restricted rate to `power_flag == true` with `0.2–15` °F/min bounds) → `77dfed5` (2026-07-01, `77dfed5:grafana/sauna-dashboard.json:562,651,698` added `pre_time_flag == false` and the Last Session panel; commit `77dfed5` reports that excluding pre-heat left the rate unchanged because `> 0.2` already dropped flat samples) → `8c0891d` (2026-07-01, `8c0891d:grafana/sauna-dashboard.json:562,651,698` replaced rising-only median with effective mean including duty-cycle plateaus). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Schema/query logic errors (raw booleans in numeric stat panels; off-period and plateau-excluding rate formulas). Commits `87c01c9`, `147c0e5`, `77dfed5`, and `8c0891d` report `"No data"` on boolean panels before `87c01c9`, ~0.5 °F/min (~2h to 120°F) before `147c0e5`, and ~17 min estimate vs. ~32 min actual before `8c0891d`.
- **Evidence:** `612a4d6:grafana/sauna-dashboard.json:90,106,138`, `87c01c9:grafana/sauna-dashboard.json:90,106,138`, `25c11a5:grafana/sauna-dashboard.json:178,210`, `147c0e5:grafana/sauna-dashboard.json:178,210`, `77dfed5:grafana/sauna-dashboard.json:562,651,698`, and `8c0891d:grafana/sauna-dashboard.json:562,651,698`.
- **Impact:** Before `87c01c9`, if operators viewed Heating/Pre-Heat panels, then Grafana displayed `"No data"` (as reported by `87c01c9`); before `147c0e5` and `8c0891d`, if operators used the estimate panel, then the Flux queries reported skewed heat-up times.
- **Proposed follow-up:** None — resolved across `87c01c9`–`8c0891d`.

### [Medium] `svelte-check` is unwired in CI; TypeScript 6 and Vite 8 upgrades surfaced two type errors and a Tailwind PostCSS break
- **Status on `main`:** Type errors and Vite 8 Tailwind plugin updated in `3b383b7` and `2ff370e` (2026-06-30); **missing `svelte-check` CI step remains on `main` (`63c1011`)**.
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `cc81bad:frontend/vite.config.ts:9,13` wrote `port: process.env.PORT || 8099`), `eee926a` (2026-03-15, `eee926a:frontend/src/lib/pushSubscription.ts:26` annotated `Uint8Array`), and `336101f` (2025-06-23, Tailwind v4 via `@tailwindcss/postcss`) → `3b383b7` (2026-06-30, upgraded TypeScript 5 → 6, changed `3b383b7:frontend/vite.config.ts:8,12` to `Number(process.env.PORT) || 8099` and `3b383b7:frontend/src/lib/pushSubscription.ts:26` to `Uint8Array<ArrayBuffer>`) and `2ff370e` (2026-06-30, migrated `2ff370e:frontend/vite.config.ts:2,6` to `@tailwindcss/vite` after Vite 8). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Missing CI type-check gate (`63c1011:frontend/package.json:9` defines `check`, while `62902bf:.github/workflows/ci.yml:48-54` and `63c1011:.github/workflows/ci.yml:37-62` run only `pnpm lint` and `pnpm build`) plus major-version toolchain upgrades. Commit `3b383b7` reports `svelte-check` found 2 errors on TypeScript 6 (calling `PORT` `"long-standing"`); whether `svelte-check` failed on `vite.config.ts` under TypeScript 5 before `3b383b7` is [Unverified](#unverified).
- **Evidence:** `cc81bad:frontend/vite.config.ts:9,13`, `3b383b7:frontend/vite.config.ts:8,12`, `3b383b7:frontend/src/lib/pushSubscription.ts:26`, `2ff370e:frontend/vite.config.ts:2,6`, and `63c1011:.github/workflows/ci.yml:37-62`.
- **Impact:** If a commit introduces a Svelte or TypeScript type error on `main`, then CI does not run `svelte-check` and passes without flagging it.
- **Proposed follow-up:** Add `pnpm check` to the `frontend-lint` job in `.github/workflows/ci.yml`.

### [Low] Mixed root `.env.example` invited placing backend variables in an ignored root `.env`
- **Status on `main`:** Fixed in `0a8d94a` and `278b535` (2026-06-25).
- **Introducing → Fixing:** `b1fc305` (2026-03-10, `b1fc305:.env.example:1-11` placed backend and frontend vars in one root `.env.example`) → `0a8d94a` (`0a8d94a:DEPLOY.md:44-48`) and `278b535` (deleted `.env.example`, added `278b535:frontend/.env.example:1-10`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Config/doc drift (`backend/server.js` invokes `require('dotenv').config(...)` from `backend/`, ignoring a root `.env`).
- **Evidence:** `b1fc305:.env.example:1-11`, `0a8d94a:DEPLOY.md:44-48`, and `278b535:frontend/.env.example:1-10` (on `main`: `63c1011:DEPLOY.md:44-50`).
- **Impact:** If an operator copied root `.env.example` to root `.env`, then the backend started without `API_TOKEN` or `CLEARLIGHT_IP` and rejected `/device/*` and `/push/*` requests with `503`.
- **Proposed follow-up:** None — resolved in `278b535`.

---

## 3. 2026-03-15 to 2026-03-18 — Web Push Launch & Rapid Post-Release Patch Cascade (`v2.1.0`–`v2.2.0`)

**Window profile:** 26 non-merge commits, 6 `fix` commits, and **7 releases in 3 days** (`v2.1.0`–`v2.1.3` within 19 minutes on 2026-03-15; `v2.1.4`–`v2.1.5` on 2026-03-16; `v2.2.0` on 2026-03-17). **Subsystems:** Backend push/SQLite/Express 5 (`backend/server.js`, `backend/db.js`, `backend/notifications.js`), workspace config (`pnpm-workspace.yaml`), frontend SSR/SW (`frontend/src/lib/socket.ts`, `frontend/static/service-worker.js`), CI (`.github/workflows/ci.yml`).

### [High] Malformed `pnpm-workspace.yaml` added in `eee926a` breaks `pnpm 12.30.1` locally (still present on `main`)
- **Status on `main`:** **Still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** Added in `eee926a` (2026-03-15, `eee926a:pnpm-workspace.yaml:5` set `onlyBuiltDependencies: '["better-sqlite3"]'` as a single-quoted string instead of a YAML sequence) → unfixed. Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Malformed YAML value duplicating `63c1011:package.json:17-19` (`"onlyBuiltDependencies": ["better-sqlite3"]`). Measured on `2026-12-23` (see [Measurement Log](#measurement-log)): `pnpm 9.15.9` (pinned by CI at `63c1011:.github/workflows/ci.yml:17-19,44-46`) accepts the file, while system `pnpm 12.30.1` fails immediately with `ERR_PNPM_INVALID_SETTING: expected sequence start`. Whether any `pnpm` version in March 2026 rejected line 5 is [Unverified](#unverified).
- **Evidence:** `eee926a:pnpm-workspace.yaml:5`, `63c1011:pnpm-workspace.yaml:5`, `63c1011:package.json:17-19`, and local `pnpm 12.30.1` check output on `2026-12-23`.
- **Impact:** If a developer or tool runs `pnpm 12.30.1` (without pinning `pnpm@9`), then workspace install, lint, and test commands exit non-zero before running.
- **Proposed follow-up:** Replace `63c1011:pnpm-workspace.yaml:5` with a YAML sequence (or remove the duplicate key) and pin `packageManager` in `package.json`.

### [Medium] Web Push unsubscribe switched from `DELETE /push/subscribe` to `POST /push/unsubscribe` in `1353824`
- **Status on `main`:** Switched in `1353824` (`v2.2.0`, 2026-03-17).
- **Introducing → Fixing:** `eee926a` (`v2.1.0`, 2026-03-15, `eee926a:backend/server.js:232-240` registered `app.delete('/push/subscribe', ...)` and `eee926a:frontend/src/lib/pushSubscription.ts:77-86` sent `method: 'DELETE'`) → `1353824` (2026-03-17, `1353824:backend/server.js:245-253` and `1353824:frontend/src/lib/pushSubscription.ts:77-86` changed both sides to `POST /push/unsubscribe`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Commit `1353824` reports that `"Express 5 does not parse request body on DELETE, so the DELETE /push/subscribe endpoint was silently broken"`. However, `express.json()` parses request bodies based on body presence and `Content-Type` without excluding `DELETE`, so the actual cause of the reported failure—and whether production unsubscribe calls returned `400` or retained subscriptions—is [Unverified](#unverified).
- **Evidence:** `eee926a:backend/server.js:232-240`, `1353824:backend/server.js:245-253` (on `main`: `63c1011:backend/server.js:264-271`), and `1353824:frontend/src/lib/pushSubscription.ts:77-86`. Commit `1353824` also added `backend/test/push-endpoints.test.js` against a standalone copy-pasted Express app rather than `backend/server.js`.
- **Impact:** If the `DELETE` route failed in deployment as reported by `1353824`, then users could not unsubscribe from push alerts until `v2.2.0`; because tests do not import `backend/server.js`, route regressions in `backend/server.js` still bypass CI.
- **Proposed follow-up:** Point `backend/test/push-endpoints.test.js` at an exported `backend/server.js` factory so HTTP routes are tested on the real server.

### [Medium] Socket.IO lacked a `browser` guard during SvelteKit SSR until `4a1f7bb`
- **Status on `main`:** Fixed in `4a1f7bb` (`v2.1.2`, 2026-03-15).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, top-level `io(...)` without `$app/environment` `browser` guard; modified at `eee926a:frontend/src/lib/socket.ts:6-13` to `transports: ['websocket']`) → `4a1f7bb` (2026-03-15, 23 minutes after `eee926a`, `4a1f7bb:frontend/src/lib/socket.ts:2,10,13-17` added `autoConnect: browser` and `if (browser)`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Edge-case blindness (module-scope Socket.IO client initialized during Node SSR). Commit `4a1f7bb` reports that Socket.IO connected during SSR in the `pm2` production process and produced constant WebSocket errors.
- **Evidence:** `eee926a:frontend/src/lib/socket.ts:6-13` and `4a1f7bb:frontend/src/lib/socket.ts:2,10,13-17` (on `main`: `63c1011:frontend/src/lib/socket.ts:2,19,24`).
- **Impact:** If the SvelteKit server imported `socket.ts` during SSR before `4a1f7bb`, then `socket.io-client` attempted an outbound connection from the Node process (whether every SSR request triggered errors and production impact are [Unverified](#unverified)).
- **Proposed follow-up:** None — resolved in `4a1f7bb`; add an SSR smoke test to frontend CI.

### [Medium] Hysteresis re-arm switched from bulk SQLite query to per-subscription update after reported duplicate notifications
- **Status on `main`:** Changed in `15975c1` (`v2.1.3`, 2026-03-15).
- **Introducing → Fixing:** `eee926a` (`v2.1.0`, 2026-03-15, `eee926a:backend/db.js:67-71` and `eee926a:backend/notifications.js:25` ran `WHERE notified = 1 AND threshold_temp - ? >= 5`) → `15975c1` (2026-03-15, 27 minutes after `eee926a`, `15975c1:backend/db.js:67-70` and `15975c1:backend/notifications.js:33-42` replaced it with per-subscription `stmts.rearmOne` under `currentTemp <= sub.threshold_temp - HYSTERESIS_DEGREES`, with `HYSTERESIS_DEGREES = 5` at line 5). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Commit `15975c1` reports that duplicate notifications occurred when temperature fluctuated near the threshold and attributes them to `rearmByHysteresis` re-arming too eagerly. However, the SQL condition (`threshold_temp - currentTemp >= 5`) and the JS condition (`currentTemp <= threshold_temp - 5`) enforce the same 5-degree hysteresis boundary, so the diff does not show why duplicates occurred (actual root cause is [Unverified](#unverified)).
- **Evidence:** `eee926a:backend/db.js:67-71`, `eee926a:backend/notifications.js:25`, `15975c1:backend/db.js:67-70`, and `15975c1:backend/notifications.js:5,33-42` (on `main`: `63c1011:backend/db.js:79-82`, `63c1011:backend/notifications.js:35-48`).
- **Impact:** Commit `15975c1` reports repeat push notifications before the change; if the underlying cause lay outside the 5°F threshold predicate (for example, the power-off re-arm defect fixed later in `a1d4874`), then refactoring bulk SQL to per-row JS could not prevent it.
- **Proposed follow-up:** None — hysteresis and power-off gating are covered by `backend/test/notifications.test.js`.

### [Medium] Five-commit CI action-version sequence including `pnpm/action-setup@v4.1` reversal
- **Status on `main`:** Settled in `426b33f` (2026-03-17).
- **Introducing → Fixing:** `3a5cb4b` (2026-03-17 18:42, `3a5cb4b:.github/workflows/ci.yml:17,44` changed `pnpm/action-setup@v4` to `@v4.1`) → reverted 11 minutes later by `ad9353a` (2026-03-17 18:54, `ad9353a:.github/workflows/ci.yml:17-19,44-46` restored `@v4` with `version: 9`), followed by `444fe08` (`@v4.4.0`), `8e420f7` (`@v5`), and `426b33f` (2026-03-17 20:03, `426b33f:.github/workflows/ci.yml:13,21,40,48` bumped `actions/checkout` and `actions/setup-node` to `@v5`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Broken CI workflow ref / trial-and-error version bumps. Commit `ad9353a` reports that tag `v4.1` did not exist and attributes the Node 20 deprecation warning to `pnpm/action-setup@v4`, whereas commit `426b33f` reports that `actions/checkout` and `actions/setup-node` (introduced at `62902bf:.github/workflows/ci.yml:13,17,32,40`) were the actual source of the Node 20 warnings. Whether `@v4.1` existed on 2026-03-17, the GitHub Actions failure logs, and the actual source of the Node 20 warning are [Unverified](#unverified).
- **Evidence:** `3a5cb4b:.github/workflows/ci.yml:17,44`, `ad9353a:.github/workflows/ci.yml:17-19,44-46`, and `426b33f:.github/workflows/ci.yml:13-48` (unchanged on `main` at `63c1011:.github/workflows/ci.yml:13-48`).
- **Impact:** If CI workflow changes are pushed directly to `main` rather than exercised on a pull request branch first, then an invalid action ref breaks `main` CI until reverted.
- **Proposed follow-up:** Require pull requests for `.github/workflows/*` changes via branch protection on `main`.

### [Low] Removed `device.start()/stop()/reset()` calls and `device.on('control')` listener from `backend/server.js`
- **Status on `main`:** Removed in `fe198b0` (`v2.2.0`, 2026-03-17); attribute-based HTTP `/device/start` and `/device/stop` added in `8c091e8` (2026-03-18).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `cc81bad:backend/server.js:84-97` HTTP routes and `cc81bad:backend/server.js:125-144` Socket.IO handlers / `device.on('control')` listener; still present at `0d1ad7c:backend/server.js:355-374,414-447`) → removed in `fe198b0` (2026-03-17, `fe198b0:backend/server.js:354-356,395`), followed by attribute-based `app.all('/device/start')` and `app.all('/device/stop')` at `8c091e8:backend/server.js:365-395` (on `main`: `63c1011:backend/server.js:534-565`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Commits `4ba9678` and `fe198b0` report that `ClearlightDevice` had no `start()`, `stop()`, or `reset()` methods and never emitted `'control'`. Because `lib/node-gizwits` is uninitialized in this checkout, the submodule API and actual runtime behavior of those removed calls are [Unverified](#unverified).
- **Evidence:** `cc81bad:backend/server.js:84-97,125-144`, `0d1ad7c:backend/server.js:355-374,414-447`, `fe198b0:backend/server.js:354-356,395`, and `8c091e8:backend/server.js:365-395`.
- **Impact:** If `ClearlightDevice` lacked those methods as reported by `4ba9678` and `fe198b0`, then invoking the removed HTTP or Socket.IO handlers failed at runtime until `fe198b0`/`8c091e8`.
- **Proposed follow-up:** None — resolved in `fe198b0` and `8c091e8`.

### [Low] `CACHE_VERSION` bumped post-`v2.1.0` and persisted threshold lookup added in `v2.1.4`
- **Status on `main`:** Fixed in `5b63a41` (`v2.1.1`, 2026-03-15), `c6e5838` (`v2.1.4`, 2026-03-16), and automated in `3468b95` (`v2.4.0`, 2026-09-11).
- **Introducing → Fixing:** `7a455cb:frontend/static/service-worker.js:2` (2026-03-10, manual `CACHE_VERSION = 'v1'`) and `eee926a` (2026-03-15, added push threshold storage with no status-read endpoint) → `5b63a41:frontend/static/service-worker.js:2` (bumped `'v1'` → `'v2'` 3 minutes after `v2.1.0`) and `c6e5838:backend/server.js:200-210` / `c6e5838:frontend/src/lib/pushSubscription.ts:91-105` (added `POST /push/status` lookup on mount). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Manual release cache-version step and missing state-restoration read path.
- **Evidence:** `7a455cb:frontend/static/service-worker.js:2`, `5b63a41:frontend/static/service-worker.js:2`, `c6e5838:backend/server.js:200-210`, and `c6e5838:frontend/src/lib/pushSubscription.ts:91-105` (on `main`: `63c1011:backend/server.js:219-229`, `63c1011:frontend/src/lib/pushSubscription.ts:89-103`).
- **Impact:** Before `c6e5838`, if a user reloaded the page after setting a push threshold, then the UI did not display the saved threshold stored in SQLite.
- **Proposed follow-up:** None — resolved in `5b63a41`, `c6e5838`, and `3468b95`.

---

## 4. 2025-06-23 to 2026-03-10 — Backend Hardening Sprint, Command Queuing Reversal & Frontend Cleanup (`v2.0.0`)

**Window profile:** 41 non-merge commits across 2025-06-23 (9 commits), 2025-12-04 (1 commit), 2026-03-06 (3 commits), and a **28-commit single-day burst on 2026-03-10** containing **10 `fix` commits** and release `v2.0.0`. **Subsystems:** Backend control & CORS (`backend/server.js`), frontend listeners/reactivity (`frontend/src/routes/+page.svelte`, `frontend/src/lib/pressHold.ts`), CI (`.github/workflows/ci.yml`).

### [High] Command-queuing fix was reversed to global drop-on-busy 2 hours later
- **Status on `main`:** Reversed/fixed in `f6616d9` (`v2.0.0`, 2026-03-10).
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `cc81bad:backend/server.js:66-81` permitted concurrent `handleControl` calls) → `8252d3d` (2026-03-10 09:56, `8252d3d:backend/server.js:207-247` added per-key `pendingAttributes`/`inflightAttributes` queuing) → reversed 2h 11m later by `f6616d9` (2026-03-10 12:07, `f6616d9:backend/server.js:219-253,284-286,353-355` replaced per-key queuing with a global `commandInFlight` drop guard returning HTTP `429` or a socket error). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Hardware/protocol contention. Commit `8252d3d` reports that the device driver reuses pending promises for the same response type; commit `f6616d9` reports that all control commands share response type `0x94` and overlapping commands can lock up the physical sauna (actual hardware lockup behavior and recovery mechanism are [Unverified](#unverified)).
- **Evidence:** `8252d3d:backend/server.js:207-247` and `f6616d9:backend/server.js:219-253,284-286,353-355` (on `main`: `63c1011:backend/server.js:348-363`).
- **Impact:** If overlapping control commands reached the sauna controller before `f6616d9`, then `f6616d9` reports the physical device could lock up; per-key queuing in `8252d3d` still allowed concurrent writes across different keys.
- **Proposed follow-up:** None for drop-on-busy (resolved in `f6616d9`); cover `commandInFlight` concurrency directly against `backend/server.js`.

### [Medium] Per-socket device listeners leaked on disconnect; `cf0ea51` added cleanup, error normalization, and non-exiting `unhandledRejection`
- **Status on `main`:** Disconnect leak fixed in `cf0ea51` (2025-12-04); **non-exiting `unhandledRejection` handler and redundant per-socket `device.on('data')` listeners remain on `main` (`63c1011`)**.
- **Introducing → Fixing:** `cc81bad` (2024-11-02, `cc81bad:backend/server.js:119-132,153-155` attached anonymous `device.on('data')` and `device.on('control')` listeners per Socket.IO connection with no cleanup on `disconnect`) → `cf0ea51` (2025-12-04, `cf0ea51:backend/server.js:45-51,109,197-217,245-246` named listeners for `removeListener` on disconnect, set `device.setMaxListeners(20)`, normalized non-`Error` values in error-logging catches, and added a non-exiting `process.on('unhandledRejection', ...)` handler). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Missing disconnect cleanup (confirmed in code) and global error suppression. Whether non-`Error` rejections crashed handlers before `cf0ea51` is not shown by the diff ([Unverified](#unverified)).
- **Evidence:** `cc81bad:backend/server.js:119-132,153-155` and `cf0ea51:backend/server.js:45-51,109,197-217,245-246`. Still present on `main`: `63c1011:backend/server.js:50-57` (non-exiting `unhandledRejection`), `63c1011:backend/server.js:279` (`setMaxListeners(20)`), and `63c1011:backend/server.js:626-632,670-674` (per-socket `dataListener` mutating shared `deviceSettings` once per client despite a single `device.on('data')` listener at `63c1011:backend/server.js:306`).
- **Impact:** If more than 19 clients connect simultaneously on `main`, then Node emits `MaxListenersExceededWarning` and mutates `deviceSettings` redundantly per client; if an unexpected unhandled rejection leaves `commandInFlight` stuck, then the non-exiting handler prevents `pm2` from restarting the process.
- **Proposed follow-up:** Replace per-socket `device.on('data')` listeners with one `io.emit('attributes', deviceSettings)` in `63c1011:backend/server.js:306` and let unexpected unhandled rejections exit cleanly under `pm2`.

### [Medium] Wildcard subdomain CORS regex `convertWildcardToRegex()` fails to match `https://*.domain` patterns (still present on `main`)
- **Status on `main`:** **Still present on `main` (`63c1011`)**.
- **Introducing → Fixing:** `cc1ddc9` (2025-06-23, `cc1ddc9:backend/server.js:13-38,47-52` introduced `convertWildcardToRegex()` for `allowedOrigins` used by Socket.IO CORS) and `eee926a` (2026-03-15, `eee926a:backend/server.js:110-125` reused `allowedOrigins` in `/push/*` `pushCors` middleware without `Vary: Origin`) → unfixed. Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Broken regex (`origin.replace('*.', '')` leaves `https://` inside `domain`, producing `^https?:\/\/([a-zA-Z0-9-]+\.)?https:\/\/example\.com$`, which fails to match the `https://*.example.com` format shown in its own comment; for scheme-less `*.example.com`, `https?` also permits `http://`).
- **Evidence:** `cc1ddc9:backend/server.js:13-38,47-52`, `eee926a:backend/server.js:110-125`, and on `main`: `63c1011:backend/server.js:63-86,105-128`.
- **Impact:** If an operator sets `ALLOWED_ORIGINS=https://*.example.com` as shown at `63c1011:backend/server.js:69`, then Socket.IO and `/push/*` CORS reject cross-origin browser requests matching that pattern; if configured without a scheme (`*.example.com`), then `http://` origins are also matched alongside `https://`.
- **Proposed follow-up:** Rewrite `convertWildcardToRegex()` to preserve the configured scheme, add `Vary: Origin` in `pushCors`, and unit-test CORS matching.

### [Medium] Svelte 5 migration in `pressHold.ts` mismatched the `touchstart` `removeEventListener` callback
- **Status on `main`:** Fixed in `1f9005d` (2026-03-10).
- **Introducing → Fixing:** `a3699ac` (2026-03-10 12:58, `a3699ac:frontend/src/lib/pressHold.ts:51-54,64` registered an anonymous `(e) => { e.preventDefault(); startHold(e); }` listener while `destroy()` still called `node.removeEventListener('touchstart', startHold)`) → `1f9005d` (2026-03-10 15:03, 2h 05m later, `1f9005d:frontend/src/lib/pressHold.ts:51-55,65` stored `touchStartHandler`, passed it to `removeEventListener`, and added `{ passive: false }`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Missing cleanup (mismatched listener reference in `destroy()` confirmed in code). Commit `1f9005d` also reports that `{ passive: false }` silenced a Chrome/Brave passive-listener warning (browser warnings themselves are [Unverified](#unverified)).
- **Evidence:** `a3699ac:frontend/src/lib/pressHold.ts:51-54,64` and `1f9005d:frontend/src/lib/pressHold.ts:51-55,65` (on `main`: `63c1011:frontend/src/lib/pressHold.ts:51-65`).
- **Impact:** Between `a3699ac` and `1f9005d`, if a `pressHold` node was destroyed, then the anonymous `touchstart` listener remained attached to the DOM node.
- **Proposed follow-up:** None — resolved in `1f9005d`.

### [Medium] Initial CI workflow ran `npm ci` in `backend-tests` without a lockfile or submodule install
- **Status on `main`:** Fixed in `1296b31` (2026-03-10).
- **Introducing → Fixing:** `62902bf` (2026-03-10 11:15, `62902bf:.github/workflows/ci.yml:21-27` ran `npm ci` and `npm test` in `backend/`) → `1296b31` (2026-03-10 11:40, 25 minutes later, `1296b31:.github/workflows/ci.yml:17-35` switched `backend-tests` to `pnpm/action-setup@v4`, `pnpm install`, `lib/node-gizwits` `npm install`, and `pnpm test`). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Broken CI configuration (`backend/` has no `package-lock.json` because dependencies are locked at root `pnpm-lock.yaml`). Historical Actions failure logs for `62902bf` are [Unverified](#unverified).
- **Evidence:** `62902bf:.github/workflows/ci.yml:21-27` and `1296b31:.github/workflows/ci.yml:17-35`.
- **Impact:** If `backend-tests` executed on `62902bf`, then `npm ci` could not find a lockfile in `backend/`.
- **Proposed follow-up:** None — resolved in `1296b31`.

### [Medium] Timer boundary mismatch, `PRE_TIME_FLAG || true` leftover, `SET_MINUTE` validation range, and missing `onDestroy` socket cleanup
- **Status on `main`:** Fixed in `e494e2f` and `cf95b84` (`v2.0.0`, 2026-03-10).
- **Introducing → Fixing:**
  - `cc81bad` (2024-11-02, `cc81bad:frontend/src/routes/+page.svelte:84-97,130-134,265` mixed local `SET_MINUTE` with `$saunaStatus.SET_MINUTE < 0`, left `PRE_TIME_FLAG || true`, and added `socket.on` with no `onDestroy` cleanup) and `343d2d8`/`bd097b2` (2024-11-27, `bd097b2:frontend/src/routes/+page.svelte:95-106` retained the `$saunaStatus.SET_MINUTE < 0` negative wrap to `59`);
  - `99cc6e4` (2026-03-06, `99cc6e4:backend/validation.js:16` introduced standalone `SET_MINUTE: [0, 59]`), activated on control endpoints by `333e32f` (2026-03-10 08:04, `333e32f:backend/server.js:226-231,286-292`) → fixed 1h 34m later by `e494e2f` (2026-03-10 09:38, `e494e2f:backend/validation.js:16` widened `SET_MINUTE` to `[0, 60]`, and `e494e2f:frontend/src/routes/+page.svelte:93-102,281` clamped minutes to `0–60` and removed `|| true`) and `cf95b84` (2026-03-10 11:38, `cf95b84:frontend/src/routes/+page.svelte:2,153-159` added `onDestroy` `socket.off` cleanup). Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Copy-paste/state drift, leftover debug expression, validation-range mismatch once activated, and missing cleanup.
- **Evidence:** `cc81bad:frontend/src/routes/+page.svelte:84-97,130-134,265`, `99cc6e4:backend/validation.js:16`, `333e32f:backend/server.js:226-231,286-292`, `333e32f:frontend/src/routes/+page.svelte:104-107`, `e494e2f:backend/validation.js:16`, `e494e2f:frontend/src/routes/+page.svelte:93-102,281`, and `cf95b84:frontend/src/routes/+page.svelte:153-159` (on `main`: `63c1011:backend/validation.js:17`, `63c1011:frontend/src/routes/+page.svelte:109-112,244-251`).
- **Impact:** Between `333e32f` and `e494e2f`, if a client sent `SET_MINUTE: 60`, then the HTTP `POST /device/control` route returned HTTP `400` (`333e32f:backend/server.js:226-231`) while the Socket.IO `control` handler emitted a socket `error` event (`333e32f:backend/server.js:286-292`); because the frontend timer sends through `socket.emit('control', ...)` (`333e32f:frontend/src/routes/+page.svelte:104-107`), the UI path received the socket `error` event rather than an HTTP `400`. Before `e494e2f` and `cf95b84`, decrementing below `0` checked stale `$saunaStatus.SET_MINUTE`, `PRE_TIME_FLAG || true` always rendered the pre-heat block, and remounting `+page.svelte` accumulated duplicate socket listeners.
- **Proposed follow-up:** None — resolved in `e494e2f` and `cf95b84`.

---

## 5. 2024-11-02 to 2024-11-27 — Initial Prototype, PWA Meta Churn & `diverged-main` Merge (PR `#8`)

**Window profile:** 24 commits (22 non-merge + 2 merge commits `2d81cff` and `0dd7d71` for PR `#8`) with 7 `fix` commits across two days (`2024-11-05` and `2024-11-27`). **Subsystems:** Frontend PWA metadata (`frontend/src/app.html`, `frontend/static/manifest.json`) and initial sauna controls (`frontend/src/routes/+page.svelte`).

### [Medium] Touch-selection and `SET_MINUTE` boundary hotfixes landed across 14 minutes (~8 to ~22 minutes after PR `#8`)
- **Status on `main`:** Fixed in `9979eea`, `343d2d8`, `bd097b2` (2024-11-27), and finalized in `e494e2f` (2026-03-10).
- **Introducing → Fixing:** `7769407` (2024-11-27, `7769407:frontend/src/routes/+page.svelte:209-281` added `use:pressHold` buttons without `select-none` or `on:touchstart|preventDefault`, merged in PR `#8` `0dd7d71` at `17:40:48`) and `cc81bad` (2024-11-02, `cc81bad:frontend/src/routes/+page.svelte:84-97` wrapped `SET_MINUTE >= 60` to `0` and emitted `SET_HOUR`) → three hotfixes spanning 14 minutes (`17:48:33` to `18:02:36`, ~8 to ~22 minutes after PR `#8`):
  1. `9979eea` (`17:48:33`, `9979eea:frontend/src/routes/+page.svelte:221-299`) fixed button text selection with `select-none` and `on:touchstart|preventDefault`;
  2. `343d2d8` (`17:54:35`, `343d2d8:frontend/src/routes/+page.svelte:95-106`) clamped to `60` but kept `SET_MINUTE >= 60` and emitted `SET_HOUR: 0`;
  3. `bd097b2` (`18:02:36`, `bd097b2:frontend/src/routes/+page.svelte:95-106`) changed `>= 60` to `> 60` and commented out `SET_HOUR: 0`.
  Author: `ChrisOgden` (linear on `main`; agent lane unverified).
- **Root cause:** Edge-case blindness (`select-none` omitted on touch-hold buttons; `>= 60` boundary) and hardware/protocol mismatch (commit `343d2d8` reports `SET_HOUR` was not working in backend).
- **Evidence:** `7769407:frontend/src/routes/+page.svelte:209-281`, `9979eea:frontend/src/routes/+page.svelte:221-299`, `343d2d8:frontend/src/routes/+page.svelte:95-106`, and `bd097b2:frontend/src/routes/+page.svelte:95-106` (on `main`: `63c1011:frontend/src/routes/+page.svelte:109-112`).
- **Impact:** Before `9979eea`, if a user held stepper buttons on a touch device, then default text selection was not disabled; between `343d2d8` and `bd097b2`, reaching `60` minutes still triggered the `>= 60` branch and emitted `SET_HOUR: 0`.
- **Proposed follow-up:** None — resolved in `9979eea`, `bd097b2`, and `e494e2f`.

### [Low] Initial PWA metadata produced 3 same-hour hotfixes and 5 duplicated commits across `diverged-main` (PR `#8`)
- **Status on `main`:** Fixed in `6827490`–`67372d2` (2024-11-05) and merged via PR `#8` (`0dd7d71`, 2024-11-27).
- **Introducing → Fixing:** `e6ca8d3` / `1ea48da` (2024-11-05, `e6ca8d3:frontend/src/app.html:20-29` and `e6ca8d3:frontend/static/manifest.json:4-5` set `#ffffff` colors, `black-translucent`, and no `maximum-scale=1`) → `6827490` (`6827490:frontend/src/app.html:29`), `e1c7fad` (`e1c7fad:frontend/src/app.html:27`), `5e3f64d` (`5e3f64d:frontend/src/app.html:20-24`) at `20:55–21:06`, plus re-committed branch counterparts `1ea48da`–`67372d2` (`67372d2:frontend/src/app.html:24-31`, `67372d2:frontend/static/manifest.json:4-5`) merged via `2d81cff` and PR `#8` (`0dd7d71`, 2024-11-27). Author: `ChrisOgden` / `Christopher Ogden`.
- **Root cause:** Branch divergence and iterative mobile PWA metadata adjustments.
- **Evidence:** `e6ca8d3:frontend/src/app.html:20-29`, `6827490:frontend/src/app.html:29`, `e1c7fad:frontend/src/app.html:27`, `5e3f64d:frontend/src/app.html:20-24`, `67372d2:frontend/src/app.html:24-31`, `67372d2:frontend/static/manifest.json:4-5`, and merge commit `0dd7d71`.
- **Impact:** If history is inspected via `git log`, then 5 pairs of duplicated commits from `2024-11-05` appear on both parents of PR `#8`, complicating blame tracing.
- **Proposed follow-up:** None — historical branch merge only.

---

## High-Churn Files, Burst Cadence & Subsystem Clustering

### Top Churn Files (Excluding `pnpm-lock.yaml`, `CHANGELOG.md`, and Package Version-Only Bumps)

Measured via `git log --no-merges --numstat` across all 142 non-merge commits (`bd11a0c`..`63c1011`):

| File | Commits | `fix` Commits | `+Add` / `-Del` | Dominant Defect / Change Classes |
|---|---:|---:|---:|---|
| `backend/server.js` | 33 | 8 | +1,030 / −321 | Command contention/lost-ack handling, disconnect listener leak, dead endpoints removed, `/push/unsubscribe` method switch, broken CORS regex, 0% real coverage under `c8 --all` |
| `frontend/src/routes/+page.svelte` | 21 | 8 | +1,080 / −550 | Time boundary/debug leftovers, uncleaned socket listeners, pre-heat UX/pending acks, pre-handshake false offline/`0°F` paint |
| `frontend/src/app.html` | 10 | 5 | +158 / −35 | PWA viewport/theme/status-bar iteration (`2024-11-05` + PR `#8` branch duplicates) |
| `frontend/static/service-worker.js` | 9 | 5 | +181 / −36 | Manual `CACHE_VERSION`, missing `skipWaiting()`, navigation caching, `Response.redirect` reversal |
| `docs/CLOUDFLARE-ACCESS.md` | 8 | 5 | +289 / −10 | Transport-order reversal, tunnel-to-nginx 404s, split-horizon `dig` pin, `pm2` process names, residual contradictory SW paragraph |
| `.github/workflows/ci.yml` | 8 | 2 | +80 / −18 | `npm ci` in pnpm repo, `@v4.1` reversal + 5-commit version sequence, unwired `svelte-check` |
| `frontend/src/lib/socket.ts` | 8 | 4 | +50 / −19 | SSR `browser` guard, WebSocket-only → `['websocket','polling']` → default polling-first |
| `grafana/sauna-dashboard.json` | 6 | 2 | +782 / −79 | Boolean stat-panel mapping (`87c01c9`) and 3 Flux heating-rate/estimate revisions |
| `frontend/src/routes/+layout.svelte` | 6 | 2 | +100 / −21 | Stale PWA update detection (`registration.waiting` / `updatefound` / `SW_UPDATED`) |
| `frontend/vite.config.ts` | 6 | 2 | +61 / −7 | `PORT` type fix under TS6 (`3b383b7`); Vite 8 Tailwind plugin migration (`2ff370e`) |
| `package.json` *(root)* | 25 | 3 | +79 / −36 | Unbounded `pnpm.overrides` (`cookie` bounded in `fd2f71a`; 17 still unbounded) + 15 release bumps |

### High-Velocity Burst Windows

| Date Window | Non-Merge Commits | `fix` Commits | Releases Cut | Key Failure / Reversal Cluster |
|---|---:|---:|---:|---|
| `2026-03-10` (1 day) | 28 | 10 | 1 (`v2.0.0`) | Queue→drop reversal (`8252d3d`→`f6616d9`), CI `npm ci` fix (`62902bf`→`1296b31`), `pressHold` cleanup regression (`a3699ac`→`1f9005d`) |
| `2026-03-15`–`03-18` (4 days) | 26 | 6 | 7 (`v2.1.0`–`v2.2.0`) | Web Push launch → SW cache bump, SSR `browser` guard, hysteresis refactor, `/push/status`, `/push/unsubscribe`, CI `@v4.1` reversal |
| `2026-06-25`–`07-01` (7 days) | 25 | 5 | 0 | Pre-heat pacing/lost-ack calibration, Grafana 4-commit query chain, Notification `#10`, TS6/Vite 8 upgrades |
| `2026-09-11`–`09-24` (14 days) | 27 | 9 | 7 (`v2.4.0`–`v2.5.2`) | Same-origin Access + SW → `changelog.mjs` signing default, `cookie` override bound, transport-order reversal, `skipWaiting()`, tunnel/DNS docs, SW navigation removal, Safari SVG sizing |
| **4 bursts combined** | **106 / 142 (74.6%)** | **30 / 38 (78.9%)** | **15 / 15 (100%)** | **Nearly four-fifths of all `fix` commits cluster in four short linear-history bursts** |

### Subsystem & Tooling Inflection Observations

- **Auth / PWA / Edge boundary** (`service-worker.js`, `socket.ts`, `reauth.ts`, `CLOUDFLARE-ACCESS.md`) shows the highest `fix`-to-commit ratios (**55.6%** on `service-worker.js`, **50.0%** on `socket.ts`, **62.5%** on `CLOUDFLARE-ACCESS.md`), reflecting changes across iOS PWA lifecycles, Cloudflare Access callbacks, and split-horizon DNS that have zero automated test coverage in `frontend/`.
- **Backend monolith** (`63c1011:backend/server.js`, 709 lines) combines HTTP auth, CORS, Web Push, SQLite, Socket.IO, Gizwits command serialization, and pre-heat scheduling inside one `startServer()` closure. Measuring all backend JS files (`c8 --all`) confirms **`backend/server.js` has 0% line coverage** (`33.41%` overall backend coverage vs. `86.78%` reported without `--all`), because six test files instantiate copy-pasted Express/Socket.IO fixtures instead of importing `backend/server.js`.
- **Tooling inflection:** Starting `2026-03-06` (`99cc6e4`), commit granularity, automated backend test volume (0 → 201 tests), and multi-paragraph rationale prose increase sharply alongside CI (`62902bf`) and release automation (`201d555`), while frontend tests, `svelte-check` in CI, and real-server backend coverage remained absent on `main` (`63c1011`).

---

## Top 5 Systemic Guardrails

1. **Enforce PRs and complete CI gates on `main` (wire `svelte-check`, add frontend unit/SSR tests, and run `c8 --all`):** Surfaces type, SSR, and workflow-file errors on pull requests before they land on `main`.
2. **Export an injectable `createApp()`/`createServer()` factory from `backend/server.js` and migrate the six copy-pasted test files to it:** Replaces 0% real coverage of the repo's highest-churn code file (`backend/server.js`, 33 commits / 8 `fix`) and catches route, CORS, `cancelPreheat`, and command-guard regressions in CI.
3. **Add an automated post-build public-path & PWA smoke test pinned to `@1.1.1.1`:** Exercises `/health`, `/api/health`, `/socket.io/` polling handshake, non-intercepted navigation (`service-worker.js`), and SSR boot against the built bundle so split-horizon DNS, transport order, and SW auth regressions are caught before release.
4. **Fix `63c1011:pnpm-workspace.yaml:5`, pin `packageManager`, and upper-bound every `pnpm.overrides` entry:** Prevents breaking-major resolution across the 17 still-unbounded overrides in `63c1011:package.json:20-39` and restores local `pnpm 12.30.1` compatibility (and addresses lockfile/override drift noted for PRs `#11`/`#12` in `63c1011:docs/audits/2026-12-agent-engineering.md:93`).
5. **Single-source operational invariants and remove contradictory runbook sections:** Eliminates stale/contradictory guidance (`63c1011:docs/CLOUDFLARE-ACCESS.md:190-198` vs. `:224-243`, stale pre-heat comments at `63c1011:backend/server.js:487` and `63c1011:frontend/src/routes/+page.svelte:155`, and mismatched host service names).

---

## Measurement Log

Local environment on `issue-14` branched from `origin/main` (`63c1011`): Node `v26.15.1`, system `pnpm 12.30.1`, `npx --yes pnpm@9` (`pnpm 9.15.9`), `lib/node-gizwits` uninitialized (`-ad64f1c9ef8c1d54927530712a33d3b7e5b14749`).

| Check / Measurement | Command | Result |
|---|---|---|
| Commit & merge inventory | `git rev-list --count HEAD` / `git log --no-merges --format="%ad\|%s"` | `144` total commits (`142` non-merge, `2` merge: `2d81cff`, `0dd7d71`); `38` explicit `fix` commits; `106/142` (`74.6%`) non-merge commits and `30/38` (`78.9%`) `fix` commits in 4 bursts |
| File churn aggregation | `git log --no-merges --numstat --format="COMMIT:%h\|%s"` | Top non-lockfile code churn: `backend/server.js` (33 commits, 8 fix, +1030/−321), `frontend/src/routes/+page.svelte` (21, 8 fix, +1080/−550), `frontend/static/service-worker.js` (9, 5 fix, +181/−36) |
| Tag creator dates & missing SHAs | `git tag -l --format="%(refname:short) %(creatordate:short)"` / `git cat-file -t` | `v2.1.0`–`v2.5.0` all carry creator date `2026-09-12`; `bbbbbec`, `0c6e5f9`, `0042478` return `Not a valid object name` |
| System `pnpm 12` config check | `pnpm --filter backend test:coverage` | `Error: ERR_PNPM_INVALID_SETTING ... Failed to parse pnpm-workspace.yaml ... line 5 column 24: expected sequence start` (exit 1) |
| Workspace install (`pnpm 9`) | `npx --yes pnpm@9 install --frozen-lockfile` | `Done in 5.1s using pnpm v9.15.9` (exit 0) |
| Configured backend coverage (`pnpm 9`) | `npx --yes pnpm@9 --filter backend test:coverage` | `201 passing (679ms)` / `All files \| 86.78 \| 84.81 \| 90 \| 86.78` (exit 0) |
| All-files backend coverage (`pnpm 9`) | `npx --yes pnpm@9 --filter backend exec c8 --all --include="*.js" --exclude="test/**" mocha "test/**/*.test.js" --timeout 5000` | `201 passing (312ms)` / `All files \| 33.41 \| 81.7 \| 69.23 \| 33.41` / `server.js \| 0 \| 0 \| 0 \| 0 \| 1-709` (exit 0) |
| Frontend lint (`pnpm 9`) | `npx --yes pnpm@9 --filter frontend lint` | `eslint . && prettier --check .` / `All matched files use Prettier code style!` (exit 0) |
| Frontend type-check (`pnpm 9`) | `npx --yes pnpm@9 --filter frontend check` | `svelte-check found 0 errors and 0 warnings` (exit 0) |
| Frontend build (`pnpm 9`) | `npx --yes pnpm@9 --filter frontend build` | `✓ built in 8.41s` / `stamp-sw: cache version 2.5.2-63c1011` (exit 0) |

---

## Unverified

- **Human vs. AI-agent authorship lane and model/tooling rollout dates:** Git metadata attributes all code commits to one author (`ChrisOgden` / `Christopher Ogden`) with zero agent or tool trailers; whether specific bursts or commits were human-written or agent-generated is not available to this audit.
- **Historical branch protection, review, and signing policies:** Only local git history and the known PR list (`#8`, `#11`, `#12`, `#16`) are available; whether historical branch protection, offline reviews, or a repository-wide signing policy were in force at earlier dates is not available to this audit.
- **Production outage scope, frequency, and recovery:** Actual user counts, outage durations, and recovery steps for reported incidents—including whether every Cloudflare Access session expiry triggered the `"token has already been used"` error (`99f182b`), whether every installed PWA stayed stale (`3468b95`, `e86b20c`), whether every SSR request errored (`4a1f7bb`), public-path `404` scope (`8a5ae8c`), physical sauna lockup/power-cycle recovery (`f6616d9`), and resulting UI/hardware state after a dropped `cancelPreheat` (`386f34e`)—are not available to this audit.
- **Root causes of reported `DELETE /push/subscribe` and hysteresis defects:** Because `express.json()` parses by body presence and `Content-Type` without excluding `DELETE`, the actual cause of the failure reported in `1353824` (and whether production calls returned `400` or left subscriptions in SQLite) is not available to this audit. Likewise, because `eee926a:backend/db.js:67-71` and `15975c1:backend/notifications.js:35-36` both apply a 5°F threshold, the root cause of the duplicate notifications reported in `15975c1` is not available to this audit.
- **Historical tool behavior and CI failure logs:** Whether `svelte-check` failed on `vite.config.ts` under TypeScript 5 prior to `3b383b7`, whether any March 2026 `pnpm` version rejected `eee926a:pnpm-workspace.yaml:5`, whether `pnpm/action-setup@v4.1` existed on 2026-03-17, the actual source of the Node 20 deprecation warnings disputed between `ad9353a` and `426b33f`, whether `62902bf` failed in GitHub Actions, whether non-`Error` rejections crashed handlers before `cf0ea51`, and whether Chrome/Brave emitted passive-listener warnings between `a3699ac` and `1f9005d` are not available to this audit.
- **GitHub PR/issue bodies and live host state:** Issue `#10` description, PR `#11`/`#12` diffs, production `nginx` vhosts, `/etc/cloudflared/config.yml`, live `pm2` process list (`sauna-*`, `njsPC`, `dashPanel`), live `.env` files, Cloudflare Access policies, and production logs are not available to this audit.
- **Cause of the three unresolvable SHAs in commit bodies:** Why `bbbbbec` (`e016f6a`), `0c6e5f9` (`e86b20c`), and `0042478` (`a7c2c8f`) are absent from `main`'s object database while tags `v2.1.0`–`v2.5.0` share a `2026-09-12` creator date is not available to this audit.
- **Internal history and API of `lib/node-gizwits` submodule:** The submodule is uninitialized in this checkout (`-ad64f1c9...`), so `ClearlightDevice`'s methods/events (removed calls in `fe198b0`) and commits behind the 4 submodule pointer bumps (`b1fc305`, `0123080`, `bcf7bcd`, `0469f32`) are not available to this audit.
