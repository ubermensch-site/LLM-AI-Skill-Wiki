# DeerFlow

DeerFlow is ByteDance's open-source super-agent harness for research, coding, and content workflows. It combines sub-agents, memory, sandboxes, and an extensible `SKILL.md`-style skill system in one deployable runtime.

## What it includes

- A public skill catalog covering deep research, systematic literature review, GitHub research, data analysis, chart visualization, code documentation, consulting analysis, frontend design, image/music/video generation, presentations, newsletters, and more.
- Built-in `skill-creator` and `skill-reviewer` workflows for extending and checking the catalog.
- Sub-agent delegation, long-term memory, sandboxed execution, MCP support, scheduled tasks, and integrations for common communication channels.
- Documentation for configuration, deployment, security, skills and tools, sub-agents, and extension development.

## Why it is worth tracking

DeerFlow is an official ByteDance open-source project with a substantial implementation, active maintenance, broad community adoption (86k+ stars and 12k+ forks when reviewed), and a documented security model. It is a full agent harness rather than a small standalone skill pack, but its maintained public skill catalog makes it directly relevant to agent-skill discovery.

## Install

```bash
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow
make setup
```

See the [source repository](https://github.com/bytedance/deer-flow) for Docker/local-development setup, configuration, security guidance, and the complete skill catalog.

## License

MIT License.
