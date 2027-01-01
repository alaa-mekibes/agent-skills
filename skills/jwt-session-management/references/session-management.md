# Session Management

## 1. Session architecture

Maintain persistent server-side sessions.

Each independent login creates a separate session.

A session represents an authentication lifecycle and may contain multiple successive refresh tokens.

## 2. Logical data model

The following entities describe required responsibilities.

They do not mandate a specific database schema.

### User

- User identifier.
- Account identifier.
- Password hash when applicable.
- Account status.

### Session

- Session identifier.
- User identifier.
- Creation timestamp.
- Last activity timestamp.
- Inactivity expiration.
- Absolute expiration.
- Revocation timestamp.
- Optional revocation reason.

Optional metadata:

- Device name.
- User agent.
- IP address when justified.

### Refresh token

- Token identifier.
- Token hash.
- Session identifier.
- Creation timestamp.
- Expiration timestamp.
- Consumption timestamp.
- Revocation timestamp.
- Optional replacement token identifier.

Maintain enough token history to detect reuse.

## 3. Session lifecycle

A session may transition through:

- Active.
- Expired.
- Revoked.

A refresh token may transition through:

- Active.
- Consumed.
- Expired.
- Revoked.

Expired or revoked sessions cannot be renewed.

Consumed refresh tokens cannot authenticate again under strict rotation.

## 4. Refresh token rotation

After each successful refresh:

1. Validate the current token.
2. Generate a replacement token.
3. Consume the previous token.
4. Persist the replacement token hash.
5. Update session activity.
6. Return replacement credentials.

The previous token must no longer be valid.

## 5. Atomic rotation

Refresh token rotation must be atomic.

Use mechanisms supported by the existing persistence layer, such as:

- Database transactions.
- Conditional atomic updates.
- Compare-and-swap operations.
- Appropriate locking.

Ensure two concurrent requests cannot both consume the same refresh token successfully.

Do not rely exclusively on in-process locks when multiple backend instances are running.

Never return replacement credentials before the state transition succeeds.

## 6. Refresh token reuse detection

A previously consumed refresh token may indicate credential theft.

### Strict rotation workflow

When a consumed token is submitted:

1. Identify its associated session.
2. Revoke the affected session.
3. Revoke its active refresh tokens.
4. Record a security event.
5. Reject the refresh request.
6. Require authentication again.

Revoke only the affected session unless broader revocation is justified.

Do not automatically terminate unrelated sessions.

## 7. Legitimate concurrency

Repeated refresh requests may result from:

- Multiple expired API requests.
- Multiple browser tabs.
- Network retries.
- Interrupted responses.
- Application initialization.

Coordinate refresh operations on the client.

Define an explicit server-side concurrency policy.

Strict rotation may require reauthentication when a successful refresh response is lost.

Any alternative replay-tolerance mechanism must be narrowly bounded, explicitly designed, and security-reviewed.

Never permit unlimited reuse of consumed refresh tokens.

## 8. Session expiration

Validate:

- Session inactivity expiration.
- Absolute session expiration.
- Refresh token expiration.
- Revocation status.

Perform expiration checks during authentication operations.

Do not rely on database cleanup to enforce expiration.

## 9. Session cleanup

Use appropriate background cleanup mechanisms.

Remove expired records according to retention requirements.

Retain consumed token records long enough to detect relevant replay attempts.

Do not delete token history immediately after rotation if reuse detection depends on that history.

Use appropriate indexes and uniqueness constraints.

## 10. Session management interface

When required, allow users to:

- View active sessions.
- Identify their current session.
- View session creation and activity information.
- Revoke individual sessions.
- Revoke other sessions.
- Revoke all sessions.

Verify session ownership before exposing or modifying session records.

Treat device and location information as approximate metadata.

Minimize collection of personal information.

## 11. Distributed deployments

When running multiple backend instances:

- Share authoritative session state.
- Coordinate token consumption through persistent storage.
- Ensure consistent revocation behavior.
- Avoid relying on instance-local session state.
- Define behavior during storage failures.
- Fail securely when session validation cannot be completed.
