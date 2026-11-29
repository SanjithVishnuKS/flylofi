# AI Coding Agent Instructions

## 1. Project Context
- **Project**: Flylofi Focus Flight
- **Purpose**: An offline-first, multi-transit focus sanctuary (Commercial Jet, Highway GT, Sleeper Coach) with tactile boarding passes, Great-Circle radar, procedural + lo-fi audio, Nomad Passport & FlightLog, and an independent Dispatch Journal.
- **Platforms**: Web PWA (Cloudflare Worker), Android APK (`focus-flight.apk`), Windows, and Linux.

## 2. Source of Truth
Before making significant changes, read the relevant files in `docs/`:
- `docs/PRD.md` — Product scope, features, and non-goals
- `docs/DESIGN_SYSTEM.md` — Visual language, typography, and strict anti-AI-trope rules
- `docs/ARCHITECTURE.md` — Client-side engine, Cloudflare Worker, APK build, and performance rules
- `docs/SECURITY.md` — Privacy guarantees, XSS escaping, headers, and secret hygiene
- `docs/TESTING.md` — Verification commands and definition of done

## 3. Non-Negotiable Rules
- **Anonymity**: Never include personal names, initials, personal email, or personal city/coordinates in any public UI or metadata. The creator profile link must show **only the GitHub SVG icon** linking to `https://github.com/SanjithVishnuKS` with zero accompanying username or label text.
- **First-Person Voice**: In `focus-flight/about.html`, always use singular first-person (`I`, `my`, `me`)—never `we` or `our`.
- **No Competitor Mentions**: Never reference competitor app names, pricing comparisons, or `"100% free"` slogans anywhere in UI copy or HTML comments.
- **File Sync**: `focus-flight/app.html`, `focus-flight/index.html`, and `focus-flight/flylofi.html` must stay identical whenever app UI/JS changes.
- **APK Sync**: Whenever `focus-flight/*.html` changes, rebuild `focus-flight.apk` via `py -3 build_apk.py` before committing.

## 4. Workflow
1. Inspect `docs/` and existing code before editing.
2. Make focused, minimal edits—reuse existing patterns.
3. Verify zero console errors and critical flows in headless Edge CDP.
4. Rebuild `focus-flight.apk` if web assets changed.
5. Update `docs/` if architecture, design rules, or scope changed.
6. Only report checks as passing after running them on the final state.
