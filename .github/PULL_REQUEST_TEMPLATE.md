## What does this change?

## Checks

- [ ] `ruff check backend/src backend/tests` passes with 0 errors
- [ ] `python -m openapi_spec_validator backend/contracts/openapi.yaml` passes
- [ ] `pytest backend/tests -v` passes
- [ ] No secrets, tokens, `.env` values, or real user messages included
