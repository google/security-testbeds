FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y git && rm -rf /var/lib/apt/lists/*

ARG VERSION=v1.0.1

# Clone official repository at the specified release tag (v1.0.1 vulnerable, v1.0.2 patched)
RUN git clone --depth 1 --branch "${VERSION}" https://github.com/IBM/mcp-context-forge.git /opt/mcp-context-forge

WORKDIR /opt/mcp-context-forge/mcp-servers/python/python_sandbox_server

RUN pip install --no-cache-dir . fastapi uvicorn

EXPOSE 8080

CMD ["python", "src/python_sandbox_server/server_fastmcp.py", "--transport", "http", "--host", "0.0.0.0", "--port", "8080"]
