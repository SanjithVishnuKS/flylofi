# Security Guidelines — Flylofi Focus Flight

## 1. Threat Model & Data Isolation
- **Zero-Account / Zero-DB**: No passwords, JWTs, OAuth tokens, or centralized database exist. All FlightLog, passport, and Dispatch Journal entries are stored locally in the user's browser (`localStorage`).
- **Zero-GPS Privacy**: Distance and range calculations use Great-Circle spherical trigonometry against static airport/waypoint coordinates—never `navigator.geolocation`.

## 2. XSS & Input Sanitization
- All user-supplied or `localStorage`-derived strings rendered into HTML (`about.html` Dispatch Journal, `app.html` FlightLog table) must pass through `escapeHtml()` escaping `&`, `<`, `>`, `"`, and `'`.
- Toast notifications (`showFlylofiToast`) and text labels should prefer `textContent` or escaped values. Never use `eval()` or `document.write()`.

## 3. Edge Security Headers (Cloudflare Worker)
Every response from `focus-flight` must include:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN` (`DENY` on `/api/health`)
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: geolocation=(), camera=(), microphone=(), payment=()`
- `X-XSS-Protection: 1; mode=block`
- `Access-Control-Allow-Methods: GET, HEAD, OPTIONS` (read-only static assets; no credentialed mutations)

## 4. Secrets & Repository Hygiene
- Never commit `.env`, `.pem`, `.key`, `.p12`, `.keystore`, or `.jks` files (enforced in `.gitignore`).
- Keep `flylofi-release-key.pem` and local test/scratch scripts untracked.
- No third-party cloud API keys exist in client-side code.
