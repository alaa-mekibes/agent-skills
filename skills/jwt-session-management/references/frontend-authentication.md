# Frontend Authentication

## 1. Authentication state

Centralize authentication state.

Represent at least:

- Initializing.
- Authenticated.
- Unauthenticated.

Represent temporary authentication service failures separately when appropriate.

Maintain:

- Current authentication status.
- Access token when required by the architecture.
- Current user information.
- Refresh operation state.

Keep authentication credentials separate from ordinary application data.

Do not persist browser Bearer access tokens in localStorage or sessionStorage.

## 2. Application initialization

When the application starts or reloads:

1. Set authentication status to initializing.
2. Attempt authentication restoration through the refresh endpoint.
3. Store the returned access token in memory.
4. Retrieve current user information when necessary.
5. Set authentication status to authenticated.

If the session is definitively invalid:

1. Clear authentication credentials.
2. Set authentication status to unauthenticated.

If a temporary network or server failure occurs:

- Preserve the distinction between unavailable authentication and an invalid session.
- Provide appropriate retry behavior.
- Avoid unnecessary logout or login redirects.

Do not render protected content before authentication initialization completes.

## 3. Login

1. Submit credentials to the authentication endpoint.
2. Receive the authentication response.
3. Store the access token in memory.
4. Update authenticated user information.
5. Set authentication status to authenticated.
6. Redirect to the intended destination.

Validate redirect destinations.

Never accept arbitrary external redirect URLs.

## 4. Authenticated HTTP requests

Centralize authenticated request handling.

### Requirements

- Attach access tokens to protected API requests.
- Send tokens only to explicitly trusted API origins.
- Include cookie credentials where required.
- Handle authentication failures consistently.
- Preserve cancellation behavior.
- Never attach authentication tokens to arbitrary external URLs.

## 5. Automatic token renewal

When a protected request fails because its access token expired:

1. Check whether authentication renewal is already running.
2. Start renewal if no operation exists.
3. Allow other affected requests to wait for the same operation.
4. Receive the replacement access token.
5. Update authentication state.
6. Retry eligible requests once.
7. Release waiting requests.

### Single-flight mechanism

Maintain one shared refresh operation within the client execution context.

Multiple requests should await the same refresh result.

Do not start one refresh operation for every failed API request.

## 6. Retry rules

- Retry eligible requests at most once after renewal.
- Never recursively refresh the refresh endpoint.
- Do not refresh automatically on authorization failures.
- Do not refresh on invalid login credentials.
- Do not retry requests after definitive session revocation.
- Preserve request cancellation.
- Avoid retrying non-replayable request bodies.
- Do not blindly retry operations that may already have succeeded.

Automatic retry is appropriate when the backend guarantees the authentication failure occurred before the requested operation was executed.

Use idempotency mechanisms when required.

## 7. Refresh failure handling

### Definitive authentication failure

When the session is expired, revoked, or invalid:

1. Clear authentication credentials.
2. Clear authenticated user information.
3. Reject pending authenticated requests.
4. Clear private cached data.
5. Transition to unauthenticated.
6. Redirect to login when appropriate.

### Temporary failure

When renewal fails because of a network or infrastructure problem:

- Avoid treating the session as definitively invalid.
- Apply bounded retry behavior.
- Display an appropriate error state.
- Prevent uncontrolled retry loops.

## 8. Cross-tab coordination

Browser tabs may share refresh cookies while maintaining separate access tokens.

Coordinate authentication renewal across tabs when applicable.

Possible mechanisms include:

- Cross-tab messaging.
- Browser-provided locking mechanisms.
- Shared authentication coordination.
- Server-side concurrency handling.

### Requirements

- Prevent unnecessary simultaneous refresh requests.
- Synchronize logout events.
- Coordinate authentication restoration.
- Avoid persisting raw tokens for coordination.
- Restrict authentication messages to the application's trusted origin.
- Account for unavailable browser capabilities.

Cross-tab messaging alone does not guarantee mutual exclusion.

## 9. Route protection

### Public routes

Allow access without authentication.

Examples:

- Login.
- Registration.
- Public content.
- Password recovery.

### Protected routes

Require authenticated state.

Wait for initialization before redirecting.

### Permission-based routes

Require appropriate roles or permissions.

Frontend authorization improves user experience but does not replace backend enforcement.

### Redirect handling

- Preserve the intended internal destination.
- Validate redirect targets.
- Prevent redirect loops.
- Avoid rendering protected content during initialization.

## 10. Logout

1. Request server-side session revocation.
2. Clear the access token.
3. Clear authentication state.
4. Clear private cached data.
5. Cancel pending authenticated requests where possible.
6. Synchronize logout across tabs.
7. Redirect to an appropriate public page.

Prevent pending refresh operations from restoring authentication after logout.

Use cancellation or authentication generation tracking where appropriate.

If server-side logout fails, distinguish local sign-out from confirmed session revocation.

## 11. Private data isolation

When authentication changes:

- Clear user-specific cached data.
- Prevent data from previous accounts appearing.
- Cancel obsolete requests.
- Reset user-specific application state.
- Prevent late responses from restoring previous user data.

Do not allow cached private information to remain accessible after logout.

## 12. User experience

Provide clear states for:

- Authentication initialization.
- Login submission.
- Invalid credentials.
- Temporary connection failures.
- Expired sessions.
- Logout.
- Permission failures.

Avoid unnecessary loading indicators during successful background renewal.

Do not expose raw tokens or technical authentication details in the UI.

## 13. Technology independence

Use the existing application's:

- HTTP client.
- State management.
- Routing.
- Data caching.
- Error handling.
- UI components.

Do not require specific frontend packages.

Keep authentication behavior centralized and reusable.
