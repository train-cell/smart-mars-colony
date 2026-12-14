# Security Policy

## Reporting a Vulnerability

Please **do not** open a public issue for security vulnerabilities. Report them privately via **Security → Report a vulnerability** (GitHub Security Advisories).

## Security Scope

This backend is an **educational local simulation** (`127.0.0.1:8000`) built for a university HCI course:
- `X-Id-Xristi` identifies demo accounts without passwords or cryptographic credentials.
- It is intentionally designed for local development and teaching, not public internet exposure.
- Never commit `.env` files, personal secrets, or private databases.

## Supported Versions

| Version | Supported |
| ------- | --------- |
| 1.1.x   | Yes       |
| < 1.1   | No        |
