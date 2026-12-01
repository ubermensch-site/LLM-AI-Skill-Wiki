# APM — Agent Package Manager

Microsoft's open-source package manager for the agent supply chain. APM declares skills, plugins, instructions, agents, hooks, and MCP servers in one manifest, reproduces them through a lockfile, and applies organization policy across Claude Code, GitHub Copilot, Cursor, OpenCode, Codex, Gemini CLI, Windsurf, Kiro, and other harnesses.

## Why it qualifies

- Official Microsoft repository with Apache-2.0 licensing, public documentation, governance, security guidance, and a published open specification.
- Treats agent context as a dependency supply chain: exact commits, SHA-256 file hashes, reproducible installs, transitive dependencies, executable approvals, and CI audits.
- Substantive and actively maintained, with conformance data, integration tests, release artifacts, and 4.4k+ stars / 440+ forks when reviewed.

## Install

```bash
pip install apm-cli
```

Source: [microsoft/apm](https://github.com/microsoft/apm)
