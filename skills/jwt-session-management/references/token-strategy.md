# Token Strategy

## 1. Access tokens

### Purpose

Authenticate protected API requests without transmitting user credentials on every request.

### Requirements

- Use signed JWT access tokens.
- Use a short expiration time.
- Keep token payloads minimal.
- Validate tokens on every protected request.
- Use explicitly permitted signing algorithms.
- Never accept unsigned tokens.
- Never include sensitive information in token payloads.

### Recommended claims

- sub: User identifier.
- sid: Session identifier.
- iss: Token issuer.
- aud: Intended audience.
- iat: Issuance timestamp.
- exp: Expiration timestamp.
- jti: Unique token identifier when required.

Include roles or permissions only when their potential staleness is acceptable.

JWT payloads are encoded, not necessarily encrypted.

## 2. Refresh tokens

### Purpose

Renew authentication without requiring the user to submit credentials again.

### Requirements

- Prefer opaque cryptographically random tokens.
- Generate at least 32 random bytes.
- Store only a cryptographic hash on the backend.
- Associate every refresh token with a session.
- Rotate refresh tokens after successful renewal.
- Enforce expiration.
- Support revocation.
- Never expose refresh tokens through logs.
- Never include refresh tokens in URLs.

A fast cryptographic hash is appropriate for high-entropy random refresh tokens.

Password hashing algorithms serve a different purpose.

## 3. Recommended lifetimes

Starting configuration:

| Credential | Lifetime |
| --- | --- |
| Access token | 15 minutes |
| Session inactivity timeout | 7 days |
| Absolute session lifetime | 30 days |

These values are recommendations rather than mandatory defaults.

Adapt them according to:

- Application sensitivity.
- User experience requirements.
- Client type.
- Threat model.
- Regulatory requirements.

## 4. Sliding expiration

Renew the session inactivity deadline after successful refresh.

Never extend the session beyond its absolute expiration.

A session is invalid when either its inactivity deadline or absolute deadline has expired.

## 5. Token storage

### Browser applications

For browser applications using Bearer access tokens:

- Store access tokens in application memory.
- Store refresh tokens in HttpOnly cookies.
- Restore authentication through the refresh endpoint after reload.
- Avoid persistent JavaScript-accessible token storage.

### Native applications

- Use platform-provided secure credential storage.
- Avoid plaintext application storage.
- Protect refresh tokens against unauthorized access.
- Clear credentials during logout.

### Backend-for-frontend applications

Keep authentication tokens on the server.

Expose only an appropriately protected session cookie to the browser.

## 6. Token validation

Validate:

- Cryptographic signature.
- Permitted signing algorithm.
- Issuer.
- Audience.
- Expiration.
- Not-before timestamp when present.
- Required claims.
- Expected token type.

Reject malformed or unexpected tokens.

Never trust a decoded JWT without verifying its signature.

## 7. Signing keys

- Generate signing keys securely.
- Keep private signing material outside source control.
- Separate keys between environments.
- Support key rotation.
- Restrict access to signing keys.
- Do not reuse signing keys for unrelated purposes.
- Never expose private signing keys to clients.

Use asymmetric signing when multiple independent services need to verify tokens without receiving signing authority.

## 8. Token revocation

Stateless access tokens remain valid until expiration unless additional server-side validation is performed.

Refresh token revocation prevents future renewal.

For immediate access revocation, validate session status or use an appropriate revocation mechanism.

Do not claim that deleting a refresh token automatically invalidates previously issued access tokens.
