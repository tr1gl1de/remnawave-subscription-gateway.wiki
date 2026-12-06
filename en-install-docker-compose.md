# Install with Docker Compose

A complete step-by-step installation of the gateway as its own Compose stack: the gateway, PostgreSQL and Valkey. Only Docker with Compose is required; no Rust toolchain and no source checkout. The stack is independent of the Remnawave compose project and only joins its Docker network to reach the Subscription Page.

> **Warning**
>
> No stable release has been published yet. The "latest release" download links below start working after the first `v*.*.*` release. Until then use the files from the `dev` branch (see [Before the first stable release](#before-the-first-stable-release)); the `dev` image is for testing only.

## Prerequisites

- Docker with the Compose plugin.
- A running Remnawave installation whose Docker network you can see in `docker network ls` (by default `remnawave-network`).
- A domain for the management API (for example `gateway-api.example.com`), see [TLS](en-integrate-tls).

## 1. Download the release files

After the first stable release the release assets are always available under fixed names at `https://github.com/tr1gl1de/remnawave-subscription-gateway/releases/latest/download/`:

| File | Contents |
|---|---|
| `remnawave-subscription-gateway.tar.gz` | The bundle: `docker-compose.yml`, `.env.example` (with `GATEWAY_IMAGE` already pinned to that release's version), `nginx/` and `openapi/`. |
| `docker-compose.yml` | The Compose file alone. |
| `.env.example` | The environment template alone. |
| `SHA256SUMS` | Checksums of the files above. |

```bash
mkdir -p /opt/subscription-gateway && cd /opt/subscription-gateway
BASE=https://github.com/tr1gl1de/remnawave-subscription-gateway/releases/latest/download
curl -fsSLO "$BASE/remnawave-subscription-gateway.tar.gz"
curl -fsSLO "$BASE/SHA256SUMS"
sha256sum --ignore-missing -c SHA256SUMS
tar -xzf remnawave-subscription-gateway.tar.gz --strip-components=1
```

If you only need the two files, download `docker-compose.yml` and `.env.example` the same way instead of the bundle, then run the same `sha256sum` check.

### Before the first stable release

Take the files from the `dev` branch and use the `dev` image. This is for testing only:

```bash
mkdir -p /opt/subscription-gateway && cd /opt/subscription-gateway
BASE=https://raw.githubusercontent.com/tr1gl1de/remnawave-subscription-gateway/dev/deploy
curl -fsSLO "$BASE/docker-compose.yml"
curl -fsSLO "$BASE/.env.example"
```

Then set `GATEWAY_IMAGE=ghcr.io/tr1gl1de/remnawave-subscription-gateway:dev` in `.env`. Never use `dev` or `sha-*` tags in production.

## 2. Configure `.env`

```bash
cp .env.example .env && chmod 600 .env
openssl rand -hex 32     # POSTGRES_PASSWORD
openssl rand -hex 32     # optional MANAGEMENT_API_TOKEN (bootstrap only)
```

Edit `.env`: set `GATEWAY_IMAGE` (a pinned version in production), `POSTGRES_PASSWORD` (there is no default password; Valkey runs without one on the private network), `REMNAWAVE_NETWORK` and `REMNAWAVE_SUBSCRIPTION_URL` if they differ from the defaults, and `MANAGEMENT_TRUSTED_HOSTS` to your API domain. Every variable is described in [Environment](en-configure-environment).

Check that the Remnawave network exists under the name set in `REMNAWAVE_NETWORK`:

```bash
docker network ls | grep remnawave-network
```

### `docker-compose.yml`

```yaml
# Remnawave Subscription Gateway: independent stack, separate from the Remnawave compose.
# Usage: cp .env.example .env && edit .env && docker compose up -d
# Never run `docker compose down -v` on an installation with data: it deletes the volumes.
x-logging: &logging
  logging:
    driver: json-file
    options: {max-size: 20m, max-file: '3'}

services:
  gateway:
    image: ${GATEWAY_IMAGE:?set GATEWAY_IMAGE in .env}
    restart: unless-stopped
    <<: *logging
    env_file: .env
    environment:
      BIND_HOST: 0.0.0.0
      SUBSCRIPTION_PORT: 3020
      MANAGEMENT_PORT: 3021
      # Built from POSTGRES_PASSWORD so the secret lives in one place. Set DATABASE_URL in .env for an external DB.
      DATABASE_URL: ${DATABASE_URL:-postgresql://gateway:${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD}@postgres:5432/gateway}
      REDIS_URL: ${REDIS_URL:-redis://valkey:6379/0}
    # Loopback only: Nginx on the host (or in host network mode) reaches these.
    ports: ['127.0.0.1:3020:3020', '127.0.0.1:3021:3021']
    networks: [gateway-private, remnawave-network]
    # No depends_on on purpose: the gateway must start and serve (fail-open/closed) even when storage is down.
    healthcheck:
      test: ['CMD', 'curl', '-fsS', '-o', '/dev/null', 'http://127.0.0.1:3021/healthz']
      interval: 15s
      timeout: 3s
      retries: 3
      start_period: 20s

  postgres:
    image: postgres:18.6
    restart: unless-stopped
    <<: *logging
    environment:
      POSTGRES_USER: gateway
      POSTGRES_DB: gateway
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      TZ: UTC
    volumes: [pg-data:/var/lib/postgresql]
    networks: [gateway-private]
    healthcheck:
      test: ['CMD', 'pg_isready', '-U', 'gateway', '-d', 'gateway']
      interval: 5s
      timeout: 3s
      retries: 5

  valkey:
    image: valkey/valkey:9.1.2-alpine
    restart: unless-stopped
    <<: *logging
    command: ['valkey-server', '--appendonly', 'yes', '--appendfsync', 'everysec', '--maxmemory', '64mb', '--maxmemory-policy', 'allkeys-lru']
    volumes: [valkey-data:/data]
    networks: [gateway-private]
    healthcheck:
      test: ['CMD', 'valkey-cli', 'ping']
      interval: 5s
      timeout: 3s
      retries: 5

networks:
  # internal: no external routing; postgres and valkey are unreachable from outside.
  gateway-private: {internal: true}
  # Pre-existing Remnawave network, needed to reach the Subscription Page.
  remnawave-network:
    external: true
    name: ${REMNAWAVE_NETWORK:-remnawave-network}

volumes:
  pg-data:
  valkey-data:
```

### `.env.example`

```bash
# Remnawave Subscription Gateway: copy to .env (chmod 600) and edit. Never commit .env.
# Values below are the gateway's own defaults unless marked REQUIRED.

# --- Image (REQUIRED) ---------------------------------------------------------
# Pin a version tag in production (e.g. :0.1.0); release bundles come with this line already
# pinned to their version. :dev and :sha-<short sha> are development builds for testing only.
GATEWAY_IMAGE=ghcr.io/tr1gl1de/remnawave-subscription-gateway:VERSION

# --- Remnawave topology -------------------------------------------------------
# Name of the existing Remnawave docker network (docker network ls).
REMNAWAVE_NETWORK=remnawave-network
# Where the real Subscription Page listens, reachable from the gateway container.
REMNAWAVE_SUBSCRIPTION_URL=http://remnawave-subscription-page:3010
# Mirror of Remnawave CUSTOM_SUB_PREFIX if you use one (for example: sub). Empty = none.
SUBSCRIPTION_PATH_PREFIX=

# --- Secrets (REQUIRED) -------------------------------------------------------
# Generate: openssl rand -hex 32   (hex only: safe inside a URL, no escaping needed)
POSTGRES_PASSWORD=REPLACE_WITH_OPENSSL_RAND_HEX_32
# DATABASE_URL is derived in docker-compose.yml from POSTGRES_PASSWORD, equivalent to:
#   postgresql://gateway:<POSTGRES_PASSWORD>@postgres:5432/gateway
# Set DATABASE_URL / REDIS_URL here only to use external storage (then the bundled service is unused).
# DATABASE_URL=
# REDIS_URL=redis://valkey:6379/0

# Optional bootstrap token (min 32 chars: openssl rand -hex 32). Leave empty and create the
# first token with `docker compose exec gateway gateway token:create` instead.
MANAGEMENT_API_TOKEN=

# --- Outage policy ------------------------------------------------------------
# true: unknown block decision -> proxy to Remnawave (users stay connected).
# false: unknown decision -> 503. Management/token endpoints always fail closed.
FAIL_OPEN_ENABLED=true
# Request with a malformed HWID header: passthrough (default) or enforce.
MALFORMED_HWID_POLICY=passthrough
# Add a marker header to blocked responses.
BLOCKED_MARKER_HEADER=true
# Placeholder format rules checked before the built-in Remnawave defaults; mirror custom
# panel response rules here. Formats: base64, raw, xray-json, mihomo, singbox. Empty = built-ins only.
# CLIENT_FORMAT_RULES='[{"pattern":"^happ","format":"xray-json"}]'
CLIENT_FORMAT_RULES=

# --- Startup ------------------------------------------------------------------
# Run pending migrations in the background on start. Upgrades need no manual step.
AUTO_MIGRATE=true

# --- Cache --------------------------------------------------------------------
L1_CACHE_TTL_SECONDS=5
L1_CACHE_MAX_ENTRIES=100000
L2_CACHE_TTL_SECONDS=60

# --- Storage timeouts and limits ----------------------------------------------
VALKEY_TIMEOUT_MS=100
DATABASE_TIMEOUT_MS=200
DATABASE_MAX_CONNECTIONS=5
LOOKUP_DEADLINE_MS=300
CIRCUIT_BREAKER_FAILURES=5
CIRCUIT_BREAKER_COOLDOWN_MS=5000

# --- Upstream (Remnawave Subscription Page) -----------------------------------
UPSTREAM_CONNECT_TIMEOUT_MS=2000
UPSTREAM_REQUEST_TIMEOUT_MS=10000
UPSTREAM_MAX_BODY_BYTES=1048576

# --- Observability and docs ---------------------------------------------------
LOG_LEVEL=info
# /metrics is served on the management port; never expose it publicly through Nginx.
METRICS_ENABLED=true
OPENAPI_UI_ENABLED=false
# Host names Nginx forwards to the management API (comma-separated). Loopback is always allowed.
MANAGEMENT_TRUSTED_HOSTS=gateway-api.example.com

# --- Ports / bind: set by docker-compose.yml, change them there ---------------
# BIND_HOST=0.0.0.0   SUBSCRIPTION_PORT=3020   MANAGEMENT_PORT=3021
```

## 3. Start

```bash
docker compose config -q && docker compose up -d
docker compose ps
```

The gateway listens on loopback only: subscription port `3020`, management port `3021`. PostgreSQL and Valkey stay on a private network. Migrations run automatically (`AUTO_MIGRATE=true`); the gateway starts even when storage is not ready yet.

Never run `docker compose down -v` on an installation with data: it deletes the volumes.

## 4. Check health and create a token

```bash
curl -fsS http://127.0.0.1:3021/healthz     # liveness
curl -fsS http://127.0.0.1:3021/readyz      # JSON shows schemaReady, managementReady
docker compose exec gateway gateway token:create     # skip if MANAGEMENT_API_TOKEN is set
```

See [Health and metrics](en-operate-health) for the meaning of the readiness fields and [Authentication](en-api-authentication) for tokens. Remove `MANAGEMENT_API_TOKEN` from `.env` after the first start: it only initializes an empty installation.

## Next steps

- Route traffic through Nginx and expose the management API: [Remnawave integration](en-integrate-remnawave) and [TLS](en-integrate-tls).
- Pin a version, upgrade, back up and roll back: [Upgrades](en-operate-upgrades).
- Block a first device: [Quickstart](en-quickstart#5-block-a-device).
