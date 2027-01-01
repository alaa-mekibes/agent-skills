# Agent Skills

A collection of reusable, technology-agnostic AI agent skills for software architecture, authentication, security, frontend development, and engineering best practices.

Skills follow the [Agent Skills open standard](https://agentskills.io/) so they work across compatible coding agents.

## Installation

Install all skills from this repository:

```bash
npx skills add alaa-mekibes/agent-skills
```

Install a specific skill:

```bash
npx skills add alaa-mekibes/agent-skills --skill web-application-security
```

## Available skills

| Skill | Description |
| --- | --- |
| [`web-application-security`](skills/web-application-security/SKILL.md) | Implement and review application security across authentication, authorization, input validation, injection prevention, browser security, API protection, secrets management, dependencies, backups, and monitoring. |
| [`jwt-session-management`](skills/jwt-session-management/SKILL.md) | Implement and review full-stack JWT authentication using short-lived access tokens, rotating refresh tokens, revocable server-side sessions, automatic token renewal, and secure frontend authentication state. |
| [`provider-aware-inbox-navigation`](skills/provider-aware-inbox-navigation/SKILL.md) | Implement provider-aware Open Inbox buttons for email verification, registration, password reset, magic-link authentication, and email address confirmation flows. |

Each skill keeps its main instructions in `SKILL.md` and loads detailed guidance from `references/` only when relevant to the task.

## Repository structure

```text
agent-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── skills/
    ├── web-application-security/
    │   ├── SKILL.md
    │   └── references/
    │       ├── authentication-and-access.md
    │       ├── input-and-injection.md
    │       ├── web-security.md
    │       ├── secrets-and-dependencies.md
    │       ├── api-protection.md
    │       └── monitoring-and-recovery.md
    ├── jwt-session-management/
    │   ├── SKILL.md
    │   └── references/
    │       ├── token-strategy.md
    │       ├── backend-authentication.md
    │       ├── session-management.md
    │       ├── frontend-authentication.md
    │       ├── security.md
    │       └── testing.md
    └── provider-aware-inbox-navigation/
        ├── SKILL.md
        └── references/
            ├── email-providers.md
            ├── implementation.md
            └── testing.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
