# API & Edge Worker Contracts

## Conventions
- **Base URL**: `https://focus-flight.always04king.workers.dev`
- **Authentication**: None (Public read-only PWA & static asset edge proxy)
- **Versioning**: Commit-SHA pinned GitHub upstream (`cachedSha` refreshed every 15s)
- **Error Format**: Plain-text HTTP status (`404`, `503`, `504`) or JSON on `/api/health`
- **Pagination**: None
- **Rate Limits**: Cloudflare Edge DDoS mitigation + Worker circuit breaker (`5` failures → `15s` cooldown)

## Endpoint — `GET /api/health`
- **Purpose**: Report Worker health, supported platforms, current GitHub commit SHA, and circuit breaker state.
- **Required permission**: Public
- **Path / Query parameters**: None
- **Success response**: `200 OK`
  ```json
  {
    "status": "healthy",
    "app": "Flylofi Focus Flight",
    "platforms": ["Windows", "Linux", "Android", "Web PWA"],
    "sha": "<commit-sha>",
    "circuitOpen": false,
    "timestamp": "2026-11-29T00:00:00.000Z"
  }
  ```
- **Error responses**: `503` (if degraded/circuit open)

## Endpoint — `GET /` · `GET /about.html` · `GET /privacy.html` · `GET /cruise.html`
- **Purpose**: Serve HTML pages from GitHub `focus-flight/` via `ROUTE_MAP`.
- **Caching**: `Cache-Control: no-cache, must-revalidate`
- **Security Headers**: `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: geolocation=(), camera=(), microphone=(), payment=()`, `X-XSS-Protection: 1; mode=block`.
- **Retries & Circuit Breaker**: Up to 2 retries with exponential backoff (`150ms * 2^attempt`) and `6s` timeout; `503` + `Retry-After: 15` if circuit opens; `504` on timeout.

## Endpoint — `GET /focus-flight.apk` · `GET /media/*`
- **Purpose**: Serve static audio/video/images and downloadable binaries (`Content-Disposition: attachment` for `.apk`/`.exe`/`.zip`/`.tar.gz`).
- **Caching**: `Cache-Control: public, max-age=86400, stale-while-revalidate=604800`
