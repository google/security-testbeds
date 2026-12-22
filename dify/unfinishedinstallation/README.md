# Dify Uninitialized Installation (`/install` Setup) Testbed

Containerized testbed for validating defensive detection of an **exposed, uninitialized self-hosted Dify installation** (`Dify_UnfinishedInstall_ExposedUI`; no CVE assigned — exposed UI / uninitialized administrator setup misconfiguration).

On all self-hosted Dify editions (`DEPLOYMENT_EDITION != CLOUD`, i.e., `COMMUNITY` and `ENTERPRISE`), the initial setup wizard (`/install`) and bootstrap API (`/console/api/setup`) are unauthenticated by design until the first administrator account is created. When a fresh instance is exposed to the network before completing `/install` and without configuring `INIT_PASSWORD` (empty by default in Dify's Docker configuration), an unauthenticated remote client can send `POST /console/api/setup` to register the initial workspace owner account and gain full administrative control of the instance, including model provider credentials, knowledge bases, workflows, and plugins.

Because this is intentional first-time bootstrap behavior, there is no patched/fixed version. Instead, this testbed deploys the same pinned Dify `1.21.0` release across **one vulnerable configuration** and **two distinct safe configurations**.

## Target Environment & Preconditions

* **Affected Versions:** All self-hosted Dify versions (`COMMUNITY` and `ENTERPRISE`; historically `EDITION=SELF_HOSTED`) deployed without completing `/install` and without `INIT_PASSWORD` set (tested on `1.21.0`).
* **Fixed Version:** N/A (configuration/state-based exposure; remediated by completing `/install`, setting a non-empty `INIT_PASSWORD`, and restricting network access to `/install` and `/console/api/*`).
* **Container Images Used (official, pinned):**
  - `docker.io/langgenius/dify-api:1.21.0`
  - `docker.io/langgenius/dify-web:1.21.0`
  - `docker.io/library/postgres:15-alpine`
  - `docker.io/library/redis:6-alpine`
  - `docker.io/library/nginx:1.27-alpine`
* **Instances Provided:**

| Instance | Port | Database / Redis DBs | `INIT_PASSWORD` | Expected State |
|---|---|---|---|---|
| Vulnerable (`*-vuln`) | `18080` | `dify_vuln` / `0, 1` | `""` (unset) | Uninitialized, exposed (detected) |
| Safe — Initialized (`*-initialized`) | `18081` | `dify_initialized` / `2, 3` | `""` (unset) | Setup completed via `POST /console/api/setup` (not detected) |
| Safe — Guarded (`*-guarded`) | `18082` | `dify_guarded` / `4, 5` | `LabInitPass123!` | Uninitialized, gated by `INIT_PASSWORD` (not detected) |

### Version Pinning & Configuration Notes

* **Minimal stack:** Only `api`, `web`, `nginx`, `db` (PostgreSQL), and `redis` are started. Optional services not required for `/`, `/install`, and `/console/api/{setup,init}` (Celery workers, vector stores, sandbox, plugin daemon, SSRF proxy, agent backend) are omitted to keep the testbed lightweight.
* **Isolated state on shared backing services:** `init-db.sql` creates `dify_initialized` and `dify_guarded` alongside the default `dify_vuln` database. Each `api-*` instance uses its own PostgreSQL database and Redis DB indices, and each `web-*` instance sets `SERVER_CONSOLE_API_URL` to its matching `api-*` container so SSR redirects do not cross-talk.
* **No outbound telemetry / update checks:** `CHECK_UPDATE_URL=""` and `NEXT_TELEMETRY_DISABLED="1"` are set on all instances.
* **First-boot migrations:** Each `api-*` container runs `MIGRATION_ENABLED="true"` (`flask db upgrade`) on startup; allow roughly 1–2 minutes after `docker compose up -d` for Alembic migrations to finish and Gunicorn to listen on port `5001` before running `curl` or Tsunami.
* **Docker & Podman compatibility:** Fully qualified `docker.io/` image references are used, `nginx.conf.template` uses static upstream hostnames (via `envsubst` with `NGINX_ENVSUBST_FILTER`) instead of Docker's `127.0.0.11` DNS resolver, and `depends_on` uses `condition: service_started` with `restart: unless-stopped` (avoiding rootless Podman healthcheck-runner failures).
* **Testbed-only credentials:** `SECRET_KEY`, `DB_PASSWORD`, `REDIS_PASSWORD`, `DIFY_AGENT_API_TOKEN`, `AGENT_BACKEND_API_TOKEN`, and `INIT_PASSWORD` (`LabInitPass123!`) are placeholder values for local testing only.

### Detector Design Notes

* **Title fingerprinting (`expect_any` on `/` and `/install`):** `GET /` (with `/install` fallback; redirects followed by default) matches either `<title>Dify` or ` - Dify</title>`. Older Dify releases render `<title>Dify</title>`, whereas Dify `1.21.0` renders `<Page> - Dify</title>` (e.g., `<title>Home - Dify</title>` on `/` and `<title>Setting up an admin account - Dify</title>` on `/install`). Matching only `<title>Dify` (as in `projectdiscovery/nuclei-templates`'s `dify-panel.yaml`) would false-negative on `1.21.0`.
* **Pairing `GET /console/api/setup` with `GET /console/api/init`:** On an uninitialized instance protected by `INIT_PASSWORD` (port `18082`), `/install` still returns `HTTP 200 OK` and `GET /console/api/setup` still returns `{"step":"not_started","setup_at":null}`, even though `POST /console/api/setup` is rejected with `HTTP 401`. Without a session cookie, `GET /console/api/init` returns `{"status":"finished"}` when `INIT_PASSWORD` is unset and `{"status":"not_started"}` when `INIT_PASSWORD` is configured. Checking both read-only endpoints together prevents false positives on `INIT_PASSWORD`-protected deployments (unlike templates that only check `/console/api/setup`).
* **Whitespace-tolerant JSON matching:** Because `action_http.proto` `Expectation` only supports substring `contains`, the detector uses `extract_all` with RE2-compatible regexes (`"step"\s*:\s*"(not_started)"` and `"status"\s*:\s*"(finished)"`) alongside `Content-Type: application/json` to match both compact and spaced JSON across Dify 0.x/1.x (and regardless of whether `setup_at` is present).
* **Strictly read-only (no `POST` probes):** The detector never sends `POST /console/api/setup` (which would register an admin account and lock out the operator) or `POST /console/api/init` (an authentication attempt that writes `is_init_validated` to the session).
* **Why `/console/api/version` is excluded:** On `1.21.0`, `GET /console/api/version` without query parameters returns `HTTP 422`, and when queried with `current_version` it triggers an outbound request from the target to `CHECK_UPDATE_URL` (default `https://updates.dify.ai`). In addition, `api/controllers/console/version.py` is no longer present at that path on upstream `main`.
* **Why `X-Version` / `X-Env` headers are not matched:** Although Dify `1.21.0` still returns `X-Version: 1.21.0` and `X-Env: PRODUCTION` on `/console/api/*`, reverse proxies may strip them or future releases may remove them.
* **Scope & known edge case:**
  - Fingerprinting `/` and `/install` targets standard deployments where the web UI and `/console/api/*` share an origin (such as Dify's official Nginx proxy); a standalone `dify-api:5001` port exposed without the web frontend is not matched.
  - In an abnormal, partially initialized database where `dify_setups` has no row (`setup_at is None`) while `has_tenants()` is already `True`, `GET /console/api/setup` still returns `step: "not_started"` even though `POST /console/api/setup` rejects with `HTTP 403`. This cannot be distinguished using read-only `GET` requests.

---

## Vulnerable Configuration (Port `18080`)

### Setup

Start the vulnerable stack (or omit service names to start all three configurations at once):

```sh
docker compose up -d db redis api-vuln web-vuln nginx-vuln
```

Wait until `api-vuln` finishes database migrations and starts Gunicorn:

```sh
docker compose logs -f api-vuln
```

*(Look for `Database migration successful!` and `Listening at: http://0.0.0.0:5001`.)*

### Verification & Detector Action Mappings

#### Tsunami Detector Validation Curls (Read-Only)

1. **Fingerprint action (`GET /`, fallback `GET /install`)**:
   ```sh
   curl -i -s http://127.0.0.1:18080/ | head -n 20
   curl -i -s -L http://127.0.0.1:18080/ | grep -oE '<title>[^<]*</title>'
   curl -i -s http://127.0.0.1:18080/install | grep -oE '<title>[^<]*</title>'
   ```
   *Response*: `GET /` returns `HTTP/1.1 307 Temporary Redirect` with `location: /install` (body contains `<title>Home - Dify</title>`). Following redirects (or requesting `/install` directly) returns `HTTP/1.1 200 OK` (`Content-Type: text/html; charset=utf-8`) containing `<title>Setting up an admin account - Dify</title>` and `data-api-prefix="/console/api"`.

2. **Setup status action (`GET /console/api/setup`)**:
   ```sh
   curl -i -s http://127.0.0.1:18080/console/api/setup
   ```
   *Response (`HTTP/1.1 200 OK`, `Content-Type: application/json`)*:
   ```json
   {"step":"not_started","setup_at":null}
   ```

3. **Init-password gate action (`GET /console/api/init`)**:
   ```sh
   curl -i -s http://127.0.0.1:18080/console/api/init
   ```
   *Response (`HTTP/1.1 200 OK`, `Content-Type: application/json`)*:
   ```json
   {"status":"finished"}
   ```

*(Do **not** send `POST /console/api/setup` to port `18080` if you want to keep it uninitialized for Tsunami scanning. To verify the unauthenticated admin registration lifecycle, run the `POST` against port `18081` below, which starts in the exact same configuration.)*

---

## Safe Configurations

### 1. Initialized Instance (Port `18081`)

#### Setup & Setup-Lifecycle Proof

Start the `*-initialized` stack:

```sh
docker compose up -d db redis api-initialized web-initialized nginx-initialized
```

Once `api-initialized` finishes migrations, it starts uninitialized (`GET /console/api/setup` returns `{"step":"not_started","setup_at":null}` and `GET /console/api/init` returns `{"status":"finished"}`). Complete initial setup with an unauthenticated `POST /console/api/setup` (this both demonstrates the unauthenticated registration behavior on an uninitialized instance without `INIT_PASSWORD` and transitions `18081` into the safe initialized state):

```sh
curl -i -s -X POST http://127.0.0.1:18081/console/api/setup \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","name":"Lab Admin","password":"LabAdminPassword123!"}'
```

*Response (`HTTP/1.1 201 CREATED`)*:

```json
{"result":"success"}
```

#### Verification & Detector Action Mappings (After Setup)

1. **Fingerprint action (`GET /` and `GET /install`)**:
   ```sh
   curl -i -s http://127.0.0.1:18081/ | head -n 20
   curl -i -s http://127.0.0.1:18081/install | head -n 20
   ```
   *Response*: `GET /` returns `HTTP/1.1 307 Temporary Redirect` (`location: /auth/refresh?redirect_url=%2F`, which redirects `303` to `/signin?redirect_url=%2F`, `200 OK`). `GET /install` returns `HTTP/1.1 307 Temporary Redirect` (`location: /signin`).

2. **Setup status action (`GET /console/api/setup`) — detector stops here**:
   ```sh
   curl -i -s http://127.0.0.1:18081/console/api/setup
   ```
   *Response (`HTTP/1.1 200 OK`, `Content-Type: application/json`)*:
   ```json
   {"step":"finished","setup_at":"2026-12-22T05:39:02"}
   ```

3. **Init-password gate (`GET /console/api/init`)**:
   ```sh
   curl -i -s http://127.0.0.1:18081/console/api/init
   ```
   *Response (`HTTP/1.1 200 OK`)*:
   ```json
   {"status":"finished"}
   ```

4. **Repeat `POST /console/api/setup` rejection check**:
   ```sh
   curl -i -s -X POST http://127.0.0.1:18081/console/api/setup \
     -H "Content-Type: application/json" \
     -d '{"email":"second@example.com","name":"Second Admin","password":"LabAdminPassword123!"}'
   ```
   *Response (`HTTP/1.1 403 FORBIDDEN`)*:
   ```json
   {"error":{"type":"authorization_error","message":"Forbidden","status":403}}
   ```

### 2. `INIT_PASSWORD`-Protected Instance (Port `18082`)

#### Setup

Start the `*-guarded` stack (configured with `INIT_PASSWORD=LabInitPass123!`):

```sh
docker compose up -d db redis api-guarded web-guarded nginx-guarded
```

#### Verification & Detector Action Mappings

1. **Fingerprint action (`GET /` and `GET /install`)**:
   ```sh
   curl -i -s http://127.0.0.1:18082/ | head -n 20
   curl -i -s http://127.0.0.1:18082/install | grep -oE '<title>[^<]*</title>'
   ```
   *Response*: `GET /` returns `HTTP/1.1 307 Temporary Redirect` (`location: /init`). `GET /install` returns `HTTP/1.1 200 OK` containing `<title>Setting up an admin account - Dify</title>`.

2. **Setup status action (`GET /console/api/setup`)**:
   ```sh
   curl -i -s http://127.0.0.1:18082/console/api/setup
   ```
   *Response (`HTTP/1.1 200 OK`, `Content-Type: application/json`)*:
   ```json
   {"step":"not_started","setup_at":null}
   ```

3. **Init-password gate action (`GET /console/api/init`) — detector stops here**:
   ```sh
   curl -i -s http://127.0.0.1:18082/console/api/init
   ```
   *Response (`HTTP/1.1 200 OK`, `Content-Type: application/json`)*:
   ```json
   {"status":"not_started"}
   ```

4. **Unauthenticated `POST /console/api/setup` rejection check**:
   ```sh
   curl -i -s -X POST http://127.0.0.1:18082/console/api/setup \
     -H "Content-Type: application/json" \
     -d '{"email":"admin@example.com","name":"Lab Admin","password":"LabAdminPassword123!"}'
   ```
   *Response (`HTTP/1.1 401 UNAUTHORIZED`)*:
   ```json
   {"error":{"type":"authentication_error","message":"Unauthorized","status":401}}
   ```

---

## Cleanup

Stop all containers and remove the PostgreSQL volume (so subsequent runs start cleanly uninitialized):

```sh
docker compose down -v
```
