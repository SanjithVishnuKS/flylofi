# Architecture — Flylofi Focus Flight

## 1. System Overview
Static, offline-first client-side web application served globally through a Cloudflare Worker edge proxy backed by GitHub raw assets pinned to the latest `main` commit SHA.

## 2. Technology Stack
- **Frontend**: Vanilla HTML5, CSS3, ES6+ JavaScript, HTML5 Canvas 2D, Web Audio API
- **Edge Proxy / CDN**: Cloudflare Worker (`focus-flight` at `focus-flight.always04king.workers.dev`)
- **Storage**: Browser `localStorage` only (no backend database)
- **Mobile Packaging**: `build_apk.py` packages `focus-flight/` assets into `focus-flight.apk` with v1/v2/v3 signatures and 4-byte ZIP alignment

## 3. Key Paths
- `focus-flight/app.html` (synced identically to `index.html` and `flylofi.html`)
- `focus-flight/cruise.html` (embedded focus timer & scenery canvas)
- `focus-flight/about.html` (maker essays & Dispatch Journal)
- `focus-flight/privacy.html` (Zero-GPS Privacy Charter)
- `build_apk.py` (Android APK packager & signer)

## 4. Performance Rules
- **Lazy Cruise Iframe**: `#cruiseFrame` must start with `src="about:blank"` and only load `cruise.html?...` when `launchFlight()` runs. Reset to `about:blank` on exit (`exitCruiseTopBtn` / `homeNavButton`).
- **Step-Aware Radar Loop**: `startRadarLoop()` runs at ~30fps (`>= 32ms` throttle) **only** when Step 2 is visible and `!document.hidden`. Call `stopRadarLoop()` on all other steps.
- **Cached Radar Coordinates**: Precompute Great-Circle polar coordinates (`window._cachedBaseRadarPins`) when `depCode`, `targetMins`, or `mode` changes—never recompute spherical trig inside `requestAnimationFrame`.
- **Zero Layout Thrashing**: In `initCraftMicroInteractions()`, cache `getBoundingClientRect()` on `mouseenter` and update transforms/CSS vars inside `requestAnimationFrame`.

## 5. Edge Worker Reliability (`focus-flight`)
- **Timeouts**: `AbortSignal.timeout(4000)` on GitHub commit SHA lookup; `AbortSignal.timeout(6000)` on asset fetches.
- **Retries**: `fetchWithRetry()` performs up to 2 retries with exponential backoff (`150ms * 2^attempt`).
- **Circuit Breaker**: 5 consecutive upstream failures open the circuit for `15s`, returning `503` with `Retry-After: 15`.
- **CDN Caching**: `.html`/`.json` use `no-cache, must-revalidate`; static media, CSS, JS, and binaries use `public, max-age=86400, stale-while-revalidate=604800`.
- **Health Check**: `/api/health` returns JSON status, commit SHA, and `circuitOpen` state.
