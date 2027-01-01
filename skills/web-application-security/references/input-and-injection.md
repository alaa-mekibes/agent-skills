# Input Validation and Injection Prevention

## 1. Input Validation

### Purpose

Prevent malformed, unexpected, or malicious data from entering application logic.

### Requirements

Treat all external input as untrusted, including:

- Request bodies.
- Query parameters.
- Route parameters.
- HTTP headers.
- Cookies.
- Uploaded files.
- WebSocket messages.
- External API responses.

Validate:

- Data types.
- Required fields.
- String lengths.
- Numeric ranges.
- Accepted formats.
- Allowed values.
- Request sizes.
- Business constraints.

### Implementation principles

- Always validate input on the backend.
- Use frontend validation to improve user experience.
- Prefer allowlists over blocklists.
- Reject unexpected input where appropriate.
- Normalize values consistently.
- Return clear validation errors.
- Do not expose internal validation details unnecessarily.

Input validation does not replace output encoding or parameterized database queries.

## 2. SQL Injection

### Purpose

Prevent untrusted input from modifying database query behavior.

### Requirements

- Use parameterized queries or prepared statements.
- Never concatenate untrusted input into SQL queries.
- Use safe query-building mechanisms.
- Review raw queries carefully.
- Validate dynamic table names, column names, and sorting fields using allowlists.
- Restrict database account permissions.
- Avoid exposing database errors to clients.

Using an ORM does not automatically eliminate injection vulnerabilities.

## 3. NoSQL Injection

Apply equivalent protections to non-relational databases.

### Requirements

- Validate expected input types.
- Reject unexpected query operators.
- Never pass arbitrary request objects directly into database filters.
- Construct filters from explicitly accepted fields.
- Prevent users from controlling database query structure.
- Restrict dynamic update operations.

## 4. Cross-Site Scripting (XSS)

### Purpose

Prevent malicious scripts from executing in another user's browser.

### Requirements

- Apply context-appropriate output encoding.
- Prefer safe text rendering.
- Avoid inserting untrusted content directly into HTML.
- Sanitize HTML when rich-text rendering is required.
- Validate user-controlled URLs.
- Avoid unsafe JavaScript execution mechanisms.
- Use Content Security Policy as defense in depth.
- Protect authentication cookies with HttpOnly where applicable.

### Frontend rules

- Prefer textContent over innerHTML for plain text.
- Do not bypass framework escaping without justification.
- Treat stored user-generated content as untrusted.
- Review Markdown and rich-text rendering.
- Prevent unsafe URL schemes.

HttpOnly cookies reduce direct cookie theft but do not prevent XSS from performing authenticated actions.

## 5. File Upload Security

### Requirements

- Restrict accepted file types.
- Validate file contents rather than trusting extensions.
- Enforce upload size limits.
- Generate safe server-controlled filenames.
- Prevent directory traversal.
- Store uploads outside executable application directories.
- Restrict access to private files.
- Scan potentially dangerous uploads when appropriate.

## Verification

- Test malformed and unexpected input.
- Test database injection resistance.
- Test stored and reflected XSS.
- Test unsafe HTML and URL rendering.
- Test invalid file uploads.
- Confirm validation cannot be bypassed through direct API requests.
