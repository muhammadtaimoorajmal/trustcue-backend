<p align="center"><img src="https://raw.githubusercontent.com/muhammadtaimoorajmal/trustcue-mobile/main/docs/assets/banner.svg" alt="TrustCue" width="100%"></p>

# TrustCue Backend API

<p align="center">
  <a href="https://github.com/muhammadtaimoorajmal/trustcue-mobile/tree/main">Overview</a> ·
  <a href="https://github.com/muhammadtaimoorajmal/trustcue-mobile/tree/frontend">Android app</a> ·
  <b>Backend API</b> ·
  <a href="https://github.com/muhammadtaimoorajmal/trustcue-mobile/tree/database">Database</a>
</p>

<p align="center">
  <a href="https://github.com/muhammadtaimoorajmal/trustcue-mobile/actions/workflows/backend-ci.yml"><img alt="Backend CI" src="https://img.shields.io/github/actions/workflow/status/muhammadtaimoorajmal/trustcue-mobile/backend-ci.yml?branch=backend&style=flat-square&label=ci"></a>
  <a href="https://trustcue-backend.onrender.com/health"><img alt="Live API" src="https://img.shields.io/website?url=https%3A%2F%2Ftrustcue-backend.onrender.com%2Fhealth&style=flat-square&label=api&up_message=online&down_message=sleeping"></a>
  <img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <a href="backend/contracts/openapi.yaml"><img alt="OpenAPI 3.1" src="https://img.shields.io/badge/OpenAPI-3.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white"></a>
  <a href="https://github.com/muhammadtaimoorajmal/trustcue-mobile/pkgs/container/trustcue-backend"><img alt="Container image" src="https://img.shields.io/badge/image-ghcr.io-2496ED?style=flat-square&logo=docker&logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>
</p>

This branch holds the FastAPI service behind TrustCue's optional cloud features. The Android app works fully offline. The app calls this service only when a signed-in user explicitly asks for an AI review or turns on sync.

The service is deployed with Docker on Render at `https://trustcue-backend.onrender.com`. On the free tier it sleeps when idle, so the first request after a quiet period can take a few seconds.

## Endpoints

| Method | Path | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Liveness, version and uptime | None |
| `GET` | `/ready` | Readiness of the auth provider, database and AI provider | None |
| `POST` | `/api/v1/analysis/ai` | Consent-gated AI analysis of reviewed text | Bearer JWT |
| `GET` `PATCH` | `/api/v1/account/profile` | Read or update the display name, avatar and sync setting | Bearer JWT |
| `DELETE` | `/api/v1/account` | Permanently delete the account and all of its data | Bearer JWT |
| `GET` `POST` `DELETE` | `/api/v1/sync/reports` | Pull, push or purge report summaries | Bearer JWT |

The full contract is in [`backend/contracts/openapi.yaml`](backend/contracts/openapi.yaml).

## Design

- **Consent first.** AI requests are refused unless the client sends explicit upload consent.
- **Grounded AI output.**
  - Submitted text is framed as untrusted data, and tool calling is disabled.
  - The model's reply must match a strict JSON schema.
  - Every claim must quote the submitted text exactly, or it is discarded.
- **Durable quotas.** Daily AI limits are reserved atomically in PostgreSQL before each call. If the database fails, requests are refused with a retryable `503`.
- **Minimal sync.** Only a six-field summary is accepted. Message text, excerpts, images and hashes are rejected.
- **Defence in depth.**
  - Supabase JWTs are verified against the project's JWKS.
  - Every query is scoped to the caller, and row-level security enforces the same rule again in the database.
  - Rate limits and request-size limits apply.
  - The container runs as a non-root user.

## Run locally

```bash
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r backend/requirements-dev.txt
cp backend/.env.example backend/.env              # add Supabase and AI provider settings
uvicorn backend.src.trustcue_backend.main:app --reload --port 8000
```

Or use the published container image:

```bash
docker run --env-file backend/.env -p 8000:8000 ghcr.io/muhammadtaimoorajmal/trustcue-backend:latest
```

## Tests

```bash
ruff check backend/src backend/tests
python -m openapi_spec_validator backend/contracts/openapi.yaml
pytest backend/tests
```

All 193 tests pass. CI runs on every push to this branch, and each GitHub release publishes a container image to GitHub Packages.

## Documentation

- [Service guide](backend/README.md)
- [Architecture](backend/docs/ARCHITECTURE.md)
- [Privacy and AI safety](backend/docs/PRIVACY_AND_AI_SAFETY.md)
- [Database and auth design](backend/docs/DATABASE_AND_AUTH_DESIGN.md)
- [Cloud setup guide](backend/docs/SETUP_GUIDE.md)

## License

Released under the [MIT License](LICENSE).
