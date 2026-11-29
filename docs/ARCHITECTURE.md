# Architecture

## 1. System Overview
Flylofi Focus Flight is a zero-dependency, client-side Progressive Web App served globally through a Cloudflare Worker edge proxy pinned to GitHub `main` commit SHAs, alongside an offline Android APK build (`build_apk.py`).

## 2. Architecture Pattern
- **Pattern**: Serverless Edge Proxy + Client-Side Static SPA/PWA
- **Reason**: Zero server maintenance, zero database attack surface, instant global edge delivery, and full offline capability on Web and Android.

## 3. Technology Stack
- **Frontend**: Vanilla HTML5, CSS3, ES6+ JavaScript, HTML5 Canvas 2D, Web Audio API
- **Backend / Edge Proxy**: Cloudflare Worker (`focus-flight` at `focus-flight.always04king.workers.dev`)
- **Database**: None (Client-side `localStorage` only)
- **Authentication**: None (Zero-account privacy model)
- **Storage**: Browser `localStorage` + GitHub raw asset origin
- **Hosting**: Cloudflare Workers + GitHub
- **Payments / Email / Analytics**: None

## 4. System Components
### Frontend (`focus-flight/app.html`, `cruise.html`, `about.html`, `privacy.html`)
- **Responsibilities**:
  - Render the 4-step booking wizard, Great-Circle tactical radar, and interactive boarding pass.
  - Synthesize procedural Web Audio ambient soundscapes and haptics.
  - Persist FlightLog, Nomad Passport tiers, and Dispatch Journal entries in `localStorage`.

### Edge Worker (`focus-flight` on Cloudflare)
- **Responsibilities**:
  - Route clean URLs (`/`, `/about.html`, `/privacy.html`, `/cruise.html`, `/api/health`, binary downloads).
  - Apply security headers and smart CDN cache policies.
  - Fetch assets from GitHub with timeouts, exponential backoff retries, and a circuit breaker.

### Native Packager (`build_apk.py`)
- **Responsibilities**:
  - Package `focus-flight/` web assets and `.webm` audio into `focus-flight.apk` with 4-byte ZIP alignment and APK Signature Scheme v2 + v3.

## 5. Architecture Diagram
`User (Browser / Android WebView) → Cloudflare Worker (Edge Cache + Security Headers + Circuit Breaker) → GitHub Raw (SHA-pinned main)`
`Client State: User UI → Active Flight State → localStorage (FlightLog / Dispatches)`

## 6. Data Flow
1. User configures transit mode, duration, route, and seat in `app.html`.
2. Client calculates Great-Circle distance and duration mathematically (zero GPS).
3. User tears boarding pass or clicks `Board` / `Enter Cabin`.
4. `launchFlight(data)` saves active flight to `localStorage` and sets `#cruiseFrame.src` to `cruise.html?...`.
5. On timer completion, `cruise.html` posts `flylofi-landed` to parent window.
6. `app.html` logs the completed voyage to `flylofi_flight_log_v1` and updates Nomad Passport miles/tier.
7. Exiting cruise resets `#cruiseFrame.src` to `about:blank`.

## 7. Project Structure
```text
d:\SERVER APP\
├── AGENTS.md
├── build_apk.py
├── docs/
│   ├── PRD.md
│   ├── DESIGN_SYSTEM.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── SECURITY.md
│   ├── CODE_STYLE.md
│   ├── TESTING.md
│   ├── AGENTS.md
│   ├── UX_FLOWS.md
│   ├── API.md
│   └── WORKFLOW_AND_PROMPTS.md
└── focus-flight/
    ├── app.html (synced to index.html, flylofi.html)
    ├── cruise.html
    ├── about.html
    ├── privacy.html
    ├── app-controls.js
    ├── focus-flight.apk
    └── media/
```

## 8. Dependency Rules
- Keep frontend 100% framework-free (no npm runtime bundles required).
- `app.html`, `index.html`, and `flylofi.html` must remain byte-identical.
- Never load `cruise.html` in `#cruiseFrame` before the user launches a flight.

## 9. Key Technical Decisions
- **Decision**: Pre-cache radar polar coordinates and throttle radar `rAF` to Step 2 only.
  - **Context**: Running Great-Circle trig for 41 airports at 60fps while Step 2 was hidden caused UI lag.
  - **Reason**: Eliminates background CPU/GPU drain while keeping Step 2 radar smooth at ~30fps.
- **Decision**: Cache `getBoundingClientRect()` on `mouseenter` for tilt/spotlight effects.
  - **Context**: Calling `getBoundingClientRect()` on every `mousemove` caused forced synchronous layouts.
  - **Reason**: Zero layout thrashing during cursor movement.

## 10. Performance Considerations
- Lazy-load `#cruiseFrame` (`about:blank` initially and on exit).
- Pause `cruise.html` `requestAnimationFrame` on `visibilitychange` when hidden.
- Use solid machined backgrounds (`backdrop-filter: none`) on `.topbar` and `.booking`.
- Cache static media/assets at Cloudflare edge (`max-age=86400, stale-while-revalidate=604800`).

## 11. Scalability Considerations
- Cloudflare Worker runs at the edge across 300+ PoPs with SHA-pinned asset caching; zero origin database bottlenecks.

## 12. Failure Scenarios
- **GitHub Raw times out**: `fetchWithRetry` retries up to 2 times with exponential backoff (`150ms`, `300ms`) and `AbortSignal.timeout(6000)`, falling back to `main` or `504`.
- **Repeated upstream failures**: After 5 consecutive failures, the circuit breaker opens for `15s` and returns `503 Service Temporarily Unavailable` with `Retry-After: 15`.
- **Offline / `localStorage` unavailable**: `try/catch` guards around all `localStorage` reads/writes fall back cleanly to default in-memory state.
