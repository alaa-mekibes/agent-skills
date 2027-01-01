# API Protection and Abuse Prevention

## 1. Rate Limiting

### Purpose

Prevent brute-force attacks, automated abuse, resource exhaustion, and excessive requests.

### Requirements

Apply appropriate rate limits to:

- Login.
- Registration.
- Password recovery.
- Email verification.
- OTP verification.
- Resending emails or verification codes.
- File uploads.
- Expensive API operations.
- Public submission forms.

### Rate limiting strategies

Choose identifiers according to the operation:

- IP address.
- Account identifier.
- Authenticated user identifier.
- Session identifier.
- API key.
- Target email address.

Combine multiple identifiers when necessary.

Do not rely exclusively on IP addresses because legitimate users may share public IP addresses.

### Response behavior

- Return HTTP 429 when a limit is exceeded.
- Provide Retry-After when appropriate.
- Use consistent error responses.
- Avoid exposing sensitive account information.
- Apply stricter limits to sensitive operations.
- Configure limits according to expected traffic.

## 2. Brute-Force Protection

### Requirements

- Limit repeated authentication failures.
- Introduce temporary delays or restrictions when appropriate.
- Monitor repeated failed attempts.
- Avoid permanent account lockouts that attackers can abuse.
- Protect password reset and MFA verification endpoints.
- Use generic authentication errors.

## 3. Resource Protection

### Requirements

- Limit request body sizes.
- Limit file upload sizes.
- Configure request timeouts.
- Limit expensive database queries.
- Restrict pagination sizes.
- Control concurrent expensive operations.
- Prevent unrestricted background job creation.
- Apply infrastructure-level protections when required.

Application rate limiting alone does not provide complete DDoS protection.

## 4. Distributed Deployments

When multiple application instances are running:

- Use coordinated rate-limit state where required.
- Ensure limits cannot be bypassed by switching instances.
- Configure trusted proxy handling.
- Never blindly trust client-supplied forwarding headers.
- Define behavior when the rate-limit storage becomes unavailable.

## Verification

- Test repeated login failures.
- Test repeated password recovery requests.
- Verify HTTP 429 responses.
- Test shared IP scenarios.
- Test limits across application instances.
- Verify oversized requests are rejected.
- Confirm legitimate users can recover after temporary restrictions.
