# Claude-OSINT

A substantial collection of eight portable Claude `SKILL.md` workflows for authorized external reconnaissance and bug-bounty work. It combines a methodology backbone with offensive OSINT, organization attack-surface mapping, identity-provider recon, cloud/SaaS exposure analysis, secret hunting, continuous monitoring, risk quantification, and reporting workflows.

## Why it qualifies

- 100+ documented reconnaissance capabilities across roughly 10,000 lines of structured tradecraft.
- Explicit authorization gates and hard boundaries against credential submission, exploitation, and other out-of-scope activity.
- Includes examples, architecture and coverage documentation, smoke-test prompts, helper scripts, and a generated skill index.
- Code is MIT-licensed and skill content is CC BY 4.0, with clear attribution requirements.

## Installation

```bash
git clone https://github.com/elementalsouls/Claude-OSINT.git
cd Claude-OSINT
chmod +x ./scripts/sync-skill-content.sh
./scripts/sync-skill-content.sh
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

## Source

- Original repository: [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT)
- Author: [ElementalSoul](https://github.com/elementalsouls)
