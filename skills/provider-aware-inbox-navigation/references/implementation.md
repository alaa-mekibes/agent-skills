# Implementation and User Experience

## 1. Architecture

Separate provider detection, URL generation, and UI rendering.

### Provider configuration

Maintain a centralized registry of supported email providers.

### Provider detection

Accept an email address and return the corresponding provider configuration.

### URL generation

Accept the detected provider and configured sender address.

Return a trusted inbox URL with correctly encoded search parameters when supported.

### UI component

Create a reusable inbox navigation component.

The component should:

- Accept the user's email address.
- Resolve the matching provider.
- Display the appropriate button.
- Handle unknown providers.
- Support accessible navigation.
- Provide mobile fallbacks when applicable.

Reuse the same logic across authentication pages.

Avoid duplicating provider detection or URL generation.

## 2. Authentication flow

1. The user submits an authentication-related request.
2. The backend accepts the request.
3. The application displays the appropriate confirmation state.
4. The frontend identifies the email provider.
5. The frontend displays the inbox navigation button.
6. The user opens their inbox.
7. The user follows the authentication instructions.
8. The backend validates the verification or recovery token.

Opening the inbox must not change authentication or verification status.

## 3. User interface

Follow the existing application design system.

### Known providers

Display:

- Confirmation message.
- Destination email address when appropriate.
- Provider-specific inbox button.
- Resend email action when supported.
- Change email action when supported.

Example:

    Check your email

    We sent a verification link to user@example.com.

    [Open Gmail]

    Didn't receive the email?
    [Resend email]

### Unknown providers

Display:

    Check your email

    Follow the instructions sent to your email address.

    [Open Gmail] [Open Outlook]

    You can also open your email inbox manually.

### Visual requirements

- Use recognizable provider icons when available.
- Maintain consistent button styling.
- Provide clear visual hierarchy.
- Support responsive layouts.
- Support light and dark themes.
- Support RTL layouts when applicable.
- Reuse existing translations.
- Avoid unnecessary animations.

## 4. Accessibility

- Use semantic links for navigation.
- Provide descriptive accessible labels.
- Support keyboard navigation.
- Preserve visible focus indicators.
- Maintain sufficient color contrast.
- Do not rely exclusively on provider icons.
- Communicate loading and error states clearly.
- Indicate when navigation opens a new browser tab.

## 5. Navigation behavior

- Open webmail in a new tab when appropriate.
- Preserve the original authentication page.
- Never automatically redirect users to their inbox.
- Never require inbox navigation to continue authentication.
- Allow users to open their email application manually.
- Use HTTPS links as the default fallback.

## 6. Security

### Trusted destinations

- Use an explicit allowlist of trusted provider URLs.
- Never construct destination hosts from user input.
- Prevent open redirect vulnerabilities.
- Reject unexpected URL schemes.
- Allow only explicitly configured mobile deep links.

### URL generation

- Encode dynamic search parameters correctly.
- Never include verification tokens in inbox URLs.
- Never include passwords or OTP codes.
- Avoid exposing unnecessary user information.
- Use the configured sender address for filtered searches.

### External links

When opening external webmail in a new tab, use appropriate protections such as:

    rel="noopener noreferrer"

### Authentication integrity

- Preserve existing verification logic.
- Preserve resend cooldowns and rate limits.
- Preserve token expiration.
- Never mark an email as verified when an inbox opens.
- Never bypass backend token validation.
- Do not expose whether an account exists during password recovery.

## 7. Error handling

Handle:

- Missing email addresses.
- Invalid email addresses.
- Unknown providers.
- Missing sender configuration.
- Unsupported filtered inbox URLs.
- Unavailable mobile email applications.
- Navigation failures.

Use general inbox URLs when filtered links cannot be generated.

Allow manual inbox access when no reliable destination is available.

Inbox navigation failure must not prevent users from completing authentication.

## 8. Technology independence

Adapt the implementation to the existing project.

Do not require:

- A specific frontend framework.
- A specific backend framework.
- A specific email delivery service.
- A specific component library.
- A specific state management library.

Use native platform capabilities and existing project utilities whenever practical.
