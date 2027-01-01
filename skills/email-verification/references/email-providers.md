# Email Providers

## 1. Provider detection

Identify the email provider using the user's email domain.

### Workflow

1. Validate the email address.
2. Extract the domain after the final @ character.
3. Normalize the domain to lowercase.
4. Match the domain against an explicit provider allowlist.
5. Return the matching provider configuration.
6. Return an unknown provider result when no match exists.

Use exact domain matching.

Never identify a provider using partial string matching.

## 2. Supported providers

| Provider | Domains | Button label |
| --- | --- | --- |
| Gmail | gmail.com, googlemail.com | Open Gmail |
| Outlook | outlook.com, hotmail.com, live.com, msn.com | Open Outlook |
| Yahoo | yahoo.com, ymail.com, rocketmail.com | Open Yahoo |
| Proton Mail | proton.me, protonmail.com, protonmail.ch, pm.me | Open Proton Mail |
| iCloud Mail | icloud.com, me.com, mac.com | Open iCloud Mail |

## 3. Desktop inbox URLs

Prefer filtered inbox URLs when the provider supports them.

Replace SENDER_EMAIL with the configured application sender address.

Apply the appropriate URL encoding for each provider.

### Gmail

Filtered inbox:

https://mail.google.com/mail/u/0/#search/from%3A(SENDER_EMAIL)+in%3Aanywhere+newer_than%3A1h

General inbox:

https://mail.google.com/

### Outlook

https://outlook.live.com/mail/0/

### Yahoo

Filtered inbox:

https://mail.yahoo.com/d/search/keyword=from%253ASENDER_EMAIL

General inbox:

https://mail.yahoo.com/

### Proton Mail

Filtered inbox:

https://mail.proton.me/u/0/all-mail#from=SENDER_EMAIL

General inbox:

https://mail.proton.me/

### iCloud Mail

https://www.icloud.com/mail/

## 4. Filtered inbox behavior

When supported, filter messages using:

- The configured sender address.
- Recent email delivery time.
- All relevant mailbox folders.

Do not hardcode the application's sender address.

If filtered inbox navigation is unsupported or unreliable, use the provider's general inbox URL.

Account-specific URL paths may open the wrong mailbox when users have multiple accounts. Do not assume the default account matches the user's email address.

## 5. Mobile deep links

| Provider | Candidate deep link |
| --- | --- |
| Gmail | googlegmail:// |
| Outlook | ms-outlook:// |
| Yahoo | ymail:// |
| Proton Mail | protonmail:// |
| Apple Mail | message:// |

Treat these deep links as optional progressive enhancements.

### Requirements

- Verify compatibility with the target platform.
- Do not assume the application is installed.
- Provide an HTTPS fallback.
- Do not automatically launch email applications.
- Prefer HTTPS navigation when deep-link behavior is unreliable.
- Do not assume a deep link supports filtered inbox navigation.

## 6. Unknown providers

Custom email domains may use:

- Google Workspace.
- Microsoft 365.
- Self-hosted email services.
- Other email hosting providers.

When the provider cannot be identified, display optional alternatives:

- Open Gmail.
- Open Outlook.

Allow users to access their inbox manually.

Do not assume that an unknown domain belongs to Gmail or Outlook.

Do not construct webmail URLs from arbitrary email domains.

## 7. Provider configuration

Centralize provider information.

Each provider definition should contain:

- Unique identifier.
- Display name.
- Supported domains.
- Button label.
- General inbox URL.
- Optional filtered inbox URL generator.
- Optional mobile deep link.
- Optional provider icon.

Keep provider definitions independent from UI components.

## 8. Maintenance

Provider URLs and deep links may change without notice.

Verify their current behavior before implementation.

Treat the URLs in this reference as candidate configurations rather than guaranteed provider contracts.
