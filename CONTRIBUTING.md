# Contributing to AlertScope

Thanks for taking an interest in AlertScope. Contributions should improve the reliability, explainability or operational safety of incident investigation.

## Before opening a change

- Read [README.md](README.md) and [SECURITY.md](SECURITY.md).
- For a larger feature or behavior change, open an issue first to agree on scope.
- Use synthetic alerts, logs and metrics in tests. Never include customer telemetry, credentials, internal hostnames or production incident data.
- Keep provider integrations optional so local development can use the deterministic stub provider.

## Local development

Requires Python 3.11 or newer.

```bash
cd app
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
ruff check .
ruff format --check .
pytest -q
```

The repository CI also builds the wheel and checks that the static console is included. Helm lint/render, Docker Compose configuration and Terraform validation run in separate jobs.

## Pull request expectations

- Describe the problem, intended behavior and relevant design trade-offs.
- Add focused tests for changed behavior, edge cases and failure paths.
- Keep authentication, bounded work queues and least-privilege deployment assumptions intact.
- Treat alert labels, annotations and log lines as untrusted input.
- Do not turn model output into an automatic operational action.
- Update documentation when setup, configuration, deployment or limitations change.
- Ensure CI passes and review the complete diff for secrets or unrelated generated files.

## Scope of evidence

Tests demonstrate only the cases they exercise. Do not describe a passing unit test or local demo as proof of production reliability, model accuracy or security certification.
