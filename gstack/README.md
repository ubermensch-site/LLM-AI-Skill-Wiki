# gstack

**gstack** is a production-oriented skill suite for shipping agent-written code with stronger review, testing, and safety controls. It adds role-based workflows for planning, code review, browser QA, destructive-command protection, and PRs that carry their own evidence.

## What it includes

- `/office-hours` and `/autoplan` for challenging ideas and reviewing implementation plans
- `/review` for production-focused diff review
- `/qa` for browser, API, CLI, job, and webhook verification
- `/gstack-ship` for tests, multi-reviewer checks, documentation checks, and PR creation
- A destructive-command guard, session hooks, opt-in packs, and support for Claude Code and Codex CLI

## Why it is trustworthy

Maintained by Garry Tan for daily use, gstack is MIT-licensed and documents its evaluation methodology, measured wins and losses, safety controls, installation behavior, and cut skills. The repository is actively maintained and has substantial community adoption.

## Install

Claude Code:

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

OpenAI Codex CLI:

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/gstack && cd ~/gstack && ./setup --host codex
```

## Source

- [garrytan/gstack](https://github.com/garrytan/gstack)
