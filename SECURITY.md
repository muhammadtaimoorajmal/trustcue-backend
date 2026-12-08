# Security Policy

## Supported versions

| Version | Supported |
| :--- | :--- |
| 1.0.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability

Please **do not** open a public issue for security vulnerabilities. Report them privately through GitHub's
[private vulnerability reporting](https://github.com/muhammadtaimoorajmal/trustcue-backend/security/advisories/new).

Include the endpoint or module affected, commit SHA, steps to reproduce, and observed impact. You can expect an acknowledgement within 7 days.

## Scope

In scope: FastAPI endpoints, JWT validation, request validation and rate limiting, Groq prompt framing and output grounding, durable quota reservations, account deletion, metadata-only sync logic, and the container/Render build configuration.

Out of scope: the Android client and SQL migrations ([`trustcue-mobile`](https://github.com/muhammadtaimoorajmal/trustcue-mobile)) and third-party providers (Render, Supabase, Groq) except where TrustCue configures them insecurely.

## Design safeguards

- Untrusted user text is isolated inside XML framing with tool calling disabled, validated against strict JSON schemas, and checked against exact UTF-16 substrings before returning to clients.
- Supabase JWTs are verified against the project's JWKS; service-role credentials remain strictly server-side.
- Access logs strip query strings, request bodies, authorization headers, and content hashes.
- Docker containers run as a non-root user (`appuser`).
