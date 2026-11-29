# Product Requirements Document

## 1. Product Overview
- **Product Name**: Flylofi Focus Flight
- **One-Line Description**: An offline-first, multi-transit focus timer and ambient workspace built as a tactile travel experience.
- **Product Type**: Progressive Web App (PWA) + Native Mobile/Desktop Wrapper
- **Primary Platform**: Web (Cloudflare Worker), Android (`focus-flight.apk`), Windows, Linux

## 2. Problem
- **What problem are we solving?** Traditional focus timers feel clinical and anxiety-inducing, while existing aviation-themed focus apps lock users into iOS-only ecosystems, subscriptions, or invasive Screen Time/GPS permissions.
- **Why does this problem matter?** Deep work requires calm immersion without distraction, telemetry, or platform lock-in.
- **How are users solving this today?** Using generic Pomodoro timers, YouTube lo-fi streams in separate tabs, or paid mobile-only focus apps.

## 3. Goal
- **Primary Goal**: Deliver a distraction-free, human-crafted focus sanctuary across air and ground transit modes with zero accounts, zero subscriptions, and zero GPS tracking.
- **Secondary Goals**:
  - Maintain 60fps UI responsiveness on desktop and mobile.
  - Persist focus history, miles, and status tiers locally in the browser.

## 4. Target Users
### User Type 1 — Solo Builders, Students & Deep-Focus Workers
- **Description**: Developers, writers, and students who want an atmospheric travel ritual to anchor 15–180 minute work blocks.
- **Needs**:
  - Fast entry into a focus session with clear step-by-step or direct-board navigation.
  - Procedural cabin/road white noise paired with lo-fi audio and a clean timer HUD.
- **Pain Points**:
  - Laggy web apps, cookie-cutter AI interfaces, paywalled session logs, and location permission prompts.

## 5. User Stories
- As a user, I want to pick a transit mode (`Flight`, `Highway GT`, `Sleeper Coach`) and duration so that my session matches my mood.
- As a user, I want to roll a Mystery Route with instant confirmation so that I can start a surprise voyage in one click.
- As a user, I want to tear my boarding pass (or click Board directly) so that I can enter the fullscreen focus cabin immediately.
- As a user, I want my completed sessions saved to a local FlightLog and Nomad Passport so that I can track my focus hours and miles privately.
- As a user, I want to publish and manage personal notes in the Dispatch Journal (`about.html`).

## 6. Core Features
### Feature 1 — Guided 4-Step Booking Wizard & Direct Boarding
- **Purpose**: Configure transit mode, route/duration, cabin seat vantage, and launch into cruise mode.
- **User Flow**: Step 1 (Mode) → Step 2 (Route & Radar) → Step 3 (Seat Vantage) → Step 4 (Review & Board) → Boarding Pass Tear / Direct Enter.
- **Inputs**: Transit mode, duration (15–180m), origin/destination, seat selection, focus category.
- **Outputs**: Live updated boarding pass, radar vector, and `cruise.html` session launch.
- **Acceptance Criteria**:
  - Every step has working `Next →` and `← Back` navigation.
  - Topbar `✈ Board`, Step 4 `Enter Cabin`, and ticket `Enter Cabin Directly` all enter `cruiseView`.
  - All 3 transit modes are unlocked with zero `"exclusive"` labels.
- **Edge Cases**:
  - Rapid step switching must cleanly cancel/restart the radar animation loop.
  - Exiting cruise mode must reset `#cruiseFrame` to `about:blank` to free CPU/audio.

### Feature 2 — Mystery Route Engine
- **Purpose**: Select a reachable surprise destination scaled to the chosen focus duration.
- **User Flow**: Click `Quick Mystery Voyage` (Step 1) or `Roll Mystery Route` (Step 2) → destination updates → toast notification confirms city, code, and distance.
- **Inputs**: Current departure hub, duration, transit mode.
- **Outputs**: Updated `activeFlight.destination`, radar arc, carousel scroll, and `#flylofiToast`.
- **Acceptance Criteria**:
  - Picks a destination different from the current one when candidates exist.
  - Displays visible toast confirmation immediately.
- **Edge Cases**:
  - Handles modes with smaller waypoint registries (`car`, `bus`).

### Feature 3 — Nomad Passport, FlightLog & Dispatch Journal
- **Purpose**: Local-first progression tracking and solo creator journal.
- **User Flow**: Complete a session (`flylofi-landed` message) → FlightLog entry saved → view Passport modal for miles, tier, and stamped visas.
- **Acceptance Criteria**:
  - All rendered strings from `localStorage` pass through `escapeHtml()`.

## 7. Non-Goals
The following are intentionally NOT part of this version:
- User accounts, login flows, or cloud sync.
- Backend databases (SQL/NoSQL) or server-side user storage.
- Payments, Stripe webhooks, subscriptions, or ads.
- Device GPS (`navigator.geolocation`) or third-party analytics.

## 8. MVP Scope
- **Must Have**: Multi-transit booking wizard, Great-Circle radar, Mystery Route + toast, Boarding Pass tear, `cruise.html` focus view, Passport/FlightLog, `about.html` Dispatch Journal, `privacy.html`, Android APK.
- **Nice to Have**: Additional ambient sound layers and desktop packaging (`Flylofi.exe`, Linux tarball).
- **Future**: Optional local JSON import/export for FlightLog backups.

## 9. Success Metrics
- **Primary Metrics**:
  - Zero uncaught JS exceptions in headless Edge CDP checks.
  - `200 OK` on `/`, `/about.html`, `/privacy.html`, and `/api/health` with all security headers present.
- **Secondary Metrics**:
  - Successful v2/v3 APK signature verification via `build_apk.py`.

## 10. Constraints
- **Technical**: Zero external runtime JS frameworks; static files served via Cloudflare Worker from GitHub `main`.
- **Business**: Zero monetization, zero competitor brand references or pricing comparisons.
- **Design**: Strictly human-crafted slate/gold aesthetic; zero AI design tropes (`✦`, `Space Grotesk`, nested `backdrop-filter`).
- **Privacy**: Strict anonymity (no personal name/location; icon-only GitHub profile link).

## 11. Assumptions
- Users run modern browsers supporting HTML5 Canvas, Web Audio API, and `localStorage`.

## 12. Open Questions
- None currently unresolved.

## 13. Definition of Done
The feature/product is complete when:
- [x] Requirements are implemented
- [x] Critical user flows work
- [x] Headless Edge CDP and live endpoint checks pass
- [x] `focus-flight.apk` build succeeds
- [x] Security requirements are satisfied
- [x] Documentation in `docs/` and `AGENTS.md` is updated
