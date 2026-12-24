# Orbit Gateway: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pip-audit --skip-editable --progress-spinner off
pytest
ruff check src tests
ruff format --check src tests
mypy
```

The local CPython 3.11.14, 3.12.14, 3.13.15, and 3.14.7 runs each passed 48 tests, lint,
formatting, strict type checks, dependency audit, and wheel/source builds. The audit skips editable
workspace distributions; audit those sibling packages in their own repositories. Hosted CI and
deployment validation remain separate release gates.

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

Orbit Gateway is an unpublished `0.1.0` alpha package. CI checks the Python 3.11–3.14 matrix,
dependency audit, and built wheel/source distribution, then installs each archive into an isolated
target and imports it outside the checkout. These checks do not establish release provenance or
deployed ingress behavior.

Before a release:

- Update the package version and dated changelog entry. Review `Requires-Python`, the Core runtime
  bound, Apache-2.0 metadata, and which documentation files are included in both distributions.
- Require the hosted CPython 3.11–3.14 quality matrix on the release commit, including dependency
  audit, tests through Core's ASGI protocol, formatting, strict typing, and wheel/source builds.
- Install the built wheel and source distribution in clean environments with a compatible released
  Core version. Inspect file contents and metadata, and exercise middleware registration through the
  public ASGI contract.
- Review CORS origin and preflight handling, bounded header parsing and compression behavior,
  response framing, and adaptive admission under saturation. Confirm process-local concurrency
  behavior and Core shutdown ownership are represented accurately; these middleware do not supply
  edge routing, TLS termination, or cross-worker coordination.
- Keep NGINX Gateway Fabric deployment validation separate from the Python artifact gate. Validate
  chart/image versions, cluster policy, TLS, and routing in a disposable environment when changing
  deployment assets; do not treat unit tests as Kubernetes or ingress evidence.
- Protect any future publishing workflow, verify package ownership and release permissions, and use
  provenance plus short-lived credentials such as OIDC where the registry supports them.

Until artifact installation, publishing controls, and the relevant deployment evidence are in place,
do not publish from a local checkout or describe this package as a production-certified release.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
