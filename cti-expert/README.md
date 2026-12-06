# CTI Expert

CTI Expert is a Claude Code and cross-agent cyber-threat-intelligence/OSINT skill with 120+ commands and 59 documented techniques. It provides structured collection, enrichment, case management, passive reconnaissance, binary and infrastructure analysis, relationship graphs, and analyst-oriented reporting, with a deterministic pipeline alongside the agent layer.

## Why it qualifies

- Substantive, versioned implementation with scripts, MCP tools, commands, workflows, references, and generated workflow diagrams.
- MIT-licensed with an ethical-use addendum and explicit lawful-research, authorized-testing, and privacy boundaries.
- Includes CI/audit checks, leak guards, pre-tool safety hooks, tool-registration scripts, and cross-agent installation guidance.
- Keyless core workflows are documented, while paid or higher-risk integrations are gated and described separately.
- Had 600+ GitHub stars and 90+ forks when reviewed, with an active v2.12 release line.

## Install

```bash
git clone https://github.com/7onez/cti-expert.git ~/.claude/skills/cti-expert
bash ~/.claude/skills/cti-expert/scripts/install.sh
bash ~/.claude/skills/cti-expert/scripts/register.sh
```

The upstream README documents optional dependencies, other agent hosts, uninstalling, and the safety hooks that should be reviewed before use.

## Source

- Repository: https://github.com/7onez/cti-expert
- License: MIT with an ethical-use addendum

> Use only for lawful research and authorized security investigations. Review outbound-action confirmations and credential handling before enabling optional integrations.
