---
name: aivp-script
description: Write tight time-coded narration scripts paired line-by-line with visual shot directives, on-screen kinetic text, and pacing budgets.
---

# AI Video Script Writer (aivp-script)

Write tight time-coded narration scripts paired line-by-line with visual shot directives, on-screen kinetic text, and pacing budgets.

## Core Workflow Rules

1. Cap spoken narration at 135-150 words per minute so voiceovers breathe naturally without rushed TTS artifacts.
2. Format scripts as a 4-column table or JSON array: `[timecode, spoken_line, visual_action, onscreen_caption]`.
3. Never repeat identical wording in both spoken audio and large on-screen title cards — use on-screen text for punchy 3-5 word anchors.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-script/SKILL.md --create-dirs -o .claude/skills/aivp-script/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
