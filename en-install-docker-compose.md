# Install with Docker Compose

The gateway runs as its own Compose stack (gateway, PostgreSQL, Valkey) next to Remnawave and joins the Remnawave network to reach the Subscription Page. Only Docker with Compose is required.

## Install with the script

The shortest path: `install.sh` prepares a directory with the Compose stack, `.env` and an Nginx config for the management API domain, but **starts nothing**. The script looks for a certificate for that domain on the server and, if there is none, offers to issue one (Let's Encrypt, certbot).

> **Warning**
>
> There is no stable release yet. Until the first release the script switches to the `:dev` build by itself (testing only) and warns loudly. Download it from the `dev` branch.

Download and read the script first, then run it:

```bash
curl -fsSLO https://raw.githubusercontent.com/tr1gl1de/remnawave-subscription-gateway/dev/deploy/install.sh
less install.sh
sudo bash install.sh
```

After the first release the script is served from `https://github.com/tr1gl1de/remnawave-subscription-gateway/releases/latest/download/install.sh` (it is listed in the release `SHA256SUMS`). It asks only for the management API domain; everything else is autodetected. Without prompts: `sudo bash install.sh --api-domain gateway-api.example.com --yes`. Output is in Russian or English (`--lang`) and colored on a terminal; `NO_COLOR` and `--no-color` turn colors off, and logs and pipes never get them.

### Options

| Option | Default | Purpose |
|---|---|---|
| `--api-domain` | asked | Management API domain (for example `gateway-api.example.com`), strictly validated. |
| `--dir` | `/opt/subscription-gateway` | Install directory. If it exists and is not empty, `--force` is required. |
| `--channel release\|dev` | `release` | Latest release files verified with `SHA256SUMS`. If no release exists yet, falls back to `dev` automatically (testing only). An explicit `--channel release` never falls back. |
| `--version X.Y.Z` | latest | A specific release. |
| `--remnawave-dir` | `/opt/remnawave` if it has `.env` | Where to read `CUSTOM_SUB_PREFIX` and look for certificates. |
| `--fail-closed` | off | `FAIL_OPEN_ENABLED=false`, see [Outage policy](en-configure-outage-policy). |
| `--force` | off | Reinstall into an existing directory: the compose file and Nginx config are overwritten, **`.env` is never overwritten**. |
| `--dry-run` | off | Only print what would be done. |
| `--issue-cert` / `--no-issue-cert` | asked | Issue a Let's Encrypt certificate for the domain without asking / never offer. With `--yes` issuance happens only with `--issue-cert`. |
| `--email` | asked | Contact e-mail for certbot. An empty answer plus confirmation gives `--register-unsafely-without-email`. |
| `--webroot PATH` | none | Issue with `certbot --webroot`; your Nginx must serve `/.well-known/acme-challenge/` from `PATH`. Without it `--standalone` is used when port 80 is free. |
| `--staging` | off | Let's Encrypt staging CA (the certificate is not trusted). |
| `--lang ru\|en` | asked at start | Output language. On a terminal the script first offers `1) Русский  2) English` (default from the locale, Enter accepts); without a terminal it silently uses the locale language. |
| `--no-color` | off | Plain output. Colors appear only on a terminal and are disabled by `NO_COLOR` and `TERM=dumb`. |
| `--yes` | off | No prompts: defaults, fails if the domain is missing. |

### What the script does

- Checks Docker, `docker compose` v2, `curl`, `openssl`, `sha256sum`.
- Downloads `docker-compose.yml` and `.env.example`, creates `.env` (mode 600, directory 700) with a random `POSTGRES_PASSWORD`, the domain in `MANAGEMENT_TRUSTED_HOSTS` and the pinned image.
- Detects the `remnawave-network` network, the `*subscription-page*` container (address and port) and `CUSTOM_SUB_PREFIX` from the Remnawave `.env`. When there are several candidates (containers, certificates) it shows a numbered choice in a terminal; Enter accepts the best one.
- Writes `nginx/gateway-api.conf`: the management domain server (`/api/v1/` only, `limit_req`, proxy to `127.0.0.1:3021`, everything else `404`).
- Validates with `docker compose config -q` and prints at most three steps: certificate (if none found), Nginx (manual), `docker compose up -d`.

What it does **not** do: start the stack, touch the Nginx configuration or Remnawave files, reload Nginx (you configure Nginx yourself; a ready reference is in `nginx/gateway-api.conf`), or install packages. After starting, create a token and switch the subscription Nginx as described in [Switch the Remnawave Nginx](#4-switch-the-remnawave-nginx-to-the-gateway).

### Certificate discovery

Discovery is read-only. If `certbot` is installed, the output of `certbot certificates` is parsed (name, domains, expiry, paths); independently, `/etc/letsencrypt/live/*/fullchain.pem` and common Remnawave directories are scanned (`openssl x509 -ext subjectAltName -enddate`), so it works without certbot too. A certificate matches by exact SAN or by `*.parent` covering exactly one label (RFC 6125: `*.example.com` matches `gateway-api.example.com` but not `a.b.example.com`). Expired ones are skipped and the latest expiry wins. The found paths go into `nginx/gateway-api.conf`; if there is none and issuance is skipped, it contains `CHANGE_ME` and the script prints a `certbot certonly` command.

### Issuing a certificate

If no suitable certificate exists, the script asks `Выпустить сертификат Let's Encrypt для <domain>? [Y/n]` (issue a Let's Encrypt certificate for the domain?). Single domain only, HTTP-01; a wildcard needs a DNS challenge and stays manual: `certbot certonly --manual --preferred-challenges dns`. Before issuing it checks that the domain resolves to an address of this server (`getent` and `ip addr`, no external services); otherwise it warns and asks, default No. If `certbot` is missing it prints the install command (`apt`/`dnf`) but does not install packages. With port 80 free it uses `--standalone`. If port 80 is busy (for example the Remnawave Nginx) it stops nothing: pass `--webroot PATH` or obtain the certificate yourself and rerun. The private key is never printed. On success `nginx/gateway-api.conf` gets the `/etc/letsencrypt/live/<domain>/` paths.

You can then continue with the [manual install](#ready-to-copy-docker-composeyml) or use what the script prepared.

## Manual install

Two ways:

- **[Ready-to-copy `docker-compose.yml`](#ready-to-copy-docker-composeyml)**: one file, image already filled in, no `.env`. Copy it, set the password and domain, start it, then [switch the Remnawave Nginx](#4-switch-the-remnawave-nginx-to-the-gateway).
- **[Release files with `.env`](#release-files-with-env)**: the release's compose file and `.env`, every setting in `.env`. Easier to upgrade.

## Ready-to-copy `docker-compose.yml`

> **Warning**
>
> There is no stable release yet, so the example uses the `:dev` image, for testing only. After the first release this example pins the latest version number.

```yaml
# Remnawave Subscription Gateway: ready-to-copy, self-contained compose file (no .env needed).
#
# 1. Save as /opt/subscription-gateway/docker-compose.yml
# 2. Generate the database password (replaces both CHANGE_ME_DB_PASSWORD placeholders):
#      sed -i "s/CHANGE_ME_DB_PASSWORD/$(openssl rand -hex 32)/g" docker-compose.yml
# 3. Replace gateway-api.example.com with your management API domain and check the
#    Remnawave values marked "Remnawave" below.
# 4. docker compose up -d
#
# Pin a released version in production (the release checklist keeps this tag current).
# Never run `docker compose down -v` on an installation with data: it deletes the volumes.
# Every variable: docs/configure/environment.md

x-logging: &logging
  logging:
    driver: json-file
    options: {max-size: 20m, max-file: '3'}

services:
  gateway:
    image: ghcr.io/tr1gl1de/remnawave-subscription-gateway:dev
    restart: unless-stopped
    <<: *logging
    environment:
      BIND_HOST: 0.0.0.0
      SUBSCRIPTION_PORT: 3020
      MANAGEMENT_PORT: 3021
      DATABASE_URL: postgresql://gateway:CHANGE_ME_DB_PASSWORD@postgres:5432/gateway
      REDIS_URL: redis://valkey:6379/0
      # Remnawave: the Subscription Page container on the Remnawave network.
      REMNAWAVE_SUBSCRIPTION_URL: http://remnawave-subscription-page:3010
      # Remnawave: the same value as CUSTOM_SUB_PREFIX, if you set one; empty otherwise.
      SUBSCRIPTION_PATH_PREFIX: ''
      # Host names Nginx uses for the management API (loopback is always allowed).
      MANAGEMENT_TRUSTED_HOSTS: gateway-api.example.com
      # true: proxy to Remnawave when storage is down; false: answer 503.
      FAIL_OPEN_ENABLED: 'true'
      AUTO_MIGRATE: 'true'
      LOG_LEVEL: info
    # Loopback only: Nginx on the host reaches these.
    ports: ['127.0.0.1:3020:3020', '127.0.0.1:3021:3021']
    networks: [gateway-private, remnawave-network]
    # No depends_on on purpose: the gateway serves (fail-open/closed) even when storage is down.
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
      POSTGRES_PASSWORD: CHANGE_ME_DB_PASSWORD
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
  gateway-private: {internal: true}
  # Remnawave: the existing Remnawave network (check with `docker network ls`).
  remnawave-network:
    external: true
    name: remnawave-network

volumes:
  pg-data:
  valkey-data:
```

### 1. Save the file and set the password

```bash
mkdir -p /opt/subscription-gateway && cd /opt/subscription-gateway
curl -fsSL -o docker-compose.yml \
  https://raw.githubusercontent.com/tr1gl1de/remnawave-subscription-gateway/dev/deploy/docker-compose.example.yml
# One random password goes into both DATABASE_URL and POSTGRES_PASSWORD:
sed -i "s/CHANGE_ME_DB_PASSWORD/$(openssl rand -hex 32)/g" docker-compose.yml
chmod 600 docker-compose.yml
```

Or copy the file above into `/opt/subscription-gateway/docker-compose.yml` and run the same `sed` command.

### 2. Check the Remnawave values

Lines that depend on your Remnawave installation are marked with a `Remnawave` comment:

| Setting | Value | How to check |
|---|---|---|
| `REMNAWAVE_SUBSCRIPTION_URL` | the Subscription Page container on the Remnawave network, usually `http://remnawave-subscription-page:3010` | `docker ps --format '{{.Names}}' \| grep subscription` |
| `SUBSCRIPTION_PATH_PREFIX` | the same value as `CUSTOM_SUB_PREFIX` in Remnawave's `.env`; empty if unset | `grep CUSTOM_SUB_PREFIX /opt/remnawave/.env` (your installation path) |
| `networks.remnawave-network.name` | the Remnawave Docker network, usually `remnawave-network` | `docker network ls \| grep remnawave` |
| `MANAGEMENT_TRUSTED_HOSTS` | your management API domain instead of `gateway-api.example.com` | — |

`FAIL_OPEN_ENABLED` sets the behaviour when storage is down: `true` proxies to Remnawave, `false` answers `503` (see [Outage policy](en-configure-outage-policy)). Other variables can be added under `environment:`; see [Environment](en-configure-environment).

### 3. Start and check

```bash
docker compose config -q && docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:3021/healthz     # liveness
curl -fsS http://127.0.0.1:3021/readyz      # JSON: schemaReady, managementReady
docker compose exec gateway gateway token:create   # management API token, shown once
```

Migrations run automatically at start. Never run `docker compose down -v` on an installation with data: it deletes the volumes.

### 4. Switch the Remnawave Nginx to the gateway

Remnawave itself (panel, nodes, Subscription Page) does not change, and users keep their subscription URLs. Only Nginx changes: the subscription domain is proxied to the gateway (`127.0.0.1:3020`), with the Subscription Page as the backup server.

Back up the Nginx configuration and replace the subscription upstream:

```nginx
# before
upstream subscription_page { server 127.0.0.1:3010; keepalive 32; }

# after: gateway first, Subscription Page as backup (fail-open mode)
upstream subscription_gateway {
    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
    server 127.0.0.1:3010 backup;
    keepalive 32;
}
```

and in the subscription domain's `location`:

```nginx
proxy_pass http://subscription_gateway;    # was: http://subscription_page
proxy_connect_timeout 1s;
proxy_read_timeout 15s;
proxy_next_upstream error timeout;
proxy_next_upstream_tries 2;
proxy_intercept_errors off;
```

Test and apply: `nginx -t && nginx -s reload` (if Nginx runs in a container, run the same through `docker exec <nginx-container>`, for example `docker exec remnawave-nginx nginx -t`).

Full fail-open and fail-closed configurations, a separate management API domain (`gateway-api.example.com` → `127.0.0.1:3021`, `/api/v1/` only), testing before the switch and rollback are in [Remnawave integration](en-integrate-remnawave); certificates in [TLS](en-integrate-tls).

## Release files with `.env`

### Prerequisites

- Docker with the Compose plugin.
- A running Remnawave installation whose Docker network you can see in `docker network ls` (by default `remnawave-network`).
- A domain for the management API (for example `gateway-api.example.com`), see [TLS](en-integrate-tls).

### 1. Download the release files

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

#### Before the first stable release

Take the files from the `dev` branch and use the `dev` image. This is for testing only:

```bash
mkdir -p /opt/subscription-gateway && cd /opt/subscription-gateway
BASE=https://raw.githubusercontent.com/tr1gl1de/remnawave-subscription-gateway/dev/deploy
curl -fsSLO "$BASE/docker-compose.yml"
curl -fsSLO "$BASE/.env.example"
```

Then set `GATEWAY_IMAGE=ghcr.io/tr1gl1de/remnawave-subscription-gateway:dev` in `.env`. Never use `dev` or `sha-*` tags in production.

### 2. Configure `.env`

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

#### `docker-compose.yml`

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

#### `.env.example`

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

### 3. Start

```bash
docker compose config -q && docker compose up -d
docker compose ps
```

The gateway listens on loopback only: subscription port `3020`, management port `3021`. PostgreSQL and Valkey stay on a private network. Migrations run automatically (`AUTO_MIGRATE=true`); the gateway starts even when storage is not ready yet.

Never run `docker compose down -v` on an installation with data: it deletes the volumes.

### 4. Check health and create a token

```bash
curl -fsS http://127.0.0.1:3021/healthz     # liveness
curl -fsS http://127.0.0.1:3021/readyz      # JSON shows schemaReady, managementReady
docker compose exec gateway gateway token:create     # skip if MANAGEMENT_API_TOKEN is set
```

See [Health and metrics](en-operate-health) for the meaning of the readiness fields and [Authentication](en-api-authentication) for tokens. Remove `MANAGEMENT_API_TOKEN` from `.env` after the first start: it only initializes an empty installation.

### Next steps

- Route traffic through Nginx and expose the management API: [Remnawave integration](en-integrate-remnawave) and [TLS](en-integrate-tls).
- Pin a version, upgrade, back up and roll back: [Upgrades](en-operate-upgrades).
- Block a first device: [Quickstart](en-quickstart#5-block-a-device).
