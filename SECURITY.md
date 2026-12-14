# Security Policy

## Reporting a vulnerability

Please do not disclose security vulnerabilities in a public issue.

Instead, use GitHub's **Report a vulnerability** feature on this repository, if available, to send a private report to the maintainer.

Include the affected component, steps to reproduce the issue, potential impact, and any suggested mitigation. Do not include real credentials, personal data, or production secrets in the report.

## Secret handling

- Never commit API keys, access tokens, passwords, private keys, or populated environment files.
- Use the example environment files as templates and keep real values in local environment configuration or a secrets manager.
- If a credential is exposed, revoke or rotate it immediately; deleting it from the latest commit is not sufficient.
