# Install with Docker Compose

The gateway runs as its own Compose stack (gateway, PostgreSQL, Valkey) next to Remnawave and joins the Remnawave network to reach the Subscription Page. Only Docker with Compose is required.

## Install with the script

The shortest path: `install.sh` prepares a directory with the Compose stack, `.env` and an Nginx config for the management API domain. The script looks for a certificate for that domain on the server and, if there is none, offers to issue one (Let's Encrypt, certbot). If the Remnawave Nginx uses the common [`upstream json`](#variant-upstream-json) setup, the script prepares its change and **only after a confirmation** starts the gateway and switches Nginx to it, keeping a copy of the config first (see [Switching Nginx with the script](#switching-nginx-with-the-script)). Without a confirmation nothing is started and Nginx is not changed.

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
| `--upgrade` | off | Upgrade the existing installation in `--dir` (needs `docker-compose.yml` and `.env`): backups of `docker-compose.yml`, `.env` and `nginx/gateway-api.conf` with a `.bak-<UTC time>` suffix, a new `docker-compose.yml`, only `GATEWAY_IMAGE` changes in `.env`, and keys missing from the new `.env.example` are appended with a `# added by install.sh --upgrade` comment. It does not ask for the domain and never starts or restarts anything. Works with `--version`, `--channel`, `--dir`, `--force`, `--dry-run`; `dev` only with an explicit `--channel dev` (no automatic fallback). If the image is already the target, nothing changes (unless `--force`). Cannot be combined with `--api-domain`, `--issue-cert`, `--fail-closed`, `--switch-nginx`, `--rollback-nginx`; an upgrade never touches Nginx. Details: [Upgrade with the script](en-operate-upgrades#upgrade-with-the-script). |
| `--switch-nginx` | asked | Switch the Remnawave Nginx to the gateway (the `upstream json` setup only). On a terminal the script still shows the diff and asks; without a terminal (`--yes`, cron, a pipe) the switch happens **only** with this flag. On an existing installation without `--api-domain` it runs only the Nginx step (like `--upgrade`; the domain comes from `MANAGEMENT_TRUSTED_HOSTS`). See [Switching Nginx with the script](#switching-nginx-with-the-script). |
| `--no-switch-nginx` | off | Do not ask about switching: the change is only prepared in `nginx/remnawave-nginx.conf.gateway` and `nginx/remnawave-nginx.diff`. |
| `--rollback-nginx` | off | Restore the Remnawave Nginx config from before the first switch by the script: shows the diff, asks (`--yes` is required without a terminal), restores the file in place, `nginx -t`, Nginx reload. The gateway is not stopped. Works with `--dir` and `--dry-run`. |
| `--yes` | off | No prompts: defaults, fails if the domain is missing. |

### What the script does

- Checks Docker, `docker compose` v2, `curl`, `openssl`, `sha256sum`.
- Downloads `docker-compose.yml` and `.env.example`, creates `.env` (mode 600, directory 700) with a random `POSTGRES_PASSWORD`, the domain in `MANAGEMENT_TRUSTED_HOSTS` and the pinned image.
- Detects the `remnawave-network` network, the `*subscription-page*` container (address and port) and `CUSTOM_SUB_PREFIX` from the Remnawave `.env`. When there are several candidates (containers, certificates) it shows a numbered choice in a terminal; Enter accepts the best one.
- Writes `nginx/gateway-api.conf`: the management domain server (`/api/v1/` only, `limit_req`, proxy to `127.0.0.1:3021`, everything else `404`).
- Validates with `docker compose config -q`.
- Finds the Remnawave Nginx config and, if it is the `upstream json` setup, prepares its change and asks whether to apply it now ([Switching Nginx with the script](#switching-nginx-with-the-script)).
- Prints the next steps: certificate (if none found), starting the gateway, switching Nginx with one command (when prepared but not applied) or by hand (when the config is not recognized); after a switch, the subscription check and the rollback command.

What it does **not** do: change Remnawave files other than the Nginx config in the recognized setup, and that only after a confirmation; touch an Nginx config of any other structure (it prints a link to the [manual switch](#4-switch-the-remnawave-nginx-to-the-gateway); the reference API block is in `nginx/gateway-api.conf`); stop Nginx; install packages.

### Switching Nginx with the script

The script automates only the [`upstream json` variant](#variant-upstream-json): the Remnawave Nginx config has `upstream json { server 127.0.0.1:3010; }`, and the `location /` of the subscription `server` block contains `proxy_pass http://json;`, `proxy_read_timeout`, `proxy_intercept_errors on;` and `error_page ... @redirect;` exactly once each. With any other structure the script changes and writes nothing; it prints the reason and a link to the [manual switch](#4-switch-the-remnawave-nginx-to-the-gateway). It never guesses.

1. **Detection.** A running container whose name contains `nginx` and which mounts a file at `/etc/nginx/conf.d/*.conf` or `/etc/nginx/nginx.conf` (`docker inspect`, `Mounts`); the fallback is `<Remnawave directory>/nginx.conf` if exactly one Nginx container mounts it. The container must use the host network (`network_mode: host`); otherwise `127.0.0.1` upstreams would point into the container and the automatic switch is refused. An Nginx installed directly on the host (not in Docker) is not switched by the script.
2. **Preparation** (the original is only read). The install directory gets `nginx/remnawave-nginx.conf.gateway` (the whole new config) and `nginx/remnawave-nginx.diff` (the difference). The changes are those of the [`upstream json` variant](#variant-upstream-json); for fail-closed (`FAIL_OPEN_ENABLED=false`) there is no `backup` and `proxy_next_upstream off` is used. The management API `server` block is added before the `default_server` block (or at the end) only if a certificate for the domain was found and is visible inside the Nginx container through its mounts (for example `/opt/remnawave/ssl` → `/etc/nginx/ssl`); if it is the same file as the subscription domain's, its `ssl_*` lines are copied as they are. Otherwise the API block is not added, the script warns, and you add it from `nginx/gateway-api.conf` by hand. Changed places are marked with `# remnawave-subscription-gateway: …` comments: a second run sees them and changes nothing.
3. **Question.** On a terminal the script shows the diff and asks `Переключить Nginx Remnawave на шлюз сейчас? [y/N]` (switch the Remnawave Nginx to the gateway now?), default No. Without a terminal the switch happens only with `--switch-nginx`; `--no-switch-nginx` skips the question.
4. **The gateway must be ready**: `curl -fsS http://127.0.0.1:3021/readyz`. If it is not running, the script asks `Запустить шлюз сейчас (docker compose up -d)? [Y/n]` (start the gateway now?) and waits up to 60 seconds for readiness. If the gateway never becomes ready, Nginx is not changed.
5. **Copy first**: `<config>.pre-gateway-<UTC time>` (`cp -p`); the path is recorded in `.nginx-backup` in the install directory. If a record already exists, the rollback keeps pointing to the first copy, the config from before the first run.
6. **In-place replacement**: the new config is written into the same file (same inode, owner and mode; a single file bind-mounted into a container must not be replaced by a rename).
7. **Test**: `docker exec <container> nginx -t`. If it fails, the original is restored from the copy at once, Nginx is not reloaded, the script prints the `nginx -t` output and exits with an error. If it passes, `nginx -s reload`.
8. At the end the script prints the command to check a subscription through the gateway and the rollback command.

Switching later and rolling back:

```bash
sudo bash install.sh --switch-nginx      # prepare again, show the diff, ask, switch
sudo bash install.sh --rollback-nginx    # restore the config from before the first switch, nginx -t, reload
```

Both accept `--dir` if the installation is not in `/opt/subscription-gateway`. The rollback shows the "now → copy" diff and asks for confirmation (`--yes` is required without a terminal); it does not stop the gateway. If `nginx -t` fails after the restore (meaning the copy itself does not suit the current Nginx), the script reports it loudly, leaves the file restored and does not reload Nginx. After a successful rollback the `.nginx-backup` record is renamed to `.nginx-backup.rolled-back-<time>`. `--upgrade` never touches Nginx.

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
    image: ghcr.io/tr1gl1de/remnawave-subscription-gateway:0.1.0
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
cd /opt/subscription-gateway   # the gateway directory
docker compose config -q && docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:3021/healthz     # liveness
curl -fsS http://127.0.0.1:3021/readyz      # JSON: schemaReady, managementReady
docker compose exec gateway gateway token:create   # management API token, shown once
```

Migrations run automatically at start. Never run `docker compose down -v` on an installation with data: it deletes the volumes.

### 4. Switch the Remnawave Nginx to the gateway

Remnawave itself (panel, nodes, Subscription Page) does not change, and users keep their subscription URLs. Only Nginx changes: the subscription domain is proxied to the gateway (`127.0.0.1:3020`), with the Subscription Page as the backup server.

**Which file to change.** It is the `nginx.conf` of your Remnawave installation, the file mounted into the Nginx container. In the [reference example](https://github.com/tr1gl1de/remnawave-subscription-gateway/tree/dev/examples/remnawave) it sits next to the Remnawave `docker-compose.yml` and is mounted by the line `./nginx.conf:/etc/nginx/conf.d/default.conf:ro` into the `remnawave-nginx` container; the installation directory on your server is not fixed by the documentation. To find the file (use the name of your Nginx container from `docker ps`):

```bash
docker inspect <nginx-container> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
```

The line ending in `.../conf.d/default.conf` (or naming your `nginx.conf`) has the path on the server on its left. Back it up first: `cp -a nginx.conf nginx.conf.pre-gateway`.

If your `nginx.conf` sends subscriptions through `upstream json { server 127.0.0.1:3010; }` (a common Subscription Page setup), go straight to the [`upstream json` variant](#variant-upstream-json): the changes there are shorter, and the [install script](#switching-nginx-with-the-script) can make them.

**What to change.** Below is the difference between a typical Remnawave `nginx.conf` and the same file after the gateway is connected in fail-open mode (red `-` lines are removed, green `+` lines are added; your line numbers will differ):

1. Subscription upstream: instead of the single `subscription_page` (`127.0.0.1:3010`), a `subscription_gateway` is declared: the gateway `127.0.0.1:3020` first, with the Subscription Page (`3010`) kept as the `backup` server. The same hunk adds the `gateway_management` upstream (management port `3021`) and the `limit_req_zone gateway_api` rate-limit zone for the API.
2. In the subscription domain's `location /`, `proxy_pass` now points to `http://subscription_gateway`.
3. The same `location` gets short timeouts and `proxy_next_upstream error timeout` with two tries (when the gateway fails, the request goes to the backup server), `proxy_intercept_errors` is turned off, and the error interception through `error_page ... @redirect` and the `location @redirect` itself are removed: gateway responses must reach the client as they are.
4. A new `server` block for the management API domain (`gateway-api.example.com`) is added at the end: it serves only `/api/v1/` and proxies to `127.0.0.1:3021`. Replace the domain and the certificate paths with yours.

```diff
--- a/nginx.conf
+++ b/nginx.conf
@@ -13,7 +13,13 @@
     "REPLACE_WITH_RANDOM_GATE" "panel_gate=REPLACE_WITH_RANDOM_GATE; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000";
 }
 upstream remnawave { server 127.0.0.1:3000; }
-upstream subscription_page { server 127.0.0.1:3010; keepalive 32; }
+upstream subscription_gateway {
+    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
+    server 127.0.0.1:3010 backup;
+    keepalive 32;
+}
+upstream gateway_management { server 127.0.0.1:3021; keepalive 16; }
+limit_req_zone $binary_remote_addr zone=gateway_api:10m rate=20r/s;
 log_format subscription_safe '$remote_addr $request_method $status $request_time';
 server {
     listen 443 ssl;
@@ -60,7 +66,7 @@
     access_log /var/log/nginx/access.log subscription_safe;
     # Error logs may still contain request URI; restrict access and retention.
     location / {
-        proxy_pass http://subscription_page;
+        proxy_pass http://subscription_gateway;
         proxy_http_version 1.1;
         proxy_set_header Host $host;
         proxy_set_header Connection "";
@@ -69,10 +75,39 @@
         proxy_set_header X-Forwarded-Proto $scheme;
         proxy_set_header X-Forwarded-Host $host;
         proxy_set_header X-Forwarded-Port $server_port;
-        proxy_read_timeout 60s;
-        proxy_intercept_errors on;
-        error_page 400 404 500 502 @redirect;
+        proxy_connect_timeout 1s;
+        proxy_read_timeout 15s;
+        proxy_next_upstream error timeout;
+        proxy_next_upstream_tries 2;
+        proxy_intercept_errors off;
     }
-    location @redirect { return 444; }
 }
 server { listen 443 ssl default_server; server_name _; ssl_reject_handshake on; }
+
+server {
+    listen 443 ssl;
+    http2 on;
+    server_name gateway-api.example.com;
+    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
+    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
+    client_max_body_size 256k;
+    access_log /var/log/nginx/access.log subscription_safe;
+    location /api/v1/ {
+        # Optional: allow 203.0.113.10; deny all;
+        limit_req zone=gateway_api burst=40 nodelay;
+        limit_req_status 429;
+        proxy_pass http://gateway_management;
+        proxy_http_version 1.1;
+        proxy_set_header Host $host;
+        proxy_set_header Connection "";
+        proxy_set_header Authorization $http_authorization;
+        proxy_set_header X-Real-IP $remote_addr;
+        proxy_set_header X-Forwarded-For $remote_addr;
+        proxy_set_header X-Forwarded-Proto $scheme;
+        proxy_connect_timeout 2s;
+        proxy_read_timeout 10s;
+        proxy_intercept_errors off;
+        proxy_next_upstream off;
+    }
+    location / { return 404; }
+}
```

For fail-closed mode (blocks are never bypassed) the differences are: `subscription_gateway` has no `127.0.0.1:3010` backup server, and `proxy_next_upstream off` replaces `proxy_next_upstream error timeout` and `proxy_next_upstream_tries`. Choosing the mode and how it relates to `FAIL_OPEN_ENABLED` is described in [Outage policy](en-configure-outage-policy).

<details><summary>Difference for fail-closed mode</summary>

```diff
--- a/nginx.conf
+++ b/nginx.conf
@@ -13,7 +13,12 @@
     "REPLACE_WITH_RANDOM_GATE" "panel_gate=REPLACE_WITH_RANDOM_GATE; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000";
 }
 upstream remnawave { server 127.0.0.1:3000; }
-upstream subscription_page { server 127.0.0.1:3010; keepalive 32; }
+upstream subscription_gateway {
+    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
+    keepalive 32;
+}
+upstream gateway_management { server 127.0.0.1:3021; keepalive 16; }
+limit_req_zone $binary_remote_addr zone=gateway_api:10m rate=20r/s;
 log_format subscription_safe '$remote_addr $request_method $status $request_time';
 server {
     listen 443 ssl;
@@ -60,7 +65,7 @@
     access_log /var/log/nginx/access.log subscription_safe;
     # Error logs may still contain request URI; restrict access and retention.
     location / {
-        proxy_pass http://subscription_page;
+        proxy_pass http://subscription_gateway;
         proxy_http_version 1.1;
         proxy_set_header Host $host;
         proxy_set_header Connection "";
@@ -69,10 +74,38 @@
         proxy_set_header X-Forwarded-Proto $scheme;
         proxy_set_header X-Forwarded-Host $host;
         proxy_set_header X-Forwarded-Port $server_port;
-        proxy_read_timeout 60s;
-        proxy_intercept_errors on;
-        error_page 400 404 500 502 @redirect;
+        proxy_connect_timeout 1s;
+        proxy_read_timeout 15s;
+        proxy_next_upstream off;
+        proxy_intercept_errors off;
     }
-    location @redirect { return 444; }
 }
 server { listen 443 ssl default_server; server_name _; ssl_reject_handshake on; }
+
+server {
+    listen 443 ssl;
+    http2 on;
+    server_name gateway-api.example.com;
+    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
+    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
+    client_max_body_size 256k;
+    access_log /var/log/nginx/access.log subscription_safe;
+    location /api/v1/ {
+        # Optional: allow 203.0.113.10; deny all;
+        limit_req zone=gateway_api burst=40 nodelay;
+        limit_req_status 429;
+        proxy_pass http://gateway_management;
+        proxy_http_version 1.1;
+        proxy_set_header Host $host;
+        proxy_set_header Connection "";
+        proxy_set_header Authorization $http_authorization;
+        proxy_set_header X-Real-IP $remote_addr;
+        proxy_set_header X-Forwarded-For $remote_addr;
+        proxy_set_header X-Forwarded-Proto $scheme;
+        proxy_connect_timeout 2s;
+        proxy_read_timeout 10s;
+        proxy_intercept_errors off;
+        proxy_next_upstream off;
+    }
+    location / { return 404; }
+}
```

</details>

<details><summary>Full nginx.conf after the changes (fail-open)</summary>

```nginx
server_names_hash_bucket_size 64;
ssl_protocols TLSv1.2 TLSv1.3;
gzip_vary on;
gzip_proxied any;
gzip_types application/json application/javascript text/plain text/css;
map $http_upgrade $connection_upgrade { default upgrade; "" close; }
# Illustrative access gate only, not a substitute for application authentication.
map $cookie_panel_gate $auth_cookie { default 0; "REPLACE_WITH_RANDOM_GATE" 1; }
map $arg_panel_gate $auth_query { default 0; "REPLACE_WITH_RANDOM_GATE" 1; }
map "$auth_cookie$auth_query" $authorized { default 0; ~1 1; }
map $arg_panel_gate $set_cookie_header {
    default "";
    "REPLACE_WITH_RANDOM_GATE" "panel_gate=REPLACE_WITH_RANDOM_GATE; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000";
}
upstream remnawave { server 127.0.0.1:3000; }
upstream subscription_gateway {
    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
    server 127.0.0.1:3010 backup;
    keepalive 32;
}
upstream gateway_management { server 127.0.0.1:3021; keepalive 16; }
limit_req_zone $binary_remote_addr zone=gateway_api:10m rate=20r/s;
log_format subscription_safe '$remote_addr $request_method $status $request_time';
server {
    listen 443 ssl;
    http2 on;
    server_name panel.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    access_log off;
    add_header Set-Cookie $set_cookie_header;
    location / {
        if ($authorized = 0) { return 444; }
        proxy_pass http://remnawave;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_read_timeout 60s;
    }
    location ^~ /oauth2/ {
        if ($arg_code = "") { return 444; }
        if ($arg_state = "") { return 444; }
        proxy_pass http://remnawave;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
    }
}
server {
    listen 443 ssl;
    http2 on;
    server_name sub.example.com sub-alt.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    gzip on;
    access_log /var/log/nginx/access.log subscription_safe;
    # Error logs may still contain request URI; restrict access and retention.
    location / {
        proxy_pass http://subscription_gateway;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_connect_timeout 1s;
        proxy_read_timeout 15s;
        proxy_next_upstream error timeout;
        proxy_next_upstream_tries 2;
        proxy_intercept_errors off;
    }
}
server { listen 443 ssl default_server; server_name _; ssl_reject_handshake on; }

server {
    listen 443 ssl;
    http2 on;
    server_name gateway-api.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    client_max_body_size 256k;
    access_log /var/log/nginx/access.log subscription_safe;
    location /api/v1/ {
        # Optional: allow 203.0.113.10; deny all;
        limit_req zone=gateway_api burst=40 nodelay;
        limit_req_status 429;
        proxy_pass http://gateway_management;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header Authorization $http_authorization;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_read_timeout 10s;
        proxy_intercept_errors off;
        proxy_next_upstream off;
    }
    location / { return 404; }
}
```

</details>

<details><summary>Full nginx.conf after the changes (fail-closed)</summary>

```nginx
server_names_hash_bucket_size 64;
ssl_protocols TLSv1.2 TLSv1.3;
gzip_vary on;
gzip_proxied any;
gzip_types application/json application/javascript text/plain text/css;
map $http_upgrade $connection_upgrade { default upgrade; "" close; }
# Illustrative access gate only, not a substitute for application authentication.
map $cookie_panel_gate $auth_cookie { default 0; "REPLACE_WITH_RANDOM_GATE" 1; }
map $arg_panel_gate $auth_query { default 0; "REPLACE_WITH_RANDOM_GATE" 1; }
map "$auth_cookie$auth_query" $authorized { default 0; ~1 1; }
map $arg_panel_gate $set_cookie_header {
    default "";
    "REPLACE_WITH_RANDOM_GATE" "panel_gate=REPLACE_WITH_RANDOM_GATE; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000";
}
upstream remnawave { server 127.0.0.1:3000; }
upstream subscription_gateway {
    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
    keepalive 32;
}
upstream gateway_management { server 127.0.0.1:3021; keepalive 16; }
limit_req_zone $binary_remote_addr zone=gateway_api:10m rate=20r/s;
log_format subscription_safe '$remote_addr $request_method $status $request_time';
server {
    listen 443 ssl;
    http2 on;
    server_name panel.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    access_log off;
    add_header Set-Cookie $set_cookie_header;
    location / {
        if ($authorized = 0) { return 444; }
        proxy_pass http://remnawave;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_read_timeout 60s;
    }
    location ^~ /oauth2/ {
        if ($arg_code = "") { return 444; }
        if ($arg_state = "") { return 444; }
        proxy_pass http://remnawave;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
    }
}
server {
    listen 443 ssl;
    http2 on;
    server_name sub.example.com sub-alt.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    gzip on;
    access_log /var/log/nginx/access.log subscription_safe;
    # Error logs may still contain request URI; restrict access and retention.
    location / {
        proxy_pass http://subscription_gateway;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_connect_timeout 1s;
        proxy_read_timeout 15s;
        proxy_next_upstream off;
        proxy_intercept_errors off;
    }
}
server { listen 443 ssl default_server; server_name _; ssl_reject_handshake on; }

server {
    listen 443 ssl;
    http2 on;
    server_name gateway-api.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    client_max_body_size 256k;
    access_log /var/log/nginx/access.log subscription_safe;
    location /api/v1/ {
        # Optional: allow 203.0.113.10; deny all;
        limit_req zone=gateway_api burst=40 nodelay;
        limit_req_status 429;
        proxy_pass http://gateway_management;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header Authorization $http_authorization;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_read_timeout 10s;
        proxy_intercept_errors off;
        proxy_next_upstream off;
    }
    location / { return 404; }
}
```

</details>

#### Variant: `upstream json`

A common Subscription Page setup: Nginx runs on the host network and the subscription domain is proxied to `upstream json`:

```nginx
upstream json {
    server 127.0.0.1:3010;
}
```

The install script can make these edits itself, with a copy of the original, a confirmation, `nginx -t`, automatic restore on failure and a rollback command (`sudo bash install.sh --switch-nginx`, details in [Switching Nginx with the script](#switching-nginx-with-the-script)). Below is the same for a manual switch.

The subscription `server` block barely changes; there are three edits (domains and certificate paths below are examples, use your own). The `# remnawave-subscription-gateway: …` lines are marker comments the script uses to recognize an applied change; you may leave them out when editing by hand:

1. **`upstream json`**: the gateway `127.0.0.1:3020` becomes the first server and the Subscription Page `127.0.0.1:3010` stays as `backup`. If the gateway is down, subscriptions keep working directly, without blocks (fail-open). For fail-closed, remove the `backup` line.
2. **The subscription domain's `location /`**: everything up to `proxy_send_timeout` stays; `proxy_read_timeout 60s`, `proxy_intercept_errors on` and `error_page ... @redirect` are replaced by short timeouts, `proxy_next_upstream error timeout` and `proxy_intercept_errors off`. The `location @redirect` block may stay; it is simply no longer used.
3. **A new `server` for the management API** (`gateway-api.example.com` → `127.0.0.1:3021`, `/api/v1/` only). If your certificate covers `*.example.com`, reuse it; check with `openssl x509 -in fullchain.pem -noout -ext subjectAltName` (look for `DNS:*.example.com`). The API domain needs a DNS record pointing to this server and `MANAGEMENT_TRUSTED_HOSTS=gateway-api.example.com` in the gateway settings.

```diff
--- a/nginx.conf
+++ b/nginx.conf
@@ -3,7 +3,10 @@
 map $http_upgrade $connection_upgrade { default upgrade; "" close; }

 upstream json {
-    server 127.0.0.1:3010;
+    # remnawave-subscription-gateway: the gateway first, Subscription Page as backup (fail-open)
+    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
+    server 127.0.0.1:3010 backup;
+    keepalive 32;
 }

 server {
@@ -28,9 +31,12 @@
         proxy_set_header X-Forwarded-Host $host;
         proxy_set_header X-Forwarded-Port $server_port;
         proxy_send_timeout 60s;
-        proxy_read_timeout 60s;
-        proxy_intercept_errors on;
-        error_page 400 404 500 502 @redirect;
+        # remnawave-subscription-gateway: gateway responses reach the client unchanged (no error_page @redirect)
+        proxy_connect_timeout 1s;
+        proxy_read_timeout 15s;
+        proxy_next_upstream error timeout;
+        proxy_next_upstream_tries 2;
+        proxy_intercept_errors off;
     }

     location @redirect {
@@ -38,6 +44,37 @@
     }
 }

+# remnawave-subscription-gateway: management API, only /api/v1/ to 127.0.0.1:3021
+server {
+    server_name gateway-api.example.com;
+    listen 443 ssl;
+    http2 on;
+
+    ssl_certificate "/etc/nginx/ssl/example.com/fullchain.pem";
+    ssl_certificate_key "/etc/nginx/ssl/example.com/privkey.pem";
+    ssl_trusted_certificate "/etc/nginx/ssl/example.com/fullchain.pem";
+
+    client_max_body_size 256k;
+
+    location /api/v1/ {
+        proxy_pass http://127.0.0.1:3021;
+        proxy_http_version 1.1;
+        proxy_set_header Host $host;
+        proxy_set_header Connection "";
+        proxy_set_header X-Real-IP $remote_addr;
+        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
+        proxy_set_header X-Forwarded-Proto $scheme;
+        proxy_connect_timeout 2s;
+        proxy_read_timeout 10s;
+        proxy_intercept_errors off;
+        proxy_next_upstream off;
+    }
+
+    location / {
+        return 404;
+    }
+}
+
 server {
     listen 443 ssl default_server;
     server_name _;
```

<details><summary>Full example after the changes (`upstream json`)</summary>

```nginx
# A common Remnawave Subscription Page setup: Nginx on the host network, `upstream json`.
# Only the parts that matter for the gateway are shown; keep your panel server blocks as they are.
map $http_upgrade $connection_upgrade { default upgrade; "" close; }

upstream json {
    # remnawave-subscription-gateway: the gateway first, Subscription Page as backup (fail-open)
    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
    server 127.0.0.1:3010 backup;
    keepalive 32;
}

server {
    server_name sub.example.com;
    listen 443 ssl;
    http2 on;
    gzip on;

    ssl_certificate "/etc/nginx/ssl/example.com/fullchain.pem";
    ssl_certificate_key "/etc/nginx/ssl/example.com/privkey.pem";
    ssl_trusted_certificate "/etc/nginx/ssl/example.com/fullchain.pem";

    location / {
        proxy_http_version 1.1;
        proxy_pass http://json;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_send_timeout 60s;
        # remnawave-subscription-gateway: gateway responses reach the client unchanged (no error_page @redirect)
        proxy_connect_timeout 1s;
        proxy_read_timeout 15s;
        proxy_next_upstream error timeout;
        proxy_next_upstream_tries 2;
        proxy_intercept_errors off;
    }

    location @redirect {
        return 444;
    }
}

# remnawave-subscription-gateway: management API, only /api/v1/ to 127.0.0.1:3021
server {
    server_name gateway-api.example.com;
    listen 443 ssl;
    http2 on;

    ssl_certificate "/etc/nginx/ssl/example.com/fullchain.pem";
    ssl_certificate_key "/etc/nginx/ssl/example.com/privkey.pem";
    ssl_trusted_certificate "/etc/nginx/ssl/example.com/fullchain.pem";

    client_max_body_size 256k;

    location /api/v1/ {
        proxy_pass http://127.0.0.1:3021;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_read_timeout 10s;
        proxy_intercept_errors off;
        proxy_next_upstream off;
    }

    location / {
        return 404;
    }
}

server {
    listen 443 ssl default_server;
    server_name _;
    ssl_reject_handshake on;
}
```

</details>

Order: back up `nginx.conf` → `docker compose up -d` for the gateway and `curl -fsS http://127.0.0.1:3021/readyz` → check your own subscription through the gateway with `curl -sS -o /dev/null -w '%{http_code}\n' -H 'User-Agent: Happ/1.0' http://127.0.0.1:3020/<shortUuid>` (expect `200`) → edit → `nginx -t && nginx -s reload`. Rollback: restore the `nginx.conf.pre-gateway` copy and run `nginx -t && nginx -s reload` again.

Test and apply: `nginx -t && nginx -s reload` (if Nginx runs in a container, run the same through `docker exec <nginx-container>`, for example `docker exec remnawave-nginx nginx -t`).

Testing before the switch, rollback and notes on the configurations are in [Remnawave integration](en-integrate-remnawave); certificates in [TLS](en-integrate-tls).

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
cd /opt/subscription-gateway   # the gateway directory
docker compose config -q && docker compose up -d
docker compose ps
```

The gateway listens on loopback only: subscription port `3020`, management port `3021`. PostgreSQL and Valkey stay on a private network. Migrations run automatically (`AUTO_MIGRATE=true`); the gateway starts even when storage is not ready yet.

Never run `docker compose down -v` on an installation with data: it deletes the volumes.

### 4. Check health and create a token

```bash
curl -fsS http://127.0.0.1:3021/healthz     # liveness
curl -fsS http://127.0.0.1:3021/readyz      # JSON shows schemaReady, managementReady
cd /opt/subscription-gateway   # the gateway directory
docker compose exec gateway gateway token:create     # skip if MANAGEMENT_API_TOKEN is set
```

See [Health and metrics](en-operate-health) for the meaning of the readiness fields and [Authentication](en-api-authentication) for tokens. Remove `MANAGEMENT_API_TOKEN` from `.env` after the first start: it only initializes an empty installation.

### Next steps

- Route traffic through Nginx and expose the management API: [Remnawave integration](en-integrate-remnawave) and [TLS](en-integrate-tls).
- Pin a version, upgrade, back up and roll back: [Upgrades](en-operate-upgrades).
- Block a first device: [Quickstart](en-quickstart#5-block-a-device).
