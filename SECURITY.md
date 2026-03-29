# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in SurgePilot, **please do not open a public issue.**

Instead, report it privately:

- **Email:** security@surgepilot.app
- **Subject:** `[SECURITY] Brief description of the issue`

We will acknowledge receipt within 48 hours and provide an initial assessment within 5 business days.

## Scope

The following are in scope for security reports:

- The SurgePilot web application at surgepilot.app
- API endpoints at the SurgePilot backend
- Authentication and session management
- API key storage and encryption
- WebSocket connection security

## Out of Scope

- Exchange-side vulnerabilities (report to Coinbase/Kraken directly)
- Social engineering attacks
- Denial of service attacks
- Issues in third-party dependencies (report upstream)

## Our Commitments

- **Non-custodial architecture** — We never have access to your exchange funds
- **Trade-only API permissions** — Withdrawals are explicitly prohibited by design
- **AES-256 encryption** — All API keys encrypted at rest
- **No credential logging** — API keys are never written to logs or error reports

## Recognition

We appreciate responsible disclosure and will credit reporters (with permission) in our security acknowledgments.
