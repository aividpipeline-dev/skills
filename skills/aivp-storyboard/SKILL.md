---
name: aivp-storyboard
description: Transform time-coded scripts into structured multi-shot JSON shot lists with camera framing, lens focal length, motion vectors, and continuity anchors.
---

# AI Storyboard & Shot List Architect (aivp-storyboard)

Transform time-coded scripts into structured multi-shot JSON shot lists with camera framing, lens focal length, motion vectors, and continuity anchors.

## Core Workflow Rules

1. Limit each generative video shot to 4-8 seconds and one primary camera movement (e.g., slow dolly-in, locked tripod, 35mm tracking).
2. Tag recurring characters and brand props explicitly (`@char_1`, `@product_hero`) so image-to-video keyframes preserve visual identity.
3. Route any shot containing software UI, code, charts, or brand logos to Remotion React compositions rather than diffusion models.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-storyboard/SKILL.md --create-dirs -o .claude/skills/aivp-storyboard/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
