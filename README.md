<p align="center">
  <img src="docs/assets/banner.svg" alt="TrustCue Backend" width="100%">
</p>

<p align="center">
  <b>Privacy-first FastAPI backend powering TrustCue's optional Cloud AI analysis, Supabase authentication, durable quotas, and metadata-only sync.</b>
</p>

<p align="center">
  <a href="https://github.com/muhammadtaimoorajmal/trustcue-backend/actions/workflows/backend-ci.yml"><img alt="Backend CI" src="https://img.shields.io/github/actions/workflow/status/muhammadtaimoorajmal/trustcue-backend/backend-ci.yml?branch=main&style=flat-square&label=ci"></a>
  <a href="https://trustcue-backend.onrender.com/health"><img alt="Live API" src="https://img.shields.io/website?url=https%3A%2F%2Ftrustcue-backend.onrender.com%2Fhealth&style=flat-square&label=api&up_message=online&down_message=sleeping"></a>
  <img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <a href="backend/contracts/openapi.yaml"><img alt="OpenAPI 3.1" src="https://img.shields.io/badge/OpenAPI-3.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white"></a>
  <a href="https://ghcr.io/muhammadtaimoorajmal/trustcue-backend"><img alt="Container image" src="https://img.shields.io/badge/image-ghcr.io-2496ED?style=flat-square&logo=docker&logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#endpoints">Endpoints</a> ·
  <a href="#design">Design</a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#tests">Tests</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="https://github.com/muhammadtaimoorajmal/trustcue-mobile">Mobile App Repo</a>
</p>

---

## Overview

