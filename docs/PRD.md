# Product Requirements Document — Flylofi Focus Flight

## 1. Product Overview
- **Product Name**: Flylofi Focus Flight
- **Description**: A distraction-free, multi-transit focus timer and ambient workspace built as a tactile travel experience.
- **Platforms**: Web PWA (`focus-flight.always04king.workers.dev`), Android APK (`focus-flight.apk`), Windows, and Linux.

## 2. Core Features
1. **4-Step Guided Booking Wizard**:
   - Step 1: Select Transit Mode (`Flight ✈`, `Highway GT 🚗`, `Sleeper Coach 🚌`) + `Quick Mystery Voyage` shortcut. All modes are unlocked (no `"exclusive"` or `"coming soon"` locks).
   - Step 2: Plot Route & Tactical Radar (15–180 min duration scrubber, Great-Circle radar canvas, destination carousel, and `Roll Mystery Route` with toast confirmation).
   - Step 3: Select Cabin Seat Vantage Point (mapped to distinct photorealistic scenes).
   - Step 4: Review itinerary + direct `Enter Cabin / Start Journey` launch.
2. **Tactile Boarding Pass**:
   - Drag-to-tear perforated stub with synthesized paper-rip audio, haptic feedback, and direct-board fallback buttons (`✈ Board` in topbar, `Enter Cabin Directly` on pass).
3. **Cruise Sanctuary (`cruise.html`)**:
   - Fullscreen ambient view, multi-stage journey progress, procedural Web Audio noise + lo-fi streams, and automatic landing logging.
4. **Nomad Passport & FlightLog**:
   - Client-side `localStorage` persistence (`flylofi_flight_log_v1`) tracking voyages, nautical miles, stamped visas, and membership tiers (Bronze Scout → Silver Aviator → Gold Commander → Obsidian Fleet Master).
5. **About & Dispatch Journal (`about.html`)**:
   - Solo creator essays written in first-person (`I` / `my`) plus a local Dispatch Journal for publishing and deleting journal entries.

## 3. Non-Goals (Intentional Exclusions)
- No user accounts, logins, or centralized backend database.
- No subscriptions, paywalls, or advertisements.
- No GPS/location permission requests or analytics trackers.
- No competitor comparisons or brand references.
