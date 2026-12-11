---
name: aivp-publish
description: Package final 16:9 and 9:16 masters with chapter timestamps, search-intent titles, SRT/VTT captions, and thumbnail hooks.
---

# Multi-Platform Video Packaging & Metadata (aivp-publish)

Package final 16:9 and 9:16 masters with chapter timestamps, search-intent titles, SRT/VTT captions, and thumbnail hooks.

## Core Workflow Rules

1. Ship dedicated aspect-ratio cuts (`1920x1080` 16:9 + `1080x1920` 9:16) rather than letterboxed exports.
2. Include plain-text chapter timestamps (`00:00` first) and an accurate `.srt` track to boost YouTube and search indexing.
3. Front-load the primary search keyword in the first 48 characters of the title and first sentence of the description.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-publish/SKILL.md --create-dirs -o .claude/skills/aivp-publish/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
