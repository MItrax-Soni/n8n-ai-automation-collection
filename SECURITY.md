# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in any workflow, please report it responsibly.

### How to Report

1. **Do not** open a public GitHub issue for security vulnerabilities
2. **Email** the maintainers directly with details
3. **Include** the following information:
   - Affected workflow name and category
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact

### What to Expect

- Acknowledgment within 48 hours
- Status update within 7 days
- Fix or mitigation within 30 days

## Security Best Practices

When using these workflows:

1. **Never hardcode credentials** — Use n8n's built-in credential management
2. **Review webhook URLs** — Ensure they are not publicly exposed
3. **Validate inputs** — Add input validation nodes where appropriate
4. **Use environment variables** — For sensitive configuration values
5. **Restrict API key permissions** — Use least-privilege access
6. **Monitor workflow logs** — Set up the Error Logger workflow for production use
7. **Keep n8n updated** — Run the latest stable version

## Supported Versions

| Version | Supported |
|---------|-----------|
| Latest  | ✅        |
| < 1 year old | ⚠️ Best effort |
| > 1 year old | ❌ |

## Disclosure Policy

We follow responsible disclosure practices. Security fixes will be documented in the CHANGELOG.md after patches are released.
