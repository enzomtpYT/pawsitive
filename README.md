# Pawsitive 🛡️

[![Architecture](https://img.shields.io/badge/Architecture-Local--First%20%2B%20LWW%20Sync-003B57)](https://github.com/enzomtpYT/pawsitive)
[![Docker Compose](https://img.shields.io/badge/Stack-PostgreSQL%2017%20%2B%20FastAPI%20%2B%20MinIO%20%2B%20Nginx-2496ED?logo=docker&logoColor=white)](https://docker.com)
[![License](https://img.shields.io/badge/License-Proprietary-red)]()

> Unified, private health tracking ecosystem coordinating offline-first mobile applications, wearable biometric streaming, local-first web dashboards, and self-hosted cloud synchronization with zero third-party telemetry.

> [!WARNING]
> **AI-Generated ("Vibecoded") Software:** This project has been heavily vibecoded with AI assistance. It has **not** undergone a formal security audit and may contain bugs, architectural flaws, or security vulnerabilities. Use at your own risk and review the code before relying on it in production or with sensitive data.

---

## 1. Monorepo Architecture & Submodules

Pawsitive coordinates multiple independent git repositories wired in as **git submodules**:

| Path | Repository | Technology Stack | Purpose |
| :--- | :--- | :--- | :--- |
| [`App/`](App/) | [pawsitive-app](https://github.com/enzomtpYT/pawsitive-App) | Flutter 3.32+, Material You M3, SQLite | Offline-first mobile client for Android & iOS |
| [`Backend/`](Backend/) | [pawsitive-backend](https://github.com/enzomtpYT/pawsitive-Backend) | FastAPI, Python 3.12, SQLAlchemy, PostgreSQL 17 | Core synchronization hub, media storage, auth & biometric streaming |
| [`Frontend/`](Frontend/) | [pawsitive-frontend](https://github.com/enzomtpYT/pawsitive-Frontend) | React 19, TypeScript, Material Web (M3), IndexedDB | Web dashboard with local-first IndexedDB journal & live telemetry |
| [`WatchApp/`](WatchApp/) | [pawsitive-watchapp](https://github.com/enzomtpYT/pawsitive-WatchApp) | Wearable SDK | Wearable companion for continuous heart rate and biometric sampling |

---

## 2. System Topology

```mermaid
graph TD
    subgraph Clients ["Clients & Telemetry Sources"]
        MobileApp["Mobile App (Flutter + SQLite)"]
        WebDashboard["Web Dashboard (React 19 + IndexedDB)"]
        Wearable["Wearable / OBS Live Biometrics"]
    end

    subgraph HostEnvironment ["Host Network"]
        HostProxy["Optional Existing Host Proxy (Nginx / Traefik / Caddy)"]
    end

    subgraph DockerCompose ["Pawsitive Unified Stack"]
        Gateway["Gateway Proxy (Nginx on :8080)"]

        subgraph BackendContainer ["Backend Container (Self-Contained FastAPI)"]
            StaticUI["FastAPI StaticFiles (Serves Web Dashboard SPA at /)"]
            APIEngine["Core REST API (/api/v1/*, /health, /oauth2/*)"]
            WSEngine["WebSocket Stream Engine (/api/v1/data/real_time)"]
        end

        DB[("PostgreSQL 17 (postgres:5432)")]
        MinIO[("MinIO S3 Storage (minio:9000 / console:9001)")]
    end

    Clients -->|"Direct or via SSL"| HostProxy
    Clients -.->|"Direct :8080"| Gateway
    HostProxy -->|"proxy_pass :8080"| Gateway
    HostProxy -.->|"Direct :8000 (Bypass Gateway)"| BackendContainer

    Gateway -->|"Reverse Proxy All Traffic"| BackendContainer

    BackendContainer -->|"Asyncpg Connection Pool"| DB
    BackendContainer -->|"Boto3 S3 Client (Optional)"| MinIO
    MinIO -.->|"Console :9001"| Clients
```

---

## 3. Key Stack Highlights

1. **Zero Runtime Frontend Container**:
   - The React Web Dashboard is compiled via a multi-stage Docker build inside [`Backend/Dockerfile`](Backend/Dockerfile) and mounted directly into the FastAPI backend container (`/app/static`).
   - FastAPI serves the compiled SPA at `/` with automatic single-page application fallback routing while strictly exempting `/api/`, `/oauth2/`, and `/health`.
2. **Standalone Frontend Build Available**:
   - For isolated CDN or Kubernetes deployments, [`Frontend/Dockerfile`](Frontend/Dockerfile) provides an independent multi-stage Node 22 + Nginx Alpine build.
3. **Flexible Reverse Proxy Integration**:
   - Includes a built-in Nginx gateway on `${GATEWAY_PORT:-8080}` configured with WebSocket streaming support (`proxy_read_timeout 86400s;`).
   - Can run standalone or sit cleanly behind pre-existing host reverse proxies (Host Nginx, Traefik, Caddy, Cloudflare Tunnel).
4. **Zero-Knowledge End-to-End Encryption (E2EE)**:
   - Full AES-256-GCM client-side encryption. Plaintext is never stored on the server.
   - Passphrase-wrapped Data Encryption Keys (PBKDF2) and device enrollment slots (`/api/v1/e2ee/slots`) allow seamless cross-device synchronization without vendor escrow.
5. **Sovereign Biometric & Wearable Wire Compatibility**:
   - Full drop-in OAuth2 (Implicit + `response_mode=web_page`, Auth Code + PKCE, RFC 8628 Device Flow), REST, and WebSocket v1/v2 compatibility for wearable streaming, OSC tools, broadcast widgets, and OBS overlays (`wss://<host>/api/v1/data/real_time`, `wss://<host>/api/v2/data/real_time`, `/api/v1/data`, `/api/v1/data/heart_rate/latest`, `/api/v1/statistics`, `/api/v1/token/validate`, `/oauth2/authorize`, `/oauth2/device_authorization`, `/oauth2/token`, `/oauth2/revoke`).
   - See the complete step-by-step setup guide (private Root CA, Nginx/NPMplus TLS vhost, NetBird/AdGuard split-DNS, and client CA trust): **[Sovereign Self-Hosted Telemetry Drop-In Guide](docs/SOVEREIGN_TELEMETRY_DROPIN.md)**.
6. **Scoped Personal Access Tokens (`paw_pat_...`)**:
   - Cryptographically hashed API tokens (SHA-256) with 5 intent-based scopes (`telemetry:write`, `telemetry:read`, `diary:read`, `diary:sync`, `backup:export`, and full access `*`).
   - Ensures strict least privilege (e.g. smartwatches get `telemetry:write` and cannot read or tamper with diary entries) with 100% backward compatibility for legacy granular scopes.
7. **Protocol Versioning & Client Compatibility Contract**:
   - Backend `/health` endpoint exposes `version`, integer `protocol_version`, and `min_client_version`.
   - Mobile and Web Settings views display live version footers with real-time compatibility indicators ("Compatible", "Update Required", "Offline / Standalone"), preventing silent protocol drift.

---

## 4. Quick Start (Running the Stack)

### Prerequisites
- Docker Engine 24.0+ & Docker Compose v2.20+
- Git

### 1. Clone with Submodules

```sh
git clone --recurse-submodules https://github.com/enzomtpYT/pawsitive.git
cd pawsitive
```

If already cloned without submodules:
```sh
git submodule update --init --recursive
```

### 2. Configure Environment

```sh
cp Backend/.env.example Backend/.env
cp Backend/.env.example .env
```

Review and adjust settings in `.env` (database credentials, JWT secret, OAuth credentials).

### 3. Build & Launch

```sh
docker compose up -d --build
```

### 4. Access Services

| Service | URL | Credentials / Notes |
| :--- | :--- | :--- |
| **Web Dashboard & API Gateway** | [http://localhost:8080](http://localhost:8080) | Default single entrypoint |
| **Direct Backend API** | [http://localhost:8000](http://localhost:8000) | Bypasses gateway |
| **Backend API Health Check** | [http://localhost:8080/health](http://localhost:8080/health) | `{"status":"healthy",...}` |
| **Interactive OpenAPI Docs** | [http://localhost:8080/docs](http://localhost:8080/docs) | Swagger UI |
| **MinIO Object Storage Console** | [http://localhost:9001](http://localhost:9001) | Default: `minioadmin` / `minioadmin` |

---

## 5. Pre-Existing Host Reverse Proxy Integration

If you run your own reverse proxy on the host machine handling SSL certificates (e.g. Host Nginx on port 80/443), integrate the stack using either of the following approaches:

### Option A: Route to the Stack Gateway (Recommended)

Forward traffic to the gateway port (`8080`):

```nginx
server {
    listen 443 ssl http2;
    server_name health.yourdomain.com;

    # SSL certificates...
    ssl_certificate /etc/letsencrypt/live/health.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/health.yourdomain.com/privkey.pem;

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;

        # WebSocket support (vital for real-time biometric streaming)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Standard reverse proxy headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Extended timeouts for telemetry streams
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
        proxy_buffering off;
    }
}
```

### Option B: Direct Route to Backend Container

If you prefer not running the stack's `gateway` container, you can stop the gateway and point your host proxy directly at `http://127.0.0.1:8000`:

```nginx
location / {
    proxy_pass http://127.0.0.1:8000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    client_max_body_size 50M;
    proxy_read_timeout 86400s;
    proxy_send_timeout 86400s;
}
```

---

## 6. Port & Environment Reference

All ports and services can be customized in `.env`:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `GATEWAY_PORT` | `8080` | Host port mapped to Nginx gateway |
| `BACKEND_PORT` | `8000` | Host port mapped to FastAPI backend |
| `POSTGRES_PORT` | `5432` | Host port mapped to PostgreSQL |
| `S3_PORT` | `9000` | Host port mapped to MinIO S3 API |
| `MINIO_CONSOLE_PORT` | `9001` | Host port mapped to MinIO Web Console |
| `STORAGE_BACKEND` | `local` | `local` (filesystem volume) or `s3` (MinIO/R2) |
| `JWT_SECRET_KEY` | *(random)* | 64-char secret key for JWT access tokens |
| `VOIDAUTH_BASE_URL` | *(optional)* | Self-hosted VoidAuth OIDC provider URL |
| `OAUTH2_IMPLICIT_TOKEN_TTL_SECONDS` | `31536000` | Default TTL (1 year) for OAuth2 Implicit & Device Flow tokens |
| `OAUTH_ALLOWED_REDIRECT_HOSTS` | `["localhost","127.0.0.1"]` | Allowed HTTP/HTTPS redirect hosts for OAuth2 authorization |

---

## 7. Working with Submodules

When developing across submodules, make changes and commit inside the individual submodule first, then record the new commit pointer in the monorepo root:

```sh
# 1. Make changes inside a submodule
cd Backend
git add -A
git commit -m "feat(sync): add batch conflict resolution"
git push origin main

# 2. Return to root and update submodule pointer
cd ..
git add Backend
git commit -m "chore: bump Backend submodule pointer"
git push origin main
```

---

## 8. Cross-Repository Verification

Before pushing changes, run the quality verification suite across all submodules:

```sh
# Backend verification (lint, format, ty typecheck, vulture deadcode, 60 pytest tests)
cd Backend && uv run poe check && cd ..

# Frontend verification (oxlint, tsc, knip deadcode, 70 Vitest tests, vite build)
cd Frontend && npm run check && cd ..

# App verification (flutter analyze, 102 Flutter unit/widget tests)
cd App && flutter analyze --no-fatal-infos && flutter test -j 1 && cd ..

# Validate Docker Compose configurations
docker compose config
docker compose -f Backend/docker-compose.yml config
```
