# Planning with Files

Planning with Files is an open-source planning skill for Claude Code, Codex, Cursor, and 60+ other coding-agent environments. It keeps task state on disk so an agent can recover the goal, constraints, findings, and verification evidence after context resets, crashes, or handoffs.

## What it includes

- Persistent `task_plan.md`, `findings.md`, and `progress.md` files for the active task.
- Hooks and commands that reload bounded planning context without requiring the entire conversation.
- An optional verification guard that flags missing, failed, or stale checks before work is considered complete.
- Native integrations for many agent harnesses, with installation documentation, examples, tests, and migration guidance.

## Why it is worth tracking

The project has strong, credible community traction (28k+ stars and 2.3k+ forks when reviewed), an MIT license, a detailed release history, and a focused implementation rather than a prompt-only collection. Its file-backed recovery and verification workflow addresses a common failure mode in long-running agent tasks.

## Install

```bash
npx skills add OthmanAdi/planning-with-files --skill planning-with-files -g
```

See the [source repository](https://github.com/OthmanAdi/planning-with-files) for host-specific installation, verification, security boundaries, examples, and the full command reference.

## License

MIT License.
