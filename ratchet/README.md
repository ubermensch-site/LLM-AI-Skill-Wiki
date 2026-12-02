# Ratchet

[Source repository](https://github.com/itsthecsguy/ratchet)

Ratchet is a Rust-based quality and enforcement tool for agent guidance. It typechecks `CLAUDE.md`, `AGENTS.md`, and `SKILL.md` files, detects stale references and contradictions, and turns enforceable guidance into deterministic pre-tool checks.

## Why it belongs here

- MIT-licensed and backed by tagged releases, CI, unit/integration tests, and end-to-end harness checks.
- Works offline with no API keys and supports Claude Code, Codex CLI, Cursor, Gemini CLI, GitHub Copilot CLI, OpenCode, Windsurf, Antigravity, and Amp.
- Separates deterministic rules from subjective prose, with lint diagnostics, dry runs, approvals, and CI/pre-commit integration.

## Install

```bash
brew install itsthecsguy/tap/ratchet
# or
cargo binstall ratchet-cli
```

See the [upstream README](https://github.com/itsthecsguy/ratchet) for rule syntax, setup, supported harnesses, and the current release.
