---
name: provider-aware-inbox-navigation
description: Implement provider-aware Open Inbox buttons for email verification, registration, password reset, magic-link authentication, and email address confirmation flows.
---

# Email Verification: Open Inbox Buttons

## Objective

Improve authentication UX by allowing users to open their email inbox directly after requesting an authentication-related email.

Detect the email provider from the user's email domain and display the appropriate inbox button.

## When to use

Apply this skill when implementing or improving:

- Email verification.
- Account registration.
- Password recovery.
- Magic-link authentication.
- Email address change confirmation.

## Core principles

- Reduce the steps required to access authentication emails.
- Preserve the existing authentication flow.
- Support desktop and mobile devices.
- Handle unknown email providers gracefully.
- Use trusted provider destinations.
- Respect the existing design system.
- Avoid unnecessary dependencies.
- Never assume opening an inbox means successful verification.

## Reference guide

Load only the references relevant to the current task.

| Task | Reference |
| --- | --- |
| Provider detection, inbox URLs, mobile deep links | `references/email-providers.md` |
| Architecture, UI, accessibility, security | `references/implementation.md` |
| Testing and acceptance criteria | `references/testing.md` |

## Workflow

### Before implementation

1. Inspect the existing authentication flow.
2. Identify pages that require inbox navigation.
3. Identify the configured email sender.
4. Review existing components and utilities.
5. Verify current email provider URLs.

### During implementation

1. Extract and normalize the user's email domain.
2. Detect the email provider.
3. Generate the appropriate inbox URL.
4. Display the corresponding inbox button.
5. Provide alternatives for unknown providers.
6. Preserve verification, resend, and recovery functionality.

### After implementation

1. Test provider detection.
2. Verify URL generation.
3. Test desktop and mobile behavior.
4. Verify accessibility and security.
5. Report unsupported or unverified provider behavior.

## Implementation rules

- Remain technology-agnostic.
- Reuse existing project conventions.
- Do not force specific packages or frameworks.
- Do not introduce dependencies for simple domain matching.
- Do not modify unrelated authentication logic.
- Verify provider compatibility before implementation.
- Never claim that inbox navigation works without testing it.
