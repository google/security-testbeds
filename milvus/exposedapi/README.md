# Milvus Unauthenticated REST API & Default Root Credentials Testbed

Containerized testbed for validating defensive detection of **unauthenticated Milvus v2 REST API exposure** (`Milvus_ExposedApi`; CWE-306) and **retained default root credentials (`root:Milvus`)** (`Milvus_DefaultCredentials`; CWE-798 / CWE-1188). No CVE is assigned; both are configuration/credential exposures affecting self-hosted Milvus deployments.

Self-hosted Milvus instances ship with `common.security.authorizationEnabled: false` by default, exposing the multiplexed gRPC and RESTful v2 API (`/v2/vectordb/*`) on port `19530` without authentication. When operators enable `authorizationEnabled: true`, Milvus initializes a built-in `root` superuser with default password `Milvus`; modifying `common.security.defaultRootPassword` after initial bootstrap does not rotate an existing root password (operators must call `update_password`). Upgrading Milvus alone does not remediate either issue.

## Target Environment & Preconditions

* **Affected Versions:** All self-hosted Milvus 2.x (and 3.x) versions with `authorizationEnabled=false` or unchanged `root:Milvus` credentials; REST v2 (`/v2/vectordb/*`) covers Milvus `>= 2.4.0` (tested on `v2.6.28`).
* **Fixed Version:** N/A (configuration-driven; set `common.security.authorizationEnabled=true`, rotate the `root` password via `update_password`, and restrict ports `19530` and `9091`).
* **Pinned Image:** `milvusdb/milvus:v2.6.28` in single-container standalone mode (`ETCD_USE_EMBED=true`, `COMMON_STORAGETYPE=local`, mounted `embedEtcd.yaml`). *(If Docker Hub rate-limits pulls, `mirror.gcr.io/milvusdb/milvus:v2.6.28` mirrors the identical image.)*
* **Instances Provided:**
  * `19530` / `19091` (`milvus-unauth`): `authorizationEnabled=false` *(detected by `Milvus_ExposedApi`; NOT detected by `Milvus_DefaultCredentials`)*
  * `19531` / `19092` (`milvus-default-creds`): `authorizationEnabled=true`, default `root:Milvus` *(NOT detected by `Milvus_ExposedApi`; detected by `Milvus_DefaultCredentials`)*
  * `19532` / `19093` (`milvus-hardened`): `authorizationEnabled=true`, rotated password `MilvusLabStrongPassword!2026` *(NOT detected by either plugin)*
* **Detector Design Notes:**
  * Port `19530` multiplexes gRPC and HTTP REST v2 via `cmux` (`GET /` returns `404 page not found`), while port `9091` serves `/healthz` and metrics (`POST /v2/vectordb/collections/list` returns `404` on `9091`).
  * `Milvus_ExposedApi` fingerprints via read-only `POST /v2/vectordb/roles/list` (available since `v2.4.0`, asserting built-in `"admin"` and `"public"` roles; `/v2/vectordb/databases/list` was only added in `v2.4.18`) and confirms unauthenticated collection listing via `POST /v2/vectordb/collections/list` (`"data":[`).
  * Both plugins accept JSON `"code":0` (`v2.4.3+`) and `"code":200` (`v2.4.0`–`v2.4.2` `wrapperReturnList`), paired with `"data":[` so error code `200` (`ErrPartitionNotFound`, which returns `"message"` without `"data"`) cannot match.
  * `Milvus_DefaultCredentials` gates on unauthenticated `POST /v2/vectordb/collections/list` returning Milvus's auth error (`application/json`, `"code":1800`, `"user hasn't authenticated"`; HTTP status is left unconstrained to handle both `401` on `v2.5+`/`v2.6+` and `200`-wrapped `code:1800` on older `v2.4.x` gateways) before issuing a single bounded read-only request with `Authorization: Bearer root:Milvus`.
  * `X-Milvus-Trace-Id` (added in `v2.6.x`) is intentionally not required so `v2.4.x` and `v2.5.x` remain supported.

---

## Vulnerable State 1: Unauthenticated API (`milvus-unauth`, Port `19530`)

### Setup

```sh
docker compose up -d milvus-unauth
curl -i -sS http://127.0.0.1:19091/healthz
# -> HTTP/1.1 200 OK | OK
```

### Verification & Detector Action Mappings

#### Tsunami Detector Validation Curls (Read-Only)