**TrustCue Backend** is the standalone FastAPI microservice backing optional cloud features for the **[TrustCue Android application](https://github.com/muhammadtaimoorajmal/trustcue-mobile)**.

TrustCue's core scam-indicator checks run **100% offline on the user's phone**. The mobile app contacts this API strictly when an authenticated user explicitly asks for an optional AI second opinion, manages their account/profile, or opts into metadata-only cross-device backup.

The production service is deployed via Docker on **Render** at [`https://trustcue-backend.onrender.com`](https://trustcue-backend.onrender.com). On Render's free tier, idle instances spin down after quiet periods, so the initial request after inactivity can take ~30–50 seconds.

---

## Architecture

```mermaid
flowchart LR
    Mobile["TrustCue Android App<br/>(trustcue-mobile · offline-first)"] -- "HTTPS + Bearer JWT<br/>(with explicit user consent)" --> API["FastAPI Service<br/>(trustcue-backend · Render)"]
    API --> Ground["Untrusted-Input Framing<br/>Schema + Exact UTF-16 Grounding"]
    Ground --> Groq["Groq Cloud LLM<br/>(no customer training)"]
    API --> Supabase[("Supabase PostgreSQL 17<br/>Auth · Storage · Forced RLS")]
```

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **API Runtime** | FastAPI, Python 3.13, Uvicorn, Pydantic v2 | Request validation, rate/concurrency limiting, sanitized error envelopes, OpenAPI 3.1 contract |
| **Authentication** | Supabase GoTrue + `PyJWT` (`ES256` JWKS) | Cryptographic bearer token verification, RFC 4122 subject validation, fail-closed `anon` rejection |
| **Cloud AI Engine** | Groq Cloud API (`httpx` streaming + caps) | Consent-gated AI analysis with strict JSON output checks and byte-exact UTF-16 quote grounding |
| **Quota & Sync** | Supabase PostgREST + Durable RPCs | Atomic daily quota reservations (`15/day`) with safe reaper + 6-key metadata-only report sync |
| **Deployment** | Non-root Docker (`python:3.13-slim`), Render, GHCR | `/health` & `/ready` probes, automated CI, multi-arch image publishing on releases |

---

## Endpoints

| Method | Path | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Liveness, service version (`1.0.1`), and uptime | None |
| `GET` | `/ready` | Live readiness across auth JWKS, PostgREST DB, and Groq config | None |
| `POST` | `/api/v1/analysis/ai` | Consent-gated AI analysis returning strictly grounded findings | Bearer JWT |
| `GET` `PATCH` | `/api/v1/account/profile` | Read or update display name, private avatar path, and sync opt-in | Bearer JWT |
| `DELETE` | `/api/v1/account` | Cascade-delete Supabase Auth user, storage objects, quotas, and synced data | Bearer JWT |
| `GET` `POST` `DELETE` | `/api/v1/sync/reports` | Delta-pull, batch-push, or atomically purge 6-field report summaries | Bearer JWT |

Full machine-readable contract: [`backend/contracts/openapi.yaml`](backend/contracts/openapi.yaml).

---

## Design

- **Consent first.** `POST /api/v1/analysis/ai` rejects requests unless explicit upload consent metadata is present.
- **Grounded AI output.**
  - User-reviewed text is wrapped in `<untrusted_message_content>` XML boundaries with external tools disabled.
  - Model completions must parse as strict JSON without duplicate keys or `NaN`/`Infinity`.
  - Every finding must match an exact UTF-16 substring in the submitted text or it is dropped automatically.
- **Durable quotas.** Daily limits (`15/day` UTC reset) are reserved and committed atomically in PostgreSQL (`ai_quota_reservations`). Database unavailability fails closed with retryable HTTP `503`.
- **Minimal metadata sync.** Report backup enforces a strict 6-field allowlist (`formatVersion`, `outcomeState`, `hasAiAnalysis`, `indicatorCount`, `categories`, `source`). Message text, excerpts, screenshots, and content hashes are never accepted or stored.
- **Defence in depth.**
  - Streaming request body size limit (`1 MB` cap -> HTTP `413`).
  - Sliding-window per-user rate limit (`10 req/min` -> HTTP `429` with `Retry-After`) and per-user concurrency lock.
  - Privacy-safe JSON logs stripping query strings, request bodies, authorization headers, and hashes.
  - Container runs strictly as non-root `appuser` (`UID 10001`).

---

## Repository Structure

```text
trustcue-backend/
├── backend/
│   ├── contracts/openapi.yaml          # Authoritative OpenAPI 3.1.0 specification
│   ├── docs/                           # Architecture, privacy, auth/DB design & setup guides
│   ├── src/trustcue_backend/           # FastAPI app, routes, schemas, core guards, providers, services
│   ├── tests/                          # 193 unit, integration, contract, abuse & privacy tests
│   ├── .env.example                    # Safe environment configuration template (no secrets)
│   ├── pyproject.toml                  # Ruff, pytest, and setuptools configuration
│   ├── requirements.txt                # Production runtime dependencies
│   └── requirements-dev.txt            # Linting, OpenAPI validation & pytest dependencies
├── docs/assets/banner.svg              # Repository header graphic
├── .github/                            # Backend CI, GHCR image workflow, issue & PR templates
├── Dockerfile                          # Non-root python:3.13-slim production container
├── Procfile                            # Process runner entrypoint
├── render.yaml                         # Render Web Service infrastructure-as-code blueprint
├── .dockerignore                       # Excludes .env, caches, tests & secrets from image layers
└── .python-version                     # Pinned Python 3.13 runtime
```

---

## Run locally

### Option 1: Python virtual environment

```bash
git clone https://github.com/muhammadtaimoorajmal/trustcue-backend.git
cd trustcue-backend

python -m venv .venv
. .venv/bin/activate                 # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r backend/requirements-dev.txt
pip install -e backend

cp backend/.env.example backend/.env # Add your Supabase and Groq configuration
uvicorn trustcue_backend.main:app --reload --port 8000
```

Interactive OpenAPI docs run locally at `http://127.0.0.1:8000/docs` when `DOCS_ENABLED=true`.

### Option 2: Published container image

```bash
docker run --env-file backend/.env -p 8000:8000 ghcr.io/muhammadtaimoorajmal/trustcue-backend:latest
```

---

## Tests

Run lint, OpenAPI schema validation, and the full pytest suite:

```bash
ruff check backend/src backend/tests
python -m openapi_spec_validator backend/contracts/openapi.yaml
pytest backend/tests -v
```

| Check | Status |
| :--- | :--- |
| Unit, integration & security tests | **193 passing** (`pytest backend/tests`) |
| Linting & code style | **Clean** (`ruff check`) |
| OpenAPI 3.1 specification | **Valid** (`openapi-spec-validator`) |
| Production probes | `/health` (`200 OK`) & `/ready` (`200 OK`) on Render |

---

## Companion Repository

- **[`muhammadtaimoorajmal/trustcue-mobile`](https://github.com/muhammadtaimoorajmal/trustcue-mobile)** — Flutter Android app, 10-rule on-device engine, ML Kit OCR/QR, SQLite storage, PostgreSQL migrations & Row-Level Security suites, and local MariaDB mirror.

---

## Documentation

- [Service Developer Guide](backend/README.md)
- [Backend Architecture & Feasibility](backend/docs/ARCHITECTURE.md)
- [Privacy, Prompt Safety & Isolation](backend/docs/PRIVACY_AND_AI_SAFETY.md)
- [AI Output Validation & Grounding](backend/docs/AI_OUTPUT_VALIDATION.md)
- [Upload Consent Workflow](backend/docs/AI_UPLOAD_CONSENT_WORKFLOW.md)
- [Database & Auth Design](backend/docs/DATABASE_AND_AUTH_DESIGN.md)
- [Cloud Setup & Environment Guide](backend/docs/SETUP_GUIDE.md)

## Contributing & Security

Contributions are welcome — please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).

Report security vulnerabilities privately following [SECURITY.md](SECURITY.md).

## License

Released under the [MIT License](LICENSE).
