# Contributing to TrustCue Backend

Thanks for helping make TrustCue's cloud API safer, faster, and more reliable. Bug reports, security hardening, contract improvements, and test additions are welcome.

For the Android app and database schema migrations, see the companion repository: [`muhammadtaimoorajmal/trustcue-mobile`](https://github.com/muhammadtaimoorajmal/trustcue-mobile).

## Branch workflow

This repository uses a single `main` branch. Open feature branches from `main` in your fork and submit a pull request targeting `main`.

## Before you open a pull request

Run the full validation suite from the repository root:

```bash
ruff check backend/src backend/tests
python -m openapi_spec_validator backend/contracts/openapi.yaml
pytest backend/tests -v
```

## Ground rules

- **Consent & privacy first.** Never log raw user message text, excerpts, authorization tokens, emails, or content hashes. Maintain explicit per-request upload consent checks before any AI provider call.
- **Grounded AI output.** Never return model verdicts, scam probabilities, or safety guarantees; all findings must pass strict JSON schema and byte-exact UTF-16 substring grounding validation.
- **No secrets in Git.** API keys and service-role secrets belong strictly in local `.env` files (ignored by Git) or host environment variables.
- **Contract parity.** Update [`backend/contracts/openapi.yaml`](backend/contracts/openapi.yaml) whenever routes or schemas change.
- Use [Conventional Commits](https://www.conventionalcommits.org/) such as `feat(api): ...` or `fix(quota): ...`.

## Reporting bugs

Open an issue with the bug report form and use synthetic test payloads only—never paste real personal messages, JWTs, or credentials.

By contributing you agree that your work is released under the [MIT License](LICENSE) and that you will follow the [Code of Conduct](CODE_OF_CONDUCT.md).
