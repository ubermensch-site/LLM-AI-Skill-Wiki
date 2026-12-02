# Skillland Skills

[Source repository](https://github.com/skillland-io/skills)

Skillland provides three focused skills for improving other Agent Skills: `skillland-validate` checks a package, `skillland-fix` edits and re-checks it until it reaches the target grade, and `skillland-build` guides creation of a new skill.

## Why it belongs here

- MIT-licensed, with CI that validates the repository's own skills and strict plugin validation.
- Validator findings link back to the official Agent Skills specification and guidance from Anthropic, OpenAI, and Cursor.
- Pins the validator version for reproducible runs and avoids pre-approving tools, so execution remains visible to the user.

## Install

```bash
npx skills add skillland-io/skills
```

The project also ships as a Claude Code plugin. See the [upstream README](https://github.com/skillland-io/skills) for plugin installation, commands, and scoring details.
