# Testing and Acceptance Criteria

## 1. Provider detection tests

Verify:

- Gmail domains.
- Outlook domains.
- Yahoo domains.
- Proton Mail domains.
- iCloud domains.
- Uppercase email domains.
- Unknown email domains.
- Custom business domains.
- Missing email addresses.
- Invalid email addresses.
- Exact domain matching.
- Domains attempting to impersonate supported providers.

Confirm that unsupported domains never produce arbitrary external destinations.

## 2. URL generation tests

Verify:

- Correct provider inbox URLs.
- Correct sender address substitution.
- Correct URL encoding.
- Sender addresses containing special characters.
- Missing sender configuration.
- General inbox fallback.
- Trusted destination hosts.
- Absence of authentication tokens in generated URLs.
- Behavior when multiple email accounts are connected.

## 3. Desktop tests

Verify:

- Correct provider button.
- Successful inbox navigation.
- Filtered search behavior where supported.
- General inbox fallback.
- External link security.
- Preservation of the authentication page.
- Unknown provider alternatives.

Test supported providers in a real browser when possible.

## 4. Mobile tests

Verify:

- Responsive button layouts.
- HTTPS inbox navigation.
- Deep-link behavior on supported platforms.
- Behavior when the email application is installed.
- Behavior when the email application is unavailable.
- Manual inbox access.
- Preservation of authentication state.

Do not claim mobile compatibility based exclusively on desktop browser emulation.

## 5. Authentication integration tests

Verify:

- Registration confirmation.
- Email verification.
- Password recovery.
- Magic-link authentication.
- Email address change confirmation.
- Resend email functionality.
- Resend cooldown enforcement.
- Verification token expiration.
- Existing backend verification behavior.

Confirm that opening an inbox never marks an account as verified.

## 6. Accessibility tests

Verify:

- Keyboard navigation.
- Visible focus indicators.
- Accessible link labels.
- Screen reader compatibility.
- Sufficient color contrast.
- Appropriate external navigation indicators.
- Responsive layouts.
- Light mode and dark mode.
- RTL layouts when supported.

## 7. Security tests

Verify:

- Exact provider domain matching.
- Trusted URL allowlists.
- Correct encoding of dynamic parameters.
- Rejection of unexpected URL schemes.
- Absence of passwords, OTP codes, and tokens in inbox URLs.
- Protection against open redirects.
- Preservation of authentication rate limits.
- Prevention of account enumeration in recovery flows.

## 8. Acceptance criteria

The implementation is complete when:

- [ ] Supported providers display the correct inbox button.
- [ ] Unknown providers display Gmail and Outlook alternatives.
- [ ] Filtered inbox links use the configured sender address.
- [ ] Dynamic URL parameters are correctly encoded.
- [ ] Unsupported filtered links have general inbox fallbacks.
- [ ] Optional mobile deep links have HTTPS fallbacks.
- [ ] Inbox navigation does not interrupt authentication.
- [ ] Existing verification functionality remains unchanged.
- [ ] Resend functionality remains available.
- [ ] Provider detection has unit tests.
- [ ] URL generation has unit tests.
- [ ] External destinations are restricted to trusted providers.
- [ ] Accessibility requirements are satisfied.
- [ ] Relevant integration tests pass.

## 9. Verification report

After implementation, report:

- Implemented authentication pages.
- Supported email providers.
- Verified desktop URLs.
- Verified filtered inbox URLs.
- Verified mobile deep links.
- Test results.
- Unsupported provider behavior.
- Unverified platform behavior.
- Remaining limitations.

Never report an untested provider or platform as verified.
