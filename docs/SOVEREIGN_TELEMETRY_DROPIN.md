# Sovereign Self-Hosted Telemetry Drop-In Guide

Pawsitive's backend implements a complete, wire-compatible **OAuth2 + REST + WebSocket v1/v2** telemetry server so desktop OSC tools, VRChat overlays, OBS widgets, mods, and third-party biometric clients can talk directly to your self-hosted Pawsitive instance over your private mesh VPN (e.g., NetBird, Tailscale, WireGuard) with zero third-party cloud dependency.

> **Note**: All hostnames and IPs below (`telemetry.example.com`, `100.64.0.10`, `8080`) are **generic placeholders**. Substitute the exact domain your client expects, your mesh VPN proxy IP, and your Pawsitive `GATEWAY_PORT`.

---

## 1. Architecture Overview

```mermaid
flowchart LR
    Client["Desktop / OSC / Mod Client\n(Windows / Linux)"]
    DNS["Mesh VPN Split-DNS\n(NetBird Custom Zone / AdGuard)"]
    Proxy["Host TLS Reverse Proxy\n(NPMplus / Nginx / Caddy)\nLocal Private Root CA"]
    Gateway["Pawsitive Nginx Gateway\n(127.0.0.1:8080)"]
    Backend["Pawsitive FastAPI + Embedded Web UI\n(/oauth2/*, /api/v1/*, /api/v2/*, /ui/*)"]

    Client -. "DNS lookup:\ntelemetry.example.com\ndev.telemetry.example.com" .-> DNS
    DNS -. "A -> 100.64.0.10" .-> Client
    Client -->|"HTTPS / WSS (443)\ntrusted via Local Root CA"| Proxy
    Proxy -->|"HTTP + WS Upgrade\nX-Forwarded-Proto/Host"| Gateway
    Gateway --> Backend
```

### Supported Wire-Compatible Endpoints

| Capability | Endpoint | Notes |
| :--- | :--- | :--- |
| **OAuth2 Implicit Grant** | `GET/POST /oauth2/authorize` | Echoes `scope` & `expires_in` (default 1 year) in redirect fragment; supports `response_mode=web_page` for manual token copy |
| **OAuth2 Auth Code (+ PKCE)** | `GET/POST /oauth2/authorize` → `POST /oauth2/token` | Supports `S256` & `plain` PKCE and `refresh_token` rotation |
| **OAuth2 Device Flow (RFC 8628)** | `POST /oauth2/device_authorization` → `GET/POST /oauth2/device` → `POST /oauth2/token` | For games, mods, and headless clients (`grant_type=urn:ietf:params:oauth:grant-type:device_code`) |
| **Token Validation & Revocation** | `GET /api/v1/token/validate`, `POST /oauth2/revoke` | Returns `token`, `client_id`, `expires_in`, `profile_id`, `scopes` |
| **Live WebSocket v1** | `wss://<api-host>/api/v1/data/real_time` | Supports `?access_token=`, `Authorization: Bearer`, `response_mode=text_plain_only_heart_rate`; pre-accept HTTP `401`/`400` denials |
| **Live WebSocket v2** | `wss://<api-host>/api/v2/data/real_time?types=heart_rate,battery_level,ingestion_pause` | Typed event stream with per-type scope checks & pre-accept HTTP `401`/`400` denials |
| **REST Telemetry & Stats** | `POST /api/v1/data`, `GET /api/v1/data/heart_rate/latest`, `GET /api/v1/data/battery_level/latest`, `GET /api/v1/statistics?time_range=24h\|7d\|30d`, `GET /api/v1/profile` | Standard JSON & plain-text responses + `error_code`/`error_message` envelopes |
| **Browser UI & OBS Widgets** | `GET /ui/integrations`, `GET /widget/view/{id}` | Post-OAuth confirmation landing page + Web Dashboard **`Heart Rate → Integrations`** tab |

---

## 2. Backend Environment Configuration

In your `.env` file (both root and `Backend/.env` if running standalone):

```env
# Default lifetime for OAuth2 Implicit & Device Flow tokens (seconds).
# 31536000 = 1 year (recommended for desktop apps without refresh tokens).
OAUTH2_IMPLICIT_TOKEN_TTL_SECONDS=31536000

# JSON list of allowed HTTP/HTTPS OAuth2 redirect hosts.
# localhost, 127.0.0.1, and safe custom desktop deep-link schemes (e.g. app://callback)
# are permitted automatically.
OAUTH_ALLOWED_REDIRECT_HOSTS=["localhost","127.0.0.1"]
```

Rebuild and apply database migrations if upgrading an existing deployment:

```bash
docker compose up -d --build backend gateway
docker compose exec -T backend /app/.venv/bin/alembic upgrade head
```

