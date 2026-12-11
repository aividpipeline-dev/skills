---
name: aivp-audio
description: Generate studio narration and word-level timestamps with ElevenLabs v3 / Scribe and mix clean LUFS-normalized audio stems.
---

# AI Voiceover, SFX & Caption Sync (aivp-audio)

Generate studio narration and word-level timestamps with ElevenLabs v3 / Scribe and mix clean LUFS-normalized audio stems.

## Core Workflow Rules

1. Export word-level JSON timestamps alongside voiceover audio so Remotion or FFmpeg subtitles lock to exact syllable boundaries.
2. Normalize final dialogue loudness to -14 LUFS (true peak <= -1.0 dBTP) and duck background music by -12 dB to -16 dB under speech.
3. Prefer dedicated voice synthesis over raw video-model native audio whenever crisp brand terminology or multilingual localization is required.

## Install in Claude Code / Cursor

```bash
curl -fsSL https://aividpipeline.com/downloads/skills/aivp-audio/SKILL.md --create-dirs -o .claude/skills/aivp-audio/SKILL.md
```

## Free Companion Utilities

- All Free AI Video Tools: https://aividpipeline.com/tools
- Agent Skills Directory: https://aividpipeline.com/skills
