# AI Coding Agent Instructions

## 1. Project Context
- **Project**: Flylofi Focus Flight
- **Purpose**: Offline-first, multi-transit focus sanctuary (Commercial Jet, Highway GT, Sleeper Coach) with tactile boarding passes, Great-Circle radar, procedural + lo-fi audio, Nomad Passport & FlightLog, and an independent Dispatch Journal.
- **Primary Users**: Solo builders, students, and deep-focus workers across Web, Android, Windows, and Linux.

## 2. Source of Truth
Before significant changes, read relevant documentation inside `/docs`.
Core documentation:
- `PRD.md`
- `DESIGN_SYSTEM.md`
- `ARCHITECTURE.md`
- `DATABASE.md`
- `SECURITY.md`
- `CODE_STYLE.md`
- `TESTING.md`
- `UX_FLOWS.md`
- `API.md`
- `WORKFLOW_AND_PROMPTS.md`
Do not contradict these documents without first identifying the conflict.

## 3. General Rules
- Understand existing code before modifying it.
- Reuse existing components and utilities (`$()`, `escapeHtml()`, `showFlylofiToast()`).
- Follow the design system (no `✦`, no `Space Grotesk`, no liquid glass stacking, no 3-col bento grid, no prose `—`).
- Follow the architecture (lazy `#cruiseFrame`, step-aware cached radar, `mouseenter`-cached rect).
- Follow localStorage schema conventions (`DATABASE.md`).
- Follow security requirements (`escapeHtml()`, edge headers, zero GPS).
- Follow coding conventions (UTF-8, surgical edits, sync `app.html`/`index.html`/`flylofi.html`, rebuild `focus-flight.apk`).
- Do not invent business requirements, pricing, or competitor comparisons.
- Do not expose secrets or personal identity/location (icon-only GitHub link).
- Avoid unnecessary dependencies and unrelated changes.

## 4. Planning
Before implementing a non-trivial task:
1. Inspect relevant documentation in `/docs`
2. Inspect relevant code
3. Identify affected files
4. Identify dependencies (e.g., `app.html` sync targets & `build_apk.py`)
5. Identify storage/worker changes
6. Identify tests required
7. Create a concise implementation plan

## 5. Implementation
- Make focused changes
- Reuse established patterns
- Preserve existing behavior
- Avoid unnecessary rewrites
- Keep code maintainable

## 6. Validation
After implementation:
1. Run tests (`dump_console.py`, `test_mystery_wizard.py`)
2. Run build (`py -3 build_apk.py`)
3. Verify live Cloudflare endpoints (`/`, `/about.html`, `/privacy.html`, `/api/health`)
4. Review changed files (`git status`, `git diff`)
5. Check for unintended changes

## 7. Documentation
Update documentation when implementation changes:
- Product behavior
- Architecture
- Storage schema
- API/Worker contracts
- Security rules
- Coding conventions

## 8. Conflict Handling
If requirements conflict:
Do not guess. Identify the conflict and ask for clarification.

## 9. Completion Criteria
A task is complete only when:
- Requirements are satisfied
- Tests pass
- Build succeeds
- No unintended files changed
- Security rules are respected
- Documentation is updated when necessary
