# AMD Skills

[Source repository](https://github.com/amd/skills)

AMD Skills is AMD's official federated catalog of Agent Skills for the AMD software and hardware stack. It covers local AI on Ryzen AI, ROCm/HIP diagnostics, CUDA-to-ROCm migration, LLM serving on Instinct and EPYC, quantization, profiling, and GPU-kernel workflows.

## Why it belongs here

- Officially maintained by AMD and published under the MIT License.
- Uses the standardized `SKILL.md` format and documents compatibility with Cursor, Claude Code, OpenAI Codex, and Gemini CLI.
- Federates skills from product repositories, preserves upstream ownership, and runs validation/evaluation workflows before updates land.

## Install

```bash
npx skills add amd/skills
```

Use `--list` to browse the catalog or `--skill <name> --agent <agent>` to install a specific skill. See the [upstream README](https://github.com/amd/skills) for the full catalog and manual installation paths.
