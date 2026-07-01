# RaaS Frontend

This app is the web interface for RaaS. It handles admin authentication, project creation, document uploads, ingestion triggers, and retrieval queries against the backend API.

## Responsibilities

- admin login/logout flow
- create and delete projects
- upload project documents
- trigger ingest runs
- query indexed content from the browser

## Local Development

From the repo root, install backend dependencies:

```bash
uv sync
```

Start Chroma from the repo root in one terminal:

```bash
uv run chroma run --host 127.0.0.1 --port 8001 --path data/chroma
```

Start the API from the repo root in another terminal:

```bash
uv run uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

From this frontend directory, install dependencies and start the app:

```bash
npm install
npm run dev
```

If you prefer Docker for the backend services, run this from the repo root instead:

```bash
docker compose up -d
```

Default local app URL:

```text
http://localhost:3000
```

## Notes

- The frontend is part of the main RaaS repo and is not intended to be deployed as a standalone product.
- Project and API behavior are documented in the root [README.md](../README.md) and [DEV_README.md](../DEV_README.md).
