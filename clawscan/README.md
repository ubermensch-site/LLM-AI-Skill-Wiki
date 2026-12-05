# ClawScan

A composable security scanning harness for Agent Skills and OpenClaw plugins. ClawScan runs multiple scanner adapters, preserves raw evidence, optionally passes results to an evidence-only judge, and supports repeatable security benchmarks and install-policy checks.

It includes integrations for scanners from NVIDIA, Cisco, Tencent, Snyk, Socket, and other security projects; Docker-sandboxed execution; built-in profiles; a published schema; and benchmark support for ClawHub Security Signals and SkillTrustBench. This makes it useful as Agent Skill security infrastructure rather than as a single scanner or prompt collection.

## Why it is trusted

- Maintained in the official `openclaw` GitHub organization.
- MIT-licensed with CI and release workflows, extensive documentation, a changelog, a security policy, and a substantive Go implementation.
- Uses a Docker runtime for command-backed scanners and documents fail-closed and explicit host-execution boundaries.
- Had 150+ stars and 25+ forks when reviewed on 2026-12-05.

## Source

- [openclaw/clawscan](https://github.com/openclaw/clawscan)
