# Backend Authentication

## 1. Authentication operations

Provide operations equivalent to:

| Operation | Purpose |
| --- | --- |
| Login | Create an authenticated session |
| Refresh | Renew authentication |
| Logout | Revoke the current session |
| Current user | Retrieve authenticated user information |
| List sessions | Retrieve active user sessions |
| Revoke session | Terminate a specific session |
| Logout all | Revoke all user sessions |

Follow existing API naming conventions.

Registration, email verification, and password recovery may be implemented separately.

## 2. Login

### Workflow

1. Validate submitted credentials.
2. Normalize account identifiers where appropriate.
3. Retrieve the account.
4. Verify the password securely.
5. Verify account status.
6. Enforce additional authentication requirements.
7. Create a new session.
8. Generate an access token.
9. Generate a refresh token.
10. Persist the refresh token hash.
11. Return authentication credentials through the appropriate transport.

### Requirements

- Rate-limit authentication attempts.
- Use generic invalid credential responses.
- Never return password hashes.
- Never expose internal authentication details.
- Create independent sessions for independent logins.
- Do not return credentials before persistence succeeds.

## 3. Authentication middleware

For every protected request:

1. Extract the access token.
2. Verify its signature and claims.
3. Resolve the authenticated identity.
4. Validate account or session status when required.
5. Attach a trusted authentication context.
6. Continue to authorization.

Keep authentication middleware reusable.

Never trust user identifiers supplied by the client as proof of identity.

## 4. Authorization

Authentication establishes identity.

Authorization determines whether that identity may perform an operation.

### Requirements

- Enforce authorization on the backend.
- Verify resource ownership.
- Verify required roles or permissions.
- Deny access by default.
- Do not rely on frontend route protection.
- Check current permissions for sensitive operations.

## 5. Refresh endpoint

### Workflow

1. Extract the refresh token.
2. Hash the received token.
3. Locate the corresponding token record.
4. Validate token and session status.
5. Validate account status.
6. Check expiration.
7. Detect previous token consumption.
8. Generate a replacement refresh token.
9. Atomically consume the previous token.
10. Persist the replacement token hash.
11. Update session activity.
12. Generate a new access token.
13. Return the replacement credentials.

### Requirements

- Do not require a valid access token for refresh.
- Authenticate the refresh operation using the refresh credential.
- Never accept expired or revoked refresh tokens.
- Never allow unrestricted reuse of consumed tokens.
- Complete persistence before returning replacement credentials.
- Protect the endpoint against CSRF when using cookies.
- Handle concurrent requests safely.

## 6. Logout

### Current session

1. Identify the session through a valid authentication credential.
2. Revoke the session.
3. Revoke its refresh tokens.
4. Clear the authentication cookie when applicable.
5. Return a successful response.

Make logout idempotent.

Support logout when the access token has expired but a valid refresh credential remains available.

### Global logout

1. Authenticate the user.
2. Revoke all sessions belonging to that user.
3. Revoke associated refresh tokens.
4. Clear current authentication credentials.

Require recent authentication for sensitive account operations when appropriate.

## 7. Current user

Return only information required by the authenticated client.

Do not expose:

- Password hashes.
- Refresh token hashes.
- Signing keys.
- Internal security metadata.
- Unnecessary personal information.

## 8. Account security events

Revoke affected sessions when required after:

- Password reset.
- Account compromise.
- Account suspension.
- Account deletion.
- Significant permission changes.
- Administrative session termination.

Determine whether immediate access token invalidation is required.

## 9. Error handling

Use consistent machine-readable authentication errors.

Distinguish:

- Missing authentication.
- Invalid access token.
- Expired access token.
- Invalid refresh token.
- Expired session.
- Revoked session.
- Insufficient permissions.
- Invalid credentials.
- Rate-limit violations.
- Temporary service failures.

### HTTP status codes

- 400: Invalid request.
- 401: Missing or invalid authentication.
- 403: Insufficient permissions.
- 429: Rate limit exceeded.
- 5xx: Server or infrastructure failure.

Avoid exposing sensitive account information through error messages.
