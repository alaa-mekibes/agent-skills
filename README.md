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
npx skills add alaa-mekibes/agent-skills --skill cybersecurity
```

## Available skills

| Skill | Description |
| --- | --- |
| [`cybersecurity`](skills/cybersecurity/SKILL.md) | Implement and review application security across authentication, authorization, input validation, injection prevention, browser security, API protection, secrets management, dependencies, backups, and monitoring. |
| [`email-verification`](skills/email-verification/SKILL.md) | Implement provider-aware Open Inbox buttons for email verification, registration, password reset, magic-link authentication, and email address confirmation flows. |

Each skill keeps its main instructions in `SKILL.md` and loads detailed guidance from `references/` only when relevant to the task.

## Repository structure

```text
agent-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── skills/
    ├── cybersecurity/
    │   ├── SKILL.md
    │   └── references/
    │       ├── authentication-and-access.md
    │       ├── input-and-injection.md
    │       ├── web-security.md
    │       ├── secrets-and-dependencies.md
    │       ├── api-protection.md
    │       └── monitoring-and-recovery.md
    └── email-verification/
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
