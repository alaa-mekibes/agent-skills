# Authentication Security

## 1. Cookie security

For browser refresh tokens, use appropriately configured cookies.

### HttpOnly

Prevent JavaScript from directly reading the refresh token.

### Secure

Restrict cookie transmission to HTTPS in production.

### SameSite

Select the appropriate policy according to the deployment architecture.

- Strict: Restrictive cross-site behavior.
- Lax: Allows certain top-level cross-site navigations.
- None: Permits cross-site cookie transmission and requires Secure.

Do not select SameSite=None without an architectural requirement.

### Domain

Prefer host-only cookies when possible.

Avoid unnecessarily broad cookie domains.

### Path

Restrict cookie scope where practical.

Ensure the refresh cookie is available to operations that require it, including logout.

### Expiration

Align cookie expiration with server-side session requirements.

Server-side expiration remains authoritative.

## 2. CSRF protection

Cookie-authenticated operations require appropriate CSRF protection.

### Requirements

- Protect refresh and logout operations.
- Protect other cookie-authenticated state-changing requests.
- Validate trusted request origins.
- Use CSRF tokens where appropriate.
- Configure SameSite appropriately.
- Never use GET for state-changing operations.
- Reject unexpected request formats where appropriate.

Do not rely exclusively on CORS for CSRF protection.

## 3. CORS

For cross-origin browser clients:

- Allow explicitly trusted origins.
- Enable credentials only when required.
- Restrict methods and headers appropriately.
- Never combine wildcard origins with credentialed requests.
- Never reflect arbitrary origins without validation.

CORS does not replace authentication or authorization.

Prefer same-site deployment architectures where practical.

Account for browser restrictions on third-party cookies.

## 4. XSS protection

Access tokens stored in memory remain accessible to malicious JavaScript executing within the application origin.

### Requirements

- Encode untrusted output.
- Avoid unsafe HTML rendering.
- Sanitize rich content when necessary.
- Apply an appropriate Content Security Policy.
- Review third-party scripts.
- Keep dependencies updated.

HttpOnly cookies prevent direct JavaScript access to refresh tokens.

They do not prevent malicious scripts from performing authenticated requests.

## 5. Credential protection

Never expose:

- Raw refresh tokens in persistent backend storage.
- Authentication tokens in URLs.
- Passwords in logs.
- Signing keys in frontend code.
- Authentication credentials in analytics.
- Private credentials in error responses.

Configure logging and monitoring systems to redact sensitive headers and cookies.

## 6. Password security

When password authentication is used:

- Use dedicated password hashing algorithms.
- Use unique random salts.
- Configure appropriate hashing parameters.
- Rate-limit authentication attempts.
- Prevent account enumeration.
- Never store plaintext passwords.

Prefer established password hashing implementations.

## 7. Sensitive operations

Require appropriate recent authentication for operations such as:

- Changing passwords.
- Changing email addresses.
- Modifying MFA settings.
- Revoking all sessions.
- Deleting accounts.
- Performing sensitive administrative operations.

Determine requirements according to application risk.

## 8. Session compromise

When a session is suspected to be compromised:

1. Revoke the affected session.
2. Revoke associated refresh tokens.
3. Invalidate access tokens immediately when required.
4. Record the security event.
5. Notify the user when appropriate.
6. Require authentication again.

Avoid exposing unnecessary security details to unauthorized clients.

## 9. Transport security

- Require HTTPS in production.
- Protect authentication traffic in transit.
- Configure reverse proxies correctly.
- Prevent mixed-content requests.
- Use appropriate security headers.

Never transmit production authentication credentials over insecure HTTP.

## 10. Security monitoring

Record relevant events:

- Successful and failed authentication.
- Refresh token reuse.
- Session creation.
- Session revocation.
- Repeated refresh failures.
- Suspicious authentication activity.
- Password changes.
- Account security changes.

Use structured security logs where appropriate.

Never include raw authentication credentials.

## 11. Key rotation

Support secure signing key rotation.

- Identify signing keys when necessary.
- Verify tokens only against trusted keys.
- Retain previous verification keys for appropriate transition periods.
- Remove compromised keys immediately when required.
- Never trust arbitrary key URLs supplied by tokens.

## 12. Security boundaries

JWT authentication does not automatically provide:

- Immediate access token revocation.
- Protection against XSS.
- Protection against CSRF.
- Authorization enforcement.
- Session theft prevention.
- Account compromise detection.

Implement these controls according to the application's threat model.
