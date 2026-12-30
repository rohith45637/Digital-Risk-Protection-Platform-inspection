# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in **Digital Risk Protection Platform (Inspection)** (`Digital-Risk-Protection-Platform-inspection`), please report it privately via email rather than creating a public issue.

- **Contact:** [rohiithsaravanakumar@gmail.com](mailto:rohiithsaravanakumar@gmail.com)
- **Repository:** `https://github.com/rohith45637/Digital-Risk-Protection-Platform-inspection`

Please include:
1. Affected module (`backend/`, `module1/`, `module2/`, or `module3/`) and endpoint/file.
2. Steps to reproduce and potential security impact.

## Deployment & Secret Hygiene Notes

- **Environment Variables:** Copy `.env.example` to `.env` locally and never commit `.env` files, API keys (`GEMINI_API_KEY`, social platform tokens, app store keys), or local SQLite `.db` files.
- **Signing Secret:** Replace default `SECRET_KEY` values before deploying outside localhost development.
- **CORS:** Restrict `CORS_ORIGINS` to trusted frontend origins in staging and production environments.
