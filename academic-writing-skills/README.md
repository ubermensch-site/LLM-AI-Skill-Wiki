# Academic Writing Skills

Evidence-locked academic writing and peer-review skills for Claude Code, Codex, Cursor, Antigravity, OpenCode, Hermes, OpenClaw, and other Agent Skills clients.

## What it does

- Plans, drafts, revises, and coordinates manuscript changes while preserving author-confirmed terminology and scope.
- Reviews papers in four passes: argument and structure, evidence and scope, scholarly writing, and delivery integrity.
- Provides English, Traditional Chinese, and Simplified Chinese skill entries.
- Includes executable checks for `.docx`, `.tex`, and Markdown manuscripts, plus fail-closed Word Track Changes write-back.
- Keeps missing evidence and unverified citations explicit instead of inventing claims.

## Why it qualifies

- MIT-licensed and release-backed, with extensive documentation, examples, tests, evals, and reusable reference guides.
- Substantive multi-file implementation rather than prompt-only guidance, including manuscript validation scripts and scoped review defaults.
- Maintained as a standalone plugin within the author's broader `ai-research-skills` ecosystem.

## Install

```bash
claude plugin marketplace add WenyuChiou/ai-research-skills
claude plugin install academic-writing-skills@ai-research-skills --scope user
```

Manual and other-host installation paths are documented upstream. Review the host's file and script permissions before enabling write-back features.

## Source

- https://github.com/WenyuChiou/academic-writing-skills
- Related catalog: https://github.com/WenyuChiou/ai-research-skills
