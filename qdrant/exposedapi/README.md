# Qdrant Security & Tsunami Detector Testing Environment

This directory contains a Docker Compose environment for testing **Qdrant Vector Database** deployments in both **Vulnerable (Unauthenticated)** and **Patched (Authenticated)** states against the Tsunami Security Scanner plugin.

## Architecture

- **`qdrant-vulnerable`**: Runs Qdrant v1.9.0 on port **6333** without API key authentication. Simulates a misconfigured RAG vector database exposed to the network.
- **`qdrant-patched`**: Runs Qdrant v1.9.0 on port **6335** with API key authentication enabled (`QDRANT__SERVICE__API_KEY=my-secure-api-key`). Simulates a securely configured deployment.

---

## Quick Start

### 1. Start the Environment
```bash
docker compose up -d
```

### 2. Verify Vulnerable Instance (Port 6333)
- **Fingerprint (GET `/`)**:
  ```bash
  curl -i http://localhost:6333/
  ```
- **Unauthenticated Collections Exfiltration (GET `/collections`)**:
  ```bash
  curl -i http://localhost:6333/collections
  ```
  *(Returns `200 OK` with collection details)*

### 3. Verify Patched / Authenticated Instance (Port 6335)
- **Unauthenticated Request (Should fail with 401)**:
  ```bash
  curl -i http://localhost:6335/collections
  ```
  *(Returns `401 Unauthorized` / `Must provide an API key`)*

- **Authenticated Request (With API Key)**:
  ```bash
  curl -i -H "api-key: my-secure-api-key" http://localhost:6335/collections
  ```
  *(Returns `200 OK`)*

### 4. Stop the Environment
```bash
docker compose down
```
