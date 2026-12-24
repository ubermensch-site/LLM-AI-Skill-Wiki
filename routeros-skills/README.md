# routeros-skills

[tikoci/routeros-skills](https://github.com/tikoci/routeros-skills) is a focused Agent Skills collection for MikroTik RouterOS 7.x. It gives Claude Code, Codex, GitHub Copilot, and other `SKILL.md`-compatible agents source-backed guidance for RouterOS networking, scripting, firewalling, containers, APIs, diagnostics, automation, and lab workflows.

## Why it is worth indexing

- Covers a substantial, clearly scoped RouterOS 7.x skill set instead of generic networking prompts.
- Includes a foundational skill plus specialist skills for scripting, REST, firewall, hotspot, ZeroTier, CHR/QEMU, packet capture, proprietary protocols, and more.
- Uses a repository-level validator, Makefile, CI, dependency/security checks, contribution docs, and an MIT license.
- Had 103 stars and 25 forks when reviewed on 2026-12-24, with active maintenance and a detailed documentation trail.

## Highlights

- Progressive-disclosure `SKILL.md` files with reference material.
- Safe RouterOS-specific distinctions, such as its CLI and REST semantics not being a normal Linux shell/API.
- Optional disposable CHR workflows for validation and integration testing.
- Explicitly scoped to RouterOS 7.x; RouterOS v6 is not covered.

## Install

```sh
git clone https://github.com/tikoci/routeros-skills.git
cd routeros-skills
make link
make check
```

## Source

- Repository: https://github.com/tikoci/routeros-skills
