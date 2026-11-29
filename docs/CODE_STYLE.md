# Code Style & Conventions

## 1. General Principles
- Prefer readable, dependency-free vanilla code.
- Keep functions focused and single-purpose.
- Avoid unnecessary abstractions or over-engineered frameworks.
- Reuse existing helpers (`$()`, `escapeHtml()`, `showFlylofiToast()`, `playHapticClick()`).
- Prefer consistency across `app.html`, `about.html`, `cruise.html`, and `privacy.html`.

## 2. Naming
- **CSS Classes**: `kebab-case` (`.transit-experience-card`, `.flylofi-toast`, `.matrix-card`).
- **Functions**: `camelCase` (`pickMysteryRoute`, `goToCustomStep`, `startRadarLoop`, `escapeHtml`).
- **Variables**: `camelCase` (`activeFlight`, `currentTransitMode`, `radarAnimFrame`).
- **Constants**: `UPPER_SNAKE_CASE` (`TRANSIT_CONFIG`, `AIRPORT_REGISTRY`, `FLIGHT_LOG_KEY`).
- **Files**: `kebab-case` (`cruise-enhancements.js`, `build_apk.py` for Python tooling).

## 3. Folder Structure
- Keep deployable web & APK assets inside `focus-flight/`.
- Keep documentation inside `docs/` and root `AGENTS.md`.
- Keep local verification/scratch scripts untracked via `.gitignore`.

## 4. Imports
- No bundler imports; keep HTML pages self-contained or referencing local relative assets (`cruise-enhancements.js`, `app-controls.js`).

## 5. Components & UI Modules
- Each wizard step (`#wizardStep1`–`#wizardStep4`) manages its own controls and updates shared `activeFlight` state via `updateWizardSummaries()` and `updateLiveBoardingPass()`.

## 6. Functions
- Functions should do one logical thing, handle missing DOM nodes safely (`if (!el) return;`), and avoid layout thrashing inside high-frequency listeners (`mousemove`, `rAF`).

## 7. Error Handling
- **Use**: `try { ... } catch (e) {}` around `localStorage`, Web Audio API, and `navigator.vibrate` calls; explicit `AbortSignal.timeout()` + `fetchWithRetry()` in the Cloudflare Worker.
- **Do not**: Leave unhandled promise rejections or silent blank screens on radar canvas errors.

## 8. Comments
- Explain **why** something exists (e.g., why `backdrop-filter` is disabled, why `getBoundingClientRect` is cached on `mouseenter`, why `#cruiseFrame` starts as `about:blank`).
- Avoid comments that merely repeat obvious code.

## 9. Logging
- Keep production browser console clean (zero debug spam or `console.log` dumps).

## 10. Formatting
- UTF-8 encoding (`encoding='utf-8'` in all Python file writes — never UTF-16 BOM).
- 2-space indentation in HTML/CSS/JS; 4-space indentation in Python scripts.

## 11. Do
- Reuse existing patterns and `docs/` rules.
- Keep changes focused and surgical (never use greedy multiline regexes on HTML).
- Sync `app.html` → `index.html` and `flylofi.html` and rebuild `focus-flight.apk`.

## 12. Don't
- Don't re-introduce AI design tropes (`✦`, `Space Grotesk`, prose `—`, nested `backdrop-filter`, 3-column bento cards).
- Don't expose personal names, locations, or competitor comparisons.
- Don't change unrelated files.
