---
name: aivp-video
description: Dispatch structured prompts and anchor keyframes to Veo 3.1, Kling 3.0, Seedance 2.0, Runway Gen-4.5, or Wan with async polling and fallback routing.
---

# AI Video Clip Generator (aivp-video)

Dispatch structured prompts and anchor keyframes to Veo 3.1, Kling 3.0, Seedance 2.0, Runway Gen-4.5, or Wan with async polling and fallback routing.

## Core Workflow Rules

1. Decouple provider payloads behind a normalized `{ prompt, firstFrameUrl, aspectRatio, durationSec, audio }` adapter (especially after OpenAI retired Sora `/v1/videos`).
2. Describe physical motion and camera travel concretely: Subject + Action + Camera + Lighting + Constraints.
3. Use https://aividpipeline.com/tools/prompt-generator and https://aividpipeline.com/tools/prompt-translator when adapting prompts across models.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-video/SKILL.md --create-dirs -o .claude/skills/aivp-video/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
