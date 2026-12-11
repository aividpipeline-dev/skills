# AIVidPipeline Video Engineering Skills & MCP Connector

[![AIVidPipeline MCP connector](https://glama.ai/mcp/connectors/com.aividpipeline/aividpipeline/badges/score.svg)](https://glama.ai/mcp/connectors/com.aividpipeline/aividpipeline)

Open-source video engineering skills and zero-auth remote MCP connector from [AIVidPipeline](https://aividpipeline.com) for **Claude Code, Cursor, Codex, and Gemini CLI**. Calculate real 2026 AI video API batch costs (factoring in generative retry waste), inspect `1080×1920` TikTok/Reels/Shorts UI safe zones, and generate size-capped `ffmpeg` and `npx remotion render` CLI commands.

## Quick Connect (Zero Auth Remote MCP)

**Claude Code**

```bash
claude mcp add --transport http aividpipeline https://aividpipeline.com/api/mcp
```

Or install the full Claude plugin + 10 video engineering skills:

```
/plugin marketplace add aividpipeline-dev/skills
/plugin install aividpipeline@aividpipeline
```

**Codex, Cursor, OpenCode & Skills CLI ([skills.sh](https://www.skills.sh))**

```bash
npx skills add aividpipeline-dev/skills
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/aividpipeline-dev/skills
```

## Free Browser Utilities (Zero Sign-Up)

- **[Free AI Video Engineering Tools Hub](https://aividpipeline.com/tools)**
- **[AI Video API True Cost Calculator (2026)](https://aividpipeline.com/tools/api-cost-calculator)** — Compare Kling 3.0, Seedance 2.0, Veo 3.1, Runway Gen-4.5, Hailuo MiniMax, and local Remotion builds with `1.25x–1.75x` retry waste multipliers.
- **[TikTok, Spark Ads, Reels & Shorts 9:16 Safe Zone Checker](https://aividpipeline.com/tools/safe-zone-checker)** — 100% local in-browser MP4/PNG safe-zone previewer + downloadable `1080×1920` transparent PNG guides.
- **[Video Bitrate, File Size & FFmpeg / Remotion Calculator](https://aividpipeline.com/tools/video-bitrate-calculator)** — H.264 / HEVC / AV1 / ProRes 422 bitrate estimator with Discord `<10 MB` and Web Hero `<5 MB` size caps.
- **[AI Video Director Prompt Generator](https://aividpipeline.com/tools/prompt-generator)** & **[Cross-Model Video Prompt Translator](https://aividpipeline.com/tools/prompt-translator)**
- **[OpenAI Sora API Shutdown Migration Guide (2026)](https://aividpipeline.com/blog/openai-sora-api-shutdown-migration-guide-2026)**

## Included Agent Skills (`skills/`)

1. `aivp-script` — Structured hook, scene-beat, and VO timing scripts
2. `aivp-ideation` — Format angle & hook matrix ideation
3. `aivp-image` — Reference frame & style-consistent storyboard prompts
4. `aivp-broll` — Multi-model generative B-roll prompt engineering
5. `aivp-audio` — ElevenLabs / native audio pacing & loudness normalization
6. `aivp-captions` — Word-level subtitle segmentation inside 9:16 safe zones
7. `aivp-edit` — FFmpeg & Remotion deterministic assembly patterns
8. `aivp-motion` — Frame-based spring physics & kinetic typography in Remotion
9. `aivp-repurpose` — Long-form demo to 9:16 vertical clip extraction
10. `aivp-deliver` — Multi-platform codec, bitrate, and loudness QC pre-flight

## License

MIT — [AIVidPipeline](https://aividpipeline.com)
