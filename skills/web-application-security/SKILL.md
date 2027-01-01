---
name: web-application-security
description: Implement and review application security across authentication, authorization, input validation, injection prevention, browser security, API protection, secrets management, dependencies, backups, and monitoring. Use when developing, reviewing, securing, or preparing applications for production.
---

# Application Cybersecurity

## Objective

Protect applications, user data, infrastructure, and business operations against common security vulnerabilities.

Apply security throughout the development lifecycle rather than treating it as a final deployment task.

## Core principles

- Never trust client input.
- Enforce security on the backend.
- Apply the principle of least privilege.
- Use secure defaults.
- Protect sensitive data.
- Use established cryptographic standards.
- Avoid unnecessary dependencies.
- Respect the existing technology stack.
- Never assume that frontend restrictions provide security.
- Verify security controls through testing.

## Reference guide

Load only the references relevant to the current task.

| Task | Reference |
| --- | --- |
| Authentication, passwords, permissions, 2FA | `references/authentication-and-access.md` |
| Input validation, SQL injection, XSS | `references/input-and-injection.md` |
| HTTPS, CSRF, CORS, security headers | `references/web-security.md` |
| Secrets, credentials, dependencies | `references/secrets-and-dependencies.md` |
| Rate limiting and abuse prevention | `references/api-protection.md` |
| Backups, logging, monitoring | `references/monitoring-and-recovery.md` |

For a complete security audit, review all references.

## Workflow

### Before implementation

1. Inspect the existing architecture.
2. Identify sensitive data and protected resources.
3. Identify trust boundaries.
4. Identify applicable security risks.
5. Load the relevant references.
6. Reuse existing security mechanisms where appropriate.

### During implementation

1. Validate untrusted input.
2. Enforce authentication and authorization.
3. Protect credentials and sensitive data.
4. Apply appropriate security controls.
5. Handle errors without exposing internal details.
6. Avoid introducing new vulnerabilities.

### After implementation

1. Run relevant security and functional tests.
2. Verify that security controls cannot be bypassed.
3. Review configuration and dependencies.
4. Report discovered vulnerabilities.
5. Report unresolved risks and unverified behavior.

## Production readiness checklist

- [ ] Passwords are securely hashed.
- [ ] Database queries resist injection.
- [ ] Authorization is enforced on the backend.
- [ ] Production traffic uses HTTPS.
- [ ] Secrets are excluded from source control.
- [ ] User-generated content is protected against XSS.
- [ ] Cookie-authenticated operations are protected against CSRF.
- [ ] Sensitive endpoints have rate limits.
- [ ] Untrusted input is validated on the backend.
- [ ] Dependencies are reviewed for known vulnerabilities.
- [ ] Two-factor authentication is available where appropriate.
- [ ] Services follow least privilege.
- [ ] Backups are protected and restoration is tested.
- [ ] Security headers and CORS are configured.
- [ ] Security events are logged and monitored.

## Implementation rules

Do not force specific frameworks, packages, databases, or infrastructure providers.

Select security mechanisms according to the application's architecture and threat model.

Consult current official documentation before implementing security-sensitive features.

Never claim that an application is secure without verifying the relevant controls.

## References

- https://cheatsheetseries.owasp.org/
- https://owasp.org/www-project-top-ten/
- https://owasp.org/www-project-application-security-verification-standard/
- https://developer.mozilla.org/en-US/docs/Web/Security
