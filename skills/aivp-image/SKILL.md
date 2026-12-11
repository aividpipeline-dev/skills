---
name: aivp-image
description: Generate consistent first/last keyframe anchor images for image-to-video (I2V) pipelines across Flux 2, Midjourney v7, and GPT Image.
---

# AI Keyframe & First-Frame Generator (aivp-image)

Generate consistent first/last keyframe anchor images for image-to-video (I2V) pipelines across Flux 2, Midjourney v7, and GPT Image.

## Core Workflow Rules

1. Generate clean 16:9 or 9:16 anchor stills first instead of relying on raw text-to-video — I2V cuts motion hallucination and retry waste by ~40%.
2. Lock lighting direction, color temperature, and lens depth-of-field tokens across all shots in the same sequence.
3. Leave clean negative space inside platform safe zones whenever captions or UI callouts will be composited downstream.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-image/SKILL.md --create-dirs -o .claude/skills/aivp-image/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
