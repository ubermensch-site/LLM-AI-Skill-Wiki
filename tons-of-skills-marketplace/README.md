# Tons of Skills

Tons of Skills is a model-agnostic agent-skills marketplace with a harness-free canonical layer, Claude Code integration, the `ccpi` CLI, plugin packs, and a browsable catalog. The repository documents 2,716 marketplace-visible skills across 428 plugins, with explicit distinctions between canonical skills, generated adapters, first-party packages, and upstream mirrors.

## Why it qualifies

- Large, actively maintained collection with release tags, CLI distribution, generated catalog surfaces, and reproducible count commands.
- Uses a provenance-first mirror-by-default model: upstream authors remain the source of truth, licenses are retained, and content is pinned through lockfiles.
- Public governance and contribution standards cover skill intake, external-PR review, security, and documentation ownership.
- It is unusually candid about support boundaries: Claude Code is the verified-native harness, other harnesses are engineering candidates, and the public certification program is not yet claimed.
- Had 2,900+ GitHub stars and 400+ forks when reviewed.

## Install

Inside Claude Code:

```text
/plugin marketplace add jeremylongshore/claude-code-plugins
```

Or install the CLI and a pack:

```bash
pnpm add -g @intentsolutionsio/ccpi
ccpi install devops-automation-pack
```

Check the upstream repository for current package names, generated catalog details, and plugin-specific licenses.

## Source

- Repository: https://github.com/jeremylongshore/tons-of-skills-marketplace
- Catalog: https://tonsofskills.com
- License: repository scaffolding/tooling is MIT; each plugin declares its own license
