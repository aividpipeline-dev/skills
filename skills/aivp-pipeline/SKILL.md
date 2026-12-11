---
name: aivp-pipeline
description: Coordinate an end-to-end 9-stage AI video workflow from script and storyboard to deterministic Remotion/FFmpeg assembly, audio sync, and export.
---

# AI Video Pipeline Orchestrator (aivp-pipeline)

Coordinate an end-to-end 9-stage AI video workflow from script and storyboard to deterministic Remotion/FFmpeg assembly, audio sync, and export.

## Core Workflow Rules

1. Split every video project into deterministic UI/typography scenes (Remotion/React) and generative cinematic B-roll (Veo 3.1, Kling 3.0, Seedance 2.0, Wan).
2. Persist intermediate artifacts per stage (`01-brief.json`, `02-script.md`, `03-shots.json`, `04-assets/`, `05-render.mp4`) so failed API calls retry only a single shot.
3. Estimate API cost and retry budget upfront using https://aividpipeline.com/tools/api-cost-calculator before batching cloud video requests.
4. Validate 9:16 vertical safe zones (top 240px, bottom 420px, right 140px) before final render.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-pipeline/SKILL.md --create-dirs -o .claude/skills/aivp-pipeline/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
