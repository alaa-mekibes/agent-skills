# Web Security

## 1. HTTPS and Transport Security

### Purpose

Protect data confidentiality and integrity during transmission.

### Requirements

- Use HTTPS for all production traffic.
- Use valid TLS certificates.
- Redirect HTTP traffic to HTTPS.
- Enable HTTP Strict Transport Security when the deployment is ready.
- Renew certificates before expiration.
- Prevent mixed-content requests.
- Use secure authentication cookies.
- Configure trusted reverse proxies correctly.

HTTPS protects data in transit. It does not prevent vulnerabilities in application logic.

## 2. Cross-Site Request Forgery (CSRF)

### Purpose

Prevent external websites from causing unwanted authenticated operations.

CSRF is particularly relevant when browsers automatically attach authentication credentials.

### Requirements

- Protect cookie-authenticated state-changing operations.
- Use appropriate CSRF token mechanisms.
- Validate request origins where applicable.
- Configure SameSite cookies appropriately.
- Never use GET requests for state-changing operations.
- Require additional authentication for sensitive operations when justified.

Do not rely exclusively on SameSite cookies or CORS for CSRF protection.

## 3. Cookie Security

Configure authentication cookies according to the deployment architecture.

### Requirements

- Use HttpOnly for cookies that JavaScript does not need to access.
- Use Secure in production.
- Configure an appropriate SameSite policy.
- Restrict cookie domain and path.
- Define appropriate expiration.
- Avoid unnecessarily broad cookie scope.
- Clear cookies using matching scope attributes.

Cross-site authentication requires additional consideration of CSRF and browser cookie restrictions.

## 4. Security Headers

### Content-Security-Policy

Restrict permitted scripts, styles, frames, and other resources.

- Avoid unsafe-inline and unsafe-eval where possible.
- Use nonces or hashes when appropriate.
- Restrict resource origins.
- Test the policy against application functionality.

### Frame protection

Use CSP frame-ancestors or X-Frame-Options to prevent unauthorized framing and clickjacking.

### X-Content-Type-Options

Use nosniff to prevent unintended MIME type interpretation.

### Referrer-Policy

Limit unnecessary disclosure of URL information to external websites.

### Permissions-Policy

Restrict browser capabilities that the application does not require.

### Strict-Transport-Security

Require HTTPS for future browser connections when correctly deployed.

## 5. Cross-Origin Resource Sharing (CORS)

### Purpose

Control which browser origins may access cross-origin API responses.

### Requirements

- Define explicit trusted origins for private APIs.
- Restrict allowed methods and headers where appropriate.
- Enable credentials only when required.
- Never combine credentialed CORS with wildcard origins.
- Never reflect arbitrary origins without validation.
- Handle preflight requests correctly.
- Separate development and production origin configuration.

Public APIs may intentionally allow wildcard origins when credentials are not required.

CORS is a browser security mechanism. It does not prevent direct requests from scripts, servers, or command-line clients.

Never use CORS as a replacement for authentication or authorization.

## Verification

- Confirm production traffic uses HTTPS.
- Inspect response security headers.
- Test requests from unauthorized origins.
- Test credentialed cross-origin requests.
- Test CSRF protection.
- Verify cookie attributes.
- Confirm security policies do not break legitimate functionality.