*(If your existing PostgreSQL database was initialized prior to Alembic tracking and already contains the `oauth_device_codes` table created on startup, run `/app/.venv/bin/alembic stamp head` once.)*

---

## 3. Generate a Local Private Root CA & Wildcard Certificate

Because external clients connect over `https://` and `wss://` with strict TLS verification, create a private Root CA on your admin machine and sign an 825-day leaf certificate covering both the apex domain and wildcard subdomains (`*.telemetry.example.com`).

> **Security**: Store the CA outside any git repository (for example `~/.local/share/pawsitive-ca/` with `chmod 700`). **Never distribute `pawsitive-local-ca.key` or `leaf.key`** — client devices only receive the public `pawsitive-local-ca.crt`.

```bash
CA_DIR="${HOME}/.local/share/pawsitive-ca"
mkdir -p "$CA_DIR" && chmod 700 "$CA_DIR"
cd "$CA_DIR"

DOMAIN="telemetry.example.com"

# 1. Generate Private Root CA (RSA 4096, 10-year validity)
openssl req -x509 -new -nodes -newkey rsa:4096 -sha256 -days 3650 \
  -subj "/CN=Pawsitive Local Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -keyout pawsitive-local-ca.key -out pawsitive-local-ca.crt
chmod 600 pawsitive-local-ca.key

# 2. Generate Wildcard Leaf Certificate (825 days for Windows/Chromium compatibility)
cat > leaf-ext.cnf <<EOF
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:${DOMAIN},DNS:*.${DOMAIN}
EOF

openssl req -new -nodes -newkey rsa:2048 -subj "/CN=${DOMAIN}" -keyout leaf.key -out leaf.csr
chmod 600 leaf.key
openssl x509 -req -in leaf.csr -CA pawsitive-local-ca.crt -CAkey pawsitive-local-ca.key \
  -CAcreateserial -out leaf.crt -days 825 -sha256 -extfile leaf-ext.cnf

cat leaf.crt pawsitive-local-ca.crt > fullchain.pem
rm -f leaf.csr leaf-ext.cnf

# Verify chain & SANs
openssl verify -CAfile pawsitive-local-ca.crt leaf.crt
openssl x509 -in leaf.crt -noout -subject -ext subjectAltName -dates
```

---

## 4. Configure Your Host TLS Reverse Proxy

Pawsitive's built-in gateway (`Backend/nginx/gateway.conf`) uses `server_name _;` and preserves upstream `X-Forwarded-Proto`, `X-Forwarded-Host`, and `X-Forwarded-Port` headers automatically.

### Option A — Nginx Proxy Manager / NPMplus (UI)
1. **Certificates → Add Custom Certificate**:
   - Name: `Pawsitive Telemetry Drop-In`
   - Certificate: `fullchain.pem` (or `leaf.crt` + Intermediate `pawsitive-local-ca.crt`)
   - Certificate Key: `leaf.key`
2. **Hosts → Proxy Hosts → Add Proxy Host**:
   - **Domain Names**: `telemetry.example.com`, `dev.telemetry.example.com`
   - **Forward Scheme / Hostname / Port**: `http` / `127.0.0.1` / `8080` *(your `GATEWAY_PORT`)*
   - **Websockets Support**: **ON**
   - **Block Common Exploits**: **OFF** *(prevents false positives on `redirect_uri=http://localhost:...`)*
   - **SSL**: Select your Custom Certificate, **Force SSL = ON**, **HTTP/2 = ON**, **HSTS = OFF**
   - **Advanced**:
     ```nginx
     proxy_read_timeout 86400s;
     proxy_send_timeout 86400s;
     proxy_buffering off;
     proxy_set_header X-Forwarded-Proto $scheme;
     proxy_set_header X-Forwarded-Host $host;
     proxy_set_header X-Forwarded-Port $server_port;
     ```

### Option B — NPMplus Persistent Custom Nginx Config (Workaround for UI Validator Bugs)
If your NPMplus build hits a bug uploading custom certificates through the UI, place the certificate directly in NPMplus's persistent `/data/tls/custom/` volume and add a server block in `/data/custom_nginx/http.conf` (persists across container restarts and updates):

```nginx
# /data/custom_nginx/http.conf inside the NPMplus container
server {
    server_name telemetry.example.com *.telemetry.example.com;

    listen 0.0.0.0:80;
    listen [::]:80;

    return 301 https://$host$request_uri;
}

server {
    server_name telemetry.example.com *.telemetry.example.com;

    listen unix:/run/nginx.sock;
    listen 0.0.0.0:443 ssl;
    listen [::]:443 ssl;

    ssl_certificate /data/tls/custom/pawsitive-local/fullchain.pem;
    ssl_certificate_key /data/tls/custom/pawsitive-local/privkey.pem;

    client_max_body_size 50M;

    location / {
        include proxy-headers.conf;
        proxy_set_header Accept-Encoding "";
        proxy_set_header X-Forwarded-Port 443;

        proxy_http_version 1.1;
        proxy_request_buffering off;
        proxy_buffering off;
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;

        proxy_pass http://127.0.0.1:8080$request_uri;
    }
}
```

