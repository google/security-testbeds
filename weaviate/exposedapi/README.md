# Weaviate Unauthenticated REST API Exposure Testbed

Containerized testbed for validating defensive detection of an **exposed, unauthenticated Weaviate vector database REST API** (`Weaviate_ExposedRestApi`; no CVE assigned — missing authentication / anonymous access misconfiguration).

Self-hosted Weaviate deployments commonly run with `AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true` (the default in standalone Docker quickstarts). When exposed without authentication or a restricting authorization policy on port `8080`, unauthenticated remote clients can introspect schemas (`/v1/schema`), inspect cluster status (`/v1/nodes`), dump stored documents and vector embeddings (`/v1/objects`, `/v1/graphql`), or poison and delete collections. Because anonymous access is an intentional deployment setting across all self-hosted releases, upgrading alone does not remediate it; this testbed runs the same pinned `1.41.3` release across one vulnerable and two safe configurations.

## Target Environment & Preconditions

* **Affected Versions:** All self-hosted Weaviate versions with `AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true` and no restricting authorization policy (tested on `1.41.3`).
* **Fixed Version:** N/A (configuration-based; set `AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=false`, enable API key or OIDC auth with RBAC/admin-list, and restrict ports `8080` and `50051`).
* **Pinned Image:** `cr.weaviate.io/semitechnologies/weaviate:1.41.3` *(if Docker Hub rate-limits unauthenticated pulls, `mirror.gcr.io/semitechnologies/weaviate:1.41.3` mirrors the identical image)*.
* **Instances Provided:**
  * `18090` (`weaviate-vuln`): `AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true`, no authz *(detected)*
  * `18091` (`weaviate-secured`): `AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=false` + API key `weaviate-testbed-secret-api-key` (`admin-user`) *(not detected — `401`)*
  * `18092` (`weaviate-adminlist-denied`): `AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true` + `AUTHORIZATION_ADMINLIST_ENABLED=true` (`admin-user` only) *(not detected — `403`)*
* **Detector Notes:**
  * `GET /` returns an unauthenticated `301` → `/v1` on all configurations, so the detector fingerprints directly via read-only `GET /v1/meta` (`200 OK`, `application/json`, `"hostname"`, `"modules"`, `"version"`), which immediately short-circuits with `401` on secured targets.
  * Read-only `GET /v1/nodes` (available since Weaviate `v1.16`) is paired with `GET /v1/schema` (`"classes":[`) without querying or mutating vector objects: on an empty `AUTHORIZATION_ADMINLIST_ENABLED=true` instance (`18092`), `/v1/schema` still returns `{"classes":[]}` (while returning `{"classes":null}` when populated), whereas `/v1/nodes` always returns `403 Forbidden`.

---

## Vulnerable Version (`weaviate-vuln`, Port `18090`)

### Setup

```sh
docker compose up -d weaviate-vuln
curl -i -sS http://127.0.0.1:18090/v1/.well-known/ready
# -> HTTP/1.1 200 OK
```

### Verification & Detector Action Mappings

#### Tsunami Detector Validation Curls (Read-Only)

1. **Fingerprint (`GET /v1/meta`)**:
   ```sh
   curl -i -sS http://127.0.0.1:18090/v1/meta
   ```
   *Response (`HTTP/1.1 200 OK`, `Content-Type: application/json`)*:
   ```json
   {"grpcMaxMessageSize":104858000,"hostname":"http://[::]:8080","modules":{...},"version":"1.41.3"}
   ```

2. **Schema Introspection (`GET /v1/schema`)**:
   ```sh
   curl -i -sS http://127.0.0.1:18090/v1/schema
   ```
   *Response (`HTTP/1.1 200 OK`, `Content-Type: application/json`)*:
   ```json
   {"classes":[]}
   ```

3. **Node Status Authorization Check (`GET /v1/nodes`)**:
   ```sh
   curl -i -sS http://127.0.0.1:18090/v1/nodes
   ```
   *Response (`HTTP/1.1 200 OK`, `Content-Type: application/json`)*:
   ```json
   {"nodes":[{"gitHash":"1f4003d","name":"weaviate-vuln","operationalMode":"ReadWrite","status":"HEALTHY","version":"1.41.3"}]}
   ```

#### Full Impact Lifecycle Verification (Vector Dump & Poisoning)

```sh
# Create collection, insert RAG document + vector, dump via REST & GraphQL, then clean up:
curl -sS -X POST http://127.0.0.1:18090/v1/schema -H "Content-Type: application/json" \
  -d '{"class":"RagSecretDoc","vectorizer":"none","properties":[{"name":"title","dataType":["text"]},{"name":"content","dataType":["text"]}]}'
curl -sS -X POST http://127.0.0.1:18090/v1/objects -H "Content-Type: application/json" \
  -d '{"class":"RagSecretDoc","properties":{"title":"Internal Policy","content":"Confidential RAG context"},"vector":[0.1,0.2,0.3,0.4]}'
curl -sS "http://127.0.0.1:18090/v1/objects?include=vector"
curl -sS -X POST http://127.0.0.1:18090/v1/graphql -H "Content-Type: application/json" \
  -d '{"query":"{ Get { RagSecretDoc { title content _additional { id vector } } } }"}'
curl -sS -X DELETE http://127.0.0.1:18090/v1/schema/RagSecretDoc
# -> All return HTTP/1.1 200 OK unauthenticated.
```

---

## Safe Versions

### 1. API-Key Enforced (`weaviate-secured`, Port `18091`)

```sh
docker compose up -d weaviate-secured
```

Unauthenticated requests to `/v1/meta` (detector stops here), `/v1/schema`, `/v1/nodes`, `/v1/objects`, and `/v1/graphql` all fail with `401 Unauthorized`:

```sh
curl -i -sS http://127.0.0.1:18091/v1/meta
curl -i -sS http://127.0.0.1:18091/v1/schema
curl -i -sS http://127.0.0.1:18091/v1/nodes
# -> HTTP/1.1 401 Unauthorized
# {"code":401,"message": "anonymous access not enabled. Please authenticate through one of the available methods: [API-keys]" }

# Authenticated sanity check:
curl -i -sS -H "Authorization: Bearer weaviate-testbed-secret-api-key" http://127.0.0.1:18091/v1/schema
# -> HTTP/1.1 200 OK | {"classes":[]}
```

### 2. Admin-List Restricted (`weaviate-adminlist-denied`, Port `18092`)

```sh
docker compose up -d weaviate-adminlist-denied
```

Anonymous access passes `/v1/meta` (`200 OK`), returns `{"classes":[]}` on an empty DB or `{"classes":null}` on a populated DB for `/v1/schema`, and is cleanly rejected with `403 Forbidden` on `/v1/nodes` (detector stops here), `/v1/objects`, `/v1/graphql`, and schema writes:

```sh
curl -i -sS http://127.0.0.1:18092/v1/nodes
# -> HTTP/1.1 403 Forbidden
# {"error":[{"message":"adminlist: authorization, forbidden action: user 'anonymous' has insufficient permissions to R [nodes/verbosity/minimal]"}]}

curl -i -sS http://127.0.0.1:18092/v1/objects
# -> HTTP/1.1 403 Forbidden
```

---

## Cleanup

```sh
docker compose down
```
