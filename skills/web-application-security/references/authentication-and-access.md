# Authentication and Access Control

## 1. Password Hashing

### Purpose

Protect user passwords if the database is compromised.

Password hashing transforms a password into a one-way cryptographic representation.

### Requirements

- Never store plaintext passwords.
- Use a dedicated password hashing algorithm.
- Prefer Argon2id or an appropriate established alternative.
- Use a unique random salt for each password.
- Configure hashing parameters according to deployment capabilities.
- Never use MD5, SHA-1, or plain SHA-256 for password hashing.
- Verify passwords using the hashing algorithm's verification function.
- Never log passwords or password hashes.
- Upgrade outdated hashing parameters when appropriate.

Hashing is not encryption. Password hashes are not intended to be decrypted.

## 2. Authentication and Authorization

Authentication answers: Who is the user?

Authorization answers: What is the user allowed to do?

Successful authentication does not grant unrestricted access.

### Requirements

- Authenticate protected requests.
- Enforce authorization on the backend.
- Verify permissions for every protected operation.
- Verify resource ownership before reading or modifying private data.
- Use roles or permissions according to application requirements.
- Deny access by default.
- Never trust roles or user identifiers supplied by the client.
- Never rely on hidden frontend buttons for access control.
- Prevent unauthorized access through manipulated resource identifiers.

### HTTP responses

- 401: Authentication is missing or invalid.
- 403: Authentication is valid but permission is insufficient.
- 404: Resource is unavailable or intentionally concealed.

## 3. Two-Factor Authentication

### Purpose

Reduce account compromise when passwords are stolen.

### Requirements

- Support an independent second authentication factor where appropriate.
- Prefer phishing-resistant authentication methods when available.
- Prefer authenticator applications over SMS-based verification.
- Provide secure, single-use recovery codes.
- Store recovery codes securely.
- Rate-limit verification attempts.
- Require recent authentication before changing MFA settings.
- Notify users when MFA settings change.
- Protect account recovery against MFA bypass.

Enable MFA for development infrastructure, source control, hosting accounts, and administrative accounts.

## 4. Principle of Least Privilege

### Purpose

Limit the impact of compromised accounts and services.

### Requirements

- Grant only permissions required for the current responsibility.
- Avoid running applications as root or administrator.
- Restrict database permissions.
- Separate application credentials from administrative credentials.
- Scope API keys to required operations.
- Prefer read-only access when modification is unnecessary.
- Remove unused permissions.
- Review privileged accounts regularly.
- Separate development, staging, and production access.

## Verification

- Confirm passwords are securely hashed.
- Test unauthorized access to protected endpoints.
- Test access to resources owned by another user.
- Test privilege escalation attempts.
- Verify MFA and recovery behavior.
- Review database and service permissions.
