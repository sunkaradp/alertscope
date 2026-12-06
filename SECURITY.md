# Security Policy

## Project status

AlertScope is an actively developed project and demonstration environment. It is not offered with a production security SLA. Review the current README, deployment values and threat boundaries before connecting it to real infrastructure.

## Reporting a vulnerability

Please do not publish suspected vulnerabilities, credentials, tokens, private endpoints or exploitable details in public issues.

Use GitHub's private vulnerability reporting flow in the repository Security tab when it is enabled. Otherwise, contact the maintainer privately through the GitHub profile: https://github.com/sunkaradp

Include the affected commit or version, impact, and a minimal reproduction using synthetic data. Do not access or modify systems or data that you do not own.

## Safe operation

- Never commit Slack webhook URLs, bearer tokens, cloud credentials, kubeconfigs, private keys or customer telemetry.
- Rotate any credential that may have been exposed; removing it from a later commit does not invalidate the old value.
- Keep the API behind HTTPS and require webhook authentication in production. Do not expose an unauthenticated API to the public internet.
- Use least-privilege cloud and Kubernetes identities. Review IAM, RBAC, network access and secret references before deployment.
- Use synthetic incidents for demonstrations and tests. Redact personal, customer and infrastructure-sensitive data from logs and screenshots.
- The default stub LLM provider is deterministic demo logic; do not describe its output as a real model diagnosis.
- Treat generated incident explanations as investigation assistance, not as authoritative root-cause findings or approval to execute operational changes.