Validate and reload inside the NPMplus container:

```bash
docker exec <npm-container> nginx -tq && docker exec <npm-container> nginx -s reload
```

---

## 5. Configure Split-DNS Over Your Mesh VPN

### Option A — NetBird Custom DNS Zones (Recommended for VPN-Scoped Routing)
In your NetBird dashboard (**DNS → Zones → Add Zone**):
1. **Domain**: `telemetry.example.com`
2. **Distribution Groups**: select your peer group(s) (e.g., `All` or your desktop group).
3. **Search Domain**: OFF.
4. Add **A** records pointing to your reverse proxy's NetBird IP (example `100.64.0.10`, TTL `5 Min.`):
   - `telemetry.example.com` → `100.64.0.10`
   - `dev.telemetry.example.com` → `100.64.0.10`
   - `*.telemetry.example.com` → `100.64.0.10`

### Option B — AdGuard Home / Pi-hole DNS Rewrites
If your LAN or NetBird nameserver points to AdGuard Home, add DNS rewrites (**Filters → DNS rewrites**) mapping `telemetry.example.com` and `*.telemetry.example.com` to your reverse proxy IP (`100.64.0.10`).

---

## 6. Trust `pawsitive-local-ca.crt` on Client Devices

Copy **only** `pawsitive-local-ca.crt` (never `.key`) to each client device and add it to the OS trust store:

- **Windows (Elevated PowerShell — trusts Chrome, Edge, WebView2, `.NET HttpClient` / `ClientWebSocket`)**:
  ```powershell
  Import-Certificate -FilePath ".\pawsitive-local-ca.crt" -CertStoreLocation Cert:\LocalMachine\Root
  ```
- **Arch Linux / EndeavourOS**:
  ```bash
  sudo trust anchor --store ./pawsitive-local-ca.crt
  ```
- **Debian / Ubuntu**:
  ```bash
  sudo cp ./pawsitive-local-ca.crt /usr/local/share/ca-certificates/pawsitive-local-ca.crt
  sudo update-ca-certificates
  ```
- **macOS**:
  ```bash
  sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ./pawsitive-local-ca.crt
  ```
- **Firefox on Linux**: set `security.enterprise_roots.enabled = true` in `about:config`.
- **Electron / Node.js apps ignoring the OS store**: set `NODE_EXTRA_CA_CERTS=/path/to/pawsitive-local-ca.crt`.

---

## 7. Verify End-to-End

Run these checks from a NetBird peer after trusting the CA:

```bash
DOMAIN="telemetry.example.com"

# 1. Confirm DNS resolves to your proxy IP
getent ahosts "$DOMAIN" "dev.$DOMAIN"

# 2. Confirm trusted HTTPS & device flow capability
curl -fsS "https://${DOMAIN}/health"
curl -fsS "https://dev.${DOMAIN}/health"

# 3. Confirm OAuth2 Authorize consent page & web_page mode
curl -fsS "https://${DOMAIN}/oauth2/authorize?response_type=token&client_id=test-client&redirect_uri=http%3A%2F%2Flocalhost%3A7384%2F&scope=data:heart_rate:read&state=abc&response_mode=web_page" | grep -E "<title>|Authorize"

# 4. Confirm RFC 8628 Device Flow init preserves https://<DOMAIN>
curl -fsS -X POST "https://${DOMAIN}/oauth2/device_authorization" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data "client_id=test-client&scope=data:heart_rate:read,profile:read"

# 5. Confirm invalid token returns HTTP 401 with standard error_code 7005
curl -sS -w "\nHTTP=%{http_code}\n" \
  -H "Authorization: Bearer invalid_token" \
  "https://dev.${DOMAIN}/api/v1/token/validate"
```

### Managing Connected Apps in the Web Dashboard
Open **Heart Rate → Integrations** (`/?tab=heart_rate&hrTab=integrations`) in the Pawsitive Web Dashboard to:
- View and revoke authorized OAuth2 and Device Flow tokens.
- Approve 8-character Device Flow codes (`XXXX-XXXX`) directly.
- Mint 1-year read-only manual telemetry tokens (zero diary access).
- Copy live WebSocket v1/v2, REST, and OAuth2 endpoint URLs for your instance.
