# Database & Client-Side Storage Schema

> Note: Flylofi intentionally uses **zero centralized SQL/NoSQL databases**. All persistent data is stored locally on the user's device via browser `localStorage`.

## 1. Storage Engine
- **Engine**: Browser `window.localStorage` (JSON-serialized state)
- **Hosting**: Local client sandbox (per-origin isolation)

## 2. Naming Conventions
- **Storage Keys**: `snake_case` or `camelCase` prefixed with `flylofi` (e.g., `flylofi_flight_log_v1`, `flylofiActiveFlight`).
- **JSON Fields**: `camelCase` (`transitMode`, `focusCategory`, `startedAt`).
- **Timestamps**: ISO 8601 date (`YYYY-MM-DD`) for logs or Unix epoch ms (`Date.now()`) for active sessions.

## 3. Storage Keys ("Tables")
### `flylofiActiveFlight`
- **Purpose**: Stores the currently configured or in-progress voyage passed to `cruise.html`.
- **Fields**: `transitMode`, `departure`, `destination`, `duration`, `category`, `seat`, `seatType`, `sceneImg`, `number`, `startedAt`.

### `flylofi_flight_log_v1`
- **Purpose**: Chronological array of completed voyages rendered in the Nomad Passport & FlightLog modal.
- **Fields**: `date`, `mode`, `dep`, `dest`, `seat`, `duration`, `status`.

### `flylofi_origin_mode` / `flylofi_home_base` / `flylofi_last_landed`
- **Purpose**: Remembers whether the user departs from their `Home Base` (`MAA` default) or `Last Landed` hub for continuous world tours.

### `flylofi_creator_dispatches_v1`
- **Purpose**: Stores personal Dispatch Journal posts in `about.html`.
- **Fields**: `id`, `tag`, `date`, `author`, `title`, `body`.

## 4. Relationships
- `flylofiActiveFlight.destination` → updates `flylofi_last_landed` and appends a record to `flylofi_flight_log_v1` when `flylofi-landed` fires.
- `flylofi_flight_log_v1` → aggregated client-side to compute total focus hours, nautical miles, and Nomad Passport membership tier.

## 5. Constraints
- **Required**: `dep`, `dest`, `duration` on FlightLog entries; `title` and `body` on Dispatch Journal posts.
- **Fallback**: Missing or corrupted `localStorage` JSON falls back safely to default seed entries.

## 6. Indexes
- Not applicable (`localStorage` arrays are small client-side collections read in-memory).

## 7. Data Validation
- Numeric duration coerced with `Number(row.duration) || 45`.
- All user/stored strings escaped via `escapeHtml()` before DOM insertion.

## 8. Soft Delete
- Does the system use soft deletion? **No** — Dispatch Journal deletions filter out the entry by `id` after user confirmation.

## 9. Auditing
- FlightLog entries record `date` (`YYYY-MM-DD`) and `status` (`Completed`).
- Dispatch Journal entries record `date` and `author`.

## 10. Sensitive Data
- **Sensitive fields**: None collected (no emails, passwords, GPS coordinates, or payment info).
- **Protection**: Strict client-only sandbox; zero network transmission of `localStorage` contents.

## 11. Migration Rules
- Versioned key suffixes (`_v1`) allow non-breaking schema evolution if storage formats change in future releases.

## 12. Seed Data
- `getStoredFlightLog()` provides 3 sample completed voyages (`MAA → SIN`, `SFO → MRY`, `TYO → KYO`) if `flylofi_flight_log_v1` is empty.
- `SEED_DISPATCHES` in `about.html` provides 3 initial journal entries if `flylofi_creator_dispatches_v1` is empty.
