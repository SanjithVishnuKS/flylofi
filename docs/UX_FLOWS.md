# UX Flows

## Flow 1 — Configure & Board a Focus Voyage
1. User opens `/` (`app.html`) — Step 1 displays transit options (`Flight`, `Highway GT`, `Sleeper Coach`) + `Quick Mystery Voyage`.
2. User selects a transit mode and clicks `Next: Route & Radar →`.
3. Step 2 activates radar loop, user scrubs duration (`15m–180m`) and clicks a reachable destination or `Roll Mystery Route`.
4. User clicks `Next: Cabin Vantage →` and selects an available seat on the chassis map.
5. User clicks `Next: Review & Board →` to verify itinerary.
6. User clicks `✈ Enter Cabin / Start Journey →` (or drags/taps the Boarding Pass stub, or clicks topbar `✈ Board`).
7. `#cruiseFrame` loads `cruise.html` with route/duration query params and enters `cruiseView`.
- **Success**: Timer starts, scenery animates, audio plays, and completion logs to Nomad Passport.
- **Failure / Exit**: Clicking `← Back to Ticket` resets `#cruiseFrame` to `about:blank` and returns cleanly to `homeView`.

## Flow 2 — Roll Mystery Route
1. User clicks `🎲 Quick Mystery Voyage` (Step 1) or `🎲 Roll Mystery Route` (Step 2).
2. Client filters reachable destinations from `getDepartureHub()` for current duration & mode.
3. Destination updates on radar, carousel scrolls & pulses, boarding pass updates, and `#flylofiToast` appears.
- **Empty / Edge State**: If no other destination is in pool, gracefully falls back to available candidates.

## Flow 3 — Publish & Delete in Dispatch Journal (`about.html`)
1. User navigates to `About Me` (`about.html`).
2. User selects a tag pill, enters title + dispatch body, and clicks Publish.
3. Entry is saved to `flylofi_creator_dispatches_v1` in `localStorage` and rendered with `escapeHtml()`.
4. Clicking `✕` confirms deletion and updates `localStorage`.
- **Error State**: Empty title or body prevents submission without corrupting saved entries.
