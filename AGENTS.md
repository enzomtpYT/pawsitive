# HealthPlatform Monorepo – Agent Guidelines

Welcome to the **HealthPlatform** monorepo. This repository coordinates multiple independent submodules:

| Submodule | Repository | Description | Specific Agent Rules |
| :--- | :--- | :--- | :--- |
| `App/` | [HealthPlatform-App](https://github.com/enzomtpYT/HealthPlatform-App) | Mobile client (Flutter, Material You M3, SQLite) | [`App/agents.md`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/App/agents.md) |
| `Backend/` | [HealthPlatform-Backend](https://github.com/enzomtpYT/HealthPlatform-Backend) | Cloud synchronization service (FastAPI, Python 3.12, PostgreSQL 17) | [`Backend/agents.md`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/Backend/agents.md) |
| `Frontend/` | [HealthPlatform-Frontend](https://github.com/enzomtpYT/HealthPlatform-Frontend) | Web dashboard (React 19, M3 Web, IndexedDB) | [`Frontend/agents.md`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/Frontend/agents.md) |
| `WatchApp/` | [HealthPlatform-WatchApp](https://github.com/enzomtpYT/HealthPlatform-WatchApp) | Wearable client | See `WatchApp/` |

---

## 1. Submodule Development Rules

1. **App Domain**: When working inside `App/`, **strictly adhere** to all rules and invariants detailed in [`App/agents.md`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/App/agents.md).
2. **Backend Domain**: When working inside `Backend/`, **strictly adhere** to all rules and invariants detailed in [`Backend/agents.md`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/Backend/agents.md).
3. **Frontend Domain**: When working inside `Frontend/`, **strictly adhere** to all rules and invariants detailed in [`Frontend/agents.md`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/Frontend/agents.md).
4. **Git Commits**: Always commit changes inside the respective submodule first, then record the updated submodule commit pointer in the parent repository.

---

## 2. Monorepo Docker Compose Stack Invariants

The stack coordinates 4 container services: `db` (PostgreSQL 17), `minio` (S3 object storage), `backend` (FastAPI + embedded static Web UI), and `gateway` (Nginx reverse proxy).

### Invariant 1: Zero Runtime Frontend Container
- **NEVER** add a standalone frontend container service to `docker-compose.yml`.
- The Web Dashboard is compiled during the multi-stage Docker build in [`Backend/Dockerfile`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/Backend/Dockerfile) and mounted directly into the Backend container at `/app/static`.
- FastAPI mounts `/app/static` via `StaticFiles(html=True)` with single-page application fallback routing while strictly exempting `/api/`, `/oauth2/`, and `/health`.

### Invariant 2: Standalone Frontend Dockerfile
- Always maintain [`Frontend/Dockerfile`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/Frontend/Dockerfile) as an independent multi-stage build (Node 22 + Nginx Alpine) so that users can deploy the web dashboard on an isolated CDN or separate container cluster without requiring the monorepo root.

### Invariant 3: Dual Compose Synchronization
- Primary configuration is in [`Backend/docker-compose.yml`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/Backend/docker-compose.yml) (built with `context: ..`).
- Root configuration is in [`docker-compose.yml`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/docker-compose.yml) (built with `context: .`).
- Whenever services, environment variables, or volume mounts are modified, **both** compose files must be kept strictly synchronized.

### Invariant 4: Reverse Proxy & Gateway Integrity
- The Nginx gateway configuration lives at [`Backend/nginx/gateway.conf`](file:///d:/enzomtp/Desktop/Code/Applis/HealthPlatform/Backend/nginx/gateway.conf).
- It must preserve:
  - WebSocket upgrade headers (`Upgrade $http_upgrade`, `Connection $connection_upgrade`)
  - Long read/send timeouts (`proxy_read_timeout 86400s;`, `proxy_send_timeout 86400s;`) to keep wearable telemetry streams open without disconnects
  - `client_max_body_size 50M;` for photo memories and JSON backups
  - Forwarded headers (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Port`)

### Invariant 5: Pre-Existing Host Reverse Proxy Support
- The gateway container defaults to port `8080` (`${GATEWAY_PORT:-8080}`) so host machines with pre-existing reverse proxies on port 80/443 do not collide.
- The backend container exposes port `8000` (`${BACKEND_PORT:-8000}`) so users can bypass the gateway container if they prefer.

---

## 3. Strict Brand Anonymity & Wire Compatibility

- **Zero Proprietary Brand Mentions**: NEVER mention third-party streaming/telemetry brand names in any file, comment, variable name, commit message, or documentation.
- **100% Wire Protocol Compatibility**: Maintain silent wire-level compatibility for wearable streaming monitors, broadcast widgets, and OBS overlays:
  - WebSocket telemetry: `ws://<host>/api/v1/data/real_time?access_token=<token>`
  - Latest heart rate: `GET /api/v1/data/heart_rate/latest`
  - Telemetry ingestion: `POST /api/v1/data`
  - Token validation: `GET /api/v1/token/validate`
  - OAuth2 revocation: `POST /oauth2/revoke`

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
   *(Must pass: ruff check, ruff format, ty check, vulture deadcode, and all pytest tests)*
3. **Frontend Quality Suite**:
   ```sh
   cd Frontend && npm run check
   ```
   *(Must pass: oxlint, tsc --noEmit, knip deadcode, and vite build)*
