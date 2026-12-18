# Agentic QE

Agentic QE is a quality-engineering toolkit for coding agents. It combines test generation, coverage-gap analysis, flaky-test investigation, security and resilience checks, adversarial review, and evidence-based release assessment across common testing stacks.

## Why it qualifies

- MIT-licensed and distributed as the `agentic-qe` npm package.
- Includes packaged `SKILL.md` workflows, agent definitions, client setup paths, documentation, and automated tests.
- Supports Claude Code, Codex CLI, Copilot, Cursor, Cline, OpenCode, Kiro, Kilo Code, Roo Code, Windsurf, Continue.dev, and Antigravity.
- The project documents evidence limits and tells users to inspect and execute generated tests rather than treating agent recommendations as proof.
- Strong current community traction: 500+ GitHub stars and 100+ forks when reviewed.

## Key capabilities

- Generate unit, integration, property-based, and BDD tests.
- Find and prioritize coverage gaps by risk.
- Investigate flaky failures and suggest stabilization work.
- Coordinate quality, security, contract, resilience, and visual checks.
- Store and retrieve reusable quality-engineering patterns.
- Run in deterministic-only mode or route optional LLM-enhanced analysis through configured providers.

## Install

```bash
npm install -g agentic-qe
cd your-project
aqe init --auto
```

The repository also ships an `agentic-qe-fleet` Claude Code plugin and a standalone MCP entry point.

## Source

- Original repository: [proffesor-for-testing/agentic-qe](https://github.com/proffesor-for-testing/agentic-qe)
- License: MIT
