# Pawsitive Monorepo – Agent Guidelines

Welcome to the **Pawsitive** monorepo. This repository coordinates multiple independent submodules:

| Submodule | Repository | Description | Specific Agent Rules |
| :--- | :--- | :--- | :--- |
| `App/` | [pawsitive-app](https://github.com/enzomtpYT/pawsitive-app) | Mobile client (Flutter, Material You M3, SQLite) | [`App/agents.md`](App/agents.md) |
| `Backend/` | [pawsitive-backend](https://github.com/enzomtpYT/pawsitive-backend) | Cloud synchronization service (FastAPI, Python 3.12, PostgreSQL 17) | [`Backend/agents.md`](Backend/agents.md) |
| `Frontend/` | [pawsitive-frontend](https://github.com/enzomtpYT/pawsitive-frontend) | Web dashboard (React 19, M3 Web, IndexedDB) | [`Frontend/agents.md`](Frontend/agents.md) |
| `WatchApp/` | [pawsitive-watchapp](https://github.com/enzomtpYT/pawsitive-watchapp) | Wearable client | [`WatchApp/agents.md`](WatchApp/agents.md) |

---

## 1. Submodule Development Rules

1. **App Domain**: When working inside `App/`, **strictly adhere** to all rules and invariants detailed in [`App/agents.md`](App/agents.md).
2. **Backend Domain**: When working inside `Backend/`, **strictly adhere** to all rules and invariants detailed in [`Backend/agents.md`](Backend/agents.md).
3. **Frontend Domain**: When working inside `Frontend/`, **strictly adhere** to all rules and invariants detailed in [`Frontend/agents.md`](Frontend/agents.md).
4. **WatchApp Domain**: When working inside `WatchApp/`, **strictly adhere** to all rules and invariants detailed in [`WatchApp/agents.md`](WatchApp/agents.md).
5. **Git Commits**: Always commit changes inside the respective submodule first, then record the updated submodule commit pointer in the parent repository.
6. **Wear OS Companion Identity & Signing Invariant**: Both `App/` and `WatchApp/` MUST share `applicationId = "com.enzomtp.pawsitive"` (WatchApp keeps Kotlin `namespace = "party.enzomtp.pawsitive.watch"`) and MUST be signed with the **exact same Android keystore** (e.g. `~/.android/debug.keystore` for local builds, or the same production release keystore). Google Play Services Wear OS Data Layer (`DataClient`/`MessageClient`) silently drops Bluetooth sync (`/pawsitive/config`, `/pawsitive/request_config`, `/pawsitive/mood_checkin`, `/pawsitive/telemetry_relay`) if either `applicationId` or signing certificate differs.

---

## 2. Monorepo Docker Compose Stack Invariants

The stack coordinates 4 container services: `db` (PostgreSQL 17), `minio` (S3 object storage), `backend` (FastAPI + embedded static Web UI), and `gateway` (Nginx reverse proxy).

### Invariant 1: Zero Runtime Frontend Container
- **NEVER** add a standalone frontend container service to `docker-compose.yml`.
- The Web Dashboard is compiled during the multi-stage Docker build in [`Backend/Dockerfile`](Backend/Dockerfile) and mounted directly into the Backend container at `/app/static`.
- FastAPI mounts `/app/static` via `StaticFiles(html=True)` with single-page application fallback routing while strictly exempting `/api/`, `/oauth2/`, and `/health`.

### Invariant 2: Standalone Frontend Dockerfile
- Always maintain [`Frontend/Dockerfile`](Frontend/Dockerfile) as an independent multi-stage build (Node 22 + Nginx Alpine) so that users can deploy the web dashboard on an isolated CDN or separate container cluster without requiring the monorepo root.

### Invariant 3: Dual Compose Synchronization
- Primary configuration is in [`Backend/docker-compose.yml`](Backend/docker-compose.yml) (built with `context: ..`).
- Root configuration is in [`docker-compose.yml`](docker-compose.yml) (built with `context: .`).
- Whenever services, environment variables, or volume mounts are modified, **both** compose files must be kept strictly synchronized.

### Invariant 4: Reverse Proxy & Gateway Integrity
- The Nginx gateway configuration lives at [`Backend/nginx/gateway.conf`](Backend/nginx/gateway.conf).
- It must preserve:
  - WebSocket upgrade headers (`Upgrade $http_upgrade`, `Connection $connection_upgrade`)
  - Long read/send timeouts (`proxy_read_timeout 86400s;`, `proxy_send_timeout 86400s;`) to keep wearable telemetry streams open without disconnects
  - `client_max_body_size 50M;` for photo memories and JSON backups
  - Forwarded headers (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Port`)

### Invariant 5: Pre-Existing Host Reverse Proxy Support
- The gateway container defaults to port `8080` (`${GATEWAY_PORT:-8080}`) so host machines with pre-existing reverse proxies on port 80/443 do not collide.
- The backend container exposes port `8000` (`${BACKEND_PORT:-8000}`) so users can bypass the gateway container if they prefer.

---

## 3. Security, End-to-End Encryption (E2EE) & API Tokens

- **Zero-Knowledge E2EE Architecture**:
  - Client-side encryption is AES-256-GCM.
  - Data Encryption Keys (DEKs) are wrapped with PBKDF2 passphrase keys (`phrase` slot) and device-specific keys (`device:<uuid>`).
  - Server stores only wrapped blobs in `/api/v1/e2ee/slots` and never learns the user's plaintext passphrase or unencrypted sync data.
  - Overwriting an existing phrase slot returns `409 Conflict` unless explicit `force_reset=true` is provided.
  - Clients and services must never double-encrypt payloads that already contain AES-256-GCM ciphertext markers.
- **Personal Access Tokens (`paw_pat_...`)**:
  - Scoped PAT tokens use a `paw_pat_` prefix with a 12-character random prefix followed by a cryptographically secure token body.
  - Stored exclusively as SHA-256 hashes in the database.
  - **5 Primary Intent-Based Scopes**:
    - `telemetry:write`: Ingest live wearable heart rate & sensor telemetry (Smartwatches, Gadgetbridge, BLE). Zero diary access.
    - `telemetry:read`: Read live & historical heart rate data (Watchfaces, external dashboards).
    - `diary:read`: Read-only access to entries, tags, photos, and E2EE key slots.
    - `diary:sync`: Full two-way sync for entries, photos, taxonomy, settings, and E2EE key slots (Mobile and companion apps).
    - `backup:export`: Export encrypted account backup snapshots (Automated NAS/cron backups).
    - `*`: Full administrative account access (including creating/revoking tokens).
  - **Backwards-Compatible Aliases**: Legacy granular scopes (`sync:read`, `sync:write`, `heart_rate:read`, `heart_rate:write`, `backup:all`, `media:all`, `settings:all`, `e2ee:read`, `e2ee:write`, `e2ee:all`) remain mapped in `SCOPE_ALIASES` so existing tokens never break.
- **Client & Server Protocol Version Handshake Contract**:
  - Backend exposes `/health` with versioning metadata: `{"version": "1.0.0", "protocol_version": 1, "min_client_version": "1.0.0", ...}`.
  - When clients (Mobile Flutter App & Frontend Web UI) sync or load Settings, they query `/health` and compare versions.
  - Settings views must present a version footer with client version, server version, and live compatibility status indicator ("Compatible", "Update Required", "Offline / Standalone").
  - **Version Sync Invariant**: Whenever bumping the app version in `package.json` or `pubspec.yaml`, you MUST update the displayed version in the respective Settings footer (`SettingsView.tsx` for web, `settings_screen.dart` for mobile) and the internal `clientVersion` check in `syncService.ts` / `sync_service.dart`.
  - `min_client_version` bump enforces hard client upgrades when wire breaking changes occur.
- **Zero Proprietary Brand Mentions**: NEVER mention third-party streaming/telemetry brand names in any file, comment, variable name, commit message, or documentation.
- **100% Wire Protocol Compatibility**: Maintain silent wire-level compatibility for wearable streaming monitors, OSC clients, broadcast widgets, and OBS overlays:
  - WebSocket telemetry v1 & v2: `wss://<host>/api/v1/data/real_time` & `wss://<host>/api/v2/data/real_time?types=heart_rate,battery_level,ingestion_pause` (must send TRUE pre-accept HTTP `401` `7005`/`7006` and HTTP `400` `6003`/`6009` denials via `send_denial_response`, never `403`)
  - REST telemetry & stats: `GET /api/v1/data/heart_rate/latest`, `GET /api/v1/data/battery_level/latest`, `POST /api/v1/data`, `GET /api/v1/statistics?time_range=24h|7d|30d`, `GET /api/v1/profile`, `GET /api/v1/token/validate`
  - OAuth2 Authorization Server: `GET/POST /oauth2/authorize` (Implicit 1-year default TTL via `OAUTH2_IMPLICIT_TOKEN_TTL_SECONDS`, `scope` in fragment, `response_mode=web_page` with CSP-strict external `/oauth2/assets/oauth-ui.js`, privilege-isolated `pawsitive_oauth2_session` cookie, safe custom desktop deep-link schemes), RFC 8628 Device Flow (`POST /oauth2/device_authorization`, `GET/POST /oauth2/device`, `POST /oauth2/token`), and `POST /oauth2/revoke`
  - Browser & widget routes: `GET /ui/integrations` (links to `/?tab=heart_rate&hrTab=integrations`), `GET /ui/*`, `/widget/view/{id}` (served by SPA without redirect loop), and `GET /widget/{id}` → `/widget/view/{id}`
  - Host-agnostic `Backend/nginx/gateway.conf`: `server_name _;`, upstream `X-Forwarded-Proto/Host/Port` preservation maps, and `form-action` intentionally omitted on `location ^~ /oauth2/` so Chromium permits server-validated `302` redirects after POST to `localhost`/deep-links while keeping `script-src 'self'` strict
  - Full self-hosted reverse-proxy + split-DNS + local Root CA setup guide: [`docs/SOVEREIGN_TELEMETRY_DROPIN.md`](docs/SOVEREIGN_TELEMETRY_DROPIN.md)

---

## 4. Verification Checklist for Agents

Before completing any task touching the monorepo or Docker stack, execute and verify:

1. **Docker Compose Linting**:
   ```sh
   docker compose config
   docker compose -f Backend/docker-compose.yml config
   ```
2. **Backend Quality Suite**:
   ```sh
   cd Backend && uv run poe check
   ```
   *(Must pass: ruff check, ruff format, ty check, vulture deadcode, and all 60 pytest tests)*
3. **Frontend Quality Suite**:
   ```sh
   cd Frontend && npm run check
   ```
   *(Must pass: oxlint, tsc --noEmit, knip deadcode, 70 Vitest tests, and vite build)*
4. **App Quality Suite**:
   ```sh
   cd App && flutter analyze --no-fatal-infos && flutter test -j 1
   ```
   *(Must pass: flutter analyze with 0 errors/warnings, and all 102 unit/widget tests)*
