---
name: jwt-session-management
description: Implement and review full-stack JWT authentication using short-lived access tokens, rotating refresh tokens, revocable server-side sessions, automatic token renewal, and secure frontend authentication state. Use when implementing login, logout, session management, protected routes, token rotation, or authentication restoration.
---

# JWT Session Management

## Objective

Implement secure and maintainable authentication using short-lived JWT access tokens and rotating refresh tokens.

Maintain server-side session control while providing seamless authentication across page reloads and token expiration.

## Core principles

- Use short-lived access tokens.
- Use cryptographically secure refresh tokens.
- Rotate refresh tokens after successful renewal.
- Maintain revocable server-side sessions.
- Detect refresh token reuse.
- Centralize authentication logic.
- Enforce authorization on the backend.
- Protect authentication credentials.
- Handle concurrent refresh requests safely.
- Respect the existing technology stack.
- Avoid unnecessary dependencies.

## Reference guide

Load only the references relevant to the current task.

| Task | Reference |
| --- | --- |
| Token generation, storage, expiration | `references/token-strategy.md` |
| Login, middleware, refresh, logout | `references/backend-authentication.md` |
| Session persistence, rotation, revocation | `references/session-management.md` |
| Frontend state, requests, route protection | `references/frontend-authentication.md` |
| Cookies, CSRF, XSS, credential protection | `references/security.md` |
| Testing and acceptance criteria | `references/testing.md` |

For a complete authentication implementation or audit, review all references.

## Architecture overview

The recommended architecture consists of:

- Short-lived JWT access tokens.
- Opaque refresh tokens.
- Persistent server-side sessions.
- Secure refresh token storage.
- Automatic frontend token renewal.
- Backend authentication and authorization.
- Independent session revocation.

## Workflow

### Before implementation

1. Inspect the existing authentication architecture.
2. Identify supported client types.
3. Identify application origins and deployment topology.
4. Review existing authentication utilities.
5. Determine token storage requirements.
6. Determine session expiration and revocation requirements.
7. Load relevant references.

### During implementation

1. Implement token generation and validation.
2. Implement persistent sessions.
3. Implement login and logout.
4. Implement atomic refresh token rotation.
5. Implement refresh token reuse detection.
6. Protect backend operations.
7. Centralize frontend authentication state.
8. Implement automatic token renewal.
9. Implement authentication restoration.
10. Handle security and concurrency requirements.

### After implementation

1. Run relevant tests.
2. Verify complete authentication flows.
3. Verify token expiration and rotation.
4. Verify session revocation.
5. Verify concurrent refresh behavior.
6. Review credential storage.
7. Report unresolved risks and unverified behavior.

## Architecture suitability

JWT authentication is not mandatory for every application.

Consider opaque server-side sessions for applications that do not require JWT-based authentication.

Consider a backend-for-frontend architecture when browser JavaScript should not directly access authentication tokens.

Use the architecture that satisfies the actual application requirements.

## Implementation rules

- Do not force specific packages or frameworks.
- Do not introduce dependencies without justification.
- Never implement custom cryptographic algorithms.
- Reuse existing authentication utilities where appropriate.
- Follow existing project conventions.
- Consult current official security documentation.
- Avoid unrelated refactoring.
- Never claim production readiness without verification.

## References

- https://www.rfc-editor.org/rfc/rfc7519
- https://www.rfc-editor.org/rfc/rfc8725
- https://www.rfc-editor.org/rfc/rfc9700
- https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
