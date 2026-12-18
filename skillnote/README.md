# SkillNote

SkillNote is a self-hosted registry and distribution layer for `SKILL.md` libraries. It scopes skills into per-project collections, versions and publishes them, syncs them to agent-native locations, and records usage feedback so teams can share skills without copying archives between machines.

## Why it qualifies

- MIT-licensed with an npm CLI, Docker/GHCR distribution, documented architecture, and active Claude Code/OpenClaw integrations.
- Uses native on-disk `SKILL.md` files so agent features such as frontmatter, allowed tools, and forked context remain available.
- Includes collection scoping, version history, GitHub import, live sync, agent reviews, and a skill-push workflow.
- Provides clear deployment boundaries: local-only is the safe default, while LAN or internet exposure requires trusted networking or an authenticated reverse proxy.
- Substantive current project with 100+ GitHub stars when reviewed.

## Key capabilities

- Start a local registry with Docker and connect it through the CLI.
- Scope different skill collections to different projects.
- Import and validate skills from GitHub sources.
- Sync collections to Claude Code and OpenClaw.
- Publish versioned skill bundles and review usage feedback.

## Install

```bash
npx skillnote start
npx skillnote connect claude-code
```

The repository also documents OpenClaw installation and direct Docker Compose deployment.

## Source

- Original repository: [luna-prompts/skillnote](https://github.com/luna-prompts/skillnote)
- License: MIT
