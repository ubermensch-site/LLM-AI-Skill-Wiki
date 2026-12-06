# RAPTOR

RAPTOR is an autonomous offensive/defensive security-research framework built around Claude Code, with portable analysis workflows for source, binaries, dependencies, web targets, fuzzing, and crash investigation. It combines static analysis, LLM-assisted vulnerability validation, exploitability checks, sandboxed execution, SBOM/SCA workflows, and reviewable patch generation.

## Why it qualifies

- Authored by established security practitioners including Gadi Evron, Daniel Cuthbert, Thomas Dullien, Michael Bargury, and John Cartwright.
- MIT-licensed, with CodeQL, repository checks, corpus calibration, and documented CI controls.
- Documents layered containment using namespaces, Landlock, seccomp, resource limits, and platform-specific policies.
- Explicitly treats reports as research evidence rather than proof of security, and calls out residual prompt-injection and platform limitations.
- Had 4,000+ GitHub stars and 600+ forks when reviewed, with same-day maintenance.

## Install

Use the stable release checkout and the pinned container image documented upstream:

```bash
git clone --branch v3.1.0 https://github.com/gadievron/raptor.git
cd raptor
docker pull docker.io/danielcuthbert/raptor:latest
```

See the upstream repository for the current image digest, manual-install path, prerequisites, and workflow-specific safety requirements.

## Source

- Repository: https://github.com/gadievron/raptor
- Documentation: https://github.com/gadievron/raptor/tree/main/docs
- License: MIT

> Use only against systems and code you are authorized to assess. Read RAPTOR's security model before enabling networked or dynamic workflows.
