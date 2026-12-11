---
name: aivp-review
description: Audit rendered videos for UI safe-zone collisions, audio clipping, subtitle typos, aspect-ratio stretching, and visual artifacts before publishing.
---

# AI Video QA & Safe-Zone Auditor (aivp-review)

Audit rendered videos for UI safe-zone collisions, audio clipping, subtitle typos, aspect-ratio stretching, and visual artifacts before publishing.

## Core Workflow Rules

1. Extract 1 fps keyframes via FFmpeg and inspect caption legibility and morphing artifacts across cut boundaries.
2. Check 9:16 exports against TikTok, Instagram Reels, and YouTube Shorts UI overlays at https://aividpipeline.com/tools/safe-zone-checker.
3. Verify audio duration matches video container duration within +/-50ms with zero trailing black frames.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-review/SKILL.md --create-dirs -o .claude/skills/aivp-review/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
