# Testing & Verification — Flylofi Focus Flight

## 1. Critical User Flows
1. **Wizard & Direct Entry**: Step 1 → Step 2 → Step 3 → Step 4 `Next` buttons advance cleanly; Step 4 `Enter Cabin`, topbar `Board`, and ticket tear launch `cruiseView`.
2. **Mystery Route**: `quickMysteryVoyageBtn` (Step 1) and `carouselMysteryBtn` / `randomRouteBtn` (Step 2) pick a reachable destination, update radar/ticket, and display `#flylofiToast`.
3. **Performance Invariants**: Initial `#cruiseFrame` `src` is `about:blank`; `radarAnimFrame` does not run on Step 1; zero `Runtime.exceptionThrown` in headless Edge.
4. **Content & Privacy**: Zero personal names/locations, zero competitor names, zero `✦` sparkles, icon-only GitHub link.

## 2. Verification Commands
- **Headless Edge Console & Flow Check**:
  - `py -3 dump_console.py` (verifies zero uncaught JS exceptions)
  - `py -3 test_mystery_wizard.py` (verifies Mystery Route & toast rendering)
- **Android APK Build & Signature Verification**:
  - `py -3 build_apk.py` (must report `APK Verified: Schemes = ['v2', 'v3']`)
- **Live Cloudflare Edge Check**:
  - Verify `https://focus-flight.always04king.workers.dev/`, `/about.html`, `/privacy.html`, and `/api/health` return `200 OK` with expected security headers.

## 3. Definition of Done
- [ ] `app.html`, `index.html`, and `flylofi.html` are byte-identical
- [ ] `focus-flight.apk` is rebuilt and passes v2/v3 signature verification
- [ ] Headless Edge check passes with zero console exceptions
- [ ] Live Cloudflare Worker endpoints return `200 OK` with security headers
- [ ] Relevant `docs/` files reflect any architectural or design changes
