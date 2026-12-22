# PM Skills Marketplace

PM Skills Marketplace is a product-management skill and workflow collection covering discovery, strategy, execution, research, analytics, marketing, growth, go-to-market, and AI-assisted shipping. It packages 72 skills and chained workflows into nine installable plugins, so agents can apply established PM frameworks instead of producing unstructured documents.

## Why it qualifies

- Maintained by Paweł Huryn of The Product Compass, a named product-management practitioner and educator.
- MIT-licensed, test-backed, and documented with plugin boundaries, installation paths, examples, and contribution guidance.
- Encodes recognizable methods including opportunity-solution trees, assumption mapping, prioritization, PRDs, OKRs, market sizing, customer research, metrics, and launch planning.
- The core `skills/*/SKILL.md` files are portable beyond Claude, while the marketplace and commands provide deeper Claude Code/Cowork integration.

## Source

- Repository: [phuryn/pm-skills](https://github.com/phuryn/pm-skills)
- Maintainer site: [The Product Compass](https://www.productcompass.pm)

## Install

For Claude Code, add the marketplace and install the plugins documented upstream:

```bash
claude plugin marketplace add phuryn/pm-skills
claude plugin install pm-toolkit@pm-skills
```

The repository README also documents Codex plugin installation and copying the universal skill folders into Gemini CLI, OpenCode, Cursor, or Kiro.
