# Bambu Studio AI

Bambu Studio AI is a community Agent Skill for turning ideas, photos, and existing models into printable 3D objects, then checking and previewing them before the user slices and prints in Bambu Studio. It supports model search, parametric CAD, AI 3D generation, mesh analysis, multi-color preparation, previews, and read-only printer monitoring.

## Why it qualifies

- MIT-licensed with CI, a documented Python toolset, installation guidance, and safety/security references.
- Featured by Bambu Lab in its 2026 Skill Showcase, while clearly stating that it is an independent community project rather than an official Bambu product.
- Works across Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode, Cline, Goose, OpenClaw, and other Agent Skills-compatible hosts.
- Uses measured printability checks and keeps the final slice/print decision with the user; the skill does not start, pause, or modify a print.
- Strong current traction for a focused maker skill: 300+ GitHub stars when reviewed.

## Key capabilities

- Search MakerWorld and Printables before generating everyday objects.
- Generate dimensioned parametric parts with real clearances.
- Check mesh integrity, build volume, overhangs, wall thickness, bed contact, and material fit.
- Prepare textured models for Bambu multi-color workflows.
- Render previews and monitor printer status over the user's local network.

## Install

```bash
npx skills add heyixuan2/bambu-studio-ai
cd <skill folder>
python3 -m pip install -r requirements.txt
python3 scripts/doctor.py
```

## Source

- Original repository: [heyixuan2/bambu-studio-ai](https://github.com/heyixuan2/bambu-studio-ai)
- License: MIT
