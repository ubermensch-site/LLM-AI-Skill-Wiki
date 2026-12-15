# LintLang

LintLang is a deterministic, local-first linter for the instruction and tool surfaces that AI agents read: `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, system prompts, MCP/tool definitions, and input schemas. It reports concrete findings for ambiguous tools, unbounded retries, schema mismatches, unclear skill metadata, conflicting instructions, and other agent-configuration defects.

## Why it qualifies

- Developed by Hermes Labs and released under Apache-2.0.
- Provides a real Python CLI distributed through PyPI and package managers, plus GitHub Actions, SARIF, VS Code, Claude Code, Codex, and other integrations.
- Emphasizes deterministic, model-free scans, local execution, reproducible JSON/SARIF output, and a large automated test suite rather than opaque LLM judgments.
- Documents limitations explicitly: a clean scan covers only the implemented checks and does not prove that an agent is production-safe.
- Includes a portable `SKILL.md` for using the linter from agent environments.

## Source

- [hermes-labs-ai/lintlang](https://github.com/hermes-labs-ai/lintlang)
- [LintLang documentation](https://lintlang.ai/)

At review time, the repository had 155+ stars and active maintenance, with recent releases, CI, examples, and integration documentation.