# LinkedIn Marketing Skills

## Summary

[LinkedIn Marketing Skills](https://github.com/sergebulaev/linkedin-skills) is a portable collection of 12 Claude Code and Codex skills for drafting LinkedIn posts, comments, replies, profile copy, content plans, engagement analysis, and founder-focused content. The workflows keep publishing approval-first: agents draft and audit content, then wait for explicit confirmation before using optional publishing integrations.

## Key capabilities

- Post writing, comment drafting, reply handling, hook extraction, post auditing, humanization, profile optimization, content planning, engagement monitoring, repurposing, interviewing, and employee advocacy.
- Shared voice rules, a Story Bank, user-editable rubrics, approval cards, and learning from the user's final edits.
- Cross-agent installation for Claude Code, Codex, OpenClaw, Hermes Agent, and generic `SKILL.md` runtimes.
- Optional Apify read-side access, Publora publishing, and Pixfaro image generation; without credentials, the core workflows still produce drafts for manual review.

## Why it qualified

- MIT-licensed repository with a substantial, enumerated 12-skill catalog, portable Python helpers, references, install documentation, and plugin evaluation/self-test scripts.
- Clear safety boundary: skills show drafts and wait for explicit approval before publishing; optional external integrations are documented separately from the draft-only core.
- Strong, credible community traction: approximately 6,745 stars and 1,080 forks when reviewed on 2026-12-23, with a release-backed repository and active maintenance. Stars were treated as supporting evidence, not the sole selection criterion.
- Authored by Creative Content Crafts and documented for multiple agent runtimes, including Claude Code, Codex, OpenClaw, and Hermes Agent.

## Install

Commands from the upstream README:

```bash
# Claude Code / Codex / other SKILL.md-compatible agents
npx skills add sergebulaev/linkedin-skills
```

For Claude Code or Codex plugin installation, see the upstream README for the relevant marketplace command. Review any optional Apify, Publora, or Pixfaro credentials and keep publishing approval enabled.

## Source

- Repository and current documentation: https://github.com/sergebulaev/linkedin-skills
- Upstream README: https://github.com/sergebulaev/linkedin-skills/blob/main/README.md
- License: MIT
