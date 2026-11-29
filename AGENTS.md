# AI Coding Agent Instructions (Root)

This repository uses the structured documentation system in `/docs` as its shared source of truth.
Read `docs/AGENTS.md` and the relevant `/docs` files before making changes:

- `docs/PRD.md` — Product requirements, scope, and non-goals
- `docs/DESIGN_SYSTEM.md` — Visual tokens, typography, and anti-AI-trope rules
- `docs/ARCHITECTURE.md` — System components, performance rules, and Cloudflare Worker architecture
- `docs/DATABASE.md` — Client-side `localStorage` schema (zero backend DB)
- `docs/SECURITY.md` — Privacy, XSS escaping, edge headers, and secret hygiene
- `docs/CODE_STYLE.md` — Naming, formatting, and file sync conventions
- `docs/TESTING.md` — Verification commands and definition of done
- `docs/UX_FLOWS.md` — Critical user journeys and state handling
- `docs/API.md` — Cloudflare Worker endpoints, caching, and retry contracts
- `docs/WORKFLOW_AND_PROMPTS.md` — Copy-and-use prompts and delivery checklists

## Critical Project Invariants
- **Anonymity**: Never include personal names, initials, email, or personal location. Maker profile links must display **only** the GitHub SVG icon (`https://github.com/SanjithVishnuKS`).
- **Voice**: Use singular first-person (`I`, `my`, `me`) in `focus-flight/about.html`.
- **No Competitor Mentions**: Never mention competitor names, pricing comparisons, or `"100% free"` slogans.
- **Sync & Build**: Keep `focus-flight/app.html`, `focus-flight/index.html`, and `focus-flight/flylofi.html` byte-identical, and rebuild `focus-flight.apk` (`py -3 build_apk.py`) whenever web assets change.
