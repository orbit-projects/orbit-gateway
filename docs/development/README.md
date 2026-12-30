# Development

From the package directory, install development dependencies and run the local checks:

```bash
python -m pip install -e '.[dev]'
pip-audit --skip-editable --progress-spinner off
pytest
ruff check src tests
ruff format --check src tests
mypy
```

Tests use Orbit's ASGI test client to exercise CORS, gzip, and admission behavior. They do not
establish edge-controller, Kubernetes, browser, or multi-worker behavior. Report local checks,
hosted CI, and deployment evidence separately.

## Contributions

Add focused regression coverage for behavior changes. Update the README and relevant guide when a
policy, request bound, response behavior, or deployment assumption changes.
