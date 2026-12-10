# Impeccable

Impeccable is a design-quality skill suite for coding agents. It helps agents move beyond generic AI-generated interfaces with targeted design commands, UX critique, technical audits, deterministic anti-slop checks, and browser-based iteration.

## Why it is included

- Created and maintained by Paul Bakaus.
- Apache-2.0 licensed and documented for many agent harnesses, including Claude Code, Codex CLI, Cursor, GitHub Copilot, Gemini CLI, and OpenCode.
- Substantive implementation with 24 design commands, a deterministic detector, accessibility/performance audits, tests, CI, and reproducible browser workflows.
- Strong community adoption and clear safety notes for hooks, live editing, telemetry, and production use.

## Highlights

- Design-direction commands such as `bolder`, `quieter`, `typeset`, `layout`, `polish`, and `harden`.
- `critique` for scored UX review and `audit` for technical quality findings.
- A deterministic detector that reports common AI-interface patterns and quality issues.
- `live` mode for selecting elements in a running local browser session and iterating on variants.
- Portable installation across multiple coding-agent tools, with optional hooks and CI/SARIF output.

## Install

From a project root:

```bash
npx impeccable install
```

Then reload the coding tool and run `/impeccable init` (or `$impeccable init` on Codex). See the upstream documentation for harness-specific installation and hook guidance.

## Source

- Upstream repository: https://github.com/pbakaus/impeccable
- Documentation: https://impeccable.style/docs
