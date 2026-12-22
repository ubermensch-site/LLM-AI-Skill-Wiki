# Agent Skills Specification

The Agent Skills open standard defines a portable, progressive-disclosure format for giving AI agents reusable capabilities and domain expertise. A skill is a folder centered on `SKILL.md`, with optional scripts, references, templates, and other resources.

## Why it qualifies

- The public standard was originally developed by Anthropic and is maintained as an open ecosystem specification.
- It documents the required metadata, progressive-disclosure loading model, client compatibility, and contribution path rather than being a single-purpose prompt pack.
- The repository is Apache-2.0 licensed for code and CC-BY-4.0 for documentation, with the specification and example links needed to implement compatible skills.

## Source

- Repository: [agentskills/agentskills](https://github.com/agentskills/agentskills)
- Documentation: [agentskills.io](https://agentskills.io)
- Example skills: [anthropics/skills](https://github.com/anthropics/skills)

## Use it

Use the specification as the compatibility reference when authoring or reviewing a `SKILL.md` package. For a concrete implementation, start with the repository's specification and examples, then validate behavior in the target agent harness.
