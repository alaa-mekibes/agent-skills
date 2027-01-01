# Authentication Testing

## 1. Token tests

Verify:

- Valid access token generation.
- Signature validation.
- Expired access token rejection.
- Malformed token rejection.
- Invalid issuer rejection.
- Invalid audience rejection.
- Unexpected algorithm rejection.
- Missing required claims.
- Refresh token randomness.
- Refresh token hash persistence.
- Signing key rotation when supported.

## 2. Login tests

Verify:

- Successful login.
- Invalid credentials.
- Disabled accounts.
- Additional authentication requirements.
- Session creation.
- Independent device sessions.
- Rate limiting.
- Generic authentication errors.
- Absence of sensitive response fields.

## 3. Refresh tests

Verify:

- Successful token renewal.
- Refresh token rotation.
- Previous token consumption.
- Invalid refresh token rejection.
- Expired refresh token rejection.
- Revoked session rejection.
- Absolute session expiration.
- Inactivity expiration.
- Session activity updates.
- Persistence failure handling.
- Concurrent token consumption.
- Refresh token reuse detection.

Confirm that only one strict rotation operation can consume a given refresh token successfully.

## 4. Session tests

Verify:

- Multiple independent sessions.
- Current session identification.
- Session ownership.
- Individual session revocation.
- Global session revocation.
- Expired session cleanup.
- Consumed token history retention.
- Distributed session consistency.
- Immediate revocation behavior when required.

## 5. Authorization tests

Verify:

- Missing authentication.
- Invalid authentication.
- Insufficient permissions.
- Unauthorized resource access.
- Cross-account resource access.
- Privilege escalation attempts.
- Manipulated resource identifiers.
- Stale permission claims.

Confirm that frontend restrictions cannot bypass backend authorization.

## 6. Frontend tests

Verify:

- Successful login.
- Successful logout.
- Authentication restoration after reload.
- Protected route behavior.
- Authentication initialization.
- Automatic token renewal.
- Concurrent expired requests.
- Single-flight refresh behavior.
- Cross-tab coordination.
- Expired sessions.
- Revoked sessions.
- Temporary network failures.
- Safe redirects.
- Private cache cleanup.
- Account switching.

## 7. Race condition tests

Verify:

- Multiple requests triggering refresh simultaneously.
- Multiple browser tabs requesting refresh.
- Logout during refresh.
- Logout during authenticated requests.
- Account switching during pending requests.
- Interrupted refresh responses.
- Delayed authentication responses.
- Refresh token reuse after successful rotation.

Confirm that obsolete requests cannot restore a logged-out session.

## 8. Browser security tests

Verify:

- HttpOnly refresh cookies.
- Secure cookies in production.
- Appropriate SameSite configuration.
- Cookie domain and path restrictions.
- Cookie expiration.
- Cookie clearing during logout.
- CSRF protection.
- Trusted CORS origins.
- Absence of tokens in localStorage.
- Absence of tokens in sessionStorage.
- Absence of credentials in URLs.
- Trusted API destinations.

## 9. Logging tests

Verify that logs do not contain:

- Passwords.
- Raw access tokens.
- Raw refresh tokens.
- Authentication cookies.
- Signing keys.
- Sensitive authorization headers.

Confirm that refresh token reuse and session revocation generate appropriate security events.

## 10. Acceptance criteria

- [ ] Access tokens are short-lived.
- [ ] Access tokens are validated securely.
- [ ] Refresh tokens are cryptographically random.
- [ ] Refresh tokens are stored as hashes.
- [ ] Refresh tokens rotate atomically.
- [ ] Consumed token reuse is detected.
- [ ] Sessions support independent revocation.
- [ ] Session expiration is enforced.
- [ ] Absolute session lifetime is enforced.
- [ ] Authentication survives page reloads.
- [ ] Automatic token renewal works.
- [ ] Concurrent refresh requests are coordinated.
- [ ] Protected routes wait for initialization.
- [ ] Backend authorization is enforced.
- [ ] Logout prevents future session renewal.
- [ ] Logout clears private frontend data.
- [ ] Pending requests cannot restore logged-out sessions.
- [ ] Browser credentials are stored securely.
- [ ] CSRF protection is implemented where required.
- [ ] Temporary failures are handled appropriately.
- [ ] Relevant functional and security tests pass.

## 11. Verification report

After implementation, report:

- Authentication architecture.
- Token lifetimes.
- Credential storage strategy.
- Session persistence strategy.
- Refresh rotation mechanism.
- Reuse detection behavior.
- Concurrent refresh policy.
- Access token revocation behavior.
- Implemented authentication operations.
- Frontend authentication behavior.
- Security controls.
- Test results.
- Unverified behavior.
- Remaining security limitations.

Never report untested functionality as verified.
