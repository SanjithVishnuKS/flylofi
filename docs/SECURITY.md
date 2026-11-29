# Security Guidelines

## 1. Authentication
- **Authentication Provider**: None (Zero-account, offline-first architecture)
- **Methods**: Not applicable — no passwords, OAuth, or session tokens exist to steal or hijack.

## 2. Authorization
- **Roles**: Local user only (no Admin role, no privileged routes).
- **Isolation**: Data is physically isolated per user inside their own browser `localStorage` sandbox; cross-user IDOR is impossible.

## 3. Secrets
- Never hard-code credentials or API keys.
- Never commit production secrets or signing keys.
- Never expose private secrets to the client.
- Keep `flylofi-release-key.pem` and any `.env`, `.key`, `.p12`, `.keystore`, `.jks` files excluded via `.gitignore`.
- Scan Git history when auditing (`scan_secrets.py` verified 0 leaks).

## 4. Environment Variables
- **Public**: None required on frontend.
- **Private**: Cloudflare API access managed exclusively via authenticated CLI/MCP session; never embedded in repository files.

## 5. API Security (Cloudflare Worker)
- **Input validation**: Path routing checked against `ROUTE_MAP` and safe path prefixes (`/focus-flight/`, `/media/`).
- **Rate limiting**: Protected at the edge by Cloudflare DDoS/rate mitigation + Worker circuit breaker (`5` failures → `15s` cooldown).
- **CORS**: `Access-Control-Allow-Origin: *` restricted strictly to safe read methods (`GET, HEAD, OPTIONS`); zero credentialed mutation endpoints.
- **Security Headers**:
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: SAMEORIGIN` (`DENY` on `/api/health`)
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy: geolocation=(), camera=(), microphone=(), payment=()`
  - `X-XSS-Protection: 1; mode=block`

## 6. Data Protection
- **Sensitive data**: None collected (Zero-GPS, zero PII, zero analytics).
- **Encryption**: All live web traffic served over HTTPS/TLS 1.3 via Cloudflare edge.

## 7. Logging
- Never log passwords, API keys, tokens, or personal information.
- Cloudflare Worker `observability` and `logpush` are disabled (`false`) on `focus-flight`.

## 8. File Uploads
- Not applicable — no server-side file upload endpoints exist.

## 9. Security Checklist
- [x] Zero-account / zero-DB exposure verified
- [x] XSS sanitization (`escapeHtml` escaping `&`, `<`, `>`, `"`, `'`) implemented
- [x] Secrets & `.pem` files excluded in `.gitignore` and verified absent from Git history
- [x] Security headers (`nosniff`, `SAMEORIGIN`, `Permissions-Policy`, `Referrer-Policy`) active on Cloudflare Worker
- [x] Debug mode / console dumps disabled in production
- [x] Dependencies reviewed (zero third-party runtime npm dependencies)
