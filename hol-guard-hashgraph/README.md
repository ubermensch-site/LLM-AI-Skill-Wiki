# HOL Guard

HOL Guard is a local-first security layer for AI agents, plugins, skills, MCP servers, and package installs. It reviews supported shell commands, file access, package operations, and MCP tool calls, then allows, blocks, or requests approval based on policy. The repository also ships `plugin-scanner` for static security and quality checks in CI.

## Why it qualifies

- Covers prompt injection, secret exposure, destructive actions, unsafe MCP configuration, dependency and lockfile risks, and GitHub Actions permissions.
- Provides native-agent hooks, managed MCP proxies, support matrices, receipts, approval workflows, SARIF output, and extension/contribution tests.
- Local protection works without a cloud account, while optional cloud services are kept separate and approval-controlled.
- Apache-2.0 licensed with an OpenSSF Scorecard, Python packages, extensive public documentation, and a substantial test suite.
- Had 1,100+ GitHub stars and 300+ forks when reviewed, with same-day maintenance.

## Install

```bash
pipx install hol-guard
hol-guard init
hol-guard --version
hol-guard status
```

The first-run wizard asks before setup changes. Review the documented agent support matrix and coverage limits before relying on enforcement.

## Source

- Repository: https://github.com/hashgraph-online/hol-guard
- Documentation: https://github.com/hashgraph-online/hol-guard/tree/main/docs
- License: Apache-2.0

> HOL Guard is a complementary control, not a guarantee of complete isolation. Read its coverage and residual-risk documentation before enabling integrations.
