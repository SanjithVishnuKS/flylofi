# Testing

## 1. Testing Goals
Critical functionality:
- 4-step booking wizard navigation (`Next →` / `← Back`) and direct cabin entry.
- Mystery Route selection (`quickMysteryVoyageBtn`, `carouselMysteryBtn`, `randomRouteBtn`) + `#flylofiToast`.
- Zero-lag performance invariants (`#cruiseFrame` starts as `about:blank`, step-aware radar loop).
- Zero uncaught JS exceptions and live Cloudflare Worker `200 OK` + security headers.

## 2. Test Types
### Unit / Static Checks
- Python verification scripts checking for prohibited strings (`✦`, `Space Grotesk`, personal names, competitor names) and balanced JS braces.
### Integration / Build Checks
- `build_apk.py` builds `focus-flight.apk` and verifies APK Signature Scheme `['v2', 'v3']`.
- Live HTTP probes against Cloudflare Worker endpoints (`/`, `/about.html`, `/privacy.html`, `/api/health`).
### End-to-End Testing (Headless Edge CDP)
- Connect to headless `msedge.exe` via Chrome DevTools Protocol to verify:
  - Zero `Runtime.exceptionThrown` events on load.
  - Clicking Step 1 → Step 2 → Step 3 → Step 4 transitions.
  - Clicking Mystery Route updates `activeFlight.destination` and activates `#flylofiToast`.
  - Direct board triggers `cruiseView` and loads `cruise.html`.

## 3. Testing Tools
- **Browser E2E**: Microsoft Edge (`--headless=new --remote-debugging-port`) via Python CDP scripts
- **APK Verification**: `build_apk.py` built-in v2/v3 verifier
- **Edge Probe**: Python `urllib.request` header & body verifier

## 4. Test File Structure
- `dump_console.py` (console & exception check)
- `test_mystery_wizard.py` (wizard & Mystery Route CDP check)
- `verify_perf_and_we.py` (iframe/radar/copy verification)
- `check_live.py` (live Cloudflare Worker check)

## 5. Critical User Flows
### Flow 1 — Mystery Route & Wizard Entry
1. Open `app.html`
2. Click `quickMysteryVoyageBtn` or `step1NextBtn` → `carouselMysteryBtn`
3. Click `step2NextBtn` → `step3NextBtn` → `step4DirectBoardBtn`
- **Expected result**: Toast displays selected city/code, wizard steps transition cleanly, and `cruiseView` opens with `cruise.html`.

## 6. Coverage
Prioritize:
- Wizard navigation & direct boarding
- Mystery Route selection & toast rendering
- XSS escaping on Dispatch Journal & FlightLog
- Cloudflare Worker headers, caching, and circuit breaker

## 7. Commands
- **Console Check**: `py -3 dump_console.py`
- **E2E Mystery & Wizard**: `py -3 test_mystery_wizard.py`
- **Build & Sign APK**: `py -3 build_apk.py`

## 8. Definition of Done
- [x] Applicable CDP and live HTTP tests pass
- [x] APK build passes with v2/v3 signature verification
- [x] `app.html`, `index.html`, and `flylofi.html` are synced
- [x] Critical flows verified
- [x] Zero blocking errors
