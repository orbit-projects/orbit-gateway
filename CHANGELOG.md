# Changelog

Notable user-facing changes are recorded here.

## Unreleased

### Documentation

- Remove workspace checkout commands and current publication-status text from public guides.

- Remove stale local test, lint, type-check, audit, and build results from the development guide.
- Remove local check results from the package README.
- Add opt-in ASGI middleware for bounded CORS policy, gzip response compression, and adaptive
  in-process handler admission.
- Keep middleware registration in Core and cluster edge routing in an independently operated
  Gateway API data plane. Admission limits are process-local and do not replace Core or proxy
  request limits.
