# Contributing

Contributions are welcome. These guidelines keep skills concise, portable, and safe to share publicly.

## Adding a skill

1. Create a directory under `skills/` using the lowercase-hyphenated skill name.
2. Add a `SKILL.md` with Agent Skills frontmatter (`name` and `description`).
3. Put long examples and detailed guidance in `references/` and link them from `SKILL.md`.
4. Add the skill to the table in `README.md`.

```text
skills/
└── your-skill/
    ├── SKILL.md
    └── references/
        └── topic.md
```

## Skill guidelines

- Keep `SKILL.md` concise and actionable.
- Use progressive disclosure: load only relevant references.
- Avoid forcing specific packages, frameworks, or providers.
- Focus on architecture, principles, and workflows.
- Include official documentation links.
- Define clear verification steps and acceptance criteria.
- Do not duplicate instructions across skills.

## Public content rules

Never include:

- API keys, passwords, tokens, or credentials.
- Private infrastructure details.
- Confidential business logic.
- Personal agent instructions or private configuration.

## Style

- Use clear, direct language.
- Prefer imperative instructions.
- Use consistent heading levels and bullet formatting.
- Validate skill files with compatible coding agents before submitting.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
