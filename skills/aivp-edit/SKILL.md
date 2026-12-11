---
name: aivp-edit
description: Concatenate clips, composite crisp captions, normalize loudness, and encode platform-ready H.264/HEVC/AV1 masters via FFmpeg and Remotion.
---

# Deterministic FFmpeg & Remotion Assembly (aivp-edit)

Concatenate clips, composite crisp captions, normalize loudness, and encode platform-ready H.264/HEVC/AV1 masters via FFmpeg and Remotion.

## Core Workflow Rules

1. Match frame rate (`30` or `60` fps) and pixel format (`yuv420p`) across all segments before concatenation.
2. Add `-movflags +faststart` on every web and social MP4 export for instant streaming playback.
3. Verify target bitrate and platform file-size ceilings with https://aividpipeline.com/tools/video-bitrate-calculator.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-edit/SKILL.md --create-dirs -o .claude/skills/aivp-edit/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
