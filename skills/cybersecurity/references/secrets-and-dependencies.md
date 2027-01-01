# Secrets and Dependency Management

## 1. Secrets Management

### Purpose

Prevent unauthorized access to credentials and sensitive configuration.

Secrets include:

- API keys.
- Database credentials.
- Signing keys.
- Authentication tokens.
- SMTP credentials.
- Cloud service credentials.
- Encryption keys.

### Requirements

- Never hardcode secrets in source code.
- Keep secrets outside version control.
- Use environment configuration or a dedicated secrets manager.
- Exclude local secret files from version control.
- Provide example configuration files without real credentials.
- Validate required configuration during application startup.
- Restrict access to production secrets.
- Use separate credentials for each environment.
- Never expose backend secrets through frontend builds.
- Never include secrets in logs, screenshots, or documentation.

### Secret exposure response

If a secret is accidentally exposed:

1. Revoke or rotate the exposed secret immediately.
2. Identify affected systems.
3. Update legitimate consumers.
4. Review access logs for suspicious activity.
5. Remove the exposed value from accessible source history where appropriate.
6. Prevent recurrence.

Deleting a secret from the latest commit does not invalidate it or remove it from Git history.

## 2. Dependency Security

### Purpose

Reduce exposure to vulnerabilities introduced by third-party software.

### Requirements

- Regularly review direct and transitive dependencies.
- Run vulnerability scans using ecosystem-appropriate tools.
- Apply security updates promptly.
- Review dependency changes before merging.
- Use lockfiles for reproducible installations.
- Remove unused dependencies.
- Prefer maintained and reputable libraries.
- Verify package names before installation.
- Review newly introduced dependencies.
- Avoid unnecessary packages for simple functionality.

### Automated maintenance

Where supported:

- Enable dependency vulnerability alerts.
- Enable automated dependency update proposals.
- Integrate security checks into CI/CD.
- Test updates before production deployment.
- Prioritize exploitable and high-impact vulnerabilities.

Do not blindly apply forced dependency updates that introduce breaking changes.

## Verification

- Scan source files and Git history for exposed secrets.
- Verify that local secret files are ignored.
- Inspect frontend build artifacts for private credentials.
- Review dependency vulnerability reports.
- Confirm lockfiles are maintained.
- Report unresolved vulnerabilities and their impact.
