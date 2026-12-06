# Paper Fetch Skill

Paper Fetch Skill turns a DOI, paper URL, PubMed/PMC URL, arXiv ID, title, or citation into agent-ready Markdown with structured metadata, sections, formulas, tables, references, image indexes, supplementary assets, and a versioned quality receipt. It is designed as a retrieval and reading layer for Codex, Claude Code, Antigravity, and compatible agents—not as an open-ended literature-search or recommendation system.

## Why it qualifies

- Focused, technically substantial implementation with a CLI, provider routing, browser/PDF fallbacks, cached/archive modes, and a dedicated `SKILL.md`.
- Supports 21 documented publisher and metadata providers while preserving access boundaries and reporting acquisition quality.
- Includes explicit acceptance diagnostics, line-addressable section/image indexes, manifests, batch controls, and local doctor/preflight commands.
- Clearly states that it does not bypass paywalls or access controls and documents copyright and sample-data limits.
- Had 250+ GitHub stars and 30+ forks when reviewed, with active same-day maintenance and release-packaged installs.

## Install

For the source checkout:

```bash
git clone https://github.com/Dictation354/paper-fetch-skill.git
cd paper-fetch-skill
./install.sh
```

The upstream release page also provides platform-specific offline installers and host registration scripts for Codex, Claude Code, and Antigravity.

## Source

- Repository: https://github.com/Dictation354/paper-fetch-skill
- Documentation: https://github.com/Dictation354/paper-fetch-skill/tree/main/docs
- License and usage boundaries: https://github.com/Dictation354/paper-fetch-skill/blob/main/README.md

> Respect publisher licenses, institutional access, and local copyright rules. Paper Fetch only retrieves content available through supported legal access paths.