1. **Fingerprint (`POST /v2/vectordb/roles/list`)**:
   ```sh
   curl -i -sS -X POST http://127.0.0.1:19530/v2/vectordb/roles/list \
     -H "Content-Type: application/json" -d '{}'
   # -> HTTP/1.1 200 OK | {"code":0,"data":["admin","public"]}
   ```
2. **Unauthenticated Collection Listing (`POST /v2/vectordb/collections/list`)**:
   ```sh
   curl -i -sS -X POST http://127.0.0.1:19530/v2/vectordb/collections/list \
     -H "Content-Type: application/json" -d '{}'
   # -> HTTP/1.1 200 OK | {"code":0,"data":[]}
   ```

#### Full Impact Lifecycle Verification (Unauthenticated RAG Write/Read/Drop)

```sh
curl -sS -X POST http://127.0.0.1:19530/v2/vectordb/collections/create \
  -H "Content-Type: application/json" -d '{"collectionName":"lab_rag_test","dimension":4}'
curl -sS -X POST http://127.0.0.1:19530/v2/vectordb/entities/insert \
  -H "Content-Type: application/json" \
  -d '{"collectionName":"lab_rag_test","data":[{"id":1,"vector":[0.1,0.2,0.3,0.4],"doc":"internal-rag-secret"}]}'
curl -sS -X POST http://127.0.0.1:19530/v2/vectordb/entities/get \
  -H "Content-Type: application/json" -d '{"collectionName":"lab_rag_test","id":[1]}'
curl -sS -X POST http://127.0.0.1:19530/v2/vectordb/collections/drop \
  -H "Content-Type: application/json" -d '{"collectionName":"lab_rag_test"}'
# -> All succeed with HTTP/1.1 200 OK and "code":0 without credentials.
```

---

## Vulnerable State 2: Default Root Credentials (`milvus-default-creds`, Port `19531`)

### Setup

```sh
docker compose up -d milvus-default-creds
curl -i -sS http://127.0.0.1:19092/healthz
# -> HTTP/1.1 200 OK | OK
```

### Verification & Detector Action Mappings

1. **Auth-Required Gate (`Milvus_ExposedApi` stops here; `Milvus_DefaultCredentials` proceeds)**:
   ```sh
   curl -i -sS -X POST http://127.0.0.1:19531/v2/vectordb/collections/list \
     -H "Content-Type: application/json" -d '{}'
   # -> HTTP/1.1 401 Unauthorized | {"code":1800,"message":"user hasn't authenticated"}
   ```
2. **Single Bounded Default-Credential Check (`Authorization: Bearer root:Milvus`)**:
   ```sh
   curl -i -sS -X POST http://127.0.0.1:19531/v2/vectordb/collections/list \
     -H "Authorization: Bearer root:Milvus" -H "Content-Type: application/json" -d '{}'
   # -> HTTP/1.1 200 OK | {"code":0,"data":[]}
   ```
3. **Superuser Administrative Impact Verification (`users/list` + create/drop collection)**:
   ```sh
   curl -sS -X POST http://127.0.0.1:19531/v2/vectordb/users/list \
     -H "Authorization: Bearer root:Milvus" -H "Content-Type: application/json" -d '{}'
   # -> HTTP/1.1 200 OK | {"code":0,"data":["root"]}
   ```

---

## Safe Version (`milvus-hardened`, Port `19532`)

### Setup

```sh
docker compose up -d milvus-hardened
curl -i -sS http://127.0.0.1:19093/healthz
# -> HTTP/1.1 200 OK | OK
```

Both unauthenticated probes and `Authorization: Bearer root:Milvus` are rejected with `401 Unauthorized` (`code: 1800`), yielding 0 findings for both detectors:

```sh
curl -i -sS -X POST http://127.0.0.1:19532/v2/vectordb/collections/list \
  -H "Content-Type: application/json" -d '{}'
curl -i -sS -X POST http://127.0.0.1:19532/v2/vectordb/collections/list \
  -H "Authorization: Bearer root:Milvus" -H "Content-Type: application/json" -d '{}'
# -> HTTP/1.1 401 Unauthorized | {"code":1800,"message":"user hasn't authenticated"}

# Authenticated sanity check with rotated password:
curl -i -sS -X POST http://127.0.0.1:19532/v2/vectordb/collections/list \
  -H "Authorization: Bearer root:MilvusLabStrongPassword!2026" -H "Content-Type: application/json" -d '{}'
# -> HTTP/1.1 200 OK | {"code":0,"data":[]}
```

---

## Cleanup

```sh
docker compose down
```
